<!-- owner: Automata | zone: technical | purpose: wiki index for the colemak Nix modules repository -->

# Colemak

Nix modules for Colemak keyboard layout configuration, migrated from the
Shikanime dotfiles. Optimizes modal editor keybindings around the ergonomic
NEUI cluster with `n` left, `e` down, `u` up, and `i` right on the home row,
with consistent bindings across Helix, Zed with Helix-mode emulation, and
Neovim.

The flake exports `homeModule`, `homeModules.default`, and
`homeModules.colemak`; the per-editor configurations are imported inside
`modules/home/default.nix` and gated by `colemak.<editor>.enable`
switches.

## Pages

- [Architecture](Architecture) — layout and keymap design intent
- [Maintenance](Maintenance) — Renovate-driven dependency updates and formatting; canonical page in `docs/maintenance.md`

## Contribution

Blank issues are disabled. Open issues through the
[org issue templates](https://github.com/shikanime-labs/.github/tree/main/.github/ISSUE_TEMPLATE);
usage questions go to
[shikanime-labs/manifests Discussions](https://github.com/shikanime-labs/manifests/discussions)
before an issue is opened.
