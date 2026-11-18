# Changelog

Every release of this package, newest first. Versions follow
[Semantic Versioning](https://semver.org), and every manifest carries the same
one (`scripts/check.mjs` refuses a release where they differ). From 0.5.0
on, each version tag gets a GitHub Release with the notes below.

This file starts at 0.6.0. The entries for 0.5.7 and older are unchanged in
[the copy at the v0.7.3 tag](https://github.com/iHatePostingOrg/agent-skill/blob/v0.7.3/CHANGELOG.md).

## 0.7.4 — 2026-11-18

- **A smaller plugin folder.** This file no longer carries the entries for
  0.5.7 and older, about 20 KB of text. They are unchanged at the v0.7.3 tag
  (link above). Every manifest now says 0.7.4.
- **A file can be deleted from the library.** The hosted server gains
  `delete_media`, and the API gains `DELETE /api/v1/media/{id}`, which removes
  one file for good. It is refused while a draft, scheduled or publishing post
  attaches the file or uses it as a cover or YouTube thumbnail, and the answer
  lists those posts. The tool tells an agent to ask the person first, never to
  choose files itself, and never to delete more than the person named. The
  full-library advice in both skills and in `docs/api.md` used to say that
  nothing on the API could delete media; it now offers `delete_media` for files
  the person chooses, and still names the library screen and the upload box.
  The README lists the tool (17 tools now). The hosted connector has it as soon
  as it is deployed; the npm package `ihateposting-mcp` gets it with its next
  release.
- **Frontmatter that Claude's plugin directory can read.** The directory began
  refusing a version whose skill frontmatter holds a `{ }` mapping on one
  line, because Claude Code and the directory's check can read such a line
  differently; it refused the version that added the storage-request advice
  below for that reason. The OpenClaw entry (an emoji and a link) is gone from
  both `skills/ihateposting/SKILL.md` and `clawhub/ihateposting/SKILL.md`, and
  the ClawHub copy's Hermes tag list is gone too: they were nested data, the
  skills read the same without them, and `metadata` is now text to text, as
  the Agent Skills specification has it. Descriptions and compatibility lines
  that hold brackets are in double quotes. `.codex-plugin/README.md` no longer
  writes the two image files' paths in backticks, which the directory read as
  something that could run them.
- **A full library can be topped up by asking for more.** The "Request more
  storage" button on the person's Media screen (and in New post's media
  picker) asks for a bigger library of 1, 2, 5 or 10 GB, and an admin approves
  it. A refusal for a full library now says so, `GET /api/v1/media` returns the
  person's latest request as `usage.request`, and both skills and
  `docs/api.md` tell an agent to offer the button. Nothing on the API or the
  MCP server can send the request. The hosted connector gives this advice as
  soon as it is deployed; the npm package `ihateposting-mcp` does from 0.12.9.

## 0.7.3 — 2026-10-20

- **A file bigger than the whole library has its own refusal.** A single file
  larger than the person's entire media library (500 MB on the Free plan and
  the 90-day trial) is refused with a sentence that names both sizes.
  Deleting cannot make room for it, so the skill now says to upload a smaller
  version instead of sending the person to free space — the opposite of what
  a full library needs. Added to both skills and to `docs/api.md`. The hosted
  connector gives the same advice with that refusal, and the npm package
  `ihateposting-mcp` does from its next release, 0.12.6.
- **Telegram's limits, measured.** iHatePosting now uploads the files to
  Telegram itself, so the limits are Telegram's limits for uploads: photos up
  to 10 MB (they were 5 MB), video up to 50 MB inside an album as well as
  alone (it was 20 MB in an album), and a new limit on the whole post —
  every file together, at most 50 MB. In `docs/platforms.md`.
- **The first Release since 0.7.1**, so it also carries 0.7.2, which never
  had one of its own: a full library names the screen where files can be
  deleted, `reschedule_post` refuses a failed post, the per-minute caps are
  120, and the command line's skill installs with `npx skills add`. The 0.7.2
  notes in `CHANGELOG.md` have the details.

## 0.7.2 — 2026-10-17

Committed to `main` on 2026-10-17; no tag or GitHub Release was made for it,
so its notes are here.

- **A full library has somewhere to go.** The refusal names the web address
  of the person's library screen, and the skill says to give them that
  address: nothing on the API deletes media. `open_upload_widget` is the
  other way in, with a delete button per file, and `list_media` carries each
  file's `sizeBytes`.
- **`reschedule_post` refuses a failed post.** A failed post has no upcoming
  slot to move; `retry_post` sends it again, re-queueing only the sends that
  failed.
- **The per-minute caps are 120, not 30.**
- **The command line's skill, installable by any agent.** `npx skills add
  iHatePostingOrg/agent-skill --skill ihateposting-cli` sets up
  `cli/ihateposting-cli/SKILL.md` for Claude Code, Cursor, Codex, GitHub
  Copilot and the other agents the open `skills` installer knows. It is the
  guidance `ihateposting skill` writes, for an agent that posts with the
  `ihateposting` command line. It sits outside `skills/`, so no plugin ships
  it.
- **VS Code with GitHub Copilot, in the README.** An **Install in VS Code**
  link and a `.vscode/mcp.json` block that add the hosted server at
  `https://ihateposting.com/mcp/oauth`; Copilot users sign in with their
  iHatePosting account in the browser, with no API key. This repository is
  the `repository` of iHatePosting's entry in the official MCP Registry,
  which GitHub reads to show the server in Copilot, so this README is what
  Copilot users see.

## 0.7.1 — 2026-10-09

How to change a scheduled post, said outright. An agent editing a scheduled
post sent `action: "draft"`, was refused, tried the same call eight times and
then moved to `reschedule_post`, which cannot change text, so the edit was
never made.

- **Changing a scheduled post.** Read it with `get_post`, then send
  `update_post` with `action: "schedule"` and its `scheduledLocal` date and
  time: it is changed and stays scheduled. `action: "draft"` on a scheduled
  post is refused, because it would take the post off the schedule, and the
  refusal now names the exact call to make. `reschedule_post` only moves a
  post's time. Added to both skills and to `docs/platforms.md`.
- **`get_platform_rules` needs no key.** It lists public facts, the same for
  everyone, so a client that has not signed in yet can read them. Needs the
  iHatePosting MCP server 0.12.1 (npm) or the hosted connector.

## 0.7.0 — 2026-10-05

An agent's three most common dead ends on iHatePosting now get a precise
answer instead of a bare refusal, and the skill and docs say how to read it.
One sentence in the skill said the opposite of what is now true (that
`validate_post` takes platform names only), so this is a minor release.

- **`validate_post` takes account ids.** Its `platforms` is now exactly
  `create_post`'s: a name checks every active account on that platform, an
  account id checks that one account. Agents that handed `validate_post`
  the same arguments as `create_post`, as the skill says to, were refused
  for the id. Needs the iHatePosting MCP server 0.12.0 (npm) or the hosted
  connector; `ihateposting post --to <account id> --check` works from CLI
  0.6.0.
- **An account id as an `options` or `overrides` key** is read as that
  account's platform. One customer's agent keyed YouTube's options by the
  account id and got only "Invalid key in record". Two keys for one platform
  are refused, saying options apply per platform.
- **A 404 on a post says which kind it is.** `post_deleted` with
  `deletedAt` when the post was deleted or removed (an agent that deleted
  three posts and read them back to check was told only "not found");
  `post_not_found` when no post in the account has that id, with
  `didYouMean` when the id is one of the user's with a few characters
  wrong. The skill says to confirm a suggested post with the user before
  acting on it.

## 0.6.0 — 2026-10-03

The iHatePosting server now checks what an agent sends instead of quietly
ignoring it, and the skill, its references and the docs describe that.
Several sentences here used to say the opposite, so this is a minor release.

- **Option names and values are checked.** A key a network does not read
  used to be saved and ignored: one customer's agent sent `madeForKids` five
  times and was refused each time for the `ytMadeForKids` it never set, and
  `privacy: "unlisted"` published a YouTube video publicly. Mastodon `direct`
  posted as public. Now such a key or value is refused with a 400, drafts
  included. The 400 names the key that was meant ("did you mean
  ytMadeForKids?") and lists the network's options. `get_platform_rules`
  lists every option with its allowed values, not only the required ones.
- **A draft is scheduled with `update_post`.** `reschedule_post` refuses a
  draft. It used to schedule one without the network checks, so a post could
  be armed that the publisher would only skip at send time. `update_post`
  with `action: "schedule"` runs the checks and splits the post per account.
- **Times come back in the owner's timezone too.** Every reply that carries
  `scheduledAt` (UTC) also carries `scheduledLocal`: date, time and timezone.
  `whoami` returns `ownerTimezone`, and `list_posts` `from` and `to` are whole
  days in that timezone.
- **Refused instead of quietly dropped or changed:**
  - a date sent without `action: "schedule"`, which was saved as a draft;
  - a date that does not exist, such as 2027-02-30, which rolled into March;
  - a media id that is not in the library;
  - an unknown TikTok audience word, which became private.
- **`validate_post` takes `create_post`'s arguments** (`options` and
  `overrides` in the same shape, which it used to strip) and fills a missing
  YouTube title the way `create_post` does, so the two answers agree.
- **A refused tool call is marked as an error** (`isError`), so a host or a
  workflow no longer reads a refused post as made.
- **Uploads by link go one at a time per account.** A second one waits up to
  20 seconds for its turn, then answers 429.
- The hosted server carries all of this; the local npm server gets the tool
  side in `ihateposting-mcp` 0.11.0. Every option value in the examples and
  the docs' samples (36 of them) is one the new checks accept.
