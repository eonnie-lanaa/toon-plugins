# Recipes: git objects to blobs, and back

Tested shell recipes for the git guide's object rules and for a release's files. They need `git`,
`jq`, `curl`, `sha1sum`, `sha256sum` and GNU `stat` (`stat -c`); the release recipes also need
GNU `split` and `base64` (`-w0`) and util-linux `uuidgen`. They name no TOON client: uploading,
signing and querying are your client's sending skill's.

## Read: the announcement and the state

Query with your client's sending skill and save what comes back, one event a line: the owner's
announcements in `announcements.jsonl`, then the states in `states.jsonl`. This picks the newest
of each, taking the lowest id on a tie (a plain `sort_by(.created_at) | last` takes the highest),
and reads the authorized authors, the server, the default branch and its tip:

```
newest='sort_by(.created_at, (.id | explode | map(-.))) | last'
jq -s "$newest" announcements.jsonl > announcement.json
jq -c '[.pubkey] + [.tags[] | select(.[0] == "maintainers") | .[1:][]] | unique' announcement.json
# query {"kinds":[30618],"authors":<that list>,"#d":["<d>"]} into states.jsonl, then:
jq -s "$newest" states.jsonl > state.json
server=$(jq -r '[.tags[] | select(.[0] == "blossoms") | .[1:][]][0] // empty' announcement.json)
branch=$(jq -r '.tags[] | select(.[0] == "HEAD") | .[1] | sub("^ref: "; "")' state.json)
tip=$(jq -r --arg b "$branch" '.tags[] | select(.[0] == $b) | .[1]' state.json)
```

With no state yet (a first push), `state.json` is `null`. `server` is the first of the
announcement's servers; the guide's [Finding servers](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md#finding-servers)
gives the full order.

## Push: the bytes of each object

A blob is one loose object **with its header and not compressed**: `<type> <size>\0<body>`. The
files under `.git/objects` are zlib-compressed: never upload them as they are. This writes each
object the new tip reaches, as `$out/<object id>`, checks that the sha1 of the bytes is the
object id, and prints `<object id> <blob id>` for the `blossom` tags:

```
out=<directory for the object files>; new=<new tip, such as main>
old=$(jq -r '[.tags[]? | select(.[0] | startswith("refs/")) | .[1]] | join(" ")' state.json)
git rev-list --objects "$new" ${old:+--not $old} | cut -d' ' -f1 | while read -r oid; do
  type=$(git cat-file -t "$oid")
  { printf '%s %d\0' "$type" "$(git cat-file -s "$oid")"; git cat-file "$type" "$oid"; } > "$out/$oid"
  [ "$(sha1sum < "$out/$oid" | cut -c1-40)" = "$oid" ] || { echo "bad bytes for $oid"; break; }
  echo "$oid $(sha256sum < "$out/$oid" | cut -c1-64)"
done
```

`--not` the state's current tips leaves out what the repository already holds (the guide's
2.1). Each line then gives one upload: the file is the body, and the blob id is the `x` tag
and the `X-SHA-256` header. Save the lines as `map.txt`.

## Push: the new state

Once every upload has succeeded, this builds the unsigned kind `30618` in `new-state.json`. It
sets the branch's tip, keeps every other ref, adds a `blossom` tag for each line of `map.txt`,
and carries forward every earlier `blossom`, `arweave` and `blossom-index` tag, as the guide's
[2.4](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md#24-publish-the-state-kind-30618)
says. Dropping one silently hides an object from every reader:

```
d=<d>; branch=refs/heads/<name>; tip=$(git rev-parse <name>)
jq -n --slurpfile cur state.json --rawfile map map.txt --arg d "$d" --arg branch "$branch" --arg tip "$tip" '
  ($cur[0].tags // []) as $old
  | {kind: 30618, content: "", tags: (
      [["d", $d], [$branch, $tip]]
      + [$old[] | select((.[0] | startswith("refs/")) and .[0] != $branch)]
      + [["HEAD", ("ref: " + $branch)]]
      + ([$old[] | select(.[0] == "blossom")]
         + ($map | split("\n") | map(select(. != "") | split(" ") | ["blossom", .[0], .[1]]))
         | unique_by(.[1]))
      + [$old[] | select(.[0] == "arweave" or .[0] == "blossom-index")])}' > new-state.json
```

Sign and publish it with your client's sending skill.

## Fetch and clone: verify, store, walk

This rebuilds a repository from the state alone, with `state.json`, `$server`, `$branch` and
`$tip` from "Read" above. It fetches each object over
`https` with a timeout and a size cap, checks the sha256 against the blob id, the header's size
against the body and the sha1 against the object id, then stores it with `git hash-object`.
Git itself lists what a stored commit or tree points to, so nothing parses a tree by hand.
Submodule entries (mode `160000`) are not objects of this repository and are skipped.

```
state=$PWD/state.json  # and $server, $branch, $tip from "Read" above
git init -q repo && cd repo
get() {  # get <object id>: fetch, verify, and store one object
  local oid=$1 bid hdr
  bid=$(jq -r --arg o "$oid" '.tags[] | select(.[0] == "blossom" and .[1] == $o) | .[2]' "$state")
  [ -n "$bid" ] || { echo "no blob id for $oid"; return 1; }
  curl -sf --proto =https --max-time 30 --max-filesize 2000000 "$server/$bid" -o ../obj || return 1
  hdr=$(head -c 32 ../obj | tr '\0' '\n' | head -n1)
  [ "$(sha256sum < ../obj | cut -c1-64)" = "$bid" ] && [ "$(sha1sum < ../obj | cut -c1-40)" = "$oid" ] \
    && [ $(( $(stat -c %s ../obj) - ${#hdr} - 1 )) = "${hdr#* }" ] || { echo "bad bytes for $oid"; return 1; }
  [ "$(tail -c +$(( ${#hdr} + 2 )) ../obj | git hash-object -w -t "${hdr% *}" --stdin)" = "$oid" ]
}
todo=($tip)
while [ ${#todo[@]} -gt 0 ]; do
  oid=${todo[0]}; todo=("${todo[@]:1}")
  git cat-file -e "$oid" 2>/dev/null && continue
  get "$oid" || exit 1
  case $(git cat-file -t "$oid") in
    commit) todo+=($(git cat-file -p "$oid" | sed -n '/^$/q; s/^tree //p; s/^parent //p')) ;;
    tree)   todo+=($(git ls-tree "$oid" | awk '$1 != "160000" { print $3 }')) ;;
  esac
done
git update-ref "$branch" "$tip" && git symbolic-ref HEAD "$branch" && git checkout -q -f && git fsck --strict
```

It looks a blob id up in the `blossom` tags only, and tries one server. When an object has no
tag there, look in the `blossom-index`, then an `arweave` tag, and try the next server on any
failure, as the guide's [3. Fetch and clone](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md#3-fetch-and-clone)
says.

## Release: the bundle, the size and the chunks

For steps 2, 3 and 5 of "Make a release". This bundles the git tag and stops unless the bundle
holds exactly `refs/tags/<tag name>` and needs no other commit, then stops if the bundle and the
assets together are over the cap. Nothing here pays:

```
d=<repo d>; tag=<tag name>; assets=(<asset files, or nothing>)
bundle=$d-$tag.bundle
git bundle create "$bundle" "$tag"
commit=$(git rev-parse "$tag^{commit}")
[ "$(git bundle list-heads "$bundle")" = "$(git rev-parse "$tag") refs/tags/$tag" ] || { echo "not a bundle of $tag alone"; exit 1; }
git bundle verify "$bundle" 2>&1 | grep -q 'records a complete history' || { echo "the bundle needs other commits"; exit 1; }
total=0; for f in "$bundle" "${assets[@]}"; do total=$(( total + $(stat -c %s "$f") )); done
[ "$total" -le 104857600 ] || { echo "$total bytes is over the 100 MiB cap: release nothing"; exit 1; }
```

`git rev-parse "$tag"` is the tag object for an annotated tag, which is what the bundle's ref
holds; `$commit` is the peeled commit id the events carry.

This cuts one file into chunks, as `$f.chunk.00000` onwards, and sets what a `3063` and the
store job need. `chunk` is the piece size your client's sending skill gives. It removes the
chunk files of an earlier run first: a shorter file would otherwise leave old pieces behind, and
they would be counted and uploaded:

```
f=<file>; chunk=<bytes in a piece>
rm -f "$f".chunk.*
split -b "$chunk" -d -a 5 "$f" "$f.chunk."
x=$(sha256sum < "$f" | cut -c1-64); size=$(stat -c %s "$f")
totalChunks=$(ls "$f".chunk.* | wc -l); uploadId=$(uuidgen -r)
echo "x=$x size=$size totalChunks=$totalChunks uploadId=$uploadId"
```

Run it in the shell that signs the chunks, which reads `$f`, `$totalChunks` and `$uploadId`.
`uuidgen -r` gives the random (version 4) UUID store requires. Chunk `n` is the `n`th chunk file
in name order, counted from 0, and its `i` value is `base64 -w0 < <chunk file>`. A file of one
piece (`totalChunks` is 1) is sent as one event with no `param` tags. Keep other files off the
`$f.chunk.` prefix: everything under it is counted as a chunk.

## Release: check a txId, then clone from a bundle

For step 6 of "Make a release", and for reading one. This fetches a file from the first gateway
that returns bytes whose sha256 is `x`: when releasing, `x` is the sha256 of the file you sent;
when reading, it is the `3063`'s `x` tag and the gateways are its `arweave` tag's, in order:

```
txid=<txId>; x=<sha256>; out=<where to save it>; gateways=(https://arweave.net <more gateways>)
for g in "${gateways[@]}"; do
  curl -sfL --proto =https --proto-redir =https --max-time 600 --max-filesize 104857600 "$g/$txid" -o "$out" \
    && [ "$(sha256sum < "$out" | cut -c1-64)" = "$x" ] && { echo "ok $g"; break; }
  rm -f "$out"; echo "no match at $g"
done
[ -f "$out" ] || echo "no gateway returned the bytes: sign nothing, use nothing"
```

When releasing, the gateways that print `ok` are the ones the `3063` lists, so run it for each
gateway you mean to list rather than stopping at the first.

A verified bundle clones with no other server. `commit` is the release's `commit` tag:

```
git clone -q -b "$tag" "$out" "$d" && [ "$(git -C "$d" rev-parse HEAD)" = "$commit" ] || echo "not the released commit"
```
