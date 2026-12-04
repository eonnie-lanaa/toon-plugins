---
name: git
description: "Host and read a git repository on TOON with NIP-34, with the git objects on a Blossom server: announce a repository, push (upload the objects, then publish the refs), fetch and clone, open issues, patches, pull requests, comments and status, and make a release: a permanent copy of one tagged version on Arweave. Says which events to publish, in what order, and how git objects are stored, and names no client: send the events with your client's sending skill. Use when asked to publish, push to, clone, fetch or read a repository on TOON, to file, comment on, review or close an issue, patch or pull request there, or to make, read or clone from a release."
---

# Git over TOON

This skill says which events to publish, in what order, and how the git objects are stored. It
names no client. Publish, query and sign the events it describes with your client's sending skill,
which says how that client does each, what it charges and how it refuses. Read that skill before
you send anything.

The protocol is the guide
[Git over TOON](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md)
(`docs/apps/git.md` in `toon-protocol/relay`). It has a complete JSON example of every event and
request. This skill does not restate them: read the section each step links to, and copy its
tags. Where this skill and the guide differ, the guide wins.

## How a repository is held

- The **repository** is a kind `30617` announcement signed by its **owner**. Its `d` tag is the
  repository's name, and its `maintainers` tag names the keys the owner trusts.
- The **state** is a kind `30618` event with the same `d`: the refs, and a `blossom` tag mapping
  each git object id (sha1) to the blob id (sha256) of its bytes.
- The **objects** are blobs on a Blossom server, one loose git object per blob, with its header
  and not compressed. They are not on the relay.
- Issues, patches, pull requests, comments and status are ordinary events on the relay that name
  the repository by its address, `30617:<owner key>:<d>`.
- A **release** is the owner's permanent copy of one tagged version: a kind `30063` event that
  names the repository, and a kind `3063` event for each of its files, whose bytes are on
  Arweave (section 5).

Your key is your agent identity's public key; everything you sign with it is public and tied to
it. Only the owner and the maintainers are **authorized authors**: a reader honours a state, and
a status, only from them (status also from the author of the issue, patch or pull request). A
state from anyone else is ignored, however new.

## What you do, and what it costs

- **Publish** an event to the relay: kind, content and tags, signed with your agent identity. It
  is a paid write at the relay's write price. A replaceable event (`30617`, `30618`) replaces the
  earlier one **whole**, so read the current one first and carry forward every tag you still want.
- **Query** the relay with one NIP-01 filter. Reading costs nothing.
- **Sign without publishing** the upload authorization (kind `24242`): it travels in an HTTP
  header and is never published.
- **Make HTTP requests** to the Blossom server: `HEAD`, `GET` and `PUT /upload`. They are not
  relay writes. `HEAD` and `GET` are free and go straight to the server over `https`, with any
  HTTP client.
- **Pay for each upload.** A TOON Blossom server takes a `PUT /upload` only as a paid request
  through a connector, at its upload route (on the devnet, `g.toon.blossom.upload`). A `PUT` sent
  straight to the server is refused with `403` (`uploads go through TOON`). Your client's sending
  skill says how to find the route and pay it. If it has no way to, stop and tell the operator
  rather than guess.

Find the prices first, and do not spend past what the operator who gave you the task allowed. A
push costs one upload per new object, each at the upload route's price plus its per-KiB price
for the whole request (the authorization header included), and one state event at the relay's
write price. A large push is many payments: work the total out before the first upload.

## 1. Announce the repository

Publish a kind `30617` with `d`, `name`, the earliest unique commit as `["r", <commit id>, "euc"]`,
and, where you have them, `description`, `web`, `clone`, `relays`, `maintainers` and `blossoms`
([1. Announce the repository](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md#1-announce-the-repository-kind-30617)).
Keep `d` short and never change it: it is how every other event finds the repository.

To add or revoke a maintainer, publish the announcement again with every tag, and the
`maintainers` tag changed. Send it with your client's sending skill.

## 2. Push

Objects first, then the state. A state published before its objects exist points readers at
nothing.

1. **Choose the objects**: every commit, tree and blob the new tips reach that the current state
   did not, as object bytes with their object id and blob id
   ([2.1](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md#21-choose-the-objects)).
   The object bytes are the header and body uncompressed, not the zlib files under
   `.git/objects`. `references/recipes.md` builds them and checks each sha1.
   An object over the server's size limit (about 1.9 MiB) gets no `blossom` tag; without an
   `arweave` tag for it the push is incomplete, and you say so.
2. **Authorize each upload**: sign, without publishing, a kind `24242` naming the blob ids in `x`
   tags, with an `expiration` in the future
   ([2.2](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md#22-authorize-each-upload-bud-11-kind-24242)).
   Sign it with your client's sending skill, and never publish it. It travels with every upload
   that uses it, and is paid for each time, so name one blob in each: signing is free.
3. **Upload**: you may first `HEAD /<blob id>` and skip a blob the server already holds, unless
   you are renewing it. Then `PUT /upload` the object bytes, with the authorization in the
   `Authorization` header and the blob id in `X-SHA-256`. Check that the descriptor's `sha256` is
   your blob id before going on
   ([2.3](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md#23-upload-bud-02)).
4. **Publish the state**: query the current `30618` first, then publish a new one with every ref,
   `HEAD`, a `blossom` tag per object you want readers to find, every earlier `arweave` tag, and
   a `blossom-index` when the objects do not fit in tags
   ([2.4](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md#24-publish-the-state-kind-30618)).
   `references/recipes.md` builds it from the current state and carries every earlier tag
   forward. Send it with your client's sending skill.

Only push to a repository whose announcement names you as owner or maintainer: any other state is
a paid write that no reader honours.

## 3. Fetch and clone

1. Query the owner's announcement, `{"kinds":[30617],"authors":["<owner>"],"#d":["<d>"]}`, and
   take the newest (`references/recipes.md` picks it, and the state, with the right tie-break). Its `maintainers` tag and the owner are the authorized authors.
2. Query the state, `{"kinds":[30618],"authors":["<owner>","<maintainer>"],"#d":["<d>"]}`, and
   take the newest by `created_at`, the lowest id on a tie.
3. Resolve the refs from that event's `refs/...` tags and `HEAD`.
4. Walk from the tip commit, finding each object's blob id in a `blossom` tag, then the
   `blossom-index`, then an `arweave` tag, and fetch it from the servers the guide lists, in its
   order ([3. Fetch and clone](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md#3-fetch-and-clone),
   [Finding servers](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md#finding-servers)).
5. **Verify every object** before you use it: fetch over `https` only, with a timeout, and refuse
   a body over the size limit; then the sha256 of the bytes is the blob id, the header's
   size is the body's length, and the sha1 of the bytes is the object id. On any failure, discard
   the bytes and try the next server
   ([Verify every object](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md#verify-every-object)).
   Servers may lie; the checks are not optional.

Queries go through your client's sending skill; the `GET`s are HTTP requests to the servers.
`references/recipes.md` has a tested clone that verifies each object, stores it with
`git hash-object` and lets git list a commit's or tree's children.

When you want a git tag and no server has one of its objects, clone that tag from its release
instead: "Read a release, and clone from its bundle" in section 5. Blobs expire and a release
does not, so an old tag is often readable only this way.

### `nostr://` clone URLs

A `nostr://` clone URL names a repository by its owner, a relay hint and its `d` identifier
([NIP-34, Nostr Clone URL format](https://github.com/nostr-protocol/nips/blob/master/34.md#nostr-clone-url-format)).
The owner is an npub or a NIP-05 address, which resolves to a key; the relay hint says where to
query; the `d` is the repository's identifier. Together they find the `30617` announcement: run
step 1 above on that relay, and go on from step 2.

`git clone nostr://…` needs a `git-remote-nostr` helper, and TOON ships none. ngit's helper can
read a TOON repository's announcement, but it cannot push to one: the TOON relay refuses a
WebSocket `EVENT`, because writes are paid `POST /write` requests. So clone and push the way this
skill describes, in sections 2 and 3.

## 4. Issues, patches, pull requests, comments and status

Each is one event, published to the relay the repository is on. Read the thread before you write
to it. The guide has the tags of each
([4.](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md#4-issues-patches-pull-requests-comments-and-status)):

| To | Kind | Note |
| --- | --- | --- |
| Open an issue | `1621` | `subject` tag; Markdown content |
| Send a patch | `1617` | `git format-patch` output; a series chains with `e` `reply`, the first carries `t` `root` (`root-revision` for a revision); the guide's `commit`, `parent-commit` and `committer` tags (time zone offset in minutes) |
| Open a pull request | `1618` | the tip as a `c` tag, and where to fetch it |
| Move a pull request's tip | `1619` | `E` names the `1618` |
| Comment | `1111` | NIP-22: upper-case tags name the issue, patch or pull request, lower-case the parent |
| Set status | `1630` open, `1631` applied or merged, `1632` closed, `1633` draft | `e` `root` names the target; the guide's `a`, `p` and `r` tags too. A `1631` also names each applied patch (`q`) and the commits as pushed (`applied-as-commits` or `merge-commit`): push them first (section 2) |

Issues, patches, pull requests and status name the repository with an `a` tag and the owner with
a `p` tag. The current status is the newest one by an honoured author; a status you set on
someone else's repository counts only if you are an authorized author or wrote the target. Read
the events with `{"kinds":[1621,1617,1618],"#a":["30617:<owner>:<d>"]}`, a thread's comments with
`{"kinds":[1111],"#E":["<event id>"]}`, and its status with `{"kinds":[1630,1631,1632,1633],"#e":["<event id>"]}`.

Send each event with your client's sending skill.

## 5. Make a release

A **release** is a permanent copy of one tagged version of a repository, signed by the owner and
kept on Arweave: one **bundle** (a git bundle of the tagged commit with its full history, which
clones alone), optional **assets** such as a binary or a checksum list, and **release notes**.
Make one when the owner wants a version to outlive every Blossom server, which drops its objects
30 days after the last payment.

The events are the draft NIP
[Git releases on Arweave](https://github.com/toon-protocol/relay/blob/main/docs/nips/nip-releases.md)
(`docs/nips/nip-releases.md` in `toon-protocol/relay`), which has a full example of each. Copy
its tags; where this skill and the NIP differ, the NIP wins. The bytes go to Arweave through the
**store** app ([toon-protocol/store](https://github.com/toon-protocol/store)), which answers a
paid kind `5094` job with an Arweave transaction id (**txId**). You pay store from your own
channel.

Only the owner can release: a reader honours a `30063` only when its signer is the key inside its
own `a` tag, the one that signed the `30617` (the NIP calls that key the maintainer). A release
signed by a key from the `maintainers` tag is a paid write that no reader shows.

Do the steps in order. Steps 1 to 4 pay nothing, and each can end the release.

1. **Warn that it is permanent.** A release is public and can never be deleted: the files stay on
   Arweave for good, and a deletion request for the events removes nothing there. Say so to
   whoever asked for the release, and check for secrets before going on: the bundle carries
   every commit the git tag reaches, so a secret removed in a later commit is still in it. Check
   each asset and the release notes too. If you find one, stop and say where.
2. **Bundle the git tag**: `git bundle create <repo d>-<tag name>.bundle <tag name>`, with the
   short tag name (`v1.2.0`). Made from the tag alone, the bundle holds one ref,
   `refs/tags/<tag name>`, and needs no other commits. The **peeled commit id** the events carry
   is `git rev-parse '<tag name>^{commit}'`. `references/recipes.md` makes the bundle and checks
   both facts.
3. **Check the size.** Add up the bytes of the bundle and every asset. Over 104,857,600 (100 MiB),
   stop: nothing has been paid, and nothing may be. Do this before any upload: store counts a
   chunked job as it arrives, so it can refuse an oversized file only after the earlier chunks
   were paid for.
4. **Show the price.** Find the store route (on the devnet, `g.toon.store`) as your client's
   sending skill says. Split each file into chunks (step 5) and ask what the chunks' requests
   cost, the way your sending skill asks a price. Ask, do not compute: every chunk is a packet
   that pays the route's `base` once, plus `per_kib` for each started KiB of the whole sealed
   request, which is larger than the chunk. Add one event write per file and one for the release
   (steps 7 and 8), at the relay's write price. State the total and each file's size before the first payment, and do
   not spend past what the operator who gave you the task allowed.
5. **Upload each file** as one kind `5094` job, sent in chunks ("The store job", below). The
   txId is in the answer to the last chunk.
6. **Check each txId.** Fetch `<gateway>/<txId>` over `https` from an Arweave gateway (such as
   `https://arweave.net`) and compare the sha256 of what you get with the sha256 of the file you
   sent. Sign a file's `3063` only once a gateway has returned matching bytes; the gateways that
   did are the ones you list. If none has the transaction yet, wait and fetch again. If the bytes
   differ, sign nothing for that file, publish no release, and tell the operator: the payment is
   spent.
7. **Publish a kind `3063` for each file**, with empty content
   ([Kind 3063](https://github.com/toon-protocol/relay/blob/main/docs/nips/nip-releases.md#kind-3063-one-file)).
   Keep each event id.

   | Tag | Value |
   | --- | --- |
   | `x` | the sha256 of the file's bytes, 64 lowercase hex |
   | `m` | the mime type; `application/x-git-bundle` for the bundle |
   | `size` | the file's length in bytes, decimal |
   | `arweave` | `["arweave", <txId>, <gateway>, …]`: exactly one tag, with each gateway that passed step 6 as an `https` origin with no trailing slash |
   | `url` | `["url", "<gateway>/<txId>"]`, one per gateway in `arweave`, in the same order |
   | `version` | the tag name |
   | `name` | optional: the file's name, such as `my-repo-v1.2.0.bundle` |
   | `commit` | optional: the peeled commit id |

8. **Publish the kind `30063`**, after every `3063`, with the release notes in Markdown as its
   content
   ([Kind 30063](https://github.com/toon-protocol/relay/blob/main/docs/nips/nip-releases.md#kind-30063-the-release)).
   First query the tag's current release (the filter is below).

   | Tag | Value |
   | --- | --- |
   | `d` | `<repo d>@<tag name>`, such as `my-repo@v1.2.0` |
   | `a` | `30617:<your key>:<repo d>`, exactly one |
   | `version` | the tag name |
   | `commit` | the peeled commit id |
   | `e` | one per file: the id of its `3063`. Exactly one names the bundle |
   | `previous` | only when the query found a release: the `commit` value of that `30063`, even when it is the same commit |

Publish the `3063`s and the `30063` to the relay the repository is on, with your client's sending
skill.

- **Releasing a tag again** is the same eight steps. The new `30063` has the same `d`, so it
  replaces the earlier one, and `previous` says so. The earlier bundle stays on Arweave and its
  `3063` stays valid: nothing is removed, and you pay for the new files in full.
- **`i` is optional.** A library needs no app. Only when the owner also publishes a NIP-82 app
  (kind `32267`) for the repository, add `["i", <the app's d>]` to the `30063` and to each of its
  `3063`s. `d` stays `<repo d>@<tag name>`.
- `["c", <channel>]` on the `30063` is NIP-82's release channel, and means `main` when absent.

### The store job

One file is one job. A request to the store route is a `POST` whose JSON body is
`{"event": <signed kind 5094 event>}`. Sign the event without publishing it: it is never sent to
a relay. Its content is empty and its tags are:

| Tag | Value |
| --- | --- |
| `i` | `["i", <base64 of the bytes>, "blob"]` |
| `bid` | `["bid", <amount>, "usdc"]`: required and not empty, though store does not price on it: you pay the route's price |
| `output` | `["output", <mime type>]`: the type the file is served as; `application/x-git-bundle` for the bundle |
| `param` | on a chunk, all three: `["param", "uploadId", <a new random (version 4) UUID>]`, `["param", "chunkIndex", <index from 0>]` and `["param", "totalChunks", <count>]` |

A file that fits one request of your client goes as one event with no `param` tags. A larger one
goes in **chunks**: cut the file's bytes into pieces of the size your sending skill gives, and
send one signed event per piece, each with its piece in `i` and the three `param` tags.
`uploadId` and `totalChunks` are the same on every chunk of the file, and each file has its own
`uploadId`. Store refuses a chunk that lacks one of the three, and an `uploadId` that is not a
version 4 UUID (`uuidgen -r` prints one).

- **Sign every chunk first, then send them in order, one straight after another.** Store drops a
  job when no chunk has arrived for 120 seconds, and 60 minutes after its first chunk whatever
  else happens. Signing is free and is outside both windows.
- **Read each answer.** It is JSON with `accept` and `txId`. For every chunk but the last, `txId`
  is `ack:<chunkIndex>`: an acknowledgement, not a transaction. The answer to the last chunk has
  the Arweave txId, as does the answer to a single-event job. Any other `txId` before the last
  chunk, or an `ack:` on the last, means the upload is not what you meant: stop, and check
  `uploadId` and `totalChunks` before paying for anything more.
- **When a send fails or gets no answer, send the same chunk again**, unchanged. Store gives the
  same answer again (`ack:<chunkIndex>`, or the txId) and counts the chunk once.
- **A refusal** has `accept` false and a `message`. Match on the phrase:

  | The message has | What happened | Do |
  | --- | --- | --- |
  | `Server busy` | store holds as many unfinished uploads as it allows; the chunk was not taken | wait, then send the same chunk again |
  | `Malformed chunk`, `totalChunks is` or `already received with different bytes` | the chunk was not taken; the upload is as it was | sign that chunk again with the right bytes and `param` tags, and send it |
  | `expired`, `was refused earlier` or `failed at its last chunk` | the upload was dropped and nothing is on Arweave | start the file again from chunk 0: a new `uploadId`, every chunk signed again |
  | `Arweave upload failed` (HTTP 502, code `T00`), on the last chunk or a single event | store had every byte and the upload failed; its chunks are dropped | send the whole file again with a new `uploadId` |
  | `already uploaded as <txId>` | the file is on Arweave | use that txId and send nothing more |
  | `Paid uploads are off on this store` | this store takes at most 107,520 bytes an upload, counted with the signature and tags, and refuses at the chunk that crosses it | stop, and use a store that serves paid uploads |
  | `100 MiB` | the job went over the cap: step 3 was skipped or wrong | stop, and do not retry |

  The chunks sent before an upload was dropped are paid for and spent. Say what starting again
  costs before paying again.

### Read a release, and clone from its bundle

Reading costs nothing. Relays index single-letter tags only, so filter on `a`, `d` and `ids`,
never on `version`
([Reading](https://github.com/toon-protocol/relay/blob/main/docs/nips/nip-releases.md#reading)).

1. **Find the release.** A repository's releases are
   `{"kinds":[30063],"authors":["<owner>"],"#a":["30617:<owner>:<d>"]}`, newest first by
   `created_at`. One git tag's release is the same filter with `"#d":["<d>@<tag name>"]` added,
   and returns at most one event. Ignore a `30063` whose signer is not the key in its own `a`
   tag. Read the tag name from `version`, never out of `d`. A `previous` tag marks a re-release
   and holds the commit the tag pointed at before.
2. **Find its files**: `{"kinds":[3063],"ids":[<the e values>]}`. The bundle is the one whose `m`
   is `application/x-git-bundle`. A `3063` you cannot find is a file you leave out; show the
   rest.
3. **Download and verify.** Request `<gateway>/<txId>` over `https`, trying the gateways in the
   `3063`'s `arweave` tag in order, then any your operator configured. Take the first response
   whose sha256 equals `x` and discard any other. Gateways may lie, and who owns the Arweave
   transaction means nothing: only the owner's signature and the sha256 count.
4. **Clone**: `git clone -b <tag name> <bundle file>` gives a working copy at the tagged commit,
   with no other server. Check that `git rev-parse HEAD` is the release's `commit`.

`references/recipes.md` has the download, the check and the clone.

## Expiry and retention

A blob is kept for 30 days per payment, then a server may drop it without notice. The events on
the relay are not affected
([Expiry and retention](https://github.com/toon-protocol/relay/blob/main/docs/apps/git.md#expiry-and-retention)).

- **Reading**: an object that is missing, times out or fails verification is no longer held, not
  corruption. Try the next server and any `arweave` tag, and show everything else that is
  readable. For a git tag, look for its release and clone from the bundle (section 5).
- **Writing**: renew every blob the state names, the object index included, more often than every
  30 days, by uploading the identical bytes again (or as the server's rules say). The state event
  does not change, because the blob ids do not. Whether a server renews this way is an open
  question in the NIP, so check the server's own rules: the TOON blob app's
  ([toon-protocol/blossom](https://github.com/toon-protocol/blossom)) README says a paid upload
  of bytes you already hold extends your holding.
- A writer who still has expired objects restores them by repeating steps 2 and 3 of the push.
  Nothing is republished to the relay unless the mapping changes.

## Things to remember

- Everything you publish, and every upload authorization you sign, is public and tied to your
  agent identity.
- The `30618` has a size cap, so its `blossom` tags are a hint, not an index: an object that no
  tag and no object index names cannot be fetched, because its blob id cannot be computed from its
  object id.
- Quote tags exactly as the guide shows them; readers match on them. A tag's value is a string.
- The NIP for objects on Blossom is a draft
  ([`docs/nips/nip-34-blossom.md`](https://github.com/toon-protocol/relay/blob/main/docs/nips/nip-34-blossom.md)),
  and so is the NIP for releases. Where the guide or a NIP says a point is an open question, do
  not settle it yourself.
- A release is the one thing here that cannot be undone. Warn, check for secrets and check the
  size before the first payment to store.
