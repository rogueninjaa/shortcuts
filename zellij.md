# Zellij CLI

## Leave a project running and come back to it

1. From a regular shell in the project directory, run `zellij attach -c work`. This creates a session called `work` on the first visit and attaches to it on later visits.
2. Start your editor or another long-running command. Press `Ctrl+o`, release it, then press `d` to detach. The session and its processes keep running.
3. From another terminal, run `zellij ls` to see your sessions, then `zellij attach work` to return.

**Use the project directory's name automatically** by running this from an ordinary project folder:

```sh
zellij attach -c "$(basename "$PWD")"
```

In `zellij attach -c .`, the dot occupies the session-name argument. Zellij 0.44.3 rejects that name. The command above passes the last component of the directory path, so running it in `~/Documents/shortcuts` selects the session named `shortcuts`. For two projects with the same folder name, give each session a distinct name.

## Sessions from a regular terminal

| I want to… | Command |
| --- | --- |
| Start a fresh session with an automatic name | `zellij` |
| List sessions | `zellij ls` |
| Attach to a named session | `zellij a work` |
| Attach, creating the session if needed | `zellij a -c work` |
| Create a session in the background if needed | `zellij attach -b work` |
| Open a named tab in a running session from another terminal | `zellij --session work action new-tab --name notes` |
| Stop a running session and its processes | `zellij kill-session work` |

## Panes and tabs from a shell inside Zellij

A **pane** runs a terminal or program. A **tab** groups panes. These commands act on the current session.

| I want to… | Command |
| --- | --- |
| Open a shell pane to the right | `zellij action new-pane --direction right` |
| Open a shell pane below | `zellij action new-pane --direction down` |
| Launch a file in a new editor pane | `zellij run -- nvim README.md` |
| Open a floating process monitor | `zellij run --floating -- top` |
| Move focus to the left pane | `zellij action move-focus left` |
| Toggle fullscreen for the focused pane | `zellij action toggle-fullscreen` |
| Open a tab named logs | `zellij action new-tab --name logs` |
| Jump to that tab by name | `zellij action go-to-tab-name logs` |
| Detach from the session | `zellij action detach` |

## Read pane output

Press **Ctrl+s** in Zellij Normal mode to scroll the focused pane. If locked, unlock with `Ctrl+Alt+g` first.

| In scroll mode | Effect |
| --- | --- |
| `k` / `j` | Up / down one line |
| `u` / `d` | Up / down half a page |
| `h` / `l` or `Ctrl+b` / `Ctrl+f` | Up / down a full page |
| `e` | Open the pane history in Neovim. Search with `/word`, then quit with `:q`. |
| `Ctrl+c` | Return to the bottom and resume typing |

Outside Zellij, use [Kitty’s Neovim pager](terminal.md#read-terminal-output-with-vim-keys).

## Keys worth remembering

| From Zellij normal mode | Effect |
| --- | --- |
| `Ctrl+Alt+g` | Lock or unlock Zellij shortcuts so the foreground program can receive keys like `Ctrl+h` and `Ctrl+s`. |
| `Ctrl+p`, then `r` or `d` | Open a pane to the right or below. |
| `Alt+h` / `Alt+j` / `Alt+k` / `Alt+l` | Focus left / down / up / right. At a horizontal edge, left or right can switch tabs. |
| `Alt+n` / `Alt+f` | Open a pane / toggle floating panes. |
| `Ctrl+p`, then `f` | Toggle fullscreen for this pane. |
| `Ctrl+h` / `Ctrl+n`, then arrows | Move / resize a pane. Press `Esc` to finish. |
| `Ctrl+t`, then `n` / `r` | Create a tab / rename this tab. Confirm the name with Enter. |
| `Ctrl+t`, then `1`–`9` | Jump to a numbered Zellij tab inside Kitty. |
| `Alt+i` / `Alt+o` | Move the tab left / right. |
| `Ctrl+q` | Quit Zellij. Use detach below to keep processes alive. |
| `Ctrl+o`, then `w` | Open the session manager. |
| `Ctrl+o`, then `d` | Detach and keep working processes alive. |

For the flags on your installed version, run `zellij attach --help` or `zellij action new-pane --help`. [Session commands](https://zellij.dev/documentation/commands.html) · [CLI actions](https://zellij.dev/documentation/cli-actions.html)
