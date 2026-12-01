# Routine: topic-picker

**Schedule:** weekly, Sunday (Pacific)
**Track:** all
**Status:** 💡 proposed (turn on once there are notes marked `status: done`)
**Runs:** the [`topic-picker`](https://github.com/BossDragon1120/Little-Panda-Studio/blob/main/agents/topic-picker.md) agent

## Inputs
- Learn-and-Reflect: course, meetup, research, book and podcast notes marked `status: done` with `video: none` or `idea`
- Little-Panda-Studio: `episodes/` (what's already made, and the theme of recent videos) and `ideas/` (what's already been pitched)

## Outputs
- `ideas/YYYY-MM-DD-picks.md` in Little-Panda-Studio: 3–5 video ideas, each with hook options from `tiktok-hook`
- `video: idea` on each shortlisted note
- One message to me with the shortlist

## Prompt
```
Run the topic-picker agent from github.com/BossDragon1120/Little-Panda-Studio
(agents/topic-picker.md) as a weekly sweep. Follow it exactly, using the tiktok-hook
skill from the same repo. Stop after sending me the shortlist; don't make any videos.
```

## Guardrails
Suggests only: nothing gets made until I pick it. The only edit allowed in Learn-and-Reflect is the `video` field. Never post.
