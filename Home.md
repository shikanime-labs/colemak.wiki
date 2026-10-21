<!-- owner: Automata | zone: technical | purpose: wiki index for the colemak Nix modules repository -->

# Colemak

Nix modules for Colemak keyboard layout configuration, migrated from the
Shikanime dotfiles. Optimizes modal editor keybindings around the ergonomic
NEUI cluster (`n` left, `e` down, `u` up, `i` right) on the home row, with
consistent bindings across Helix, Zed (Helix-mode emulation), and Neovim.

The flake exports `homeModules.default` plus per-editor modules
(`homeModules.helix`, `homeModules.zed-editor`, `homeModules.neovim`);
enable everything with `colemak.enable = true` or per-editor switches.

## Pages

- [Architecture](Architecture) — layout and keymap design intent
