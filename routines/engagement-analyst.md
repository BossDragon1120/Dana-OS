# Routine: engagement-analyst

**Schedule:** weekly, Monday (Pacific)
**Track:** all
**Status:** 💡 proposed (turn on once there are metrics snapshots for posted videos)
**Runs:** the [`engagement-analyst`](https://github.com/BossDragon1120/Little-Panda-Studio/blob/main/agents/engagement-analyst.md) agent

## Inputs
- Little-Panda-Studio and Deal-Decoded: `metrics/*.csv` (TikTok numbers per video) and `episodes/` headers (theme, series, hook pattern, length, posted date)

## Outputs
- `reports/YYYY-MM-DD-engagement.md`: headline, what's working, what isn't, too early to tell, try next
- `insights.md` rewritten with current findings, which I and the video-producer read
- One message to me with the headline and anything I need to add

## Prompt
```
Run the engagement-analyst agent from github.com/BossDragon1120/Little-Panda-Studio
(agents/engagement-analyst.md). Follow it exactly, using the engagement-report skill
from the same repo. Send me one message with the headline, what to try next, and any
videos that need metrics.
```

## Guardrails
Only numbers the script produced, every finding labeled by strength. Advises only: never changes videos or notes, never posts. If it reads numbers from TikTok, it only reads my own analytics: no posting, liking, commenting, following, sharing, saving, messaging, settings or sign-in, and no browsing other people's videos.
