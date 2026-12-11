---
name: space-out-commits
description: >-
  By Weng (Weng Fei Fung). Chooses the Obsidian-note path or the codebase
  path for spacing uncommitted work onto empty commit days, with no AI
  co-author. Use when the user wants organic commit dates, to space out
  uncommitted notes or code, to land a mega-update as if developed over time,
  or mentions portfolio-style git history, and neither Obsidian/SKILL.md nor
  Code/SKILL.md is already the file being followed.
---

# Space Out Commits

This file only chooses the path. Do not commit from here. Dates, grouping, and messages are in the skill you open. Follow exactly one. Do not mix them.

- Notes in an Obsidian vault: [Obsidian/SKILL.md](Obsidian/SKILL.md)
- A codebase: [Code/SKILL.md](Code/SKILL.md)

## Which path

Follow **Obsidian** when any of these is true:

- The user says Obsidian, a vault, or notes
- The repo is a Content-Published vault: `3d`, `Biz`, `Dev`, `Health`, or `Home`
- The repo root has `.obsidian/` and the uncommitted changes are notes

Follow **Code** when any of these is true:

- The user says codebase, source, app, library, package, or feature commits
- The uncommitted changes are source, tests, or project config
- The repo has a software manifest and no `.obsidian/` directory

A vault stays Obsidian when a note is about code. A software repo stays Code when the change includes a README or docs.

Software manifests include `package.json`, `pyproject.toml`, `setup.py`, `Cargo.toml`, `go.mod`, `pom.xml`, `build.gradle`, `composer.json`, `Gemfile`, `mix.exs`, `Package.swift`, and `*.csproj`.

## When it is not obvious

Ask once which path to follow, then open that skill. Do not guess when:

- The user did not name a path, the repo has both `.obsidian/` and a software manifest, and the uncommitted changes include both notes and source
- The user's words and the files disagree (they said notes and the diff is source, or they said code and the diff is vault notes)
- The repo is markdown only, it has no `.obsidian/` directory, and the user did not say notes or code

If they already named the path, or only one list above matches, do not ask. Open that skill and follow it from the top.

If both lists match and none of the cases above already told you to ask, follow Obsidian when the repo is a Content-Published vault or the root has `.obsidian/`. Otherwise ask once.

If more than one git repo is in play and they did not say which, ask which repo before choosing the path.
