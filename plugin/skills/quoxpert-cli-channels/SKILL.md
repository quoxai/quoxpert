---
name: quoxpert-cli-channels
description: "Reference for the `quox` verbs that reach people and the outside world:
  ContactsQ contacts, InboxQ mail, Calendar-Q, QuoxVoice telephony, QuoxChat
  website widgets, Qlarity governed browser inspection, QuoxSEO, X, YouTube, the
  Discord daemon and QuoxVault credentials. Load when a task is \"find a
  contact\", \"triage mail\", \"check the calendar\", \"inspect a page\", \"post
  to X\"."
argument-hint: "<task, e.g. 'which flags does X take'>"
metadata:
  quoxpert:
    source_repo: quox-dashboard (cli/)
    sources:
      - repo: quox-dashboard
        cmd: "quox <domain> --help (walked recursively by quoxpert-coverage)"
license: LicenseRef-SkillRights-Reserved-1.0
---

# Quoxpert CLI reference: Channels, comms and publishing surfaces

Command reference generated from the live `quox` help tree. It lists the verbs that no hand-written recipe in the other quoxpert skills teaches yet. For concepts, approval flow and gotchas load `quoxpert-cli` first.

- Usage is `quox <verb> <args>`; `<arg>` is required, `[arg]` is optional, flags are indented under their verb.
- Add `-o json` for machine output (`table`, `json`, `csv`, `quiet`).
- Writes that are destructive or sensitive are held for human approval: report "awaiting approval", never "done".
- Never pass a secret as an argument: use the verb's stdin or file option.
- Regenerate with `quoxpert-coverage --regen-refs`; verify with `quoxpert-coverage` (fails on any stale verb or flag).

<!-- coverage-ref: contacts,mail,calendar,voice,quoxchat,qlarity,seo,x,youtube,discord,vault,brand -->

### quox contacts

- ContactsQ: governed contacts (add, find, resolve caller-ID, suppress)

```
quox contacts add-id <id>   # Add an identifier to a contact
    --phone <v>   # phone number
    --email <v>   # email address
    --social <v>   # social handle as network:handle
    --url <v>   # URL
    --label <l>   # label (work, home, ...)
quox contacts archive <id>   # Archive a contact (not erasure)
quox contacts best-channel <id>   # Which channel (voice, email or sms) may be used to reach a contact for a purpose, with every alternative and its reason codes.
    --purpose <purpose>   # service, transactional, marketing or research (default:
quox contacts certificate <erasure-id>   # Print an erasure certificate (org admin)
quox contacts compliance   # Compliance bands: Article 14 notices overdue, candidates expiring, no lawful basis, consents expiring
quox contacts count   # How many contacts: the total (people and organisations, not archived or erased) with counts by kind, status and relationship.
    --kind <kind>   # person or organisation
quox contacts duplicates   # Suggest duplicate pairs (same identifier, or same name at the same organisation)
quox contacts facts <id>   # List a contact's facts (human).
    --confirm <fact-id>   # confirm a proposed fact
    --reject <fact-id>   # reject a proposed fact
quox contacts find <text>   # Find contacts by name (same as list --q)
    --status <s>   # status filter
    --limit <n>   # max contacts
quox contacts grant list   # Options: -h, --help display help for command
quox contacts grant revoke <grant-id>   # Options: -h, --help display help for command
quox contacts leases <id>   # Lease + use ledger for a contact (who was given access, when, why; never the values)
quox contacts list   # List contacts
    --q <text>   # name filter
    --status <s>   # active | candidate | archived | all (default: everyone
    --relationship <r>   # primary relationship, e.g. customer | supplier | partner
    --works-at <id>   # only the people who work at this organisation (its contact
    --limit <n>   # page size (default 25, max 100)
    --offset <n>   # skip this many (paging: the footer prints the next
quox contacts notice-sent <id>   # Record that the Article 14 notice was sent to a contact
    --evidence <ref>   # reference to the evidence (WARD ref, message id)
quox contacts processing-record   # Article 30 record of processing for this org (no personal data; org admin)
    --out <file>   # write to a file
quox contacts reindex   # Re-key every blind index under the current master key (master-key rotation step; org admin)
quox contacts scheduled cancel <id>   # Arguments: id scheduled send id (ss_...)
quox contacts scheduled list   # Options: --status <s> comma list of pending,sending,sent,failed,cancelled (default pending,sending) -h, --help display help for command
    --status <s>   # comma list of pending,sending,sent,failed,cancelled (default
quox contacts send <contact> <text>   # Send an SMS or email to a contact now, or at a time with --at (the server delivers it; the answer says exactly when)
    --channel <c>   # sms | email (default: "sms")
    --at <time>   # send later: ISO time with offset, or a clock time like 10am /
    --tz <zone>   # IANA zone for --at (default: "Europe/London")
    --title <t>   # subject (email)
    --purpose <p>   # service | transactional | marketing | research | personal
    --reason <text>   # why (recorded as a hash only)
quox contacts settings show   # Show ContactsQ settings, read-only: default quiet hours (the calling window), phone region, retention, reports
quox contacts strict-names <action>   # Apply the org strict_names setting to existing contacts, both directions (org admin)
quox contacts sync disable <id>   # Stop scheduled sync for a source (contacts are kept)
quox contacts sync enable <id>   # Enable a source for scheduled sync (also clears a retirement after repeated failures)
quox contacts sync list   # List sync sources with last run and status
quox contacts sync remove <id>   # Remove a sync source: stops syncing, keeps every contact already pulled
    --yes   # confirm (refused without it)
quox contacts timeline <id>   # Interaction history of a contact, newest first: surface, direction, outcome and time (refs only, no message bodies)
    --limit <n>   # max entries (default: "20")
```

### quox mail

- InboxQ: connected mail accounts, triaged messages, zones, sync, reports, watches, proposals

```
quox mail account pin <accountId>   # Pin the TLS certificate (SHA-256 fingerprint) an account trusts, for a mail server with a self-signed or private-CA certificate.
    --sha256 <fingerprint>   # SHA-256 certificate fingerprint (64 hex characters,
    --clear   # remove the pin (back to default certificate
quox mail block <target>   # Block a sender address or @domain on one account (stored mail screened and moved to Junk).
    --account <id>   # account ID (quox mail accounts)
    --scope <scope>   # sender or domain (default: sender for an address, domain for
    --dry-run   # count the stored messages that match and what would move;
    --propose   # file a block proposal for approval instead of blocking now
    --yes   # confirm the block (refused without it when there is no
quox mail blocked   # List the blocked senders and domains on one account
    --account <id>   # account ID
quox mail cleanup apply <previewId>   # Apply a previewed cleanup: files an InboxQ cleanup proposal (exact count, rule and destination) and MOVES NOTHING until a human admin approves it with .
quox mail cleanup preview   # Preview a move-rule bulk cleanup: show how many messages match and where they would go.
    --from <addr|@domain>   # match a sender address or display-name substring,
    --zone <zone>   # match a triage zone: focus, fyi, auto, screened
    --older-than <days>   # match messages older than N days
    --to <archive|FolderName>   # destination: the archive role, or a literal folder
    --account <id>   # account ID (defaults to the sole connected account)
    --limit <n>   # sample size to display (default: "10")
quox mail cleanup undo <runId>   # Undo a whole cleanup run within 7 days: move every message the run filed back to its source folder.
quox mail disconnect <accountId>   # Disconnect a mail account
quox mail junk <messageIds...>   # Confirm messages are junk: each sender is blocked and the messages move to the account's Junk folder on the mail server.
    --account <id>   # account ID
    --yes   # confirm (refused without it when there is no terminal)
quox mail move <messageIds...>   # Move messages to a folder on the mail server (a real IMAP move, recorded so can reverse it).
    --to <folder>   # destination folder: its name, id or IMAP path (quox mail
    --account <id>   # account ID
    --yes   # confirm (refused without it when there is no terminal)
quox mail moves   # List recent undoable moves (most recent first)
    --account <id>   # filter by account ID
    --limit <n>   # max results (default: "20")
quox mail proposals   # List proposals
    --status <status>   # filter by status
    --account <id>   # filter by account ID
quox mail propose   # Propose a change for approval (file, block, draft, rezone, folder_create).
    --account <id>   # account ID
    --kind <kind>   # proposal kind: file, block, draft, rezone, folder_create
    --payload <json>   # proposal payload as a JSON object (shape per kind below)
quox mail search   # Search one account's stored mail (the same query the InboxQ UI and the inbox_search agent tool run).
    --account <id>   # account ID (quox mail accounts); defaults to your only
    --from <text>   # substring of the sender address (not the display name)
    --domain <domain>   # sender address ends with @<domain> (a leading @ is
    --subject <text>   # substring of the subject
    --text <words>   # one substring (the whole value, not separate words)
    --zone <zone>   # exact triage zone: focus, fyi, auto, screened
    --folder <path|role>   # a role (sent, archive, inbox) resolved to the real
    --flag <flag>   # messages carrying this flag: needs_action, has_deadline,
    --since <date>   # dated at or after: ISO date/datetime, or a relative age
    --before <date>   # dated strictly before: ISO date/datetime, or a relative
    --sort <order>   # newest, oldest, sender, unread (default: "newest")
    --limit <n>   # max messages to return (server cap 200); the total is
quox mail sync-status <accountId>   # Show whether an account is syncing, how many messages are stored, and the last connect/TLS/login error if any
quox mail trust <address>   # Trust a sender (not junk): lifts their block, moves their stored mail into Focus (from Screened, FYI or Auto), and moves it out of Junk back to INBOX.
    --account <id>   # account ID
    --yes   # confirm (refused without it when there is no terminal)
quox mail unblock <target>   # Lift a sender or domain block on one account (future mail is no longer screened for it).
    --account <id>   # account ID
    --scope <scope>   # sender or domain (default: sender for an address, domain for
    --yes   # confirm (refused without it when there is no terminal)
quox mail undo <moveId>   # Undo a recorded move: reverse the IMAP move back to its source folder
quox mail waiting   # List mail you sent more than N days ago that has had no reply since (a reply is matched by In-Reply-To or References, else by the same person writing back later
    --account <id>   # account ID (quox mail accounts); defaults to every mailbox you
    --days <n>   # only mail sent more than this many days ago (default: "3")
    --limit <n>   # max messages to return (server cap 200); the total is never
quox mail watch active <watchId>   # Enable or disable a watch
    --set <bool>   # true or false
quox mail watch list   # List watches
    --active-only   # only show active watches
quox mail watch rm <watchId>   # Delete a watch
quox mail withdraw <proposalId>   # Withdraw a pending proposal you made (or one on your mailbox) without approving or denying it
    --reason <text>   # why it is being withdrawn (recorded and audited; up to 200
```

### quox calendar

- Calendar-Q: connected calendars, agenda, coverage, sync

```
quox calendar coverage   # Show just the coverage/freshness state for a connection
    --connection <id>   # Calendar-Q connection ID
quox calendar layers   # List Calendar-Q layers
quox calendar propose   # Propose creating a single, non-recurring event (no external effect — nothing is created yet)
    --connection <id>   # Calendar-Q connection ID
    --title <title>   # Event title
    --timezone <tz>   # IANA timezone
    --start <iso>   # Start time, ISO 8601 (omit for --all-day)
    --end <iso>   # End time, ISO 8601, must be after --start (omit for
    --all-day   # Create a single-day all-day event
    --date <date>   # 'YYYY-MM-DD', required with --all-day
    --attendees <csv>   # comma-separated attendee emails
    --notify <policy>   # 'none' or 'attendees' (default: "none")
    --visibility <visibility>   # 'default', 'private', or 'busy-only' (default:
    --description <text>   # Event description
quox calendar receipts   # Show Calendar-Q write-path receipts (newest first), each with its full state timeline
quox calendar reconcile <opId>   # Resolve an 'attempted' or 'outcome_unknown' create against provider evidence (read-only — never creates/updates/deletes)
quox calendar status   # Show connected Calendar-Q connections and their sync watermark
```

### quox voice

- QuoxVoice telephony

```
quox voice calls   # List recent calls for the active org (summary + turn count)
    --limit <n>   # max calls to return (1-200, default 50)
quox voice fixtures remove <name>   # Remove a seed's fictional calls from this scratch org (only that seed's calls)
quox voice fixtures seed <name>   # Load a seeded set of fictional calls into this scratch org (e.g.
quox voice identities list   # List caller number to user mappings for the active org
quox voice identities remove <number>   # Remove a caller number mapping from the active org
quox voice identities set <number> <userId>   # Map a caller number (E.164) to a user in the active org
    --label <text>   # human label for the mapping
quox voice insights   # Show aggregate call insights for the active org
quox voice numbers list   # List numbers bound to the active org
quox voice numbers remove <number>   # Unbind a number from the active org
quox voice numbers set <number>   # Bind a number (E.164) to the active org, optionally with a label and policy
    --label <text>   # human label for the number
    --policy <json>   # policy as a JSON object (merged over the current
    --brand <text>   # policy: brand name the line answers as
    --opener-name <text>   # policy: name used in the call opener
    --ivr <on|off>   # policy: IVR menu on or off
    --voice <text>   # policy: voice to speak with
    --language <text>   # policy: language
    --persona <text>   # policy: persona
    --verbosity <quiet|verbose>   # policy: how chatty the agent is
```

### quox quoxchat

- Manage QuoxChat website widgets

```
quox quoxchat availability <widgetId>   # Show or set operator availability for a widget (QuoxChat Pro)
    --online   # mark the human operator online
    --offline   # mark the human operator offline
quox quoxchat conversations <widgetId>   # List conversations for a QuoxChat widget (live-support desk)
    --status <status>   # filter by conversation status (active, handed_off, closed)
    --waiting   # show only conversations waiting on a human reply
    --include-test   # also list simulation (sim_*) and test conversations
quox quoxchat create   # Create a QuoxChat widget for the active org (it starts as a draft)
    --name <name>   # widget name (also the assistant name)
    --domain <host>   # a website hostname allowed to embed the widget (repeatable)
    --greeting <text>   # first message visitors see
    --json   # print the created widget as JSON
quox quoxchat delete <widgetId>   # Delete a QuoxChat widget and its knowledge (refused without --yes)
    --yes   # confirm the delete (refused without it)
    --json   # print the result as JSON
quox quoxchat golive <widgetId>   # Publish a QuoxChat widget: runs its security checks and goes live only if they pass
    --acknowledge   # go live even though compliance items are not
    --acknowledge-high-severity   # go live even though high severity security checks
    --no-wait   # start the security run and return without waiting
    --json   # print the outcome as JSON
quox quoxchat knowledge <widgetId>   # List the knowledge sources a QuoxChat widget answers from
    --json   # print the sources as JSON
quox quoxchat knowledge-add <widgetId>   # Add an FAQ entry to a QuoxChat widget's knowledge (never reads a file; use knowledge-upload for documents)
    --question <text>   # the question a visitor might ask
    --answer <text>   # the answer the widget should give
    --category <name>   # FAQ category (default General)
    --json   # print the result as JSON
quox quoxchat knowledge-remove <widgetId> <sourceId>   # Remove one knowledge source from a QuoxChat widget (refused without --yes)
    --yes   # confirm the removal (refused without it)
    --json   # print the result as JSON
quox quoxchat knowledge-upload <widgetId>   # Upload a document (up to 25 MB) from this computer into a QuoxChat widget's knowledge
    --file <path>   # the document to upload
    --json   # print the result as JSON
quox quoxchat purges   # List deleted widgets whose stored knowledge is not cleared yet (queued for retry, or retired after the retries ran out)
    --json   # print the rows as JSON
quox quoxchat readiness <widgetId>   # Show whether a QuoxChat widget can go live, and why not
    --json   # print the readiness as JSON
quox quoxchat reply <widgetId> <conversationId> <message...>   # Send an operator reply in a handed-off QuoxChat conversation
quox quoxchat settings <widgetId>   # Change widget settings that go live needs (the privacy policy link visitors see)
    --privacy-url <url>   # the https link to your privacy policy, shown to visitors
quox quoxchat simulate <widgetId> <message...>   # Send one test visitor message to a widget and show exactly what it answers (does not reach real visitors)
    --json   # print the full result as JSON
quox quoxchat transcript <widgetId> <conversationId>   # Print a conversation transcript in chronological order
    --full   # do not truncate long messages in table output (JSON output is
quox quoxchat widgets   # List QuoxChat widgets for the active org
```

### quox qlarity

- Qlarity: open a page, ask it a question, keep the receipt

```
quox qlarity origins remove <origin>   # Stop allowing an origin
```

### quox seo

- QuoxSEO: the URL warehouse with a witnessed history

```
quox seo backlinks [competitor]   # Referring-domain profile, or the link gap against a competitor (no argument shows our own profile)
quox seo gaps [competitor]   # Competitor keyword and page gaps against the latest witnessed crawl (no argument lists known competitors)
quox seo keywords   # Stored keyword universe for the org's primary property (DataForSEO)
    --limit <n>   # max rows (default: "200")
quox seo queue   # The open Action Queue: recommendations by priority (read only)
    --min-score <n>   # only recommendations with at least this priority
```

### quox x

- X (Twitter) posting: governed, HITL-approved via HITL Inbox

```
quox x mentions   # Read recent mentions of the connected account.
    --since <tweet_id>   # only mentions newer than this tweet id
quox x search <query>   # Search recent tweets (last ~7 days, X search operators supported).
    --count <n>   # results to return, 1-20 (default 10)
quox x timeline   # Read recent posts from the connected account's timeline.
    --count <n>   # posts to return, 1-20 (default 10)
    --user <user_id>   # read another user's timeline instead of the connected
```

### quox vault

- Manage QuoxVault credentials

```
quox vault cross-org   # Find credentials of a type across every org you belong to (no secrets returned)
    --type <type>   # integration type to look up
quox vault delete <id>   # Delete a credential
    --force   # skip confirmation
quox vault get <id>   # Show credential details
quox vault lease-enforcement set <mode>   # Set the org's lease enforcement mode (weakening needs a person with a step-up PIN)
    --json   # print the server response as JSON
quox vault lease-enforcement show   # Show the org's effective lease enforcement mode and where it comes from
    --json   # print the server response as JSON
quox vault migrate   # Migrate legacy instance_config keys to QuoxVault
    --dry-run   # show what would be migrated without making changes
quox vault oauth-app list   # List the OAuth apps Quox knows and whether each is set for this organisation
quox vault oauth-app remove <app>   # Remove an OAuth app.
    --yes   # confirm the removal
quox vault oauth-app set <app>   # Set or replace an OAuth app.
    --client-id <id>   # the OAuth client id (Google: ends in
    --client-secret-stdin   # read the client secret from stdin (one line); required
quox vault oauth-app status <app>   # Show whether an OAuth app is set (client id and the redirect URI to register), never the secret
quox vault repos <id>   # Show or set which repositories a credential covers (GitHub and similar)
    --set <patterns>
    --clear   # remove the repository scope, so only the org default reaches
quox vault test <id>   # Test a credential connection
quox vault update <id>   # Update a credential (interactive label/description fields, or headless credential field values via --credentials-file/--credentials-stdin)
    --label <label>   # new label
    --description <desc>   # new description
    --kind <kind>   # credential_kind to record on the credential, if the
    --credentials-file <path>   # JSON object of {field: value} for the credential
    --credentials-stdin   # read that same JSON object from stdin (never
    --lease-required   # require an approved just-in-time lease for agents
    --lease-max-minutes <n>   # longest lease that can be granted, in minutes
    --lease-max-uses <n>   # most uses a single lease allows (needs
```

### quox brand

- BrandQ: the org brand profile (facets, rules, layers); check copy against it

```
quox brand language <brand> [spelling]   # Show the brand language, or set its spelling (en-GB|en-US); a set spelling turns on the default.spelling check (switch it off with: rules <brand> disable defaul
    --source <source>
    --json   # print JSON
```

<!-- /coverage-ref -->
