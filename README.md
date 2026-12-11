# FedInstall

Turn a fresh **Fedora** install into a ready-to-use **KDE Plasma** desktop, one command one outcome.

<img width="1128" height="774" alt="FediCrap screenshot" src="FediCrap.webp" />

## Run it

Install **Base Fedora** using the [**Fedora Everything**](https://fedoraproject.org/misc/#everything) ISO and once on the TTY, login and run the following command.

```bash
curl -fsSL https://urls.xerolinux.xyz/XeroDora | bash
```

## What you get

- RPMFusion (free + nonfree) + Flathub, with optional Terra (signature-checked)
- KDE Plasma desktop (vanilla, Breeze Dark by default)
- Faster dnf (10 parallel downloads, fastest mirrors)
- Multimedia codecs + VA-API hardware video acceleration
- A handy set of apps & tools, including everything [Apdatifier](https://github.com/exequtic/apdatifier) needs
- An optional menu to pick extra apps
- Plasma Login Manager
- XeroInstall-style progress screen while it installs
- Optional fastfetch on terminal start
- Optional [XeroDora Layan rice](https://github.com/xerolinux/fedora-layan)

## Optional apps

During the run you get a numbered menu. Type the numbers you want (space-separated), or just press Enter to skip. Tags:

- *(no tag)*: installed from Fedora / RPMFusion
- `[R]`: official vendor repo (Brave, Vivaldi, LibreWolf, VSCodium)
- `[F]`: Flatpak from Flathub

When done, reboot:

```bash
sudo systemctl reboot
```
