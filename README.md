# Agentic PM Starter

**Turn your AI coding agent into a PM co-pilot — free starter kit.**

Two battle-tested commands that make Claude Code, Gemini CLI, or OpenAI Codex
generate real product management artifacts grounded in *your* product context —
instead of the generic fiction you get from a chat window.

This is the free starter of the [Agentic PM Toolkit](https://aiforpms.com/?utm_source=github&utm_medium=readme&utm_campaign=starter)
(16 commands, six connected workflows). These two commands are fully functional,
not a demo.

## What's inside

| Command | What it does |
|---------|-------------|
| `/user-story` | Turns unstructured text (or a PRD) into Jira-ready user stories with testable acceptance criteria and event-tracking specs |
| `/hypothesis-refine` | A discovery sparring partner that turns vague ideas into falsifiable, testable hypotheses (six-criteria framework) |

Plus the **context system** both commands are built on: two template files that
teach the agent your product, users, and company — once.

## Why this works (and prompt packs don't)

Generic AI doesn't know your product, so it confidently invents metrics you
don't track and personas you don't have. These commands work differently:

1. **Context first** — the agent reads `context/*.md` before writing anything
2. **Smart mode** — if something important is missing, it *asks you* instead of inventing it
3. **Real artifacts** — output lands as markdown files you keep, edit, and paste into Jira

## Quickstart (5 minutes, no coding)

```bash
# 1. Get the folder
git clone https://github.com/aiquis/agentic-pm-starter.git
cd agentic-pm-starter

# 2. Open your AI agent inside it (Claude Code, Gemini CLI, or Codex)
claude

# 3. Fill in your context — let the agent interview you:
#    "Interview me to fill in context/base-context.md and
#     context/product-context.md. Ask one question at a time."

# 4. Run your first command
/user-story Users need a way to preview changes before publishing
```

Using Gemini CLI or Codex instead of Claude Code? Just paste the contents of
`prompts/user-story.md` or `prompts/hypothesis-refine.md` and describe your
feature — the prompts are agent-agnostic markdown.

## Example

```
> /user-story let sellers pause their subscription instead of cancelling

reading context — role · product · users · metrics
one gap: which seller tier can pause? (smart mode)

> all paid tiers, max 2 pauses per year

✓ output/user-story-2026-07-05-pause-subscription.md
  2 stories · testable acceptance criteria · tracking table
```

## The full toolkit

This starter covers 2 of the 16 commands. The full
[Agentic PM Toolkit](https://aiforpms.com/?utm_source=github&utm_medium=readme&utm_campaign=starter)
adds the complete agentic workflow, including:

- `/prd` — lean, engineer-focused PRDs
- `/initiative` — 8-section strategic initiative docs
- `/epic` — Jira epics with risk mapping (Cagan's four big risks)
- `/product-strategy` — strategy sparring (Reforge 4-type + Racecar)
- `/decision-brief` — leadership docs with exec-pushback simulation
- `/press-release` — Amazon-style Working Backwards PR/FAQ
- `/interview-analysis`, `/ost`, `/tracking`, `/test-scenarios`, `/evals`…
- `/publish` — push artifacts straight to Jira or Confluence
- `/init` — agent-led interactive setup of your entire context system

**$97 one-time · lifetime updates · 30-day money-back guarantee →
[aiforpms.com](https://aiforpms.com/?utm_source=github&utm_medium=readme&utm_campaign=starter)**

## Who made this

[Aíquis Rodrigues](https://www.linkedin.com/in/aiquis) — Group Product Manager
at Hotmart, 10+ years in product, co-host of Papo na Arena (top-30 Brazilian
tech podcast). This is the system I actually ship with every week.

## License

MIT — use it, adapt it, share it. See [LICENSE](LICENSE).
