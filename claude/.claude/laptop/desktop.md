# Desktop

Plasma on Wayland with the Krohnkite tiling script. i3 is still installed, but
Plasma 6.8 removed `startplasma-x11`, so i3 cannot run inside Plasma any more.

- Config: `~/.config/kwinrc` and `~/.config/kglobalshortcutsrc`
- Krohnkite: `~/.local/share/kwin/scripts/krohnkite`, installed per user from
  https://codeberg.org/anametologin/Krohnkite/releases
- Current keys are in `kglobalshortcutsrc`; look there rather than guessing.
  Alt is the main modifier, as in the old i3 config.

## Changing shortcuts

KWin holds shortcuts in memory and can overwrite edits to the file. Change them
over D-Bus: service `org.kde.kglobalaccel`, path `/kglobalaccel`, interface
`org.kde.KGlobalAccel`.

- `allActionsForComponent(["kwin","","",""])` returns the action ids.
- `shortcutKeys(id)` reads keys. `setForeignShortcutKeys(id, keys)` replaces
  them all, so include any that should stay.
- Each key is four ints, `[key, 0, 0, 0]`: a Qt key code plus modifiers
  (Shift `0x02000000`, Ctrl `0x04000000`, Alt `0x08000000`, Meta `0x10000000`).
- For Shift with a number or symbol, bind both forms, such as `Alt+!` and
  `Alt+Shift+1`.
- Check `globalShortcutsByKey` for clashes first. Afterwards, check that no key
  has two owners: Krohnkite's defaults clash with Meta+L (lock) and others.

## Changing KWin settings

Use `kwriteconfig6 --file kwinrc ...`, then
`qdbus6 org.kde.KWin /KWin reconfigure`.

After any change here, refresh the copies in the dotfiles repo (see `dotfiles.md`).
