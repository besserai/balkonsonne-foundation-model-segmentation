# AGENTS.md

Guidance for coding agents in `balkonsonne-foundation-model-segmentation`. See `README.md` for what this repo does and how to run it.

## Guardrails

1. Never commit or push unless the user explicitly asks. `main` is the production branch.
2. Model weights stay out of git (see `README.md`); never commit large binaries.

## Notion & releases (shared rules for all BalkonSonne repos)

Planning and status live in Notion (Software Dev → **Features**, **Bugs**, **Versions**). The BalkonSonne repos are `poc-balkonsonne` (the app), `balkonsonne-backend`, `balkonsonne_landingpage` and `balkonsonne-foundation-model-segmentation`. This section is identical in every repo's `AGENTS.md` — change it in all four at once.

Agent rules go into `AGENTS.md`; `CLAUDE.md` only imports it (`@AGENTS.md`). Never add rules to `CLAUDE.md` directly.

### Linking work

1. Every change belongs to a Notion Feature (`FEAT-n`) or Bug (`BUG-n`). Name branches `feat/FEAT-n-short-desc` or `fix/BUG-n-short-desc` and put the ID in the PR title.
2. When you create a GitHub issue or PR, append one line `#<number> <PR|Issue> <URL>` to the Notion item's property for this repo: `PR poc`, `PR backend`, `PR landingpage` or `PR foundation-model-segmentation`. Never overwrite existing lines.
3. Put the Notion item's URL into the issue/PR description, so the link runs both ways.
4. The user merges. Once **all** PRs listed on an item are merged, set its Status to `Resolved` (Bugs) or `✅ Done (win 🏆)` (Features). If a feature only partly succeeded or failed, ask the user which Done status applies.
5. At the start of a session, check open Notion items that list PRs for this repo and update the status of any whose PRs are all merged.
6. Status is tracked **only in Notion** — don't duplicate it in repo files (no status markers or done-checkboxes for whole items).

### Versioning & releases

- Each repo has its own [SemVer](https://semver.org/) version and Git tags `vX.Y.Z`.
- Before 1.0.0, a breaking change to an interface another repo uses bumps the **minor** version (from 1.0.0 on: the major version). After such a change, check the other repos for compatibility.
- Version source: `package.json` (`poc-balkonsonne`, `balkonsonne_landingpage`) or the newest version heading in `CHANGELOG.md` (`balkonsonne-backend`, `balkonsonne-foundation-model-segmentation`).
- Release steps:
  1. Move the `[Unreleased]` entries in `CHANGELOG.md` ([Keep a Changelog](https://keepachangelog.com/en/1.1.0/)) under a new `## [X.Y.Z] - YYYY-MM-DD` heading and bump the version.
  2. Create a Notion **Versions** entry: title `X.Y.Z` for `poc-balkonsonne`, `<repo> X.Y.Z` for the others (e.g. `backend 0.2.0`); set `Repo` and `Date Released`.
  3. Link the shipped Features (`released in Ver.`) and Bugs (`Resolved in Version`) to that entry. A cross-repo feature links to every repo version it shipped in.
  4. Creating and pushing the tag `vX.Y.Z` is a push — only on the user's explicit request. Deployments stay human-only.
