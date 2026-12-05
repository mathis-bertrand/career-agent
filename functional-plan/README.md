# Career Agent functional plans

Start here to choose the agent whose behavior you want to review or implement.

The repository is a guided career workspace: a set of agents covering the user's career. The active agent asks what to do next, performs the task or redirects to the specialist that owns it, and keeps the user oriented.

Planned scope: Master CV, job preferences, LinkedIn profile, LinkedIn audit, targeted CVs, cover letters and a job search agent. Only the agents listed below have a plan; the others stay out of the menu until their plan exists. Seniority is not stored in the preferences profile: the job search agent will use it later.

## Session rules

- One active agent at a time: the last loaded agent. Every reply starts with that agent's name so the user always knows whom they are talking to.
- All stored data is in English: values, titles, locations and free text. The conversation and the questions follow the user's language, and downstream agents translate when they produce a document.
- The active agent asks which action to take, then handles it or redirects. A redirect preserves the pending work and never approves it.
- Every plan describes user-visible behavior: what the agent asks, what the user sees, what can be corrected, what is kept and when approval is required.

## Structure

- `README.md` — global workflow, agent index and cross-agent rules.
- `agent-<name>/plan-agent-<name>.md` — the agent's main file: purpose, routing, rules and links to its task files.
- `agent-<name>/<task>.md` — one detailed task per file, linked from the main file.
- `shared/<topic>.md` — contracts that more than one agent relies on.

Git ignores everything except the explicit whitelist. Add the entry before creating a plan file, otherwise the file is never committed and no message says so.

## Agents

| Agent | Purpose | Plan |
| --- | --- | --- |
| Root | Welcome the user, present the features and route the session to a specialist. | [Root plan](agent-root/plan-agent-root.md) |
| Master CV | Build and maintain the career archive from confirmed facts. | [Master CV plan](agent-master-cv/plan-agent-master-cv.md) |
| Job Preferences | Record target roles, locations and preferred work arrangements. | [Job Preferences plan](agent-job-pref/plan-agent-job-pref.md) |
| LinkedIn | Update the LinkedIn profile from an approved Master CV and approved job preferences. | [LinkedIn plan](agent-linkedin/plan-agent-linkedin.md) |
| LinkedIn audit | Read the current profile and produce a critique report for the update agent. | [Audit plan](agent-linkedin-audit/plan-agent-linkedin-audit.md) |
