---
name: quoxpert-cli-platform
description: "Reference for the `quox` verbs that operate the platform itself: admin (keys,
  config, retention, logs, stats), server (self-hosted install
  status/update/rollback/doctor), update, shortcut, service health, monitoring
  and mon (Docker fleet, Wazuh, metrics), settings and feature flags, CLI
  config/profiles, backups, spend budgets, LLM routing policy and provider
  status, governed fetch and research settings, integrations (deprecated alias
  of vault), capabilities, Wazuh, QLLAMA local model servers, collector
  runtime, dev box mirrors, saved snapshots, dashboard shell recordings and
  connecting to another Quox server. Load when a task is about running, tuning or health-
  checking a Quox instance from the terminal."
argument-hint: "<task, e.g. 'which flags does X take'>"
metadata:
  quoxpert:
    source_repo: quox-dashboard (cli/)
    sources:
      - repo: quox-dashboard
        cmd: "quox <domain> --help (walked recursively by quoxpert-coverage)"
license: LicenseRef-SkillRights-Reserved-1.0
---

# Quoxpert CLI reference: Platform, server and settings

Command reference generated from the live `quox` help tree. It lists the verbs that no hand-written recipe in the other quoxpert skills teaches yet. For concepts, approval flow and gotchas load `quoxpert-cli` first.

- Usage is `quox <verb> <args>`; `<arg>` is required, `[arg]` is optional, flags are indented under their verb.
- Add `-o json` for machine output (`table`, `json`, `csv`, `quiet`).
- Writes that are destructive or sensitive are held for human approval: report "awaiting approval", never "done".
- Never pass a secret as an argument: use the verb's stdin or file option.
- Regenerate with `quoxpert-coverage --regen-refs`; verify with `quoxpert-coverage` (fails on any stale verb or flag).

<!-- coverage-ref: licence,dev,admin,server,update,shortcut,service,monitoring,mon,settings,config,backup,budget,llm,llm-policy,provider,fetch,research,integration,capabilities,wazuh,llama,collector,devbox,snapshots,terminal,connect,build -->

### quox licence

- Instance licence status, lease refresh and seat bands

```
quox licence catalogue-sign|catalog-sign
    --apply   # actually sign and publish to the website API
    --out <path>   # after --apply, save the signed catalogue (public
    --website-profile <name>   # website session profile (default: "default")
quox licence reissue <licenseId>
    --orgs <n>   # org band for every banded/added id (default 10)
    --add <ids>   # comma-separated ids to ADD as <id>@orgs=N
    --band <ids>   # comma-separated ids already present to FORCE-band
    --apply   # actually reissue (otherwise dry run, nothing
    --website-profile <name>   # website session profile (default: "default")
quox licence website-login   # Log in to the quox.ai website admin API for reissue/catalogue-sign (stores the session cookie only, 0600)
    --website-profile <name>   # website session profile (default: "default")
    --url <url>   # website base URL (default: "https://api.quox.ai")
    --username <name>   # website admin username
    --password-stdin   # read the password from stdin (one line) instead of
quox licence website-logout   # End the website admin session and delete the stored cookie
    --website-profile <name>   # website session profile (default: "default")
```

### quox admin

- Platform administration

```
quox admin agent-identity mint <agentId>   # Mint (or rotate) an agent identity; prints the raw token ONCE
    --org <orgId>   # org ULID the agent operates under
    --rotate   # revoke the live token and issue a new one
quox admin dream-orgs add <org>   # Let QuoxDream run for an org
quox admin dream-orgs remove <org>   # Stop QuoxDream running for an org
quox admin dream-orgs show   # Show the orgs QuoxDream runs for
quox admin egress cidrs   # Show the instance infrastructure networks (PROXMOX_ORG_INFRA_CIDRS), read-only
quox admin egress exceptions add <orgId> <hostPort>   # Let one organisation reach exactly one host:port inside the instance infrastructure networks (asks for your step-up PIN; audited)
    --reason <text>   # why this organisation may reach this host:port (recorded in
quox admin egress exceptions list   # List every exception: org, host:port, source (env or setting), who added it, when and why
quox admin egress exceptions remove <orgId> <hostPort>   # Take away a stored exception (asks for your step-up PIN; audited).
quox admin email setup   # Configure instance SMTP (password encrypted at rest; omit --pass to keep the stored one)
    --host <host>   # SMTP host
    --port <port>   # SMTP port (default: "587")
    --user <user>   # SMTP username
    --pass <pass>   # SMTP password
    --from <from>   # From address, e.g. "QuoxCORE <noreply@acme.com>"
    --secure   # Use TLS (direct TLS for 465, STARTTLS otherwise) (default:
    --no-secure   # Disable TLS
quox admin email status   # Show email delivery status (configured, from, last test)
quox admin email test   # Send a test email and report the honest outcome
    --to <address>   # Recipient (defaults to your account email)
quox admin enforcement break-glass <flag>   # Open a bounded break-glass window so a gate may stay off in production
    --reason <reason>   # why this gate has to be off (recorded against your account)
    --hours <hours>   # window length in hours, 72 maximum (default: "4")
quox admin enforcement clear <flag>   # Close a break-glass window early
quox admin enforcement list   # Show every enforcement flag: what the environment asks for and what is actually enforced
quox admin key create   # Create an API key
    --name <name>   # key name
    --role <role>   # key role (default: "viewer")
    --expires <date>   # expiry date (ISO)
quox admin key delete <keyId>   # Delete an API key
quox admin key list   # List API keys
quox admin key test <keyId>   # Test an API key
quox admin orgs delete <orgId>   # Delete an organization (instance admin; asks y/N then your step-up PIN; audited)
    --reason <text>   # why this org is deleted (recorded in the audit log)
    --yes   # skip the y/N (the step-up PIN is still asked)
quox admin retention cleanup   # Run retention cleanup
    --dry-run   # preview without deleting
quox admin retention config   # View retention config
quox admin retention stats   # View retention statistics
quox admin scratch-orgs disable   # Turn off "Fixture data for test orgs" for this instance: every fixture connection and sync is refused again (human instance admin; audited)
quox admin scratch-orgs enable   # Turn on "Fixture data for test orgs" for this instance: orgs marked scratch may use seeded fake mail and calendar data; other orgs are never affected (human ins
quox admin scratch-orgs list   # List the orgs marked scratch (human instance admin)
quox admin scratch-orgs mark <orgId>   # Mark an org scratch so fixture providers load for that org only (human instance admin; audited)
    --note <text>   # why this org is scratch (stored with the mark, 200 characters
quox admin scratch-orgs unmark <orgId>   # Remove the scratch mark from an org, so fixture providers no longer load for it (human instance admin; audited)
quox admin users verify-email <email>   # Mark a user email verified (instance admin; asks for your step-up PIN; audited)
    --reason <text>   # why this address is verified without a mailbox (recorded in
    --user-id <id>   # refuse unless the email belongs to this user id
quox admin webterm kill <id>   # End one browser terminal session
quox admin webterm sessions   # List browser terminal sessions: who, which app, age and idle time
quox admin webterm ssh-host-add <hostId>
    --key <line>   # the host's OpenSSH public host key line ("<type> <base64>"),
quox admin webterm ssh-host-remove <hostId>
quox admin webterm ssh-hosts   # List this org's web terminal SSH hosts and their pinned host keys
```

### quox server

- Your self-hosted Quox install: status, update, rollback, uninstall, doctor, diag

```
quox server config app-url [url]   # Show or set the public app URL (used in sign-in links and emails).
    --clear   # remove the stored value
quox server diag   # Write a redacted support bundle locally (never uploaded)
    --dir <path>   # the install directory (default: the one Getting started
    --out <dir>   # where to write it (default: the current directory)
quox server doctor   # The quox doctor checks plus server-side checks (read-only)
    --dir <path>   # the install directory (default: the one Getting started
quox server go <name>   # Open a Quox window on a registered dev server (ssh via your own config and the Bastion jump host, then quox in its workdir)
    --dry-run   # print what would run and run nothing
quox server list   # The registered dev servers: purpose, project, reachable, and which one this is (read-only)
quox server mark <name>   # Record what a dev server is for (org registry on the Quox server, additive): purpose, project, repo, workdir, ci
    --purpose <text>   # what this server is for, e.g. "main dev"
    --project <text>
    --repo <text>
    --workdir <path>   # where go starts quox on that server
    --ci <text>   # CI or auto-deploy note or URL
    --user <user>   # ssh user (default control)
    --jump <host>   # ssh ProxyJump alias (default: the registry
    --last-deploy <text>   # last deploy note (shown only if any server has one)
quox server remove <name>   # Delete a dev server from the org registry on the Quox server (asks first; --yes without a terminal)
    --yes   # skip the confirmation (required without a terminal)
quox server roles list   # Show each role, its URL, and whether it comes from the registry or the environment (read-only)
quox server roles set <role> <url>
    --test   # probe <url> for health and version before storing it; abort if it
quox server roles unset <role>
quox server rollback   # Restore the previous snapshot and version (database, config, code)
    --dir <path>   # the install directory (default: the one Getting started
    --dry-run   # print the plan and run nothing
    --snapshot <dir>   # a specific snapshot (default: the latest)
    --list   # list the snapshots and exit
    --yes   # skip the confirmation
quox server uninstall   # Remove this install (lists everything first; keeps backups unless --purge)
    --dir <path>   # the install directory (default: the one Getting started
    --dry-run   # list what would be removed and run nothing
    --purge   # also delete every backup
    --no-backup   # skip the final snapshot
    --yes   # non-interactive: confirm step one (needs --confirm too)
    --confirm <path>   # non-interactive: confirm step two by naming the install
quox server update   # Update to the latest release: backup first, then fetch, build, migrate, health; rolls back on failure
    --dir <path>   # the install directory (default: the one Getting started
    --dry-run   # print the plan and run nothing
    --to <version>   # a specific release (default: the latest quoxcore tag)
    --force   # proceed despite local changes or low disk, or re-apply the
    --restart   # abandon a stopped update to a different version and start this
    --no-rollback   # on failure, stop where it failed instead of rolling back
    --yes   # skip the confirmation
```

### quox update

- Update quox to the latest version (npm, git checkout, or this box's shared CLI); also quox --update

```
quox update   # Update quox to the latest version (npm, git checkout, or this box's shared CLI); also quox --update
    --check   # show what an update would do and change nothing
    --yes   # update without asking (needed in a non-interactive shell)
```

### quox shortcut

- A short command for quox, like q (add / remove); refuses if the name already runs something else, never uses sudo

```
quox shortcut add   # Make a "q" command that runs quox: a symlink in a directory you own that is on PATH.
    --name <name>   # the short command name (default: "q")
    --yes   # create without asking (needed in a non-interactive shell)
quox shortcut remove   # Remove the short command, only if it is a link to this quox (anything else named q is left alone)
    --name <name>   # the short command name (default: "q")
```

### quox service

- Check service health and status

```
quox service health [name]   # Check health of all QuoxCORE services
```

### quox monitoring

- Platform health and governance s

```
quox monitoring incidents assign <id> <agent>
quox monitoring incidents claim <id>
quox monitoring incidents get <id>
quox monitoring incidents resolve-bulk
    --corr-prefix <prefix>
    --title-contains <text>
    --witnessed-before <iso>
    --status <status>   # resolved|closed|false_positive
    --resolution <text>   # why they are closing (max 500 chars)
    --max <n>   # resolve at most this many in one run (default and
    --apply   # really change them (without it this is a dry run
quox monitoring incidents status <id> <status>
    --resolution <text>   # what was done or why it is closing (required for
quox monitoring incidents suggest <id>
```

### quox mon

- Monitoring: Docker fleet, Wazuh security, AGH-chain leaderboard, metrics

```
quox mon agh-chain agent <agentId>   # Show honesty metrics for a single agent
    --window <window>   # 24h|7d|30d (default: "24h")
quox mon agh-chain events <agentId>   # Show drill-through events for a guard kind
    --window <window>   # 24h|7d|30d (default: "24h")
    --guard <kind>   # guard kind (default: "claims_stripped")
quox mon config get   # Show configured monitoring service URLs
quox mon config grafana   # Show the configured Grafana base URL
quox mon docker action <id> <action>   # Start/stop/restart a container (destructive)
    --host <hostId>   # host the container lives on
    --force   # skip confirmation
quox mon docker container <id>   # Show container detail (stats + recent logs)
    --host <hostId>   # host the container lives on
quox mon docker df   # Show Docker disk usage on a host
    --host <hostId>   # host to query
quox mon docker inspect <id>   # Show container state and health (failing probe command and last results)
    --host <hostId>   # host the container lives on
quox mon docker logs <id>   # Show container logs
    --host <hostId>   # host the container lives on
    --tail <n>   # number of lines (default: "100")
quox mon docker stacks   # List Docker Compose stacks
    --host <hostId>   # filter to a single host
quox mon docker stats <id>   # Show container resource stats
    --host <hostId>   # host the container lives on
quox mon metrics   # Show Prometheus scrape metrics (collector fleet gauges)
    --raw   # print the raw Prometheus exposition text
quox mon silences   # List Alertmanager silences for your organisation (active only unless --all; read-only)
    --all   # include expired and pending silences
quox mon wazuh active-response   # Run a Wazuh active response (governed wazuh_active_response, held for human approval; same as )
    --command <command>   # firewall-block|host-isolate|restart-wazuh-agent
    --agents <ids>   # comma-separated Wazuh agent IDs
    --reason <text>   # justification (min 10 characters)
    --args <args>   # comma-separated command arguments
    --force   # skip confirmation
quox mon wazuh agents get <id|name>   # One agent by id or name (reads the wazuh_agent_get tool)
quox mon wazuh alerts   # Recent alerts, newest first
    --q <text>   # free text matched in rule description, agent name or rule
    --level <n>   # only rule level N and above (12+ is high severity)
    --since <window>   # only alerts newer than this: 30m, 24h, 7d or an ISO date
    --agent <id|name>   # only this agent
    --rule <id|text>   # rule id, or text in the rule description
    --mitre <id>   # MITRE technique id, e.g. T1110
    --limit <n>   # max alerts shown (default 50, capped at 500)
quox mon wazuh coverage   # Which fleet hosts Wazuh does not cover: missing agents, disconnected agents, no vulnerability inventory
quox mon wazuh deploy-agent   # Install the Wazuh agent on one host (governed wazuh_deploy_agent, held for human approval; same as )
    --hostname <hostname>   # target hostname
    --host-ip <ip>   # target host IP
    --wazuh-server <ip>   # not accepted: the governed path uses the org's
    --bastion-host <ip>   # not accepted: the governed path uses the org's
    --ssh-user <user>   # SSH user (default: "control")
    --ssh-port <n>   # SSH port (default: "22")
    --force   # skip confirmation
quox mon wazuh deploy-bulk   # Install the Wazuh agent on several hosts: one governed wazuh_deploy_agent call and one approval per host (same as )
    --hosts <json>   # JSON array of {hostname, ip[, sshUser, sshPort]} objects
    --wazuh-server <ip>   # not accepted: the governed path uses the org's configured
    --bastion-host <ip>   # not accepted: the governed path uses the org's configured
    --force   # skip confirmation
quox mon wazuh deploy-history   # Wazuh agent deploy results
    --mode <mode>   # latest|all (default: "latest")
    --limit <n>   # max rows (mode=all) (default: "200")
    --host <name>   # only this host's deploys (exact hostname)
quox mon wazuh fim   # File integrity (syscheck): recently changed files (reads the wazuh_fim tool)
    --agent <id|name>   # one agent (default: every active agent)
    --file <path>   # only this file path
    --search <text>   # text to search for
    --limit <n>   # files per agent (default 20)
quox mon wazuh rootcheck   # Rootcheck findings (reads the wazuh_rootcheck tool)
    --agent <id|name>   # one agent (default: every active agent)
    --limit <n>   # max findings per agent
quox mon wazuh sca   # Security configuration assessment: policies with pass/fail; --policy lists its failed checks (reads the wazuh_sca tool)
    --agent <id|name>   # one agent (default: every active agent)
    --policy <id>   # one policy's failed checks
    --limit <n>   # max rows per agent
quox mon wazuh status   # Manager health (daemons) and agent counts by state
quox mon wazuh triage   # Alerts grouped by rule: count, top hosts, MITRE, highest level first
    --since <window>   # window: 30m, 24h, 7d (default 24h)
    --level <n>   # only rule level N and above (default 7; 12+ is high
    --limit <n>   # max rule groups (default 20, capped at 100)
quox mon wazuh vulns   # Vulnerabilities on monitored hosts, highest score first; kernel images say running or installed, not running
    --severity <s>   # Critical|High|Medium|Low
    --agent <id|name>   # only this agent
    --limit <n>   # max rows (default 50, capped at 1000; with --priority
    --priority   # rank by real exploit risk: CISA KEV, then EPSS, then CVSS,
    --kev-only   # with --priority: only CVEs in the CISA KEV catalogue
```

### quox settings

- View and change org platform settings (feature flags)

```
quox settings history   # Show the platform settings change history (admin)
    --key <key>   # filter to one setting
    --limit <n>   # max rows (default: "50")
quox settings list   # List effective platform settings for the active org
quox settings capabilities   # List every platform capability for the active org, operator entries included
    --operator   # only operator (instance) entries
    --user   # only org-settable entries
```

### quox config

- Manage CLI configuration and profiles

```
quox config get [key]   # Get a config value
quox config profile list   # List all profiles
    --no-share   # do not share the summary with your Quox (chat then cannot answer
quox config profile remove <name>   # Remove a profile
```

### quox backup

- Manage backups

```
quox backup delete <backupId>   # Delete a backup
quox backup get <backupId>   # Get backup details
quox backup server create   # Dispatch a server-wide backup on the configured runner host
    --mode <mode>   # backup mode: full, quick (default: "full")
quox backup server download <archiveId>   # Download a server-wide archive to a local file
    --out <path>   # output file (default ./<archiveId>.tar.gz)
quox backup server list   # Archives the runner host has registered
quox backup server restore <archiveId>   # Restore the whole box from a server-wide archive (DRY RUN unless --execute)
    --execute   # perform a REAL restore (destroys current data), not a dry run
    --stores <list>   # comma-separated store names to restore (default: all in the
quox backup server restore-status   # Live restore-engine state on the runner host, plus recent restore receipts
quox backup server status   # Runner readiness and live state, plus the latest durable receipts
```

### quox budget

- Manage quoxflow spend/usage budgets (org, objective, execution, iteration scope)

```
quox budget create   # Create a budget
    --scope <kind>   # scope kind (org|objective|execution|iteration)
    --scope-id <id>   # scope id (e.g. org id, objective id, execution id,
    --period-start <iso>   # period start (ISO timestamp)
    --period-end <iso>   # period end (ISO timestamp)
    --max-tokens <n>   # max total tokens (in + out)
    --max-cost-usd-micro <n>   # max cost in micro-USD (1 USD = 1,000,000)
    --max-tool-calls <n>   # max tool calls
    --max-duration-ms <n>   # max wall-clock duration (ms)
    --max-iterations <n>   # max iterations
    --no-hard-stop   # do not hard-stop execution when exceeded (default:
quox budget delete <id>   # Delete a budget
    --force   # skip confirmation
quox budget get <id>   # Show budget details
quox budget list   # List budgets for the active org
    --scope <kind>   # filter by scope kind (org|objective|execution|iteration)
    --scope-id <id>   # filter by scope id
quox budget update <id>   # Update a budget
    --period-start <iso>   # new period start (ISO timestamp)
    --period-end <iso>   # new period end (ISO timestamp)
    --max-tokens <n>   # new max total tokens
    --max-cost-usd-micro <n>   # new max cost in micro-USD
    --max-tool-calls <n>   # new max tool calls
    --max-duration-ms <n>   # new max wall-clock duration (ms)
    --max-iterations <n>   # new max iterations
    --hard-stop <bool>   # set hard_stop (true|false)
quox budget usage <id>   # Show rolled-up usage + daily breakdown for a budget
    --since <iso>   # filter usage since this ISO timestamp
    --until <iso>   # filter usage until this ISO timestamp
```

### quox llm

- LLM provider status and failover

```
quox llm status   # Show LLM provider status, degraded state, and the failover target
```

### quox llm-policy

- View, set, and dry-run-validate the org LLM routing policy

```
quox llm-policy get   # Show the effective LLM routing policy for the active org
quox llm-policy set   # Save a new LLM routing policy for the active org (requires ORG_MANAGE_SETTINGS)
    --file <path>   # path to a JSON file containing the policy object
    --policy <json>   # inline JSON policy object
quox llm-policy test   # Dry-run validate a policy without saving it
    --file <path>   # path to a JSON file containing the policy object
    --policy <json>   # inline JSON policy object
```

### quox provider

- Connect the AI providers your org uses (the same as /connect in the Quox terminal)

```
quox provider install <tool>   # Install Claude Code or Codex on this Quox server from npm (the vendor's own package), so Claude sign-in and Codex work.
    --yes   # install without the y/N question (a script; an agent still gets an
quox provider login <kind>   # Sign this Quox server in to Claude (its own Claude Code sign-in, used by chat on the Claude subscription): prints a link, you sign in, paste the code.
    --finish <login-id>   # finish a sign-in started without a terminal: the code is
quox provider logout <kind>   # Sign this Quox server out of Claude (chat on the Claude subscription stops for everyone here until someone signs in again).
    --yes   # sign out without the y/N question (a script)
quox provider status <kind>   # Is this Quox server signed in to Claude: which account, plan, token renewal, and limited until when.
```

### quox fetch

- Governed agent fetch: which URLs your agents may GET

```
quox fetch allow add <url-prefix>   # Allow agents to GET URLs under a prefix, e.g.
    --note <text>   # why it is allowed, shown alongside it later
quox fetch allow list   # Show the allowed URL prefixes for this org
quox fetch allow remove <url-prefix>   # Stop allowing a URL prefix
```

### quox research

- Governed web research settings

```
quox research domains add <domain>   # Add a domain (or host/path-prefix; a leading = means exact host only) to the org list (human org admin)
quox research domains list   # Show the effective trusted research list and where it comes from
quox research domains remove <domain>   # Remove a domain from the org list (human org admin)
```

### quox integration

- DEPRECATED: alias of — kept for existing scripts

```
quox integration create   # DEPRECATED — alias of
    --type <type>   # integration type (skip prompt)
    --label <label>   # display label (skip prompt)
    --set-default   # set as default for this type
    --no-test   # skip connection test after creation
    --credentials-file <path>   # JSON object of {field: value} for the credential
    --credentials-stdin   # read that same JSON object from stdin (never
    --metadata <json>   # JSON object of non-secret metadata tags
    --repos <patterns>   # repositories this credential covers:
    --no-input   # never prompt; fail with a clear error if a required
quox integration delete <integrationId>   # DEPRECATED — alias of
    --force   # skip confirmation
quox integration get <integrationId>   # DEPRECATED — alias of
quox integration list   # DEPRECATED — alias of
    --type <type>   # filter by integration type
    --status <status>   # filter by test status (success|failed|untested)
quox integration test <integrationId>   # DEPRECATED — alias of
quox integration update <integrationId>   # DEPRECATED — alias of
    --label <label>   # new label
    --description <desc>   # new description
```

### quox capabilities

- What this Quox can do for your org: ready, needs setup, not available, planned

```
quox capabilities [name]   # What this Quox can do for your org: ready, needs setup, not available, planned
```

### quox wazuh

- Wazuh security monitoring. Bare runs status. Verbs: status, agents, alerts, s, hooks, triage, coverage, vulns, vuln-exceptions, fim, sca, rootcheck, report, deploy-history, deploy, deploy-bulk, remove

```
quox wazuh active-response <agentId...>   # Run an active response on one or more agents (held for human approval)
    --command <cmd>   # firewall-block|host-isolate|restart-wazuh-agent
    --reason <text>   # why, at least 10 characters (shown to the approver)
    --args <list>   # comma-separated command arguments
quox wazuh agents get <id|name>   # One agent by id or name (reads the wazuh_agent_get tool)
quox wazuh alerts   # Recent alerts, newest first
    --q <text>   # free text matched in rule description, agent name or rule
    --level <n>   # only rule level N and above (12+ is high severity)
    --since <window>   # only alerts newer than this: 30m, 24h, 7d or an ISO date
    --agent <id|name>   # only this agent
    --rule <id|text>   # rule id, or text in the rule description
    --mitre <id>   # MITRE technique id, e.g. T1110
    --limit <n>   # max alerts shown (default 50, capped at 500)
quox wazuh connect   # Connect this organisation to its Wazuh: stores the API (and optional indexer) credential in the vault, then runs status.
    --from-instance-env   # import the collector's own WAZUH_* environment into
    --url <url>   # Wazuh manager API URL, e.g. https://wazuh-host:55000
    --user <user>   # Wazuh API username, e.g. wazuh-wui
    --indexer-url <url>   # Wazuh indexer URL, e.g. https://wazuh-host:9200
    --indexer-user <user>   # Wazuh indexer username (a password is then prompted)
    --transport <mode>   # indexer transport: auto|direct|host (default:
    --indexer-ca <file>   # PEM CA certificate file for a self-signed indexer;
    --password-stdin   # read the Wazuh API password from stdin (line 1)
    --indexer-password-stdin   # read the indexer password from stdin (the next line
quox wazuh coverage   # Which fleet hosts Wazuh does not cover: missing agents, disconnected agents, no vulnerability inventory
quox wazuh deploy <host>   # Install the Wazuh agent on a host (held for human approval)
    --ip <ip>   # host address
    --ssh-user <user>   # SSH user
    --ssh-port <n>   # SSH port
quox wazuh deploy-bulk <hosts...>   # Install the Wazuh agent on several hosts: one governed call and one approval per host
    --ssh-user <user>   # SSH user
    --ssh-port <n>   # SSH port
quox wazuh deploy-history   # Wazuh agent deploy results
    --mode <mode>   # latest|all (default: "latest")
    --limit <n>   # max rows (mode=all) (default: "200")
    --host <name>   # only this host's deploys (exact hostname)
quox wazuh fim   # File integrity (syscheck): recently changed files (reads the wazuh_fim tool)
    --agent <id|name>   # one agent (default: every active agent)
    --file <path>   # only this file path
    --search <text>   # text to search for
    --limit <n>   # files per agent (default 20)
quox wazuh hooks create   # Create a Wazuh alert hook; the secret is shown ONCE (org admin)
    --label <text>   # a name for this hook (for example the manager name)
quox wazuh hooks delete <hookId>   # Delete a Wazuh alert hook; posts to it are refused from then on (org admin)
quox wazuh hooks install   # Wire the Wazuh manager to Quox alert intake: hook, custom-quox integration, ossec.conf (backed up), restart (held for human approval; the secret is never shown)
    --collector-url <url>   # base URL the Wazuh manager reaches Quox on,
    --level <n>   # lowest Wazuh rule level sent (3-15) (default: "7")
    --allow-http   # allow plain http to a private LAN IP (the hook secret
    --label <label>   # hook label; an existing hook with this label is
quox wazuh hooks list   # This org's Wazuh alert hooks (never shows secrets)
quox wazuh hooks rotate <hookId>   # Issue a new secret for a hook, shown ONCE; the old secret stops working at once (org admin)
quox wazuh incidents close <id>
    --reason <text>   # what you found, for the record
quox wazuh incidents diagnose <id>
quox wazuh incidents escalate <id>
    --engagement <idOrName>   # an existing engagement of this org (id or exact name)
quox wazuh incidents show <id>
quox wazuh indexer install-credential   # Place the indexer read credential on the Wazuh host (held for human approval)
quox wazuh remove <agentId>   # Remove an agent from the Wazuh manager (held for human approval)
quox wazuh report generate   # Build, sign and store a posture report (manager, coverage, CVE priority, 24h alert triage; SCA with --agent)
    --agent <id|name>   # scope the vulnerabilities (and add SCA) to one agent
    --out <file>   # also write the signed bundle here for offline verification
quox wazuh report list   # This org's stored posture reports
quox wazuh report show <id>   # One stored posture report
    --out <file>   # write the signed bundle here for offline verification
quox wazuh report verify <id|file>   # Recompute the report hash and check the signature (id: via the collector, pinned WARD key; file: fully offline)
    --public-key <pem|base64|file>   # offline: pin this Ed25519 WARD public key
    --keyset <file>   # offline: a signed key set (quox-keyset JSON);
    --root <public key>   # offline: the key set root public key, pinned
quox wazuh rootcheck   # Rootcheck findings (reads the wazuh_rootcheck tool)
    --agent <id|name>   # one agent (default: every active agent)
    --limit <n>   # max findings per agent
quox wazuh sca   # Security configuration assessment: policies with pass/fail; --policy lists its failed checks (reads the wazuh_sca tool)
    --agent <id|name>   # one agent (default: every active agent)
    --policy <id>   # one policy's failed checks
    --limit <n>   # max rows per agent
quox wazuh status   # Manager health (daemons) and agent counts by state
quox wazuh triage   # Alerts grouped by rule: count, top hosts, MITRE, highest level first
    --since <window>   # window: 30m, 24h, 7d (default 24h)
    --level <n>   # only rule level N and above (default 7; 12+ is high
    --limit <n>   # max rule groups (default 20, capped at 100)
quox wazuh vuln-exceptions add <cve>   # Record one CVE on one exact package version as a false positive for N days (max 90); needs the step-up PIN
    --package <name>   # the exact package name Wazuh reports, e.g.
    --package-version <exact>   # the exact package version Wazuh reports, e.g.
    --reason <text>   # why this is a false positive (at least 20
    --days <n>   # how long it lasts (default 30, the server caps it
quox wazuh vuln-exceptions list   # This org's Wazuh vulnerability exceptions (active; --all adds revoked and expired)
    --all   # include revoked and expired exceptions
quox wazuh vuln-exceptions revoke <id>   # Revoke a Wazuh vulnerability exception (matching alerts raise again); needs the step-up PIN
quox wazuh vulns   # Vulnerabilities on monitored hosts, highest score first; kernel images say running or installed, not running
    --severity <s>   # Critical|High|Medium|Low
    --agent <id|name>   # only this agent
    --limit <n>   # max rows (default 50, capped at 1000; with --priority
    --priority   # rank by real exploit risk: CISA KEV, then EPSS, then CVSS,
    --kev-only   # with --priority: only CVEs in the CISA KEV catalogue
```

### quox llama

- QLLAMA: your local model servers (Ollama, LM Studio, vLLM): hosts, status, installed and loaded models, fit check; loading, pinning, pulling and deleting models need an approval

```
quox llama bench <model>   # Benchmark a model on a host with a fixed workload and keep the result as evidence (approval-gated, after the same fit and allowed-model check as warm; one bench
    --host <id>   # the host (an id from quox llama hosts)
    --workload <name>   # generate (default: 3 runs of one code-writing prompt,
quox llama benches show <id>   # One kept bench: each run, the medians, the host telemetry at start and end, and who approved it (read-only)
quox llama fit <model>   # Would this model fit on the host and is it allowed? Bytes needed and free, what Ollama would unload, and the org model policy (read-only)
    --host <id>   # the host (an id from quox llama hosts)
quox llama history   # Recorded local inference calls, newest first: time, agent, model, host, tokens, latency, decode tok/s and outcome (read-only)
    --agent <id>   # only calls made by this agent
    --model <name>   # only calls to this model
    --host <id>   # only calls to this host (an id from quox llama hosts)
    --kind <kind>   # only chat or only embed calls
    --since <when>   # only calls since: 30m, 1h, 24h, 7d or an ISO time
    --limit <n>   # how many calls (default 50, at most 500)
quox llama hosts   # List this org's local inference hosts: id, name, engine and address (no probe)
quox llama hw   # Hardware telemetry pushed by qllama from each host: age, watts, temperature, fans, memory pressure, decode tok/s, busy slots (24 h history with --json)
    --host <id>   # only this host (an id from quox llama hosts)
quox llama models   # Installed models on each host: size, parameters, quantization and when it changed
    --host <id>   # only this host (an id from quox llama hosts)
quox llama pin <model>   # Keep a model loaded on a host until unpinned (keep_alive -1; approval-gated, after a fit and policy check)
    --host <id>   # the host (an id from quox llama hosts)
quox llama ps   # Models loaded in memory right now on each host: VRAM, context and keep-alive left
    --host <id>   # only this host (an id from quox llama hosts)
quox llama pull <model>   # Download a model onto a host from the Ollama registry (approval-gated; checked against the org allowlist and cloud-model setting)
    --host <id>   # the host (an id from quox llama hosts)
quox llama rm <model>   # Delete a model from a host disk (approval-gated; cannot be undone)
    --host <id>   # the host (an id from quox llama hosts)
quox llama status   # Measure each host now: reachable, Ollama version, loaded models (VRAM, context, keep-alive) and installed count
    --host <id>   # only this host (an id from quox llama hosts)
    --row   # print ONE status-row line (the busiest host: model, slots, watts,
quox llama token claim <approval-id>   # Collect an approved push token ONCE (only the person who asked, within an hour of approval)
quox llama token create <host-id>   # Ask for a push token for one host (approval-gated); after approval collect it once with quox llama token claim <approval-id>
    --label <text>   # a short name for this token
quox llama token list   # This org's push tokens: id, host, state and last use (no secret)
    --host <id>   # only tokens for this host
quox llama token revoke <token-id>   # Revoke a push token (approval-gated); its host can no longer push with it
quox llama top   # Local inference calls summed per model, agent or host since a time: calls, errors, tokens, p50/p95 latency, decode tok/s (read-only)
    --since <when>   # window start: 1h, 24h, 7d or an ISO time (default 24h)
    --by <group>   # model, agent or host (default model)
quox llama unload <model>   # Unload a model from memory on a host now; it stays installed (approval-gated)
    --host <id>   # the host (an id from quox llama hosts)
quox llama unpin <model>   # Put a pinned model back on the host default keep-alive (approval-gated)
    --host <id>   # the host (an id from quox llama hosts)
quox llama warm <model>   # Load an installed model into memory on a host (approval-gated, after a fit and policy check)
    --host <id>   # the host (an id from quox llama hosts)
    --keep-alive <duration>   # how long it stays loaded after its last use, e.g. 30m
quox llama watch   # A host's pushed hardware readings over the last N minutes (default 60, at most 1440): min, avg, max, last and trend (rising, falling, steady) for power, tempera
    --host <id>   # only this host (an id from quox llama hosts)
    --minutes <n>   # how far back to look (default 60, at most 1440)
quox llama why   # Why is this local model server slow? A verdict and findings from measured numbers only (memory, battery, heat, slots, reloads, model size), each with its number
    --host <id>   # the host (an id from quox llama hosts; default: the first host)
quox llama queue   # Admission queues of your local Ollama hosts: slots in use of total, waiting per lane (interactive, agent, background), oldest wait, timeouts and rejections (rea
    --host <id>   # only this host (an id from quox llama hosts)
```

### quox collector

- Collector runtime: boot state, loop lag and blocks (status), background jobs (jobs), conversation read model (read-model)

```
quox collector jobs   # Running job, last N job runs with duration and outcome, failing, backing-off and retired jobs
    --limit <n>   # how many recent runs (default 50, max 200)
    --json   # print the runtime read as JSON
quox collector read-model parity run   # Run one read model parity pass now (instance operator only)
    --json   # print the answer as JSON
quox collector read-model set <mode>   # Set the conversation read model mode off|shadow|on (instance operator only; witnessed)
    --json   # print the answer as JSON
quox collector read-model triggers off   # Break-glass: drop the read model delta triggers (instance operator only; witnessed).
    --json   # print the answer as JSON
quox collector read-model triggers on   # Recreate the read model delta triggers from migration 084 and rebuild every org (instance operator only; witnessed)
    --json   # print the answer as JSON
quox collector status   # Boot state, loop lag p50/p99/max, blocks over 1 s, in-flight and parked requests, time to serving, catch-up
    --json   # print the runtime read as JSON
quox collector read-model corr <corr>   # One conversation (corr) in the read model against its envelopes: summary row, pending delta, dirty row, recomputed count (read)
    --org <id>   # instance operator only: the organisation that owns the corr (an
    --json   # print the answer as JSON
```

### quox devbox

- Dev box mirrors ( of the instance operator org only): the RepoBrain query feed, Metron and Precompacticus usage, session-mail inboxes

```
quox devbox mail   # Session-mail inboxes: unread (open threads) per inbox and the latest message headers
    --latest <n>   # headers per inbox (1 to 20, default 5)
quox devbox repobrain-feed   # Recent RepoBrain queries this box served: time, target, query, hits, cache, ms, errors (newest first)
    --since <iso>   # only queries after this ISO time
    --limit <n>   # how many (1 to 200, default 50)
quox devbox usage   # Metron 5h block usage and whether subagents are blocked, plus Precompacticus context pressure per session
```

### quox snapshots

- Your last quox doctor and quox config profile list results, as saved by your own runs, with their age (read only)

```
quox snapshots doctor   # Is my quox setup healthy: your last quox doctor result (each check pass/warn/fail with a reason) and how old it is.
quox snapshots profiles   # Which CLI profiles do I have: names, org names and signed in or not, from your last quox config profile list, and how old it is.
```

### quox terminal

- Dashboard shell sessions: their recordings (output only, redacted, kept 30 days)

```
quox terminal recording <id>   # Fetch one shell session recording (asciicast v2) to stdout, or to a file with --out
    --out <file>   # write the cast to this file (created readable by you only)
quox terminal recordings
```

### quox connect

- Connect to a Quox server on another machine: probe it, trust its certificate for one profile, sign in

```
quox connect <url>   # Connect to a Quox server on another machine: probe it, trust its certificate for one profile, sign in
    --profile <name>   # profile to create or update (default: named from the
    --trust-cert   # trust the server's own certificate for this profile
    --fingerprint <sha256>   # trust the server's own certificate only if its SHA256
    --email <email>   # sign in with this email without a prompt (use with
    --password-stdin   # read the password from stdin, one line (never an
```

### quox build

- QuoxBuild: dispatch and inspect governed builds on dev servers

```
quox build queue   # Live local build queue: what is building now, for how long, and what is queued
    --json   # print the raw JSON
```

<!-- /coverage-ref -->

## Extensions

Optional npm packages that add a surface to quoxon (e.g. the quoxdeck MIDI deck). Core ships none.

```
quox ext list                  # extensions listed in ~/.quox/extensions.json
npm i -g <pkg> && quox ext add <pkg>   # install, then list it
quox ext remove <pkg>
/ext list|on|off <name>        # inside quoxon; /ext list shows where each was found
QUOX_EXT_<NAME>_MODULE=/path/to/module.mjs   # dev override (name upper-cased, non-alphanumerics to _)
```

- Contract and state/emit shapes: `cli/lib/quoxon/EXTENSIONS.md` in quox-dashboard.
- Gotcha: npm `quoxcli` 0.3.1 predates extensions and has no host. Use the stable CLI from the dev server until quoxcli >= 0.4.0 is published.
- Chat cannot drive extensions (local to the user's terminal, by design).
