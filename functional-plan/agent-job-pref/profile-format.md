# Preference profile format

One profile per id: `schema_version`, `target_roles`, `locations`, `work_arrangements`. Every value is in English.

```json
{
  "schema_version": "1.0",
  "target_roles": ["Compiler Engineer", "Embedded Software Engineer"],
  "locations": ["Lyon", "Belgium"],
  "work_arrangements": ["onsite", "hybrid", "remote"]
}
```

- `target_roles` — nonempty list of the job titles the person selected or added. Each entry is nonblank and unique after trimming and case folding. A title names a style of work, not a seniority level.
- `locations` — zero to five cities or countries, in the order the person chose. Nonblank and unique after trimming and case folding. An empty list is a deliberate "no location filter"; an omitted field is unanswered.
- `work_arrangements` — nonempty subset of `onsite`, `hybrid`, `remote`, stored in that order. All three may be combined.

Reject unknown fields. A draft may omit unanswered fields; the approved profile requires all three. Future consumers read only the approved profile.
