<img width="128" height="128" alt="logo-hexa-rinnegan-512" src="https://github.com/user-attachments/assets/28fdb8d6-373c-4119-a1a7-9c8578a805e4" />

# LAPLACE Rinnegan 輪廻眼

Detects **独轮车** (automated danmaku spammers looping the same or slightly mutated lines, typically via tools like
[LAPLACE Chatterbox](https://laplace.live/chatterbox)) in Bilibili Live rooms, and mutes them through Bilibili's
official silent-user API.
- **Offline**: replay a [LAPLACE Chat](https://chat.laplace.live) archive (`.lca`), rank spammers with message
  samples, and export the results as an HTML report anyone can open in a browser.
- **Live**: stream events from [LAPLACE Event Fetcher](https://subspace.institute/docs/laplace-chat/event-fetcher)
  (bridge mode) or LAPLACE Event Bridge, score senders in real time, and ban spammers with a reason. Without a
  [LAPLACE Login Sync](https://github.com/laplace-live/login-sync) token or QR code login, it runs in dry-run mode.
- Every decision is written to a JSONL **audit log**; real bans are also saved to a **ban store** (SQLite, Postgres, or
  Redis) that downstream workflows can hook into—for example, automatically lifting a ban once the user spends ¥30 in
  the room.

```bash
bunx @laplace.live/rinnegan offline archive.lca
bunx @laplace.live/rinnegan live --url ws://localhost:8080 --room 25034104 --dry-run
LOGIN_SYNC_TOKEN='uuid@password' bunx @laplace.live/rinnegan live --url ws://localhost:8080 --room 25034104
bunx @laplace.live/rinnegan login                                                   # or log in by QR code instead
```

Rinnegan requires [Bun](https://bun.sh) ≥ 1.3.7. `pnpx` and `npx` also work as long as `bun` is on your `PATH`, and
`bun add -g @laplace.live/rinnegan` installs the `rinnegan` binary used below. Paths for config, saved logins, logs,
and reports resolve relative to the current working directory.

The detector is a library too: [`@laplace.live/rinnegan-sdk`](packages/sdk) judges danmaku inside any app, in the
browser as well.

## How it detects

Repetition alone never triggers a ban. During hype moments, real viewers manually spam `?` or `老公天下第一` dozens of
times—the archive used to calibrate Rinnegan has hundreds of viewers doing just that. A ban requires **repetition plus
proof of automation**:

| Evidence     | What it catches                                                                                                                                                                                                                                                                                                                                                                       |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 不可见字符   | Chatterbox 随机字符 / 路怒 / AI规避 modes inserting U+00AD, U+200B–U+200D, U+2060, U+FEFF, tag chars (U+E0020…), or blank fillers at shifting positions, whether into one looped line or into each trending line 自动融入 copies. Copying another viewer's obfuscated message (+1) is ignored, and so are joiners inside Persian or Indic words and bidi marks in right-to-left text. |
| 发送节拍     | Chatterbox's 1 s default loop ticks every ~1.3 s (1010 ms queue gap + latency); Bilibili silently drops identical resends within ~5 s, so accepted sends land at multiples of ~1.3 s (5.2 / 6.5 / 7.8 s). Fitted per window and session.                                                                                                                                              |
| 固定节拍     | `setInterval`-style loops (6 s, 8.2 s, 10 s…), tolerant of skipped beats. Intervals near Bilibili's 5 s duplicate cooldown require a longer, tighter streak, since a human resending as soon as the cooldown clears looks regular too.                                                                                                                                                |
| 重复次数抖动 | Burst tools that vary how many times a phrase is repeated per send (`爆了爆了爆了…`) to bypass deduplication.                                                                                                                                                                                                                                                                         |
| 机器速度     | Sustaining the same line at ≤ 2.5 s intervals for 20+ sends—something Bilibili's filter only lets through when every send is mutated.                                                                                                                                                                                                                                                 |
| 模板轮播     | Cycling through multiple lines on a single timer (multi-line templates or long text split into chunks), even a novel read out chunk by chunk that never repeats a line: 20+ long lines of the user's own in a row on one beat, with lines typed by hand in between.                                                                                                                   |
| 插入字符     | Inserting a custom visible character (随机字符) at shifting positions.                                                                                                                                                                                                                                                                                                                |
| 跟风触发     | Chatterbox 自动融入 (auto-blend): whenever the sender switches lines, the new line is the exact one that first reached 3 sends across 3 users after the bot's cooldown (see below).                                                                                                                                                                                                   |
| 多号同步     | Several accounts running 自动融入 at once: they answer the same trigger, so each switches lines a steady few milliseconds from another account (see below).                                                                                                                                                                                                                           |

Because 自动融入 copies whatever the room is already chanting—at times dictated by the chat itself—running it without
随机字符 leaves none of the character or timer signatures above. Even so, its behavior is strictly deterministic: a
phrase triggers once 3 distinct users have sent it at least 3 times in total (resetting if the phrase goes idle for
15 s), after which the bot sleeps for its cooldown and starts counting from zero again. Rinnegan replays that state
machine for every sender across 14 fixed cooldowns (2–60 s) plus the CPM-based auto cooldown, both with and without
avoid-repeat, while tracking resends dropped by Bilibili; sending the predicted phrase within 2.5 s of the message that
completed the trigger counts as a hit. A ban requires at least 12 hits covering ≥ 90% of the user's switches to a
trending line (humans manually chasing trends top out around 86%), along with proof that the rule made non-trivial
choices: at least 3 hits where the cooldown skipped an earlier trend that the user also ignored, and at least 3 where
multiple trends qualified before the send. Without that check, in a room with only one chant at a time, every cooldown
setting predicts the same phrase and a human joining each chant by hand would match just as well as the bot. At ≥ 60%
coverage with 8 hits (including 3 cooldown skips), it counts as partial evidence.

That check holds back a lone bot in a one-chant room, but not a swarm: several accounts running 自动融入 fire on the
same message, each after its own steady latency, so they switch to the same line a fixed few milliseconds apart. Rinnegan
pairs accounts that switch to the same trending line within 1.5 s and bans when a pair keeps one offset (under 400 ms,
±150 ms) on at least 9 switches and 80% of their shared ones in the window. Viewers joining the same chants by hand land
seconds apart; simulated hand-chasers whose reaction times crowd around a bot's latency reached 8 of 9 by chance, but
none of 150 reached the gate against a real swarm. A viewer whose send completes a trigger sits a second ahead of every
bot that answers it, so the offset limit leaves them out. An account that only ever sends first gets this evidence at
half weight unless other automation evidence backs it: a copier answering a viewer within 400 ms would pair with that
viewer just the same, so timing alone can only ban the account that follows.

Incoming messages are canonicalized first (NFKC, case, punctuation, invisible characters, repeated phrases with
truncated tails, and character runs) and clustered per user within a small edit-distance budget, so variations of the
same line are counted together. Phrases spammed by much of the room reduce the weight of raw repetition, but never
excuse automation signals. Scores range from 0 to 100: `spam` requires ≥ 90 **plus** automation evidence, while
`suspect` starts at 60.

A text read out on a timer never needs to repeat a line: the timer itself is the evidence. Rinnegan tries the three
beats that gaps between a user's new lines share most, since lines typed at one offset can make several equally
common, and follows the sends a beat apart, bridging a send or two Bilibili swallowed and the lines typed by hand in
between; when a timer sped up from twice its beat, the stretch after it counts. 20 or more line changes in a row,
across 10 or more different lines, mostly a single beat apart and nearly all within 400 ms of each other, are a tool
reading out a text. Viewers who +1 the room or count 1, 2, 3 as fast as Bilibili lets them keep time within a few
percent too, so at least half the lines must be 8+ characters long, and at most a fifth of them sent by anyone else in
the window.

Timestamps are expected in milliseconds, as LAPLACE sources record them. A source that keeps whole seconds only, such
as Bilibili's own record of a user's danmaku, is recognized per user: 发送节拍 and 多号同步 need sub-second timing and
are skipped, while beats widen by up to a second (at most 15% of the beat, and for a repeated line only from 10 s up,
past where anyone resending by hand keeps time). That room lets chance chains through, so a text read out on such a
clock gets only the likeliest beat and the whole run, whose single beats must read as two neighbouring seconds.
Replaying 25 stream days cut to whole seconds, spam verdicts the millisecond replay doesn't give fell from 94 user-days
to 6; in exchange, most 自动融入 swarms and 1 s loops, which only sub-second evidence catches, stay at `suspect` there.

Detected patterns: `loop` 循环独轮车, `burst` 爆发刷屏, `template` 模板轮播, `blend` 跟风机器人 (Chatterbox 自动融入 and
other trend-following bots, whether character-jittered or trigger-timed), and `flood` 高频重复 (high-frequency
repetition without automation evidence—reported, never banned).

Viewers who mostly copy the room by hand are marked 手动融入. Over the session, at least 20 of their text danmaku repeat
a line someone else sent in the minute before (a chant 3+ others were sending, or a +1 of one viewer's line), and those
copies make up at least half of their text. At least 20% of their line changes also go to lines nobody else had just
sent, and none of their assessments found automation proof of 0.5 or more. One- and two-character reactions such as
「？」 count only as part of a chant. Accounts left to 自动融入 write almost nothing of their own (under 12% of line
changes on both archives), so they never qualify. The mark only labels a habit: the console, Markdown, JSON and HTML
reports list these viewers and tag flagged ones, live mode tags the suspect lines `--verbose` prints and lists them in
the `session-end` audit event, and it never bans or exempts anyone.

### Accuracy

Calibrated against a real 89,970-message archive (5,725 users), checked against a second one (34,043 messages from a
November 2026 stream day), and validated against simulated Chatterbox traffic:
- Every Chatterbox evasion mode is caught in simulation: all invisible-character presets, throttled identical loops,
  fixed and random intervals with 随机字符, multi-line templates, split long lines, novels read out chunk by chunk
  every 1–60 s (by the 21st chunk, also with lines typed by hand in between), custom visible characters, paraphrase
  cycling, keyword replacement, Copy Ninja mirrors, and repeat-count burst tools. A random-interval loop **without**
  随机字符, or a text read out at random intervals, is at most flagged as `suspect`, since clamped Gaussian timing jitter
  alone is too close to human pacing to justify a ban.
- A 说书 account's own Bilibili danmaku records (4,968 danmaku over 23 days, in whole seconds) show novels cut into
  20–40-character chunks every 8–40 s, with lines typed by hand in between. Each of its 17 reading stretches is now
  caught as `template` spam; before, none was, and only two single-line loops were flagged, by send-tick fits that whole
  seconds can't support. Replaying 25 stream days of real traffic (691,760 danmaku), no user's verdict changes on any day:
  the heavy +1 user who sends a new line every ~4.6 s for minutes, and simulated viewers counting or +1-ing long lines as
  fast as allowed, stay below `spam`.
- 自动融入 injected into busy hours of the real archive is caught across every tested configuration but one: default
  settings, auto cooldown (with and without avoid-repeat), 30 s cooldown, a 10-character truncation limit, 2 s resends
  of truncated long lines, and high jittered latency. With a 4 s cooldown and a 29% random drop rate, its drops keep its
  hits under 90% of its line changes over the 60-minute window, so it stays at `suspect`. In quieter periods where
  trends rarely overlap, it remains at `suspect`, and random drops cost one hit per skipped trigger. Viewers manually
  joining the same trends (0.5–6 s reaction time)—even in rooms with only one chant at a time—stay below `spam`, with
  the most mechanical ones topping out at `suspect`.
- 0 of 1,000 simulated long human sessions and none of 4,000 viewers in 100 simulated chanting rooms reached `spam`;
  +1 copiers, check-in bots, and sticker-panel sweeps all stay below the threshold. Over the 60-minute window, though,
  a viewer who keeps repeating a few short lines reaches `suspect` on repetition alone.
- On the calibration archive, 47 users are flagged as `spam`: 36 of the 41 verified by hand, plus 11 of 14 自动融入
  accounts the replay had held at `suspect`, caught by 多号同步 (9), 随机字符 across copied lines (1) or 固定节拍 (1)
  and each confirmed by its timing against the rest of the swarm. The other 8 stay at `suspect`: over an hour, each
  bot's automated stretch is averaged with its other sends, which pulls its evidence under the share or pace it needs;
  `--window 10` catches all 55. Two more swarm accounts stay at `suspect` because they only ever send ahead of their
  partner. Known edge cases (a fan who copy-pasted a bot's line, heavy +1 users, the streamer, and check-in bots) are
  left untouched.
- On the November stream day, all 11 users flagged as `spam` were confirmed automated by a review of raw timing and
  content done without the detector, including 6 accounts of a 自动融入 swarm and one of three accounts set to trigger
  at 10 senders instead of 3, which keeps step with another account over the hour; the other two are still missed. A
  seventh swarm account drops to `suspect` over the hour, and an eighth, which only ever sends ahead of its partner,
  stays there too. The heavy chatters, check-in routines, and the streamer stay below `spam`.
- 手动融入 marks 9 viewers on the November stream day, including a heavy +1 user checked by hand, and 118 on the
  chant-heavy calibration archive. Neither archive has a marked account that was found automated.

Detection runs at ~30k messages/s.

Timing thresholds are derived by bootstrapping real human inter-message gaps (200k resamples) and set above the highest
false-positive match.

## Live mode

```bash
rinnegan live --url ws://lef.example:8080 --token "$BRIDGE_TOKEN" --room 25034104
```

- `--url` connects to LAPLACE Event Fetcher with `BRIDGE_MODE=1` (`ws://host:8080`) or Event Bridge
  (`ws://localhost:9696`). Room IDs are passed to the fetcher via `?rooms=` and also filtered client-side; `--token`
  sets the fetcher's `BRIDGE_TOKEN`.
- The event source itself must be logged in (`LOGIN_SYNC_TOKEN` on the fetcher); otherwise Bilibili masks sender UIDs.
- Issuing bans requires a Bilibili account with streamer or room-admin permissions, authenticated via Login Sync or QR
  code ([see below](#logging-in)). Without credentials—or when `--dry-run` is passed—bans are simulated and logged only.
- On startup, Rinnegan fetches each room's silent list both to skip already-banned users and to verify moderator
  permissions (rooms it cannot moderate automatically fall back to detection only).
- Exempt from bans: the streamer, room admins, `--exempt-uid`, and optionally guards (`--exempt-guards`) and medal
  holders (`--exempt-medal`). Patterns excluded from `--patterns` are reported without banning.
- Safety brake: caps bans at `--max-per-minute` per room per minute (default 5) and `--max-bans` per run (default 100).
- Ban reason (`msg`): `--reason '独轮车 ×{count}：{sample}'` (supports `{count}`, `{sample}`, `{minutes}`, `{pattern}`,
  `{score}`), truncated to 60 characters.
- Bans are permanent on Bilibili by default (`--ban-hours -1`); pass `--expire-after <hours>` to have Rinnegan lift them
  automatically after a set duration.

### Logging in

- **LAPLACE Login Sync**: set `LOGIN_SYNC_TOKEN` (or `--login-sync-token`) to the `uuid@password` shown by the browser
  extension. Cookies are refreshed every 30 minutes (`loginSync.refreshMinutes`) and whenever Bilibili rejects a
  session, staying in sync with your browser login.
- **QR code**: `rinnegan login` renders a QR code in the terminal—scan it with the Bilibili mobile app and confirm.
  Cookies are saved to `data/bilibili-login.json` (`--login-file`, `RINNEGAN_LOGIN_FILE`) with owner-only read
  permissions (`0600`). On Windows, the file inherits its parent directory's ACLs, so keep it in a private folder. To
  log out, stop any running `live` process and delete the file (the session itself remains valid on Bilibili until it
  expires). QR sessions are not auto-renewed: once Bilibili rejects the cookies, run `rinnegan login` again, and a
  running `live` process will reload the file on its next failed auth check.

Login Sync takes precedence if both are configured. `bans` and `unban` accept the same login options.

### AI review (optional)

Optional second opinion before issuing a ban, using the same provider setup as LAPLACE Chatterbox:
- `--ai-provider jev` (default): the Typesafe **Jev** decision model, via OpenRouter (`--ai-protocol openrouter`, model
  `typesafe/jev-1.13`) or directly via Typesafe (`--ai-protocol typesafe`, model `jev-latest`).
- `--ai-provider llm`: any OpenAI-compatible chat model (OpenRouter by default) returning structured JSON.
- `--ai confirm`: requires reviewer approval before executing a ban (`--ai-threshold`, default `0.8`).
- `--ai assist`: also sends high-scoring suspects (score ≥ 75 with partial automation evidence—such as a jittered timer,
  an LLM-paraphrased loop, or a partial 自动融入 match) for review and bans if approved. Pure repetition is never banned.

Set your API key via `RINNEGAN_AI_API_KEY`. Requests are rate-limited per hour, and prompts include only the user's
recent messages and extracted detector features—never their UID.

### Ban store and lift rules

Real bans are persisted with timestamp, reason, evidence, and an optional expiration time:

```bash
--store sqlite:data/rinnegan.sqlite      # default
--store postgres://user:pass@host/db     # Bun.sql
--store redis://host:6379                # Bun.redis
--unban-spend 30                         # lift a ban once the user spends ¥30 (gifts, SuperChats, guards) in the room
```

Automatic unbans are managed by `BanLifecycle` with pluggable `BanRule`s (`src/store/rules.ts`): built-in `expiryRule()`
and `spendToUnbanRule(cny)`, or custom `onSpend` / `onTick` hooks returning `'keep'`, `'lift'`, or `'extend'`. Rules
whose `onTick` only acts on expired bans can set `tickScope: 'due'`; when all active rules do so, periodic ticks query
only expired records.

### Admin commands

```bash
rinnegan bans --room 25034104                    # Bilibili's silent list + Rinnegan's records
rinnegan unban --room 25034104 --uid 123 --uid 456
rinnegan unban --session <audit session id>      # revert every real ban from a single live run
```

## Offline mode

```bash
rinnegan offline a.lca b.lca --room 25034104 --since '2026-10-20 20:00' --top 50
```

Accepts gzip- and zstd-compressed `.lca` archives as well as raw JSON exports (pre-2026 lz-string archives must be
re-exported from a current build of LAPLACE Chat). Prints detected spammers followed by suspects—with evidence and
message samples (rendering invisible characters like `⟨U+00AD⟩`)—then viewers marked 手动融入 with what they copied and
from whom, and writes JSON, Markdown, and HTML reports to `reports/` (`--no-report` to skip; `--spam-only` prints
spammers alone). `--since` / `--until` are read, and all times shown, in China Standard Time (UTC+8) whatever the
machine's time zone; `--timezone` (`RINNEGAN_TIMEZONE`, `timeZone` in the config) takes an IANA name such as
`America/Los_Angeles` or an offset such as `UTC-8` instead.

The HTML report is a single self-contained file: styles, charts, and data are inline and nothing loads from the
network, so it opens offline in any modern browser and can be shared as is. Next to each flagged user's evidence and
samples, it charts when they were active against the whole room's traffic and, in plain words, how long they waited
between danmaku. Viewers marked 手动融入 follow. Every flagged user and 手动融入 viewer gets a bar splitting their danmaku
into chants, +1s, lines of their own and, in gray, what the 手动融入 tally leaves out: lone short reactions such as
「？」, stickers and @-replies. Its legend counts each part, and hovering or tapping a part says what it holds. A click
opens each line's samples or every danmaku a user sent, each marked as a chant, a +1 (whose line, how late), their own,
or the kind the tally left out. The 打码 switch in the corner blurs every viewer's name and UID for screenshots; the
file itself still holds them. It names archives by file name only, never by their local path.

## Configuration

Precedence: defaults < `rinnegan.config.json` (or `--config`) < environment variables < CLI flags. See
[`rinnegan.config.example.json`](apps/rinnegan/rinnegan.config.example.json) and `rinnegan --help`.

| Variable                                                                                                                                                    | Purpose                         |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| `LOGIN_SYNC_TOKEN`, `LOGIN_SYNC_URL`, `LOGIN_SYNC_AUTH_KEY`                                                                                                 | Bilibili cookies via Login Sync |
| `RINNEGAN_LOGIN_FILE`                                                                                                                                       | Saved QR code login             |
| `RINNEGAN_EVENT_URL`, `RINNEGAN_EVENT_TOKEN`, `RINNEGAN_ROOMS`                                                                                              | Event source                    |
| `RINNEGAN_STORE_URL`, `RINNEGAN_LOG_DIR`, `RINNEGAN_REPORT_DIR`                                                                                             | Persistence                     |
| `RINNEGAN_TIMEZONE`                                                                                                                                         | Time zone (default UTC+8)       |
| `RINNEGAN_AI_MODE`, `RINNEGAN_AI_PROVIDER`, `RINNEGAN_AI_PROTOCOL`, `RINNEGAN_AI_BASE`, `RINNEGAN_AI_API_KEY`, `RINNEGAN_AI_MODEL`, `RINNEGAN_AI_THRESHOLD` | AI review                       |

## Audit log

Written to `logs/audit-YYYY-MM-DD.jsonl`, one JSON object per line with `ts`, `session`, `mode`, and `event`:
`session-start`, `room-ready` / `room-unmanaged`, `detection`, `review` / `veto`, `ban` (with `dryRun`), `ban-failed`,
`skip`, `brake`, `unban`, `spend`, `connection`, and `session-end`. Cookies, CSRF tokens, and API keys are never logged.

## Development

A Bun workspace: `apps/rinnegan` is the CLI, `@laplace.live/rinnegan`, and `packages/sdk` the detector it bundles,
`@laplace.live/rinnegan-sdk`.

```bash
bun install
bun run offline references/archive.lca   # run the CLI from source
bun run lint && bun run typecheck && bun test
bun run build                            # each package's dist/, what npm ships (built on pack/publish)
bun run compile                          # standalone apps/rinnegan/dist/rinnegan binary
bunx changeset                           # describe a user-facing change (see Releasing)
```

Tests that rely on real archives in `references/` are skipped when those files are absent. Postgres and Redis store
tests run when `RINNEGAN_TEST_DATABASE_URL` / `RINNEGAN_TEST_REDIS_URL` are set.

## Releasing

Versions and changelogs are managed by [Changesets](https://changesets.dev). Never bump `version` in a
`package.json`, push a release tag, or edit a `CHANGELOG.md` by hand.

1. Every user-facing change ships with a changeset in the same commit. Run `bunx changeset`, or create a file under
   `.changeset/` directly:

   ```md
   ---
   "@laplace.live/rinnegan": minor
   ---

   feat: Log in to Bilibili by scanning a QR code
   ```

   Use `minor` for new features and substantial behavior changes, and `patch` for fixes and small adjustments. Start the
   summary with `feat:`, `fix:`, `perf:`, or `chore:`, followed by a single capitalized sentence written for users—the
   prefix is stripped and the rest lands verbatim in `CHANGELOG.md` and the GitHub Release. CI, docs, and refactors with
   no user-visible effect do not need a changeset; `bunx changeset status` lists pending changesets. The CLI bundles
   the SDK, so an SDK change that CLI users will notice lists both packages.
2. When changesets land on `master`, the Release workflow maintains an open `chore: version packages` PR that bumps
   versions and updates each package's `CHANGELOG.md`.
3. Merging that PR publishes the new versions to npm, tags each one `<name>@<version>` (such as
   `@laplace.live/rinnegan@0.2.0`), and creates a GitHub Release from each new changelog entry.

The Release workflow publishes via npm [trusted publishing](https://docs.npmjs.com/trusted-publishers) (OIDC, no token
required), so each package's settings on npmjs.com must list GitHub Actions as a trusted publisher for repository
`laplace-live/rinnegan` and workflow `release.yml`.

## License

AGPL-3.0, except the SDK in [`packages/sdk`](packages/sdk), which is Apache-2.0.
