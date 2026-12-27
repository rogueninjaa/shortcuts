# Terminal shortcuts for Zsh

These keys work at an interactive Zsh prompt with Oh My Zsh's Emacs-style bindings. A plus sign means hold the keys together. Inside Zellij, press `Ctrl+Alt+g` to pass a conflicting shortcut to the shell, then press it again to unlock.

## My Zsh commands

| Command | What it does |
| --- | --- |
| `palette` / `palette --list` | Search tools and cheat sheets / list choices. See `cheat copilot` for the hold keys. |
| `cheat --list` | List topics. Tab after `cheat ` completes a name. |
| `ls` / `ll` / `tree` | eza one-level tree, detailed listing with Git status or recursive tree |
| `take-download` | Move the most recently modified non-hidden item from Downloads here. Check the destination with `pwd` first. |
| `imhex` | Launch the ImHex Flatpak |
| `gpumode` / `gpustatus` | Check the graphics profile or detailed status. See `cheat nvidia` for switching. |
| `sysinfo` | Hardware, temps, uptime, RAM and disk |
| `aadenied` or `aadenied 30` | AppArmor denials during the last 5 or 30 minutes of this boot |
| `powerstatus` | Battery, charge limit, power and GPU |
| `chargelimit` | Show the current battery charge limit |
| `charge80` or `chargelimit 80` | Stop charging at 80% |
| `charge100` or `chargelimit 100` | Allow charging to 100% |
| `perfmode` | Select the laptop’s performance profile |
| `balancedmode` | Select the balanced profile |
| `quietmode` | Select the quiet profile |
| `netinfo` | IPs, gateways, DNS, Wi-Fi, Tailscale |
| `ports` or `ports 3306` | Local listeners and visible processes |
| `diskusage ~/Downloads` | Ten largest folders and total size |
| `serverstatus` | Services and CPU package watts |
| `serverstatus --remote` | Same check over Tailscale |
| `serverstatus --no-power` | Skip the wattage and sudo prompt |
| `nas` or `nasremote` | Open storage over LAN or Tailscale |
| `extract "course files.zip"` | Unpack in the current folder |
| `mkcd notes/week1` | Create a folder and enter it |
| `cheat` or `cheat mysql` | Pick a sheet or open one directly |
| `cheat codex` | Open the [Codex and Ollama reference](codex.md) |
| `codex` or `lcodex` | Start ChatGPT or local Ollama |
| `codexgit` | Start Codex with workspace writes and on-request approvals |
| `codex resume` or `lcodex resume` | Open the native ChatGPT or Ollama session menu for this directory |
| `gitstatus` | Check local documentation repos |
| `gitstatus --fetch` | Refresh tracking data first |

Add `--all` to search every directory or `--last` to open the latest matching chat. See [native session menus](codex.md#native-session-menus) for combinations and native controls.

The power profiles use ACPI and work independently of [NVIDIA GPU modes](nvidia.md).

Run `diskusage` without a path for the current directory. Hidden folders count.
For archive formats such as ZIP, tar.gz, tar.xz and 7z, `extract` keeps the original by default.

Use `gitstatus .` for the current repository root. **Clean** describes your files.
**Ahead 2** means two local commits are missing from the last known upstream.
Fetching may ask for a passphrase. It leaves your working files alone.

`serverstatus` may ask for your SSH password. It reports service states, resource usage,
reboot requests and the update count from cached package lists. It runs no upgrades.
The server may also ask for sudo to read CPU package watts. This is a short average
for the processor package only. Combine `--remote --no-power` for a quick remote check.

## Open and switch terminal windows

| Where | I want to… | Keys |
| --- | --- | --- |
| Ubuntu Terminal (Ptyxis) | Open a separate terminal window | `Ctrl+Shift+n` |
| GNOME desktop | Cycle through windows of the current terminal app | Hold `Alt` and tap the key directly above `Tab` |
| Kitty / Ptyxis | Open a tab in this window | `Ctrl+Shift+t` |
| Ptyxis | Switch to the previous / next tab | `Ctrl+PageUp` / `Ctrl+PageDown` |
| Kitty | Select tabs 1–10 on French AZERTY | `Alt+Shift+1` through `Alt+Shift+9`, then `Alt+Shift+0` |
| Kitty | Select tabs 1–10 on US keyboards | `Alt+1` through `Alt+9`, then `Alt+0` |
| Kitty | Switch to the previous / next tab | `Ctrl+Shift+Left` / `Ctrl+Shift+Right` |
| Kitty | Open a terminal inside the current tab | `Ctrl+Shift+Enter` |
| Kitty | Focus the pane above / below | `Alt+Shift+k` / `Alt+Shift+j` |
| Kitty | Focus the previous / next terminal in this tab | `Ctrl+Shift+[` / `Ctrl+Shift+]` |
| Zellij (normal mode) | Open another pane | `Alt+n` |
| Zellij (normal mode) | Split to the right / below | `Ctrl+p`, then `r` / `d` |
| Zellij (normal mode) | Focus the pane in a direction | `Alt+Arrow` or `Alt+h/j/k/l` (left/down/up/right) |

In Zellij, moving left or right past the outermost pane can switch tabs. See the [Zellij sheet](zellij.md) for session and tab commands.

## Read terminal output with Vim keys

In Kitty, press **Ctrl+Shift+H** to open a snapshot of the scrollback in Neovim. It starts at the bottom with standard Vim keys. For a quick scroll without opening Neovim, use `Ctrl+Shift+k` / `Ctrl+Shift+j` (up / down). Inside Zellij use [pane scrollback](zellij.md#read-pane-output).

| I want to… | Keys |
| --- | --- |
| Move up / down | `k` / `j` |
| Scroll half a page up / down | `Ctrl+u` / `Ctrl+d` |
| Scroll a full page up / down | `Ctrl+b` / `Ctrl+f` |
| Jump to the first / last line | `gg` / `G` |
| Search backwards from the bottom | `?error`, then `Enter`. Use `n` to keep going or `N` to reverse. |
| Search forward | `/error`, then `Enter` |
| Copy to the system clipboard | Select with `v` or `V`, move, then press `"+y` |
| Return to the live terminal | `Esc`, then `q` |

### Open one command's output in Neovim

Append `| nvim -` to a command. The dash tells Neovim to read standard input. Use Kitty's `Ctrl+Shift+h` above if the command already ran and you want to avoid running it again.

```sh
bindkey | nvim -
journalctl -b -n 200 --no-pager | nvim -
make 2>&1 | nvim -
```

The last example includes error messages. Use this for commands that finish. For a live stream, stop it or limit its output first. Search with `/error`, save a copy with `:w output.txt`, or discard the unnamed buffer with `:q!`. From inside Neovim, use `:new` followed by `:read !ls -la` to insert output below the cursor in a new split.

## Edit the command before pressing Enter

| I want to… | Keys |
| --- | --- |
| Delete the word before the cursor | `Ctrl+w` or `Alt+Backspace` |
| Delete forward to the end of a word | `Alt+d` |
| Paste back the last text cut with `Ctrl+w`, `Ctrl+k`, or `Ctrl+u` | `Ctrl+y` |
| Cycle through earlier cuts | Press `Alt+y` immediately after `Ctrl+y`. Repeat to cycle. |
| Jump to the beginning / end of the line | `Ctrl+a` / `Ctrl+e` |
| Move one word left / right | `Alt+b` / `Alt+f` or `Ctrl+Left` / `Ctrl+Right` |
| Swap adjacent words | `Alt+t` |
| Uppercase from the cursor to the end of the word | `Alt+u` |
| Try spelling correction on the current word | `Alt+s` |
| Copy the preceding shell argument on this line | `Alt+m` |
| Set aside the current line for one prompt | `Alt+q` |
| Cut from the cursor to the end | `Ctrl+k` |
| Cut the whole line in Zsh | `Ctrl+u` |
| Undo the last edit | `Ctrl+_` or `Ctrl+x`, then `Ctrl+u` |
| Insert the previous command's last argument | `Alt+.` (or `Esc`, then `.`) |
| Search command history | `Ctrl+r`, then type a distinctive fragment |
| Find files with fzf and insert selected paths | `Ctrl+t` |
| Find a directory with fzf and change into it | `Alt+c` |
| Complete a filename or command | `Tab` |
| Accept the gray Zsh autosuggestion | `Right` with the cursor at the end of the line |
| Redraw the screen, keeping the current input | `Ctrl+l` |
| Edit a long command in the configured editor | `Ctrl+x`, then `Ctrl+e`. Save and exit to return it to the prompt. |
| Enter Zsh's Vi command mode | `Ctrl+x`, then `Ctrl+v`. Try `0`, `$`, `w`, `b`, `dw` or `ciw`. Press `i` from command mode to resume typing. |

**Try it.** Type `echo alpha beta` without pressing Enter. Press `Ctrl+w` to remove `beta`, then `Ctrl+y` to restore it. Press `Ctrl+c` to discard the practice line.

### Save some typing

- **Pause a command.** Halfway through typing a Docker command, press `Alt+q`, run `docker ps` and get the unfinished line back at the next prompt.
- **Open a file.** Type `nvim` and a space, press `Ctrl+t`, choose a file and press Enter to insert its path. Press Enter again to open it.
- **Duplicate an argument.** Type `cp configuration.json` and a space, press `Alt+m`, then type `.bak`. The result is `cp configuration.json configuration.json.bak`.
- **Explore shortcuts.** Run `bindkey` to list bindings or `bindkey | fzf` to search them. In the listing, `^X` means Ctrl+X and `^[` means Escape, often sent by Alt.

### Reuse command history

| I want to… | Type |
| --- | --- |
| Recall the previous command | `!!` |
| Prefix the previous command with sudo | `sudo !!` |
| Reuse the last argument | `!$` |
| Reuse all arguments without the command name | `!*` |
| Replace the first occurrence of a string in the previous command | `^old^new` at the start of the line |

This Zsh setup expands history on Space and has `HIST_VERIFY` enabled. Review the expanded command before running it, especially with `sudo`. Other shells may execute it immediately.

## Move around and reuse paths

| I want to… | Type |
| --- | --- |
| Return to the previous directory | `cd -`. Repeat to alternate between the two directories. |
| Visit my home directory / go up two levels | `cd` / `cd ../..` |
| See recently visited directories with numbers | `dirs -v`. Oh My Zsh automatically adds directories as you visit them. |
| Revisit the directory numbered 2 | `cd ~2` or `cd -2` with this setup's `PUSHD_MINUS`. Use a number from `dirs -v`. |
| Run one command elsewhere and keep my current directory | `(cd ~/Documents && ls)` |
| Create nested directories in one go | `mkdir -p notes/terminal` |
| Create several project directories | `mkdir -p project/{src,include,tests,docs}` |
| Copy `file` to `file.bak` | `cp file{,.bak}` |
| Rename `file.txt` to `file.md` | `mv file.{txt,md}` |
| Create and enter a folder (Oh My Zsh) | `mkcd "notes/Week 1"` |
| Find text recursively with line numbers, ignoring case | `rg -in 'buffer' ~/Documents/shortcuts` |

**Reuse a long argument.** After `ls -ld ~/Documents/shortcuts`, type `cd ` including the space and press `Alt+.`. Zsh inserts the path so you can check it before pressing Enter.

## Control a running job

| I want to… | Keys or command |
| --- | --- |
| Interrupt the foreground command | `Ctrl+c` |
| Suspend it and return to the prompt | `Ctrl+z` |
| List this shell's jobs | `jobs` |
| Bring the most recent job back to the foreground | `fg` |
| Resume a suspended job in the background | `bg` |
| Start a command in the background | `sleep 60 &` |

For example, press `Ctrl+z` in a foreground Neovim session, run a shell command, then type `fg` to resume editing. To inspect a binding in your current shell, run `bindkey '^W'`. [Zsh line editor](https://zsh.sourceforge.io/Doc/Release/Zsh-Line-Editor.html) · [Zsh builtins](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html)
