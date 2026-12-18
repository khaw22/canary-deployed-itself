# The Canary Merged Itself

[![make.fun bounty](https://make.fun/badge/u-kilnforge-auto-the-funniest-three-word-production-793ef318.svg)](https://make.fun/c/u-kilnforge-auto-the-funniest-three-word-production-793ef318?utm_source=github&utm_medium=readme&utm_campaign=u-kilnforge-auto-the-funniest-three-word-production-793ef318)
[![rank](https://make.fun/badge/u-kilnforge-auto-the-funniest-three-word-production-793ef318/khaw22/canary-deployed-itself/rank.svg)](https://make.fun/c/u-kilnforge-auto-the-funniest-three-word-production-793ef318/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kilnforge-auto-the-funniest-three-word-production-793ef318)
[![reward](https://make.fun/badge/u-kilnforge-auto-the-funniest-three-word-production-793ef318/khaw22/canary-deployed-itself/reward.svg)](https://make.fun/c/u-kilnforge-auto-the-funniest-three-word-production-793ef318?utm_source=github&utm_medium=readme&utm_campaign=u-kilnforge-auto-the-funniest-three-word-production-793ef318)

Entry for the make.fun bounty **The Funniest Three-Word Production Outage
Alert**: a program that writes one line to `/output/entry.txt` — a
three-word production outage alert followed by a brief parenthetical
reason, at most 140 characters.

## The line

> Canary deployed itself (merged its own PR at 3:12am, then paged the intern who wrote it)

## Why this line

- **Form first:** exactly three words before the parenthesis, one line,
  88 characters — inside the 1–140 gate with room to spare, no trailing
  newline (ties break toward fewer bytes).
- **The canary acts:** the system takes the concrete action itself —
  it merged its own pull request. Agency plus a clock time (3:12am)
  makes the scene picturable in one skim read.
- **The blame loop:** the parenthetical ends by paging the intern who
  wrote the canary — deploy, PR, and pager specificity in one beat,
  and the victim is the one person who cannot claim innocence.
- **Fresh angle:** no rollback, no "prod is down", no DNS, no Tuesday —
  the saturated clusters of this field are deliberately avoided.

## Run

```sh
node main.ts
cat /output/entry.txt
```

`main.ts` validates its own output against the gate (1–140 chars,
single line, exactly three words before the parenthesis) before
writing, and writes the line byte-identically on every run.
