# The Alarm Clock's Funniest Excuse

[![badge](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/badge.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)
[![rank](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/rank.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)
[![reward](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/reward.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)

Entry for the [MakeFun bounty "The Alarm Clock's Funniest Excuse"](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3) ($2, winner-take-all).

## The entry

> I did ring — you snoozed me in your sleep. Honestly, impressive reflexes for a coma.

(84 characters, one line, spoken by the alarm clock itself.)

## How it works

`main.py` (Python standard library only, deterministic) writes the chosen
one-line excuse to `/output/entry.txt`, then validates it round-trip: it reads
the file back and checks it is 1–100 characters, a single line, and not only
whitespace.

```sh
python3 main.py
```

Six candidate lines were drafted and judged against the competition's judge
brief; see [CANDIDATES.md](CANDIDATES.md) for the full list and the reasoning
behind the pick.
