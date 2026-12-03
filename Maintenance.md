<!-- owner: Automata | zone: technical | purpose: how colemak keeps its flake inputs and formatting current -->
# Maintenance

Canonical page: [docs/maintenance.md](https://github.com/shikanime-labs/colemak/blob/main/docs/maintenance.md) — this summary links there; the in-repo doc is the versioned source of truth.

## Dependency Updates

Renovate drives dependency upkeep from `.github/renovate.json`: extends
`config:best-practices` and `security:openssf-scorecard`, with the `nix`
manager enabled so every flake input gets update PRs. There is no
`postUpgradeTasks` block — it was removed in
[#66](https://github.com/shikanime-labs/colemak/pull/66) because the
Mend-hosted Renovate app only runs post-upgrade commands on its global
allowlist and `nix fmt` is not on it.

## Formatting

Formatting is enforced locally through devlib-wired treefmt and git-hooks
pre-commit hooks, and in CI by `nix flake check` on both architectures.

## Bot PR Review Policy

Bot-authored PRs are led by the reviewer: merge clean ones, fix or close
broken ones, never comment-and-wait (see `AGENTS.md`).
