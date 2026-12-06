---
name: quoxpert-cli-governance
description: "Reference for the `quox` verbs behind governance and evidence: policies and
  the WARD chain, certification, AEE envelopes, VOLT bundle verification, trace
  replay and comparison, the DoneEngine readiness check, QuoxSecurity
  engagements and findings, tool approvals and the HITL inbox, and the read-only
  cognitive implants (mind), compliance reports, the trust layer (self-audit,
  WARD hash format, signed keys), asking a human (ask, run-request), away mode
  and OCULUS. Load when a task is \"is this actually done\",
  \"verify this evidence\", \"replay a trace\", \"approve a held action\",
  \"file a finding\"."
argument-hint: "<task, e.g. 'which flags does X take'>"
metadata:
  quoxpert:
    source_repo: quox-dashboard (cli/)
    sources:
      - repo: quox-dashboard
        cmd: "quox <domain> --help (walked recursively by quoxpert-coverage)"
license: LicenseRef-SkillRights-Reserved-1.0
---

# Quoxpert CLI reference: Governance, evidence and engagements

Command reference generated from the live `quox` help tree. It lists the verbs that no hand-written recipe in the other quoxpert skills teaches yet. For concepts, approval flow and gotchas load `quoxpert-cli` first.

- Usage is `quox <verb> <args>`; `<arg>` is required, `[arg]` is optional, flags are indented under their verb.
- Add `-o json` for machine output (`table`, `json`, `csv`, `quiet`).
- Writes that are destructive or sensitive are held for human approval: report "awaiting approval", never "done".
- Never pass a secret as an argument: use the verb's stdin or file option.
- Regenerate with `quoxpert-coverage --regen-refs`; verify with `quoxpert-coverage` (fails on any stale verb or flag).

<!-- coverage-ref: governance,evidence,aee,volt,trace,done,engagement,approvals,inbox,mind,compliance,trust,ask,run-request,away,oculus -->

### quox governance

- Governance: policies, WARD chain, VOLT evidence + certification

```
quox governance approval resolve <entryId>   # Approve or reject a pending policy change
    --outcome <outcome>   # approved | rejected
    --reason <text>   # reason / comment for the decision
    --approved-by <id>   # approver identity (defaults to the logged-in user)
quox governance cert get <certId>   # Get a certification by ID
quox governance policy create   # Create a new governance policy
    --name <name>   # policy name
    --category <category>   # policy category
    --effect <effect>   # allow | deny | require_approval | redact |
    --priority <n>   # priority (lower runs first)
    --scope <json>   # scope as JSON, e.g. '{"agents":["*"]}'
    --conditions <json>   # conditions as JSON
    --enabled <bool>   # enabled state (true|false) (default: "true")
    --reason <text>   # reason for the policy
    --framework-mapping <json>   # framework mapping as a JSON array
    --audit-required   # flag this policy as requiring audit
quox governance policy delete <id>   # Delete a governance policy
quox governance policy get <id>   # Show policy details
quox governance policy history   # Show policy change history (org-wide, or a single policy with --policy)
    --policy <id>   # show history for a single policy ID instead of the whole org
    --operation <op>   # filter by operation: created | updated | deleted
    --actor <id>   # filter by actor ID
    --since <iso>   # filter: since ISO timestamp
    --until <iso>   # filter: until ISO timestamp
    --limit <n>   # max results
    --offset <n>   # result offset
quox governance policy list   # List governance policies
    --category <category>   # filter by category
    --enabled <bool>   # filter by enabled state (true|false)
    --effect <effect>   # filter by effect
    --limit <n>   # max results (default: "100")
    --offset <n>   # result offset (default: "0")
quox governance policy pending-approvals   # List policy changes awaiting second-approver sign-off
quox governance policy update <id>   # Update a governance policy (may require second-approver sign-off)
    --name <name>   # new name
    --category <category>   # new category
    --effect <effect>   # new effect: allow | deny | require_approval | redact |
    --priority <n>   # new priority
    --scope <json>   # new scope as JSON
    --conditions <json>   # new conditions as JSON
    --enabled <bool>   # new enabled state (true|false)
    --reason <text>   # reason for the change
    --enforce-4eyes   # require second-approver sign-off for this change
quox governance policy validate   # Validate a policy definition without saving (dry run)
    --name <name>   # policy name
    --category <category>   # policy category
    --effect <effect>   # allow | deny | require_approval | redact | log_only
    --priority <n>   # priority
    --scope <json>   # scope as JSON
    --conditions <json>   # conditions as JSON
    --enabled <bool>   # enabled state (true|false) (default: "true")
quox governance template conflicts <packId>   # Check a template pack for conflicts with existing policies before enabling
quox governance template enable <packId>   # Enable a template pack for the active org (creates its policies)
    --created-by <id>   # attribute the created policies to this actor
quox governance template list   # List available template packs
quox governance template show <packId>   # Show a template pack with its full policy set
quox governance traces   # Query quoxflow execution traces (observations)
    --task <id>   # task ID
    --correlation <id>   # correlation ID
    --workflow <id>   # workflow ID
    --org <id>   # org ID (overrides active org)
quox governance ward tips   # List signed WARD chain tips (newest first)
    --chain <chainId>   # chain ID (default: newest 50 tips across your visible
    --limit <n>   # max results (with --chain: default 100, max 500; without:
    --before-seq <n>   # only tips with tip_seq below this (cursor for the next
quox governance ward verify-receipt <envelopeId>   # Verify the WARD witness of one receipt (entry to covering signed tip)
    --chain <chainId>   # chain to look in (default: resolved from the id)
    --kind <sourceKind>   # source kind (AEE|AOCL|VOLT|WARD|EXTERNAL) (default:
```

### quox evidence

- Evidence stores: AEE, WARD, VOLT

```
quox evidence bundle [conversation]   # Export a signed, offline-verifiable evidence bundle (zip) of every AEE envelope, WARD receipt and VOLT run for one conversation
    --out <file.zip>   # where to write it (default
    --json   # print the result as JSON
quox evidence status   # Evidence stores (AEE, WARD, VOLT): size, rows, time span, growth, archive and backup, read-only.
quox evidence verify <file.zip>   # Verify an evidence bundle zip offline: file hashes, envelope list hash, counts and the Ed25519 signature (no network)
    --json   # print the result as JSON
    --keyset <file>   # a signed key set (quox-keyset JSON): the signer must
    --root <public key>   # the key set root public key, pinned out of band
```

### quox aee

- Agent Envelope Exchange protocol

```
quox aee stats   # AEE statistics
quox aee store   # Store an AEE envelope
    --envelope <json>   # envelope data as JSON
```

### quox volt

- VOLT evidence bundle verification and inspection

```
quox volt export <file>   # Re-export a bundle in a different format
    --ndjson <outfile>   # export events as NDJSON
    --manifest <outfile>   # export manifest as JSON
    --pretty   # pretty-print JSON output
quox volt summary <file>   # Quick summary of a bundle (no verification)
```

### quox trace

- Trace Replay & Visualization: assembled traces, simulation, comparison, replay sessions

```
quox trace comparison create   # Persist a comparison across two or more traces
    --corr-ids <ids>   # comma-separated conversation IDs (corr) to compare
    --id <id>   # comparison ID (auto-generated if omitted)
    --name <name>   # comparison name
    --options <json>   # JSON comparison options
    --result <json>   # JSON precomputed comparison result
    --similarity-score <n>   # similarity score (0-1)
quox trace comparison delete <id>   # Delete a trace comparison
    --force   # skip confirmation
quox trace comparison delete-all   # Delete ALL trace comparisons
    --force   # skip confirmation
quox trace comparison get <id>   # Show a trace comparison
quox trace comparison list   # List trace comparisons
    --limit <n>   # max results (default: "30")
    --offset <n>   # result offset (default: "0")
quox trace comparison update <id>   # Rename a trace comparison
    --name <name>   # new name
quox trace correlation create   # Store a correlation tree in the cache (24h TTL)
    --root-run-id <id>   # root run ID
    --correlation-id <id>   # correlation ID
    --id <id>   # cache entry ID (auto-generated if omitted)
    --tree <json>   # JSON correlation tree (default: "{}")
    --stats <json>   # JSON stats object
    --agent-count <n>   # agent count (default: "0")
    --handoff-count <n>   # handoff count (default: "0")
quox trace correlation delete <rootRunId>   # Delete the cached correlation for a root run
    --force   # skip confirmation
quox trace correlation get <rootRunId>   # Show the cached correlation tree for a root run
quox trace correlation list   # List cached correlations
    --limit <n>   # max results (default: "30")
    --offset <n>   # result offset (default: "0")
quox trace replay create   # Create a replay session for a run
    --run-id <runId>   # the RUN_ id being replayed
    --id <id>   # replay session ID (auto-generated if omitted)
    --status <status>   # initial status (default: "pending")
    --query <text>   # replacement query for the replay
    --layer-config <json>   # JSON layer configuration
    --mock-config <json>   # JSON mock configuration
    --original-trace <json>   # JSON snapshot of the original trace
quox trace replay delete <id>   # Delete a replay session
    --force   # skip confirmation
quox trace replay delete-all   # Delete ALL replay sessions
    --force   # skip confirmation
quox trace replay get <id>   # Show a replay session
quox trace replay list   # List replay sessions
    --limit <n>   # max results (default: "30")
    --offset <n>   # result offset (default: "0")
quox trace replay update <id>   # Update a replay session (status and/or result)
    --status <status>   # new status
    --result <json>   # JSON replay result
```

### quox done

- Quox DoneEngine: is this actually done, and what is the evidence?

```
quox done bar [pack]   # One rule pack against its subjects: BOTH finish lines, build and deployed
    --snapshot   # append this reading to the snapshot history
    --org <id>   # measure FOR this org: plan evidence reads as it, the snapshot is
quox done board   # Estate scoreboard: every surface, score, attested gates, deploy state
    --json   # machine-readable, includes raw deploy state
    --dod   # per-surface gates, split by evidence class
    --no-deploy   # skip docker/git; Deployed Ready becomes unknown, which is not a
quox done check [subject]   # Can this ship? exit 0 clear, 1 refused with reasons, 2 unknown.
    --pack <id>   # rule pack to judge against (default: "launch-spine")
    --json   # structured verdict for agents
    --root <path>   # judge <subject> in this repo, reading its own STATUS map with
quox done checklist [pack]   # The builder checklist GENERATED from a pack (every gate the engine judges); --check verifies a doc that embeds it
    --check <file>   # exit 1 if the checklist block in this file has drifted from
    --json   # the gates as JSON (id, label, evidence, stage, inherited,
quox done fetch   # Self-fetch the DoneEngine bundle, no human in the loop (quox#456 follow-on)
    --dest <path>   # install destination (default: $QUOX_DONEENGINE_HOME, else
    --force   # refetch and reinstall even if the current install already looks
quox done history [pack]   # Movement between snapshots, regressions listed first
    --json   # snapshots, regressions and gains as JSON
quox done packs   # List available rule packs
    --json   # the packs as JSON (id, version, name, subjects)
```

### quox engagement

- QUOX-SECURITY: engagements + scope targets, live capability scanners (run via scan/scan-async; see "engagement tools" for the list), and findings (report/verify/regrade/resolve)

```
quox engagement schedule create <engagementId> <target> <tool>   # Create a recurring schedule (tool: bare capability name, e.g.
    --interval <seconds>   # interval cadence in seconds (minimum 300)
    --cron <expr>   # cron cadence, a 5-field UTC expression e.g. "0 3 * * 3"
quox engagement schedule delete <scheduleId>   # Delete a schedule
quox engagement schedule disable <scheduleId>   # Disable a schedule (stops firing; existing history kept)
quox engagement schedule enable <scheduleId>   # Re-enable a schedule
quox engagement schedule list <engagementId>   # List schedules for an engagement
quox engagement schedule show <scheduleId>   # Show a schedule, including its last diff summary
quox engagement schedule update <scheduleId>   # Edit a schedule: change its cadence (--interval or --cron), target, tool, or enabled state
    --interval <seconds>   # switch to interval cadence in seconds (minimum 300)
    --cron <expr>   # switch to cron cadence, a 5-field UTC expression e.g. "0
    --target <value>   # change the target value (must be a verified, in-scope
    --tool <name>   # change the tool (bare capability name, e.g. vuln_scan)
    --enable   # enable the schedule
    --disable   # disable the schedule
quox engagement verify <id>   # Verify the WARD witness for an engagement (recompute receipt + Ed25519 tip signature)
```

### quox approvals

- Tool approvals (held actions awaiting or past a human decision)

```
quox approvals call-me [action]   # Phone me when a high-risk approval sits unanswered: status (default), on, off, or set to change a setting only (human org admin only)
    --after <minutes>   # ring after this many minutes unanswered (1-1440)
    --quiet <HH:MM-HH:MM>   # quiet hours, no calls in this window (e.g. 22:00-08:00)
    --questions   # also ring about cards from sessions (quox ask --call)
    --no-questions   # do not ring about cards from sessions
quox approvals grants revoke <grantId>   # Revoke a standing grant now (human org admin only)
quox approvals human-proof [action]   # Human decision proof at the internal inbox resolve: status (default) or enforce-now (instance admin only)
quox approvals walkthrough   # Walk through the questions waiting for you one at a time: what it does, why, my advice, then your choice
quox approvals withdraw <id>   # Take back an approval request YOU raised (full id).
    --note <text>   # why, recorded with the withdrawal
quox approvals workflows   # List workflow approvals waiting in QuoxFlow (separate from the approval cards shows); read only
    --status <status>   # pending (default), approved, denied, expired, cancelled
    --workflow <id>   # only approvals for this workflow id
    --limit <n>   # max results (default: "50")
```

### quox inbox

- Manage inbox and approval requests

```
quox inbox delete <itemId>   # Delete an inbox item (a soft delete: it is cancelled and hidden from every list; an org admin can restore it)
    --reason <text>   # why it is being deleted (kept on the item)
quox inbox stats   # Show inbox statistics
quox inbox unread <itemId...>   # Mark inbox items unread again (undo a mark-as-read), for you only
quox inbox walkthrough   # Walk through the questions waiting for you one at a time: what it does, why, my advice, then your choice
```

### quox mind

- QuoxMind: the cognitive implants (read-only)

```
quox mind health   # Summary of QuoxMind health across all implants
quox mind implant <id>   # One implant in detail (e.g.
quox mind implants   # List the cognitive implants: purpose, status, last activity
```

### quox compliance

- Compliance: generated reports and scheduled report jobs

```
quox compliance jobs list   # List scheduled compliance report jobs (with NAME)
    --status <status>   # filter by status (active|paused|error|retired)
```

### quox trust

- Trust layer: self-audit (audit), WARD chain hash format (ward-format), the signed key set (keys)

```
quox trust audit history   # List this org's past trust audit runs
    --limit <n>   # how many runs (default 20, max 100)
    --json   # print the runs as JSON
quox trust keys build-set   # LOCAL operator tool: build and sign a key set from public key descriptors (*.json in --keys) and a root private key you supply.
    --keys <dir>   # directory of key descriptors:
    --root-priv <file>   # the ROOT private key (Ed25519 PEM). Read only to sign;
    --out <file>   # where to write the signed key set
    --issuer <id>   # issuer, e.g. quox:org/<org> (default: "quox:org/quox")
    --seq <n>   # set sequence number; must be higher than any set verifiers
    --issued-at <time>   # RFC 3339 UTC issue time (default now)
quox trust keys config set   # Instance admin: point the collector at a signed key set file (refused unless it verifies against --root now)
    --path <file>   # the key set file path INSIDE the collector
    --root <public key>   # the root public key (base64url, base64 or a PEM file)
quox trust keys config show   # Instance admin: is a key set configured on the collector, and did it verify
quox trust keys list   # Fetch the served key set (or read --file), verify its signature against --root, and list each key: id, purposes, window, status
    --root <public key>   # the root public key pinned out of band (base64url,
    --file <keyset.json>   # read a local key set file instead of the collector's
quox trust signer log   # Instance admin: read the signer's append-only sign log (every request, signed or refused: digest, purpose, caller, key id, result)
    --purpose <purpose>   # only this purpose (ward-tip, volt-bundle, report,
    --since <time>   # only lines at or after this RFC 3339 time
    --limit <n>   # how many of the newest lines (default 200, max 1000)
    --json   # print the lines as JSON
quox trust signer mode set <mode>   # Set trust.signer_mode (human instance admin).
quox trust signer mode show   # Show trust.signer_mode (local or signer) and where the value comes from
quox trust signer status   # Instance admin: signer mode, whether quox-signer answers, key ids per purpose, last sign, refusals in 24h, and its sign log checked against WARD tips
    --json   # print the status as JSON
quox trust ward-format set <version>   # Set ward.chain_hash_version (human instance admin).
quox trust ward-format show   # Show ward.chain_hash_version and where the value comes from
```

### quox ask

- Ask a human a question through the Approvals inbox: who asks, what, why, the options. Use this instead of asking in your own terminal

```
quox ask clarity   # Show how many cards each session filed and how many a person returned as unclear, with the share returned
    --session <name>   # only this session (or agent)
    --json   # print the raw tally as JSON
```

### quox run-request

- Ask the human to run ONE command in their own quox window (y in background / r here, interactive / n decline / e edit), and read back the exit code and output. Use instead of asking them to copy and p

```
quox run-request decide <id> <decision>
quox run-request pending
```

### quox away

- Away mode: say you are away until a time and which overnight lanes you sign; the morning digest shows what queued. A person only

```
quox away digest   # What queued for you while you were away, grouped decide / approve with PIN / run / FYI, newest first (read only)
    --since <time>   # ISO time to start from (default: the away window start, else
    --json   # print the server response as JSON
quox away off   # End your away window (a person only)
    --json   # print the server response as JSON
quox away on   # Record an away window (a person only; an agent login is refused).
    --until <time>   # HH:MM (the next such local time) or an ISO time, at most 48
    --lanes <list>   # lanes you sign, comma separated: l1 land, l2 additive test
    --note <text>   # a short note sessions will see
    --json   # print the server response as JSON
quox away status   # Show the away window: until when, the lanes signed, who set it, time left, and what always waits for you
    --json   # print the server response as JSON
```

### quox oculus

- OCULUS: watches your sessions and tells you what is waiting on you (status, ask, feed)

```
quox oculus ask <question...>   # Ask OCULUS about your sessions in plain words (one governed chat turn to the oculus agent)
    --conversation <id>   # continue a conversation
quox oculus feed
    --since <cursor>   # only rows newer than this cursor (from the last feed);
    --limit <n>   # rows per page, 1 to 500
    --json   # print the raw feed body
quox oculus off   # Turn the OCULUS watcher off on this host
quox oculus on [names...]   # Turn the OCULUS watcher on for this host's sessions (none named: every session); needs you to hold OCULUS
quox oculus status   # Who holds OCULUS (its attach lease) and the tools it holds
    --json   # print the raw attach status and tool list
quox oculus watch   # What OCULUS watches on THIS machine (the local watch file; turn it on or off with on/off)
    --json   # print the raw watch state
```

<!-- /coverage-ref -->

## Recipe: hand an auditor evidence (compliance reports, proven 2026-11-06)

Chat: "Generate a SOC 2 readiness report from our own audit trail for the last 30 days..." makes Quox delegate to AUDITUS, whose `compliance_generate_report` builds the report from the caller org's own AEE envelopes and stores it. Then read it and check one evidence record:

```
quox compliance reports list --format soc2      # ID, period days, score, status, sampled evidence ids, ORG
quox compliance reports show <RPT_id>           # per-control status + the 5 sampled envelope ids
quox governance ward verify --envelope <ENV_id> # WITNESSED = on the chain under a signed tip
```

Gotchas:
- Reports generated before 2026-11-06 (2fc02e1d6) are EMPTY rows (summary and period null). Never quote their score.
- `reports list` also shows org-less rows (ORG `none`, from April 2026). They are not yours. The open security finding is FND_01M6Q6D5KXEGYFWXV0EVVV7E0N. Pin by org_id when you script it.
- The server-side report does not run VOLT bundle verification, so VOLT-backed controls (SOC 2 PI1.1) read `not_measured`, which means unknown, not failed.
- It is a readiness assessment, never an audit opinion. Journey: journey-compliance-auditor-evidence (ev_mw4fnret_ac79ad).

## Gotcha: never whole-chain verify the global WARD chains (2026-11-10)

`quox governance ward verify --chain ward:meta/quox-global` (and the large `ward:org/quox/env/production`) walks the whole chain on the collector's main thread. On 2026-11-10 one such call from the scratch proof user (builder, scratch org) timed out the client at 30s and is the likely trigger of a LUCID HIGH that day: "One WARD verify call freezes the collector for minutes (any tenant can stall the platform)", owned by VULCAN. Until that is fixed, do not run a full verify of a global chain to probe or prove anything; verify a single envelope (`--envelope <ENV_id>`) or a small org/plugin chain instead. Do not pick the global chain as a proof-case fixture either.
