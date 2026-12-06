---
name: quoxpert-flow
description: "Operate the quoxflow workflow engine: AEE envelopes, the
  AOCL-aligned control pipeline, 18 node executors, the expression engine (vm
  sandbox), the policy DSL, the HITL approval gate, and evidence chains, via
  the quox CLI's workflow/run/trigger/objective/skills command groups. Load
  when the user wants to create, run, inspect, debug, or govern a Quox
  workflow, an autonomous objective, or a QSKL crystal skill."
argument-hint: "<task, e.g. 'run a workflow and inspect its envelopes' or 'approve a paused objective'>"
metadata:
  quoxpert:
    source_repo: quoxflow (engine) + quox-dashboard (cli/)
    sources:
      - repo: quoxflow
        path: CLAUDE.md
      - repo: quoxflow
        path: src/pipeline/layers/index.ts
      - repo: quoxflow
        path: src/executors/
      - repo: quoxflow
        path: src/approval/
      - repo: quoxflow
        path: src/evidence/
      - repo: quox-dashboard
        path: CODEBASE_MAP.md#cli-commands-quoxcli
      - repo: quox-dashboard
        cmd: "node cli/bin/quox.js workflow|run|trigger|objective|skills --help"
    generated_at: 2026-07-25
    quox_version: ">=0.1 pre-1.0"
license: LicenseRef-SkillRights-Reserved-1.0
---

# Quoxpert: QuoxFlow Workflow Engine

## What this is

QuoxFlow is Quox's auditable, n8n-compatible workflow engine (TypeScript, ULID
IDs, AEE envelope protocol). Every workflow run passes through an
**AOCL-aligned control pipeline** (Ingress → Identity → Policy → Context → Execute
→ Verify → Assemble, mapped onto the 11-layer canonical AOCL taxonomy L0-L10),
and each layer emits an AEE envelope, giving you a full
audit trail for any run, not just its final output. Workflows are built from
**18 node types** (`call`, `transform`, `condition`, `switch`, `loop`, `try`,
`catch`, `throw`, `wait`, `log`, `subworkflow`, `parallel`, `merge`,
`aggregate`, `webhook`, `start`, `end`, `noop`), with a sandboxed **expression
engine** (`vm.createContext`, 1s timeout, `${input.field}` / `${variables.x}`
syntax; `env` is always `{}`, never exposed for security). Destructive or
sensitive steps can be gated behind the **HITL approval engine**, and
everything durable is captured by the **evidence** subsystem.

QSKL "Crystals" (`quox skills`) are QuoxFlow workflows that have been
**crystallised**: proven-good executions promoted into a reusable, versioned
skill library that Quox's own agents (and you, via the CLI) can invoke by ID.

## When (not) to use this sub-skill

Use this when the user wants to: build/run/inspect a workflow, chase down
what happened inside a run (envelopes, layer-by-layer), work with autonomous
**objectives** (multi-step goal decomposition), manage trigger subscriptions
(webhooks/schedules/events), or run/promote a QSKL skill.

**Do NOT use this for:**
- General terminal control of a Quox instance unrelated to workflows/skills
  (auth, teams, plugins, backups) → the CLI-wide skill.
- Chat-driven fleet ops through Claude's own MCP tool calls rather than the
  `quox` binary → the MCP-composition skill.
- Building a *new* `.quoxplugin` extension → the plugin-SDK skill.
- QSKL vs Quoxpert itself: see the root `quoxpert` skill's "What Quoxpert is
  NOT" section for the full disambiguation.

## Install & connect

QuoxFlow ships as part of the QuoxCORE stack: there's nothing separate to
install. Point the `quox` CLI at your instance and authenticate; workflow
data is served through the same collector/CLI auth path as everything else.

    npm install -g quoxcli          # or the curl installer from quox.ai/downloads
    quox login                      # browser/device flow against your instance
    quox status                     # confirms collector + quoxflow are reachable

QuoxFlow never needs a secret typed into chat: auth is a token issued by
`quox login`, stored in your local CLI profile. If a recipe below needs an
org, pick one first: `quox org list` / `--org <slug>` on any command.

## Command map
<!-- quoxpert:generated:start command-map -->
| Command | Purpose |
|---|---|
| `quox workflow` | list, get, create, update, delete, run, publish, apply (declarative YAML/JSON), validate, import-n8n, import-objective |
| `quox run` | list, get, create, cancel, resume: workflow **runs** (executions of a published workflow) |
| `quox trigger` | webhooks, schedules, events (list active subscriptions), workflow-activate/deactivate, pause/resume (a schedule), webhook-fire (test-fire an inbound webhook) |
| `quox objective` | create, list, get, start (decompose into tasks), approve (execute the decomposed plan), retry, checkpoints, approve-checkpoint / deny-checkpoint `<objectiveId> <checkpointId>` (one HITL checkpoint, not the plan), cancel, halt (unconditional human stop of a RUNNING QLoop loop), archive `<objectiveId> [--why]` (ENDED objectives only, a person only, never deletes) |
| `quox skills` | list, show, run, review (QSKL-SAFETY queue), library, from-execution (crystallise), promote-draft, rollback-to-version |
| `quox aee` | store, get, query, conversations, stats: raw AEE envelope inspection |
<!-- quoxpert:generated:end command-map -->

## Recipes (hand-authored: the actual expertise)

### 1. List workflows and see what's published
    quox workflow list
    quox workflow list --status active

### 2. Create a workflow declaratively and apply it
A workflow file has `id` (omit for create), `name`, and a `nodes` array;
each node has `id`, `type` (e.g. `flow:condition`, `data:transform`,
`trigger:webhook`), `name`, and a `config` object. Expressions inside
`config.expression` run in the sandboxed engine, e.g.
`input.amount >= 100 ? 'large-discount' : 'no-discount'`.

    quox workflow apply -f my-workflow.json
    # POSTs (create) if the file has no id; PUTs with a diff-preview if it does

### 3. Validate before you trust it
`workflow validate` checks the STORED workflow by id: always `apply` your
latest file first, then validate:

    quox workflow apply -f my-workflow.json
    quox workflow validate <workflowId>

### 4. Publish, then run
A workflow must be published/active before it can execute:

    quox workflow publish <workflowId>
    quox workflow run <workflowId> --input '{"amount": 500, "isVip": false}'

### 4b. Run a workflow and follow it (there is no watch or follow flag)
    quox workflow run <workflowId> --input '<json>'   # prints the runId (workflow must be published)
    quox run get <runId>                              # status, failedStep, failure/error code, retry hint
Re-run `quox run get <runId>` to follow progress (poll it); `quox workflow run` and `quox run get` have no `--watch`/`--follow` flag (checked with `--help`, 2026-10-26). `quox run resume <runId>` only continues a PAUSED run; find failed ones with `quox run list --workflow <id> --status failed`.

### 4c. Check whether a step was refused (objective get, run get)
    quox objective get <objectiveId>   # each task's status; a step the governance layer refused is FAILED with the refusal reason (from the collector's per-call tool_outcomes: ok / failed / denied)
    quox run get <runId>               # for a workflow run: status, failedStep (node name + id), failure/error code
- Start there, not with `aee query`: it reads a step's outcome in one call. `quox aee query` / `quox aee get <envelopeId>` is only the deeper envelope trail (see 5) when you need the per-layer policy decision behind it.

### 4d. A plain HTTP check that reports the status code (the `call` node)
`call` is the plain HTTP request step (no AI). Verified from quoxflow
`src/executors/call.executor.ts` (2026-11-05): config `{ url, method: 'GET',
headers?, params?, body?, timeout?, retry? }`; a 2xx answer gives the step output
`{ status, statusText, headers, data }`, so the next node reads the HTTP status
code as `input.status` (e.g. a `notification:deliver` message
`"quox.ai answered ${input.status}"`). A 4xx/5xx answer FAILS the step (an
HttpError carrying the status), it does not return the code; wrap it in
`error:try`/`error:catch` if a down site must still deliver a message. The URL is
SSRF-guarded (public hosts only). Weekday 08:00 site check:

    trigger:schedule { expression: "0 8 * * 1-5", timezone: "UTC" }
      -> call { url: "https://quox.ai", method: "GET" }
      -> notification:deliver { title: "site check", message: "quox.ai answered ${input.status}" }

### 4f. Use an earlier step's output in a later step's text (verified 2026-11-05)
Verified from quoxflow `src/expression/template.ts` (the title/message interpolator
for `notification:deliver` and `human:task`) and `src/core/execution.ts`
(`nodes.<id or name>.{input,output}`):

    ${input.status}                the previous step's output (what this step received)
    ${nodes.c1.output.status}      canonical: any earlier step by id (or name); works on every engine build
    ${c1.status}                   shorthand for nodes.c1.output.status
    ${c1.output.status}            shorthand; and {{c1.output.status}} (Handlebars is rewritten to ${...})

Example: call step id `c1`, then `notification:deliver { message: "quox.ai answered
${nodes.c1.output.status}" }` delivers "quox.ai answered 200". Write the canonical form.
- **Until quoxflow a6e9fe8 is deployed, `{{c1.output.status}}` / `${c1.output.status}`
  deliver the LITERAL text and the run still completes** (the shorthand rewrote it to
  `nodes.c1.output.output.status`, and an unresolvable reference fell back to the
  original string). SEER caught this on wf-1793854076021-p8cz2q.
- After a6e9fe8: an unresolvable reference fails the step `TEMPLATE_UNRESOLVED`
  naming the expression (nothing is delivered), and create/update answer 400 for a
  reference to a node not in the workflow, or a call output field other than
  `status, statusText, headers, data`.
- Verify a test run by what it DELIVERED, not by `status: completed`: chat's
  `execute_workflow` / `get_execution` return `delivered` (each step's title and
  message) and `delivery_ok` (false when a `{{...}}`/`${...}` marker is left); from the
  terminal, `quox inbox list` shows the delivered item's text.

`data:transform` cannot make a request (it only evaluates an expression), and
chat's `web_read` tool reads page text with no status code: neither replaces `call`.
A refused HTTP-looking node type (`http:get`, `fetch`, ...) now says so in its 400.

### 4e. Repair a workflow in place: update, never delete + recreate
To fix a workflow you just built (missing trigger, wrong step), edit it in place:
chat's `update_workflow` tool (collector, 2026-11-05) or `PUT /api/workflows/<id>`
(`quox workflow apply -f` with the id, `--force` in a non-TTY). Send the COMPLETE
new `nodes` and `edges` (they replace the old ones; `get_workflow` /
`quox workflow get <id>` first). `delete_workflow` is only for removing a workflow:
it is held for the user's approval (destructive default gate, quox#1290), so a
delete-then-recreate repair stalls the turn on a card. If the workflow is already
active, deactivate then activate it so the trigger picks up the new graph.

### 5. Fetch the details of a workflow run by id (`quox run get`) and inspect its envelopes
    quox run list --limit 20               # recent runs, newest first
    quox run list --workflow <workflowId> --status failed --limit 20
    quox run get <runId>                   # status, failedStep, full error code, retry hint
    quox aee query --type result --from 2026-07-01 --limit 50
    quox aee get <envelopeId>          # single envelope, full payload

Each AOCL layer (ingress/identity/policy/context/execute/verify/assemble)
shows up as its own envelope in the query results for a run's correlation ID.
This is how you see *why* a step was allowed or blocked, not just what it
returned.

### 6. Cancel or resume a run
    quox run cancel <runId>
    quox run resume <runId>            # after a paused/HITL-gated step clears

### 7. Work with triggers
    quox trigger webhooks              # inbound webhook paths from active nodes
    quox trigger schedules             # cron schedules owned by quoxflow
    quox trigger events                # active EventBus subscriptions
    quox trigger workflow-activate <id>
    quox trigger workflow-deactivate <id>
    quox trigger pause <id> [node]     # pause a schedule; persists config.paused, survives restarts
    quox trigger resume <id> [node]    # resume it (node needed only when the workflow has >1 schedule)
    quox trigger webhook-fire <path> [--body '{"k":1}' | --body @file.json]

**Pause or unpause a schedule: `quox trigger pause|resume <id> [node]`** (live 2026-10-19, b3f88ee19). It calls
quoxflow's org-scoped /api/schedules/<wf>/<node>/pause|resume, persists `config.paused` and emits
SCHEDULE.PAUSED/RESUMED. Do NOT re-apply the workflow JSON with paused:true any more (that was the old workaround:
apply alone does not re-register the trigger). Check with `quox trigger schedules` (active yes/no).

**Test-fire a webhook: `quox trigger webhook-fire <path> [--body json|@file]`.** It POSTs the public ingress as an
outside caller: no credentials and no caller labels are sent, because the route stores every request header in the
run's trigger data. The run is `system:webhook:<path>`. `--body @file` reads only a regular file inside the current
directory (never a .env, key or config file).

### 8. Create and run an autonomous objective
    quox objective create "Audit all hosts for expired TLS certs"
    quox objective list
    quox objective get <id>            # tasks, checkpoints, DAG
    quox objective start <id>          # decomposes into tasks
    quox objective approve <id>        # approve the decomposed plan → execute

### 9. Run a QSKL skill (crystal) directly
    quox skills list --category infrastructure --edition stable
    quox skills show <id>
    quox skills run <id> --data '{"hostId": "docker01"}'
    quox skills run <id> --data '{}' --async   # fire-and-forget, returns an executionId

### 10. Crystallise a good workflow run into a reusable skill
    quox skills from-execution <workflowId>
    # idempotent: returns the existing skill if this workflow was already crystallised

### 11. Import an n8n export, or an objective template as a workflow
    quox workflow import-n8n -f export.json
    quox workflow import-objective -f objective-template.json
    # -f/--file is required: it reads a template FILE (a bare template
    # object, or { template, schedule, options }), not a --template <id> flag.
    # Optional: --cron <expr>, --timezone <tz>, --activate, --include-approval-gate
    # Both imports are stored NOT active unless --activate (owner decision 2026-11-05).

### 12. Route an approval-gated step (HITL)
When a workflow node hits the approval-gate executor, the run pauses and a
HITL inbox item is created. Approve/deny from the inbox, then resume the run:

    quox inbox list --status pending
    quox inbox respond <itemId> --action approve --comment "reviewed"
    quox run resume <runId>

## Gotchas

- **Expressions reference workflow variables as `vars`, NOT `variables`**
  (verified 2026-08-22, quox#466). The isolated-vm sandbox injects `input`,
  `nodes`, `vars`, `workflow`, `execution`, `env`, plus a `$` helper
  (`$.now()`, `$.uuid()`, `$.base64Encode/Decode`, `$.jsonPath`). The
  top-level workflow JSON key is `variables`, but inside any expression
  (data:transform, flow:condition, `${...}` config interpolation) it is
  `vars`. (`variables` is now also bound as an alias of `vars`, quoxflow
  src/expression/engine.ts, fleet #466, so old `variables.x` expressions run;
  write `vars` in new ones.)
  Standard ECMAScript built-ins (Date, Math, JSON, String) ARE available:
  only Node APIs (require/process/Buffer) are absent.

- **A `trigger:webhook` delivers the POST body at `input.data`, not
  `input.body`** (quox#467). The next node sees
  `{data:{<your JSON>}, path, method, headers, trigger, receivedAt}`. Read
  the payload as `input.data.<field>`. Getting this wrong fails silently:
  the transform produces empty/default fields and the run mis-routes with no
  error. The webhook ingress is `POST http://<quoxflow>:3200/webhooks/<path>`
  (unauthenticated trigger); the response returns an `executionId`. Fire it
  with `quox trigger webhook-fire <path> --body '<json>'`, not a raw curl:
  a curl carrying your bearer stores that token in the run's trigger data.

- **Two stores, two go-live verbs.** A workflow made with `quox workflow create`
  lives in the auth-service store: `quox workflow publish <id>` publishes it.
  A workflow made with `quox workflow apply -f` lives in the quoxflow engine
  store: make it live with `quox trigger workflow-activate <id>` (and
  `quox trigger workflow-deactivate <id>` to stop it). There is NO
  `workflow activate` verb. `publish` on an engine-only workflow answers with a
  pointer to `workflow-activate`, not a bare 404. `workflow run <id>` needs the
  workflow published or activated. `quox workflow apply -f` on an UPDATE prompts
  for diff confirmation and no-ops in a non-TTY unless you pass `--force`.

- **Reading a run.** `quox run get <runId>` shows status, `failedStep`
  (node name and id), the full error code and, for a failed run, a `retry`
  line (`auto-retried as <id>` or `retryable: quox run create --workflow <id>`).
  `quox run list --workflow <id> --status failed --limit 20` filters server
  side. `quox run resume <runId>` answers at once with a follow-up hint; add
  `--wait` to block. `quox inbox list` shows the matching approval item for a
  paused run. For a node-level trace beyond `run get`, use
  `quox trace` (see the CLI skill).

- **Creating a workflow does NOT arm it; arming is opt-in** (owner decision 2026-11-05, "opt-in yes"; replaces
  the quox#1540 "armed on create" behaviour). quoxflow's `POST /api/workflows` stores a new workflow `active: false`
  and registers no trigger unless the body carries `activate: true` (a non-boolean is a 400; the flag is never stored
  in the definition). An upsert of an existing id keeps its active flag. The same rule covers `import-n8n`
  (`options.activate`) and `import-objective` (`options.activate`): without it the import is stored inactive, so the
  startup bootstrap never arms it. Surfaces: `quox workflow create --activate`, `quox workflow apply -f <file>
  --activate` (create path only; an update never changes arming), `quox workflow import-n8n --activate`; chat's
  create_workflow / deploy_template take `activate` (create_workflow's old `deploy` is an alias) and the model sets
  it only when the user asked THIS turn to schedule it / turn it on ("make a weekday 8am workflow and turn it on"
  arms; "make a weekday 8am workflow" does not). A not-armed result says "NOT active" and offers "turn it on" ->
  activate_workflow; a follow-up "turn it on" / "arm it" / "activate it" is routed to activate_workflow. Arm later
  with `quox trigger workflow-activate <id>`. The create/update answers still carry `trigger_state` (`active`,
  `armed`, `next_run_at`, per-node `schedules`, `stale`); check with `quox workflow schedule <id>` (Next Fire).
  A plain-created `trigger:webhook` workflow has no registered webhook path until armed, so its ingress answers
  404 (a manual `quox run create --workflow <id>` still runs it).
- **`workflow validate` validates the stored copy, not your local file.**
  `apply` first, or you're validating stale content.
- **A workflow must be published before `workflow run` will execute it.**
  Running an unpublished ID fails with a clear error, not a silent no-op.
- **Expression engine has no `process.env` access, ever.** `env` is
  hard-coded `{}` for security. Don't write expressions that assume secrets
  or host env vars are reachable from inside a workflow node.
- **`skills run` takes the skill's `sourceWorkflowId`, not an arbitrary
  workflow ID.** Use `skills show <id>` first if unsure which workflow
  backs a given skill.
- **Approval-gated runs pause, they don't fail.** A paused run shows up in
  `quox run get <runId>` with a paused status and a matching HITL inbox item;
  check `quox inbox list --status pending` before assuming a run is stuck.
- **QSKL vs Quoxpert**: see the root `quoxpert` skill's "What Quoxpert is NOT"
  section for the full disambiguation.
- **Run an engine workflow with `quox run create --workflow <id>`, then
  `quox run get <runId>`** (proven 2026-11-05, quox#1507). An engine workflow
  needs a trigger node (`trigger:webhook` works for a manual run) or the run
  fails `NO_TRIGGER`. Three traps: `quox workflow publish` refuses a workflow
  made by `quox workflow create` (it lives in the engine store; its message
  points back at `workflow create`, use `quox trigger workflow-activate`);
  `quox --json workflow run <id>` printed nothing; and `run create --wait`
  prints only "The server hit an error." for a FAILED run, because the
  engine's sync execute answers 500 with the run record. Use the async run +
  `run get` to see the failure line.
- **action:tool failures name their cause** (quoxflow e6cb311): a tool that
  answers `success:false` fails the step `TOOL_FAILED: <tool> failed: <text>`.
  An RBAC refusal reads `Agent quoxflow is not authorized to use <tool>`: the
  fix is the quoxflow grant in the collector's `AGENT_TOOLS.quoxflow`.
  `slot_say` is granted (posts as `quoxflow (agent)`); the run's org rides as
  `org_id`, so org-scoped tools work from a workflow.

<!-- >>> tips (generated by sync-quoxpert-tips; do not edit) >>> -->
## Tips users see

Quox shows these one-line tips to users (`quox tips`). Know them so you can point at the right command.

- **Read a workflow run**: `/workflow` (stable; shows when: workflows)
<!-- <<< tips <<< -->
