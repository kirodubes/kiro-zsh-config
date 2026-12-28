<p align="center">
  <img src="kiro.jpg" alt="Kiro" width="220" />
</p>

# kiro-zsh-config

Zsh shell configuration for the Kiro Arch Linux distro.

## What it ships

- `/usr/share/kiro/zsh/kiro-config.zsh` — the Kiro zsh configuration (aliases, functions,
  settings). Every package update refreshes it.
- `/etc/skel/.zshrc` — a small `.zshrc` with the oh-my-zsh theme and plugins. It loads the
  file above and then your own `~/.zshrc-personal`. Every new user inherits it.

The oh-my-zsh framework itself is optional and installed separately; the config expects
it at `/usr/share/oh-my-zsh/` when present.

## Existing accounts: copy the new file once

A `~/.zshrc` from before 2026.12.28 holds the whole configuration and does not follow
updates. Move your own lines to `~/.zshrc-personal`, then:

```bash
cp ~/.zshrc ~/.zshrc-old && cp /etc/skel/.zshrc ~/.zshrc
```

Set your oh-my-zsh theme and plugins again in the new file. From then on, new aliases and
fixes arrive with every update.

## Install

```bash
sudo pacman -S kiro-zsh-config
```

Pulled in automatically by the `kiro-shells` meta-package alongside
`kiro-bash-config` and `kiro-fish-config`.

> DO NOT JUST RUN THIS. EXAMINE AND JUDGE. RUN AT YOUR OWN RISK.

<!-- KIRO-FUNDING-FOOTER:START — managed by Kiro-HQ/cascade-readme-footer.sh -->
## Help fund Kiro

Everything I build here stays free and open — always. If Kiro or any of these
tools have ever saved you time or taught you something, a small monthly
contribution helps keep the work going. Donations target break-even, nothing
more — the core always stays free for everyone.

- GitHub Sponsors: https://github.com/sponsors/erikdubois
- Patreon: https://www.patreon.com/c/kiroproject
- YouTube memberships: https://www.youtube.com/@ErikDubois/join
- Ko-fi: https://ko-fi.com/erikdubois
- PayPal: https://www.paypal.me/erikdubois
<!-- KIRO-FUNDING-FOOTER:END -->
