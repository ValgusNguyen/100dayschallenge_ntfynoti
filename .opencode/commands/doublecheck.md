---
description: Compare week N-1 with week N, write review<N>.md, commit it as $REVIEW, push to GitHub
subagent: false
---

Review the week that just ended: **week $1**. If no argument is given, infer N as the
highest week that has both `week<N>.md` and `workout<N>.md` and whose last day is in
the past, then state the N you picked before continuing.

Read `AGENT.md` first. Then read `week<N-1>.md`, `workout<N-1>.md`, `week<N>.md`,
`workout<N>.md`, and `review<N-1>.md` if it exists. Do not write the review until
you have the actuals below — a plan compared against itself proves nothing.

## 1. Gather the actuals

Read the week's daily logs first: every `logs/<YYYY-MM-DD>.md` whose date falls
inside week N (Monday–Sunday). These are written by `/report` and are the primary
source — do not re-ask me for anything already in them.

**Every missing day gets asked about again here — this is the weekend catch-up.**
Do not leave a day as a silent gap just because it had no log. For each day without
a log, ask me once for that day's food, steps, workout and sleep, then write
`logs/<date>.md` in the `/report` format before writing the review. Keep it to one
compact round: one line per missing day, four fields each.

If I cannot remember a field, record `not reported` for that field and list the day
under **Data gaps**. Never infer a missing day, and never fill it from the plan —
planned is not actual.

Then ask the rest in the same or a following short round:

- weight: **direction only** — down / flat / up / not recorded. Never numbers.
- any improvised food or missed session the logs do not show
- what got in the way, if it is not already in the Notes

Never ask me for a fact you can read from the files or the logs.

## 2. Write `review<N>.md`

Use exactly this structure:

```md
# Week N review — <one-line verdict>

## Verdict
<2–3 sentences: did the week do what it was planned to do?>

## Planned vs actual
| Area | Planned | Actual | Delta |
|---|---|---|---|
| Lifts | | | |
| Runs | | | |
| Walks / steps | | | |
| Sleep | | | |
| Food format | | | |

## What worked
<What moved, and the number that shows it moved. Cite the log file and date.>

## What didn't
<Separate execution failure from plan failure. A plan that was not executed is
not evidence the plan was wrong — say which one this was.>

## Diff from week N-1
<What changed between the two plans, what that change bought, what it cost.>

## One change for week N+1
<Exactly one change, or "hold". Never two. Name the metric that will show whether
it worked.>

## Data gaps
<Days with no log, fields marked not reported, and what would measure them next
week.>

## Evidence notes
<Label every causal claim strong / mixed / weak / unknown, and link the source
when the claim is not obvious from the plan files.>
```

Rules for the file:

- **No body weight, height, BMI, waist or body-composition numbers anywhere.** The
  repo is pushed to a remote. Direction only ("down", "flat", "up").
- Grams only. No calories, no kcal totals.
- Never write the word `AGENT.md` forbids.
- Do not invent numbers or studies. `not recorded` is a valid entry.
- If the evidence contradicts a recommendation, say so and follow the stronger
  evidence.

## 3. Commit and push

Before staging anything:

1. Run `git status --short` and `git remote -v`. If this is not a git repository or
   has no remote, **stop** and report exactly what is missing. Do not run `git init`
   and do not invent a remote.
2. Confirm `.ntfy-topic`, `.ntfy-credentials`, `.ntfy-token` and `.ntfy-server` are
   ignored: `git check-ignore -v .ntfy-topic .ntfy-credentials .ntfy-token .ntfy-server`.
   If any is not ignored, add it to `.gitignore` and re-check. **Never print the
   contents of those files, and never stage them.**

Then:

```sh
git add -A
git commit -m '$REVIEW: week <N> review'
git push
```

The commit message must begin with the literal prefix `$REVIEW`. If `git push`
fails, report the remote's error verbatim and leave the commit in place — do not
force-push.

Report: the file path, the commit hash, the branch, the remote, and the exact
commit message.
