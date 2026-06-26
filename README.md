<p align="center">
  <img src="kiro.jpg" alt="Kiro" width="220" />
</p>

# kiro-zsh-config

Zsh shell configuration for the Kiro Arch Linux distro.

## What it ships

- `/etc/skel/.zshrc` — the Kiro zsh configuration (oh-my-zsh wiring, theme, plugins,
  aliases). Delivered to `/etc/skel` so every new user inherits it.

The oh-my-zsh framework itself is optional and installed separately; the config expects
it at `/usr/share/oh-my-zsh/` when present.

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
