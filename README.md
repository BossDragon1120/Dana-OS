# 🐉 Dana-OS

**The operating system behind my work with Claude.** This repo is the kernel: it maps every other repo, sets the conventions Claude follows, keeps a registry of every skill and agent I've built, and defines the routines that run without me asking.

Claude is the runtime. GitHub is the source of truth. If something isn't written down here or in one of the repos below, it doesn't exist yet.

## The layers

| Layer | Where it lives | What it holds |
|---|---|---|
| 🧠 **Kernel** | This repo | Map, conventions ([`CLAUDE.md`](CLAUDE.md)), [`registry.md`](registry.md), [`routines/`](routines/), plus cross-cutting [`skills/`](skills/) and [`agents/`](agents/) |
| 📦 **Packages** | The domain repos below | Skills, agents, templates, notes, logs |
| 🪪 **Identity** | Claude memory (profile + preferences) | Who I am and how I like Claude to work |
| 🗂️ **Apps** | Claude Projects, one per domain | Instructions that point at the right repo (see [`projects.md`](projects.md)) |
| 🔌 **Drivers** | Connectors | Google Calendar, GitHub; next: meetups, email |
| ⏱️ **Daemons** | Scheduled tasks | Defined in [`routines/`](routines/) |

## Tracks

Everything I learn and make is filed under one of five tracks:

| Track | Covers |
|---|---|
| **AI** | Agentic AI, RAG, models, AI adoption and change management |
| **M&A** | Deals, integration, IMO practice, M&A Science |
| **Tech companies** | What specific companies are doing: earnings, strategy, launches |
| **Tech topics** | Deep dives on a technology (e.g. silicon) |
| **Business** | Strategy, leadership, books, general business |

## Repo map

| Repo | Role in the OS | Tracks | Visibility |
|---|---|---|---|
| [Dana-OS](https://github.com/BossDragon1120/Dana-OS) | Kernel: map, conventions, registry, routines | All | Public |
| [Field-Notes](https://github.com/BossDragon1120/Field-Notes) | **Learn + Reflect** (portfolio): notes by content type (courses, meetups, research, books, podcasts, glossary), idea threads, agent-ideas backlog | All | Public |
| [Little-Panda-Studio](https://github.com/BossDragon1120/Little-Panda-Studio) | **Teach** (portfolio): the AI TikTok account, plus the studio toolkit every account uses (hooks, carousels, explainer videos, producer, analyst) | AI, Tech, Business | Public |
| [Deal-Decoded](https://github.com/BossDragon1120/Deal-Decoded) | **Teach** (portfolio): the M&A TikTok series: deal-finding agent, script and video skills, episodes and numbers | M&A | Public |
| [Applied-AI](https://github.com/BossDragon1120/Applied-AI) | **Build** (portfolio): AI agents, skills and prompts I build for real work | AI | Public |
| [wearabout](https://github.com/BossDragon1120/wearabout) | **Build** (portfolio): the WearAbout iPhone app and its site | — | Public |

Every portfolio repo uses the same top-level names where they apply: `agents/`, `skills/`, `prompts/`, `templates/`, `assets/`, plus its own content folders (`episodes/`, `metrics/`, notes by type). wearabout is app code and keeps its own layout.

`Book-Whispers` (Book & Podcast Whispers) was merged into Field-Notes with its history; the old repo gets archived. `Upskilling-and-Subject-Matter-Expertise` was renamed Learn-and-Reflect and then Field-Notes, and `Little-Panda-Education` Little-Panda-Studio; GitHub redirects the old names. Deal Decoded moved out of Little-Panda-Studio into its own repo on 2026-12-14.

**To archive** (dormant or duplicate): `ClosetApp` (duplicate of `Closet-App`), `clue`, `curio`, `AI-Native_Integration`. Decide on `Closet-App` separately.

## How it flows

```
   LEARN + REFLECT                                    TEACH
 ┌──────────────────────────────────────┐          ┌──────────────────────────────┐
 │ Field Notes                          │          │ Little Panda · Deal Decoded  │
 │ courses · meetups · research ·       │ "Teach-  │ agents → scripts → video     │
 │ books · podcasts · glossary          │  able    │                              │
 │ threads · agent ideas                │ moments" │ episodes/  (finished work,   │
 └──────────────────┬───────────────────┘          │  each with its TikTok link)  │
                    └── my picks + hooks ─────────▶└──────────────┬───────────────┘
                                                                  └──▶ TikTok
 agent-ideas.md ──▶ registry.md (💡 → 🛠️ → ✅) ──▶ new skills/agents in a package repo
```

1. **Learn.** Every course module, meetup, deep dive and term gets a note with a standard header.
2. **Reflect.** Books and podcasts get dictated reflections; recurring ideas become threads; practitioner pain points become agent ideas.
3. **Teach.** Notes marked `status: done` become TikToks. Each finished video is filed in `episodes/` with its theme and TikTok link.
4. **Build.** Agent ideas get promoted in the registry and built as skills or agents in the right repo.

## Migration status

Turning my Claude account from an assistant into this OS:

- [x] Kernel repo created
- [x] Merge Upskilling and Book & Podcast Whispers into Field-Notes (one plugin manifest for its skills)
- [x] Rename Little-Panda-Education → Little-Panda-Studio; every finished video filed in `episodes/`
- [ ] Archive the old `Book-Whispers` repo
- [ ] Keep account skill copies in sync with GitHub (update via a skill card, or install as a plugin in Claude Code)
- [x] Review Claude memory: consolidate duplicates, add an OS preference pointing here
- [ ] Rename Claude Projects per [`projects.md`](projects.md) and create Learning Lab
- [ ] Turn on routines in [`routines/`](routines/)
- [ ] Archive dormant repos

## Repo layout

```
CLAUDE.md          how Claude works inside Dana-OS
registry.md        every skill and agent, wherever it lives
projects.md        Claude Projects and their instructions
routines/          scheduled tasks, one file each
skills/            skills that fit no package repo: skills/<name>/SKILL.md + README.md
agents/            agents that fit no package repo: agents/<role-name>.md
templates/         starting points for new skills and agents in every repo (the only copy)
scripts/validate.py   checks skill and agent frontmatter in every repo (the only copy; each repo's CI downloads it)
```

## Principles

- **Never make things up.** A wrong guess is worse than not knowing.
- **Modular, reusable assets.** Build once, reuse everywhere; no one-off documents.
- **Save what matters where it persists.** A repo or a Project, never only a chat.
- **One source of truth.** Skills are edited in GitHub; the copies in my Claude account are updated from there.
- **Human in the loop.** Agents draft; I review, record and publish.
- **Primary sources only.** No invented figures, anywhere.
- **My words.** Notes and reflections are my thinking, not copies of the source.
