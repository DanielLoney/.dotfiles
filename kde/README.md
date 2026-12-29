# KDE Plasma (Wayland) with i3-style keys

Set up for Plasma 6.8, which dropped the X11 session that Plasma + i3 relied on.

- `.config/kglobalshortcutsrc`: global shortcuts
- `.config/kwinrc`: 10 virtual desktops, Krohnkite enabled, Slide animation off

These are copies, not symlinks: Plasma rewrites both files. After changing
settings, refresh them:

    cp ~/.config/{kwinrc,kglobalshortcutsrc} ~/.dotfiles/kde/.config/

## Restore

1. Install [Krohnkite](https://codeberg.org/anametologin/Krohnkite/releases)
   (0.9.11.1 was used here):

       kpackagetool6 --type KWin/Script --install krohnkite-0.9.11.1.kwinscript

   SHA-256: `161930160cd071f79f2825af647092fcddfe1845dea85e66588e2a5946fa64f3`

2. Log out of Plasma, then from a TTY (otherwise Plasma may overwrite them):

       cp ~/.dotfiles/kde/.config/{kwinrc,kglobalshortcutsrc} ~/.config/

3. Log back in.
