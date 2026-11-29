# LinkedIn profile skill — functional plan

**Status: historical draft, excluded from generation and routing.** Target-role collection now belongs to Job Preferences. How LinkedIn will select an approved preference ID and how each LinkedIn mode will operate are still open. Preserve the earlier decisions for the next design review.

See the [historical session workflow](#historical-session-workflow) for the earlier proposal.

# Historical session workflow

## Session start

1. List the available Master CVs in the repository by ID and ask which one to use. Wait for the user's choice and use that Master CV throughout the session.
2. Record the selected Master CV ID in the session context file.
3. Ask the user to describe in a few sentences the kind of work they want to pursue. Based on their description, suggest a list of relevant job titles and ask which ones they want to target. Record the titles they select in the context file and use them to guide profile writing.
4. Ask the user to choose one of two actions:
   - Create or update their LinkedIn profile.
   - Audit their LinkedIn profile.

## Session context

Maintain one context file throughout the session. Record the current step and the user's choices as they are made, including the Master CV ID, selected target job titles and chosen action. Consult the file at each subsequent step. Treat target titles as career goals, not as positions the user has held.
