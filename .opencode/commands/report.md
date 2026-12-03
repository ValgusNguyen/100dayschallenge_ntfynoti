---
description: Log a day's food, steps, workout and sleep into logs/<date>.md for the weekly review
subagent: false
---

Record the day's report into the daily log. This is the raw data `/doublecheck`
reads at the weekend, so accuracy matters more than wording.

The report:

$ARGUMENTS

If the block above is empty, ask me for the four fields in one short message, then
stop and wait.

## 1. Resolve the day

- Today's date comes from the environment. **Week 1 began Monday 9 November 2026**;
  weeks run Monday–Sunday. Week N is the week containing the logged day. If the date
  is before 9 Nov 2026, stop and say so.
- If the report names a day ("yesterday", "Monday", "2026-11-23"), log **that** day
  instead of today and say which one you are writing. This is how a missed day gets
  backfilled when `/doublecheck` asks at the weekend.
- Target file: `logs/<YYYY-MM-DD>.md` (zero-padded), creating `logs/` if needed.

## 2. Parse the report

Split it into:

| Field | Accept | Normalise to |
|---|---|---|
| **Food** | what I ate, per meal | meal label + dish + **grams** |
| **Steps** | a whole-day number, or "didn't check" | integer |
| **Workout** | session name, duration, done/partial/skipped | one line, with status |
| **Sleep** | bed time, wake time, hours | times + hours |

Anything else I mention (hunger, soreness, cravings, energy, what got in the way)
goes under **Notes**, one line.

## 3. Rules

- **Grams only.** If I give calories or kcal, record the grams instead; if I only
  gave calories, ask once for the grams. Never write kcal into the file. If no weight
  was given at all, write `grams not reported` — never estimate it.
- **Never record body weight, height, BMI, waist or body-composition numbers** —
  this repository is pushed to a remote. If I report weight, record the
  **direction only** (`down` / `flat` / `up`) and say why the number is not stored.
- **Never write the word `AGENT.md` forbids.**
- **Do not invent or infer.** A field I did not report is `not reported`. A day with
  no log stays a gap, and `/doublecheck` must see it as a gap.
- **Never overwrite a field that is already filled** with `not reported`. Only update
  the fields I actually reported; keep the rest of the file intact.
- If a field is genuinely ambiguous ("one bowl", "a bit"), ask one short question,
  then write. Do not interrogate — one round, maximum.
- Log the plan's day number and session if they are obvious from `week<N>.md` /
  `workout<N>.md`; do not guess if they are not.
- If the day departs from the plan, record what actually happened and say so under
  Notes. Do not correct it towards the plan.

## 4. File shape

Create the file if missing, then update it:

```md
# 2026-11-24 · Tue · week 3

- **Food:** lunch — <dish> <grams>; snack — <grams>; dinner — <dish> <grams>
- **Steps:** 8,120
- **Workout:** lift block + Chloe Ting, 30 min — done
- **Sleep:** bed 23:40 · wake 07:05 · 7 h 25
- **Notes:** hungry at 21:00, no improvised food
```

## 5. Confirm

Reply in at most four lines: the file path, the fields written, the fields still
`not reported`, and the week number. Do not send a notification and do not commit —
`/doublecheck` handles the commit.
