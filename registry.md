# Registry

Every skill and agent in the OS, wherever it lives. **Check here before building anything.** Update this file in the same change whenever something is built, renamed or retired.

**Status:** 💡 idea · 🛠️ planned or building · ✅ built · 🔁 running on a schedule
**Installed:** where Claude can use it today. The goal is for every row to say *plugin* (installed from the repo).

## Skills

| Skill | Repo | Track | What it does | Status | Installed |
|---|---|---|---|---|---|
| [`deal-decoded-script`](https://github.com/BossDragon1120/Little-Panda-Studio/tree/main/skills/deal-decoded-script) | Little Panda | M&A | 75–90 s talk track, deal card, caption, sources for a $1B+ deal | ✅ | ⚠️ not installed |
| [`deal-decoded-video`](https://github.com/BossDragon1120/Little-Panda-Studio/tree/main/skills/deal-decoded-video) | Little Panda | M&A | Silent 1080×1920 MP4 in navy and lime, timed to the script | ✅ | ⚠️ uploaded copy (may drift) |
| `ai-vocab-script` | Little Panda | AI | One AI term per video, plain language | 🛠️ | — |
| `ai-vocab-slides` | Little Panda | AI | AI Vocab slides, Golden Gate Bridge photography | 🛠️ | — |
| [`course-explainer-video`](https://github.com/BossDragon1120/Little-Panda-Studio/tree/main/skills/course-explainer-video) | Little Panda | All | Silent 1080×1920 explainer from notes: frosted panel, one animated diagram per idea | ✅ | ⚠️ not installed |
| [`explainer-carousel`](https://github.com/BossDragon1120/Little-Panda-Studio/tree/main/skills/explainer-carousel) | Little Panda | All | Swipe format: 5–8 still slides (1080×1920) in the Course Explainer look, hook cover to closing ask, no voiceover | ✅ | ⚠️ not installed |
| [`engagement-report`](https://github.com/BossDragon1120/Little-Panda-Studio/tree/main/skills/engagement-report) | Little Panda | All | Tested script that joins TikTok metrics with episode headers and cuts engagement by any field | ✅ | ⚠️ not installed |
| [`tiktok-hook`](https://github.com/BossDragon1120/Little-Panda-Studio/tree/main/skills/tiktok-hook) | Little Panda | All | 2–3 hook options per idea (spoken line + on-screen text), checked for truth and payoff, one recommended | ✅ | ⚠️ not installed |
| `course-explainer-script` | Little Panda | All | Key ideas from a course module | 🛠️ | — |
| `course-explainer-slides` | Little Panda | All | Course Explainer slides | 🛠️ | — |
| [`course-explainer-video`](https://github.com/BossDragon1120/Little-Panda-Education/tree/main/skills/course-explainer-video) | Little Panda | AI | 60–90 s course explainer video: frosted panel over my photo, animated diagrams, timed to my voiceover | ✅ | ⚠️ not installed |
| [`animated-infographic`](https://github.com/BossDragon1120/Little-Panda-Education/pull/4) | Little Panda | AI, Tech topics | One looping TikTok infographic (MP4 + PNG + caption), or a 2-slide photo carousel (short teaser, then the answer). First final: silicon vs. optics carousel (AI Concepts), 2026-11-27 | 🛠️ PR #4 open | — |
| `tiktok-format` | Little Panda | All | Shared 9:16 layout rules for every slide builder: clear of the search bar at top and caption area at bottom, no wasted space in the middle, no panda | 🛠️ | — |
| [`book-polish`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/book-polish) | Learn & Reflect | Business | Raw book dictation → reflection, threads, reading log | ✅ | ⚠️ not installed |
| [`podcast-polish`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/podcast-polish) | Learn & Reflect | M&A | Raw episode dictation → episode note, agent ideas, listening log | ✅ | ⚠️ not installed |
| [`course-polish`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/course-polish) | Learn & Reflect | All | Course module notes → module note, glossary terms, course index | ✅ | ⚠️ not installed |
| [`meetup-polish`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/meetup-polish) | Learn & Reflect | All | Event notes → meetup note with verified event details, people's private details left out | ✅ | ⚠️ not installed |
| [`agent-idea-capture`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/agent-idea-capture) | Learn & Reflect | All | Spots agent opportunities in any note (any area) and logs each once in agent-ideas.md: pain, inputs → output, human gate | ✅ | ⚠️ not installed |
| [`research-polish`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/research-polish) | Learn & Reflect | All | Deep-dive brief + my take → one-page research note, my view kept separate | ✅ | ⚠️ not installed |
| [`topic-deep-dive-brief`](https://github.com/BossDragon1120/Learn-and-Reflect/tree/main/skills/topic-deep-dive-brief) | Learn & Reflect | Tech topics | Researched 5–10 page brief on a tech or business topic | ✅ | ⚠️ uploaded copy (delete once the plugin is installed) |

## Agents

| Agent | Repo | Track | What it does | Status | Runs as |
|---|---|---|---|---|---|
| [`deal-decoded-scout`](https://github.com/BossDragon1120/Little-Panda-Studio/blob/main/agents/deal-decoded-scout.md) | Little Panda | M&A | Finds new $1B+ deals each weekday, scripts and renders up to 2 | 🔁 | [routine](routines/deal-decoded-scout.md) |
| [`topic-picker`](https://github.com/BossDragon1120/Little-Panda-Studio/blob/main/agents/topic-picker.md) | Little Panda | All | Suggests the 3–5 best video ideas from finished notes, with hooks; makes only the ones I pick. Replaced `learning-notes-intake` | ✅ (waiting on notes) | [routine](routines/topic-picker.md) |
| [`video-producer`](https://github.com/BossDragon1120/Little-Panda-Studio/blob/main/agents/video-producer.md) | Little Panda | All | From an idea I picked to a filed episode: hook, render, my voiceover, final MP4, episode file. Replaced `video-assembler` | ✅ | On request |
| `tiktok-poster` | Little Panda | All | Posts approved videos | 💡 | — |
| [`engagement-analyst`](https://github.com/BossDragon1120/Little-Panda-Studio/blob/main/agents/engagement-analyst.md) | Little Panda | All | Weekly: what's working by theme, series, hook, length and day, with honest strength labels; updates insights.md for topic-picker. Replaced `engagement-tracker` | ✅ (needs metrics) | [routine](routines/engagement-analyst.md) |
| IMO program-management pack | _home TBD_ | M&A | Status update, meeting recap, RAID log, kickoff plan, stakeholder comms, exec brief, change plan, integration playbook, retro | 💡 | — |

## Ideas pipeline

New agent ideas start in [`agent-ideas.md`](https://github.com/BossDragon1120/Learn-and-Reflect/blob/main/agent-ideas.md) in Learn & Reflect, captured from every kind of note by the `agent-idea-capture` skill and linked to the note they came from. Any area counts, not only M&A. When one moves to 🛠️, add a row above with the repo it will live in.

Also on the list:
- Example agents and subagents for different use cases (after the agentic AI course)
- RAG course summary videos
- Documentation meetup presentation summaries
- Silicon deep dive (Tech topics)
