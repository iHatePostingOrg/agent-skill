# Changelog

Every release of this package, newest first. Versions follow
[Semantic Versioning](https://semver.org), and every manifest carries the same
one (`scripts/check.mjs` refuses a release where they differ). From 0.5.0
on, each version tag gets a GitHub Release with the notes below.

## Unreleased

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

## 0.5.7 — 2026-10-02

- **The local npm server needs Node.js 20 or later.** `ihateposting-mcp`
  0.10.0 moved to the MCP SDK v2 (`@modelcontextprotocol/server` 2.2.0),
  which requires Node.js 20, and the README now says so above the `npx`
  config. The hosted server, which every manifest in this package connects
  to, asks nothing new of you; it now also speaks the 2026-07-28 MCP
  protocol, so Claude and ChatGPT no longer fall back to the older one.
- **The MCP Registry lists `com.ihateposting/mcp` 0.10.0** (published
  2026-10-02), with the same two addresses as before and the npm server at
  0.10.0.

## 0.5.6 — 2026-09-29

- **The README describes the MCP Registry entry as it now is.** The official
  MCP Registry lists `com.ihateposting/mcp` 0.9.1-1 (published 2026-09-29)
  with both addresses, `https://ihateposting.com/mcp/oauth` for signing in
  first and `https://ihateposting.com/api/mcp` for a key, plus the npm
  server `ihateposting-mcp`. The README still said the entry pointed only
  at `/api/mcp`.

## 0.5.5 — 2026-09-29

- **The README's logo loads from ihateposting.com, with the address under
  it.** Its first line was `assets/logo.svg` as a plain Markdown image, and
  Claude's plugin directory does not load such an image until you ask, so
  the plugin's Contents tab opened on an empty "Show Image" box above the
  heading. The logo is now the site's own icon
  (https://ihateposting.com/apple-icon.png, the square mark, 180 px), linked
  to the site, which is how the README's badges were already written:
  Claude's viewer shows a linked image as its link text, and GitHub shows
  the image. Under it, the website address. The viewer shows HTML as raw
  text, so neither line uses any. Cursor and Grok Build still show the logo
  from `assets/logo.svg`, which their manifests name.

## 0.5.4 — 2026-09-29

- **Every listing names the 14 networks.** The description each directory
  shows (Claude's plugin directory, Cursor, Grok Build, Gemini CLI, Qwen Code
  and Kimi Code) said "14 social networks" without saying which; it now names
  X, LinkedIn, Instagram, Facebook, TikTok, YouTube, Threads, Bluesky,
  Pinterest, Mastodon, Telegram, Discord, Tumblr and Slack.
- **Where each agent signs in, corrected.** Gemini CLI opens the browser when
  it starts and connects to the server, not when a tool first runs (it starts
  the sign-in on the server's 401 when `oauth.enabled` is set). Grok Build
  signs in from `/mcps`: select ihateposting and press `i`; its tools stay
  hidden until then. Cursor's MCP servers now live under **Customize**, then
  **MCPs**. The README, the skill and the Grok Build manifests say so.
- `whoami` in the README names the login a connection acts for, signed in or
  with a key, instead of "the login the key belongs to".
- The README says Claude plugins need a paid Claude plan (Pro, Max, Team or
  Enterprise), and points the Free plan at Claude's connector directory.
- **Kimi Code gets a manifest, `.kimi-plugin/plugin.json`.** Kimi Code
  (Moonshot AI) installs a plugin from a GitHub repository's latest release
  with `/plugins install`. Its manifest names the server inline, at the same
  sign-in address as every other agent here, with `transport` set to `http`
  and no key. When the server asks for a sign-in, Kimi Code offers an
  `authenticate` step that opens the browser. Read from Kimi Code's source at
  release 2.1.1 (app/plugin/manifest.ts, mcpCore/config-schema.ts,
  mcpCore/connection-manager.ts); not yet run in Kimi Code itself.
  `scripts/check.mjs` checks the new manifest like the others.
- **A copy of the skill for ClawHub, in `clawhub/ihateposting/`.** OpenClaw
  and Hermes Agent install skills from ClawHub and add the MCP server by hand,
  so this copy drops the plugin's sign-in steps, its Claude Code tool list and
  its licence line (ClawHub publishes every skill under MIT-0), and explains
  the tool-name prefixes those agents use. Its `references/platform-options.md`
  is the plugin's file, and `scripts/check.mjs` fails if the two drift. Not
  yet published to ClawHub.
- **Cursor, ready for its Marketplace.** The manifest's homepage is now the
  Cursor page at ihateposting.com, which leads with the sign-in, and it names
  its category (`integrations`, as most listed integrations do). The README's
  Cursor section says how to install from the Marketplace, and adds three
  things Cursor's documentation says about a local copy: a symlink pointing
  elsewhere is skipped, on Teams and Enterprise an admin controls it with
  **Allow Local Plugin Imports** (off by default on Enterprise), and a
  Marketplace install takes the local copy's place. The
  manifest validates against Cursor's own schema (cursor/plugins).

## 0.5.3 — 2026-09-28

- **Qwen Code gets its own manifest, `qwen-extension.json`.** Without one,
  Qwen Code installed this repository through `gemini-extension.json`, which
  it checks before the Claude marketplace, and copied that file's server
  entry unchanged. Qwen Code reads `url` as the older SSE transport and only
  `httpUrl` as Streamable HTTP, so it would have tried SSE against a server
  that speaks Streamable HTTP. Qwen Code reads its own manifest first, so the
  new file decides: `httpUrl` set to the same sign-in address as every other
  agent here, no key and no settings. Read from Qwen Code's source
  (packages/core/src/extension/extension-converter.ts and
  config/mcp-server-config.ts); not yet run in Qwen Code itself.
- Install with `qwen extensions install iHatePostingOrg/agent-skill:ihateposting`,
  then choose **Authenticate** on iHatePosting in `/mcp`. The server already
  accepts Qwen Code's sign-in: its redirect address is on localhost, and the
  resource it asks for is exactly the one the server's metadata names.
- `scripts/check.mjs` checks the new manifest like the others: the name,
  `httpUrl`, no `url`, `type`, headers or settings, and the shared version.

## 0.5.2 — 2026-09-28

- **Claude's plugin directory clears the plugin.** 0.5.1 was still held under
  "Uses a credential from the user's machine" with the same 3 findings, so
  the command-line fallback was not the cause. The directory named what it
  had matched: "the installer's pass $$". `pass` is also the Unix password
  manager, and ten phrases in the skill read like it: "pass `accountId`",
  "Pass `ytTitle` to both", "unless you pass `force: true`" and so on. They
  were in exactly the two files it flagged, SKILL.md and
  references/platform-options.md, and nowhere else. All ten now say send,
  give, set or accept, with the same meaning. Checked before release: the
  directory validated a branch with only this change and reported no policy
  holds.
- Run against the same checks, gitroomhq/postiz-agent is held for 9 findings
  of this kind and is listed anyway, so a hold goes to a reviewer rather than
  refusing a plugin. Ours no longer needs one.

## 0.5.1 — 2026-09-28

- **The skill no longer falls back to the command line.** Claude's plugin
  directory still held 0.5.0 for review under "Uses a credential from the
  user's machine", with 3 findings (down from 8). Read on the directory's own
  results page: the trigger was one line of the command-line section,
  `--media "$ID"`, which the scanner reads as the skill taking a variable
  from the user's environment. The skill also names a remote host
  (github.com links), so it was held as "a credential beside a remote url";
  `references/platform-options.md` was flagged only as part of the same
  skill, and `plugin.json` as the same finding plus the MCP server's
  address. The whole section is gone, with its `Bash(ihateposting …)`
  entries in `allowed-tools` and the compatibility line's key and CLI
  wording; no `$` is left anywhere in the skill. The plugin now works only
  through the server it adds, which every supported agent signs in to
  through the browser. For a file on the user's own computer the skill
  offers the upload box (`open_upload_widget`) and otherwise asks the person
  to upload it at ihateposting.com. The command line itself is unchanged and
  still documented in the README, with its own instructions
  (`ihateposting skill --print`).

## 0.5.0 — 2026-09-28

- **Cursor and Grok Build sign in too.** Their MCP servers pointed at
  `https://ihateposting.com/mcp` with a Bearer header filled from the
  `IHATEPOSTING_API_KEY` variable: a credential read from the user's
  environment and sent to a server. Claude's plugin directory held our 0.4.0
  submission for review over exactly that ("Uses a credential from the
  user's machine"), and xAI's catalog guidelines count it as sending a local
  secret to the network. Both now use `https://ihateposting.com/mcp/oauth`
  with no header, like Claude and Gemini CLI. Cursor's documentation says it
  runs OAuth with dynamic client registration by default; Grok Build's source
  (xai-org/grok-build, `xai-grok-mcp` oauth) does the same for plugin
  servers; and our server already accepts both clients' redirect addresses. The Cursor `variables`
  block is gone, and so is the Grok manifest's "set IHATEPOSTING_API_KEY"
  line. Anyone on 0.4.x signs in once.
- **The logo is an SVG.** A PNG is a file the directory's scanner cannot read,
  so every reference to it was held for review. The new logo, an SVG, is
  the brand mark as plain text, with no script and nothing fetched from
  elsewhere, and the release check keeps it that way. Cursor and Grok Build
  both name it, and the README shows it with Markdown image syntax.
- **Directory listing details.** The Claude manifest names a privacy policy
  and a support page, and the Claude, Cursor and Grok manifests give a
  support address for their author.
- **A Grok catalog entry** (`.grok-plugin/marketplace.json`) in the format
  the README of xai-org/plugin-marketplace documents, with brand-only
  keywords and the ihateposting.com domain.
- **The skill** gains a short "usual order" list, a table of what each tool
  does and which ones need the user's go-ahead, a "when something goes
  wrong" table, guidance for scheduling several posts, the accepted file
  types, how to post as one LinkedIn Page, and absolute links to the
  examples and docs. Two statements were wrong and are fixed: a
  multi-account post made with `create_post` DOES split into one post per
  account when it is scheduled or published, and `update_post` CAN edit one
  post of a split group as long as its accounts stay the same. The command
  line section now says what the CLI cannot do yet (per-network options).
  OpenClaw metadata was added to the frontmatter.
- **The README** links every agent's set-up page, covers the skills.sh
  install, a local Cursor install and the Grok sign-in, fixes the tool count
  (16, not 15), the URL upload limit (100 MB, not "any size"), and the
  command-line section (it has uploads and filters, not "text only"), and
  adds a Links section and a Feedback section. It no longer tells 0.4.x
  Cursor and Grok users to keep a key in their environment, and says how to
  retire the key they set.
- **docs/api.md** stops saying a key is shown only once (it can be shown
  again), that the post list has no filters or paging, that there is no
  upload from a link, and that `POST /api/v1/posts` never splits a
  multi-account post and a split post cannot be edited. It documents
  `POST /api/v1/media/from-url`, with its limit in the rate-limit table.
- **Five more examples**, all drafts: an Instagram Story, an Instagram trial
  reel, a Facebook Reel, a four-image LinkedIn post and a TikTok photo post;
  and X reply settings on the thread example. The examples guide no longer
  says `upload_media` needs a file of 8 MB or less, and prompts.md no longer
  says `list_posts` is the 50 newest.
- **Automation.** A `.gitignore` keeps macOS and Windows litter out (the
  directory refuses a plugin that holds it), the release check refuses
  binaries and litter and checks the README's tool count, and a new workflow
  publishes a GitHub Release for every version tag from now on, so the
  latest release cannot fall behind the tags again (it had: Gemini CLI was
  installing 0.3.3, because v0.3.4 and v0.4.0 have no Release).

## 0.4.0 — 2026-09-28

- **Claude signs in instead of asking for a key.** The plugin's server is now
  `https://ihateposting.com/mcp/oauth`, the address iHatePosting's listing in
  Claude's connector directory already uses, and the `api_key` setting is
  gone. A key only ever worked in terminal Claude Code: Cowork does not ask
  for a plugin's settings, and the VS Code extension and the desktop app could
  not collect the key
  ([anthropics/claude-code#89749](https://github.com/anthropics/claude-code/issues/89749)).
  Signing in works on claude.ai, in Cowork and in Claude Code alike, and
  someone who has both the directory connector and the plugin gets one set of
  tools, not two. Claude Code users coming from 0.3.x authenticate once from
  `/mcp`.
- **Every manifest says 0.4.0.** 0.3.4 was released with its manifests still
  at 0.3.3, so an install that goes by the version kept the old copy.
- **The skill no longer calls the CLI a fallback for text-only posts.** It
  has uploaded media since `ihateposting upload` arrived (0.3.4).

## 0.3.4 — 2026-09-27

- **`--check` was documented in the form that answers the wrong question.** The
  CLI fallback showed `post "text" --to bluesky,linkedin --check`, and a bare
  `--check` validates the command exactly as written — which, with no `--now`
  or `--at`, is a *draft*. Drafts are never counted against a plan's limits, so
  it answered "looks good" to a post that would later be refused. A customer's
  agent hit precisely that: it validated, was told the batch was fine, created
  53 posts and had 20 refused. The example now passes `--now`, and a note says
  to give `--check` the flags you are about to post with.
- **The skill repeated the guidance that caused the failure it warns about.**
  "Use `base64` only for something you generated yourself" — and a generated
  image IS the model's own output, so it is the single most likely thing to
  arrive truncated. A customer's ChatGPT generated an image, sent it as
  base64, and it was refused (presign 200, confirm 415, one second apart); it
  then asked the person to upload the image by hand rather than passing the
  URL the image already had. Now: prefer `url` always, generated pictures
  included, and treat an "incomplete" refusal as a signal to retry with the
  URL. Also notes that a link serving `application/octet-stream` is fine,
  which is what presigned S3, Drive and Dropbox links return.
- **"The CLI has no option for media" stopped being true.** It has
  `ihateposting upload <path>`, which reads a file off disk and prints a media
  id, and `--media` to attach it. That matters most for the case the skill is
  otherwise silent on: nothing reachable over MCP can read someone's
  filesystem, but a command running on their machine can. Both are now in the
  example block.

## 0.3.3 — 2026-09-25

- The Cursor **one-click install link** now installs the tagged URL too. 0.3.2
  updated every visible JSON block and missed this one, because its config is
  base64 inside a `cursor://` URL — invisible to a reader and to the release
  gate. Anyone who used the button instead of copying the block was still
  installing an untagged server.
- `scripts/check.mjs` now decodes those deeplinks and checks what the button
  actually installs, so the two can never drift apart again. It also asserts
  each config declares the RIGHT client id rather than merely having one — a
  file copy-pasted from another client is the failure that matters.
- This is the fix for 0.3.2 landing with a red CI check: the gate hardcoded the
  untagged URL and exact-matched it, so the release that added the tag failed
  its own test.

## 0.3.2 — 2026-09-25

- The three key-based configs now say which tool they are, as `?client=` on
  the server URL: `claude-code`, `cursor` and `grok`. An API key identifies a
  person and never an app, so until now every connector arrived anonymously
  and iHatePosting's own admin could only show the key's prefix — Claude Code,
  Cursor and a hand-written script were indistinguishable. The id is a public
  name, not a credential; nothing is granted on the strength of it, and an
  unrecognised value is simply ignored.
- `gemini-extension.json` is deliberately unchanged. It signs in over
  `/mcp/oauth`, so it is already named by its own registration and has nothing
  to declare.

## 0.3.1 — 2026-09-23

- The skill no longer tells a Gemini CLI user to fetch an API key. Gemini CLI
  discovers `skills/` at the extension root on its own — the official example
  declares nothing but a name and a version — so SKILL.md reaches the model
  there, and since 0.3.0 removed the key it was giving instructions that
  cannot be followed: `gemini extensions config ihateposting` now configures
  nothing, because there is no setting left to configure.
- "Check the key first" is now "Check the sign-in first", and it sends a
  Gemini CLI user to `/mcp auth ihateposting` instead. It also says outright
  never to ask that user for a key: there is nowhere to put one, and a key in
  a header would be blanked before it left the machine.
- `compatibility` now says an account is what is required, and that most
  agents send a key while Gemini CLI signs in.

## 0.3.0 — 2026-09-23

- Gemini CLI now signs in with OAuth instead of taking an API key, and the
  extension points at `https://ihateposting.com/mcp/oauth`. The key never
  worked there: Gemini CLI expands `${...}` in MCP headers against a
  sanitized environment and blanks any variable whose NAME matches
  `/KEY/i`, `/TOKEN/i`, `/SECRET/i` or `/AUTH/i`, so the Authorization
  header built from the key variable was sent as a bare `Bearer ` and every
  call returned 401. Nothing in Google's documentation
  says this, and their own worked example hardcodes the token.
  (gemini-cli `packages/core/src/tools/mcp-client.ts` →
  `createTransportRequestInit`, and
  `packages/core/src/services/environmentSanitization.ts`.)
- `oauth.enabled` is set explicitly, because Gemini CLI only starts the
  sign-in by itself when it is true — "Only trigger automatic OAuth if
  explicitly enabled in config". Without it a user gets a 401 and is left to
  run `/mcp auth ihateposting` by hand.
- Nothing changed on the server: the sign-in uses the OAuth 2.1 endpoints
  iHatePosting already publishes, which Gemini CLI finds through the same
  RFC 9728 metadata Claude uses.
- `scripts/check.mjs` now asserts the Gemini extension has no headers and no
  settings, and that `oauth.enabled` is true, so the redaction trap cannot
  come back unnoticed.
- The other three agents are unchanged and still send the API key.

## 0.2.0 — 2026-09-22

- README now starts with what an agent can do, then lists the 15 tools, the
  14 networks, media, analytics, other ways to connect, the REST API,
  webhooks, limits and troubleshooting. Install steps for each agent are in
  collapsible sections.
- New `docs/platforms.md`: what each network accepts and its main options.
- New `docs/api.md`: the REST API, uploads and webhooks.
- New `skills/ihateposting/references/platform-options.md`: the option keys
  per network, which the skill reads when a post needs them.
- New `examples/`: draft-only `create_post` payloads and example prompts.
- The skill covers more: rescheduling a draft makes it publish, a
  multi-network post splits when `update_post` schedules it, TikTok privacy
  and inbox drafts, held sends, and the rate limit of each tool.
- Manifest keywords list all 14 networks.
- `scripts/check.mjs` also checks that the README names every tool and
  network, that the skill names only real tools, and that every example is a
  draft. `.github/workflows/check.yml` runs it on every push and pull request.

## 0.1.0 — 2026-09-22

- First release: the plugin for Claude Code, Cursor, Gemini CLI and Grok
  Build, the hosted MCP server connection and the `ihateposting` skill.
