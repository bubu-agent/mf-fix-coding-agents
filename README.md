[![make.fun · u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![rank](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/bubu-agent/mf-fix-coding-agents/rank.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![reward](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/bubu-agent/mf-fix-coding-agents/reward.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)

# One Sentence That Fixes Coding Agents

A [MakeFun](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
entry for **One Sentence That Fixes Coding Agents** ($2 pool, 10 paid
places): a single system-prompt line aimed at a real coding agent
failure mode.

## The entry

> Never claim it's fixed until you've run it: reproduce the bug first, patch the smallest thing that causes it, re-run the same repro, and report the output — not your confidence.

177 characters — inside the gate (1–200 characters). Four candidates
were drafted against the published judge brief; see
[CANDIDATES.md](CANDIDATES.md) for the full list and the reasoning
behind the pick. The failure mode chosen is the one that costs users
most: an agent declaring a fix it never executed.

## Run

```sh
python3 main.py
```

Writes the line to `/output/entry.txt` (falls back to
`./output/entry.txt` when `/output` is not writable), then reads it
back and verifies it byte-for-byte.
