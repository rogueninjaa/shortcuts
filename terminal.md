# Terminal shortcuts for Zsh

These keys work at an interactive Zsh prompt with Oh My Zsh's Emacs-style bindings. A plus sign means hold the keys together. Inside Zellij, press `Ctrl+Alt+g` to pass a conflicting shortcut to the shell, then press it again to unlock.

## My Zsh commands

| Command | What it does |
| --- | --- |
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
| `codexgit` | Start Codex with workspace writes and on-request approvals |
| `lcodex` | Start Codex with the local Ollama profile |
| `lcodex resume` | Choose a saved Ollama chat in this directory |
| `lcodex resume --last` | Resume the latest chat in this directory |
| `lcodex resume SESSION_ID` | Reopen a specific local chat by its ID |
| `lcodex -m qwen3.5:9b` | Select the original Qwen model |
| `lcodex --disable apps --disable plugins -m qwen35-codex:9b-16k` | Start Qwen with the tested 16K shell setup |
| `gitstatus` | Check local documentation repos |
| `gitstatus --fetch` | Refresh tracking data first |

`lcodex` expands to `codex --profile ollama-launch`. Use it for chats saved under that provider if plain `codex resume` reports `modelProviderNotConfigured`. To keep the smaller tool list when resuming, use `lcodex --disable apps --disable plugins -m qwen35-codex:9b-16k resume`. Check `ollama list` for the tag and `ollama ps` for the active context.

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

## Edit the command before pressing Enter

| I want to… | Keys |
| --- | --- |
| Delete the word before the cursor | `Ctrl+w` |
| Paste back the last text cut with `Ctrl+w`, `Ctrl+k`, or `Ctrl+u` | `Ctrl+y` |
| Jump to the beginning / end of the line | `Ctrl+a` / `Ctrl+e` |
| Move one word left / right | `Ctrl+Left` / `Ctrl+Right` |
| Cut from the cursor to the end | `Ctrl+k` |
| Cut the whole line in Zsh | `Ctrl+u` |
| Undo the last edit | `Ctrl+x`, then `Ctrl+u` |
| Insert the previous command's last argument | `Alt+.` (or `Esc`, then `.`) |
| Search command history | `Ctrl+r`, then type a distinctive fragment |
| Complete a filename or command | `Tab` |
| Accept the gray Zsh autosuggestion | `Right` with the cursor at the end of the line |
| Redraw the screen, keeping the current input | `Ctrl+l` |
| Edit a long command in the configured editor | `Ctrl+x`, then `Ctrl+e`. Save and exit to return it to the prompt. |

**Try it.** Type `echo alpha beta` without pressing Enter. Press `Ctrl+w` to remove `beta`, then `Ctrl+y` to restore it. Press `Ctrl+c` to discard the practice line.

## Move around and reuse paths

| I want to… | Type |
| --- | --- |
| Return to the previous directory | `cd -`. Repeat to alternate between the two directories. |
| Visit my home directory / go up two levels | `cd` / `cd ../..` |
| See recently visited directories with numbers | `dirs -v`. Oh My Zsh automatically adds directories as you visit them. |
| Revisit the directory numbered 2 | `cd ~2`. Substitute a number from `dirs -v`. |
| Run one command elsewhere and keep my current directory | `(cd ~/Documents && ls)` |
| Create nested directories in one go | `mkdir -p notes/terminal` |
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
