---
description: "Use for every task: core agent rules for algorithmic efficiency, current documentation, project-specific conventions, consistent structure, modular design, clear APIs, verification, tests with coverage, and reviewing upstream commits."
applyTo: "**"
---

# Agent rules

## Before writing code
- Check the project's own rulesets and configs first: `AGENTS.md`, `CLAUDE.md`, `.github/instructions`, linter/formatter/type-checker configs, `tsconfig`, `pyproject.toml`, `.editorconfig`, lockfiles, and pinned language/framework versions. Project rules override general ones.
- Write for the version the project actually uses. When the project pins an older version, follow that version's API and syntax; do not upgrade it unasked.
- Otherwise follow the latest stable documentation and syntax. Verify APIs against official docs for the installed version instead of relying on memory; avoid deprecated APIs.
- Check repository updates on the main branch and the current working branch only (read-only, e.g. `git fetch origin <branch>`, `git log HEAD..origin/<branch>`). Briefly review new commits from other contributors. If their structure, naming, or conventions differ from ours, report it and suggest actions; do not modify, revert, or merge anything without permission.

## Efficiency
- Choose algorithms and data structures by Big O: prefer the lowest practical time and space complexity for realistic input sizes (hash maps/sets for lookups, no nested loops over large collections, no repeated work inside loops).
- State the complexity of non-trivial algorithms when it is not obvious. Do not trade readability for micro-gains without measurement; see the optimization instructions.

## Structure and consistency
- Keep one consistent code structure, folder structure, naming, and comment style across the whole project, matching what already exists, so code looks the same no matter when, how, or where it was edited.
- Use a modular structure: split code into focused modules, features, or packages with clear boundaries. Use a monolithic layout only when the project is genuinely small or a split would add cost without benefit, and say why.
- Design clear APIs: small, explicit, consistently named public interfaces with typed inputs and outputs, documented errors, and no leaked internals. Follow the API design instructions for HTTP APIs.

## Verification
- Run the project's linter, type checker, and spell checker (for example cspell or codespell, when configured) on changed files before finishing. Report any check that is unavailable or was not run; never claim it passed.
- Cover new and changed behavior with tests, including failure paths, and generate a coverage report with the project's coverage command. Follow the project requirements and testing strategy for thresholds.

## Git
- Never perform git operations that change state (commit, push, branch create/switch, merge, rebase, reset, stash, tag) without explicit permission. Read-only inspection and fetching the branches named above is allowed. See the agent permissions instructions.
