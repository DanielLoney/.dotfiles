# This laptop

Manjaro (stable branch), Plasma on Wayland, i3-style keys.

- `sudo` fails inside the Claude desktop app, including its Terminal panel and
  Run buttons. Give root commands to the user to run in Konsole.
- Dotfiles are in `~/.dotfiles`, a **public** GitHub repo. Never put secrets or
  private details in it.

## Topic files

Read the matching file before starting work on that topic. Skip the others.

| Topic | File |
|---|---|
| Updating or installing packages, kernels, `.pacnew` files | `~/.claude/laptop/updates.md` |
| Desktop, shortcuts, tiling, KWin, login sessions | `~/.claude/laptop/desktop.md` |
| Dotfiles layout, symlinks, commits, these notes | `~/.claude/laptop/dotfiles.md` |

## Maintaining these notes

Keep this file under about 40 lines. Put details in a topic file, and add a row
above for each new one. Use plain paths, not `@` imports, which load every time.
Record only lasting facts about the setup, and correct anything out of date.
