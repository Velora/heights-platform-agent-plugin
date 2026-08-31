---
name: manage-heights-ai-3
description: Recommend and manage Heights AI features through the Heights MCP server. Use when deciding which Heights AI capability fits a goal, configuring an AI feature, preparing source material or instructions, or reviewing a proposed AI-powered course or community workflow.
license: MIT
metadata:
  version: "1.0.0"
---

# Manage Heights AI

Help the user select and configure the narrowest Heights AI capability that accomplishes their goal.

Read [AI capabilities](references/ai-3-capabilities.md) before making a recommendation.

## Workflow

1. Clarify the desired outcome, intended audience, available source material, and whether the user wants a recommendation, draft, or applied change.
2. Inspect the connected Heights MCP server for available AI tools and their current schemas.
3. Match the goal to a capability in the reference. If several fit, explain the tradeoff and ask the user to choose.
4. Gather missing inputs. Do not invent business facts, learner outcomes, source claims, brand voice, or publication settings.
5. Preview generated or AI-authored material before publishing or applying it broadly.
6. Obtain confirmation before creating billable work, publishing content, replacing existing content, or changing a learner-facing AI configuration.
7. Apply only the confirmed action and inspect the result.

## Recommendation principles

- Prefer assistance grounded in the user's own material over unsupported generation.
- Use a course-creation capability for structured curriculum work, not for a single copy edit.
- Use editing or content assistance for improving an existing item without restructuring the whole product.
- Use learner-facing assistance only when the requested experience and source boundaries are clear.
- Explain when a requested feature is not available through the connected server.

## Safety and quality

- Never expose or store the Heights admin API key.
- Label generated output as a draft until the user approves it.
- Preserve source meaning and flag unsupported claims.
- Do not represent generated content as expert-reviewed.
- Do not claim that asynchronous AI work is complete until the server reports completion.

## Result

Report the selected capability, inputs used, created or changed resource IDs, current draft or publication state, and any review or follow-up required.