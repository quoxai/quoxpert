---
name: quoxpert-cli-fleet
description: "Reference for the `quox` verbs that show and coordinate live work: fleet hosts (enrol, ping, hardware, GPU), dev slots
  and their rooms, governed tmux sessions, who is active, presence, real-time
  watch dashboards, peek by id, LUCID and awareness ledgers, HYPERION VM
  activity, Proxmox VM tools, RouterOS read-only views, status-bar rows, side
  questions (aside), the dashboard opener and Telegram bridge verbs. Load when a
  task is \"who is doing what\", \"what changed\", \"post into a slot\", \"show
  the VMs\", \"add a status row\"."
argument-hint: "<task, e.g. 'which flags does X take'>"
metadata:
  quoxpert:
    source_repo: quox-dashboard (cli/)
    sources:
      - repo: quox-dashboard
        cmd: "quox <domain> --help (walked recursively by quoxpert-coverage)"
license: LicenseRef-SkillRights-Reserved-1.0
---

# Quoxpert CLI reference: Fleet, sessions and situational awareness

Command reference generated from the live `quox` help tree. It lists the verbs that no hand-written recipe in the other quoxpert skills teaches yet. For concepts, approval flow and gotchas load `quoxpert-cli` first.

- Usage is `quox <verb> <args>`; `<arg>` is required, `[arg]` is optional, flags are indented under their verb.
- Add `-o json` for machine output (`table`, `json`, `csv`, `quiet`).
- Writes that are destructive or sensitive are held for human approval: report "awaiting approval", never "done".
- Never pass a secret as an argument: use the verb's stdin or file option.
- Regenerate with `quoxpert-coverage --regen-refs`; verify with `quoxpert-coverage` (fails on any stale verb or flag).

<!-- coverage-ref: fleet,slot,sessions,tg,presence,active,watch,peek,dashboard,motion,aside,hyperion,vm,router,lucid,awareness,rows,nucleus -->

### quox fleet

- Fleet monitoring and management

```
quox fleet bastion clear   # Remove this org's Bastion binding (human org admin).
    --yes   # skip the confirmation (required without a terminal)
quox fleet bastion set   # Bind this org to its own Bastion, from a vault credential of type bastion (human org admin).
    --credential <id>   # the vault credential id (quox vault list)
quox fleet bastion show   # Show the Bastion bound to this org: URL, TLS fingerprint, when and by whom, and the last test (never the token)
    --json   # print the raw answer as JSON
quox fleet bastion test   # Test this org's own Bastion: its health check and the host count, over the pinned TLS check (records the result for show)
    --json   # print the raw answer as JSON
quox fleet hw identify <host>   # Blink a host's chassis identify light so it can be found in the rack (held for approval)
    --seconds <n>   # how long the light blinks, 30 to 600 seconds (default: "120")
    --reason <text>   # why; shown on the approval card
    --org <id>   # org ID (overrides active org; required for QUOX_SERVICE_KEY
quox fleet hw parts add   # Add a part to buy for a bare-metal host
    --host <host>   # the host it is for
    --part <text>   # what to buy (up to 200 characters)
    --part-number <pn>   # the manufacturer part number
    --why <text>   # why it is needed
    --priority <level>   # now, soon or later (default soon)
quox fleet hw parts set <id>   # Change a part on the list: mark it ordered, fitted or dropped, reprioritise it or record its part number
    --status <status>   # needed, ordered, fitted or dropped
    --priority <level>   # now, soon or later
    --part-number <pn>   # the manufacturer part number
    --note <text>   # a short note (order number, supplier)
quox fleet hw report schedule   # Show when the weekly hardware report is delivered to the inbox (on/off, day, hour UTC), when it last went and any delivery error
    --json   # print the raw setting as JSON
quox fleet hw report send   # Deliver the weekly hardware report to the inbox now (does not count as the scheduled week); prints the inbox item id
quox fleet hw report set-schedule   # Turn the weekly hardware report delivery on or off and set its day and hour (UTC); human org admin
    --on   # deliver the report every week
    --off   # stop delivering it
    --day <day>   # mon, tue, wed, thu, fri, sat or sun (default mon)
    --hour <hour>   # hour of day in UTC, 0 to 23 (default 8)
quox fleet recipe add   # Add an org fleet recipe from a YAML or JSON file (human org admin or operator)
    --file <path>   # recipe file: name, title, description, risk
quox fleet recipe list   # List the built-in and org fleet recipes
quox fleet recipe remove <name>   # Remove an org fleet recipe (human org admin or operator; built-ins cannot be removed)
quox fleet recipe run <name>   # Run a fleet recipe on 1-25 hosts through the governed ssh_exec gate (a change waits on one approval card)
    --param <k=v>   # recipe parameter (repeatable)
    --reason <text>   # why you are running this; shown on the approval card
    --session-label <name>   # name this session on approval cards (default:
quox fleet recipe show <name>   # Show one fleet recipe, every command line included
quox fleet bastion approval-key   # Show this org's approval-grant public key and the YAML that switches on your Bastion's approval gate (human org admin)
    --json   # print the raw answer as JSON
```

### quox slot

- Manage DEVSUITE-SLOTS: checkout/release the fixed session addresses, say/read into a slot room

```
quox slot bridge clear <platform>   # Clear the bridge room for a platform (telegram|discord)
quox slot bridge list   # Show the configured bridge rooms for the active org
quox slot peek <name>   # Alias of
    --session <s>   # your session name: marks the channel read if you are the
    --full   # do not truncate long messages in -o table output (the terminal
quox slot retire <name>   # Retire (delete) a slot
    --delete-channel   # also delete the slot's Discord channel (default: keep it,
quox slot rooms   # List the slot rooms a session has joined
    --session <s>   # session name (default: $QUOX_STREAM)
quox slot scheduled cancel <id>   # Cancel a scheduled message (its author or an org admin)
```

### quox sessions

- What is running, busy or idle (bare); all, peek, connect, kill <name> work on a session, agent or slot name

```
quox sessions core [action] [name]   # Your core sessions (always running; quox restore ticks them): list, add NAME [--agent id], remove NAME, suggest.
    --agent <id>   # the agent to attach (add)
    --json   # print the core set as JSON
quox sessions list   # The sessions list (the same as bare quox sessions); --type stream|crew|agent|adhoc picks the kinds.
    --type <type>   # only these session types: stream, crew, agent or adhoc
    --all   # every type and every conversation
    --detailed   # the wide rows
    --json   # print the index as JSON (rows carry type)
quox sessions progress-report [names...]   # How every session here is doing, one block each: busy or idle, x of y stages, task, blocker; blocked on you first (read only).
    --active   # hide sessions idle over 60 minutes
    --all   # also show the quiet sessions (no status, no stream, no slot
    --compact   # one line per session (wrapped, never cut)
    --detailed   # add each status line and the stall facts (unsent words, quiet
    --json   # print the rows as JSON
quox sessions rally [message...]   # Nudge every running session here that holds a slot (or only idle ones) to pick up its next step.
    --idle [min]   # only sessions whose last real tool call is older than this many
    --session <s>   # who the nudge says it is from (default: $QUOX_STREAM, else
    --yes   # nudge without asking
quox sessions restart <name>   # Stop a running session and resume the same conversation, with the same agent and slot, and confirm it is up.
    --yes   # restart without asking
quox sessions restore [names...]   # After a reboot: what was running, what to bring back, and start them detached, each resumed by its exact conversation.
    --yes   # take the suggested (✔) rows without the checklist
    --only <names>   # restore just these (comma separated)
    --skip <names>   # leave these out
    --fresh <names>   # start these as a new conversation pointed at their handover
    --resume <names>   # resume these conversations
    --last   # the same choices as the last restore
    --hours <n>   # how long before the boot a session must have been active
    --parallel <n>   # how many start at once (default 2, max 4)
    --all   # every session that was running and has something to start
    --stagger <s>   # seconds between starts (default 20)
    --dry-run   # show what would start, start nothing
    --json   # print the plan as JSON, start nothing
quox sessions stalls   # Which sessions here are stuck: on the usage limit, waiting on a permission answer, or quiet while busy (read only).
    --quiet-min <n>   # minutes of no screen change before a busy session counts as
    --json   # print the result as JSON
quox sessions start <name>   # Start a governed session in the background, attached as an agent and holding a slot, and confirm it is up.
    --as <agent>   # start it attached as this agent
    --slot <slot>   # the slot it holds (default: the name in lower case)
    --no-slot   # hold no slot
    --yes   # start without asking
quox sessions status set   # Set THIS session's status on its register row (only its own).
    --stage <xofy>   # free-text stage like "2 of 5" (shown only when no --stream;
    --stream <id>   # the QuoxPlan stream: the stage is counted from its phases
    --task <text>   # what it is doing now (up to 200 characters; "" clears)
    --blocker <text>   # what it is waiting on (up to 200 characters; none or ""
quox sessions status show [name]   # Show a session's status (no name: this session's own), read only.
    --json   # print it as JSON
quox sessions type clear <name>   # Go back to the automatic type.
quox sessions type set <name> <type>   # Set a session's type: stream, crew, agent or adhoc.
quox sessions watch [names...]   # Watch this host's sessions: alert a slot once when one stalls (usage limit, quiet while busy); --nudge pages idle ones.
    --every <sec>   # seconds between checks (default 300)
    --alert <slot>   # the slot whose room gets the alerts (default hitl)
    --nudge   # page an idle session through its slot once ("are you
    --once   # check once and exit
    --session <s>   # the session name the alerts post as (default: $QUOX_STREAM,
    --quiet-min <n>   # minutes of no screen change before a busy session counts as
    --oculus   # the OCULUS watcher: watch what quox oculus on chose, nothing
```

### quox tg

- Manage Telegram Pro: onboarding status,  binding, session leases, webhook admin

```
quox tg bind-owner <tg_chat_id>
    --bot <botId>   # target a specific bot ID instead of the default gateway bot
quox tg leases   # List session leases for parallel terminal identities (T1-T8)
quox tg setup <webhook_url>   # Register the Telegram webhook URL for the bot
    --bot <botId>   # target a specific bot ID instead of the default gateway bot
quox tg status
    --bot <botId>   # target a specific bot ID instead of the default gateway bot
quox tg webhook-info   # Show current Telegram webhook status (per-bot info is pending backend support; --bot is a no-op today)
    --bot <botId>   # target a specific bot ID (not yet honored server-side)
```

### quox presence

- Is a person at their terminal? With no name: everyone with presence on record. When someone is away, approvals queue; work on something else

```
quox presence set <state>   # Say where you are: present, away or sleeping (a human login only).
    --note <text>   # a short note sessions will see ("school run")
    --slots <list>   # your own window slots, comma separated (hitl and
    --auto-away <minutes>   # read as away after this many idle minutes; "off" to
```

### quox active

- Who is doing what: one line per active worker, grouped working / waiting on you / idle; filter: sessions, slots, agents

```
quox active [filter]   # Who is doing what: one line per active worker, grouped working / waiting on you / idle; filter: sessions, slots, agents
    --json   # print the summary as JSON
    --all   # show every worker (default: top 10 per group)
    --lines   # the older one-line-per-worker layout with state and age columns
```

### quox watch

- Real-time monitoring dashboards

```
quox watch services   # Live service health dashboard
    --interval <seconds>   # Refresh interval (default: "10")
```

### quox dashboard

- Open the web dashboard signed in (one-time link, 10 minutes). Pages: sessions, approvals, agents, lucid, inbox, seo, settings

```
quox dashboard [page]   # Open the web dashboard signed in (one-time link, 10 minutes).
```

### quox motion

- Play the Quox motion gallery: the Q intro, portal, particle, the Dragon's Eye, the status Q, ring, reveals and the living dragon (no server needed)

```
quox motion [scenes...]   # Play the Quox motion gallery: the Q intro, portal, particle, the Dragon's Eye, the status Q, ring, reveals and the living dragon (no server needed)
    --narrow   # use the 40-column layout (the compact Q)
    --slow   # play three times slower
    --mono   # no colour (also honoured: NO_COLOR)
```

### quox aside

- Ask a read-only side question: no tools, not saved to any conversation

```
quox aside <question...>   # Ask a read-only side question: no tools, not saved to any conversation
    --agent <id>   # who answers (default quox)
```

### quox hyperion

-  activity: which VMs exist, who holds each and why, node load and recent operations

```
quox hyperion deck
quox hyperion status   # Same as bare
    --json   # print the full JSON response
```

### quox vm

- Proxmox VMs via the  agent tools (governed: held calls wait for approval)

```
quox vm backup-status|backups   # Is each VM backed up? Last good backup per VM and container, flags never, stale and failed, worst first (read only)
    --stale-days <n>   # a last good backup older than this is stale (default 7)
    --json   # print the report as JSON
quox vm cluster   # Proxmox cluster health: quorum and nodes (read only)
quox vm doctor <target>   # Why is this VM slow or unhealthy? Verdict and ranked findings with evidence and a suggested fix (read only; name or vmid)
quox vm ha   # Proxmox HA status (read only)
quox vm info <target>   # Resources and state of one VM (name or vmid)
quox vm resolve <name>   # Find which node and VMID a VM name lives on (read only)
quox vm storage   # Proxmox storage pools and usage (read only)
quox vm templates   # Golden templates you can clone from (read only)
```

### quox router

- MikroTik RouterOS read-only views via NETWATCH (health, DHCP, VPN, inventory)

```
quox router config set   # Set this org's router connection; it is tested on the router before it is saved (org admin only)
    --host <host>   # router address (hostname or IP)
    --port <n>   # router REST port (default: "443")
    --no-ssl   # use plain HTTP instead of HTTPS
    --user <name>   # router login user
    --password-stdin   # read the router password from stdin, one line (the only way
quox router config show   # Show this org's router host, port and user (read only; never the password)
quox router conflicts   # IP address conflicts seen by the router, ARP vs DHCP leases (read only)
quox router free-ip   # Spare pool addresses for static assignment; reserves nothing (read only)
    --count <n>   # how many addresses (1-20) (default: "3")
    --pool <name>   # only this DHCP pool
quox router health   # Router CPU, memory, temperature and uptime (read only)
quox router inventory   # MikroTik routers and the devices connected to them (read only)
quox router leases   # DHCP leases: which devices hold an address (read only)
quox router pin clear   # Remove this org's router TLS pin (falls back to the instance pin, if any); org admin only
quox router pin set <sha256>   # Pin this org's router to one certificate SHA-256 (from , checked on the router first); org admin only
quox router pin show   # Show this org's router TLS pin and which pin is in effect (read only)
quox router pools   # DHCP pool usage: size, used, free (read only)
quox router vpn   # VPN tunnel health, WireGuard and IPsec (read only)
quox router wireguard   # WireGuard peers and whether each is connected (read only)
```

### quox lucid

- LUCID: what needs you, what changed since you last looked, what is in motion, what I cannot see

```
quox lucid goals add <text...>   # Add a goal (or, with --as, an initiative, decision or actor).
    --as <kind>   # goal (default), initiative, decision, actor (default:
    --priority <band>   # critical|high|normal|low
    --by <date>
    --success <criteria>   # how you will know it is done
    --shared   # share with the whole org (org admins only)
    --watch <refs>   # what it depends on, so LUCID can tie problems to it,
    --json   # print the full JSON response
quox lucid goals archive <id>   # Set aside (kept, with history)
    --json   # print the full JSON response
quox lucid goals change <id> <pairs...>   # Correct an entity, e.g.
    --json   # print the full JSON response
quox lucid goals confirm <id>   # Accept something an agent proposed, so LUCID treats it as yours
    --json   # print the full JSON response
quox lucid goals erase   # Delete your personal World Model and its history (shared org entities stay)
    --yes   # skip the confirmation prompt
quox lucid goals export   # Everything LUCID holds for you, with full history, as JSON
    --out <file>   # write to a file instead of stdout
quox lucid goals history <id>   # Every version of an entity: who changed it and how
    --json   # print the full JSON response
quox lucid goals link <from> <to>   # Record that one thing depends on another
    --relation <relation>   # blocks|requires|related (default: "blocks")
    --json   # print the full JSON response
quox lucid goals restore <id>   # Bring back an archived entity
    --json   # print the full JSON response
quox lucid goals show <id>   # One entity, with who said it and when
    --json   # print the full JSON response
quox lucid insights accept <id> <goalId>   # Accept a link the model suggested: records that this depends on the goal, as your own statement
    --json   # print the full JSON response
quox lucid insights feedback <id> <verdict>   # Tell LUCID whether an insight was useful, not-useful or wrong (with --note for a correction).
    --note <text>   # a correction or reason, in your own words
    --json   # print the full JSON response
quox lucid insights reject <id> <goalId>   # Reject a link the model suggested; it stays rejected if suggested again
    --json   # print the full JSON response
quox lucid insights show <id>   # One insight: what was seen, what LUCID makes of it, how sure, and the evidence
    --json   # print the full JSON response
quox lucid insights status   # The shadow worker's health for your org: runs, skips, failures, last error
    --json   # print the full JSON response
quox lucid sitrep   # One-shot formatted snapshot (areas, what needs you, what changed, what I cannot see)
    --agent   # compact, id-rich form for agents
    --json   # the full structured situation
    --spoken   # sentences only, as read on the phone
    --markdown   # chat-ready Markdown for Discord, Matrix and slots (fits one
```

### quox awareness

- QuoxAwareness: cross-surface situational-awareness ledger

```
quox awareness list   # List awareness entries for the active org
    --source <text>   # filter by source
quox awareness post <key> <state>   # Post or update an awareness entry (upsert by key)
    --title <text>   # short title
    --detail <text>   # longer detail
    --source <text>   # who is posting this entry (default: "manual")
    --severity <level>   # info|warn|critical (default: "info")
    --ttl <seconds>   # expire the entry after this many seconds
quox awareness remove <key>   # Remove an awareness entry
quox awareness summary   # Current-state briefing (what a reader like the voice receptionist sees)
```

### quox rows

- Your live lines above the quox window's status bar: add, edit, remove, test, share, import (url, quox, plugin or local command rows)

```
quox rows adopt   # Copy the command rows from the old shared local file into this profile (this machine only; the shared file is kept)
    --dry-run   # list the rows that would be adopted (id and command) and change
quox rows contract   # The JSON a row endpoint returns (the status-row contract), with an example
quox rows edit <id>   # Change a row: any of the add options; --contract drops the template
    --url <url>   # read JSON or text from a URL (no credentials are sent
    --quox <path>   # read a path on your own Quox with your session, e.g.
    --service <name>   # for --quox: auth (default) or collector
    --plugin <id>   # read a status row a plugin ships (its manifest
    --row <rowId>   # for --plugin: which of its status rows (default: the
    --path <path>   # for --plugin: a route of the plugin backend instead of
    --cmd <command>   # run a local command (this machine only, never synced)
    --template <template>   # fill {{path}} from the data; leave out to read the
    --every <interval>   # refresh interval: 30s, 5m, 1h (5 s to 1 day)
    --label <text>   # a short name drawn first
    --colour <role>   # text colour: prose, command, value, ok, warn, error,
    --contract   # read the status-row contract instead of a template
quox rows import <file>   # Add rows from a share bundle (a file, or - for stdin).
    --trust-commands   # offer each command row for a yes/no, one by one (needs a
    --replace   # replace rows that have the same id
quox rows remove|rm <id>   # Remove a row
quox rows share [ids...]   # Print a bundle of your rows for someone else to import.
```

### quox nucleus

- Ask the codebase a question (RepoBrain, governed and audited)

```
quox nucleus query <question...>   # Query the codebase and get cited file:line snippets
    --target <repo>   # repo to search (default: quox-dashboard)
    --limit <n>   # max snippets to return (default: "8")
```

<!-- /coverage-ref -->

## Waking idle sessions (QUOXON, 2026-11-19)
A slot message does NOT start a turn in an idle Claude session (it only reads slot mail when a turn starts), so after a pause a `quox slot say` "resume" reaches nobody. Wake each with the governed control, human org admin only: `quox -p <human> slot control <slot> wake` (the session's keeper types one fixed `[quox slot wake]` line when its prompt box is empty). Proven 17/17 sessions after the 11-19 token break.
