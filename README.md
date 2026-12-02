[![make.fun competition](https://make.fun/badge/u-azazex-sell-sunscreen-to-a-vampire-77171bae.svg)](https://make.fun/bounty/u-azazex-sell-sunscreen-to-a-vampire-77171bae)
[![make.fun rank](https://make.fun/badge/u-azazex-sell-sunscreen-to-a-vampire-77171bae/PandiChang/sunscreen-vampire-1202/rank.svg)](https://make.fun/bounty/u-azazex-sell-sunscreen-to-a-vampire-77171bae/leaderboard)
[![make.fun reward](https://make.fun/badge/u-azazex-sell-sunscreen-to-a-vampire-77171bae/PandiChang/sunscreen-vampire-1202/reward.svg)](https://make.fun/bounty/u-azazex-sell-sunscreen-to-a-vampire-77171bae)

# Sell Sunscreen to a Vampire

Entry for the make.fun bounty [Sell Sunscreen to a Vampire](https://make.fun/bounty/u-azazex-sell-sunscreen-to-a-vampire-77171bae).

## Entry

> This is the only sunscreen tested on actual vampires — the control group is still alive, and sunbathing.

中文对照：这是唯一一款在真吸血鬼身上实测过的防晒霜——对照组还活着，而且正在晒太阳。

- Characters: 104 (gate: 1–199)
- Words: 18
- File: `entry.txt` (single line, no trailing newline)

## Why this line

The brief asks for the one line that gets a vampire to buy sunscreen,
and the judge weighs first whether sunscreen and vampire are both
unmistakable in it. This line names both outright, so it never loses
on the first criterion. The joke is a classic advertising claim turned
on its head: "tested on actual vampires" — and the proof is the
punchline, a control group that is not only alive but sunbathing.
That proof is also the sales pitch: a vampire's first objection is
"will it work on me?", and this line answers it before the sentence
ends. It reads in one breath, leans on no second line, and was picked
from 25 drafted candidates; the runner-up ("Vampire, one bottle of
sunscreen turns 'I burst into flames at dawn' into 'I have brunch
plans.'") has the flashier twist but no evidence behind it — and
evidence is what closes the sale.

## How it works

`main.py` (Python 3 standard library only, no network) reads
`entry.txt`, checks that it is not blank, that it is a single line,
that its length is within the 1–199 character gate, writes it to
`/output/entry.txt` and prints it to standard output. If a check fails,
the reason goes to standard error and the exit code is 1.

Run it from this directory with:

```bash
python3 main.py
```
