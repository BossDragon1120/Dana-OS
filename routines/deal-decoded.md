# Routine: deal-decoded

**Schedule:** weekdays, morning (Pacific)
**Track:** M&A
**Status:** 🔁 running
**Runs:** the [`deal-decoded`](https://github.com/BossDragon1120/Little-Panda-Studio/blob/main/deal-decoded/agents/deal-decoded.md) agent

## Inputs
- M&A announcements since the previous weekday (8-Ks, press releases)
- Existing Deal Decoded scripts, so it skips deals already covered

## Outputs
- Up to 2 scripts: `ma-<buyer>-<target>-talk-track.md`
- A silent MP4 for each: `deal-decoded-<buyer>-<target>.mp4`
- One summary message to me

## Prompt
```
Run the deal-decoded agent from github.com/BossDragon1120/Little-Panda-Studio
(deal-decoded/agents/deal-decoded.md). Follow it exactly, using the deal-decoded-script and
deal-decoded-video skills from the same repo. Send me one summary message when done.
```

## Guardrails
Primary sources only. Never post or publish. Message only me.
