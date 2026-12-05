# Storage and recovery

Each archive id has four files under the project root (`data/master-cv` by default): `<id>.json` approved, `<id>.draft.json` pending draft, `<id>.json.bak` previous approved master, `<id>.txn` journal of an approved transaction. Shared invariants — revisions, tokens, exclusive creation, atomic private writes, directory lock — are in [the record lifecycle](../shared/session-lifecycle.md#storage-contract).

The helpers run on a local POSIX filesystem with advisory locks and atomic rename, without third-party dependencies. Supplied sources stay under `data/sources/`, local exports under `data/exports/`, or in private paths outside the repository.

## Draft sessions

Reading an id returns the master hash, the draft revision (or `absent`) and the pending draft.

- A draft with no approved master is an orphan: list it as such and offer the three outcomes from [the record lifecycle](../shared/session-lifecycle.md#list). Never merge an orphan.
- A revision mismatch means another edit was saved: reread and reconcile with the person before retrying.
- Unrelated entries are preserved.
- An ordinary draft uses any subset of the ten sections: fiches and achievements match by id, languages by exact name, plain lists add distinct items.
- A null, a blank string or an empty container in an ordinary draft preserves the established value. Clearing is always explicit, through an edit group below.
- A new metric adds a full observation; correcting an existing metric uses an explicit replacement.

Facts are validated with the person separately from saving draft wording. Personal values never travel through shell arguments or logged output.

## Preview and apply

A preview selects part or all of the draft and prints the exact diff plus a token. Selectors are a fiche id, `/section`, `personal:phone`, `skills:tools`, `languages:French`, `interests:Climbing`, `clear:personal.phone` or `edit:group-id`; selecting a fiche includes its achievements, and omitting selectors reviews the whole draft. An empty or unmatched selection fails.

The token covers the master, the draft, the paths, the selection, the result and the remainder. Applying requires that token and a later explicit approval, so a change to any of them forces a new preview. Warnings need interpretation; new or changed errors block writing; unchanged old errors stay visible for repair. The success message reports whether a draft remains. Two concurrent applications of one preview must not both consume the draft.

## Clear, remove, move or rename

A deliberate deletion, a precise list correction or a linked migration uses a draft-only edit group built from the current master hash and JSON Pointer paths, with zero-based indices and `~0`/`~1` escapes. The id at each index is checked first. `clear:personal.phone` is shorthand for such a group.

- Removing a fiche also resolves its dependent links in the same group.
- Moving an achievement targets an existing achievements array.
- Renaming an id exceptionally replaces that id and every referring `origin.id` and `related_ids`, in the draft as well.
- Group operations run in order, before ordinary additions.
- A stale base hash requires rechecking each path; never merely refresh the hash.

## Delete an archive

Deleting an archive removes the approved file, the pending draft and `<id>.json.bak`, after the gate in [the record lifecycle](../shared/session-lifecycle.md#delete). An older export or a copy outside the project may still hold the same personal history; report what was removed and what may remain. Clearing the archive instead leaves the previous value in its backup.

## Recovery

For an unreadable or structurally invalid file, identify the error and preserve all copies. A backup can be validated on its own. Restoring a verified copy or preparing a repair needs approval.

An interrupted approved transaction is reported as `[recovery required]`. Leave the master, backup, draft and transaction journal together, then follow the shared [recovery procedure](../shared/session-lifecycle.md#recovery): show the journal's diff, take a new preview if that diff is not displayed, finish the same transaction idempotently, and stop on an external edit or an I/O failure.

## Handoff

On an ephemeral host, write the shared [record export](../shared/session-lifecycle.md#export) to a new private destination: one JSON file holding the approved archive and any pending draft. Return that file to its owner. On return, validate its shape, write the approved part to `<id>.json` and the draft to `<id>.draft.json` in a fresh private project directory, list the ids and ask which one to resume. The backup and the transaction journal stay local; they can contain personal history.

## Implementation checks

Listing an absent root reports no archive. Creation is exclusive: a second writer of the same id fails with a message. Validation reports per-entry coverage as stub, partial or documented, and accepts optional fields in existing archives. It rejects duplicate keys, non-finite numbers, unknown fields, duplicate or malformed ids, wrong reference types, unresolvable `origin.id` and `related_ids`, impossible calendar dates, a `project_type` that contradicts its `origin`, and a metric without a valid `method`. It warns about a missing skill label or an insufficiently qualified metric. Skill categories are validated by the pattern `^[a-z][a-z0-9_]*$`, so a genuinely different family can be added.
