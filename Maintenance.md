<!-- owner: Automata | zone: technical | purpose: how colemak keeps its flake inputs and formatting current -->
# Maintenance

## Dependency Updates

Renovate drives dependency upkeep from `.github/renovate.json`:

- Extends `config:best-practices` and `security:openssf-scorecard`.
- The `nix` manager is enabled, so flake inputs get update PRs.

## Post-Upgrade Formatting

Every update branch is reformatted automatically before it is pushed:

```json
"postUpgradeTasks": {
  "commands": ["nix fmt"],
  "executionMode": "branch",
  "fileFilters": ["**/*.nix"],
  "installTools": { "nix": {} }
}
```

`executionMode: branch` runs `nix fmt` once per branch (not per update), and
`fileFilters` keeps the task scoped to Nix sources.

`allowedCommands` is deliberately absent: Renovate reserves it for global
configuration, so a repository-level entry is ignored (Renovate 44 enforces
the scope and warns on every run). The setting was dropped in #54.

## Bot PR Review Policy

Bot-authored PRs — Renovate updates included — are led by the reviewer, not the
author. Per [`AGENTS.md`](https://github.com/shikanime-labs/colemak/blob/main/AGENTS.md),
the bot author never acts on review comments, so the reviewer applies the
verdict at review time: merge clean PRs, fix or close broken ones, instead of
commenting and waiting.
