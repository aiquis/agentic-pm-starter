---
description: Create Jira-ready user stories from text or a PRD
argument-hint: <describe what to build, OR path to a PRD file>
allowed-tools: Read, Write, Glob, AskUserQuestion
---

Read the prompt instructions from prompts/user-story.md.
Read the base context from context/base-context.md.
Read the product context from context/product-context.md.

If context/tracking-taxonomy.md exists, read it for the tracking taxonomy.

The user wants to create user stories for:

$ARGUMENTS

If the argument is a file path (e.g., output/prd-*.md), read that PRD and
expand each user story into the full 5-section format (User Story, Description,
What to do?, Tracking, Definition of Done).

If the argument is unstructured text, parse it and create user stories from it.

Follow the smart mode instructions in the prompt:
- If input is thin, ask clarifying questions before generating.
- If input has enough detail, generate directly.
- Never invent information.
- Do NOT be technically directive — describe product behaviors, not engineering implementation.
- For the Tracking section, apply the taxonomy from context/tracking-taxonomy.md if available.

Match the language the user writes in.

Write the output to output/user-story-{YYYY-MM-DD}-{slug}.md.
