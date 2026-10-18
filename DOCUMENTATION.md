# TuTu — Project Documentation

> Complete 5-page engineering documentation. Part of the Alivelyyy coding-history dossier (generated 2026-10-18).

## TuTu

> *TuTu is a private, same-day snapshot of a working production Discord bot: an operator's ("snoww. (falcon)" / "snow.ded") tuned build of the open-source `discord-js-bot` v5.5.0 template, uploaded with logs, in-tree credentials, and the upstream bot identity — which Alive rebranded as TuTu and used as his first deep read of a 155-file production codebase, adding his own `TIMER` command family and presence "Alive On Top".*

| Fact | Value |
|---|---|
| GitHub URL | https://github.com/Alivelyyy/TuTu |
| Visibility | Private |
| Created / last pushed | 2025-03-15 → 2025-03-15 |
| Primary language | JavaScript |
| All languages | JavaScript (100% — 139 `.js`, 6 `.json`, 5 extensionless, 1 each `.md`/`.yaml`/`.yml`/`.example`/`.log`) |
| Total files | 155 |
| Total commits | 4 — all "Add files via upload", same day |
| Live site | Not deployed (long-running bot process, per `.replit`/`docker-compose.yml`) |
| Category | Discord bot (multipurpose: moderation / invite tracking / XP stats / giveaways + timers) |

### 📄 Page 1 — Overview & Purpose

#### What it is — and the provenance evidence that pins it down

TuTu's repository description is disarmingly literal: **"Clone of Falcon Bot"**. The tree confirms it. `package.json` still carries the popular open-source **Saiteja Madha `discord-js-bot` template, v5.5.0** (`"name": "discord-js-bot", "version": "5.5.0"`, npm script `docker build -t saitejamadha/discord-js-bot:5.5.0 .`), but the runtime evidence inside the repo belongs to someone else's *deployment* of that template rather than a stock checkout: `logs/combined-2025.3.15.log` (1,545 lines from a single day) contains 28 × `"Logged in as D I L W A L E#5948! (1350016735599919164) // made by snow.ded "` ready-lines, `snoww. (falcon) >>> Loading commands...` banners, and hostnames/paths (`71b139fcc73d`, `/home/runner/workspace/node_modules/...`) generated inside the upstream operator's workspace. In short: he received a friend's fully configured, mid-production workspace — config, database URI, API keys, even a live run log — renamed it **TuTu**, and published it as a learning artifact.

On top of that inherited core, the fingerprint of Alive's own edits is small but unmistakable:

- `package.json` — `"author": "Alive"` overrides the template.
- `README.md` — rewritten in his voice, ending "*Created with ❤️ by Alive*", bot renamed "**TuTu - Advanced Discord Bot**".
- `src/structures/CommandCategory.js:19-21` — a new `TIMER` category injected, with hand-edit artefacts in the surrounding broken indentation (lines 26-31).
- `src/commands/timer/` — three brand-new files (`tstart.js`, `tend.js`, `timerStore.js`).
- `config.js` — `PRESENCE.MESSAGE: "Alive On Top"`, prefix `-`, `OWNER_IDS: ["1304080189029875753"]`, test guild `1280924204459364435`.

#### The problem it solves and intended users

At face value, TuTu is a **server-operations bot**: kick/ban/timeout/softban moderation, per-guild auto-moderation with strike escalation, invite credit tracking, message-based XP/level stats, and reaction-based giveaways. Its dossier value is what it demonstrates: opening a 150+ file event/command/handler/schema codebase, tracing loader and config contract, debugging failure modes from logs, extending the registry — the classic "grow up inside somebody else's architecture" phase before writing his own.

#### What makes it notable (honestly)

Three things: (1) it is the **starting node of Alive's Discord-stack era** — created the same day (2025-03-15) as `Sentinel`, after which he graduates to writing bots from scratch (`Chiku`, `Mimi`, `Encore`); (2) it is *extraordinarily* well-preserved provenance — the committed log, credentials, and attribution strings make it possible to reconstruct exactly what was borrowed, changed, and broken; (3) it shows early habits that persist later — per-guild Mongo settings, event-driven design, strict command validation.

#### Evolution from git history

| Commit (GITLOG, all 2025-03-15) | Message | Note |
|---|---|---|
| 1 | `Add files via upload` | — |
| 2 | `Add files via upload` | — |
| 3 | `Add files via upload` | Timer family / config edits |
| 4 | `Add files via upload` | Frozen same day |

Four identical upload-style commits, zero follow-up — the repo is a frozen single-day artifact, not an evolved product.

#### README marketing copy (quoted)

- "*A powerful Discord bot built with discord.js v14*" (opening line).
- "*🛡️ **Moderation**: Complete moderation suite with kick, ban, mute commands*".
- "*🤖 **Auto-Moderation**: Automatic content filtering and raid protection*".
- "*🎉 **Giveaways**: Create and manage server giveaways*".

### 📄 Page 2 — Technology Stack & Architecture

#### Runtime and dependency stack (exact versions from `package.json`)

| Layer | Dependency | Version | Role |
|---|---|---|---|
| Bot API | `discord.js` | ^14.11.0 | Gateway intents, slash commands, embeds |
| Database | `mongoose` | ^8.1.1 | Mongodb ODM; `strictQuery` set in `src/database/mongoose.js` |
| Session store | `connect-mongo` | ^5.1.0 | Dashboard sessions (dashboard absent here) |
| Giveaways | `discord-giveaways` | ^6.0.1 | Full lifecycle manager |
| Audio (inactive) | `lavaclient` ^4.1.1, `@lavaclient/queue` ^2.1.1, `@lavaclient/spotify` ^3.1.0 | — | Lavalink client wiring in `src/handlers/lavaclient.js` |
| Web framework (inactive) | `express` ^4.18.2, `express-session` ^1.18.0, `ejs` ^3.1.9 | — | bot.js requires `@root/dashboard/app` when enabled; folder absent here |
| Utility belt | `moment` ^2.30.1, `pretty-ms` ^7.0.1, `enhanced-ms` ^2.3.0, `ascii-table` 0.0.9, `table` ^6.8.1, `fixedsize-map` ^1.0.1, `iso-639-1` ^3.1.0, `country-emoji-languages` ^1.0.0, `twemoji-parser` ^14.0.0 | — | formatting, TTL caches, i18n data |
| Extras | `discord-together` ^1.3.31 (voice activities), `nekos.life` ^3.0.0, `@vitalets/google-translate-api` ^9.2.0, `node-fetch` ^2.7.0, `snakecord` ^1.0.9, `sourcebin_js` | — | fun/translate/paste helpers |
| Logging | `pino` ^8.18.0 + `pino-pretty` ^10.3.1 | — | the committed combined log is raw pino JSON |
| Optional native | `bufferutil` ^4.0.8, `erlpack` ^0.1.4, `utf-8-validate` ^6.0.3, `zlib-sync` ^0.1.9 | — | gateway performance accelerators |
| Dev tooling | `eslint` ^8.56.0 (+ `eslint-plugin-jsdoc` ^46.4.3), `prettier` 3.2.5, `nodemon` ^3.0.3, `node` ^18.18.2 | — | `engines.node >=18.0.0` |

#### Language composition (EXTCOUNTS)

`.js` 139, `.json` 6, extensionless 5, plus `README.md`, ignore/attributes files, `.gitbook.yaml`, `.replit`, `docker-compose.yml`, `.env.example` — 155 files, 100% JavaScript runtime code.

#### Module system and npm scripts

`package.json` defines six `module-alias` mappings — `@root` → `.`, `@handlers` → `src/handlers/`, `@helpers` → `src/helpers/`, `@schemas` → `src/database/schemas/`, `@src` → `src/`, `@structures` → `src/structures/`; `bot.js` registers them via `require("module-alias/register")`. Scripts: `"dev": "nodemon ."`, `"start": "node ."`, `"format": "prettier --write src"`, plus the Docker tar/build pair.

#### Deployment configurations found in the repo

- **Replit (`.replit`)**: `modules = ["nodejs-18"]`, `run = "npm run dev"`, nix `stable-24_05`, a `dap-node` debugger block, `typescript-language-server`, and a `"Run"` workflow executing `node bot.js` (author id 40531108). Plus an `ERR_REQUIRE_ESM` hint.
- **Docker**: `dockerfile` — `FROM node:18-alpine`, `WORKDIR /usr/src/app`, `npm ci --omit=dev`, ENV placeholders for all ten secrets, `EXPOSE 8080`, `CMD [ "node", "bot.js" ]`.
- **docker-compose.yml**: three services on `discord-js-net` — `saitejamadha/discord-js-bot:5.4.0` (tag drift vs `package.json` 5.5.0), `fredboat/lavalink:dev`, and `mongo:latest` with boilerplate `MONGO_INITDB_ROOT_PASSWORD=supersecretpassword`; config.js mounted read-only, logs read-write.

#### Folder walk

```
bot.js                     entry: aliases → validate → load commands/contexts/events → mongoose → login
config.js                  single source of runtime config (feature toggles, presence, caches)
dockerfile / docker-compose.yml / .replit / .env.example   three deployment paths
logs/combined-2025.3.15.log  the inherited production run log (1,545 lines of pino JSON)
src/structures/            BotClient, Command, BaseContext, CommandCategory
src/commands/              9 category folders (77 .js command modules, incl. shared/* templates)
src/events/                15 event bindings (message, member, invite, reaction, voice, guild…)
src/handlers/              15 handlers (automod, giveaway, invite translation, lavaclient, stats…)
src/helpers/               Logger, Validator, permissions, BotUtils, HttpUtils + 3 extenders
src/database/              mongoose.js + 11 schemas
src/data.json              upstream static data (Not documented in the repository beyond presence)
dashboard/                 absent — removed from this copy
```

#### Setup commands from the README (quotes)

1. Bot token → paste into `config.js` (`TOKEN: "your-token-here"`); 2. Mongo Atlas → `MONGO_CONNECTION: "your-mongodb-url"`; 3. `npm install`; 4. customize `PREFIX_COMMANDS.DEFAULT_PREFIX`, `OWNER_IDS`, `PRESENCE`, `EMBED_COLORS`; 5. "*Click the "Run" button in your Replit workspace*". `.env.example` lists the same keys as the Dockerfile ENV, but the config contract reads `config.js` directly.

### 📄 Page 3 — Features & Functionality (Feature-by-Feature)

#### Command surface at a glance

`src/commands/` holds **77 `.js` modules across 9 category folders**, of which the running loader reported `Loaded 53 commands / 36 slash commands / 15 events` (log lines 30-36); the gap is explained on Page 4 (truncated category registry rejects `INFORMATION`; `timerStore.js` bounced mid-iteration). Prefix commands use `-`; interactions register globally with test guild `1280924204459364435`.

#### Moderation suite (~29 modules)

`src/commands/moderation/`: main – `ban`, `unban`, `softban`, `kick`, `timeout`, `untimeout`, `nick`, `warn`, `warnings`; message – `purge`, `purgelinks`, `purgeuser`, `purgebots`, `purgeattachment`, `purgetoken`, `deafen`, `undeafen`, `vmute`, `vunmute`, `disconnect`, `move`; shared – 6 template modules consumed by the above; slash – `purge`, `voice`. Every action carries its own embed color from `config.MODERATION.EMBED_COLORS` (BAN `#D32F2F`, SOFTBAN `#AF4448`, UNBAN `#00C853`, etc.), and `src/helpers/ModUtils.js` centralizes the strike → TIMEOUT → KICK → BAN escalation ladder that automod reuses.

#### Automatic moderation (plugin via handlers/automod.js)

Per-guild anti-attachment/invite/link/spam/ghostping/massmention/max-lines/max-mention toggles — logged to `AutomodLogs`, punished via the ModUtils ladder; README: "*Automatic content filtering and raid protection*".

#### Invite tracking (9 commands)

`invites`, `inviter`, `invitecodes`, `invitetracker`, `invitesimport` (importing other bots' data), `inviterank`/`inviteranks` (invite-based role ranks), `addinvites`, `resetInvites` — backed by `src/handlers/invite.js` (guild invite cache at ready + `inviteCreate`/`inviteDelete` re-sync over the `Guild` settings schema).

#### Member stats / XP (4 modules + leaderboard)

`xp`, `rank`, `stats`, `statstracking` + `information/leaderboard.js`: per-message XP with 5-second cooldown (`STATS.XP_COOLDOWN`), default level-up message `"{member:tag}, You just advanced to **Level {level}**"`, per-guild state in `MemberStats`.

#### Giveaways (8 modules)

`giveaway.js` parent with `sub/start|pause|resume|end|list|reroll|edit` over `discord-giveaways` v6, seeded from `config.GIVEAWAYS` (reaction `🎁`, embeds `#FF468A`), initialized in `src/events/ready.js`.

#### Timer commands — Alive's own feature family (3 modules)

- `tstart.js` — `tstart <duration> <message>`: regex `/^(\d+)([smhdwmo])$/i` (s/m/h/d/w/mo) → end epoch + embed with relative timestamp `**Timer ends : <t:${endTime}:R> **`, tracked in the shared in-memory `activeTimers` map keyed by the embed message's ID.
- `tend.js` — stops a timer by message ID: fetches the message, validates it's the bot's embed, `clearTimeout`s from the store and deletes the timer message.
- `timerStore.js` — a stub ("store timer configuration", with a `timerstore` lowercase-name mismatch) that survived mid-development; see Page 4.

#### Greetings, utility, information

`welcome`/`farewell`/`autorole` (greeting embeds + auto-role, counters via `src/handlers/counter.js`), `help` + `setprefix`, and 16 information modules across `message/`, `shared/`, `slash/` (userinfo, guildinfo, channelinfo, emojiinfo, uptime, avatar, `bot` / `info`). Owner tools: `eval`, `listservers`, `leaveserver`.

#### Wired-in but disabled (config toggles present, features off)

Dashboard (`DASHBOARD.enabled: false`, physically absent), Economy (`₪` currency, daily/beg), Music (handler still failed in the log — see Page 4), Suggestions, Tickets, Image commands (Strange API), and a `<snow>` mention-react easter egg hardcoded in `ready.js:54-62`.

### 📄 Page 4 — Code Internals & Systems Design

#### Boot sequence (`bot.js`, 46 lines, read end-to-end)

`require('dotenv').config()` → `module-alias/register` → three extenders imported for side effects (`@helpers/extenders/Message|Guild|GuildChannel`, adding `.sendEmbed`/safe-reply/channel helpers) → `validateConfiguration()` runs **first** (`process.exit(1)` on missing `TOKEN`/`MONGO_CONNECTION` — strict fail-fast) → `new BotClient()` (eight gateway intents) → `client.loadCommands("src/commands")`, `client.loadContexts("src/contexts")`, `client.loadEvents("src/events")` → `unhandledRejection` forwarded into `client.logger.error` (the log's `Unhandled exception` channel) → `await checkForUpdates()` → dashboard launch or `initializeMongoose()` + `client.login`.

#### The BotClient core (`src/structures/BotClient.js`)

An opinionated `Client` subclass: the eight gateway intents above, partials `User/Message/Reaction`, `restRequestTimeout: 20000`; collections for `commands[]` (with a `commandIndex` alias map), `slashCommands`, `contextMenus`, and a `counterUpdateQueue`; two service managers mount conditionally (`lavaclient`, `discord-giveaways`). Notably, lines 61-63 embed a **hardcoded webhook URL** (a guild join/leave notification webhook, id 1271232314…, committed in source; token redacted here) forwarding "server joined/left" events to the upstream operator's channel — the cleanest proof this file traveled unaltered from `snoww.`'s workspace into TuTu. Loaders do recursive walks with `this.on(name, handler.bind(null, client))`, printing an ASCII table ending `Loaded 15 events. Success (15) Failed (0)`.

#### Validation gate and a real self-inflicted bug (`src/helpers/Validator.js`)

`validateCommand` enforces lowercase names, valid categories, `messageRun` presence; `validateConfiguration` warns about missing Spotify/weather keys. The committed `CommandCategory.js` registers only 8 categories — `INVITE, STATS, GIVEAWAY, GREETING, TIMER, MODERATION, UTILITY, OWNER` — *missing* `INFORMATION` and friends. The inherited log shows the result across boots:

- `Failed to load .../src/commands/information/shared/avatar.js Reason: Not a valid category INFORMATION`
- `Failed to load .../src/commands/timer/timerStore.js Reason: Command name must be a lowercase string.` → later `Reason: Missing 'messageRun' function`

That is his debugging loop frozen mid-flight: iteration 1 shipped a capitalized name (`timerStore`) and no message handler; the committed `timerStore.js` (renamed `timerstore`, with `interactionRun`) is iteration 2 — diagnostics-driven archaeology.

#### Data layer

`initializeMongoose` connects with 30-second server-selection/socket timeouts — but `src/database/mongoose.js:11` passes a **literal connection string**: `mongodb+srv://arjunn:<redacted>@cluster0.dpw1dmi.mongodb.net/...` — the upstream workspace's Atlas cluster (user `arjunn`, not Alive), committed with its password. (`config` above it is a broken destructure — the module exports directly — so the literal URI is what actually gets used.) Registered schemas: `Guild` (per-guild prefix/automod/invite-tracking/counters/embeds), `Member`/`MemberStats`, `User`, `ModLog`, `ReactionRoles`, `Giveaways`/`Suggestions`/`TranslateLog` — 11 files on disk, 8 wired in. Hot-path `fixedsize-map` caches bound `GUILDS: 100 / USERS: 10000 / MEMBERS: 10000`.

#### Timer implementation details (Alive-authored)

- Duration parsing is regex + unit switch (`s`=×1, `m`=×60 … `mo`=30-day "month" — with a real edge case: the character class `[smhdwmo]` can't distinguish `m` from `mo`, so `mo` inputs behave as minutes).
- Scheduling: `setTimeout`-in-process keyed by the timer's *message ID* — no DB, no restart recovery; 28 restarts would wipe them regularly.
- `tend` is defensive: requires `author.bot` + non-empty embeds before deletion, and swallows errors — a soft-delete contract.

#### Failure taxonomy visible in the committed run log

- `lavaclient` `ECONNREFUSED 0.0.0.0:2333/127.0.0.1:2333` (`Connection._onerror`) — no local Lavalink node; why Music was later disabled.
- `MongooseError` buffering timeouts (`giveaways.find()` / `reaction-roles.find()` after 10000ms) — startup reads racing the cold Atlas connection and the managers' `_init()`.
- `DiscordAPIError[50035] ... Invalid Form Body ... 6.options[0][UNION_TYPE_CHOICES]` in `ApplicationCommandManager.set`, called from `BotClient.registerInteractions` (`src/structures/BotClient.js:253` — same line in this clone) → one inherited giveaway subcommand posts a channel option the API rejects.
- `Failed to launch dashboard: Cannot find module '/home/runner/workspace/dashboard/app'` (`bot.js:32`) — the dashboard folder absent, exactly mirroring this clone.

#### Error handling style

Three layers: per-command `validations` callbacks (typedef'd in `Command.js`), per-event logging into `client.logger`, and the global `unhandledRejection` capture. `pino` JSON is the runtime record; the `ERROR_LOGS` crash webhook (`.env.example`) is unset here.

#### Tests and CI

Not present — no `.github/workflows`, tests, or test scripts; only lint/format tooling (`eslint`, `prettier`). CI: "(Not documented in the repository)".

#### How to run (summarized)

`npm install` → fill `config.js` `TOKEN` + `MONGO_CONNECTION` → `npm run dev` (Replit Run button or Docker `docker-compose up`), with Lavalink and Mongo as sidecar services via compose.

### 📄 Page 5 — Development Timeline, Skills & Resume Highlights

#### Dated milestones (from GITLOG + log timestamps)

| Date | Milestone | Evidence |
|---|---|---|
| 2025-03-15 | Receives/configures the `snoww. (falcon)` discord-js-bot v5.5.0 workspace; first `Add files via upload` | GITLOG commit 1; `"author": "Alive"` edit |
| 2025-03-15 | Personalization pass (TuTu README, presence `Alive On Top`, prefix `-`, test guild ID) | `config.js`, `README.md` |
| 2025-03-15 | Author first feature family: `TIMER` category + `tstart`/`tend`/`timerStore`; debugging loop that fixed lowercase-name and messageRun failures across at least two iterations | `CommandCategory.js`, `src/commands/timer/`; repeated `Reason:` log lines across boots |
| 2025-03-15 | Repo frozen — 4 commits, no further work | GITLOG (never pushed after creation day) |
| Same day | Launches `Sentinel` | Created 2025-03-15 (public, later 2★, active through 2026-08-18) |

The committed log compresses the real ~22-minute session (1742053286876 → 1742054595799 ms ≈ 15:41–16:03 UTC, 2025-03-15) where the bot rebooted ~28 times while chasing config/Mongo errors through pino JSON — his first debugging pass against someone else's running stack.

#### Technologies practiced

discord.js v14 (intents/partials/permission bitfields), Mongoose 8 schema design and Atlas operations, Lavalink/`lavaclient`, `discord-giveaways` v6, Express/EJS session architecture (dashboard removed), pino structured logging, Docker/compose with sidecars, Replit nix workspaces, ESLint/Prettier, and reverse-engineering a config contract from validation errors.

#### Skills demonstrated

- **Reading production codebases**: mapping a 9-folder registry, 15 handlers, 15 events, 11 schemas — including finding the truncated category registry that explains the exact `53 vs 55` loaded-command discrepancy.
- **Extending a framework**: a new category entry plus three command modules that pass the same validation machinery as upstream modules.
- **Log forensics**: interpreting "Reason:" loader failures across successive boots to distinguish his own iterations from inherited state.
- **Deployment literacy**: Replit/Nix, Docker, and compose stacks (with Mongo + Lavalink sidecars) coexisting and understood.

#### Copy-paste-ready resume bullets

1. Inherited, operated, and customized a 155-file discord.js v14 multipurpose production bot (MongoDB/Mongoose 8, Lavalink server stack, `discord-giveaways` v6), gaining deep fluency in event-driven command architectures and per-guild settings persistence.
2. Authored and debugged a new `TIMER` feature family (duration parsing, relative-timestamp embeds, in-memory timeout registry with message-ID-keyed teardown) that integrated cleanly into the upstream command validation pipeline.
3. Diagnosed Lavalink `ECONNREFUSED`, Discord `Invalid Form Body` union-type rejections, Mongoose buffering timeouts, and missing-module dashboard requires from structured pino logs across 28 restart cycles.
4. Identified in-tree provenance risks (hardcoded Atlas URI, webhook URL, third-party API keys) and their implications for safe reuse of shared codebases.
5. Set up and reasoned across three deployment models — Replit/Nix workspaces, `node:18-alpine` Dockerfile with `npm ci --omit=dev`, and a docker-compose stack (bot + Lavalink + MongoDB sidecars) with read-only config mounts.
6. Reverse-engineered the command validation registry (category/config/schema contract), localizing a truncated category map that rejected one of 55 modules and reproducing why 53 loaded.

#### Limitations & future work (honestly evidenced)

- Timers are purely in-process: no DB persistence and no restart recovery.
- The `mo` unit is misparsed into minutes by the parser's character class; it needs a fixed regex or explicit `unit === "mo"` handling.
- `timerStore.js` is a half-realized stub compared with `tstart`/`tend`.
- Credentials inherited from another workspace (Atlas cluster user `arjunn`, webhook, Spotify/WeatherStack/Strange API keys) should be revoked and moved to environment variables — the Dockerfile already defines the ENV placeholders, but the code reads `config.js`.
- Feature toggles for absent systems (dashboard, economy, image commands) linger in config; the compose image tag (`5.4.0`) drifts behind the package (`5.5.0`).

#### Honest maturity assessment

**Prototype / learning artifact, borrowed core.** The functional skeleton, database, and deployed identity belong to the upstream `snoww. (falcon)` build of `discord-js-bot` v5.5.0; Alive's verified contribution is the Timer family, personalization, README rewrite, and — most importantly — the demonstrated ability to operate, troubleshoot, and extend the whole stack. It never gained users by design (private repo, "Clone of Falcon Bot"); as dossier anchor it marks the day before his from-scratch bot era (`Sentinel`) began, and `Chiku`, `Mimi`, `Encore`, and the `ApeX Development` apps all trace architectural habits back here.
