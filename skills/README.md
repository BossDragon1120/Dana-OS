# Skills

Skills that don't belong to any one package repo. A skill holds a **format**: how a specific kind of output is shaped and checked.

**Before adding one here:** check [`registry.md`](../registry.md), then the "Where things go" table in [`CLAUDE.md`](../CLAUDE.md). TikTok skills go in Little Panda Studio (or Deal-Decoded if only that series uses them), notes skills in Field Notes, other applied-AI work in Applied-AI. Only skills that fit none of them live here.

## Layout

```
skills/
  <series-or-domain>-<job>/
    SKILL.md      required: name + description frontmatter (name matches the folder)
    README.md     required: short overview for portfolio readers
    ...           optional: scripts, examples/, references/, assets
```

## Adding a skill
1. Copy [`templates/skill/SKILL.md`](../templates/skill/SKILL.md) to `skills/<name>/SKILL.md` and add a `README.md`.
2. Name it `<series-or-domain>-<job>` in kebab-case. M&A and integration skills keep the standard M&A term in the name or description.
3. Run `python scripts/validate.py`.
4. Add a row to [`registry.md`](../registry.md) in the same commit.

Keep anything private, employer-internal or about other people out: this repo is public.
