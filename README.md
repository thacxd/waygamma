# Waygamma

Temporary SDR gamma adjustment for KDE Plasma Wayland, inspired by `xgamma -gamma 1.5`.

Waygamma generates ICC profiles with VCGT curves using Little CMS and applies them through KWin's color management via `kscreen-doctor`.

## Installation (CachyOS / Arch Linux)

Install missing system dependencies if needed (this is the only step requiring sudo):

```bash
sudo pacman -S --needed python lcms2 libkscreen
```

Install Waygamma for your user, without sudo:

```bash
git clone https://github.com/thacxd/waygamma.git
cd waygamma
mkdir -p ~/.local/bin
install -m 755 waygamma ~/.local/bin/waygamma
```

Make sure `~/.local/bin` is on your `PATH`. If it is not, add it using your shell's configuration, or run `~/.local/bin/waygamma` directly.

Alternatively, run from the cloned repository without installing:

```bash
python3 waygamma 1.5
```

Waygamma itself does not require root privileges. Run it as your logged-in desktop user.

## Usage

| Command | Effect |
| --- | --- |
| `waygamma 1.5` | Brighten midtones on active SDR displays |
| `waygamma 0.7` | Darken midtones |
| `waygamma 1.5 --output DP-1` | Adjust one monitor |
| `waygamma --list` | List active outputs |
| `waygamma reset` | Restore saved original settings |
| `waygamma 1.0` | Same as reset |

Gamma values range from 0.1 to 3.0. Changes remain active until you reset them manually with `waygamma reset` or `waygamma 1.0`, or change your display settings.

## Compatibility and recovery

- Requires KDE Plasma Wayland with compatible ICC and color profile source options in kscreen-doctor.
- HDR displays are skipped. Disable HDR before testing.
- EDID-based profiles temporarily use sRGB; the original source is restored on reset.
- Run as your desktop user, not root.
- KDE may retain the profile across logout or reboot. Use `waygamma reset` to restore it.
- Original settings and generated profiles are stored under `${XDG_STATE_HOME:-$HOME/.local/state}/waygamma`. Do not delete these files while an adjustment is active.
- If the script fails, try `waygamma reset` or restore your original color profile in KDE System Settings > Display & Monitor.
- If outputs are skipped, check `kscreen-doctor -o` and `kscreen-doctor -j` for compatible color-management options.

## Compatibility status

Tested successfully on CachyOS with KDE Plasma Wayland by the repository owner. Other distributions, hardware and Plasma versions have not been independently verified. Start with a modest adjustment and reset manually when finished.

```bash
waygamma 1.2
waygamma reset
```
