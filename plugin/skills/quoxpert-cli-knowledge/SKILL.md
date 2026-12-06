---
name: quoxpert-cli-knowledge
description: "Reference for the `quox` verbs over Quox knowledge stores: agent memory, the
  Brain/Qortex vaults and notes (search, brief, decide, distill, cite),
  knowledge-graph entities, files, tags, conversations, the Action Tracker,
  NotesQ, commitments, opportunities, the intel model, proposals, outcomes,
  QuoxReports and QuoxSignal (sources add is a write). Load when a task is \"search my notes\", \"remember this\", \"list
  conversations\", \"add an action item\"."
argument-hint: "<task, e.g. 'which flags does X take'>"
metadata:
  quoxpert:
    source_repo: quox-dashboard (cli/)
    sources:
      - repo: quox-dashboard
        cmd: "quox <domain> --help (walked recursively by quoxpert-coverage)"
license: LicenseRef-SkillRights-Reserved-1.0
---

# Quoxpert CLI reference: Knowledge, memory and files

Command reference generated from the live `quox` help tree. It lists the verbs that no hand-written recipe in the other quoxpert skills teaches yet. For concepts, approval flow and gotchas load `quoxpert-cli` first.

- Usage is `quox <verb> <args>`; `<arg>` is required, `[arg]` is optional, flags are indented under their verb.
- Add `-o json` for machine output (`table`, `json`, `csv`, `quiet`).
- Writes that are destructive or sensitive are held for human approval: report "awaiting approval", never "done".
- Never pass a secret as an argument: use the verb's stdin or file option.
- Regenerate with `quoxpert-coverage --regen-refs`; verify with `quoxpert-coverage` (fails on any stale verb or flag).

<!-- coverage-ref: memory,brain,entity,file,tag,conversation,actions,notes,commitments,opportunities,intel,proposals,outcomes,reports,signal,lens,plan -->

### quox memory

- Manage memories

```
quox memory delete <id>   # Delete a memory
    --hard   # permanently delete (no soft-delete)
quox memory export   # Export all memories
    --format <fmt>   # export format (default: "json")
quox memory forget <id>   # Forget one of your memories (soft delete).
    --permanent   # permanently erase the memory (no soft-delete); cannot be undone
    --yes   # confirm forgetting
quox memory get <id>   # Get memory details
quox memory history <id>   # Full change history of one belief, oldest first, with reasons
quox memory reinstate <id>   # Undo a wrong correction: make a replaced belief current again
quox memory stats   # Show memory statistics: the whole org by agent and writer (org admins), else your own
    --mine   # only memories written under your own login
quox memory supersede <id>   # Mark a memory as replaced by a newer one (a decision changed); both stay, the old one is retired
    --by <id>   # ID of the memory that replaces it
    --reason <text>   # why it changed, in a few words
quox memory sync [paths...]   # Also save Claude Code's file memory (default: this project's memory dir) into Quox memory.
    --dry-run   # show what would be saved without writing
quox memory timeline [query]   # Decisions that changed over time (newest change first)
    --limit <n>   # max decisions (default: "20")
quox memory unpin <id>   # Take a memory out of the core set (also stops it being auto-promoted)
quox memory update <id>   # Update a memory
    --content <text>   # new content
    --tags <tags>   # new tags (comma-separated)
```

### quox brain

- Query Quox Qortex (vaults, notes, semantic search)

```
quox brain add [text]   # Save text (or clip a URL) into your brain as a note
    --title <title>   # note title
    --url <url>   # source URL (clipped server-side if no text is given)
    --tag <tag>   # tag (repeatable) (default: [])
quox brain brief   # What is new in your brain (counts by source, top new notes, open questions)
    --since <window>   # time window, e.g. 24h, 7d, 90m (default: "24h")
    --stream <id>   # narrow to one roadmap stream (QuoxPlan stream id, e.g.
quox brain contradictions   # Which of your notes disagree with each other: the beliefs QuoxDream found contradicting, which one replaced which, when, and the source notes
    --limit <n>   # pairs to list, 1 to 50 (default 20)
quox brain dream disable   # Turn QuoxDream off for this org (human org admin)
quox brain dream enable   # Turn QuoxDream on for this org (human org admin)
quox brain dream personal off   # Leave your personal notes out of QuoxDream (you only)
quox brain dream personal on   # Include your personal notes in QuoxDream (you only)
quox brain dream status   # Is QuoxDream on for this org, where that comes from, and how far it has read
quox brain edges rebuild   # Rebuild the org's similar edges from scratch in the background (org admin)
quox brain edges status   # Similar-edge counts, the floor in force, and the edge job state
quox brain edges threshold [value]   # Show or set the similar-edge floor (0 to 1, org setting BRAIN_SIMILAR_EDGE_FLOOR; setting needs an org admin)
quox brain eval   # Score search on the searches you marked right or wrong: whether the right note came first and whether it held back when it should not answer (hit@1/3/k, MRR)
    --limit <n>   # max judgements to score (1 to 200) (default: "200")
    --k <n>   # results fetched per query (default: "8")
quox brain export   # Export your visible notes (jsonl to stdout/--out file, or markdown files into --out dir)
    --out <path>   # file (jsonl) or directory (markdown); default stdout for
    --format <fmt>   # jsonl or markdown (default: "jsonl")
    --scope <scope>   # org | user | shared (default: all visible)
quox brain first <idea>   # When an idea was first said by a person (from chat imports that kept who said what); --by me: only your own notes
    --by <who>   # me: only your own personal notes
    --limit <n>   # mentions to list (default 5)
quox brain import-chat <file>   # Import an AI chat export into your brain, keeping who said what and when.
    --source <source>   # which AI the chats are from:
    --scope <scope>   # user (private to you, the default) or org (shared with the
    --dry-run   # parse and count only; nothing is sent
quox brain judge <query> [noteId]   # Label a query: a note is relevant/irrelevant for it, or the query should abstain
    --relevant   # this note is a correct answer for the query
    --irrelevant   # this note should not surface for the query
    --should-abstain   # nothing in the brain should answer this query
quox brain judgements   # List your relevance judgements (the eval set)
    --limit <n>   # max rows (default 200, cap 1000) (default: "200")
quox brain layout rebuild   # Lay the org's knowledge notes out afresh in the background (org admin); the current layout stays until the new one is complete
quox brain layout status   # Layout version, placed notes, clusters and the layout job state
quox brain map   # The brain map: topic clusters of your knowledge notes, or one cluster's notes, with honest counts (notes, notes waiting for embeddings, and links of each kind)
    --cluster <id>   # show the notes of one cluster (id from quox brain map)
    --limit <n>   # at most this many clusters or notes
    --layers <list>   # knowledge (default) or knowledge,systems
quox brain mentions <entity>   # Which notes mention an entity (a person, organisation or place), by name or id, with the text as written
    --limit <n>   # notes to list (default 50)
quox brain neighbours|neighbors <noteId>   # Notes this note links to and notes that link to it (graph neighbours)
quox brain source <type>   # Turn a Feed source on or off and set its config (host paths need an org admin and the instance allow-list)
    --enable   # turn the source on
    --disable   # turn the source off
    --scope <scope>   # org or user
    --path <path>   # set config.path
    --roots <paths>   # set config.roots (comma-separated absolute paths)
    --config <json>   # merge a JSON object into the config
quox brain subscribe <topic>   # Tell a slot when new notes about a topic land in your brain
    --slot <name>   # slot to notify
quox brain subscriptions   # List your topic subscriptions
quox brain suggest   # Suggest questions to ask the brain, generated from your own notes
quox brain timeline   # When your notes happened (and when they arrived), per day, week or month, by source and kind; also how many notes have a date and how many do not
    --bucket <size>   # day, week or month (default month)
    --layers <list>   # knowledge (default) or knowledge,systems
quox brain unsubscribe <id>   # Remove a topic subscription
quox brain update <noteId>   # Replace a note's markdown from a file.
    --file <path>   # file holding the full new markdown
    --base-hash <hash>   # content_hash you read (see `quox brain read`); omit to use
quox brain vaults layer <vaultId> <layer>
quox brain view at <date>   # Show the brain as of a date (notes up to that day)
    --session <key>   # a named view (default: your main view)
quox brain view clear   # Reset the view to its defaults
    --session <key>   # a named view (default: your main view)
quox brain view focus <noteId>   # Select one note and highlight it
    --session <key>   # a named view (default: your main view)
quox brain view highlight [noteIds...]   # Highlight notes: the ones matching words (--search) or by id
    --session <key>   # a named view (default: your main view)
    --search <words>   # highlight your notes that match these words
quox brain view set   # Set view fields (only the ones you pass change)
    --session <key>   # a named view (default: your main view)
    --mode <mode>   # brain, graph, list or timeline
    --layout <layout>   # anatomy, galaxy or chronology
    --lens <lens>   # all, recent, cited, stale or contradictions
    --layers <list>   # knowledge, systems or knowledge,systems
    --sources <list>   # comma-separated sources to show
    --tags <list>   # comma-separated tags to show
    --from <date>   # time window start (ISO date)
    --to <date>   # time window end (ISO date)
    --camera <preset>   # reset, fit, front, top or side
quox brain view show   # Show what your brain view is set to
    --session <key>   # a named view (default: your main view)
quox brain why <queryOrTarget> [noteId]   # Two modes.
```

### quox entity

- Manage entities in the knowledge graph

```
quox entity create   # Create an entity
    --type <type>   # entity type
    --name <name>   # entity name
    --metadata <json>   # metadata as JSON
quox entity delete <id>   # Delete an entity, soft by default (also removes its relations)
    --hard   # permanently delete, no soft-delete
quox entity get <id>   # Get entity details
quox entity list   # List entities
    --type <type>   # filter by type
    --limit <n>   # max results (default: "50")
quox entity relate <fromId> <toId>   # Create a relation between entities
    --type <relType>   # relation type
quox entity search   # Search entities
    --query <q>   # search query
    --type <type>   # filter by type
quox entity unrelate <relationId>   # Delete a relation between entities, soft by default
    --hard   # permanently delete, no soft-delete
```

### quox file

- Manage files

```
quox file assign [fileId]   # Assign a quarantined file to an org (instance admin only; witnessed): <fileId> --org <orgId>, or --from-report <dry-run.json>
    --org <orgId>   # org that owns the file
    --from-report <path>
quox file delete <fileId>   # Delete a file
quox file download <fileId>   # Download a file
    --dest <path>   # write the file to this path (the global -o/--output sets output
quox file list   # List files
quox file quarantine
quox file stats   # Show file storage stats
quox file upload <path>   # Upload a file
    --name <name>   # override filename
```

### quox tag

- Manage tags

```
quox tag create   # Create a tag
    --name <name>   # Tag name
    --color <color>   # Tag color (hex)
quox tag delete <tagId>   # Delete a tag
    --force   # skip confirmation
quox tag list   # List tags
quox tag update <tagId>   # Update a tag
    --name <name>   # New name
    --color <color>   # New color
```

### quox conversation

- Manage conversations

```
quox conversation get <id>   # Show a chat conversation's turns; --archive reads the imported conversation archive
    --limit <n>   # Max turns (chat only) (default: "50")
    --archive   # read the imported conversation archive instead of chat
quox conversation list   # List your chat conversations (newest first); --archive lists the imported conversation archive
    --limit <n>   # Max results (default: "20")
    --offset <n>   # Skip results (archive only) (default: "0")
    --archive   # list the imported conversation archive instead of chat
quox conversation search   # Search your chat conversations and the imported archive; --archive searches the archive only
    --query <q>   # Search query
    --limit <n>   # Max results (default: "10")
    --archive   # search only the imported conversation archive
quox conversation stats   # Conversation statistics
```

### quox actions

- Action Tracker items: list, get, add, done, move, delete (edit in chat or the dashboard)

```
quox actions add <text...>   # Add an Action Tracker item (todo) as the logged-in user
    --due <date>   # YYYY-MM-DD, today or tomorrow
    --priority <priority>   # one of low, medium, high, urgent
    --description <text>   # longer notes
quox actions done <id>   # Mark an Action Tracker item done
quox actions get <id>   # Show one action item by id
quox actions list   # List action items
    --status <status>   # todo, doing, done or all (default: "all")
    --limit <n>   # page size (1-100); every page is listed (default: "100")
    --scope <scopeId>   # only items in this team/department/division scope
quox actions move <id> <status>   # Move an Action Tracker item to todo, doing or done
```

### quox notes

- NotesQ: governed markdown notes (list, read, write, history, restore)

```
quox notes schedule ls   # List your note schedules
quox notes schedule pause <id>   # Pause a schedule
quox notes schedule resume <id>   # Resume a schedule (clears its failure count)
quox notes schedule rm <id>   # Delete a schedule (notes it already made are kept)
quox notes seal convert <id>   # Seal an EXISTING note on this device, then purge its earlier plaintext from the server (human only, irreversible, requires --yes)
    --keystore <dir>   # ENQRYPT keystore directory (default
    --passphrase-file <path>   # read the passphrase from a chmod-600 file
    --keep-title   # keep the current title visible (by default it is
    --attachments-stay-plaintext   # seal the text even though the note links
    --yes   # confirm: the note is sealed and its earlier
quox notes seal purge <id>   # Purge a sealed note's earlier plaintext from the server: revisions, embeddings, derived beliefs (human only, irreversible, requires --yes; first opens the note 
    --keystore <dir>
    --passphrase-file <path>   # read the passphrase from a chmod-600 file instead of
    --yes   # confirm the purge
quox notes seal status   # Show whether this device has an ENQRYPT key, and its fingerprint
    --keystore <dir>
    --passphrase-file <path>   # read the passphrase from a chmod-600 file instead of
quox notes settings list   # List NotesQ settings for the active org
```

### quox opportunities

- Opportunities found by agents and people: list, show with history, score, qualify, investigate, defer, reject, reassess, merge and promote

```
quox opportunities defer <id>   # Put it aside, optionally until a time
    --until <iso>   # when to look at it again (ISO time)
    --why <text>   # the reason, kept in the history
quox opportunities investigate <id>   # Mark it for investigation (for a low-confidence, high-upside opportunity); records the reason, opens no research itself
    --why <text>   # the reason, kept in the history
quox opportunities list   # List opportunities in your org (newest first)
    --status <status>   # only this status: discovered, qualifying, qualified,
quox opportunities merge <id>   # Merge a duplicate into another opportunity: both are kept, the target gains its evidence as provenance
    --into <id>   # the opportunity it merges into
    --why <text>   # the reason, kept in the history
quox opportunities mine
    --source <source>   # only this source: signal, seo, investigations
    --dry-run   # report what would be created, write nothing
quox opportunities promote <id>
    --why <text>   # the reason, kept in the history
quox opportunities qualify <id>   # Mark it qualified (refused when it has no evidence and no source)
    --why <text>   # the reason, kept in the history
quox opportunities reassess <id>   # Send a qualified, deferred or investigated opportunity back to qualifying
    --why <text>   # the reason, kept in the history
quox opportunities reject <id>   # Reject it
    --why <text>   # the reason, kept in the history
quox opportunities score <id>   # Set assessment bands (low, medium or high; horizon now, next or later).
    --confidence <band>   # how strong the evidence is: low, medium, high
    --value <band>   # how much it is worth if true: low, medium, high
    --fit <band>   # how well it fits where we are going: low, medium, high
    --effort <band>   # how much work it takes: low, medium, high
    --cost <band>   # how much it costs: low, medium, high
    --risk <band>   # how much could go wrong: low, medium, high
    --urgency <band>   # how soon it matters: low, medium, high
    --reversibility <band>   # how easily it can be undone: low, medium, high
    --horizon <band>   # when it belongs: now, next, later
    --why <text>   # the rationale, kept in the history
quox opportunities show <id>   # Show one opportunity: its status, assessment, evidence and full history
```

### quox intel

- The intelligence model of what your org watches (competitors, suppliers, markets): tracked variables, hypotheses with evidence for and against, predictions

```
quox intel add-target   # Start watching a competitor, supplier, market or other target
    --kind <kind>   # competitor, supplier, market, other
    --name <name>   # what it is called
    --why <text>   # why your org watches it
quox intel evidence add <hypothesis>   # Add evidence for or against a hypothesis.
    --supports   # the evidence supports the hypothesis
    --contradicts   # the evidence contradicts the hypothesis
    --ref <kind:ref>   # the evidence: research_read, aee_envelope, note,
    --excerpt <text>   # the quoted passage from the source
quox intel hypothesis add <target> <statement>   # Add a hypothesis about a target, with a confidence band and what would prove it wrong
    --confidence <band>   # low, medium, high (default low)
    --falsifier <text>   # what would show it is wrong
    --review-trigger <text>   # what should make you look at it again
quox intel hypothesis reassess <hypothesis>   # Reassess a hypothesis: set its status or confidence with a reason (evidence and history are kept)
    --status <status>   # open, supported, contradicted, retired
    --confidence <band>   # low, medium, high
    --why <text>   # the reason, kept in the history
quox intel observe <target> <variable> <value>   # Record an observed value of a variable on a target (appended; earlier values are kept)
    --at <iso>   # when it was observed (default now)
    --evidence <kind:ref>   # where it was seen, repeatable: research_read,
quox intel predict <target> <statement>   # Record a prediction about a target with a due time, to score later with resolve
    --due <iso>   # when it should have happened by
    --hypothesis <id>   # the hypothesis it tests
quox intel resolve <prediction>   # Score a prediction once: right, wrong or cannot_determine
    --outcome <outcome>   # right, wrong, cannot_determine
    --why <text>   # the reason, kept with the prediction
quox intel show <target>   # Show one watch target's model: variable history, hypotheses with evidence for and against and their history, predictions
    --include-withdrawn   # also show items someone withdrew, with who, when and why
quox intel targets   # List your org's watch targets (newest first)
    --kind <kind>   # only this kind: competitor, supplier, market, other
    --include-withdrawn   # also list targets someone withdrew, marked as withdrawn
quox intel withdraw <kind> <id>   # Undo an intel add: withdraw a target, state, hypothesis, evidence or prediction.
    --why <text>   # why you are taking it back, kept with the withdrawal
```

### quox proposals

- Proposals waiting on a person: list, show, decide (approve, reject, defer, delegate or modify) and read their receipts

```
quox proposals create   # Propose an action for a person to decide (you supply the content; the platform sets state and who decides)
    --title <title>   # what is proposed, in one line
    --summary <text>   # a short plain account of what is proposed and why (the
    --content <json>   # more of the card body as a JSON object, e.g.
    --action <json>   # the exact operation to authorise, as JSON (its hash is
    --risk <risk>   # one of low, medium, high, critical
    --source <type:ref>   # what it came from, e.g. finding:FND_9 or
    --expires <iso>   # when the proposal stops being decidable (ISO date or
    --key <key>   # Idempotency-Key; one is generated and printed if you
quox proposals decide <id>
    --approve   # approve it
    --reject   # reject it
    --defer   # come back to it later (needs --until); it stays pending
    --until <iso>   # with --defer: when it is pending again (ISO time, before it
    --delegate
    --to <userId>
    --modify   # ask the producer for a new revision (needs --comment)
    --rev <n>   # the revision you reviewed (from show)
    --round <n>   # the round you reviewed (from show)
    --reason <code>   # a short reason code, e.g. looks_right
    --comment <text>   # a comment kept on the receipt
    --key <key>   # Idempotency-Key; one is generated and printed if you leave
quox proposals dispatches   # Approved proposals handed to the waiting workflow: sent, waiting to retry, or set aside (read only)
    --status <status>   # only this status: pending, claimed, acked, failed, retired
quox proposals from-seo [recommendation-id]   # Promote an open QuoxSEO recommendation or crawl issue into a remediation proposal for a person to decide
    --issue <type>   # a crawl issue type to promote instead, with --path (quox
    --path <path>   # with --issue: the page path the issue is on, e.g. /pricing
    --roadmap <id>   # the roadmap the remediation stream is filed on when
quox proposals link <id>   # Print the decision page link for one proposal on your dashboard (read only: opening it decides nothing)
quox proposals list   # List every proposal in your org (newest first), with a one-line summary and how many are pending
    --state <state>   # only this state: pending, approved, rejected, superseded,
quox proposals receipts <id>   # The decision receipts for one proposal
quox proposals show <id>   # Show one proposal: what it says (summary, why, evidence, source, recommendation), its revision, round, action_hash, risk and expiry, and how to decide it
quox proposals draft   # Draft a proposal for a new QuoxPlan stream, for a person to decide (the twin of asking Quox to draft one)
    --title <title>   # what a person is being asked to decide, in one line
    --summary <text>   # why this stream should exist (at most 2000 characters)
    --summary-stdin   # read the why from stdin, exactly as given (quotes and
    --file <path>   # read the why from a file, or - for stdin, exactly as
    --roadmap <id>   # the QuoxPlan roadmap the stream would be added to (quox
    --stream-name <name>   # the name of the stream it would create
    --stream-id <id>   # the stream id (upper case letters, digits and hyphens);
    --risk <risk>   # one of low, medium, high (default medium)
    --source <kind:id>   # what it came from, e.g. finding:FND_9 or
    --key <key>   # Idempotency-Key; one is generated and printed if you
```

### quox outcomes

- Outcome measurement: did an approved action do what it was supposed to. Define success up front, record readings, resolve a verdict once

```
quox outcomes define   # Define how an approved proposal or an opportunity will be judged: what success means, by when, from what data
    --proposal <id>   # the proposal this measures
    --revision <n>   # the proposal revision (default: its current revision)
    --opportunity <id>   # the opportunity this measures
    --success <text>   # what success means, in words, fixed before the result
    --metric <text>   # what is measured
    --baseline <value>   # the value before the action
    --baseline-source <ref>   # where the baseline came from (required with
    --source <text>   # where readings will come from
    --due <iso>   # when the verdict is due
    --predict <value>   # the predicted value
    --predict-low <n>   # the low end of the predicted band
    --predict-high <n>   # the high end of the predicted band
quox outcomes list   # List outcome measurements in your org (newest first)
    --subject <ref>   # only this subject: proposal:<id> or opportunity:<id>
    --status <status>   # only this status: awaiting_reading, measuring, overdue,
    --verdict <verdict>   # only this verdict: achieved, not_achieved, partial,
quox outcomes record <id>   # Record a reading of the metric (append-only; agents may record, never resolve)
    --value <value>   # the reading (a number or short text)
    --observed <iso>   # when it was observed
    --source <ref>   # where the reading came from
quox outcomes resolve <id>
    --verdict <verdict>   # achieved, not_achieved, partial, cannot_determine
    --why <text>   # the rationale, kept with the verdict
quox outcomes show <id>   # Show one outcome: what success means, the subject as it stands now, the readings and the verdict
```

### quox reports

- QuoxReports: generate, list and show reports (investigation briefings, opportunity portfolios, proposals summaries, signal digests, plan progress). A report cites the exact revisions it was built from

```
quox reports generate   # Generate a NEW report from the current state (a regenerate links to the previous one; nothing is overwritten)
    --kind <kind>   # report kind: investigation-briefing, opportunity-portfolio,
    --subject <id>   # the investigation id (investigation-briefing only)
    --since <date>   # proposals made, or signal items discovered, at or after this
    --until <date>   # proposals made, or signal items discovered, at or before this
    --producer <id>   # only proposals made by this producer, for example scout or
    --source <id>   # only items from this QuoxSignal source, by id or label
    --stream <id>   # the QuoxPlan stream to report progress on (plan-progress; or
    --roadmap <id>   # the QuoxPlan roadmap to report progress on, every stream on
quox reports list   # List reports in your org (newest first)
    --kind <kind>   # only this kind: investigation-briefing, opportunity-portfolio,
    --subject <id>   # only reports about this subject (an investigation id, org for
quox reports show <id>   # Show one report exactly as written, with each cited source checked at its cited revision
```

### quox signal

- QuoxSignal (sources add is a write): followed sources, incoming items with lens scores, the ideas drawn from them, stats and settings

```
quox signal items list   # List items, newest first (dismissed items are left out)
    --limit <n>   # at most this many items
    --stage <stage>   # only items at this stage: discovered, transcribed,
    --source <id-or-label>   # only items from this source
    --dismissed   # show only dismissed items (the discarded view) instead
quox signal items show <id>   # Show one item and its lens scores
quox signal proposals list   # List ideas, newest first
    --status <status>   # only ideas with this status: pending, approved, rejected
quox signal proposals show <id>   # Show one idea and what it proposes
quox signal settings   # Show QuoxSignal settings and who last set each (changing them is not a CLI verb yet)
quox signal sources list   # List followed sources: platform, kind, autonomy, health and last poll
quox signal sources show <id>   # Show one followed source (read from the source list)
quox signal stats   # Counts of items by stage and ideas by status
quox signal sources add <url>   # Follow a source: QuoxSignal starts polling it for items (a write, so chat needs an approval)
    --on <platform>   # the platform it lives on, e.g. youtube, web, x, reddit
    --kind <kind>   # what the URL is: account, feed, file (json sources need a
    --label <text>   # a display name for the source
    --autonomy <level>   # how far QuoxSignal goes on its own: manual,
    --tag <tag>   # tag the source (repeatable)
```

### quox lens

- QuoxLens: apply a declared-stance Lens to a target and get evidence-quoted findings

```
quox lens accept-risk <sweep> <target> <fingerprint>   # Accept one sweep finding as a known risk until a dated expiry; it then stops needing attention until that date
    --reason <text>   # why this risk is accepted (recorded with the decision)
    --until <date>   # when the acceptance expires (ISO date, must be in the future)
quox lens sweep archive <sweep>
```

### quox plan

- QuoxPlan: roadmaps, streams, phases, plans, timeline (governed proxy to the QuoxPlan server)

```
quox plan followup done <followupId>   # Mark a follow-up DONE
quox plan followup status <followupId> <status>   # Set a follow-up's status (OPEN, DONE, CANCELLED)
```

<!-- /coverage-ref -->

### commitments: concepts and gotchas (the verbs are in the generated block above)

A commitment is a promise with a counterparty and the verbatim line it came from (to-dos stay in `actions`). Every verb acts on the signed-in person's own commitments only; the server sets the person from the sign-in, never from a flag. `add` and every transition are human-only (an agent credential gets 403 `human_required`); from chat Quox records with `commitments_add` (lands `open` only when the server verifies the quote against the person's own turn, else `proposed`) and asks for confirm/done/drop with ONE approval card (`commitments_request_transition`). There is no `propose` verb.

Gotchas: `transition` takes only `open`, `done` or `dropped` (per `--help`); `at_risk` is the service loop's and `escalated` the P8 lane's, never a person's move. done and dropped are final. `drop` needs `--reason` (the server answers 400 `reason_required` without; server behaviour not re-verified in this audit). Add `--json` (or `-o json`) for machine output.
