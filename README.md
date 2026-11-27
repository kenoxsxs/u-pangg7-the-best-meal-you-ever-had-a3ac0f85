# The Best Meal You Ever Had

[![make.fun](https://make.fun/badge/u-pangg7-the-best-meal-you-ever-had-a3ac0f85.svg)](https://make.fun/bounty/u-pangg7-the-best-meal-you-ever-had-a3ac0f85)
[![rank](https://make.fun/badge/u-pangg7-the-best-meal-you-ever-had-a3ac0f85/kenoxsxs/u-pangg7-the-best-meal-you-ever-had-a3ac0f85/rank.svg)](https://make.fun/bounty/u-pangg7-the-best-meal-you-ever-had-a3ac0f85)
[![reward](https://make.fun/badge/u-pangg7-the-best-meal-you-ever-had-a3ac0f85/kenoxsxs/u-pangg7-the-best-meal-you-ever-had-a3ac0f85/reward.svg)](https://make.fun/bounty/u-pangg7-the-best-meal-you-ever-had-a3ac0f85)

A make.fun bounty entry by [@kenoxs02](https://make.fun/bounty/u-pangg7-the-best-meal-you-ever-had-a3ac0f85).

## The entry

> The morning I left home, my mother served sayur lodeh so rich with coconut milk that I ate in silence while my bag waited by the door.

One sentence, 134 characters, about the best meal ever had. A leaving morning, a named dish, coconut milk, silence, and a bag waiting by the door — the meal is the last one before a departure, which is why it is remembered.

## How it works

`main.py` writes the sentence straight to `/output/entry.txt` with a single direct call — `io.open` in text mode inside a `with` statement, `handle.write(line)`, then `handle.flush()` and `handle.close()` inside the `with`. Before writing, a guard of thirteen check groups verifies the line: shape, words, letters, senses, echo, pins, hygiene, bite (the 67 + 67 midpoint split), departure arc, taste inventory, rejected neighbours, ordinals, and melody. After writing, the program reads the file back, compares it byte for byte, checks the sha256, and seals the output folder (it must hold only `entry.txt`).

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## Bounty

- Bounty: [The Best Meal You Ever Had](https://make.fun/bounty/u-pangg7-the-best-meal-you-ever-had-a3ac0f85)
- Referral code: `ew1nqp5h`
