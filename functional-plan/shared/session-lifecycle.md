# Managed record lifecycle

Shared by the agents that keep one JSON record per id: Master CV, Job Preferences, LinkedIn.

## List

Show every available id with a one-line state: how complete it is, how many entries it holds and whether a draft is pending. List the ids even when there is only one, and say when there is none.

## Menu

Ask one question: modify a record, create one, delete one or return to `agent-root`. Wait for the answer. A request that already names the action ("create my master CV") answers it.

## Create

Ask for an unused lowercase id, then the agent-specific questions listed in its plan. Leave unanswered fields empty and never ask again for anything already known.

## Modify

Show the record's state, summarize it, mention any pending draft, and ask what to resume. Start an edit from the approved values, never from a draft, unless the person chooses to continue that draft.

## Delete

Deleting a record erases its approved file and its pending draft. Before anything is removed:

1. state which id will be deleted and what it contains, pending draft included;
2. offer an export first;
3. ask for an explicit confirmation that names the id.

Only a later turn that confirms that same id removes the files. A backup, an older export or a copy outside the project can still hold the same personal history: say so, and discuss their disposition if the person asks for a full erasure.

A request to empty the record, remove one entry or start over from scratch is not a deletion. Keep the id and treat it as a draft change.

## Drafts and merge

Save progress in a draft. Before anything reaches the approved file, show the result in the conversation and ask; merge only on a later turn where the person explicitly approves what was displayed. A pause, a switch of agent, thanks, silence or a new topic leaves the draft pending. When a draft exists, tell the person which id resumes it.

## Return to agent root

Hand the session back to `agent-root`, keep any pending draft and tell the person which id to resume.
