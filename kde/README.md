# KDE Plasma (Wayland) with i3-style keys

Set up for Plasma 6.8, which dropped the X11 session that Plasma + i3 relied on.

- `.config/kglobalshortcutsrc`: global shortcuts
- `.config/kwinrc`: 10 virtual desktops, Krohnkite enabled with Monocle
  as the starting layout, Slide animation off

These are copies, not symlinks: Plasma rewrites both files. After changing
settings, refresh them:

    cp ~/.config/{kwinrc,kglobalshortcutsrc} ~/.dotfiles/kde/.config/

These are symlinked into place:

- `.local/bin/login-apps`: opens Chrome on desktop 1, and Konsole and Claude on
  desktop 2 with Claude in front. Started by `.config/autostart/login-apps.desktop`,
  which holds the full path to the script.
- `.local/bin/update-prompt`: at login, asks to install updates if any are
  waiting; at most weekly after an install, daily after "Later". Started by
  `.config/autostart/update-prompt.desktop`, which also holds a full path.
- `.config/systemd/user/pulseaudio.service.d/no-display.conf` and
  `.config/autostart/pulseaudio.desktop`: stop PulseAudio and Xwayland waiting
  for each other, which froze login for 30 seconds.

## Restore

1. Install [Krohnkite](https://codeberg.org/anametologin/Krohnkite/releases)
   (0.9.11.1 was used here):

       kpackagetool6 --type KWin/Script --install krohnkite-0.9.11.1.kwinscript

   SHA-256: `161930160cd071f79f2825af647092fcddfe1845dea85e66588e2a5946fa64f3`

2. Log out of Plasma, then from a TTY (otherwise Plasma may overwrite them):

       cp ~/.dotfiles/kde/.config/{kwinrc,kglobalshortcutsrc} ~/.config/

3. Link the rest:

       cd ~/.dotfiles/kde
       for f in .local/bin/{login-apps,update-prompt} \
           .config/autostart/{login-apps,update-prompt,pulseaudio}.desktop \
           .config/systemd/user/pulseaudio.service.d/no-display.conf; do
           mkdir -p ~/"$(dirname "$f")" && ln -sr "$f" ~/"$f"
       done

4. Log back in.
