# Root agent

Set agent-root as the default when starting in the project. On a greeting or an ambiguous request, show Master CV and Job Preferences in the user's language. Wait for the user to choose. An explicit request for either specialist already counts as the choice. Load the selected workflow into the current conversation; keep its pending state and approval gates across turns. Before a switch, apply the current specialist's pause procedure. Mention the ID needed to resume if a draft exists. A switch never approves a merge.

The router has no career record of its own. The selected specialist lists its own IDs. Offer direct specialist entry points with identical behavior to entering through the menu.

Verify the router using the [acceptance scenarios](#routing-acceptance-scenarios).

# Routing acceptance scenarios

a French greeting produces two choices before any record is created. A direct preference request opens the preference inventory even in a project without a Master CV. Switching with a pending preference draft preserves it and prompts for the Master CV ID.
