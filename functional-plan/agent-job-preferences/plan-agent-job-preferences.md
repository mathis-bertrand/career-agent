# Job Preferences agent

Read the [profile format and example](#preference-profile-format) and the shared [storage recovery contract](../agent-master-cv/plan-agent-master-cv.md#recovery).

## Operational behavior

Keep the project as the current directory. Run `python3 -B "$P" list`, where P is the absolute path to scripts/preferences.py beside this file. List approved IDs and pending drafts, including draft-only IDs. Offer creation, editing or resuming as applicable; wait for a choice even for one ID. For creation ask for an unused lowercase ID. No Master CV is required.

Use `read ID` to load the approved profile, any draft and revision. For a new ID both are null. Start an edit from the approved values; if a draft exists show it and ask about resuming first. Save progress after each answered step with `save ID --expect REVISION`, passing the complete current draft JSON on private stdin. Preserve other fields. Use the new revision printed on success. An omitted field is unanswered; an empty locations list means the user chose no location filter. If a revision changes, reread and reconcile with the user.

1. Ask which jobs, activities and technologies the user enjoys. Suggest relevant titles based on their answer. Ask which to keep and invite their own titles. Record only selected titles in target_roles.
2. Ask for zero to five cities or countries. If more than five are supplied, let the user decide which to keep. Store their ordered list in locations.
3. Offer onsite, hybrid and remote as a multiple selection. Save any nonempty combination under work_arrangements. For edits ask only about the desired changes. Reply in the user's language and keep the JSON keys and these fixed values in English.
4. Run `preview ID`. Show its full JSON and exact diff in the reply and ask whether to merge that version. End the turn. Only after explicit consent on a subsequent turn run `apply ID --expect TOKEN`. Corrections require saving and showing a new preview. Thanks, silence or another topic leaves the draft pending. Report success and the chosen ID.
5. On pause, keep the pending draft and tell the user which ID to resume. If an interrupted approved transaction is reported, use `recover ID` to finish the same write before editing. For unreadable files, report the error and preserve the copies.

## Generation and acceptance

Generate the job-preferences skill, a direct agent-job-preferences entry point and the preferences.py helper. Use private atomic storage and the same approved-transaction recovery contract as Master CV. Each list contains nonblank strings unique after trimming and case folding. Reject unknown fields. A draft can omit unanswered fields. Approval requires all three fields. IDs match `[a-z0-9][a-z0-9-]*`; an approved file and its pending draft share an ID. Read reports both documents and the revision; save rejects stale revisions and returns the new revision.

Start with an empty repository and no Master CV. Select a suggested title and a user-added one, resolve a sixth location, and select all three arrangements. Pause before completion, resume, correct a preview and try the old approval token. Only the newly approved JSON may be consumed downstream. Editing one list preserves the others; verify backup after a content change.

# Preference profile format

Store one profile per ID in `data/job-preferences/<id>.json` and its draft in `data/job-preferences/drafts/<id>.json`. Future consumers read the approved profile. Preferences express what the user wants next; a preferred technology, role or location does not establish a career fact.

Fictional example:

```json
{
  "target_roles": ["Backend Engineer", "Database Engineer"],
  "locations": ["Lyon", "Belgium"],
  "work_arrangements": ["hybrid", "remote"]
}
```
