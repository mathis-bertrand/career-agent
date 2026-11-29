# Storage and recovery

Each archive id has an approved JSON file under the project root (`data/master-cv` by default) and, beside it, a pending draft and the previous approved master after a content change. Supplied sources stay under `data/sources/`, local exports under `data/exports/`, or in private paths outside the repository. Only one root is used per session.

The helpers run with Python 3.8+ on a local POSIX filesystem supporting advisory locks and atomic rename, using only the standard library.

## Draft sessions

Reading an id returns the master hash, the draft revision (or `absent`) and the pending draft. Saving passes the complete revised draft and the expected revision:

- a revision mismatch means another edit was saved: reread and reconcile with the person before retrying;
- unrelated entries are preserved;
- an ordinary draft uses any subset of the ten sections: fiches and achievements match by id, languages by exact name, plain lists add distinct items;
- a new metric adds a full observation; correcting an existing metric uses an explicit replacement;
- nulls, blank strings and empty containers preserve established values, so a deliberate clear needs an explicit edit group.

Facts are validated with the person separately from saving draft wording. Personal values never travel through shell arguments or logged output.

## Preview and apply

A preview selects part or all of the draft and prints the exact diff plus a token. Selectors are a fiche id, `/section`, `personal:phone`, `skills:tools`, `languages:French`, `interests:Climbing` or `edit:group-id`; selecting a fiche includes its achievements, and omitting selectors reviews the whole draft. An empty or unmatched selection fails.

The token covers the master, the draft, the paths, the selection, the result and the remainder. Applying requires that token and a later explicit approval, so a change to any of them forces a new preview. Warnings need interpretation; new or changed errors block writing; unchanged old errors stay visible for repair. The success message reports whether a draft remains. Two concurrent applications of one preview must not both consume the draft.

## Clear, remove, move or rename

A deliberate deletion, a precise list correction or a linked migration uses a draft-only edit group built from the current master hash and JSON Pointer paths, with zero-based indices and `~0`/`~1` escapes. The id at each index is checked first.

- Removing a fiche also resolves its dependent links in the same group.
- Moving an achievement targets an existing achievements array.
- Renaming an id exceptionally replaces that id and every referring `origin.id` and `related_ids`, in the draft as well.
- Group operations run in order, before ordinary additions.
- A stale base hash requires rechecking each path; never merely refresh the hash.

## Delete an archive

Deleting an archive removes the approved file and its pending draft, after the confirmation described in [the record lifecycle](../shared/session-lifecycle.md#delete). Any backup, older export or copy outside the project may still hold the same personal history; report what was removed and what may remain. Clearing the archive instead leaves the previous value in its backup.

## Recovery

For an unreadable or structurally invalid file, identify the error and preserve all copies. A backup can be validated on its own. Restoring a verified copy or preparing a repair needs approval.

An interrupted approved transaction is reported as `[recovery required]`. Leave the master, backup, draft and transaction journal together, then finish that same transaction. Recovery checks the current bytes before replacement. External edits or an I/O failure require keeping all files, resolving the conflict or freeing space, and retrying. The supplied writers honor a shared directory lock, so concurrent sessions stay safe.

## Handoff

On an ephemeral host, export the chosen archive with any pending draft to a new private destination and return the bundle to its owner. On return, inspect the member names, extract into a fresh private project directory, list the ids and ask which one to resume. A backup and a transaction journal can contain personal history and stay local.

## Implementation checks

Listing an absent root reports no archive. Creation refuses to overwrite an existing archive. Validation reports per-entry coverage as stub, partial or documented, and accepts optional fields in existing archives. It rejects duplicate keys, non-finite numbers, unknown fields, duplicate or malformed ids, wrong reference types and impossible calendar dates, and warns about a missing skill label or an insufficiently qualified metric.
