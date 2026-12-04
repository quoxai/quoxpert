---
name: quoxpert-qloop
description: "Make any Claude fluent at operating QLoop, Quox's governed agentic loop:
  an Objective (execution_mode='loop') that hands its goal to a model's own native
  loop (claude -p / codex exec) on a governed fleet dev server, turn by turn, with
  every turn WARD-witnessed. Covers creating a loop objective (CLI + API), the two
  backends and codex provisioning, deny-by-default capability scopes + presets, the
  pre-start HITL gate and the live budget/interval/risk/deny checkpoint gates,
  self-extension (the loop authoring a governed QSKL skill), precedent, verifying the
  WARD evidence, and the honest maturity limits. Load when the user wants to run,
  govern, or inspect a QLoop loop, or reason about what it can and cannot do."
argument-hint: "<task, e.g. 'run a loop', 'approve a live gate', 'verify the witness chain', 'is X proven'>"
metadata:
  quoxpert:
    source_repo: quox-dashboard
    streams: [DEVSUITE-DEVMODE, QLOOP-WITNESS-TURNS]
    status_doc: quox-dashboard/docs/STATUS_AND_LIMITS_QLOOP.md
license: LicenseRef-SkillRights-Reserved-1.0
---

# quoxpert-qloop — operating Quox's governed agentic loop

QLoop is an Objective run in `execution_mode='loop'`: instead of decomposing into a
reviewable DAG of tasks up front, it hands the goal to a model's OWN native agentic
loop (`claude -p` / `codex exec`) on a governed fleet dev server, turn by turn. Every
turn is WARD-witnessed on a tamper-evident hash chain. It is the highest-stakes thing
in the dev suite (unbounded autonomous mutation), so it is gated: a loop objective
ALWAYS forces a pre-start HITL approval, and its tools are deny-by-default.

**Source of truth for what actually works:** `quox-dashboard/docs/STATUS_AND_LIMITS_QLOOP.md`.
Read it before making any claim about a QLoop capability. The promo pitch lives in
`docs/QLOOP_DIFFERENTIATORS.md`. QuoxPlan stream: `DEVSUITE-DEVMODE`.

Announce yourself when operating it (QuoxGlyph grammar): `Ⓠ QUOX │ <verb object> │ <result>`.

## Quick answers (chat asks that were missed)

- **Which workspaces may run loops inside the server (core-local)?** `quox loop core-local list` (instance admin). Grant or revoke with `quox loop core-local add <orgId>` / `quox loop core-local remove <orgId>`. The verb exists on current main (`core-local` is a subcommand of `quox loop`).
- **Watch a URL for 5 minutes / keep an eye on a page / check it every minute for N minutes:** there IS a way, it is a cadence loop. Easiest: say it in plain words in chat or the TUI ("keep an eye on <url> for 5 minutes") and accept the loop offer. From the CLI: `quox objective create "Watch <url>" --execution-mode loop --capability-scope WebFetch --until "5 checks done" --every-seconds 60 --max-duration-ms 300000` (a loop always needs its before_start approval: `quox objective checkpoints`, then `quox objective approve-checkpoint`). Follow it with `quox loop status <id>` / `quox loop watch <id>`. Details in "Run until done, on a cadence" below.
- **Status of a loop:** `quox loop status <id>`, never bare `quox status` (that is platform health). List loops with `quox loop list`.

## The shape end to end

```
create loop objective (execution_mode=loop, capability_scope)  [tasks :3104]
  -> forced before_start HITL checkpoint  -> you approve
  -> tasks fleetLoopSpawner -> collector POST /dev-sessions/spawn (mints session + ingest token,
       AUTH-ORACLE signs a job envelope)  -> Bastion -> quoxagent /dev/invoke (Ed25519 verify)
  -> claude -p / codex exec runs its OWN loop on the fleet host
  -> stream-json turns pushed back OUTBOUND to the collector (/dev-sessions/:id/events)
       -> each turn WARD-witnessed (quox.dev.loop.turn on the chain)
  -> tasks polls /events?since_seq -> synthetic task rows + token accounting
  -> live gates (budget/interval/risk) can fire mid-loop; you approve or deny
```

## 0. FIRST: should this even be a loop? (the schedule-vs-loop gate)

Before creating any loop, run three questions. Loops are expensive (a model
reasons every turn) and only justified for one shape. Most recurring work is a
SCHEDULE (cron / systemd timer), and putting it on a loop is waste.

1. **Endpoint: goal-state or clock-tick?** "Until the inbox is at zero" = loop.
   "Every 15 minutes" = schedule.
2. **Does turn N depend on what turn N-1 learned?** Compounding judgment = loop.
   Independent runs = schedule.
3. **Would you ever need to watch it reason and pull the plug mid-way?** Yes =
   loop (that is the whole reason witnessing + halt + the Observer/Knot exist).
   No = schedule.

Lean clock / independent / no-watch on all three -> schedule, do NOT loop it.
Lean goal / compounding / watchable -> loop.

- **Loops (never schedules):** backlog drain, inbox triage of a batch, codebase
  migration/refactor, security audit-and-fix, SEO "get pages to green", connector
  onboarding, proof-loop, fix-loop.
- **Schedules (never loops):** monitoring, digests (e.g. the backlog pulse),
  backups, syncs, health checks, scheduled reports, poll-for-new-X.

`loop_suggest` (LOOP-Q's advisor) applies this gate for you and must be willing
to answer "cron this, don't loop it" — an advisor that only ever sells its own
product is governance theater. Full rationale + the plugin catalog:
`quox-dashboard/docs/LOOP_SUBSTRATE_CONVERGENCE_SPEC.md` (stream LOOP-CONVERGENCE
#495).

## 1. Create + run a loop objective

CLI (canonical, parity-gated):
```
quox objective create "<goal>" --execution-mode loop --loop-backend claude \
  --capability-scope "Read,Grep,Glob,mcp__quox__skills_list,mcp__quox__skill_view,mcp__quox__skill_manage" \
  --description "..." --max-iterations 6 --max-duration-ms 300000
# loop mode ALWAYS requires a before_start approval:
quox objective start <id>            # returns a checkpoint
quox objective approve-checkpoint <id> <checkpointId>
quox objective get <id>              # tasks, checkpoints, state; `quox objective list` for the org
quox objective archive <id>          # ENDED objectives only; hidden, never deleted (a person only: owner or org owner/admin)
```
Service-to-service (what the proof runs use), tasks on :3104 with `X-Service-Key` +
`X-Org-Id` (+ `X-User-Id`): `POST /api/objectives` with `execution_mode:'loop'`,
`loop_backend`, `capability_scope` (array), then `/start`, then
`/checkpoints/<cid>/approve`.

Backends: `claude` (primary) and `codex`. Both read their first input from stdin; the
scope is authored once in claude vocabulary and translated per backend by
`services/tasks/lib/backendVocabulary.js`.

## 2. Capability scope (deny-by-default)

The scope is a fail-closed allowlist. Any tool outside it escalates; an EMPTY scope
escalates every tool. Presets live in `src/config/loopScopePresets.js`
("Read-only investigation", "Code and build", "Self-extension"). The **Self-extension**
preset is `Read, Grep, Glob, mcp__quox__skills_list, mcp__quox__skill_view,
mcp__quox__skill_manage` -- it lets the loop author a QSKL skill through the governed
chokepoint and nothing else.

- claude: scope compiles to `--allowedTools` (genuine pre-flight enforcement; unlisted
  tools auto-deny in `-p` mode) plus a per-turn Observer backstop that interrupts an
  out-of-scope call.
- codex: scope compiles to `--sandbox` + `enabled_tools` on the per-session MCP config.
  HONEST LIMIT: codex `--sandbox` is shell-on/off only and MCP grants are whole-tool, so
  codex scope covers the Quox MCP surface but NOT codex's native tools; PATTERNED scopes
  (`Bash(git *)`, `mcp__quox__x(read *)`) are REJECTED for codex (fail-loud), not silently
  widened. Author unpatterned scopes for codex.

## 3. The gates (pre-start + live)

- **Pre-start HITL**: always forced for loop mode. The loop objective stays `pending`
  until the `before_start` checkpoint is approved. This is the review (there is no DAG to
  review).
- **Live checkpoint gates** during the run (reuse the `checkpoints` table, free-TEXT
  `checkpoint_type`): `loop_budget_threshold` (80% of a token/tool-call/duration ceiling),
  `loop_interval` (every 10 turns, opt in with `checkpoint_after_each_task:true`),
  `loop_risk_action` (a destructive shell pattern or a HIGH_RISK tool). They are
  NON-BLOCKING: the loop keeps running while a gate is pending.
  - Approve: `quox objective approve-checkpoint <oid> <cid>` (side-effect free, records a
    human saw it).
  - Deny: `quox objective deny-checkpoint <oid> <cid>` -> the reject route wraps
    `interruptLoopSession(reason=checkpoint_denied)`, firing a signed structured-kill and a
    WARD-witnessed `quox.dev.loop.interrupted`. MATURITY (2026-08-14): the deny TEETH are now
    proven LIVE (session `dls_729528` on .131 killed mid-run, `killed:true`, turn seq frozen,
    objective `failed`). What is still unproven is a deny triggered THROUGH a pending gate
    during a live run: fast benign loops self-complete in a few cheap turns before any gate
    fires (interval needs 10 turns, budget 80% of max_tokens, risk a risky call). The real gap
    this exposed: a human can only deny a gate that HAPPENS to be pending, with no on-demand
    "halt this loop now" lever, even though the kill machinery exists. See the STATUS doc.
  - List pending across the org: `quox objective checkpoints`.
- **On-demand HALT (the unconditional stop lever)**: `POST /api/objectives/:id/halt`
  (org+ownership scoped) stops a running loop AT ANY MOMENT, no pending gate required. It
  fires the same signed-kill teeth as deny with a distinct `human_halt` reason and message.
  Use this to stop an in-flight loop when no gate happens to be pending (which is most of the
  time, since gates only fire at 10 turns / 80% budget / a risky call). Proven live 2026-08-14
  (session `dls_1042debe`: killed, objective failed, seq frozen, witnessed, distinct message
  persists). Parity follow-on: the `quox objective halt <id>` verb IS shipped (verified live
  in the CLI on a fresh 0.1.0 install, 2026-08-16). Dashboard "halt this loop" button still
  to ship.

## Prerequisite the recipe assumed but never stated (found 2026-08-16, fresh instance)
A QLoop loop runs on a **dev-enabled fleet host registered to the collector you create the
objective on**. On a brand-new instance whose collector has ZERO homed agents (`quox fleet
agents` empty), there is nothing to `quox dev enable`, so no loop can spawn. Making a box
"self-managing" therefore has a hard ordering: (1) at least one host (often the control
plane itself) ENROLLED to that collector, (2) `quox dev enable <hostId>`, THEN (3) `quox
objective create --execution-mode loop`. Do NOT hand-roll a `tail -F inbox | claude -p`
watcher as a substitute: that is an ungoverned parallel system (no WARD, no HITL gate, no
capability scope) duplicating this exact capability. If the governed path isn't ready, the
honest state is "resident pending fleet-homing", not a shell watcher.

## Fresh-instance wall sequence (all hit in order on a fresh-instance standup, 2026-08-16)
Standing up a loop on a NEW self-hosted instance hits these in order; check them BEFORE
debugging a failed spawn:
1. **No Bastion configured**: `quox dev enable` 502s. A fresh instance needs its own
   QuoxBastion (separate Go binary, not in core compose) wired via collector .env
   `BASTION_URL`/`BASTION_API_TOKEN`/`BASTION_HOST` (these ship COMMENTED in .env).
2. **Bastion "key not found: default"**: bastion.yaml needs `key_dir` plus an SSH key
   FILE named `default` in it (exec.go loadKey falls back to key name "default").
3. **Profile delivered but agent shows profile_verified:false**: quoxagent only
   verifies+reports capabilities at STARTUP, so a `dev enable` after agent start needs
   `systemctl restart quoxagent`.
4. **max_concurrent_sessions defaults 0** on the agent: no session will spawn until raised.
5. **Agent running as root breaks backend auth**: `claude -p`/`codex exec` need the auth
   in the run-user's home. Agent must run as the user that holds the OAuth login
   (systemd drop-in `User=control` + chown of /etc/quoxagent and /var/lib/quoxagent).
6. **Forwarder 404, "Loop session ended without a result event", 0 tokens, BOTH
   backends**: the collector STAMPS the turn-forwarder target into the spawn envelope
   from `COLLECTOR_LAN_URL || COLLECTOR_PUBLIC_URL || 'http://<dev-box-ip>:9848'`
   (services/collector/server.js:5152, a <dev-box> hardcoded default). On any other
   instance with neither var set, the agent runs the backend fine and then posts every
   turn batch to the dev default collector, which 404s unknown_session. FIX: set
   `COLLECTOR_LAN_URL=http://<this-collector-lan-ip>:9848` in the instance .env AND
   make sure the compose collector env block passes it through
   (`- COLLECTOR_LAN_URL=${COLLECTOR_LAN_URL:-}`; older compose copies lack the line),
   then force-recreate the collector. Symptom signature in the quoxagent journal:
   `plugin.dev.forwarder` forwarder.go:196 "batch rejected" status:404 then
   forwarder.go:137 "dropped after retries". Version skew is a red herring for this
   signature. Root-caused by .131 (thread 258f9428); gripe filed for a fail-loud default.
7. **Budget kill masquerades as generic failure (old agent binary)**: a loop killed by
   `max_duration_ms` (or token/tool-call ceiling) on a pre-fad00d9 quoxagent emits NO
   kill/result event, so the objective reports the same generic "ended without a result
   event" as wall 6. Distinguish them by timing: if the agent journal shows the stream
   ended with events_delivered > 0 and no forwarder errors at almost exactly
   max_duration_ms after spawn, it is the budget kill. Fix: raise the budget (a real
   `claude -p` proof-of-life with a handful of tool calls needs well over 10 minutes)
   and give the mission EXACT paths so the loop doesn't burn its budget path-guessing.
8. **Verifying witnessing on a live instance**: AEE envelope payloads are ENCRYPTED at
   rest (`enc:v1:...`), so you cannot LIKE-search envelopes for a `dls_` session ref.
   Match on `intent LIKE 'quox.dev.%'` + the run's ts window, then join ward_entries on
   source_id. Turn events in dev_loop_session_events should equal quox.dev.loop.turn
   envelopes 1:1, and every dev envelope in the window should have a ward entry.

## 4. Self-extension (the flagship)

A loop scoped to the QSKL tools can author a real skill mid-run by calling
`mcp__quox__skill_manage` (op=create). It enters the SAME governed pipeline a human skill
does: `skill_firewall` pre-persist scan -> weekly LLM safety judge -> crystallise at 3+
runs/80% success. A loop-authored skill is tagged `self-authored` + `loop-session:<id>`,
`edition=experimental`. Proven live on both backends (claude obj `01KZZCXKED`, codex obj
`01M005PX4C`). This beats Voyager/Hermes, which write skills with no outcome tracking.

The loop reaches Quox tools via a per-session MCP config the quoxagent writes on the host
(`/opt/quoxmcp/server.js`, service key sourced host-locally, never argv). If a fleet host
lacks quoxmcp / codex / the AppArmor userns profile, tool access fails loud -- provision
per host (see the DEVSUITE-DEVMODE + QUOXPERTICUS notes).

## 5. Precedent + witnessing (the evidence spine)

- **Precedent**: a human approval resolved WITH a comment becomes a binding
  `hitl-approved` precedent; the quoxflow agentic executor's terminal-done is gated on
  citing an applicable one (`follows_precedent:<id>` / `distinguishes_precedent:{...}`).
  Write path + gate logic proven vs real data; the full LLM-driven agentic-loop citation
  is BLOCKED on the collector having no LLM provider configured.
- **Witnessing**: every loop turn is WARD-witnessed. Verify it:
  ```
  # turns stored == turn envelopes == chained ward_entries
  # (collector aee.db: dev_loop_session_events + envelopes intent='quox.dev.loop.turn';
  #  ward.db: ward_entries source_kind='AEE'), then verifyChain(chainId) returns INTACT.
  ```
  Do NOT claim "witnessed" without checking the chain: this exact claim was once an
  overclaim (only spawn/interrupt were witnessed) before per-turn witnessing (#455) was
  built and proven.

## Loop mode has no machine-checked exit condition (verified 2026-10-13, quox#808)

`--goal-condition` on a LOOP objective is NOT evaluated by the server. In loop mode it is only
appended to the model's prompt as plain text (`services/tasks/lib/loopDispatch.js:214`,
`Goal condition: ...`); nothing ever checks it. A loop ends only when the model decides to stop,
a `max_turns`/`max_duration` cap or budget/risk/HITL gate trips, the stuck detector or a DEFCON
kill fires, or a human halts it. So "iterate until X" in loop mode means "the model judges X",
and you should always set caps.

For a declarative, server-judged "keep going until X", use a DAG objective with
`goal_condition`: after each round `services/tasks/lib/goalEvaluator.js` asks the LLM whether the
goal is met, and `dagUtils.js` re-observes and decomposes more tasks if not (bounded cycles).

## Run until done, on a cadence, with a verifiable DONE (2026-10-26)

A loop used to end the moment the model's reply ended. Now a loop with a done criterion is DRIVEN by the runner,
turn after turn (same conversation, `--resume`), so "until X" and "every minute for 5 minutes" work:

    quox objective create "Make six files" --execution-mode loop --capability-scope Read,Write,Glob \
      --until "all six files exist" --max-iterations 8 \
      --done-file f6                 # optional: the runner checks it itself, a DONE claim without it is rejected
    quox objective create "Watch /health" --execution-mode loop --capability-scope WebFetch \
      --until "5 checks done" --every-seconds 60 --max-duration-ms 300000

- The model ends each turn `DONE: <evidence>` or `NEXT: <what next>`; no DONE = the runner starts the next turn.
- `--max-iterations` counts TURNS here. Hitting it without DONE ends `completed_with_errors`
  ("stopped at turn limit before the goal was met"), never a clean completed. A cadence loop (`--every-seconds`) that
  runs out its `--max-duration-ms` is the time box doing its job: completed.
- `--every-seconds` 30-3600: the runner waits (durable; a tasks restart resumes a waiting loop). Never ask the model to sleep.
- Every loop has ONE durable workspace (cwd of every turn, survives restarts); `quox loop status <id>` prints it.
  `--workspace NAME` (a name, never a path) lets a follow-up loop reuse the files. `--done-command "test -f f6"` must be a
  command the loop's own scope lets it run.
- A turn that dies is retried once after 10 s; the failure names the cause (exit code, stderr, spawn error).
- Claude backend, core-local proven; fleet hosts run the same driver but have no workspace/verification yet.
- From chat: "as a loop ... every minute for 5 minutes" is a loop with cadence (not a schedule): chat maps it to
  `every_seconds` + `constraints.max_duration_seconds`. Proof: `~/quoxon-work/journeys/qloop-runner-semantics.md`.

(This supersedes the "no machine-checked exit condition" section below for loops that carry `--until`; `--goal-condition`
alone is still only prompt text.)

## Wait for an email (mail watch, 2026-10-26)

Natural ask in chat, no "loop" needed: "sit and watch and wait for an email from Sam at <vendor> that should arrive at my
you@example.com inbox". Chat offers a plain "keep going" card; yes creates a loop with scope `mail_search, send_notification`
only, `every_seconds` 60, a 2 hour box (8 hours is the wish, 2 hours is the engine cap, the card says so) and
`done_check [{"kind":"mail_arrived","from":"Sam at <vendor>","account":"you@example.com"}]`.

- `mail_search {from?, subject?, since?, account?, limit}` is a READ ACTION the runner performs through the collector's
  governed `inbox_accounts` + `inbox_search`: sender, subject, received time, 160 char snippet. Never a body or attachment.
  No approval card. It only sees mail InboxQ has already SYNCED (scheduler tick, `quox mail sync <id>` to force one).
- `mail_arrived` is verified by the RUNNER, not the model: it polls the mailbox every cadence WITHOUT a model turn, counts
  only mail dated after the loop started (2 min grace), and on a hit gives the model ONE final turn to send
  `send_notification {channel:"inbox",recipient:"me"}`. That notice goes to the loop owner's own inbox and is NOT gated; any
  other channel (email, slack, telegram) or another user still raises the approval card.
- No mail by the time limit ends `completed_with_errors` ("no matching mail arrived"), never a clean completed.
- vs `quox mail watch add`: a standing watch only counts hits and tags the item for LUCID; it notifies nobody. Use the loop
  when you want to be told.

## 5b. Observe, approve and retry a loop (CLI recipe)

Create (loop mode always holds a before_start approval):

```
quox objective create "<goal>" --execution-mode loop --loop-backend claude \
  --capability-scope "Read,Grep,Glob" \
  --observe-every 5 --observe-milestones \
  --max-iterations 6 --max-duration-ms 300000
quox objective start <id>                      # returns the before_start checkpoint
quox objective checkpoints                     # pending HITL checkpoints across the org
quox objective approve-checkpoint <objectiveId> <checkpointId> --notes "<why>"
quox objective deny-checkpoint <objectiveId> <checkpointId> --notes "<why>"
```

| Flag on `objective create` | Meaning |
|---|---|
| `--execution-mode dag\|loop` | `loop` runs a QLoop backend instead of a reviewable DAG plan |
| `--loop-backend claude\|codex` | loop mode only, default claude |
| `--capability-scope <tools>` | comma-separated tool names the loop may call (repeatable); an empty scope escalates every tool |
| `--observe-every <n>` | emit a status line every N turns while the loop runs |
| `--observe-milestones` | lift `MILESTONE:` lines from the loop output into headline updates |
| `--max-iterations <n>`, `--max-duration-ms <n>` | loop bounds |
| `--goal-condition <text>` | re-observe loop exit condition (advisory, not machine-checked) |
| `--system-prompt <text>` | per-objective system prompt |

Watch a running loop:

```
quox loop list [--limit <n>]                   # running and recent loops in this org
quox loop status <id>                          # state, turn n/max, host, backend, scope, last turns, receipts
quox loop watch <id>                           # one line per event, reconnects on drop
quox loop watch <id> --quiet                   # headlines only: started, observe points, final line
quox loop watch <id> --spool                   # also stream the loop output text under each turn
quox loop watch <id> --since <event_seq>       # resume after a printed event_seq
quox loop watch <id> --no-wait-receipts        # print the final line without waiting up to 90s for receipts
```

| `loop watch` exit code | Meaning |
|---|---|
| 0 | completed |
| 1 | failed |
| 2 | halted |
| 3 | interrupted |
| 4 | connection lost |

Retry, stop and instance admin:

```
quox objective retry <id>                      # failed or partial: failed and skipped steps reset, plan returns for approval
quox objective halt <objectiveId> --notes "<reason>"   # unconditional stop of a RUNNING loop, kills the live session
quox objective cancel <objectiveId>              # pending or finished objectives; for a running loop prefer halt
quox loop core-local list                      # workspaces allowed to run loops inside the server (instance admin)
quox loop core-local add <orgId>
quox loop core-local remove <orgId>
```

- Approving a checkpoint is a human decision: never approve one on someone else's behalf.
- `approve-checkpoint` and `deny-checkpoint` act on one HITL checkpoint; the DAG plan itself is approved with `quox objective approve <id>`.

## 6. Honest maturity (do not overclaim)

Read `STATUS_AND_LIMITS_QLOOP.md` for the current row-by-row map. As of 2026-08-14:
LIVE = native loop, per-turn WARD witnessing, deny-by-default scope, self-extension (both
backends), multi-backend, budget+interval checkpoint gates + approve, precedent write+gate
logic, per-turn budget/turn caps + hard kill, AND the deny/interrupt TEETH (signed
structured-kill stops a live loop on .131, `killed:true`, seq frozen, objective failed,
witnessed). BETA = Observer stuck-verdicts (interrupt proven, verdicts not fired live),
lineage (shipped, not driven). PARTIAL = gate-triggered deny during a live run (fast loops
self-complete before a gate fires; no on-demand human halt lever yet). BLOCKED = precedent
full agentic loop (collector LLM provider). NOT STARTED = autopilot "no human" (north star,
not shipped).

## Reach for it first, and leave it better than you found it

If you drive a QLoop loop and a recipe here is stale, wrong, or a step needed a human that
should have been a `quox` verb, fix THIS file in the same session (per the quoxpert family
discipline), and update `STATUS_AND_LIMITS_QLOOP.md` if a maturity row moved. QLoop is a
live surface; keep this recipe honest against it.
