# kiro-zsh-config — Project Instructions

## Purpose
Zsh shell configuration for Kiro. Ships `/etc/skel/.zshrc` so every new user inherits the
Kiro zsh setup.

## Two-tier model (since 2026.12.28, same idea as kiro-fish-config)
- **Payload** (package-owned, overwritten on upgrade): `usr/share/kiro/zsh/kiro-config.zsh` holds all aliases,
  functions and settings. New aliases and fixes go **here**, never in the stub: only the payload reaches existing users.
- **Stub** (user-owned, never touched by upgrades): `etc/skel/.zshrc` loads the payload, then `~/.zshrc-personal`.
- The stub keeps the `# reporting tools` line as its last line: ATT and Fastfetch Tweak Tool write below it in `~/.zshrc`.
- The stub has its own interactive check: a `return` in the payload only leaves the payload.
- `ZSH_THEME=`, `plugins=` and the oh-my-zsh line stay in the **stub**: ATT rewrites `ZSH_THEME=` in `~/.zshrc`.

## Heritage
Split out of `kiro-shells` on 2026.06.26. `kiro-shells` is now a meta-package that
depends on this package plus `kiro-bash-config` and `kiro-fish-config`.

## Standards
- Scripts follow the standard bash template (see global CLAUDE.md): `set -euo pipefail`,
  color/logging/error-trap boilerplate.

## Notes
- `depends=('zsh')`. The oh-my-zsh framework is NOT a dependency — the `.zshrc` stub references
  `/usr/share/oh-my-zsh/` only when it is installed separately.
