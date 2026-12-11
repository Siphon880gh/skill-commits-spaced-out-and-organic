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

## Split uncommitted work

Uncommitted work is the only material. Break it into topic groups as if the notes were written over time.

- Group by folder / theme (Linux notes vs Codex notes vs one article series).
- Size the groups to fit the cadence and the empty eligible days between `[date]` and today.
- Match this repo's commit message style: quoted basenames joined by `;`

```
"Note A.md";"Note B.md"
```

- Keep author name and email as in recent commits. Do not change git config.
- The message has no `Co-authored-by` trailer for an AI assistant. Author and committer stay the human from recent commits.
- Do not reset, rebase, or amend existing commits.
- Do not include files that are already committed and unchanged.

Cadence vs group count:

| Cadence | How to split |
|---|---|
| everyday | About one commit on each empty eligible day. Split or merge groups so you can fill those days. |
| multiple times a day | Smaller groups. 2–4 commits on an active empty day, in session clusters. |
| every so often | Fewer, larger groups. Active empty days with 1–3 commits, then irregular gaps. |

## Place dates

Eligible days are empty calendar days from `[date]` through today, minus avoided weekdays. Skip any day that already has a commit. If they chose **no weekends**, skip Saturday and Sunday. If they chose **weekends any time**, Saturday and Sunday stay eligible at any hour.

Eligible clock times are the local day minus avoided hours. Each offered option already pairs a weekday window with a weekend rule. Apply both sides.

- Use this repo's existing timezone offset (usually `-0700` / `-0800`).
- Never place a commit in an avoided hour or weekday.
- **Weekday evenings before sleep** — weekdays after work and before sleep (about **18:00–23:00** local). Avoid work hours (default **09:00–18:00**) and after-sleep late night.
- **Weekdays any time** — any hour on weekdays, including work hours.
- **Weekday late nights** — weekdays about **23:00–04:00** local. A stamp after midnight belongs to that next calendar day, which must still be an empty eligible day.
- **Weekday work hours** — weekdays about **09:00–18:00** local.
- **Weekends any time** — Saturday and Sunday, any hour, unless they named a narrower weekend window.
- **No weekends** — skip Saturday and Sunday.
- Sensible single choices are the eight combinations in the question. A sensible multi-select is two weekday windows that do not overlap and share the same weekend rule, such as weekday evenings before sleep and weekday late nights, both with weekends any time. Apply every selected side.
- If they are working and gave no hours, and did not pick one of the options above, default avoid is **weekdays 09:00–18:00** local. Evenings, late nights, and weekends are allowed unless they said otherwise.
- These vaults commonly land in evening / late-night sessions (about 20:00–04:00) when no avoid window and no "before sleep" choice blocks that.
- Times must look organic: irregular minutes and seconds, uneven gaps, not a metronome.
- Session clusters are good (two commits 45–120 minutes apart, then a longer gap).
- Set both `GIT_AUTHOR_DATE` and `GIT_COMMITTER_DATE` to the same stamp.

Cadence on the calendar (empty days only):

- **everyday** — one commit on each empty eligible day. Vary the hour.
- **multiple times a day** — several commits on most empty eligible days, clustered into 1–2 sessions (for example evening, then later that night).
- **every so often** — skip 1–4 empty eligible days at irregular intervals. Do not hit every empty day.

