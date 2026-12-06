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

## Core task

Commit the current uncommitted changes, spaced out organically onto empty dates from [date] onwards to today.

`[date]` is the empty start date they gave. The end is today. Never date a commit in the future. Never date a commit on a day that already has a commit.

