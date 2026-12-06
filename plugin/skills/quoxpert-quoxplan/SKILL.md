---
name: quoxpert-quoxplan
description: "Make any Claude fluent at QuoxPlan, Quox's roadmap and stream planning
  suite. QuoxPlan has been the canonical Quox roadmap store since the 2026-07-25
  cutover (roadmap-cli is retired). Covers the quoxplan/quox plan CLIs, the TUI,
  the dashboard's Focus/Board/Timeline/Streams views, and the quoxplan_* agent
  tools ROADY uses. Load when the user wants to read or update a roadmap/stream,
  script roadmap changes, or wire an agent to roadmap data."
argument-hint: "<task, e.g. 'brief me on a stream', 'add a note', 'mark COMPLETE'>"
metadata:
  quoxpert:
    source_repo: quoxplan
    sources:
      - repo: quoxplan
        path: README.md
      - repo: quoxplan
        path: docs/CLI.md
      - repo: quoxplan
        path: docs/USER_GUIDE.md
      - repo: quox-dashboard
        path: services/collector/lib/quoxplanTools.js
      - repo: quox-plugin-sdk
        path: docs/suggested-rules.md
    generated_at: 2026-07-25
    quox_version: ">=0.1 pre-1.0"
license: LicenseRef-SkillRights-Reserved-1.0
---

# Quoxpert: QuoxPlan (Roadmaps)

## What this is

QuoxPlan is Quox's roadmap and stream planning suite, embedded in the QuoxCORE
dashboard under Developers (`/quoxplan`). It answers three questions fast: what
matters now, what's the full context of this stream, and what changed while I was
gone. Every capability is API-first, so a Claude session can brief on a stream or
mutate it with no local install, the same way the dashboard, the standalone CLI,
the `quox plan` CLI, and the TUI all do.

**QuoxPlan has been the canonical Quox roadmap store since the 2026-07-25
cutover** (owner order). Its `quox-strategic` roadmap is the live Quox strategic
roadmap, reads and writes. `roadmap-cli` (the old tool over
`~/STRATEGIC_ROADMAP.json`) is retired: every invocation prints a retirement
banner mapping each old verb to its `quoxplan` equivalent and exits 1.
`~/STRATEGIC_ROADMAP.json` is now a generated read-only mirror kept in sync a
few seconds after every mutation, never a source of truth. A fictitious
"Meridian Robotics" demo corpus (3 roadmaps, 63+ streams) lives in the same
database for onboarding and screenshots.

## When to use QuoxPlan

- The user wants to know what's in flight, blocked, or overdue on a roadmap.
- The user wants full context on one stream before working on it (phases, plan
  excerpt, notes, dependencies).
- The user wants to log progress, tick a phase, or flag a blocker on a stream.
- The user wants to script roadmap changes (bulk update, reprioritise, export).
- **Never hand-edit `~/STRATEGIC_ROADMAP.json` or any exported roadmap JSON.**
  It is a generated mirror; edits are silently overwritten on the next
  mutation. Always go through the CLI, the dashboard, ROADY, or the API.

## The CLIs

Two CLIs, built in verb-for-verb parity, both wrapping the same server API:

| | `quoxplan` (standalone) | `quox plan` (QuoxCORE parity) |
|---|---|---|
| Talks to | QuoxPlan server directly (`QUOXPLAN_URL`, default `http://localhost:3107`) | collector's governed proxy `/api/v1/quoxplan/*` |
| Auth | none | requires `quox login` |
| Writes witnessed (AEE/WARD)? | No | Yes, every 2xx mutating request |

Shared verb set: `roadmaps`, `list [roadmap] [--lens focus|tier|all]`, `focus
[roadmap]`, `show <id>`, `timeline [roadmap] [--weeks N]`, `status <id> <STATUS>
[--confirm-owner]`, `note <id> <text...>`, `phase <id> tick|untick <seq> | add
<title> | rename <seq> <title...> | remove <seq>` (remove renumbers the remaining phases), `plan <id> [--file <path|->] [--edit] [--history]`, `move <roadmap> <id> <position>`.
Every command supports `--json` (standalone: a flag; parity: `--output json`).

**`<id>` is the stream CODE (e.g. `GITQ`, `VULCAN-DASH`), NOT the `#NNN` number.**
`show <id>` prints a prominent `#504`-style number, but `show 504` / `note 504`
fail with `stream not found`; only `show GITQ` / `note GITQ` resolve (the `#NNN`
is a global sequence marker, not an addressable key, and it does not appear in
`list` at all). Verified 2026-09-29 after `note 504` was rejected while
`note GITQ` worked. If you only have the number, `list`/`focus` to find the code.

The five roadmap-cli-retirement verbs now have **full `quox plan` parity**
(witnessed), correction 2026-09-19 after a session created a stream via the
standalone CLI and landed it unwitnessed, wrongly believing these were
standalone-only: `quox plan add <json>` (create a stream, `id`/`name`
required. **Schema gotchas, verified live 2026-09-30 creating QUOXHAT:**
`tier` must be an INTEGER 0-5, not "P1"; `status` must be one of
NOT_STARTED/IN_PROGRESS/COMPLETE/BLOCKED/DECISION_NEEDED, "PLANNED" is
rejected; a `phases` array of strings in the JSON is silently DROPPED, add
phases afterwards one at a time with `quox plan phase <id> add <title>`; a
`plan` field in the JSON is also silently dropped AND `update <id> plan` is
rejected ("no fields provided"), set the plan doc with
`quox plan plan <id> --file plan.md` (or `--file -` for stdin; writes a new version only if the body changed, refuses an empty body; built 2026-11-10 on session/qintel-1a, ships in the next quoxcli release). On an older CLI without `--file`: `EDITOR=<script-that-writes-$1> quox plan plan <id> --edit` (EDITOR must be a bare executable path: it is spawned without a shell, so `EDITOR="cp file"` fails ENOENT; write a 2-line wrapper script). Verify with
`quox plan show <id> --json` that phases and plan actually landed),
`quox plan update <id> <field> <value>` (PATCHes most fields;
`notes` appends instead of overwriting, `priority` is refused, use `move`;
the prose/blurb field is `summary` NOT `description` — `update <id>
description ...` 422s "no fields provided" because the server whitelist
(quoxplan/server/src/api/streams.js PATCHABLE_FIELDS) has no `description`;
`summary` caps at 2000 chars),
`quox plan rename <oldId> <newId>` (cascades to
phases/plans/notes/action-items/events and every other stream's `depends_on`),
`quox plan stats [roadmap]`, `quox plan completed [roadmap]`. Verify with
`quox plan --help`.

**WRITES ALWAYS GO THROUGH `quox plan` (witnessed). The standalone `quoxplan`
CLI is a READ / offline fallback only, never the write path when you can reach
the collector.** Cause of the recurring "this change is NOT witnessed" warning:
the standalone door needs zero setup so sessions default to it, but the whole
point of QuoxPlan-on-an-evidence-platform is that mutations are witnessed.
Before any write, run `quox whoami`; a bare dev session is usually already
logged in as owner, so `quox plan` just works and there is no reason to touch
the standalone CLI. Only fall back to standalone for a genuine offline/no-collector
case, and say so out loud when you do.

`quoxplan tui` is an interactive terminal UI (main / detail / timeline
screens), standalone-only, needs a TTY.

**`--confirm-owner`.** Any `status` change to `COMPLETE` is rejected `403`
without `confirm_owner: true`. Neither CLI sends it automatically; you must
pass `--confirm-owner` explicitly. There is no "just do it" shortcut, this
mirrors the dashboard's confirmation dialog.

## Verb quick reference (`quox plan`)

```
quox plan roadmaps                                      # roadmaps with status counts
quox plan list [roadmap] [--lens focus|tier|all]        # tier-grouped streams
quox plan focus [roadmap]                               # what matters now
quox plan show <streamCode>                             # code like GITQ, never the #NNN number
quox plan search <text...> [--roadmap <id>] [--status NOT_STARTED|IN_PROGRESS|COMPLETE|BLOCKED|DECISION_NEEDED]
quox plan timeline [roadmap] [--weeks <n>]              # ASCII Gantt, critical path bold
quox plan note <streamCode> <text...>                   # append-only timeline note
quox plan status <streamCode> IN_PROGRESS               # also NOT_STARTED, BLOCKED, DECISION_NEEDED
quox plan phase <streamCode> tick <seq>
quox plan phase <streamCode> untick <seq>
quox plan phase <streamCode> add <title>
quox plan phase <streamCode> rename <seq> <title>

> Gotcha (2026-11-09, WAZ): during a collector restart a `quox plan phase ... add` can print a service error yet still
> have written the phase. Before retrying an add that errored, run `quox plan show <id>` and check; a blind retry made a
> duplicate phase (fixed with `quox plan phase <id> remove <seq>`).

quox plan phase <streamCode> remove <seq>               # renumbers the remaining phases
quox plan move <roadmap> <streamCode> <position>        # 1-based
quox plan roadmap create --org <orgId> --id <roadmapId> --title <title> [--description <text>]
quox plan                                               # bare = the brief (same as quox plan brief)
quox plan brief [roadmap] [--top <n>] [--days <d>]      # ONE screen: top priorities, needs you, unblock first (whole chain), moved this week, stale
quox plan watch [roadmap] [--interval <sec>]            # live board (TTY): redraws the brief + a ticker of status flips, phase ticks, notes
quox plan focus [roadmap] [--all]                       # capped: needs you + 12 in flight + stale count; --all = the old full list
quox plan show <id> [--full]                            # newest 5 notes (280 chars each) + plan first 40 lines; --full = everything
quox plan followups [roadmap] [--status OPEN|...] [--stream <id>]   # follow-ups (server: action items; auto on BLOCKED/DECISION_NEEDED, plus manual). Renamed from actions 2026-11-08 (collided with Action Tracker `quox actions`); old verbs are hidden aliases
quox plan followup add <streamId> <title...> [--due <iso>] | followup done <id> | followup status <id> <STATUS>
quox plan list|focus|timeline ... --scope <scope> [--dev-server <hostId>]   # dashboard scope filters (timeline: --scope only)
quox plan roadmap archive|unarchive <id>                # hides a roadmap from lists, search and chat; its stream writes 409; reads by id still work
quox plan roadmaps --archived                           # include archived roadmaps
```

- `note` appends and never replaces; `phase` takes its verb as the second word, not a flag.
- Moving a stream to COMPLETE needs an explicit human confirmation flag; never add it on your own.
- Add `-o json` for machine-readable output.

## Agents (the quoxplan_* tools)

Since the 2026-07-25 cutover, `quoxplan_*` is the only live tool family for
roadmap work (the older `roadmap_list`/`roadmap_show`/`roadmap_stats` tools
still exist but now read the frozen, stale `STRATEGIC_ROADMAP.json` archive,
treat any answer from those as out of date). Read-only tools (reach for `quoxplan_brief` FIRST for any priorities / blocked / what-next / what-changed question; `quoxplan_search` finds streams by text; `quoxplan_streams` takes `status` + `limit` and returns `roadmap_total`, `returned`, `truncated`, `unmet_deps`):

- `quoxplan_roadmaps`, roadmaps with status-count breakdowns.
- `quoxplan_streams`, streams in one roadmap (`lens=focus|tier|all`).
- `quoxplan_stream_brief`, the orientation tool: header, phase progress,
  latest notes, plan excerpt, dependencies/dependents, recent events. Reach
  for this before answering any stream-specific question.

Write tools (ROADY holds all six; quox holds none of the create/phase ones and
delegates "create a stream" asks to ROADY):

- `quoxplan_create_stream`, creates a stream; `depends_on`, `parent_id`, `tier`,
  `tags`, `summary` can ONLY be set here (no chat tool edits them afterwards;
  use `quox plan update` from the terminal).
- `quoxplan_add_phase`, appends a phase, or inserts it at `seq`.
- `quoxplan_add_note`, appends a note to a stream.
- `quoxplan_set_status`, sets status; refuses `COMPLETE` locally without even
  calling the server, agents cannot mark a stream done directly.
- `quoxplan_tick_phase`, ticks/unticks a phase by sequence number.
- `quoxplan_request_complete`, the HITL escape hatch for `COMPLETE`: files an
  owner-approval card in the Inbox instead of writing directly. The stream is
  marked `COMPLETE` only once the owner approves; denying it does nothing.

**Witnessing.** The write tools route through the collector's own
`/api/v1/quoxplan/*` proxy (not a direct hop to the QuoxPlan server), which is
the boundary where AEE emission and WARD witnessing happen, so agent writes
are witnessed today, same as a `quox plan` CLI write or a dashboard edit. The
standalone `quoxplan` CLI (bare `:3107`) is the one path that is **not**
witnessed, see Gotchas below.

ROADY (the roadmap agent, a chat rail in the QuoxPlan header) is the live
consumer of this tool family inside the dashboard, addressed to `agent:
"roady"`, with a per-surface context prefix (current roadmap id, current
stream id if on a stream page).

## Dashboard + TUI

The dashboard embed lives under Developers → QuoxPlan (`/quoxplan`), four
views (Focus, Board, Timeline, Streams) plus a per-stream page. Edit mode is a
global toggle (inline editors, drag reprioritise, plan editor with preview,
dependency combobox). Org-scoped roadmaps support division/department scope
filters. Action items auto-emit on a stream entering `BLOCKED` or
`DECISION_NEEDED`, and auto-resolve on leaving either status.

## When NOT to use this sub-skill

- Operating Quox generally (agents, workflows, fleet) → `quoxpert-cli` /
  `quoxpert-mcp`.
- Searching or citing a codebase → `quoxpert-repobrain`.
- Building a `.quoxplugin` → `quoxpert-plugin-sdk`.

## Gotchas

- **A write that 'timed out' may have LANDED: read back before you retry (VoiceQ 2026-11-09).** `quox plan note` returned `The server did not answer within 30 seconds` while the collector was slow, the note was in fact appended, and the retry wrote it twice (notes are append-only, so the duplicate stays). After any timeout on a write, `quox plan show <id>` and look for your text before re-sending. Same rule for `quox gripe` ("no issue link came back": search the repo first).

- **`quox plan add` used to IGNORE `roadmap_id` in the JSON** and put the stream in the FIRST roadmap (2026-11-09: a seed
  filled the wrong roadmap with 9 streams; streams cannot be moved between roadmaps, only renamed). Fixed 57396d78a: the
  JSON roadmap_id is honoured and a `--roadmap` mismatch is refused. On an older CLI, always pass `--roadmap`.
- **Fresh fixture per proof run, not a reset:** notes are append-only, so a reset fixture accumulates history that leaks
  into chat answers (SEER journey QC fail). Pattern (`scripts/matrix/scratch/seed-quoxplan-kestrel-fresh.sh`): rename the
  old streams out of the way (rename cascades; do it BEFORE archiving, archived streams refuse writes), archive the old
  roadmap, create a new one with the same NAME, and have cases find it with a pick on `roadmaps[name=...].id`.

- **For "what matters / what next / what's blocked / what changed", read the BRIEF, never the full list (2026-11-08, QUOXPLAN-TERMINAL).**
  `quox plan brief` (or `GET /roadmaps/:id/brief`, chat `quoxplan_brief`) summarises a 597-stream roadmap in ~40 lines with
  WHOLE-roadmap totals. Before it existed, chat quoted "16 of 167" (167 was the focus-lens count) and read raw `depends_on`
  as "blocked by", including finished deps. Say "depends on unfinished X" unless the status is BLOCKED. `unblockers[]`
  ranks by `unblocks_total` (the whole downstream chain) and names it in `unblocks_chain`: a stream that is itself waiting
  (payments waits on the bank) frees less than the root it waits on.
- **Action items auto-raise only on a status TRANSITION.** A stream created already BLOCKED/DECISION_NEEDED (via `add`
  JSON) gets no auto action item. Fixtures must reach those statuses with `quox plan status`. Same fixture lesson: `phase add`
  is not idempotent; a re-run seed doubles every phase (chat then faithfully reports "3 of 10"). Reference seed:
  `quox-dashboard/scripts/matrix/scratch/seed-quoxplan-harbour-bikes.sh` (fictional, scratch org, idempotent, resets).
- **A new CLI verb that makes a GROUP invocable (bare `quox plan`) needs a chat policy entry** or quox-land fails
  `quoxCliPolicy` "policy file drift": add it to `scripts/matrix/leaf-policy.mjs` OVERRIDE + GROUP_ACTION_PATHS and pin it
  in the test's uncovered list (precedent 552954132). New leaves get rows from `scripts/regen-cli-index.sh`; check a write
  verb is classed write (a PATCH hidden in a closure was once classed read).

- **COMPLETE is owner-gated, no exceptions.** The API rejects it without
  `confirm_owner: true`; agents route through `quoxplan_request_complete`
  (HITL), never around the gate.
- **Notes are append-only.** `update <id> notes <value>` on the standalone CLI
  appends a note (with a stderr warning) rather than overwriting, matching the
  server's append-only notes model. There is no "edit history" for notes.
- **Standalone `quoxplan` CLI writes are not AEE/WARD-witnessed.** It talks to
  the bare `:3107` server directly. If a write needs evidence for the real
  `quox-strategic` roadmap, use `quox plan`, the dashboard's Edit mode, or
  ROADY's tools, not the standalone CLI.
- **Chat (`quoxplan_*` tools) and `quox plan` can disagree on org access (found 2026-11-06).**
  The collector proxy behind `quox plan` has been per-org since 2026-08-20 (each org sees its own
  roadmaps), but the chat tools kept an owner-org-only gate, so in any org other than the instance
  owner's (e.g. scratch `quox-proof-scratch`) chat answers "QuoxPlan is not available to this
  organisation" while `quox plan` works. Fix on branch `session/quoxplan-journey` (quox 1acd028d3),
  held for an owner-signed test change. Until it lands, chat-driven QuoxPlan proofs only run in the
  owner org; drive and prove scratch QuoxPlan state with `quox plan`, and read a chat refusal there
  as this gap, not a missing licence. Delete this bullet once the fix is on main.
- **No verb deletes or archives a stream** (`quox plan` has add/update/rename/status only; gripe
  quoxai/quox#1586). Proof cases that create streams leave them behind; tag them with the run id.
- **Never restore from the JSON mirror without the owner's word.** The importer
  (`npm run import:roadmap` in `server/`) wipes-and-reinserts `quox-strategic`
  from the frozen archive file. It refuses to run (exit 2) unless
  `QUOXPLAN_ARCHIVE_RESTORE=1` is set. It exists only for disaster recovery;
  running it unguarded once destroyed roughly 20 minutes of live edits.
- **Restart after a code or migration change.** The server runs as the
  `quoxplan` service in `quox-dashboard/docker-compose.yml` (container
  `quox-quoxplan`); restart with `docker compose restart quoxplan` (rebuild
  first if `server/src` changed). The SQLite database is bind-mounted from the
  host, not a named volume, so the host-side importer keeps working against
  the same file.
- **The five parity verbs ARE in `quox plan`, but `--help` may truncate.**
  `add`, `update`, `rename`, `stats`, `completed` landed 2026-09-19 (see the
  correction above) and were verified live 2026-09-26 (`quox plan add --help`
  and `quox plan stats` both work). A stale gotcha here claimed they were
  standalone-only until 2026-09-26; if a verb seems missing, probe it directly
  (`quox plan <verb> --help`) before falling back to the unwitnessed
  standalone CLI.

## Suggested rules

Ship these with the tool, or it doesn't get used. Paste into the consumer's own
`CLAUDE.md` or agent onboarding file:

    ### QuoxPlan
    - Roadmap reads and visuals go through QuoxPlan (dashboard `/quoxplan`,
      `quoxplan` or `quox plan` CLI, or the `quoxplan_*` agent tools). Never
      hand-edit `~/STRATEGIC_ROADMAP.json` or any exported roadmap JSON, it is
      a generated mirror and gets overwritten.
    - Never bypass the COMPLETE confirmation gate; it is owner-gated at the
      API. Use `--confirm-owner` (CLI) or `quoxplan_request_complete` (agent),
      never automate around it.
    - Notes are append-only. Don't try to "correct" a note, add a new one.
    - Agents orient on a stream via `quoxplan_stream_brief` (or `quoxplan show
      <id>`) before working on it, not from memory of an earlier state.
    - After bulk edits, refresh derived views (`quoxplan stats`, the Focus
      lens) before quoting numbers, the export/bulk report tells you what
      actually changed.

## Staying current

Facts here are versioned against a `quox_version`. QuoxPlan moved fast around
its 2026-07-25 cutover (roadmap-cli retirement, then a same-day fix routing
agent write tools through the governed proxy so they're witnessed). If a
recipe here disagrees with your live instance, trust the instance and file it
as a drift bug, do not guess around it. The engine lives in its own repo
(`quoxplan/`, server on `:3107`); the governance seam is the collector proxy
`/api/v1/quoxplan/*`.

<!-- >>> tips (generated by sync-quoxpert-tips; do not edit) >>> -->
## Tips users see

Quox shows these one-line tips to users (`quox tips`). Know them so you can point at the right command.

- **Roadmap in QuoxPlan**: `quox plan focus` (beta; shows when: plan)
<!-- <<< tips <<< -->

## Gotcha: plan writes in the proof org are blocked in auto mode (2026-11-09, AGENT-SULLY)
`quox -p objeng plan add|phase ... add|remove` (seeding or tidying the proof-engine fixture roadmap) is denied by the Claude Code auto-mode classifier as "Modify Shared Resources", and an owner "yes" typed in a slot does NOT clear it (denied twice, then a third time for removes). Do not retry and do not route around it: send each one as a RUN REQUEST (`quox slot say hitl --room --session <YOU> --run '<one command>' "<why>"`, see quoxpert-quoxslots), never as text for the owner to copy and paste (owner 2026-11-10). One command per request (a multi-line paste lost the JSON argument once). When removing, give the highest phase seq first, since remaining phases renumber, and re-read `quox -p objeng plan show <id>` right before sending: the leftover set changes as other sessions run cases (on 2026-11-10 seq 7 was already gone).

## Gotcha: what chat CANNOT do yet (audit 2026-11-09, ROADY S2)
- No chat tool writes or reads the FULL plan doc (`quoxplan_stream_brief` shows ~600 chars). The server has `PUT /streams/:id/plan` (versioned); from chat, a plan doc can only be added via the terminal: `quox plan plan <id> --file <path|->` (next quoxcli release; older CLIs: `--edit` with an EDITOR wrapper script). Chat plan-doc tools are QUOXPLAN-TERMINAL phase 10.
- No chat tool edits `depends_on`/tier/tags/parent after creation, reorders, renames streams/phases, or adds follow-ups (`quoxplan_followups` is read-only). Terminal equivalents: `quox plan update|move|rename|phase rename|followup add`.
- The standalone `quoxplan` CLI fails "service key required" for reads AND writes (`quoxplan show`, `quoxplan note` both refused, 2026-11-21 TRUST-LAYER); use `quox plan show <id> --full` and `quox plan note <id> <text>` (governed, witnessed).
