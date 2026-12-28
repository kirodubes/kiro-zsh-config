# Changelog

## 2026.12.28

### Aliases and fixes now arrive with a normal update

- **What Changed:** the configuration moved from the user's copy to `/usr/share/kiro/zsh/kiro-config.zsh`, which every update refreshes.
  `~/.zshrc` is now a small file that loads it, the way fish already worked. Existing users copy the new file once
  (`cp ~/.zshrc ~/.zshrc-old && cp /etc/skel/.zshrc ~/.zshrc`); before this, a fix like the new `unlock` only reached new users.
- **Technical Details:** aliases moved word for word; an interactive shell with the old file and one with the new pair give identical aliases,
  functions, options and environment. `~/.zshrc-personal` still loads last. The `# reporting tools` line stays in the user's file for ATT and
  Fastfetch Tweak Tool. The oh-my-zsh theme and plugins stay there too, because ATT sets the theme in it.
- **Files Modified:** `etc/skel/.zshrc`, `usr/share/kiro/zsh/kiro-config.zsh` (new), `README.md`, `CLAUDE.md`; PKGBUILD and install message

### `unlock` looks before it removes the lock

- **What Changed:** `unlock` runs `kiro-unlock` (kiro-system-files) when it is there: it refuses while an update is still running. Without that command it
  works as before.
- **Files Modified:** `etc/skel/.zshrc`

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
