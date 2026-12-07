---
name: space-out-commits
description: >-
  Commits the current uncommitted notes on days that have no commits yet,
  so a vault's history looks gradual. Use when the user wants organic
  commit dates or to space out uncommitted work.
---

# Space Out Commits

These Content-Published vaults (3d, Biz, Dev, Health) often accumulate unpublished notes. This skill commits only that uncommitted work, dated across days that currently have no commits so the history looks gradual.

Do not rewrite existing commits. The only commits this skill writes are new commits from the current uncommitted changes.

## Inspect first

Read-only inspect before asking, so you can show which dates have no commits:

```bash
git status -sb
git log --pretty=format:'%H %ai %s' -30
git log --pretty=format:'%ad' --date=short
```

Build the set of dates that already have at least one commit. Choosable dates are calendar days in a recent window through today that have **no commits**. Never offer a date that already has a commit.

If there are no uncommitted changes (working tree and index clean, nothing untracked that belongs in this vault), stop. There is nothing for this skill to commit.

Note the latest existing commit timestamp, timezone offset, and whether `origin` tracks this branch.

Use at least the last 60 days, or from the oldest recent cluster through today if that window is shorter. List empty dates when the set is small enough to scan; otherwise list the taken dates and say every other day in that window through today is available.

## Ask first

If the user has not already answered these, ask before writing any commits. Make both of these facts explicit in the question — not only in this skill file:

- **The dates they can choose are days that currently have no commits.** Show those empty dates (or the empty range). Do not ask them to pick a date that already has a commit.
- **The commits we will write are only the current uncommitted changes.** Existing commits stay as they are. We are not rewriting today's commits or any earlier history.

Then ask:

1. The date they want to space out from — must be one of the empty dates you listed
2. Whether they want it to space out everyday, multiple times a day, or every so often up to today (still only on empty dates)
3. Which times those commits should use. Offer all of these week + weekend combinations. Multiple selection is allowed when the pair still fits together:
   - Weekday evenings before sleep, and weekends any time
   - Weekday evenings before sleep, and no weekends
   - Weekdays any time, and weekends any time
   - Weekdays any time, and no weekends
   - Weekday late nights, and weekends any time
   - Weekday late nights, and no weekends
   - Weekday work hours, and weekends any time
   - Weekday work hours, and no weekends
   They can also name a time period in the day or weekdays they want to avoid (eg. they're working).

Do not invent answers. If they pick one of those combinations without custom hours, use the matching window below. If they say they are working but omit hours or days, ask for the avoid window.

If they pick more than one option, keep every choice that still fits together. If the combination does not make sense, do not guess — say why it conflicts and ask them to pick again. Wait for the user.

Combinations that do not make sense include:

- Any option **with weekends** together with any option **with no weekends**
- **Weekdays any time** together with a narrower weekday window (evenings before sleep, late nights, or work hours), whether or not the weekend side matches. Any time already covers that window.
- A weekday-only choice or a weekend-only choice with no paired side, when it is unclear whether the other half of the week is in or out. The options above already pair them. Do not offer "weekends" or "no weekends" by themselves.

If they name a date that already has a commit, tell them that date is taken and ask them to pick from the empty dates.

## Core task

Commit the current uncommitted changes, spaced out organically onto empty dates from [date] onwards to today.

`[date]` is the empty start date they gave. The end is today. Never date a commit in the future. Never date a commit on a day that already has a commit.

