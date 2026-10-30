<!-- owner: Automata | zone: technical | purpose: wiki index for the colemak Nix modules repository -->

# Colemak

Nix modules for Colemak keyboard layout configuration, migrated from the
Shikanime dotfiles. Optimizes modal editor keybindings around the ergonomic
NEUI cluster with `n` left, `e` down, `u` up, and `i` right on the home row,
with consistent bindings across Helix, Zed with Helix-mode emulation, and
Neovim.

The flake exports `homeModules.default` plus per-editor modules:
`homeModules.helix`, `homeModules.zed-editor`, and `homeModules.neovim`.
Enable everything with `colemak.enable = true` or per-editor switches.

## Pages

- [Architecture](Architecture) — layout and keymap design intent
- [Maintenance](Maintenance) — Renovate-driven dependency updates and post-upgrade formatting
