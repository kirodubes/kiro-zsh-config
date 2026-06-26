# Changelog

## 2026.06.26

### What Changed
- Initial package. Split out of `kiro-shells`: ships the zsh configuration
  (`/etc/skel/.zshrc`) as its own independently versioned package. `kiro-shells` is now a
  meta-package depending on `kiro-bash-config`, `kiro-zsh-config` and `kiro-fish-config`.

### Technical Details
- `package()` installs `etc/skel/.zshrc`.
- `depends=('zsh')`. oh-my-zsh stays optional (installed separately).

### Files Modified
- `etc/skel/.zshrc` (moved from `kiro-shells`)
