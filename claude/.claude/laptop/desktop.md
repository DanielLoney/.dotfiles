# Desktop

Plasma on Wayland, with Krohnkite for tiling and i3-style keys on Alt.

- KWin keeps shortcuts in memory and can overwrite edits to
  `kglobalshortcutsrc`. Change them over D-Bus (`org.kde.kglobalaccel`), and
  check for clashes with existing keys.
- After changing shortcuts or KWin settings, refresh the copies in the dotfiles.
- `~/.local/bin/login-apps` opens apps at login and places their windows.
- `kde/README.md` in the dotfiles explains the PulseAudio login fix. Keep both
  parts of it, or login freezes for 30 seconds.
