# Heights Product Field Reference

Use this reference as a decision guide. The connected Heights MCP tool schema is authoritative for exact field names, accepted values, and required properties.

## Shared product information

Most product work involves:

| Information | Guidance |
| --- | --- |
| Identifier | Read and reuse the stable product ID for updates. Do not derive it from the title. |
| Title | Required for creation. Preserve the existing title unless the user asks to change it. |
| Type | Select the exact product type supported by the server. Type can control which other fields are valid. |
| Description | Use user-provided copy. Ask before generating or substantially rewriting it. |
| Status | Prefer draft for creation. Confirm before publishing, unpublishing, or archiving. |
| Visibility | Confirm changes because they affect who can discover or access the product. |
| Price | Confirm amount and currency. Do not infer either from another product. |
| Image or media | Use a valid asset identifier or URL only when accepted by the tool schema. |
| Ordering | Preserve current ordering unless the user requests a move. |

## Type-specific information

Inspect the server schema and existing examples before setting these categories:

- Courses can include modules, lessons, completion behavior, and enrollment settings.
- Digital products can include downloadable or linked resources and delivery settings.
- Coaching products can include capacity, scheduling, duration, or access details.
- Challenges can include start and end timing, participation rules, and progress behavior.
- Bundles or collections can reference other products by stable IDs.

Do not send a field merely because it appears in this conceptual list. Send it only when the connected tool supports it for the selected type.

## Values and identifiers

- Use ISO 8601 timestamps when the tool requests a date-time.
- Use integer minor units or decimal major units exactly as defined by the tool; never assume a price representation.
- Use explicit booleans rather than strings such as `yes` or `no`.
- Resolve referenced products, users, authors, categories, or assets to IDs before writing.
- Omit an unchanged optional field rather than sending an empty value that could clear it.

## Consequential fields

Get explicit confirmation immediately before changing:

- Publication or archival status
- Public visibility or enrollment access
- Price, currency, billing, or purchase availability
- Scheduled release dates
- Product deletion
- Bulk membership, enrollment, or access behavior