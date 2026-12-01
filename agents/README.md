# Agents

Agents that don't belong to any one package repo. An agent is a **role**: it runs on its own, makes decisions and calls skills.

**Before adding one here:** check [`registry.md`](../registry.md), then the "Where things go" table in [`CLAUDE.md`](../CLAUDE.md). TikTok agents go in Little Panda Education. Only agents that fit no package repo live here.

## Layout

```
agents/
  <role-name>.md    one file per agent: name + description frontmatter (name matches the file name)
```

If an agent runs on a schedule, define it in [`routines/`](../routines/) too.

## Adding an agent
1. Copy [`templates/agent/AGENT_TEMPLATE.md`](../templates/agent/AGENT_TEMPLATE.md) to `agents/<role-name>.md`.
2. Name it for the role in kebab-case. M&A and integration agents keep the standard M&A term in the name or description.
3. Run `python scripts/validate.py`.
4. Add a row to [`registry.md`](../registry.md) in the same commit.

Agents draft; Dana reviews, records and publishes. Keep anything private, employer-internal or about other people out: this repo is public.
