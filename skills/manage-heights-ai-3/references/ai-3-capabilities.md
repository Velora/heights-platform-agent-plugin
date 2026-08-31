# Heights AI Capabilities

Use this guide to choose a capability. The tools exposed by the connected Heights MCP server are authoritative for current availability, accepted inputs, and result shapes.

## Capability selection

| User goal | Preferred capability category | Inputs to gather |
| --- | --- | --- |
| Plan a new course or product | Course or product creation assistance | Audience, outcomes, scope, source material, format, constraints |
| Build an outline or lesson structure | Curriculum assistance | Outcomes, learner level, topics, sequence constraints |
| Draft lesson or product content | Content generation assistance | Approved outline, source material, tone, length, required claims |
| Improve existing copy | Editing assistance | Existing text, audience, desired tone, constraints |
| Generate promotional copy | Marketing assistance | Product facts, audience, offer, voice, channel, prohibited claims |
| Help learners understand approved material | Learner-facing assistant | Source boundaries, audience, behavior, escalation expectations |
| Summarize or transform supplied material | Content transformation | Source content, output format, fidelity and length requirements |

## Selection rules

1. Choose the narrowest capability that matches the requested outcome.
2. Prefer capabilities that can be grounded in user-provided or existing Heights content.
3. Keep content generation separate from publication. A draft is not approval to publish.
4. If a tool starts asynchronous work, retain the returned job or resource ID and check status rather than restarting it.
5. If no connected tool matches the category, explain what can be prepared manually and what must be completed in Heights.

## Inputs

Good AI requests identify:

- The audience and their current level
- The intended outcome
- Facts and source material the output must use
- Tone, length, structure, and channel
- Claims or topics to avoid
- Whether the output should be a draft or applied to an existing resource

Ask for missing inputs that materially affect correctness. Do not fabricate them to complete a tool call.

## Review gates

Require user review before:

- Publishing generated material
- Replacing substantial existing content
- Enabling a learner-facing assistant
- Expanding an assistant's source access or audience
- Starting work that the server identifies as billable or quota-consuming
- Applying generated changes to multiple resources

Review output for factual grounding, clarity, audience fit, unsupported promises, and accidental disclosure of private source material.