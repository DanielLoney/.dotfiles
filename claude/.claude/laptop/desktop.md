# Desktop

Plasma on Wayland, with Krohnkite for tiling and i3-style keys on Alt.

- KWin keeps shortcuts in memory and can overwrite edits to
  `kglobalshortcutsrc`. Change them over D-Bus (`org.kde.kglobalaccel`), and
  check for clashes with existing keys.
- After changing shortcuts or KWin settings, refresh the copies in the dotfiles.
