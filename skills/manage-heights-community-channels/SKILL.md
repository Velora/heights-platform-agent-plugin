---
name: manage-heights-community-channels
description: Manage Heights Platform community channels through the Heights MCP server. Use when listing, creating, renaming, describing, reordering, changing access to, archiving, or otherwise organizing community channels.
license: MIT
metadata:
  version: "1.0.0"
---

# Manage Heights Community Channels

Use Heights Platform MCP tools to organize community channels while preserving existing access and content.

## Workflow

1. Confirm the target account and requested community outcome.
2. Inspect the current channel list and available channel-management tool schemas.
3. Resolve channels by stable ID. Ask for clarification when names are duplicated or similar.
4. For creation, collect the channel name, purpose, visibility, access rules, and desired position. Do not infer restricted access from the channel name.
5. For updates, preserve every setting the user did not request changing.
6. Preview and confirm changes that archive a channel, restrict or broaden access, remove content, or affect multiple channels.
7. Perform the smallest requested operation, then read the result again.

## Channel organization

Use concise names that match the user's terminology. Preserve the existing order unless reordering is part of the request. When inserting or moving a channel, identify neighboring channels so the final position is unambiguous.

Do not create duplicate channels as a workaround for an uncertain match. If the server exposes channel categories, spaces, or groups, use their stable IDs and inspect their current contents first.

## Access and lifecycle safety

- Treat public, private, members-only, product-linked, and role-based access changes as consequential.
- Explain which audience gains or loses access and obtain confirmation immediately before applying the change.
- Prefer archive or reversible lifecycle actions over deletion when both are available.
- Never delete a channel or its posts without explicit user confirmation.
- Never expose or store the Heights admin API key.
- Do not claim success until the MCP response confirms it.

## Result

Report the affected channel names and IDs, final order, visibility or access state, lifecycle status, and any operation the server could not perform.