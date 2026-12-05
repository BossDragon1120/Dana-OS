# Registry

Every skill and agent in the OS, wherever it lives. **Check here before building anything.** Update this file in the same change whenever something is built, renamed or retired.

**Status:** 💡 idea · 🛠️ planned or building · ✅ built · 🔁 running on a schedule
**Installed:** where Claude can use it today. The goal is for every row to say *plugin* (installed from the repo).

## Skills

| Skill | Repo | Track | What it does | Status | Installed | Audit (Dec 2026) |
|---|---|---|---|---|---|---|
| [`deal-decoded-script`](https://github.com/BossDragon1120/Little-Panda-Studio/tree/main/skills/deal-decoded-script) | Little Panda | M&A | 75–90 s talk track, deal card, caption, sources for a $1B+ deal | ✅ | ⚠️ not installed | **Keep.** House format only you can define |
| [`deal-decoded-video`](https://github.com/BossDragon1120/Little-Panda-Studio/tree/main/skills/deal-decoded-video) | Little Panda | M&A | Silent 1080×1920 MP4 in navy and lime, timed to the script | ✅ | ⚠️ uploaded copy (may drift) | **Keep.** House look and render script |
| `ai-vocab-script` | Little Panda | AI | One AI term per video, plain language | 🛠️ | — | **Merge** into the course-explainer path as an AI Vocab series option; `course-explainer-video` already covers AI Vocab |
| `ai-vocab-slides` | Little Panda | AI | AI Vocab slides, Golden Gate Bridge photography | 🛠️ | — | **Merge** into `explainer-carousel` as a Golden Gate photo look; it already takes your photos |
| [`course-explainer-video`](https://github.com/BossDragon1120/Little-Panda-Studio/tree/main/skills/course-explainer-video) | Little Panda | All | Silent 1080×1920 explainer from notes: frosted panel, one animated diagram per idea | ✅ | ⚠️ not installed | **Keep** |
| [`explainer-carousel`](https://github.com/BossDragon1120/Little-Panda-Studio/tree/main/skills/explainer-carousel) | Little Panda | All | Swipe format: 5–8 still slides (1080×1920) in the Course Explainer look, hook cover to closing ask, no voiceover | ✅ | ⚠️ not installed | **Keep** |
| [`engagement-report`](https://github.com/BossDragon1120/Little-Panda-Studio/tree/main/skills/engagement-report) | Little Panda | All | Tested script that joins TikTok metrics with episode headers and cuts engagement by any field | ✅ | ⚠️ not installed | **Keep**, and absorb `engagement-analyst` (see Agents) |
| [`tiktok-hook`](https://github.com/BossDragon1120/Little-Panda-Studio/tree/main/skills/tiktok-hook) | Little Panda | All | 2–3 hook options per idea (spoken line + on-screen text), checked for truth and payoff, one recommended | ✅ | ⚠️ not installed | **Keep.** First to trim-test on a new model: keep your truth/payoff checks and hook patterns, drop generic hook advice |
| `course-explainer-script` | Little Panda | All | Key ideas from a course module | 🛠️ | — | **Don't build yet.** `course-polish` teachable moments + `tiktok-hook` + the producer already cover it; build only if a gap shows up |
| `course-explainer-slides` | Little Panda | All | Course Explainer slides | 🛠️ | — | **Retire.** `explainer-carousel` already makes slides in the Course Explainer look |
| `tiktok-format` | Little Panda | All | Shared 9:16 layout rules for every slide builder: clear of the search bar at top and caption area at bottom, no wasted space in the middle, no panda | 🛠️ | — | **Convert** to a shared reference file the render skills read, not its own skill, so it never competes for triggers |
| [`book-polish`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/book-polish) | Learn & Reflect | Business | Raw book dictation → reflection, threads, reading log | ✅ | ⚠️ not installed | **Keep.** Merge candidate: the five polish skills could become one skill with a reference file per note type |
| [`podcast-polish`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/podcast-polish) | Learn & Reflect | M&A | Raw episode dictation → episode note, agent ideas, listening log | ✅ | ⚠️ not installed | **Keep.** Merge candidate (see `book-polish`) |
| [`course-polish`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/course-polish) | Learn & Reflect | All | Course module notes → module note, glossary terms, course index | ✅ | ⚠️ not installed | **Keep.** Merge candidate (see `book-polish`) |
| [`meetup-polish`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/meetup-polish) | Learn & Reflect | All | Event notes → meetup note with verified event details, people's private details left out | ✅ | ⚠️ not installed | **Keep.** Merge candidate (see `book-polish`) |
| [`agent-idea-capture`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/agent-idea-capture) | Learn & Reflect | All | Spots agent opportunities in any note (any area) and logs each once in agent-ideas.md: pain, inputs → output, human gate | ✅ | ⚠️ not installed | **Keep** |
| [`research-polish`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/research-polish) | Learn & Reflect | All | Deep-dive brief + my take → one-page research note, my view kept separate | ✅ | ⚠️ not installed | **Keep.** Merge candidate (see `book-polish`) |
| [`topic-deep-dive-brief`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/topic-deep-dive-brief) | Learn & Reflect | Tech topics | Researched 5–10 page brief on a tech or business topic | ✅ | ⚠️ uploaded copy (delete once the plugin is installed) | **Keep.** Its parallel research is a real place for subagents |

## Agents

| Agent | Repo | Track | What it does | Status | Runs as | Audit (Dec 2026) |
|---|---|---|---|---|---|---|
| [`deal-decoded-scout`](https://github.com/BossDragon1120/Little-Panda-Studio/blob/main/agents/deal-decoded-scout.md) | Little Panda | M&A | Finds new $1B+ deals each weekday, scripts and renders up to 2 | 🔁 | [routine](routines/deal-decoded-scout.md) | **Keep** as a routine playbook. It runs in one loop that calls skills, which is the recommended shape. Add a fact-check subagent here before anything else (see below) |
| [`topic-picker`](https://github.com/BossDragon1120/Little-Panda-Studio/blob/main/agents/topic-picker.md) | Little Panda | All | Suggests the 3–5 best video ideas from finished notes, with hooks; makes only the ones I pick. Replaced `learning-notes-intake` | ✅ (waiting on notes) | [routine](routines/topic-picker.md) | **Keep** as a routine playbook. If sweeps get slow or sloppy as notes pile up, give note reading to parallel subagents (context isolation) |
| [`video-producer`](https://github.com/BossDragon1120/Little-Panda-Studio/blob/main/agents/video-producer.md) | Little Panda | All | From an idea I picked to a filed episode: hook, render, my voiceover, final MP4, episode file. Replaced `video-assembler` | ✅ | On request | **Convert to a skill.** It works with you across turns (waits for your pick, voiceover and approval), which needs the conversation a subagent loses |
| `tiktok-poster` | Little Panda | All | Posts approved videos | 💡 | — | **Retire or park.** Conflicts with the TikTok read-only rule in CLAUDE.md |
| [`engagement-analyst`](https://github.com/BossDragon1120/Little-Panda-Studio/blob/main/agents/engagement-analyst.md) | Little Panda | All | Weekly: what's working by theme, series, hook, length and day, with honest strength labels; updates insights.md for topic-picker. Replaced `engagement-tracker` | ✅ (needs metrics) | [routine](routines/engagement-analyst.md) | **Merge** into `engagement-report`. Both trigger on "how are my videos doing?"; one skill holding the judgment (cuts, strength labels, insights.md) plus the script removes the overlap. The routine then calls the skill |
| IMO program-management pack | _home TBD_ | M&A | Status update, meeting recap, RAID log, kickoff plan, stakeholder comms, exec brief, change plan, integration playbook, retro | 💡 | — | **Build as skills, not agents.** Each item is a format (status update, RAID log, exec brief…). Only generic formats go in a public repo |

## Audit: skills vs. agents (December 2026)

**The rule.** Default to one agent (Claude) with skills and tools. Use a separate agent (subagent) only for:
1. **Parallel work**, where each piece needs a fresh context (e.g. research fan-out)
2. **Context isolation**, where one loop measurably degrades from too much material
3. **Independent verification**, a checker that didn't produce the work it checks

A skill holds what a model can't know on its own: my formats, looks, standards, examples and guardrails. Generic know-how goes stale as models improve; trim it when a new model ships.

**What the audit found**
- **No agent here needs a separate context today.** The three routine agents (scout, picker, analyst) are playbooks run in one loop that calls skills. That's the recommended shape, so they stay as routine entry points.
- **Overlap to fix:** `engagement-analyst` and `engagement-report` both trigger on "how are my videos doing?" → merge.
- **Duplicates not to build:** `course-explainer-slides` (covered by `explainer-carousel`), `ai-vocab-*` (an option on existing skills), `course-explainer-script` (covered by existing steps).
- **The one subagent worth adding:** a **fact-check verifier** that rereads each Deal Decoded or explainer script against its sources without having written it. This puts the "never invent a figure" rule in a fresh context. Add it to `agent-ideas.md` before building.
- **Link check:** this table links to `Little-Panda-Studio` and `Learn-and-Reflect`, but the repos on GitHub are named `Little-Panda-Education` and `Upskilling-and-Subject-Matter-Expertise`. Rename the repos or update the links.

**Re-run this audit when a new model ships:** for each skill, run ~10 real examples with and without it. Delete anything that no longer changes the output.

## Ideas pipeline

New agent ideas start in [`agent-ideas.md`](https://github.com/BossDragon1120/Learn-and-Reflect/blob/main/agent-ideas.md) in Learn & Reflect, captured from every kind of note by the `agent-idea-capture` skill and linked to the note they came from. Any area counts, not only M&A. When one moves to 🛠️, add a row above with the repo it will live in.

Also on the list:
- Example agents and subagents for different use cases (after the agentic AI course)
- RAG course summary videos
- Documentation meetup presentation summaries
- Silicon deep dive (Tech topics)
