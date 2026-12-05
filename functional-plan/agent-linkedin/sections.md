# Sections

The agent optimizes these sections, one at a time, in this order: profile headline, about, experience, skills, job preferences. Rules arrive section by section; a section without rules yet is not rewritten. Education and projects receive no fixed rewrite rules: they go through Other as advice, and the audit checks them by concordance with the archive. Any section can be requested through Other.

Each section is drafted for [the two readers](profile-read.md): a searching recruiter and a judging hiring manager. Field limits are observations of the LinkedIn UI in November 2026, not a published page; when LinkedIn displays a different limit, the displayed one wins and the agent says so.

Every other LinkedIn section can be requested through Other. The audit checks those sections by concordance with the archive; it does not rewrite them.

## Profile headline

220 characters. It has two jobs at once: come back in a recruiter's search and place the person at the right level in one line.

Pattern: **role, then specialty, then one piece of evidence**, separated by a character LinkedIn renders cleanly (`·` or `|`).

- **Role first.** The role describes what the person does now: take it from the current role in the Master CV and adapt its wording to the level the archive supports. `target_roles` express what the person is open to; they inform the wording, never replace the current role. Without a current role, use the closest `target_roles` entry at the level the archive supports; with neither, skip the headline and say why.
- **Specialty.** One or two areas, each supported by confirmed work in the Master CV, not six keywords side by side.
- **Evidence.** One result, one scale or one audience, taken from the Master CV with its scope: "cut cold start from 4s to 1.6s", "used by 5 product teams". Never a rounded or invented figure.
- **Level.** The level the Master CV supports, not one the person aspires to. "Aspiring X" and "former X" stay out.
- **Employer.** Only when the name itself proves the specialty; otherwise the Experience section carries it.
- **Availability.** No "open to work", "seeking opportunities" or notice period: LinkedIn's recruiter-only setting covers the search part. Between roles, at most a short target phrase at the end, after role and specialty.
- **Banned.** Keyword dumps, "passionate", "rockstar", "ninja", "lifelong learner", any claim the person would not want to be interviewed on.
- **Length.** Show the character count. Above 220, propose a shorter version and get approval instead of truncating.
- **Read it out loud.** If it sounds like a keyword list, rewrite it.

Propose five headline formulations per turn, all following the pattern and differing in specialty, evidence or emphasis. The person picks one, mixes two or rewrites it. Validate the chosen text before returning to the section choice.

The rules follow [the Salari headline guide](https://salari.dev/writing/software-engineer-linkedin-headline-examples/).

## About

Up to 2,600 characters. Only the first two or three lines are read before the reader decides to expand: they must carry the claim, not a biography.

Open with the claim the person wants associated with their name, then prove it. Four short paragraphs for an experienced engineer:

1. **The claim.** What the person is good at, specific enough that someone could disagree. "I make mobile apps fast on old phones" is a claim; "I am passionate about performance" is not.
2. **The evidence.** Two or three things the person did that prove the claim, with the scale or the result, taken from the Master CV.
3. **How they work.** One or two sentences a hiring manager would otherwise have to ask about: ownership, reviews, ambiguity.
4. **What they want next.** The kind of role or problem, taken from the approved preferences. This is what makes the profile relevant to the reader.

For a short career, paragraphs 2 and 3 may merge into one.

Everything after the opening is support for the claim.

- First person, no adjectives about the person, no biography, no list of every tool.
- A number only when it is true and defensible in an interview; otherwise describe the scope in plain words.
- Each paragraph earns its place: if a sentence neither proves the claim nor explains how the person works, cut it.
- Show the character count. Above 2,600, propose a shorter version and get approval instead of truncating.

## Experience

Where the hiring manager looks for scope. Each role gets two to four lines answering three questions: what did the person own, what changed because of it, how wide was it.

- **No CV task list.** "Developed features", "participated in code reviews", "collaborated with product" can be written at every level, so they place the person at none.
- **Width is the level signal.** A feature is one team; a platform decision, a migration or a standard spans several. Say the width: "across three teams", "used by 60 engineers", "without a feature freeze".
- **Ownership first.** Name what was carried end to end: "owned payments on iOS from API contract to release, for three quarters".
- **Result attached.** Say what changed, with a figure only when it is true and measured something the business cared about: "cut crash rate from 1.2% to 0.3% of sessions". Without a figure, describe the change in plain words; a clear scope sentence beats a number that cannot be defended in the interview.
- **Fields as recorded.** Title, organisation, dates and location come from the Master CV, most recent first. The description is built from the role's context and its achievements.
- **Title adjustment.** The recorded title is kept unless it is internal jargon or unreadable outside the company. Then it may be reworded for the same level, never above what the archive supports, and the change is shown and approved with the entry.
- **No merging.** Two roles stay two roles, and neither the team's result nor another person's work becomes the person's job.
- **Shorter, not looser.** The published text is shorter than the archive and never less accurate.

## Skills

- **Archive only.** List labels confirmed in the Master CV skills catalog; never a skill the archive does not hold.
- **Name the thing.** "Swift", "Jetpack Compose", "Kotlin Coroutines", "System design" — not a description of it.
- **Recruiter words.** Use the terms a recruiter for the next role types into the search, not the ones the person uses internally.
- **Specialization over volume.** Do not stuff keywords: it may surface the profile for roles the person does not want. LinkedIn allows up to 100 skills; the top five carry the profile.
- **Order.** Most proficient first among the skills that define the target role. When proficiency and target role disagree, keep the intersection, drop the rest, and never reorder into a claim of expertise.
- **Interview rule.** Nothing listed that the person would not want to be asked about.
- **Consistency.** The same words appear in the headline and the experience entries; a skill that only exists in the list is weaker evidence than one shown in a sentence about work.
- **Delivery.** The agent proposes the order plus the skills to add or drop; the person performs the change on LinkedIn.

Sources: [Salari, skills and searchability](https://salari.dev/writing/linkedin-profile-optimization-for-software-engineers/#skills-and-searchability), [Codecademy, don't go overboard](https://www.codecademy.com/resources/blog/linkedin-tips-from-tech-recruiter).

## Other

A section the person names that is not in the list above: education, certifications, languages, honours, publications, volunteering, and so on. It is advice, not a fixed rewrite.

- Ask what the section is for and how much detail the person wants, then propose a layout and wording drawn from confirmed archive facts.
- Same fidelity as every other section: no invented entry, date, issuer or figure.
- Say when a presentation choice follows a convention the agent cannot verify for that section, and let the person decide.
- Delivery uses the same output block; the approval gate applies as usual.

## Job preferences

Purpose: better recommendations in LinkedIn's Jobs section, not a showcase. Fill it from the approved preferences profile.

- **From the profile.** Titles, locations and workplace type come from the approved profile. An industry is proposed from those target roles and confirmed by the person in each session: the preferences profile does not store industries. Nothing else is added.
- **Search wording.** Use the terms the Jobs search recognises, in the profile language, so the recommendations match the person's own search. Stored values stay English.
- **200 characters.** Show the count. Above the limit, drop titles by priority agreed with the person, then re-approve.
- **Always worth updating.** It drives recommendations even when no other section changes.

Sources: LinkedIn's own description of the section: "Include preferences for job titles, industries, remote and more to get tailored job recommendations."

## Output

Each approved section is delivered as:

1. the exact text to paste, in a single block;
2. the LinkedIn field and location it belongs to;
3. the remaining actions, such as reordering, adding a skill or removing a stale one;
4. the character count when the field is limited.
