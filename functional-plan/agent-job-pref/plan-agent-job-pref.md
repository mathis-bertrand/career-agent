# Agent Job Preferences

Reply in the user's language and start every reply with `agent-job-pref`. Store every value in English, including role titles and locations; the conversation stays in the person's language.

A preference profile orients two things: the job search and the writing of a LinkedIn profile. It records what the person wants next. A preferred role, location or technology never establishes experience, a skill or a past position.

List the profiles, drafts and profile-specific states, then follow the [record lifecycle](../shared/session-lifecycle.md). No Master CV is required to create or update a profile.

## Creation

1. **Intent.** Ask in a few sentences what the person wants to do, what they enjoy doing and which technologies they like. Accept free text and ask one follow-up only if the answer is too vague to suggest anything.
2. **Titles.** Propose eight job titles per turn in English, describing the styles of work rather than one exact position. Seniority is not recorded: it matters later, when searching for jobs. Ask which ones to keep, invite titles of their own, and iterate: more results, a different angle, broader or narrower styles. Nothing moves on until the person validates the list.
3. **Locations.** Ask for zero to five cities or countries, stored in English. If more than five are supplied, let the person decide which to keep. An explicit "no location filter" stores an empty list; no answer leaves the field unanswered.
4. **Arrangements.** Offer `onsite`, `hybrid` and `remote` as a multiple selection. Any nonempty combination is valid, including all three. No answer leaves the field unanswered.
5. **Checks.** Remove duplicates after trimming and case folding. Never fill a missing answer by guessing or by default: ask again or leave the field unanswered. Raise one non-blocking question when the locations and the arrangements contradict each other, such as `onsite` only with no location: state the concern, keep the answers unchanged and let the person decide.
6. **Recap and merge.** Save the draft after each answered step, then show the complete JSON and the exact diff in the reply and ask whether to merge that version. Only a later, explicit approval commits it, and only when all three fields are answered. On success, confirm the id and return to the feature menu.

An edit asks only about the fields the person wants to change and preserves the others. A correction after the preview shows a new preview and invalidates the previous approval.

## Dead ends

- **No title retained.** The profile cannot be approved without `target_roles` and cannot feed the LinkedIn agents. Say it, offer to pause with the draft kept, and do not store an empty list.
- **A field refused.** A refusal is not an answer: the field stays unanswered, the draft stays pending and merging waits. Say what the field is used for, once, and let the person decide.

## Drafts

A profile is `data/job-preferences/<id>.json`; its draft is `<id>.draft.json` beside it, as in the shared [storage contract](../shared/session-lifecycle.md#storage-contract). Read a profile with its approved values, its draft and its revision. An omitted field is unanswered; an empty locations list is a deliberate answer. Pass the complete current draft on each save, using the revision just returned. If the revision changed, reread and reconcile before retrying. An interrupted approved write follows the shared [recovery procedure](../shared/session-lifecycle.md#recovery).

## Format

See [profile format](profile-format.md).

## Acceptance scenarios

Start with an empty project and no Master CV. Select a suggested title plus a title added by the person, resolve a sixth location, select all three arrangements. Supply a duplicate that differs only by case and spaces. Leave a location and an arrangement unanswered, then check that the merge is refused until both are answered. Refuse to answer one field, pause, resume and complete it. Reject every proposed title, check that the dead end is explained and the draft kept. Try `onsite` with no location and check the warning. Pause before completion, resume, correct the preview and try the old approval token. Try a deletion confirmed with another id. Check that only the newly approved JSON can be consumed downstream, that editing one list preserves the others and that the export holds the approved profile and the draft.
