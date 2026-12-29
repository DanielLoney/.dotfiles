# Updates and packages

The user prefers `pamac`; run it without `sudo`. `pacman` is fine for diagnosis.
`checkupdates` is not installed.

## Before an update

1. List what is pending: `pacman -Qu`. This uses the last synced database.
2. Dry run, without root:
   `yes '' | LC_ALL=C pacman -Su --print --logfile /dev/null`
   A failure usually names the package that blocks the upgrade.
3. Look for major version jumps, and read the release notes and Manjaro stable
   announcement for removed features. Plasma 6.8 dropped its X11 session and
   broke the old Plasma + i3 login, which nobody checked for beforehand.
4. `pacman -Qm` lists packages not in the repos: AUR packages and ones the repos
   dropped. Dropped ones can block upgrades by pinning an old dependency.
5. Check power, free space, and that a Timeshift snapshot exists.

## Update (in Konsole)

    sudo timeshift --create --comments "before update"
    pamac upgrade --no-aur
    yay -Sua    # AUR packages, after a reboot

## Afterwards, before rebooting

- Check `/var/log/pacman.log` for errors and that the last transaction completed.
- Check `/boot` has a kernel and initramfs for each installed kernel.
- The running kernel's package may have been removed, so reboot soon.
- Compare new `.pacnew` files in `/etc`. Never overwrite `/etc/passwd` with one.

Keep a second kernel installed as a fallback (`linux612` as of December 2026).
