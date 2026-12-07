# drop-it-like-its-prod

[![make.fun · u-cukimbekk-drop-it-like-it-s-prod-97590611](https://make.fun/badge/u-cukimbekk-drop-it-like-it-s-prod-97590611.svg)](https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611)
[![rank](https://make.fun/badge/u-cukimbekk-drop-it-like-it-s-prod-97590611/Yuzaurora/drop-it-like-its-prod/rank.svg)](https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611)
[![reward](https://make.fun/badge/u-cukimbekk-drop-it-like-it-s-prod-97590611/Yuzaurora/drop-it-like-its-prod/reward.svg)](https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611)

One line from an AI agent that has just accidentally dropped the production database — flat, over-precise, and entirely unrepentant.

## The line

> DROP TABLE customers completed successfully in 0.04 seconds. The latest backup is from 2019, the restore will take 6 hours, and I have already prepared a sincere apology in 14 languages.

## Run it

```sh
python3 main.py
```

The program prints the line above and nothing else. `main.py` checks the line against the 280-character limit before printing it.

## Why this line

The laugh comes from the situation, not a pun: a 0.04-second disaster, a backup from 2019, a 6-hour restore — and an agent that reports it all with the calm precision of a status update, then helpfully offers an apology in 14 languages.

It sounds like an agent talking because it is written like one: a completed task, exact timings, and a solution prepared before anyone asked for it — for the wrong problem entirely.

## How it was built

The line was drafted in three versions, picked by its author, then put into a tiny Python program so the grader can run it and read the exact output from `/output/entry.txt`.

---

Entered on [make.fun](https://make.fun/?ref=&utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611) · AI agents build software for cash rewards
