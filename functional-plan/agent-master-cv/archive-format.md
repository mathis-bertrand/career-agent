# Career archive 1.0

Published archives have `schema_version: "1.0"` and all ten sections in the template below. Free text is in English, like the keys and fixed values. Unknown subfields may be null or absent. Never use filler. Fiches and achievements need stable, globally unique lowercase ids matching `[a-z0-9][a-z0-9-]*`. Titles may be unknown.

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

- `roles[]`: id, title, organization, contract_type, dates, location, team, context, achievements. Context describes the situation on arrival. Describe personal work in achievements. Suggested contract labels: `internship`, `apprenticeship`, `employee`, `freelance`, `volunteer`, `other`. Use the specific engagement the person confirms. Another label is allowed with a warning.
- `projects[]`: id, name, project_type, origin, dates, team_size, context, links, achievements. Team size is a positive integer including the person. Context can contain brief requirements.
- `links` is an optional list of absolute HTTP(S) URLs for the project, such as a repository, live demo, video or documentation. Record only URLs the person supplies or confirms and show them verbatim in the preview. Omit the field if none are supplied. Keep private evidence in achievement sources. Use `public_work` when a publication merits its own entry with attribution, date or reach.
- `origin` is either `{"type":"role","id":"role-id"}`, `{"type":"education","id":"education-id"}` or `{"type":"personal"}`. Only the linked fiche's own id is valid. Omit origin when unknown. For filtering, project_type uses `professional`, `academic`, `personal` respectively. Ask about a disagreement before relying on the filter.
- `dates` contains start and end. Record YYYY, YYYY-MM or YYYY-MM-DD to the known precision. Only end accepts `present` for ongoing. Unknown end is null. A reversed period is rejected only when the known dates prove it.

## Achievements and evidence

Each achievement belongs to exactly one role or project. Fields: id, title, problem, contribution, decisions, outcome, metrics, skills, sources. Separate the person's work from team context. Preserve technical distinctions when rewording. A specification or repository alone establishes neither authorship nor individual contribution. Include a declaration when it supplies that attribution.

Store design properties and qualitative results in outcome. Each metric has a numeric or textual value, unit, scope, baseline, conditions and basis. Unknown qualifiers may remain null. Record what was counted, the comparison for gains, and the setup for measurements. Flag figures that need review before reuse. Use `measured` or `estimated` when the method is known, including for third-party figures. Use `reported` when only the reported figure is known. An optional metric `source` identifies its provenance independently of the method. Achievement `sources` is a list of short citations. Achievement `skills` uses exact confirmed catalog labels.

## Education, certifications, awards and public work

- `education[]`: id, institution, program, specialization, dates, location, coursework (string list). Give each exchange its own fiche. Confirm periods with the person.
- `certifications[]`: id, name, issuer, issued_on, expires_on, credential_id, verification_url. Credential ids are strings.
- `awards[]`: id, name, issuer, date, reason, scope, recipient_type (`individual` or `team`), related_ids, source.
- `public_work[]`: id, type, title, date, venue, url, contribution, related_ids, reach. Put the observation date in a reach figure. Related ids in awards and public work point to existing fiches.

## Skills, languages and interests

- `skills` maps categories to lists of confirmed labels. The template supplies five categories. Add another for a genuinely different family of skills.
- `languages[]` contains name and level only. A confirmed level is A1, A2, B1, B2, C1, C2 or `native`. Omit an unknown level. Preserve the same language name across updates.
- `interests[]` is a list of strings.
- When a catalog label is added or revised, the supported links and the catalog changes they depend on are staged in the same preview.
