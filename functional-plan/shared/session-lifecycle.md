# Managed record lifecycle

Shared by the agents that keep one JSON record per id: Master CV and Job Preferences. Agents that store nothing, such as the LinkedIn writing and audit agents, do not use it.

## List

Show every available id with a one-line state: how complete it is, how many entries it holds and whether a draft is pending. List the ids even when there is only one, and say when there is none.

An orphan draft has no approved record. List it as its own state and offer three outcomes: adopt it as a new record after confirmation, inspect it without merging, or delete it after confirmation. Never merge an orphan.

## Menu

Ask one question: modify a record, create one, delete one or return to `agent-root`. Wait for the answer. A request that already names the action ("create my master CV") answers it.

## Create

Ask for an unused id matching `[a-z0-9][a-z0-9-]*`; an id becomes a file name, so no dot, slash or leading hyphen. Then ask the agent-specific questions listed in its plan. Never ask again for a value already known. An unanswered value stays unanswered; it is not a value the agent knows.

## Modify

Show the record's state, summarize it, mention any pending draft, and ask what to resume. Start an edit from the approved values, never from a draft, unless the person chooses to continue that draft or adopt an orphan.

## Delete

Deleting a record erases its approved file, its pending draft and its internal backup. Before anything is removed:

1. state which id will be deleted and what it contains, pending draft included;
2. offer an export first;
3. ask for an explicit confirmation that names the id.

Only a later turn that confirms that same id removes the files. A confirmation naming another id deletes nothing: restate the target id and ask again. Nothing is deleted while a transaction is waiting for recovery; resolve it first. A backup outside the project, an older export or a copy elsewhere can still hold the same personal history: say so, and discuss their disposition if the person asks for a full erasure.

A request to empty the record, remove one entry or start over from scratch is not a deletion. Keep the id and treat it as a draft change.

## Drafts and merge

Save progress in a draft. Before anything reaches the approved file, show the result in the conversation and ask; merge only on a later turn where the person explicitly approves what was displayed. The canonical pause rule: a pause, a switch of agent, thanks, silence or a new topic leaves the draft pending. When a draft exists, tell the person which id resumes it.

## Storage contract

- Files: `<id>.json` approved, `<id>.draft.json` pending draft, `<id>.json.bak` previous approved record, `<id>.txn` journal of an approved transaction.
- The draft file holds `{revision, base, document}`: `revision` is the token returned by the last save, `base` the hash of the approved record it derives from, `document` the complete candidate record.
- The journal holds `{operation_id, base, selection, preview_token, result, remainder}`: what was approved, and what is left in the draft afterwards.
- Every write is atomic and private, guarded by a shared directory lock.
- A save that expects an outdated revision fails and requires a reread.
- A preview carries a token covering the record, the draft, the selection and the result. Applying requires that token and a later explicit approval. Two concurrent applications of one preview must not both consume the draft.
- Creation is exclusive: a second writer of the same id fails with a message, never overwrites.

Agents may add details, never relax these invariants. Master CV specifics are in [its storage contract](../agent-master-cv/storage-and-recovery.md).

## Recovery

An interrupted approved transaction is reported as `[recovery required]`. Keep the record, backup, draft and journal together. Show the journal's diff before finishing it: if that exact diff is not displayed in the conversation, take a new preview and get a new approval. Finishing is idempotent and checks the current bytes before replacing anything; an external edit or an I/O failure means keeping every file, resolving the conflict or freeing space, and stopping.

The same procedure applies to every record type, whether or not its plan repeats it.

## Export

A record export is one private JSON file: `{id, schema_version, approved, draft}` where `draft` is null when none exists. Use it for the deletion gate and for a handoff, always to a new private destination. It contains personal history; keep it local and delete it when the person asks.

## Return to agent root

Hand the session back to `agent-root`, keep any pending draft and tell the person which id to resume.
