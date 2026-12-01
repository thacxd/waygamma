# Changelog

## v1.0.0 — Initial release

- Adjust SDR display gamma on KDE Plasma Wayland using ICC profiles and VCGT curves.
- Set gamma with `waygamma 1.5`; restore original settings with `waygamma reset` or `waygamma 1.0`.
- Support individual outputs and listing active monitors.
- Preserve original color profile settings for manual recovery.
- Install and run without root privileges (system dependency installation may require sudo).
- No timer or automatic reset.
- Tested successfully on CachyOS with KDE Plasma Wayland by the repository owner.

HDR is not supported. Other configurations have not been independently tested.
