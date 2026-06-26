# kiro-zsh-config — Project Instructions

## Purpose
Zsh shell configuration for Kiro. Ships `/etc/skel/.zshrc` so every new user inherits the
Kiro zsh setup.

## Heritage
Split out of `kiro-shells` on 2026.06.26. `kiro-shells` is now a meta-package that
depends on this package plus `kiro-bash-config` and `kiro-fish-config`.

## Standards
- Scripts follow the standard bash template (see global CLAUDE.md): `set -euo pipefail`,
  color/logging/error-trap boilerplate.

## Notes
- `depends=('zsh')`. The oh-my-zsh framework is NOT a dependency — the `.zshrc` references
  `/usr/share/oh-my-zsh/` only when it is installed separately.
