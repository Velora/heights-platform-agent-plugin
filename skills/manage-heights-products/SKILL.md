---
name: manage-heights-products
description: Manage Heights Platform products and their product-specific fields through the Heights MCP server. Use when creating, inspecting, updating, publishing, or organizing courses, digital products, coaching products, challenges, or other products in a Heights account.
license: MIT
metadata:
  version: "1.0.0"
---

# Manage Heights Products

Use the Heights Platform MCP tools to inspect and change products without guessing field names, product types, or identifiers.

Read [Product field reference](references/field-reference.md) before creating or updating a product.

## Workflow

1. Confirm the target Heights account and the user's intended outcome.
2. Discover the available Heights MCP tools and inspect existing products before making changes.
3. Resolve products by stable identifiers. If a name is ambiguous, ask the user which product they mean.
4. Determine the product type and use only fields supported by that type.
5. Before a destructive, publishing, visibility, pricing, or broad bulk change, summarize the impact and get explicit confirmation.
6. Make the smallest requested change.
7. Read the affected product again and report the resulting state and identifier.

## Product creation

Collect the minimum required information first:

- Product title
- Product type
- Visibility or publication intent
- Price and currency when the product is paid
- Any type-specific fields needed for the requested experience

Create products as drafts unless the user clearly asks to publish immediately. Do not invent marketing copy, prices, dates, or access rules.

## Product updates

Inspect the current product before writing. Preserve fields the user did not ask to change. Send identifiers and field values in the shapes documented by the connected MCP tool, and never substitute a display label where an ID is required.

For a bulk operation, preview the matched product count and intended update. Stop if the result set is broader than the user's request.

## Safety

- Never expose or store the Heights admin API key.
- Treat deletion, archival, publication, unpublication, price changes, and visibility changes as consequential actions.
- Do not claim success until the MCP response confirms it.
- If a capability is not exposed by the connected server, explain the limitation rather than improvising an API call.

## Result

Report what changed, the affected product names and IDs, whether each product is draft or published, and any follow-up the user still needs to complete.