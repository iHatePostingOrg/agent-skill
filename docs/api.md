# iHatePosting REST API (v1)

The plugin in this repository talks to iHatePosting through its hosted MCP server. That server calls the REST API described here, using the key you give it. You can call the same API yourself from a script, a CI job or an automation tool.

- Base URL: `https://ihateposting.com`
- Every request and response body is JSON, except the analytics spreadsheet export.
- The API, the MCP server and webhooks are included on every plan.

## Contents

- [Authentication](#authentication)
- [Conventions](#conventions)
- [Rate limits](#rate-limits)
- [Endpoints](#endpoints)
- [Accounts and platform rules](#accounts-and-platform-rules)
- [Posts](#posts)
- [Pinterest boards](#pinterest-boards)
- [Media and uploads](#media-and-uploads)
- [Analytics](#analytics)
- [Webhooks](#webhooks)
- [What the API does not do](#what-the-api-does-not-do)

## Authentication

1. In iHatePosting, open **Settings → Developers** and create an API key.
2. Copy it. You can show it again later from the same page; iHatePosting keeps it encrypted for that. A key made before keys could be shown again (late September 2026) has no stored copy: the page says so, and regenerating gives you one that can be shown.
3. Send it on every request:

```
Authorization: Bearer pk_live_…
```

A key looks like `pk_live_` followed by 48 hex characters. You have one active key at a time: creating a new key revokes the old one, so update every integration that used it.

Each key belongs to one iHatePosting login. Every read and write is scoped to that login's own posts, accounts and media. An id that belongs to someone else behaves as if it does not exist.

A missing, malformed, revoked or unknown key gets `401` with an `error` sentence.

## Conventions

**Errors.** A failed request returns an HTTP error status and a body like `{ "error": "That time is in the past — pick a future slot." }`. Most of these sentences are written to be shown to a person as is; a few are short, such as `"invalid request"`. A post that is not there answers `404` with a sentence and a `code`: `post_deleted`, with `deletedAt`, when it was deleted or removed; `post_not_found` when no post in your account has that id. With a key, a `post_not_found` for an id that is one of yours with a few characters wrong also carries `didYouMean`: that post's `postId`, `status`, `createdAt`, `scheduledAt` and the start of its `text`.

**Dates and times.** Scheduling takes a wall-clock date and time, not a timestamp:

- `scheduledDate`: `YYYY-MM-DD`
- `scheduledTime`: `9:00 AM`, `12:30 PM` or 24-hour `17:00`

Both are read in the timezone set in **Settings → Scheduling**, which `GET /api/v1/accounts` returns as `account.timezone`. These are refused with `400`: a date that does not exist (such as `2027-02-30`), a time more than a minute in the past, and a date or time sent with any `action` other than `schedule`.

Responses give `scheduledAt` as a UTC ISO timestamp and, beside it, `scheduledLocal`: the same moment in that timezone, as `{ "date": "2026-10-04", "time": "12:40 PM", "timezone": "Asia/Kolkata" }`. Show people `scheduledLocal`.

**Post statuses:** `draft`, `scheduled`, `publishing`, `published`, `partial` (some platforms published, some did not), `failed`.

**Send statuses.** A post has one *target* (a send) per destination account. A target is `pending`, `publishing`, `published`, `failed` or `skipped`.

**Account statuses:** `active` or `needs_reauth`. An account that needs reconnecting is listed, but posts cannot be sent to it until you reconnect it on the Accounts page.

**Platform names:** `bluesky`, `x`, `linkedin`, `facebook`, `threads`, `mastodon`, `telegram`, `discord`, `tumblr`, `slack`, `instagram`, `pinterest`, `tiktok`, `youtube`.

## Rate limits

Limits count requests per iHatePosting login, not per key, in fixed 60-second windows. Going over returns `429` with an `error` sentence. Wait for the window to pass, then try again.

| Limit per minute | Applies to |
|---|---|
| 60, shared | `GET /api/v1/accounts`, `GET /api/v1/platforms` and `GET /api/v1/posts` together |
| 30 | `POST /api/v1/posts` |
| 60 | `POST /api/v1/posts/validate` |
| 600 | `GET /api/v1/posts/{id}` |
| 60 | `PATCH /api/v1/posts/{id}`, shared with saves you make in the iHatePosting app |
| 600 | `DELETE /api/v1/posts/{id}` |
| 30 | `POST /api/v1/posts/{id}/reschedule` |
| 15 | `POST /api/v1/posts/{id}/retry` |
| 60 | `GET /api/v1/pinterest/boards` |
| 120 | `GET /api/v1/media` |
| 30, shared | `POST /api/v1/media/presign` and `POST /api/media/multipart/create` together |
| 60 | `POST /api/v1/media/confirm` |
| 20 | `POST /api/v1/media/from-url` |
| 600 | `POST /api/media/multipart/parts`, `/complete` and `/abort` together |
| 60 | `GET /api/v1/analytics` |

## Endpoints

Every route below takes `Authorization: Bearer pk_live_…`. The last column names the MCP tool that calls the route, for when you are reading an agent's tool calls.

| Method | Path | What it does | MCP tool |
|---|---|---|---|
| GET | `/api/v1/accounts` | Your connected accounts, with their ids | `whoami`, `list_accounts` |
| GET | `/api/v1/platforms` | What each platform accepts, and every option it takes | `get_platform_rules` |
| POST | `/api/v1/posts/validate` | Checks a post against each platform's rules without creating anything | `validate_post` |
| POST | `/api/v1/posts` | Creates a post as a draft, scheduled for later, or sent now | `create_post` |
| GET | `/api/v1/posts` | Your posts with each send's status. `?status=` and `?from=`/`?to=` (scheduled date, inclusive whole days in your timezone), `?limit=` 1-200, `?cursor=` to page. Returns `total`, `returned`, `hasMore`, `nextCursor` | `list_posts` |
| GET | `/api/v1/posts/{id}` | One post in full: text, options, media, sends | `get_post` |
| PATCH | `/api/v1/posts/{id}` | Replaces a draft, scheduled or failed post | `update_post` |
| DELETE | `/api/v1/posts/{id}` | Removes a post from iHatePosting | `delete_post` |
| POST | `/api/v1/posts/{id}/reschedule` | Moves a scheduled post to a new date and time (a draft is refused) | `reschedule_post` |
| POST | `/api/v1/posts/{id}/retry` | Sends failed sends again | `retry_post` |
| GET | `/api/v1/pinterest/boards` | The boards a Pinterest account can pin to | `list_pinterest_boards` |
| GET | `/api/v1/media` | Your media library and storage use | `list_media` |
| DELETE | `/api/v1/media/{id}` | Permanently deletes one file from your library | `delete_media` |
| POST | `/api/v1/media/presign` | Checks a file and returns a one-time upload URL | `upload_media` |
| POST | `/api/v1/media/confirm` | Verifies an uploaded file and adds it to your library | `upload_media` |
| POST | `/api/v1/media/from-url` | Fetches a file from a public link and adds it to your library | `upload_media` |
| GET | `/api/v1/analytics` | How your posts and accounts performed | `get_analytics` |

Large video uploads use four more routes outside `/api/v1`, which also take the key: see [Large video: multipart upload](#large-video-multipart-upload).

## Accounts and platform rules

### GET /api/v1/accounts

Returns whose key this is and the accounts connected to that login. Removed accounts are left out.

```json
{
  "account": { "email": "you@example.com", "name": "Your Name", "timezone": "Europe/London" },
  "accounts": [
    { "id": "ACCOUNT_ID", "platform": "bluesky", "handle": "you.bsky.social",
      "displayName": "You", "nickname": null, "status": "active" }
  ]
}
```

Use an account `id` in `platforms` when creating a post to send to that one account rather than every account on the platform. `account.timezone` is the zone every `scheduledDate` and `scheduledTime` is read in.

### GET /api/v1/platforms

One entry per platform: `maxChars`, `mediaKinds`, `maxImages`, `requiresMedia`, `requiresVideo`, `requiredOptions` (each with a `field` and a `message`) and, where the platform takes video, `video` limits (`formats`, `minDurationSec`, `maxDurationSec`, `maxSizeBytes`).

`requiredOptions` comes from asking each platform's own publishing code what an empty post is missing, so it lists only options that are required.

`options` lists every option the platform takes, each with its `key`, `type`, `required`, a `description` and, where they apply, the allowed `values`, a `format` and the `default` used when it is left out. These are the only keys the API accepts for that platform: any other key, or a value outside `values`, is refused with `400` (see [Option checks](#option-checks)).

## Posts

### POST /api/v1/posts/validate

Runs the same per-platform checks the publisher runs before it sends, and creates nothing.

```json
{
  "text": "Shipping v2 today.",
  "targets": [
    { "platform": "bluesky" },
    { "platform": "youtube", "options": { "ytTitle": "Shipping v2" } }
  ],
  "mediaIds": ["MEDIA_ID"]
}
```

- `targets`: one entry per platform, each with an optional `contentOverride` (different text for that platform) and `options`.
- `platforms`: instead of `targets`, the field create takes: platform names, account ids from `GET /api/v1/accounts`, or both. A name checks every active account on that platform; an account id checks that one account. Send `platforms` or `targets`, not both. An id that is none of your accounts is reported under `account` with code `unresolved`.
- `options` and `overrides`: create's per-platform maps, folded into the targets. A target's own values win.
- `mediaIds`: up to 20 ids from your library, in attach order. An id that is not in your library is refused with `400`, as on create.
- Requests larger than 512 KB are refused with `413`.

The answer is `{ "ok": true, "issues": {} }` when nothing is wrong. Otherwise `issues` maps each platform to a list of `{ code, message, field?, severity? }`, and `ok` is `false` when any issue blocks the post. An issue with `severity: "warn"` is advice and does not stop the post. It also reports a platform with no connected account (`no_account`) or whose account needs reconnecting (`account_signed_out`), with the reason when iHatePosting knows it, and every option a platform would refuse (see [Option checks](#option-checks)).

Validation fills the options that creating fills from your text when you leave them out (a YouTube title and tags, a Pinterest title and link, Tumblr tags), so both answers agree.

### POST /api/v1/posts

```json
{
  "text": "Shipping v2 today. Changelog in the replies.",
  "platforms": ["bluesky", "linkedin"],
  "action": "draft"
}
```

| Field | Required | Notes |
|---|---|---|
| `text` | yes | Up to 65,000 characters. Cannot be empty. |
| `platforms` | yes | Platform names, account ids from `GET /api/v1/accounts`, or both. A platform name targets every active account on that platform. |
| `action` | yes | `draft`, `schedule` or `now`. There is no default: leaving it out returns `400`. `now` and `schedule` publish to real audiences. |
| `scheduledDate`, `scheduledTime` | with `schedule` | See [Conventions](#conventions). |
| `options` | no | Per-platform settings, keyed by platform name, for example `{ "pinterest": { "boardId": "BOARD_ID" } }`. Keys and values are checked; see [Option checks](#option-checks). |
| `overrides` | no | Different text for one platform, keyed by platform name. |
| `mediaIds` | no | Up to 20 library ids, in attach order. An id that is not in your library is refused with `400`, naming it under `unknownMediaIds`. |

Response `201`:

```json
{
  "post": {
    "id": "POST_ID", "status": "draft", "scheduledAt": null,
    "targets": [{ "id": "TARGET_ID", "platform": "bluesky", "socialAccountId": "ACCOUNT_ID", "status": "pending" }]
  },
  "unresolved": ["linkedin"]
}
```

`unresolved` lists anything in `platforms` that matched no active account. It is always present, and empty when everything matched. If nothing matches at all, the request fails with `400`.

A post sent with `now` is stored as `scheduled` for the current moment and picked up by the publisher straight away.

**Refusals.** A `now` or `schedule` request is refused when:

- the post breaks a platform's rules (`400`, with the reason; the same checks as `/validate`)
- an Instagram handle you tagged or invited as a collaborator is one Instagram says it cannot tag (`400`)
- your 90-day free trial has ended (`403`; drafts can still be saved). Paid plans are not on sale yet, and until they are, this API check and the Free plan check below are switched off. The publisher still skips sends for an account whose trial has ended, and moves its scheduled posts back to drafts.
- it would go over your X post caps, which count per day and per month (30 a month on the free trial) (`403`, and the message names the cap)
- on the Free plan, a `schedule` request would go over the plan's monthly allowance of scheduled posts (`403`)

A draft skips those checks, with one exception: unless you are on a paid Pro plan, a post to X whose X text contains a link is refused (`403`) even as a draft. That includes the free trial. Use `overrides.x` to send X a version without the link.

### Option checks

Every request that takes `options` (create, validate and PATCH, drafts included) checks them against `options` in `GET /api/v1/platforms`:

- A key the platform does not read is refused with `400`. The `error` suggests the key you most likely meant, for example `options.youtube.madeForKids is not a YouTube option — did you mean ytMadeForKids?`, and lists that platform's options.
- A value outside the allowed `values`, or of the wrong type, is refused the same way. A true/false option takes JSON `true` or `false`, not the text `"true"`.
- Every problem is named in one answer, with a machine-readable `issues` map beside the `error`.
- `options` and `overrides` are keyed by platform name. An account id from `GET /api/v1/accounts` used as the key is read as that account's platform; two keys for one platform (the name and an id, or two accounts' ids) are refused with `400`, because options apply per platform, not per account.
- On PATCH, options already stored on the post (as `GET /api/v1/posts/{id}` shows them) are accepted back unchanged, so a read-then-write round trip never fails on an older key.

### GET /api/v1/posts

Your posts, 50 to a page by default (`?limit=` 1 to 200). Filter with `?status=` and `?from=`/`?to=` (the scheduled date, inclusive whole days in your timezone), and page with `?cursor=` set to the previous page's `nextCursor`, exactly as given and with the same filters. With a date filter or `status=scheduled` the list runs in calendar order, earliest first; otherwise it is newest created first. The reply carries `total` (every post matching the filter), `returned`, `hasMore` and `nextCursor`, so count from `total`, never from the page. Each post has `id`, `baseContent`, `status`, `scheduledAt`, `scheduledLocal`, `publishedAt` and `targets`, where each target has `id`, `platform`, `status`, `externalUrl` (the live post, once published) and `error`. Deleted posts are left out.

### GET /api/v1/posts/{id}

The full post: `baseContent`, `status`, `scheduledAt`, `scheduledLocal`, `batchId`, each target's `socialAccountId`, `platform`, `contentOverride`, `options`, `status`, `externalUrl`, `error` and `notice` (something worth knowing about a send that did publish), and the attached `media` in order. `siblingCount` says how many other posts were saved together with this one (see PATCH below).

### PATCH /api/v1/posts/{id}

Replaces a `draft`, `scheduled` or `failed` post. The body is the whole post, not a partial update. `baseContent`, `accountIds` and `action` are required, and any options, overrides or media you leave out are removed. Read the post first and send back the full set.

The field names differ from creating:

```json
{
  "baseContent": "Shipping v2 today.",
  "accountIds": ["ACCOUNT_ID_1", "ACCOUNT_ID_2"],
  "action": "draft",
  "options": {},
  "overrides": {},
  "mediaIds": []
}
```

- `accountIds` takes account ids only, not platform names.
- `scheduledDate` and `scheduledTime` work as they do on create.
- A scheduled post cannot be turned back into a draft (`409`). Reschedule it, or delete it.
- Published, partly published and publishing posts cannot be edited (`409`).

**Posts to several accounts split when they are scheduled.** A draft to three accounts is one post. When a PATCH schedules it or sends it now, it becomes one post per account, sharing a `batchId`. The response is `{ "ok": true, "posts": 3, "batchId": "…", "scheduledAt": "…", "scheduledLocal": { … }, "rows": [{ "postId": "…", "platforms": ["…"] }], "warnings": [] }`, where `rows` names each post and the platforms it carries. After that:

- PATCH on one of those posts can change its text, options and media, as long as you send that post's own `accountIds`. Adding or swapping an account is refused with `409`, because that would change the group through one row of it; edit the group in the iHatePosting app instead.
- Reschedule and delete act on the one post you name, not the group.

`POST /api/v1/posts` splits the same way: a post to several accounts created with `action` `schedule` or `now` becomes one post per account, listed under `posts` with a shared `batchId`. A draft stays one post.

### DELETE /api/v1/posts/{id}

Removes the post from iHatePosting. Deleting a scheduled post stops it from going out.

Deleting never removes anything from the social network. A post that has already published (`published` or `partial`) is refused with `409` and `"needsForce": true`, unless you add `?force=1`. With `force=1` only iHatePosting's record is removed, and the post stays live on the platform. A post that is `publishing` right now cannot be deleted, forced or not.

The answer is `{ "ok": true, "platformsRemoved": ["youtube"] }`. When the post was one send of a group (a shared `batchId`), it also carries `stillScheduled`, the group's other sends that will still go out, with their `scheduledAt` and `scheduledLocal`, and `otherSends`, the group's sends in any other status.

### POST /api/v1/posts/{id}/reschedule

```json
{ "scheduledDate": "2026-10-01", "scheduledTime": "9:00 AM" }
```

Works on `scheduled` posts. It changes only the time and returns `{ "ok": true, "scheduledAt": "…", "scheduledLocal": { … } }`. The trial end, the Free plan's scheduling allowance and the X post caps described under create apply here.

**A draft is refused with `409`.** Schedule a draft with `PATCH /api/v1/posts/{id}` and `action` `schedule`: that runs the platform checks create runs, and splits a post to several accounts into one post per account. (In the iHatePosting app, moving a draft on the calendar still schedules it.)

### POST /api/v1/posts/{id}/retry

```json
{ "targetId": "TARGET_ID" }
```

Sends a post's failed sends again. Leave out `targetId` to retry every failed send on the post. Target ids appear in `GET /api/v1/posts` and in the create response. Sends that published are never re-sent.

Returns `{ "ok": true, "retried": 1 }`. Returns `409` when nothing on the post failed, or when every failed send's account needs reconnecting or was removed (the message says what to do). A send that iHatePosting's own checks `skipped` is not retried either: the `409` gives the reason it was skipped, and the fix is a PATCH, which checks the post again. If only some of those accounts are affected, the other sends are retried. Returns `403` after the free trial has ended.

## Pinterest boards

### GET /api/v1/pinterest/boards?accountId=ACCOUNT_ID

Pinterest needs `options.pinterest.boardId`, and a board id cannot be guessed. This returns `{ "boards": [{ "id": "…", "name": "…" }], "accountId": "…", "handle": "…" }`, with up to the first 100 boards Pinterest lists.

- `accountId` picks which Pinterest account's boards to list. Without it, you get the most recently connected Pinterest account. Boards belong to one account, and a pin to another account's board fails.
- When there is no Pinterest account, or Pinterest refuses the lookup, the answer is still `200`, with an empty `boards` list and an `error` sentence.
- Successful answers are cached for 10 minutes, so a board you just made may take that long to appear.

## Media and uploads

### What you can upload

| Kind | Types | Largest file |
|---|---|---|
| Image | `image/jpeg`, `image/png`, `image/webp`, `image/gif` | 25 MB |
| Video | `video/mp4`, `video/quicktime`, `video/webm` | 512 MB with one PUT; 2,000 MB with a multipart upload |

These are iHatePosting's limits for storing a file. Each platform has its own limits too, which apply when a post is checked (see `video.maxSizeBytes` in `GET /api/v1/platforms`).

**Storage quota.** Your whole library counts against a quota: 500 MB in total on the Free plan and on the 90-day free trial. `GET /api/v1/media` returns your `usage.usedBytes` and `usage.quotaBytes`, and `usage.request`: the person's latest request for more storage while it still matters (a pending one, or one decided in the last two weeks), else `null`. It has `status` (`pending`, `approved` or `declined`), `requestedMb`, `grantedMb`, `createdAt` and `decidedAt`. An upload that would go over is refused with `413`, and the sentence names the web address of the library screen where a file can be deleted, or more storage requested. To free space, `DELETE /api/v1/media/{id}` removes one file, but only a file the person has chosen: `GET /api/v1/media` carries each file's `sizeBytes`, so show them the few largest and ask which they want gone. They can also delete files on that screen, so give them the address too. The same screen has a "Request more storage" button: they ask for a bigger library (1, 2, 5 or 10 GB), an admin approves it, and `usage.quotaBytes` grows. There is no request endpoint on this API: offer the button, do not look for a call. A single file bigger than the whole quota is refused with `413` too, with a sentence of its own: deleting cannot make room for it, so use a smaller file, or have the person request a bigger library.

### Three ways to upload

| Route | Size | Needs |
|---|---|---|
| MCP tool `upload_media` with `url`, or `POST /api/v1/media/from-url` | Up to 100 MB; images up to 25 MB | A public link to the file itself |
| MCP tool `upload_media` with `base64` | Up to 8 MB, sent as base64 in the tool call — truncates, so never for a chat attachment | Nothing extra; the tool does all three steps for the agent |
| MCP tool `open_upload_widget` | Whatever the browser will send | A host that renders MCP Apps widgets (Claude, ChatGPT) |
| CLI `ihateposting upload <file>` | Up to 512 MB in one request | A shell and the file on disk |
| `presign` → PUT → `confirm` | Images up to 25 MB, video up to 512 MB | A client that can PUT a file |
| Multipart | Video up to 2,000 MB | A client that can PUT parts and read each part's `ETag` response header |

### GET /api/v1/media

Every file in your library, newest first, with `id`, `kind`, `mime`, `width`, `height`, `durationSec`, `sizeBytes`, `altText`, `storageKey`, `createdAt`, a `url` and a `thumbUrl`, plus a `usage` object for the whole library. The `url` is a public link to the stored file: treat it as shareable, and keep it out of logs you would not publish. There is no paging.

### DELETE /api/v1/media/{id}

Permanently deletes one file from your library, by its `id` from `GET /api/v1/media`. **It cannot be undone:** the library entry and its stored copy are removed, the storage is free again straight away, and the file has to be uploaded again to come back. One file per call, so ask the person first and name the file, and never delete files to tidy up or beyond what they named.

The answer is `{ "ok": true }`.

A file is refused with `409` while a draft, scheduled or publishing post attaches it, or uses it as its cover or YouTube thumbnail. Nothing is deleted, and the answer lists those posts, up to 20 of them:

```json
{
  "error": "This file is attached to 1 upcoming post — remove it from that post first.",
  "posts": [
    { "id": "…", "text": "Launch day thread", "status": "scheduled", "scheduledAt": "2027-06-01T09:00:00.000Z", "platforms": ["bluesky", "mastodon"], "batchId": null }
  ]
}
```

Take the file out of those posts with `PATCH /api/v1/posts/{id}`, or remove the posts with `DELETE /api/v1/posts/{id}`, only if the person asks, then call this again. A cover or thumbnail refusal reads "This file is the cover or thumbnail on 1 upcoming post — remove it there first." A post that has already gone out does not block the delete and is not affected: its network keeps its own copy.

`404` with `{ "error": "not found" }` means no file with that id is in your library. That is also the answer when the file was already deleted, so a repeat call is a `404`: check `GET /api/v1/media` and do not retry. Another account's file answers `404` as well.

### Upload from a link

```
POST /api/v1/media/from-url
{ "url": "https://example.com/launch.mp4", "filename": "launch.mp4", "altText": "Product demo, 40 seconds" }
```

We fetch the file ourselves and run the same checks as confirm. It can be an image, a video, or a PDF for a LinkedIn document post. `url` is required (up to 2,048 characters); `filename` (up to 200) and `altText` (up to 1,000) are optional. The answer is the same as confirm's: `201` and `{ "asset": { "id": "MEDIA_ID", … } }`. A link that cannot be reached, needs a sign-in or serves an empty file gets `400` with the reason; the wrong kind of file gets `415`, and one that is too large gets `413`. A file still arriving after 60 seconds, or one whose download breaks off, gets `504`, and nothing is saved. Up to 20 of these a minute.

Links are fetched one at a time per account, and only a few at once across the server. A request waits up to 20 seconds for its turn, then gets `429` with `Retry-After: 5`, and nothing is saved. Send uploads one after another rather than all at once.

### Upload with presign, PUT and confirm

1. **Ask for an upload URL.**

   ```
   POST /api/v1/media/presign
   { "filename": "launch.mp4", "mime": "video/mp4", "sizeBytes": 48210331 }
   ```

   The answer is `{ "uploadUrl", "storageKey", "url", "kind" }`. The type, the declared size and your quota are checked here. A file over its kind's limit gets `413`. A video over 512 MB but within 2,000 MB gets `400` with `"useMultipart": true`.

2. **PUT the file** to `uploadUrl` with a `Content-Type` header equal to the `mime` you declared. Do not send your API key to this URL: it points at storage, and the signature in the URL is the permission. The URL expires after 10 minutes.

3. **Confirm it.**

   ```
   POST /api/v1/media/confirm
   { "storageKey": "…", "mime": "video/mp4", "label": "launch.mp4", "altText": "Product demo, 40 seconds" }
   ```

   `label` is required: a name for the file, up to 200 characters. `altText` is optional, up to 1,000 characters. Confirm checks the real size against the limits and your quota, and checks that the file's first bytes match its declared kind. A file that fails any check is deleted and refused. On success you get `201` and `{ "asset": { "id": "MEDIA_ID", … } }`. Put that `id` in `mediaIds`.

### Large video: multipart upload

For video over 512 MB, up to 2,000 MB. These routes live outside `/api/v1` and take the same `Authorization: Bearer pk_live_…` header.

1. `POST /api/media/multipart/create` with `{ "filename", "mime", "sizeBytes" }`. The checks are the same as presign. The answer is `{ "storageKey", "uploadId", "partBytes", "url", "kind" }`. `partBytes` is the part size to cut the file into (8 MB).
2. `POST /api/media/multipart/parts` with `{ "storageKey", "uploadId", "partNumbers": [1, 2, 3] }`, at most 100 part numbers per call. The answer is `{ "urls": [{ "partNumber", "url" }] }`. Each URL is valid for one hour.
3. PUT each part to its URL. Keep the `ETag` header from each response.
4. `POST /api/media/multipart/complete` with `{ "storageKey", "uploadId", "parts": [{ "PartNumber": 1, "ETag": "…" }] }`. A `409` means the parts did not assemble. Start that file again.
5. `POST /api/v1/media/confirm` as above.

If you give up part-way, `POST /api/media/multipart/abort` with `{ "storageKey", "uploadId" }` discards the parts.

## Analytics

### GET /api/v1/analytics

| Parameter | Values |
|---|---|
| `range` | `7d`, `15d`, `30d` (default), `90d`, `12m`, `all` |
| `format` | `xlsx` returns a spreadsheet file instead of JSON |
| `account` | With `format=xlsx`, limits the spreadsheet to one account id |

The JSON answer has one entry in `channels` per measured account, with its KPIs, a daily trend, top posts, audience figures and posting-time bands. `overview` gives the number of posts published, the top posts and posting-time coverage across those channels. `rangeSince` is the first day covered. For `all`, that is the earliest day iHatePosting has a record for, not the day the account was created. `unmeasuredPlatforms` names connected platforms that analytics leaves out because iHatePosting gets no post numbers for them. Two examples: Telegram has no per-post stats, and LinkedIn is left out when only a personal profile is connected (LinkedIn Pages are measured).

Analytics is the same on every plan, including the 12-month and all-time ranges and the spreadsheet export.

## Webhooks

Webhooks tell your own endpoint, or Zapier, Make or n8n, when a post finishes publishing. Step-by-step setup for those three tools: [Connect iHatePosting to Zapier, Make or n8n](https://ihateposting.com/guides/connect-ihateposting-to-zapier-make-n8n).

### Setting one up

Webhooks are managed in the browser, in **Settings → Webhooks**, not through the API key. You can have up to 10.

- The endpoint must be a public `https://` URL. Localhost and private addresses are refused.
- **Events:** `post.published`, `post.partial` and `post.failed`. A webhook made in Settings receives all three. Switch on `X-iHatePosting-Event` or the `event` field if you only care about some.
- **Accounts:** optionally pick which connected accounts a webhook covers. With none picked, it covers all of them. A scoped webhook fires when a post went to any of its accounts, and its payload includes only the sends to those accounts.
- The signing secret (`whsec_…`) is shown once, when you create the webhook. Editing the URL keeps the secret. Removing the webhook destroys it.
- **Send test** delivers a sample payload straight away, signed the same way as a real one, so you can build against it first.

### When deliveries happen

A post fires its event once, when it first reaches `published`, `partial` or `failed`. If you retry a failed send, the post settles again and fires again.

### The request

```
POST <your URL>
Content-Type: application/json
User-Agent: iHatePosting-Webhooks/1.0
X-iHatePosting-Event: post.partial
X-iHatePosting-Delivery: whd_…
X-iHatePosting-Signature: sha256=<hex>
```

```json
{
  "id": "whd_…",
  "event": "post.partial",
  "createdAt": "2026-10-01T09:00:04.000Z",
  "data": {
    "post": {
      "id": "POST_ID",
      "status": "partial",
      "content": "Shipping v2 today.",
      "scheduledAt": "2026-10-01T09:00:00.000Z",
      "publishedAt": "2026-10-01T09:00:03.000Z",
      "targets": [
        { "platform": "bluesky", "status": "published", "url": "https://bsky.app/…", "error": null },
        { "platform": "linkedin", "status": "failed", "url": null, "error": "…" }
      ]
    }
  }
}
```

- `targets` is always a list. `url` is null until the platform returns one, and `error` is null unless that send failed. The error is a readable sentence, not raw diagnostics.
- Test deliveries carry an extra `X-iHatePosting-Test: true` header, and `data.post.id` is `"sample"`.

### Verifying the signature

`X-iHatePosting-Signature` is `sha256=` followed by the hex HMAC-SHA256 of the raw request body, keyed with your `whsec_` secret. Compute it over the exact bytes you received, before parsing the JSON:

```js
import { createHmac, timingSafeEqual } from "node:crypto";

function isFromIHatePosting(rawBody, signatureHeader, secret) {
  const expected = "sha256=" + createHmac("sha256", secret).update(rawBody).digest("hex");
  const a = Buffer.from(expected);
  const b = Buffer.from(signatureHeader ?? "");
  return a.length === b.length && timingSafeEqual(a, b);
}
```

### Retries and dedupe

- Any `2xx` answer counts as delivered. Any other status, no answer within 15 seconds, or a redirect counts as a failed attempt. Redirects are not followed.
- A failed delivery is tried up to 5 times, with an exponentially growing wait that starts at 10 seconds.
- `id`, which equals the `X-iHatePosting-Delivery` header, stays the same across those attempts. Store it and ignore a delivery you have already handled.
- After 20 deliveries in a row fail, the webhook is switched off. Turn it back on in **Settings → Webhooks** once your endpoint works.

## What the API does not do

So that nothing here surprises you later:

- Creating, rotating and revoking API keys, and managing webhooks, happen in the browser only.
- There is no per-post analytics endpoint. Analytics is per account, over a date range.
- You cannot turn a scheduled post back into a draft. Delete it, or reschedule it.
- Each call is one submission; there is no batch create. A scheduled or sent post to several accounts is stored as one post per account.
