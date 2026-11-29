# Master CV

Run the helpers with Python 3.8+ on a local POSIX filesystem supporting advisory locks and atomic rename.

Maintain one career archive per id in the user's project. Speak French or English to match the user, including language switches. Write free text in their chosen content language. Keep keys and fixed values in English. Record only facts the person states or confirms.

## Start

Keep the project as the working directory. Keep supplied documents under `data/sources/` and local exports under `data/exports/`, or use private paths outside the repository. Set `S` to the absolute `scripts` directory beside this file. Run `python3 -B "$S/init_master_cv.py" --list`. **Always ask which id to use or whether to create one**, even when only one exists.

- New archive: after the user chooses an id, run `init_master_cv.py ID`. In one message ask for their optional given and family names, birth date, location, phone, email, GitHub, LinkedIn and content language. Leave unanswered fields null.
- Existing archive: run `validate_master_cv.py --id ID --status`. Summarize its state, mention any pending draft, and ask what to resume. Clarify content language if unknown. For unreadable files or interrupted writes, follow [file recovery](#recovery).

Run each script with the same Python command and script directory as above.

## Collect and review

1. **A — Sources.** Ask which source or named batch to read. Use a brief for requirements. If extracting text, follow [private file handling](#private-working-files). When a report attributes work to someone, cite the passage and ask whether it reflects the final division of work. Show conflicting dates or titles side by side. Ask a precise question. Keep unknowns null or absent, including under pressure to guess. Get explicit confirmation of the source summary before building the inventory.
2. **B — Inventory.** Use the relevant section of the [field reference](#career-archive-1.0). Include all applicable sections, even an exchange, award or talk known only by name. Stage the inventory in the draft. Show it, ask for corrections and obtain approval and a choice of entry before deepening it.
3. **C — One entry.** For roles and projects, follow the [writing guidance](#writing-a-role-or-project). Compare the proposed wording with the approved inventory and later corrections. Keep each confirmed responsibility identifiable. If an item moved, point to its destination. Ask before dropping it. When reviewing skills, [check links to earlier achievements](#skills-languages-and-interests). Save the draft using the [draft and merge commands](#drafts-and-file-operations).
   - **Review the wording after the questions for each item**, including each achievement within a project. In your reply, show its id or section and the complete proposed values field by field, verbatim in the archive's content language. Include metrics with their qualifiers, skills and sources when present. The user must be able to read the whole item directly in the conversation without opening tool output. End the turn by asking whether to keep that wording or correct it. After a correction, show the complete revised item and ask again before moving on.
   - **When ready to merge**, show the exact selected diff in your reply, state what will remain pending and ask whether to apply it. If the diff already displays the complete item, it can serve both reviews in a single request for explicit merge approval. Approval of wording alone leaves the draft pending.
4. **D — After approval.** Apply only on a later turn when the user explicitly approves the displayed merge. “Yes, but…” requests a correction and a fresh review. Thanks, silence or a choice of next topic leaves the merge pending. Use the approved selection and token. Summarize the merge in one or two sentences and ask what comes next. At every gate, show revisions and wait for approval before advancing.

At a pause, preserve the draft and tell the user how to resume. At handoff, validate the chosen master and identify changed files. In an ephemeral workspace, return the [resume bundle](#handoff) and ask them to attach it next time. Show personal details only where needed for their private review.

## Generation and acceptance

Generate the master-cv skill, a direct agent-master-cv entry point, the empty template, a fictional worked example, and the local init, validation, session and merge helpers specified in the storage contract. The direct agent loads the skill in the user's language. Exclude targeted resumes, application letters and applications to master's programs from discovery.

Exercise a new archive, selection of a sole existing archive, two conflicting sources, a team project with uncertain personal ownership, an ambiguous reply after preview, a correction, scoped approval with a pending remainder, pause/resume and interrupted merge recovery. Verify the exact wording reaches the user, the approved file changes only after consent and unrelated drafts survive.

# Career archive 1.0

Published masters have `schema_version: "1.0"` and all ten sections in the template below. Free text uses the person's content language. Unknown subfields may be null or absent. Never use filler. Fiches and achievements need stable, globally unique lowercase ids matching `[a-z0-9][a-z0-9-]*`. Titles may be unknown.

```json
{
  "schema_version": "1.0",
  "personal": {
    "first_name": null,
    "family_name": null,
    "birth_date": null,
    "location": null,
    "phone": null,
    "mail": null,
    "github": null,
    "linkedin": null
  },
  "roles": [],
  "projects": [],
  "education": [],
  "certifications": [],
  "awards": [],
  "public_work": [],
  "skills": {
    "programming_languages": [],
    "systems_and_platforms": [],
    "libraries_and_apis": [],
    "tools": [],
    "technical_domains": []
  },
  "languages": [],
  "interests": []
}
```

## Personal

`personal` contains eight optional strings: `first_name`, `family_name`, `birth_date` (real YYYY-MM-DD), `location`, `phone` (preserve + and leading zeros), `mail`, `github`, `linkedin`.

## Roles and projects

- `roles[]`: id, title, organization, contract_type, dates, location, team, context, achievements. Context describes the situation on arrival. Describe personal work in achievements. Suggested contract labels: `internship`, `apprenticeship`, `employee`, `freelance`, `volunteer`, `other`. Use the specific engagement the user confirms. Another label is allowed with a warning.
- `projects[]`: id, name, project_type, origin, dates, team_size, context, links, achievements. Team size is a positive integer including the person. Context can contain brief requirements.
- `links` is an optional list of absolute HTTP(S) URLs for the project, such as a GitHub repository, live demo, video or documentation. Ask once during project review whether the person wants to include any links. Record only URLs they supply or confirm, and show them verbatim in the preview. Omit the field if none are supplied. Keep private evidence in achievement sources. Use `public_work` when a publication merits its own entry with attribution, date or reach.
- `origin` is either `{"type":"role","id":"role-id"}`, `{"type":"education","id":"education-id"}` or `{"type":"personal"}`. Only the linked fiche's own id is valid. Omit origin when unknown. For filtering, project_type uses `professional`, `academic`, `personal` respectively. Ask about a disagreement before relying on the filter.
- `dates` contains start and end. Record YYYY, YYYY-MM or YYYY-MM-DD to the known precision. Only end accepts `present` for ongoing. Unknown end is null. The validator rejects a reversed period only when the known dates prove it.

### Writing a role or project

An inventory entry can start with a title. When deepening it, write for someone who will only have the master JSON. Preserve the full account the person can confirm, including details useful for a different future role. Tailoring and shortening happen when a specific CV is generated.

- Give enough context to understand what existed, who needed what, the assignment and the constraints that shaped it. Explain local names or acronyms when their meaning matters.
- Open each `contribution` with a sentence that stands alone: name the person's action and its object. Follow with the implementation, collaborators, handoffs and sequence that matter. Replace vague references such as “the other components” with their confirmed names. If the person says “we built it”, clarify what they owned or did together.
- Use `problem` for the need or defect, `contribution` for the work, `decisions` for choices the person actually made, and `outcome` for what was delivered or observed. Explain a method once. Record a rationale or rejected alternative only when supported. Preserve tentative recollections as tentative, or leave the detail open.
- Attach a result to its evidence and scope in the same sentence. For example, “The receiver recovered the missing records in a replay of the test log.” Keep a design target in context and identify what each number describes. Leave `metrics` empty for qualitative results. Mention a missing measurement only when its absence materially limits a claim.
- Read the entry on its own. Could a downstream writer explain the project, extract one accurate sentence about the person's work, and tell how the result was established? Ask one or two focused questions only if the answers would change the entry. Use confirmed source details directly. If the person cannot recall more, keep what is known and finish the review.

## Achievements and evidence

Each achievement belongs to exactly one role or project. Fields: id, title, problem, contribution, decisions, outcome, metrics, skills, sources. Separate the person's work from team context. Preserve technical distinctions when rewording. A specification or repo alone establishes neither authorship nor individual contribution. Include a declaration when it supplies that attribution.

Store design properties and qualitative results in outcome. Each metric has a numeric or textual value, unit, scope, baseline, conditions and basis. Unknown qualifiers may remain null. Record what was counted, the comparison for gains, and setup for measurements. Warnings flag figures needing review before reuse. Use `measured` or `estimated` when the method is known, including for third-party figures. Use `reported` when only the reported figure is known. Optional metric `source` identifies its provenance independently of method. Achievement `sources` is a list of short citations. Achievement `skills` uses exact confirmed catalog labels.

## Education, certifications, awards and public work

- `education[]`: id, institution, program, specialization, dates, location, coursework (string list). Give each exchange its own fiche. Confirm periods with the person.
- `certifications[]`: id, name, issuer, issued_on, expires_on, credential_id, verification_url. Credential ids are strings.
- `awards[]`: id, name, issuer, date, reason, scope, recipient_type (`individual` or `team`), related_ids, source.
- `public_work[]`: id, type, title, date, venue, url, contribution, related_ids, reach. Put the observation date in a reach figure. Related ids in awards and public work point to existing fiches.

## Skills, languages and interests

- `skills` maps categories to lists of confirmed labels. The template supplies five categories. Add another for a genuinely different family of skills.
- When adding or revising catalog labels, check earlier roles and projects for confirmed uses. Propose matching achievement ids and exact labels together for one review, including relevant older achievements with empty skill lists. Ask about uncertain matches. A tool the person used can stay in the factual account even if they decline to list it as a skill. Stage only supported links and the catalog changes they depend on in the same preview.
- `languages[]` contains name and level only. A confirmed level is A1, A2, B1, B2, C1, C2 or `native`. Omit an unknown level. Preserve the same language name across updates.
- `interests[]` is a list of strings.

# Drafts and file operations

Use the project as the current directory. In the commands below, `S` is the absolute path to this skill's scripts and `ID` is the archive id chosen by the user. Each command also accepts `--root DIRECTORY` (default `./data/master-cv`). Use the same root throughout. Scripts require only the Python standard library.

## Private working files

Read sources in place or stream extracted text when possible. If a tool needs a scratch file, set `umask 077`, create a fresh directory with `mktemp -d`, and write extracts there. Remove the session's scratch files and directory as soon as they are no longer needed, including on pause or failure. Keep supplied originals and saved drafts. Use a private destination for conversation exports too: tool output can include full diffs and contact details.

## Stage

Run `python3 -B "$S/session.py" --id "$ID" --read`. This prints the master hash, draft revision (or `absent`) and pending draft. Preserve unrelated entries. Pass the complete revised draft as UTF-8 JSON on standard input to:

```sh
python3 -B "$S/session.py" --id "$ID" --save "$REVISION"
```

Use a private stdin stream or a mode-0600 temporary file. Avoid putting personal values in shell arguments. A revision mismatch means another edit was saved. Read it and reconcile before retrying. Validate facts with the user separately from saving draft wording.

Ordinary drafts use any subset of the ten sections. For example, a draft may contain a project with its id and corrected team size, alongside a language with its name and level. Fiches and achievements match by id, languages by exact name. Plain lists add distinct items. A new metric adds a full observation. To **correct an existing metric**, use an explicit replacement below. Nulls, blank strings and empty containers preserve established values.

## Preview and apply

```sh
python3 -B "$S/merge_draft.py" --id "$ID" --select "languages:French"
python3 -B "$S/merge_draft.py" --id "$ID" --select "languages:French" --apply --expect "$TOKEN"
```

Run the preview command alone. Show the full diff privately in the reply and ask for approval. Run the apply command only after a subsequent user message approves that diff. The token detects changes to the master, draft, paths, selection, result and remainder. The agent checks conversational consent. Any mismatch requires another preview and approval. Warnings need interpretation. New or changed errors block writing. Old unchanged errors remain visible for repair.

Repeat `--select` to combine selectors. Use a fiche id, `/section`, `personal:phone`, `skills:tools`, `languages:French`, `interests:Climbing` or `edit:group-id`. Select the parent fiche to include its achievements. Omitting selectors reviews the whole draft. The legacy `--only id1,id2` form selects multiple fiches. An empty or unmatched selection fails. The success message reports whether a draft remains. The previous master is in `<id>.json.bak` after a content change.

## Clear, remove, move or rename

Use a draft-only `edits` group for a deliberate deletion, precise list correction or linked migration. Read the current master and use its SHA-256 from `session.py --read`. JSON Pointer paths use zero-based array indices and escape `~` and `/` as `~0` and `~1`. Check the id at each index. Example shape (substitute the current hash):

```json
{"edits":[{"id":"clear-phone","base":"CURRENT_MASTER_SHA256","ops":[
  {"op":"replace","path":"/personal/phone","value":null}
]}]}
```

Preview with `--select edit:clear-phone`. To remove a fiche, use `{"op":"remove","path":"/roles/2"}` and resolve any dependent links in the same group. To move an achievement into an existing achievements array, use `{"op":"move","from":"/roles/0/achievements/1","path":"/projects/0/achievements/-"}`. To rename an id exceptionally, replace that id and every referring `origin.id` and `related_ids` element together. Resolve references in the pending draft too. Group operations execute in order, before ordinary additions. A stale base hash requires rechecking each path. Never merely refresh the hash. Clearing the master leaves the previous value in its backup and any older exports. Discuss their disposition if the person requests erasure.

## Recovery

For unreadable or structurally invalid files, identify the error and preserve all copies. Validate a backup by passing its path to `validate_master_cv.py`. Obtain approval before restoring a verified copy or preparing a repair.

A `[recovery required]` marker means an approved transaction was interrupted. Leave the master, backup, draft and adjacent `.txn` together. Run `python3 -B "$S/merge_draft.py" --id "$ID" --recover` to finish that same transaction. For a custom `--master` or `--draft`, repeat the original paths. Recovery checks current bytes before replacement. If it reports external edits or an I/O failure, keep all files, resolve the conflict or free space, then retry. Use the supplied writers on local storage so concurrent sessions honor the shared directory lock.

## Handoff

After validation, on an ephemeral host run `python3 -B "$S/session.py" --id "$ID" --export "$NEW_ZIP"` with a new private destination. Return the bundle to its owner. It contains the master and any pending draft under their project-relative paths. On return, inspect the member names, create a fresh private project directory (mode 0700), set `umask 077` before extraction, list ids and ask which to resume. A backup and transaction journal can contain personal history. Keep them local.

## Compatibility checks

Supply init_master_cv.py for listing and creating a lowercase ID without overwriting an archive. An absent root lists as empty. Supply validate_master_cv.py for a path or `--id ID` with optional `--status`. Return 0 for a readable valid archive (warnings allowed), 1 for schema errors and 2 for unreadable input. Report per-entry field coverage as stub, partial or documented. Accept optional fields in existing archives. Reject duplicate keys, non-finite numbers, unknown fields, duplicate or malformed IDs, wrong reference types and impossible calendar dates. Warn about a missing skill label or insufficiently qualified metric.

Use atomic private file replacement and a directory lock. Preserve the previous complete approved file before a content change. Record an approved multi-file update in a journal before changing the master or consuming draft entries. On recovery check current bytes, finish the same operation idempotently and stop on external changes. Two concurrent applications of one preview must not both consume the draft.
