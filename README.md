# R4PTOR — a privacy + cybersecurity build of Kali Linux

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=flat&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/retroventures_hayden)

📸 Instagram: [@triple_dino07](https://www.instagram.com/p/Dg8KIMPj45r/)

A custom Kali Linux live ISO: Kali's security toolset, a real privacy
loadout, and a strict hacker-green-on-terminal-black theme everywhere —
boot menu, boot splash, desktop, and terminal.

Named **R4PTOR** (Hayden's pick, 2026-11-28) — that's what the GRUB
boot menu and Plymouth splash show, and the build variant is `r4ptor`.
To rename it later, edit `title-text` in the GRUB theme and the
`Image.Text` line in the Plymouth script, plus the variant folder name.

## The look

- Palette: `#00ff41` (hacker green) on `#000000` (terminal black),
  dim green `#00701a` for inactive elements
- GRUB boot menu theme, Plymouth boot splash, XFCE desktop wallpaper,
  XFCE Terminal color scheme + defaults, Kali-Dark GTK theme, green
  zsh prompt for new users

## What's inside

**Cybersecurity** — Kali's default live toolset plus `kali-tools-top10`
(nmap, Wireshark, Metasploit, Burp Suite, sqlmap, John, Hydra, Aircrack-ng,
Responder-class tools) and `seclists` wordlists.

**Privacy**
- Tor, Tor Browser launcher, torsocks, proxychains4, OnionShare
- WireGuard + OpenVPN (with NetworkManager plugins), dnscrypt-proxy
  (encrypted DNS, enabled at boot)
- Randomized MAC addresses on Wi-Fi and Ethernet (NetworkManager config)
- KeePassXC, GnuPG, LUKS/cryptsetup, ZuluCrypt (opens VeraCrypt volumes),
  pwgen, diceware
- mat2 + ExifTool (strip file metadata), secure-delete, BleachBit
- ufw firewall: enabled at boot, default deny incoming
- Firefox ESR policies: telemetry/Pocket/studies off, tracking
  protection on, HTTPS-only forced, no login saving by default
- Firejail sandboxing, Pidgin + OTR for encrypted chat

Tor is installed but **not** auto-started. Start it when you want it:
`sudo systemctl start tor`, then run apps through `torsocks` or
`proxychains4`.

## Honest limits

- This is a hardened Kali, not Tails or Whonix. It does not route all
  traffic through Tor by default, and no OS makes you anonymous by
  itself — it gives you the tools and sane defaults.
- A live ISO is amnesic: without a persistence partition, nothing is
  saved between reboots. That's a privacy feature; if you want storage,
  set up **encrypted persistence** on the USB after flashing (Kali docs
  cover this) so what you keep is encrypted at rest.
- Tor Browser launcher downloads the actual browser on first run
  (needs internet once).
- `seclists` is hundreds of MB. Delete the last line of
  `overlay/kali-config/variant-r4ptor/package-lists/security.list.chroot`
  before building if you want a slimmer ISO.

## How it's built

Uses Kali's official live-build system — the same one the Kali team
builds releases with:
[Kali docs — Creating a Custom Kali ISO](https://www.kali.org/docs/development/live-build-a-custom-kali-iso/)

The `overlay/` folder in this project mirrors the `kali-live/` repo
layout. You copy it over a fresh clone, create the `hacker` variant
from the default one, drop in the extra package lists, and run
`build.sh`. The overlay contains:

- `kali-config/common/includes.chroot/` — theme files, wallpaper,
  NetworkManager + Firefox privacy configs, default user settings
- `kali-config/common/hooks/` — `050-hacker-theme.chroot` (activates
  GRUB/Plymouth themes, green prompt) and `060-privacy.chroot`
  (firewall + encrypted DNS at boot). If your clone puts hooks in a
  `hooks/live/` subfolder, move them there instead.
- `kali-config/variant-r4ptor/package-lists/` — extra packages:
  `hacker` (eye candy), `privacy`, `security`

## Build route A — Kali VM (what Kali's docs recommend)

On any machine with a Kali VM (VirtualBox/VMware, ~40 GB disk):

```bash
sudo apt update && sudo apt install -y git live-build cdebootstrap curl
git clone https://gitlab.com/kalilinux/build-scripts/kali-live.git
cd kali-live
cp -r kali-config/variant-default kali-config/variant-r4ptor
# copy this project's overlay/ over the kali-live folder, merging
./build.sh -v r4ptor -H r4ptor
```

Run `./build.sh --help` first to confirm the flags on your clone
(there is no `--verbose` flag; set `DEBUG=1` in the environment if
you need verbose output). The finished ISO lands in `output/`.

## Build route B — your ZimaOS server (Docker)

Your server quirk applies: Docker needs `sudo`, and `/DATA` isn't
writable by your user, so make the folder with sudo and chown it first.
Run `sudo -v` before pasting anything multi-line.

```bash
sudo mkdir -p ~/kali-build && sudo chown -R tripledino ~/kali-build
sudo docker run --privileged -it --name kali-build -v ~/kali-build:/build kalilinux/kali-rolling bash
```

Inside the container:

```bash
apt update && apt install -y git live-build cdebootstrap curl
cd /build
git clone https://gitlab.com/kalilinux/build-scripts/kali-live.git
cd kali-live
cp -r kali-config/variant-default kali-config/variant-r4ptor
# copy this project's overlay/ contents over this folder, merging
./build.sh -v r4ptor -H r4ptor
```

The ISO appears in `kali-live/output/` inside the shared folder, so
it's waiting at `~/kali-build/kali-live/output/` on the server when
the build finishes.

Expect the build to download several GB and take a while (rough
estimate: 30–90 minutes depending on connection and CPU, ~25 GB free
space to be safe).

### Known gotcha — the loadlin failure (hit building R4PTOR, 2026-11-28)

The `loadlin` package was removed from kali-rolling on 2026-11-24
(Debian dropped it as unmaintained), but live-build still defaults
to including it when the debian-installer is enabled, so a build
dies near the end at `lb binary_loadlin` with
`E: Package 'loadlin' has no installation candidate`
([Kali bug 0009990](https://bugs.kali.org/view.php?id=9990)).
Fix: in the build tree, set `LB_LOADLIN="false"` in
`config/binary`, then resume with `lb build` directly (not
build.sh, which would regenerate the config). live-build skips the
stages it already finished, and the ISO lands in the kali-live
folder as `live-image-amd64.hybrid.iso` — rename it to taste.
Tip: run the resume detached so closing the terminal can't kill
it: `sudo docker exec -d kali-build bash -c 'cd /build/kali-live && lb build > /build/r4ptor-build.log 2>&1'`, then watch the log file.

R4PTOR itself was built exactly this way on 2026-11-29: 5.6 GB ISO,
SHA256 `c9770d3e2d8485d90ad01d3af0e8baabc118e191126c65177a8787d7e11e4693`.

## After the build

1. Test the ISO in a VM first — check the GRUB theme, boot splash,
   wallpaper, and that a terminal opens green-on-black.
2. Flash to USB with Balena Etcher or `dd`, optionally add an
   encrypted persistence partition.
3. First boot checks: `sudo ufw status`, confirm your MAC address is
   randomized on Wi-Fi (`ip link`), and launch Tor Browser once while
   online so it can download.

## Changing things

- **More/fewer tools:** edit the three files in
  `overlay/kali-config/variant-r4ptor/package-lists/`.
- **Different wallpaper:** replace
  `overlay/.../usr/share/backgrounds/hacker-green.png` and the GRUB
  theme's `background.png` (keep the same filenames).
- **Colors:** the hex values live in the GRUB `theme.txt`, the
  Plymouth `.script`, `HackerGreen.theme`, and `terminalrc`.
