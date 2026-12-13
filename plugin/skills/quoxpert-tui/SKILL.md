---
name: quoxpert-tui
description: "Make any Claude fluent at the Quox TUI (bare `quox`, the conversation client): its 139 slash commands and keys, the approval and PIN flow, slots and rooms, conversation control, proof and verbosity, context (org, hat, mode, model), extensions and status rows, and how to advise a human using it. Load when a user asks how to do something in the quox TUI, which slash command does X, why a card or prompt appeared, or when a session needs to hand a human a TUI action. NOT for scripted terminal control (quoxpert-cli and the quoxpert-cli-* flag references own `quox <verb>`)."
argument-hint: "<question, e.g. 'how do I approve with my PIN', 'what does /mode plan do', 'list slash commands for slots'>"
metadata:
  quoxpert:
    source_repo: quox-dashboard
    source: cli/lib/quoxon/commands.js
    generated: references/commands.md
license: LicenseRef-SkillRights-Reserved-1.0
---

# Quox TUI

**Bare `quox` is a conversation with your Quox. Slash commands do the rest without a model turn.**

The full command reference is generated from the same registry the TUI's own `/help` reads:
`references/commands.md` (every command, usage, aliases, detail, and the 13 keys). Read it for
exact syntax; this file is the map and the recipes. If the two disagree, the reference wins, and
if the reference disagrees with a live `/help`, the live TUI wins: regenerate
(maintainers: `scripts/gen-commands.mjs` in the skill source; the public pack ships the generated file only) and say so.

Internally the client is called QUOXON (code under `cli/lib/quoxon/`). Say "the Quox TUI" or
"quox" to users.

## Launching

| Run | What you get |
|---|---|
| `quox` | the conversation client (needs a terminal; scripts get the banner) |
| `quox --resume [id\|name]` / `quox --conversation <id>` | pick up a conversation (same as `/resume`) |
| `quox -p <profile>` | a different login or server for this window |
| `quox --print "<prompt>" [--output text\|json] [--agent <id>] [--timeout <s>]` | one headless turn. Exit 0 completed, 2 held for approval, 3 interrupted, 4 not signed in, 5 unconfirmed |
| `quox --demo` / `quox --demo --autoplay` | the simulated journey, nothing real runs |
| `quox tui` | the OLD 15-view menu (inbox, fleet, vault, workflows...). Kept, not the main surface |
| `quox claude --as <agent> --slot <name>` | Claude Code in a governed tmux session, attached to an agent and holding a slot |

A typed message goes to CommanderQ, which routes it to the right agent. A line starting with `/`
is a command (no model turn unless the command says it uses one). A line starting with `!` runs
on this machine as you; `/share` attaches that output to your next message (never by default,
it can hold secrets).

## Keys worth teaching first

Enter sends (during a turn it steers, or queues if the server cannot steer). Tab queues for after
this turn. Esc asks the server to stop the turn (a tool already dispatched still finishes and is
reported). Shift+Enter or Ctrl+J for a new line, Ctrl+G edits in `$EDITOR`, Ctrl+S stashes the
draft, `@` completes agents, hosts, tasks and receipts. Ctrl+C twice when idle quits.

## The command map (by what the user wants)

| The user wants to | Commands |
|---|---|
| See what needs them | `/waiting` (one queue, in order), `/sitrep`, `/approvals`, `/walkthrough`, `/inbox`, `/mail`, `/incident`, `/proposals`, `/away`, `/back` |
| Answer things | `/approve N`, `/deny N <reason>`, `/answer 3 b ["note"]`, `/yestoall`, `/withdraw` (their own request), `/authenticate` then `/authorise N` (PIN), `/override <block> <reason>` |
| Know where they stand | `/which`, `/status`, `/health`, `/server`, `/doctor`, `/capabilities`, `/cost`, `/context`, `/mirror`, `/mind` |
| Change context | `/org [switch\|back]`, `/profile`, `/hat <name>`, `/mode ask\|plan`, `/model`, `/attach <agent>` and `/detach`, `/login` |
| Connect AI or services | `/connect [provider]`, `/claude login`, `/consent`, `/hosts add`, `/devservers` |
| Control the conversation | `/stop`, `/clear`, `/resume`, `/compact`, `/rename`, `/copy`, `/aside`, `/huh`, `/challenge`, `/undo` |
| Trust what happened | `/proof`, `/prove`, `/evidence`, `/aocl`, `/replay`, `/reconcile`, `/peek <id>`, `/verbose on\|full` |
| Talk to other sessions | `/slot <name>`, `/say`, `/r`, `/join`, `/leave`, `/rooms`, `/broadcast` (alias `/roar`), `/page`, `/poke`, `/ack`, `/send`, `/slots`, `/active`, `/sessions`, `/rally`, `/progress-report`, `/orchestrator` |
| Get work done | `/skills`, `/skill <name>`, `/workflow`, `/automate`, `/crystallize`, `/crystal`, `/wish`, `/watch`, `/loop`, `/spawn`, `/vm`, `/hyperion`, `/fleet`, `/agents` |
| Personal admin | `/todo`, `/todos`, `/done`, `/note`, `/notes`, `/contact`, `/memory`, `/runs` |
| Be left alone | `/afk`, `/sleep`, `/donotdisturb` (then `/morningreport`), `/callmeforapprovals` |
| Tune the window | `/config`, `/sound`, `/mouse`, `/roster`, `/row`, `/qpe`, `/ext`, `/deck`, `/tip-settings`, `/whatsnew` |
| Report a problem | `/gripe` (`/gripe!` files at once), `/gripes`, `/feedback`, `/outbox` |
| Restart or update | `/restart`, `/update`, `/restore` (sessions a reboot stopped), `/quit` |

`/help <command>` prints the detail for one command; `/tips <words>` searches tips by topic.

## Recipes

### Approvals, decisions and the PIN
1. `/waiting` shows everything in the order it will open. `/approvals` lists items numbered;
   decisions (from `quox ask`) are listed first with their options (a) (b) (c).
2. `/approve 2`, `/deny 2 <reason>`, `/answer 1 b "after Friday"`, or batch `1 y 2 n`.
3. Mid-turn cards take `a` approve, `d` deny, `o` open. They arm after 300 ms and never default
   to approve.
4. Agent-raised or high-risk items need the step-up PIN. Plain `/approve N` already handles it:
   if the server answers "step-up required" the TUI asks for the PIN (masked) and retries once.
   `/authenticate` opens a 10-minute "human present" window (gold, above the status line) so
   ordinary PIN items stop asking; `/authorise N` asks for the PIN up front. Destructive or
   high/critical-risk cards never ride the window: each asks a fresh PIN, used once (quox#1492).
   Deny never needs a PIN. The PIN is set only in the dashboard (Settings > Account > Approval
   PIN). `quox ladon approvals` lists the same cards in plain words, with which need a PIN.
5. A person never approves their own request: `/withdraw` takes it back instead.
6. `/yestoall` never answers decisions and privileged items still ask.

### Run requests (a session asks the human to run a command)
A session sends `quox slot say hitl --room --session <S> --run "<command>" "<why>"`. The TUI
holding `hitl` shows the full command and `Run it? y/N/c`: `y` runs it in the background (no
terminal, input closed, so a password prompt cannot hang), `r` runs it here with the terminal
handed over (for OTP or a password), `n` skips, `c` chats about it first. `/run [N]` opens a waiting one as its card (opening is not answering). `/runs` lists them,
`/runs r1` shows output (secrets redacted), `/runs kill r1` stops one. The result goes back to
the asking session either way. Never route a run request through the model.

### Slots and rooms
`/slot <name>` checks out a slot (typing it is consent) and shows every message to it live.
`/join <slot>` reads and posts as a room member without holding it. `/say a,b <text>` reaches
slots directly with no model turn; a session or agent name reaches the slot it holds. `/r`
replies to whoever last messaged. `/page` is urgent plus ack; `/broadcast --active --dry-run`
shows who would be reached first. Full recipes: `quoxpert-quoxslots`.

### Plan before acting
`/mode plan`: Quox investigates with read tools and proposes exact steps, and the server refuses
state changes. The answer ends with `Run this plan now? y/N/c`; `y` switches back to ask mode
and sends the go-ahead. Window-only, kept across `/restart`, never saved to the profile.

### Checking an answer
`/proof` reads back the chain for the last tool call (AEE, AOCL, tool, WARD); a link stays open
when the server has not confirmed it. `/prove` re-checks that the tool calls did what they said
(receipt chain plus a read-back of the effect). `/challenge [focus]` sends the last answer to a
different provider for an adversarial review (one extra model turn), then offers to send the
findings back to fix. `/undo` reverses the last receipted state change only when a registered
inverse exists (today: slot checkout, mail move, note create); otherwise it gives the by-hand route.

### Switching identity and scope
`/which` first. `/org switch <name>` asks y/N then starts a new conversation in that org.
`/hat <name>` changes the hat for this conversation (privileged hats ask y/N; recorded on the
server). `/attach <agent>` sends turns to one agent until `/detach`. `/model` opens a chooser of
the connected providers' live models; `d` saves a default, `f` a favourite.

### Away and overnight
`/afk [note]` tells sessions the owner is away, so they stop waiting (approvals still queue).
`/donotdisturb on until 07:30` collects everything silently; `/morningreport` plays it back
(incidents first). `/callmeforapprovals on` phones a human org admin when a high-risk approval
waits; the call never approves without a keypad PIN.

### Extensions and status rows
`/row new` walks through a live line above the status bar (URL, command or Quox source) and
previews it before saving; `quox rows ...` does the same from a shell. `/ext list|on|off` manages
optional npm extensions (`npm i -g <pkg>` then `quox ext add <pkg>`); an extension can open an
approval or preselect an answer, never answer. Contract: `cli/lib/quoxon/EXTENSIONS.md`.

## Advising a human (how to answer "how do I...")

- Give the exact slash command first, from `references/commands.md`, then one line on what
  happens. Do not paraphrase syntax.
- If the command needs a server capability the instance lacks, the TUI says so rather than
  running; say that up front when you know it.
- For a TUI-only action an agent wants the human to take (attach to a slot, join a room, switch
  model, open a view), agents use the `terminal_suggest_command` tool, which hands the user's
  terminal the slash command. For a shell command use a run request, never `terminal_suggest_command`.
- Every TUI capability also has a scriptable `quox` verb; when the user is scripting or in CI,
  point to that verb (quoxpert-cli-* references) instead of the TUI.
- Never tell a user (or an agent) that Quox can approve for them. Recommend in words and point at
  their own card.

## Gotchas

- Never screen-scrape the TUI. To measure what it does from a script use `quox --print ...
  --turn-id QXN_<ms>_<tag> --output json` (same stream path); `quox chat` is the legacy
  non-streaming route.
- A new slash command must be added to `commands.js` first (or it does not exist), needs a
  `commandShort` row, and the collector snapshot is regenerated with
  `node cli/scripts/export-tui-slash.mjs` (`--check` for drift). Then regenerate this skill's
  reference.
- A status-row producer is read by every open TUI on its next refresh, with no review gate: iterate on a copy and swap it in with one `mv`.
- `[dev]` commands (`/devnote`, `/observe`) only show when the dev observer is on.
- Bare `/hat`, `/org`, `/profile` and `/model` open a chooser where Enter SELECTS. Esc out before
  typing the next command, or the Enter that sends it lands in the chooser.
- `/callmeforapprovals` (even `status`) refuses an agent login: only a signed-in human org admin
  can read or change the call-me policy.
- A turn on a local model the org's Ollama hosts do not have fails closed ("A local request is not
  sent to a cloud provider"); `/model anthropic` (or another connected provider) moves the window on.

## Maturity (honest)

The command list and every quoted behaviour come from the registry source at the SHA stamped in
`references/commands.md` (REPORTED from source).

MEASURED 2026-12-13, live TUI (agent login, read-only, captures kept internally): `/which`,
`/mode plan` and `/mode ask`, `/waiting`, `/approvals`, `/runs`, `/run` (nothing waiting),
`/callmeforapprovals status` (agent refused, as documented), `/row list`, `/ext list`, `/hat` and
`/org` (choosers), `/proof`, `/prove`, `/undo` (nothing to act on), `/slots`, `/rooms`, `/status`,
`/health`, `/capabilities`, `/context`, `/cost`, `/help authorise`, `/tips`, `/sitrep`, `/model
anthropic`. Chat proof: asked Quox in plan mode how to approve a PIN item; its answer (`/approvals`,
`/approve N` prompting for the PIN, `/deny`, `/answer`) matched the source, and the plan-mode
"Run this plan now? y/N/c" card appeared as documented.

NOT_MEASURED: every write path (approving, answering, run requests with y/r, slot checkout,
`/org switch`, `/hat <name>`, `/undo` with a real inverse, `/afk`, `/donotdisturb`, rows and
extensions added). Those need a human login and a real item; drive them before claiming them.
