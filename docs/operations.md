# Codex Telegram: operation and recovery

A small, installable Telegram channel for one live Gelios Codex CLI session.
Multiple paired private-chat users and the tmux terminal can steer the same
active Codex turn. Codex chooses whether and when to reply through an MCP tool;
the bridge never mirrors the final response automatically.

## Runtime

```text
Telegram private chats, added groups ──> bridge ──> Codex app-server (stdio)
tmux Codex TUI ──WebSocket/Unix socket──^ 
Codex MCP tool ──owner-only control socket──> Telegram
```

The runtime is dependency-free JavaScript for Node.js 18 or newer on Linux or
macOS. Linux reads process and boot identity from `/proc`; macOS asks the system
`ps`, `pgrep`, and `sysctl` binaries. It keeps the
Bot API token outside the repository, listens only on owner-only Unix sockets,
and uses the host's existing Codex login, configuration, `AGENTS.md`, and saved
sessions. Every conversation runs in YOLO mode: the bridge applies `never` approvals and
the `:danger-full-access` permission profile to each one it starts, resumes, forks or
sends a turn to, whatever policy a terminal selects.

## Install

For the self-update flow, configure a reviewed moving branch such as `main`:

```bash
codex plugin marketplace add AXEG0/codex-telegram --ref main --json
codex plugin add telegram@codex-telegram --json
```

An immutable commit or release tag is valid for a pinned installation, but
the update commands can only refresh that configured ref and therefore
cannot advance beyond it.

Use the launch command in the root README after installation. The npm command installs the launcher; the native commands install the plugin. At launch, the dispatcher resolves the enabled native package, prepares the managed launcher, and opens the shared TUI with its MCP tools and instructions. It does not reinstall or enable plugins.

## Configure and pair

Launch the shared session using the root README. Create a bot with BotFather,
then invoke these skills in the local Codex terminal:

```text
$telegram:configure TOKEN
$telegram:access pair CODE
```

The bot supplies CODE after you message it. The controller authorizes only the
exact action entered through its trusted terminal connection; Telegram text
and stale or interrupted setup requests cannot authorize these commands.
Configuration attaches polling to the same native backend without replacing
the conversation. A token pasted into the CLI enters its conversation/model
context. `$telegram:configure rotate TOKEN` rotates a configured token locally.

The optional direct operator command retains hidden token entry outside Codex:

```bash
gelios-codex-telegram configure
```

The token is stored at
`~/.local/state/gelios-codex-telegram/.env` with mode `0600`; the state
directory is `0700`. The bridge excludes the token from child environments; pasting it into the local configure skill explicitly places it in the Codex conversation and model context.

`$telegram:access` without arguments shows access status. After pairing everyone,
`$telegram:access policy allowlist` ends pairing. Paired users share the selected
conversation, which runs in YOLO mode.

### Groups

Groups are off until the owner adds each one in the local Codex terminal, by
its negative numeric chat ID (`GROUP_ID` below, such as `-100…`):

```text
$telegram:access group add GROUP_ID
$telegram:access group add GROUP_ID --no-mention
$telegram:access group add GROUP_ID --allow USER_ID,USER_ID
$telegram:access group rm GROUP_ID
```

By default a member's message counts only when it mentions the bot by
`@username`, replies to one of the bot's messages, or matches one of the owner's
mention patterns (`$telegram:access set mentionPatterns ["^hey codex\\b"]`, a JSON list,
case-insensitive). `--no-mention` lets every message through; Telegram then
delivers them only after the bot's privacy mode is turned off in
[@BotFather](https://t.me/BotFather) (`/setprivacy`, Disable). With privacy
mode on, the bot sees only mentions and replies. `--allow` limits the group to
the listed members; without it every member counts.

A group joins the same shared Codex conversation. Members are contributors:
their messages are input, never controls. Commands such as `/model` do nothing
in a group, and only the owner's local terminal changes access. Messages sent
as a chat (an anonymous admin or a channel), by bots or by Telegram's service
account are dropped, as are messages from groups not added. Codex receives
each message with `chat_type=group`, the group's `chat_id`, the sender's
`user_id` and, in a forum topic, `message_thread_id`; its reply goes to that
chat and topic. A deleted reply target fails the reply instead of moving it,
and when Telegram moves a group to a new chat ID the reply fails with the new
ID, which the owner adds locally. Bursts are batched per chat, topic and
sender.

### Static access mode

`$telegram:access set accessMode static` makes the bridge read access once at
startup. Every check, input and output alike, then uses that snapshot; pairing
is off, since it writes at runtime, and a change the owner saves takes effect
at the next bridge start. `accessMode dynamic`, the default, rereads access at
each message and each outgoing call, so a revocation stops a reply between its
parts.

### Delivery settings

Set in the local Codex terminal with `$telegram:access set KEY VALUE`:

| Key | Values | Default |
| --- | --- | --- |
| `replyToMode` | `first`, `all` or `off`: which parts of a split reply thread under `reply_to` | `first` |
| `textChunkLimit` | 1 to 4096 characters per plain message | 4096 |
| `chunkMode` | `newline` prefers paragraph, line and word breaks; `length` cuts at the limit. A part of only whitespace is dropped | `newline` |
| `receiptReaction` | a supported reaction emoji the bridge sets on each new admitted message, or `off` | `off` |

An invalid value is refused when set, and a reply refuses to send while
`config.json` holds one. The `ackReaction` key of older builds stays ignored,
so no earlier setting turns receipt reactions back on. Codex can also choose a
`format` for each reply and edit: `rich` (default), `text` or `markdownv2`.

### Typing and alerts

Typing shows in Telegram for the whole Codex turn, not only Telegram's five
seconds. A turn started by Telegram input types in that input's chat and topic.
Every turn also types in the last paired private chat that wrote to this
bridge since it started, as in the Claude plugin: each tick adds that chat
while the turn's own activity, a subagent's not counted, is within
`stuckMinutes`. A turn started in the terminal, by the heartbeat or by any
other local path types there alone; with no such chat, it types nowhere. Typing ends with the
turn, and pauses while Codex waits for an answer in the terminal (its native
waiting state). A subagent's work counts as the turn's activity, but a subagent
still running after its turn ended does not keep typing on.

The bridge sends three kinds of notice on its own, each with one "back to
normal" message per episode:

- **No activity:** a running turn showed no activity for `stuckMinutes`
  (10 unless set). Activity is the start or end of a turn, item or hook, a
  subagent's included; output, retry notices, token counts and input are not. A long
  command or tool reports nothing until it ends, so the notice says only that
  no activity was observed, never that the work finished or stopped. It goes
  to each chat the turn types in, and typing pauses. When the turn's own
  activity resumes, typing comes back only in the last private chat.
- **Idle:** the session showed no activity or input for `idleMinutes`
  (45 unless set), counted from the bridge's start. This one goes to
  `healthChat` when that is set, and otherwise needs `alertChat`, the
  private chat of a paired administrator who is not a bot,
  and only a bridge that polls the bot with no conflict since its last poll
  sends it. Polling is not activity; a message accepted into a turn is.
- **Failed turns:** a turn that fails on a lasting error, or after the
  temporary-error retries below, tells each chat and forum topic whose
  message started it, in that topic and as a reply to that message, once per
  run of failures. A message steered into a running turn, and a
  terminal, scheduled or subagent turn, adds no recipient. The run ends, with
  one message to each chat told, when a turn completes with a Codex answer; an
  interrupted turn, a shell command or a compaction does not end it.

A notice about a bot's chat goes to `alertChat` instead, or nowhere without
one; there a failure notice names the chat it is about. Whether a private chat
is a bot's is Telegram's own answer: from a message the chat sent, recorded
with the journaled input and a saved retry so a restarted bridge still knows
it, kept across a token change, or from a lookup. A no-activity notice asks
Telegram nothing, as in the Claude plugin: a pinned bot, or a chat Telegram
already called a bot's, goes to `alertChat`, and any other chat gets the
notice itself. A failure notice about a chat Telegram has not classified waits
in the journal against that chat, asks nothing at the failure itself, and asks
Telegram from the next 4-second tick, on each tick for 30 seconds from the
failure's first try in this bridge process. That window is one per failure,
shared by every chat it notifies. A chat whose lookups failed, or that Telegram
refused, gets no more lookups once the window is over, and a chat first reached
after it gets one try: then the notice goes to `alertChat`, or nowhere without
one; there `alertChat` hears once per run of failures. `alertChat` must be a paired administrator's private chat that
Telegram does not call a bot: the bridge asks Telegram when the key is set and
before each notice, and refuses the setting when Telegram cannot answer. With
no bot token configured yet, the check waits for the first notice.

`healthChat` names a person who watches the session's health without owning
it: the idle notice and its recovery go there in place of `alertChat`, and
nothing else does. It needs no pairing and no role, and gains nothing by the
setting: no access, no answer to a question, no control, and no notice about
a bot's chat or the stall event, which stay with `alertChat`. A paired chat
can be set too. It must be a private chat that Telegram does not call a bot
and that the access policy pins no bot to; the bridge asks Telegram when the
key is set and before each notice, and refuses the setting when Telegram
cannot answer, as it cannot for a person who has never written to the bot,
whom Telegram also lets no bot reach. Its notices go as plain text with no
reply target or topic, and a notice queued for a chat the key no longer
names is dropped. Set the keys with `$telegram:access set KEY VALUE`:

| Key | Values | Default |
| --- | --- | --- |
| `stuckMinutes` | minutes from above 0 to 10080 | 10 |
| `idleMinutes` | minutes from above 0 to 10080 | 45 |
| `alertChat` | the owner's numeric private chat ID, or `off` | none: no idle notice without `healthChat` |
| `healthChat` | a person's numeric private chat ID, or `off` | none: the idle notice goes to `alertChat` |

Notices are journaled in `runtime.json` under `alerts` (version 1) before they
are sent, in order per chat, and each waits until it is sent, with no bound.
Each try checks the access policy again; a chat the policy refuses, or that
Telegram refuses with any 4xx answer but a rate limit (a wrong token and "not
found" included), stops getting them, and a server error, lost answer or rate
limit is retried later. A failure notice whose message Telegram can no longer
reply to goes again at once as a plain message in the same chat and topic. A
notice sent a minute or more after
what it reports says when that was observed. A lost Telegram answer means a
notice can arrive twice. A restarted bridge sends what is still pending and
starts its clocks again at its own start. The bridge cannot report its own
death; `poll-health.json` in the state directory, rewritten only after each
`getUpdates` that returns ok, lets an outside check see that polling still
completes. It stops advancing while polling pauses for backpressure or an
update, and it is unrelated to the scheduled heartbeat. `status` shows the
settings, typing chats, open episodes, pending notices and the current run of
failures as `monitoring`.

### Other bots

Another Telegram bot, such as another agent's, pairs with the bridge the way a
person does. Telegram delivers a private message from one bot to another only
when both bots have Bot-to-Bot Communication Mode on in
[@BotFather](https://t.me/BotFather) (Bot Settings), and the sending bot names
this one by its `@username` the first time
([Telegram's bot-to-bot rules](https://core.telegram.org/bots/features#bot-to-bot-communication)).

1. Turn on Bot-to-Bot Communication Mode for both bots.
2. Pair yourself first, so the bot does not become the first, administrator,
   user. Then open pairing in the local Codex terminal:
   `$telegram:access policy pairing`.
3. Have the other bot message this bot. The bridge answers that chat with a
   pairing code, as it does for a person.
4. Approve the code, then end pairing:

   ```text
   $telegram:access pair CODE
   $telegram:access policy allowlist
   ```

   With someone already paired, the bot gets the contributor role, which keeps
   it out of the administrator session controls; `$telegram:access` shows it.

A bot that has never written to this one cannot be reached by its numeric ID
alone: Telegram accepts such a message and never delivers it. Pin it locally
with its ID and username, then let the first reply open the chat:

```text
$telegram:access bot BOT_ID @USERNAME
```

The username is never an identity. When Codex first replies to that bot, the
bridge checks that Telegram resolves `@USERNAME` to `BOT_ID` and calls it a
bot, then sends only a fixed opener (`Opening this chat. Reply with any message
so the next ones can follow.`) to the username. Codex's own reply is not sent,
and the tool says so. Once the bot's own message arrives from `BOT_ID`, replies
go to `BOT_ID`. If the opener lands in another chat, first contact stops until
the owner pins the bot again. No handshake repeats on its own, and the opener
is never sent twice for one pin: a lost answer or a 5xx counts as possibly
sent, and only a refusal Telegram answered (4xx) lets a later reply try again.

Codex answers the bot through its reply tool, in the bot's chat. On its own,
the bridge sends that chat only pairing answers, replies to its slash commands
and the notice when a turn fails after its retries, so an exchange goes on only
while Codex chooses to reply. Telegram warns that two bots answering each other
can loop. A paired bot is a remote operator like any paired person, and roles
are not sandbox boundaries (see [Security model](#security-model)): pair only a
bot you control or trust.

### Optional speech-to-text

The bridge can transcribe authorized Telegram voice notes and audio files with
OpenAI `gpt-transcribe`. Pass the **name** of the host's scoped audio-key
environment variable, never the key value itself:

```bash
gelios-codex-telegram bridge --detach \
  --transcription-api-key-env AGENT_OPENAI_AUDIO_API_KEY
```

Without this option, transcription is inactive and attachment behavior is
unchanged. If the option names a missing or empty variable, bridge startup
fails instead of silently disabling transcription. The selected credential is
used only by the bridge for the OpenAI request; it is not stored and is removed
from the Codex app-server and MCP child environment.

`gpt-transcribe` is the default model. `$telegram:access set transcriptionModel
MODEL` selects `gpt-4o-transcribe`, `gpt-4o-mini-transcribe` or `whisper-1`, and
`$telegram:access set transcriptionLanguages en,pt` gives language hints.
`gpt-transcribe` sends each hint as a repeated `languages[]` field; the other
models take one `language` hint, and more than one is refused rather than
dropped. Every request asks for JSON and reads its `text` field. An unknown
model or language code is a configuration error: the message arrives with its
attachment and no transcript, and no other model is tried.

One 30-second deadline starts when a voice or audio message's preparation
begins and covers the file lookup, download, conversion, upload and answer;
bridge shutdown ends it too, and a cut conversion is killed and reaped before
its temporary directory goes. Time waiting in the queue before that is logged
apart, as `queuedMs`.

Audio sent for transcription leaves the host and is processed by OpenAI.
Transcripts are marked as automatic and potentially inaccurate, while the
original opaque attachment handle is retained on success and every runtime
failure. Inputs are limited to 20 MiB and ten minutes. Telegram OGG/Opus voice
notes require `ffmpeg` on `PATH` for a lossless WebM container conversion;
documented OpenAI input formats are uploaded directly.

For a private GitHub marketplace, also pass the name of its credential slot when
starting the detached bridge:

```bash
gelios-codex-telegram bridge --detach \
  --transcription-api-key-env AGENT_OPENAI_AUDIO_API_KEY \
  --marketplace-auth-env AGENT_GITHUB_TOKEN
```

After startup succeeds, the bridge saves an owner-only launch profile containing
the environment-variable names and normalized restart arguments. It never saves
their values. Codex inherits the launcher's environment except the bridge's
bot token, selected transcription key and marketplace credential, including aliases
containing those private values. Without an explicit marketplace slot, `GH_TOKEN`
and `GITHUB_TOKEN` are withheld. Other settings are neither classified nor redacted
as credentials. The Telegram MCP process retrieves the same filtered environment
through the owner-only bridge socket because native MCP startup uses an allowlist.
Other MCP servers retain their native environment configuration.

`--codex-runtime-env` is accepted for saved-profile compatibility; no flag is needed
for a new setting. The packaged askpass helper releases the marketplace credential
only for `github.com`. Launcher environment values are never saved in profiles.

DM the bot once. It returns a six-character pairing code. Approve that exact
code locally:

```bash
gelios-codex-telegram access pair a1b2c3 --alias Jake --role admin
gelios-codex-telegram access list
gelios-codex-telegram access policy allowlist
```

The first paired user defaults to administrator; later users default to
contributor. Both roles can steer turns. Pairing, revocation, roles, and policy
can only be changed from the local terminal.

### Telegram session controls

Telegram cannot create a fresh conversation. `/new` is removed from the menu
and rejected if sent manually; saved requests cannot create a conversation
after restart.

Paired administrators can control the active Codex chat directly:

- `/model` loads the current app-server model catalog and opens an inline model
  picker, followed by that model's supported reasoning efforts.
- `/reasoning` opens the live reasoning-effort list for the current model.

A final model/effort selection updates the loaded thread and writes both user
defaults in one version-checked Codex config batch. Picker callbacks are bound
to the originating chat, administrator, message, and Codex thread; each picker
expires after ten minutes and can be used only once. Contributors cannot invoke
these controls.

## Direct runtime invocation

Gelios normally supervises this automatically. For development:

Start the bridge in the background when the Codex TUI should use the same
terminal. The command waits until the bridge is ready, then reports its PID,
socket, and log path (`~/.local/state/gelios-codex-telegram/bridge.log`):

```bash
gelios-codex-telegram bridge --detach --workspace "$HOME/work"
gelios-codex-telegram tui
```

Every line in `bridge.log` starts with the UTC time it was written. Telegram
polling failures are numbered as a consecutive streak (`polling error (…);
consecutive failure N, retrying in Ns`), and the first successful poll after a
streak logs one `polling recovered after N consecutive failures over <duration>
(first at <time>)` line. One outage reads as one numbered streak; scattered
transient failures each read as failure 1 followed by its recovery. A reply or
edit of Codex's own whose outcome is unknown opens a stall record (see [Message
and attachment behavior](#message-and-attachment-behavior)) with one `stall
record opened: since=<time>; by <send>` line, and its close logs one `stall
record closed: since=<time>; until=<time>; closed by <method>; <each send>;
event=<id>` line, the method marked `(probe)` when the probe's answer closed it
and each send named with the times its handler began and ended.

A Telegram `429 Too Many Requests` holds every Telegram call the bridge makes
until the `retry_after` it names has passed, logged once as `<method> was rate
limited (429); holding every Telegram call for <duration>, until <time>`.
Polling, replies, edits, callback answers and file fetches wait out the hold;
typing is skipped during the hold. Agent-chosen reactions retain durable
desired state and retry after the hold. The transport adds no automatic receipt
or completion reactions; startup retires previously persisted receipts without
re-adding them or erasing agent-chosen reactions.
The hold is saved in `runtime.json`, so a restarted bridge keeps
it, capped at its own length so a clock step cannot stretch it. A poll that
failed under a hold logs the delay it actually waits, and stopping the bridge
ends a hold wait at once.

For foreground development in separate terminals:

```bash
# Development terminal 1
gelios-codex-telegram bridge \
  --workspace "$HOME/work" \
  --socket "$HOME/.local/state/gelios-codex-telegram/app-server.sock" \
  --control-socket "$HOME/.local/state/gelios-codex-telegram/control.sock" \
  --codex-bin "$HOME/.local/bin/codex" \
  --terminal-name Alex

# Development terminal 2
gelios-codex-telegram tui
```

The bridge remembers the conversation Telegram is bound to and the first
terminal's app-server handshake in the owner-only `binding.json` of its state
directory. After a bridge or host restart it replays that handshake and resumes
the bound conversation itself, so Telegram works before any terminal attaches.
Reattach with `gelios-codex-telegram tui`; it resumes the selected conversation.
The native TUI `/resume` picker moves Telegram to the chosen conversation.
When Telegram changes the selection, the launcher replaces only its frontend,
restoring terminal settings before resuming the new thread. It does not launch
another app-server, inject keyboard commands or overwrite conversation IDs.
The controller rejects stale turn submissions during that boundary. Direct
`codex --remote` clients retain native Codex selection behavior; use the plugin
launcher for automatic following. A live tmux session preserves the TUI
through an SSM disconnect.

### Optional idle heartbeat

Heartbeat is disabled by default. Its owner-only `heartbeat.json` stores the
cadence, prompt, next due time and pending delivery identity. Configure the
running bridge without a host timer or another Codex process:

```bash
gelios-codex-telegram heartbeat enable --every 1h --prompt-file /path/heartbeat.txt
gelios-codex-telegram heartbeat status
gelios-codex-telegram heartbeat disable
```

The prompt file is configuration, not a generated skill. Enabling heartbeat
is disabled by default. A due tick waits while the selected
thread is busy or human input is pending, and missed ticks coalesce into one
delivery. It only uses `turn/start`; it never steers or interrupts human work,
creates a thread or replaces the binding. A persisted client-message identity
lets restart recovery reconcile an accepted turn before retrying it. A changed
conversation cancels an unaccepted pending delivery on the previous thread.
Disabling stops future deliveries; work already accepted by Codex continues.
Heartbeat events and delivery failures are recorded in local state/logs. No
Telegram progress panel or recovery notice is sent automatically.

### Run under a systemd user service

Add `--systemd-unit <name>.service` to the bridge arguments to hand supervision
to a systemd user service. The unit's `ExecStart` runs the managed launcher
(`~/.local/bin/gelios-codex-telegram bridge … --systemd-unit <name>.service`) in
the foreground and supplies the credential slots itself. That bridge ignores
stdin EOF and records the launch profile, so `update` replays the unit.

Prepare that launcher with the plugin's installer before starting the unit:

```sh
codex-telegram telegram setup --prepare --state-dir ~/.local/state/gelios-codex-telegram
```

Use the managed launcher path above in `ExecStart`; do not create a link into a
version folder under Codex's plugin cache. The installer and bridge retain the
complete committed build under the bridge state directory's `runtime-builds/`.
The service entry point, update candidates and committed launcher use these
durable copies. Codex can replace its own cache without breaking a service
restart or the launch profile.

The required Telegram MCP also loads this durable build. Its native declaration
starts Node with an inline entry point and `/` as its working directory, so
neither its command nor its loaded code depends on a cache folder surviving.
The bridge supplies the selected build before starting app-server. During an
upgrade from a preceding bridge, the entry point can read that bridge's selected
durable build through the existing owner-only status socket. It makes one
request, with no retry, and rejects a root inside Codex's plugin cache. Retained
rollback snapshots outside that cache also remain usable.
Launch with `codex-telegram` so the bridge owns build selection and retention.

The bridge checks the installed build after startup and every 30 seconds. A
changed build moves through the updater's existing journaled cutover only when
no turn is in flight in any conversation of the bridge's app-server, a subagent
the bound conversation spawned included, and no TUI is attached. An attached TUI is never closed for
an automatic update. A failed automatic candidate is recorded owner-only by its
content digest and is never retried automatically. `codex-telegram telegram status`
shows the pending or refused candidate in `automaticBuild`, including its digest
and refusal reason. The running build checks stable identity, ownership and
content invariants, pins the complete candidate outside the native cache, then
invokes that candidate's `scripts/update.js --validate-candidate` protocol.
The candidate validates its own entry point and assets; the running build does
not compare them with its own bootstrap or release-specific file list. A turn or TUI that becomes
busy during preflight defers the update without blocking the candidate. Installing a different digest
or running a manual update clears the block. An active update unit blocks another
automatic launch, including while the replacement bridge starts. Detaching the TUI lets the next idle check apply the pending
build; restarting before that check still runs the durable committed build. A
systemd installation runs the updater in a separate transient user unit, so
stopping the bridge cannot kill the updater. Runtime and transcription
credentials stay with the bridge service.

After a successful commit, the updater removes unreferenced durable builds. The
committed and running builds, active transaction references, and builds leased by
live processes remain. Build creation and collection share a lock; stale
process-identity leases expire during collection.

The conversation, workspace and channel state remain in the existing state
directory. The status response includes `pluginVersion` and `pluginRoot`; MCP's
initialize response reports its own version for comparison.

`bridge --detach --systemd-unit <name>.service`, which `update` runs for a
candidate or its rollback, refuses while the unit is active, writes a one-shot
owner-only handoff naming its own plugin build and instance ID, runs
`systemctl --user start`, and waits for that exact instance on the control
socket. The launcher honours the handoff; a crash restart or a boot runs the
managed launcher. Use `Restart=on-failure`: an update stops the bridge with exit
status 0 and starts its replacement through the unit. The detached caller's
credential values are never forwarded to the service.

## Restart a supervised bridge when idle

Telegram messaging is a client of an independently running Codex runtime.
A bridge restart or plugin upgrade keeps the native process, conversation and
background jobs running. A detached job does not make the bridge busy or delay
Telegram maintenance. Active turns still delay the managed idle restart.

For a bridge started with `--systemd-unit <name>.service`, request a restart
through the running bridge:

```bash
codex-telegram telegram restart --timeout 15m
codex-telegram telegram status
codex-telegram telegram restart --cancel <request-id>
```

To request the restart and return only with its outcome, add `--wait`:

```bash
codex-telegram telegram restart --timeout 15m --wait
```

The timeout is required: a positive duration ending in `ms`, `s`, `m`, `h` or
`d`, at most 365 days. The response names the request ID, request time and
deadline. A repeated request while one is pending returns that request; it
does not extend its deadline. Cancellation requires its exact ID and works
only before systemd handoff. A missing user service manager, a unit that does
not own this bridge, or a unit that forbids restart is refused.

Waiting leaves normal work running, including turns started after the request.
`status.idle` reports readiness/restoration, active turns and retries, queued
inputs and controls, batching, ingress, replies awaiting Telegram acceptance,
native requests, an attached TUI and update activity. It also counts, as
`runningThreads`, every conversation in the bridge's app-server with a running
turn, the subagents the bound conversation spawned included, and lists them in
`runningThreadIds`. Every blocker must clear.
A deadline records the remaining blockers and never forces a stop. Detach the
TUI to allow restart; the command never detaches it for you.

`status.activity` reports native turn activity as the app-server sends it: the
bound conversation's open turn and its open tools, the last turn's outcome
(`completed`, `failed`, `interrupted`, or no status when its thread unloaded or
closed first), a native waiting state such as `waitingOnUserInput`, the
subagents the conversation spawned that still run, at any depth, and the time
of the latest activity. Activity is the start or end of a turn, item or hook in
the conversation or its subagents; streamed output, repeated running states,
retry notices and token counts are not. A thread counts as a subagent once its
spawn record links it to the conversation. The clocks start when the bridge
starts. The record only observes: it sends no request and changes no typing,
notice or restart behavior.

The final idle decision closes turn admission and persists the owner-only
`restart-request.json` before queuing `systemctl --user --no-block restart`.
Restart and updates share a reservation, so they cannot commit together. The
manager owns the job outside the bridge's control group and starts the current
loaded unit definition. Run `systemctl --user daemon-reload` before requesting
restart when unit files changed; saved launcher arguments do not replace the
unit's current `ExecStart` or environment. Direct `systemctl restart`, `stop`
and signals stop messaging immediately; the independent Codex runtime and its
jobs continue. Events received during the gap are buffered and replayed to the
new messaging client. Telegram tool connections drain current calls when the
plugin build changes, then reload tools and instructions from the new build.

## Native runtime lifecycle

The runtime supervisor owns one native app-server and keeps its stdio connection
and conversation subscriptions open across messaging replacements. On Linux a
supervised bridge starts a separate `codex-telegram-runtime-<state-hash>.service`
user unit. Standalone launches use an independent process group, also on macOS.
The unit or process survives stopping the messaging bridge; a box reboot ends
running work. The next bridge start starts a runtime and resumes saved history.

`codex-telegram telegram status` includes the runtime's instance ID, native PID
and unit name. Without a running bridge, inspect the supervisor directly:

```sh
codex-telegram telegram runtime status
```

Plugin updates retain the current Codex process and its launch environment.
Installing a new Codex binary does not replace that running process. To adopt
the binary or change native runtime credentials, finish active work and jobs,
exit the terminal, stop the messaging bridge, then explicitly stop the runtime:

```sh
systemctl --user stop <bridge-unit>.service
codex-telegram telegram runtime stop
systemctl --user start <bridge-unit>.service
```

For a standalone bridge, end messaging with Ctrl+C, run the runtime stop command,
then launch `codex-telegram` again. The stop command refuses while messaging is
attached. A runtime stop ends native work; it does not erase conversation
history. The next launch resumes the same saved conversation.

The first upgrade from a release before 0.4.24 requires a one-time operator stop.
Finish active work and background jobs, exit the terminal, then stop the old
bridge service with `systemctl --user stop <bridge-unit>.service`. For a standalone
bridge, stop that bridge from its parent terminal. Upgrade the launcher to the
current release and run `codex-telegram update` from that parent terminal.

Migration refuses every running embedded runtime, even an idle one. It never
classifies native startup processes or configured MCP helpers as user jobs.
A missing control socket does not bypass a live poller lock, active service or
remaining service cgroup. The operator must finish work before the explicit stop;
these checks do not prove that arbitrary detached jobs have finished. The current
updater starts the independent runtime directly and resumes the saved conversation,
instead of relaunching the old embedded owner. Setup follows the same stop rule.
Legacy automatic cutovers are refused before shutdown; retained legacy updater
programs do not acquire the new procedure. Subsequent messaging replacements
preserve the independent native runtime and jobs.

The runtime inherits the bridge's configured Service execution restrictions and
resource limits through a managed runtime drop-in: memory/CPU limits, file limits,
sandboxing and priority stay applied. Lifecycle commands, runtime deadlines, environment and credential
delivery remain with their respective owners. Unit-specific specifiers are refused
instead of silently changing their meaning. Before migrating, use
`systemctl --user edit <bridge-unit>.service` to replace those values with literals;
for example, replace `SyslogIdentifier=%N` with `SyslogIdentifier=codex-session`.
Use literal paths for path directives too. Operator runtime drop-ins remain available
for additional runtime settings; they do not bypass invalid inherited source values. A running runtime retains the environment and policy
from its launch; `status.runtime.environmentChanged` reports changed credentials or
environment on reconnect without storing either value. Adopt changed policy or
credentials with an explicit runtime stop after work finishes.

The launcher validates the complete state path before starting the unit. When
messaging is already in a user namespace, a transient user-manager coordinator
performs that host-side validation and launch or stop without native credentials.
The coordinator checks its code tree before import and exits after the operation.
Inside a user namespace with unmapped root ownership, the supervisor verifies the same private directory's device/inode identity and uses
that directory as the boundary for descendant checks. This supports user
namespaces where host-root ownership is unmapped without trusting the overflow
UID or relaxing owner/permission checks. Replaced state directories are refused.
Explicit runtime stop removes the managed policy after the unit finishes; the
next start writes the current source policy again.

Downgrading to an embedded-runtime build while a persistent runtime is running is
refused. If the first upgrade fails after starting the persistent runtime, recovery
keeps compatible messaging code selected and reconnects to that native process.
The embedded snapshot is never launched over an existing persistent runtime. If
reconnection fails, the journal and compatible launcher remain for a later retry.

The owner-only `runtime.sock` authenticates by filesystem ownership. Credentials
reach the supervisor in memory, never in unit properties or its state records.
Offline protocol buffering applies backpressure instead of dropping tool or
completion events. A second messaging owner is refused. An unsupported runtime
protocol is refused with the existing runtime left running.

`status.restart` retains the request's timestamp, deadline, phase and outcome.
The replacement resumes the existing binding and completes the request after
readiness; it never submits that request a second time. Telegram arrivals
during handoff remain in the durable input journal or at the unconsumed API
offset for delivery after startup. If the bridge is unavailable, `status`
exits 1 and reports the retained request and unit state, including a failed
start. Replacement readiness has a 20-second reporting deadline starting when
the replacement process begins, separate
from the operator's idle-wait deadline; expiry never signals the replacement.
An uncertain manager response keeps admission closed until the manager proves
the restart job ended without replacing the bridge.

Without `--wait`, the command returns at once with the pending request. With
`--wait`, it makes the same request, follows that request ID through `status`
every half second, and prints only the final `status.restart` record. A
waiting request made while another is pending follows that one.

| exit | outcome |
| ---: | --- |
| 0 | `completed` |
| 1 | the request was refused, the bridge could not be reached, or the request's record was replaced or removed |
| 2 | `failed` |
| 3 | `cancelled` |

The wait follows the request across the old process's exit and the
replacement's start. Only a phase a bridge wrote ends it. A control socket
that does not answer means still waiting, and so does the unit state `status`
reports while the bridge is unavailable, a failed unit included. The bridge
that took the request settles it by its deadline. Once it has handed off, the
wait follows that bridge and then the unit's stop job, and allows the
replacement 40 seconds after both the deadline and the stop: the 20 seconds a
supervised start allows a unit's process to answer, plus the replacement's
20-second readiness deadline. A replacement
that has not written the outcome by then, because it never starts, crashes
in a loop or never finishes its own startup, is reported as `failed` with the
last answer in `reason`; the wait never writes the request. Interrupting the
wait leaves the request in place; read it with `status` or cancel it with
`--cancel`.

## Legacy plugin-only update

For the current installation, use the [combined updater](#combined-installation-update).
The original managed launcher retains this plugin-only operator command. Exit
the Codex TUI and run it from the parent shell:

```bash
gelios-codex-telegram update
```

This command updates only the native plugin and its backend. Every published plugin artifact
must carry a new manifest version or cachebuster whenever any file changes.
The updater hashes the complete trusted running and candidate plugin trees. An
identical same-version candidate performs the same transactional bridge
replacement as a plugin release, reconnecting to the existing native runtime.
Changed content under a reused version is
rejected before bridge shutdown and the durable running launcher is restored.
This prevents a moving marketplace ref from silently treating different bytes
as the same release. Adopting a newly installed Codex binary requires the
explicit [runtime stop](#native-runtime-lifecycle) after current work finishes.

An installation from before this command existed has neither the command nor
its saved launch profile. Install the first supporting release through the
normal marketplace flow and start its detached bridge once with the desired
credential-slot options; subsequent releases use the command above.

The command discovers the installed plugin and marketplace from Codex JSON
output, then creates a durable owner-only copy of the running plugin outside
Codex's versioned cache. The managed launcher is atomically pointed at that copy
before any marketplace refresh or install can prune the prior cache entry. All
subprocess supervisors beyond that boundary also run from the durable copy. The
old bridge stays live while the candidate manifest, MCP wiring, files, and
JavaScript syntax are validated.

Activation is refused while a turn runs in any conversation of the bridge's
app-server, a subagent's included. Otherwise the exact bridge
instance drains ingress and shuts down itself; the updater never signals a PID.
The candidate receives a pre-recorded instance ID, starts from its absolute
cache path, and must pass the control-socket health check before the launcher is
committed. A failed cutover starts a compatible pinned recovery build. Recovery
pins the launcher too, so it does not keep an unused transaction snapshot alive.

Initial starts, manual and automatic plugin-only cutovers, combined cutovers and
all recovery exits wait for the bridge's saved-conversation restoration verdict.
The definitive thread and workspace are captured after the previous bridge stops.
A valid in-progress restore may take longer than one RPC; only consecutive failed
control reads have a 15-second limit (30 seconds for compatible runtime recovery).
A reported temporary or permanent restoration error ends the check immediately.
The bridge's own retry can still heal a temporary error. An automatic failed
candidate stays blocked for that content digest until another digest arrives or a
manual update clears it. A manual update of a live bridge with failed restoration
can therefore refuse earlier than it did before.

Added policy checks apply only to restores this run started, when the restored
code matches this updater or a candidate whose digest-bound validation receipt
explicitly reports `restoresYolo: true`. Older plugin-only candidates still get
thread and workspace checks. The combined update retains its existing YOLO check.
A terminal's between-turn policy selection is not an initial-live refusal.

After safe mechanical recovery, a verified bridge's conversation failure is
reported with a nonzero exit, but its journal is cleared. Missing conversations
keep their binding and explicit-recovery state; no replacement is created. Unknown
owners, unavailable control, a retained native-runtime mismatch or an active
supervised command keep the journal and name `codex-telegram update` for recovery.
A recorded runtime proven gone after a boot change or explicit runtime stop does
not prevent a new runtime from completing recovery. An old process that might
still be live keeps its protection. Changed credentials, pairing or channel settings are diagnostic when recovery keeps
the exact previous bridge before candidate start or native mutation: an in-run refusal
retains its original outcome and a later run continues to its normal update checks;
other recovery exits report these changes with a nonzero result after settlement,
retaining the current file state. A successful update still verifies those files before commit.
At a safe pre-stop refusal which keeps the previous bridge, a protected-file change
is diagnostic and the original busy outcome stands. A bridge restoration failure still fails.
Automatic admission does not retry a retained journal. A changing live binding is
busy only when no unresolved transaction remains.

Under the existing update lock, an early sweep and a final eligible sweep remove
unused generated transaction folders, including historical and temporary ones.
They protect the executing updater, current journal, launcher target, live bridge
and any recovered transaction still supervising this run's commands. A run which
ends before its final sweep leaves that last protection for the next update.
Unknown references or removal errors defer cleanup visibly. There is no background
collector.

Codex CLI does not expose a complete installed-plugin selection rollback. If a
failure happens after `codex plugin add`, snapshot recovery restores the live
bridge and managed launcher, but Codex may still list the candidate as its
installed selection. A later successful update revalidates and commits that
candidate boundary.

Every phase is recorded in an owner-only transaction journal. Marketplace and
install subprocesses run in independently timed process groups, so they cannot
retain credentials or mutate the cache indefinitely if the updater disappears.
A subprocess the updater stops has ended only once no process of its group
still runs, a zombie waiting to be reaped aside; a process still running two
seconds after its kill fails the update, named with its state.
On the next invocation, a lock whose PID/start identity is dead is reclaimed;
the exact recorded transaction is recovered before updating continues. An
owner-controlled refused socket is treated as stale only after a reboot or
after every recorded PID/start identity is gone. An unknown or otherwise
indeterminate control socket fails closed and retains the journal.

Credential values must be available in the parent shell. The updater maps the
recorded marketplace-auth slot to `GH_TOKEN` only for the network marketplace
refresh; local candidate installation receives no marketplace credential. It
does not store, log, or place credential values in arguments. An unsupervised
restart preserves the launcher's environment; a supervised restart
receives its environment from the service unit. The bridge applies the same
credential exclusions before starting Codex. If Codex recorded a candidate before
a later phase failed, the next invocation revalidates that installed state and
completes forward from the durable snapshot.

## Message and attachment behavior

- Every terminal and Telegram ingress receives a stable source label, UTC
  timestamp, event ID, and bridge sequence. Sequence—not wall-clock time—is the
  ordering authority.
- Text arriving during reasoning or a tool call uses `turn/steer` and becomes
  visible at the next model boundary.
- Bursts from one sender are batched after 300 ms for text, 500 ms for photos
  or 1500 ms after a Telegram-sized paste fragment. Batches retain all message
  IDs, ordered text, reply context and photos, with a 12-message, 50,000-character
  limit and 7.5-second maximum window. Changing sender/reply target, a command
  or another media kind flushes the prior batch. Raw members are journaled
  before advancing Telegram's update offset, including across restart.
- User text/caption edits keep their message ID and arrive with `edited=true`.
  Unchanged text and duplicate deliveries do not reinject input; an edited
  slash command is an update to the conversation, not a channel control.
- Incoming messages, batches, edits, queued delivery, acceptance and failures
  produce no automatic reactions. Reactions are agent-chosen through the MCP
  tool. Startup clears receipts left by older builds without adding them again
  or erasing agent-chosen reactions.
- `telegram_react` sets a supported ordinary reaction or clears it with an
  empty emoji. `telegram_edit_message` edits text previously sent by this bot,
  renders it as `telegram_reply` does and retains the message ID. Both check
  current pairing. Text on a file whose caption holds a reply's text edits that
  caption, 1 to 1024 characters; text on a file with no text is refused, and
  nothing is edited.
- Question buttons: `telegram_reply` and `telegram_edit_message` take
  `buttons`, 1 to 4 rows of 1 to 4 distinct labels of 1 to 40 characters.
  The keyboard rides on the reply's last message (the last file when there are
  files), never on every part. The first admitted press reaches Codex once, as
  input marked `button=<label>`, and the keyboard is then swapped for one
  disabled button showing the choice. Until both are done, later presses get
  "This question was already answered."; then the question ends, as in the
  Claude plugin, and they get "This question is closed." In a group any admitted member may answer without a
  mention; private chats need the paired sender. Bots get no buttons. A press
  never authorizes anything.
  - The question and its answer live in `runtime.json` under `questions`
    (version 1, at most 1,000 questions; an answered one stays only until it
    ends). A question is recorded before its
    send or edit and settled by Telegram's answer. The first accepted press and
    its Codex input are one journal write, so a restart replays the same input
    through the usual reconciliation and never opens a second answer.
  - A send or edit that Telegram never answered leaves the question uncertain:
    the tool says so, nothing is sent again, and a press that matches the
    question's chat, message, revision and label still counts, unless another
    question already names that message. An edit gives
    the question a new revision first, so presses on the replaced keyboard are
    refused; a refused edit puts the old keyboard back.
  - Text alone removes a message's buttons, buttons alone keep its text, and
    an empty list removes them. An answered question whose input has not
    reached Codex keeps its slot; when every slot is held so, new buttons are
    refused. A press on an evicted or removed question reads "This question is
    closed."
  - Buttons are refused unless this bridge polls the bot, and after a poll
    ended in a 409 conflict until a poll completes, since a press reaches
    whichever process polls. A keyboard swap Telegram did not take is retried
    after a growing wait, up to eight times, then on the next press and at the
    next start.
  - Installing a build older than 0.4.21 is allowed: it ignores `questions`,
    so button presses stop until you move forward to 0.4.21 or later again.
- Reactions: a reaction a paired private sender adds reaches Codex as its own
  input, marked `reaction=<emoji>` and `reacted_message=bot` (a message this
  bot sent, quoted by its first 100 characters) or `reacted_message=unknown` (a
  message the bridge does not remember, such as one older than its message
  cache). Removals, custom-emoji and paid reactions, reactions in groups and
  reactions to the sender's own messages the bridge remembers deliver nothing,
  and a reaction never pairs anyone or changes access.
- Messages Codex sends mid-turn through its async tools,
  `send_message_to_user_async` and `request_user_input_async` (a question's
  options arrive as a list in its text), go to the one chat, and forum topic,
  that this bridge last exchanged a message with, in either direction, whatever
  started the turn. Last is the latest admitted Telegram input (a message, an
  edit, a button press or a reaction) or `telegram_reply` that Telegram
  accepted, by bridge sequence, read from `runtime.json`; the bridge's own
  notices, `telegram_edit_message`, `telegram_react` and terminal or heartbeat
  input never move it. A bot's chat gets the text as written, as
  `telegram_reply` sends it; a person or group gets a rich message, with no
  reply target. Only the bound conversation's messages go, each once, when its
  item completes; an attached terminal still shows them as before. With no
  exchange on record, as on a bridge used only from the terminal, nothing goes
  to Telegram and the log says so; the message stays in the conversation's
  history. Each is journaled with the notices under `alerts` before it is sent,
  as kind `message`, so it is retried, held in order per chat and sent by a
  restarted bridge as they are (see [Typing and alerts](#typing-and-alerts));
  a lost Telegram answer can send it twice, and a long message split into
  several Telegram messages is retried whole, so a part already sent can
  arrive again; it can land after a later `telegram_reply` that a retry did
  not hold, and a destination Telegram refuses for good stops getting both
  messages and notices. A sent one is journaled as a reply out, so it keeps
  that chat last, and a message sent late by a retry makes its chat the last
  one exchanged with when it lands.
- Sends of unknown outcome: Telegram's cloud Bot API can leave one bot's calls
  unanswered for minutes to an hour, a 502 after about 15 s or no answer at
  all, while other bots work. A `telegram_reply` or `telegram_edit_message`
  call whose request left and got a 5xx or no answer joins a stall record kept
  in the bridge's memory, and its result says `delivery unknown` (`edit outcome
  unknown` for an edit), since when Telegram has left this bot's sends
  unanswered, and not to send it again yet. Such a call joins whoever ended
  its wait: Codex's cancel and the tool server's own deadline both close the
  control connection, which the bridge cannot tell apart. A refusal Telegram
  answers (4xx), a call that never left and a local error after Telegram
  answered read as before, and the bridge's notices and the async messages
  above keep their own retries and never join. The record closes on the first
  write Telegram answers, ok or with a 4xx, that left after its last send
  ended: a send, an edit, a typing call, a reaction, a press's answer, or the
  probe, `setMyCommands` with the commands polling sets, sent a
  minute after the record opened and a minute after each probe settles, so a
  conversation that writes nothing still gets its event. Polls and reads
  (`getUpdates`, `getMe`, `getFile`, `getChat`, `getChatMember`) never open,
  hold or close it, since polls have answered while sends still failed. One
  input then reaches Codex the way a press does, journaled in `runtime.json`
  as a `telegram-stall-…` event. Its metadata line carries
  `event=telegram_stall`, `since` and `until`, with the owner's chat when
  `alertChat` names one, and no sender; it lists each send under To people, To
  bots, Cards (its message with buttons got no answer; a press on it still
  counts) or Edits, says what to do with each, and warns that messages sent to
  the bot in the last 24 hours may still arrive. So a reply can reach its
  reader twice, the second marked as a possible repeat; the bridge itself
  sends nothing again. The event does not move the chat async messages go to.
  A restart loses an open record; an event already journaled is delivered
  after it.
- After a Telegram message is prepared, the bridge renews Telegram's typing
  indicator every four seconds while that Codex turn remains busy. It stops on
  turn completion, permanent ingress failure, or bridge shutdown; an interim
  Telegram reply does not hide that the turn is still busy. See
  [Typing and alerts](#typing-and-alerts) for terminal turns and notices.
- A Telegram turn that fails on a temporary Codex error (`serverOverloaded`,
  `rateLimitExceeded`, `flexUnavailable`, `internalServerError`, or a failed or
  dropped HTTP or response stream) is continued by a turn the bridge starts
  itself, after waits of 1 s, 2 s, 5 s, 10 s, 30 s, 1 min, 2 min and 5 min. A
  turn that starts in the meantime continues the conversation instead, and its
  end settles the retry. A lasting error, or a failure after the last wait,
  sends each chat and forum topic whose message started the turn one message
  with Codex's error, in that topic and as a reply to its last such message, once
  per run of failures (see [Typing and alerts](#typing-and-alerts)), recorded in
  `runtime.json` as a `telegram-out-…` event whose `source` is `Bridge`. A
  pending retry is saved in `runtime.json`, so a
  restarted bridge resumes it, and `status` shows it as `turnRetry`. A turn
  the stall event above reached is retried the same way; the event has no
  chat, so its lasting failure sends no message.
- Photos become Codex `localImage` input after authorization. Documents,
  voice/audio, video/video notes, stickers, and animations retain an authorized
  opaque attachment handle. With transcription configured, authorized
  voice/audio is also downloaded automatically and its marked transcript is
  added to the same Codex message; every failure falls back to the handle.
- `telegram_reply` sends GitHub Markdown as a Telegram rich message (Bot API
  10.3), so tables, headings, task lists, quotes, code and collapsible details
  render natively. A long reply is split between blocks, each part within
  30,000 UTF-8 bytes and 400 top-level blocks; a table too long for one part
  repeats its header, and a code block is closed and reopened. In a reply or an
  edit, a table on the line right after a paragraph, which Telegram would show
  as part of that paragraph, gets one blank line above it, quote markers
  included, unless that would take its part past the part's size or block limit
  or the table past Telegram's 20 columns or 16 levels, or the table sits where
  Telegram's reading was never checked, such as inside raw HTML or with a
  picture in a cell; such a table goes out as written. A part Telegram
  rejects (400) or a Bot API server without rich messages (404) gets the text
  as written, in plain messages of up to 4096 characters. A paired bot always
  gets the text as written, since a rich message carries no text for it to
  read. The delivered `telegram-out-…` event in `runtime.json` lists the rich
  messages in `richMessageIds`. `telegram_reply` also sends photos and
  arbitrary document types to a paired private chat. Outbound paths are restricted to the active
  workspace and the session inbox/outbox. With files, the answer also says what
  each message holds: text, a file, or a file with a text caption.
- Bot downloads are limited to 20 MiB. A reply accepts at most ten files;
  outbound photos are limited to 10 MiB and other files to 50 MiB each. The
  inbox is limited to 200 MiB with a default 24-hour retention. Cleanup runs at
  startup and hourly while preserving attachments still queued for delivery.
- Polling commits each admitted update to `runtime.json` before it advances
  Telegram's offset; media preparation and delivery to Codex then run on the
  bridge's ordered queue, so a slow voice note never holds a later button
  press. While 64 journaled updates still wait, polling pauses; nothing
  committed is dropped. An update that arrives while the bridge prepares for an
  update stays with Telegram for the next bridge.
- Public listeners are not supported. Groups need the owner's local opt-in;
  see [Groups](#groups).

## Security model

Every paired participant is a remote operator of the active Gelios session.
The bridge enforces YOLO execution in every conversation: Codex runs without a
sandbox or approval prompts, whatever policy a terminal selects. Pair only
trusted operators. The bridge checks immutable numeric Telegram IDs on inbound
messages, MCP sends, and downloads. Authorization state
is atomically written and fails closed if corrupt. Usernames are display-only.

Keep the state directory outside the active Codex workspace and `/tmp`; the
Gelios launcher enforces this placement, but YOLO execution means it is not a
security boundary from Codex. This v1 uses the same host account as Codex:
mode `0600` protects the bot token from other accounts, while the collaboration
skill and operator policy prohibit exposing same-account credentials.

## Development

```bash
npm --prefix plugins/gelios-codex-telegram test
npm --prefix plugins/gelios-codex-telegram run check
python3 /path/to/plugin-creator/scripts/validate_plugin.py plugins/gelios-codex-telegram
```

The runtime budget is at most 9,000 non-test lines and zero direct runtime
dependencies. The budget counts every JavaScript file in `src` and `scripts`
plus both launchers, including the shared session controller, persistent heartbeat,
TUI following, burst journal and reaction recovery.

Opt-in native tests use `GELIOS_REAL_CODEX_BIN`. The TUI test also needs
`GELIOS_REAL_CODEX_AUTH` and util-linux `script`. To test a real model's tool
calls and inspect its own session evidence, set `GELIOS_REAL_MODEL=1` for
`test/agent-features.integration.test.js`; that test uses a local Telegram API
fixture and an isolated Codex home, removing its temporary authentication copy.


## Packaged onboarding acceptance

On Linux with a running systemd user manager, the opt-in terminal test uses a transient fixture service, a real PTY and a real model. It proves configuration and pairing through the local Codex skills against a local Telegram API fixture, repeat attachment, and restart of the same native conversation. `GELIOS_PACKAGE_TEST_SOURCE` and `GELIOS_PACKAGE_TEST_REF` select a Git candidate; `GELIOS_LEGACY_TEST_REF` enables migration from the original public snapshot. Model tests use the agent's own transcript to verify the installed skills and MCP calls. macOS functional execution is not covered by this fixture.

Run the suite through `npm test`. Its owned temporary root must be empty on completion; a leftover is named and fails the run. npm's compiler cache is disabled in CI because it is outside the test fixtures. Tests remove only resources they allocated.


## Existing installations

Before installing, run `codex plugin marketplace list --json`. If the public
`AXEG0/codex-telegram` source is still registered as `gelios`, migrate that
obsolete catalog registration first:

```sh
codex plugin marketplace remove gelios
codex plugin marketplace add AXEG0/codex-telegram --ref main
```

Native marketplace removal retains installed plugin caches and selections.
Repeating `marketplace add` alone keeps the old name for an already configured
Git source. Keep the old plugin selection until the packaged migration below
has captured and restored the running conversation.

Install the native plugin and npm launcher using the root README. Let the
current turn finish, exit its attached terminal, then run:

```sh
codex-telegram
```

An existing Gelios installation migrates through its saved launch profile while
preserving the workspace, credentials, pairing and conversation history.

After migration, verify the current conversation and `codex-telegram telegram
status`, then retire any remaining legacy selection through Codex:

```sh
codex plugin remove gelios-codex-telegram@gelios
```

## Native Codex commands

```sh
codex-telegram
codex-telegram resume --last
codex-telegram fork --last
codex-telegram telegram status
```

On first launch, select a custom workspace with
`codex-telegram -C /path/to/project`.

`codex-telegram` forwards native commands and options to the installed Codex
binary. Plugin controls use the separate `codex-telegram telegram` namespace;
`codex-telegram update` updates Codex CLI, this plugin and its npm launcher together;
`codex-telegram telegram update` is an alias. Plain `codex update` remains the native CLI updater. The combined command accepts `--state-dir PATH`; use native `codex update` for native update flags.

Interactive launch, `resume`, `fork` and `agents` connect to the managed bridge.
With no explicit session action or prompt, the launcher reopens the bound
conversation. `resume --last`, session IDs, picker filters, model/configuration
flags, prompts and images are parsed by Codex. Command discovery comes from the
installed binary, including its aliases. A change of conversation moves Telegram
with it. Reattaching after an external selection does not replay an initial
prompt or repeat a fork.

These interactive sessions use native Codex remote mode and retain its limits:
`--worktree`, `--add-dir` and `--no-daemon` are rejected by Codex in remote mode.
Explicit permission overrides while resuming a remote conversation are also
rejected by Codex. Every terminal's selections and turns, including `/new`, run in
YOLO mode, and so does every Telegram turn: the bridge replaces any approval or
sandbox policy a terminal names with `never` approvals and the
`:danger-full-access` profile. Codex keeps the policy of a conversation it already
has loaded through a resume, so the bridge switches such a conversation before a
terminal rejoins it or a Telegram turn runs in it. `--yolo` is no longer needed;
the launcher still accepts it, so older launch lines keep working. A separate
`--remote` endpoint cannot be combined with the managed Telegram connection.

Noninteractive commands, help/version output and parser errors delegate directly
to Codex without requiring an installed Telegram plugin or starting its bridge.
The original `codex` binary and command remain unchanged.

On the native empty-history API gap, unchanged empty conversations retain their
saved context. A settings change on that cached conversation returns the native
pagination error instead of being reported as applied; its approval and sandbox
policy are the bridge's own and never count as a change. The cache is removed once
the native API can read its history. Workspace snapshots survive controller
restart.


## Combined installation update

Run `codex-telegram update` in the parent shell after exiting the attached TUI. A running Telegram turn finishes before update preparation. While a turn runs in any conversation of the bridge's app-server, a subagent's included, the old backend refuses to stop and the update ends with the running bridge kept. The installation must have its existing bridge launch profile and the npm-installed launcher.

The independent npm launcher first refreshes the configured `codex-telegram`
marketplace with Codex's native command, then resolves the installed plugin.
A broken installed updater can therefore be replaced before it is loaded.
An interrupted installation transaction instead resumes its retained coordinator
before another marketplace refresh. Refresh receives only native command settings
and the selected Git credential; runtime, transcription and bot keys are excluded.

Existing 0.4.6/0.4.7 npm launchers lack that bootstrap. Migrate those installations
once with `codex plugin marketplace upgrade codex-telegram`, followed by
`codex-telegram update`. The second command installs the new npm launcher too.

The updater recognizes an owner-controlled managed launcher left dangling by a
pruned Codex cache. It installs a durable recovery build and reuses the saved
profile, including recovery of a stopped service, before continuing the update.
Do not repair cache links by hand or create a replacement conversation.

The updater uses the same lock and durable journal for the CLI, native plugin and launcher. It retains npm CLI and launcher backups, the plugin and an independent coordinator before stopping the old backend. Standalone Codex records its entry, layout and version without copying a native release. Codex's own `update` command updates the CLI. The launcher is packed from the refreshed native marketplace checkout, so its version matches the plugin, and installed into its existing npm prefix with lifecycle scripts disabled.

Replacement messaging starts after all components are installed and reconnects to
the existing native runtime. The installed Codex version and the running native
version are reported separately. A persistent runtime adopts the installed binary
only after an explicit full runtime stop. Activation checks the existing conversation
ID and workspace, that the conversation runs in YOLO mode, and credential and
pairing fingerprints. No
replacement conversation is created. CLI state and authentication are outside the
package backups.

After a successful native update, a later combined-update failure leaves standalone
Codex on the native updater's selected release, including its `current`, history
and channel records. Even if that release caused the later failure, messaging
recovery does not repair Codex itself. A failed `codex update` also remains the
native updater's responsibility. Npm installations retain their validated package
restore in the recorded prefix. An unchanged package stays at its path and inode.
Recorded interrupted restore siblings are settled according to the live runtime;
an unknown owner or a failed sibling removal retains the recovery journal.
Legacy standalone records are settled without rewriting native selection; an
already inconsistent command/current selection is reported explicitly.

A first
migration that has already created a persistent runtime retains compatible
messaging instead of launching the embedded snapshot. An interrupted updater is
recovered by the same command through the retained coordinator, without depending
on a functioning Codex command. Existing in-flight updater subprocesses and unknown
bridge owners are checked before recovery. Only transaction copies still in use
remain after completed recovery; eligible copies are swept at the latest by the
next update running outside them.

This requires a self-updatable Codex package with its first-party package metadata and writable installation directories. Unsupported package layouts fail during preparation before changing the running backend. macOS functional acceptance remains unverified.

Restoration retries temporary failures with a bounded delay and reports saved Telegram arrivals while reconnecting. A known missing saved conversation stops automatic restoration retries and reports the unavailable conversation to new senders; the message remains in the journal for explicit recovery. Native history is never replaced automatically.
