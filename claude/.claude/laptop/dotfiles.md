# Dotfiles

`~/.dotfiles` has one folder per program, laid out for Stow. Commit to `main`.
Push only when the user asks.

| Folder | How it is linked |
|---|---|
| `i3`, `nvim`, `tmux`, `zsh` | Symlinked into place |
| `claude` | `~/.claude/CLAUDE.md` and `~/.claude/laptop` are symlinks |
| `kde` | **Copies**, because Plasma rewrites the files |

- Refresh the KDE copies after changing shortcuts or KWin settings:
  `cp ~/.config/{kwinrc,kglobalshortcutsrc} ~/.dotfiles/kde/.config/`
- `kde/README.md` has the restore steps.
- Never link or commit the rest of `~/.claude`: it holds credentials and history.
- The repo is public, so review `git diff` for private details before committing.
- Commit only files that belong to the task; leave the user's other edits alone.
