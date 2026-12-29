# Copilot command palette

**Tap Copilot** to open the palette in Kitty. Type part of a name, use the arrows, then press Enter. Esc cancels. Try `power`, `dadbod` or `cheat lazyvim`. The menu includes every local cheat sheet.

**Hold Copilot**, press a letter, then release both keys to skip the menu. Use one letter per press.

| Letter | Opens |
| --- | --- |
| C | Codex |
| E | Personal Gmail in a Chrome app window |
| U | University Gmail in a separate Chrome profile |
| L | Local Codex with Ollama |
| N | Neovim |
| M | MySQL work in Neovim with Dadbod. Both French and US M positions work. |
| T | Zsh terminal |
| F | Search non-hidden files in your home folder and open one in Neovim |
| G | Pick a Git repository under your home folder for LazyGit (up to six levels to .git) |
| S | System information |
| P | Battery, power profile and GPU mode |

Run `palette e` for personal mail or `palette u` for university mail. Check the account avatar the first time you open each window. To test the desktop shortcuts independently of Copilot, press `Ctrl+Shift+Super+F11` for personal mail or `Ctrl+Shift+Super+F12` for university mail.

The desktop launches in your home directory. Run `palette` in a terminal to use the current directory instead. Use `palette --list` to see the choices or `palette m` to go straight to Dadbod. Opening Dadbod leaves the MySQL service and queries under your control. See `cheat mysql`.

The menu also includes Yazi, network and port information, repository status, GPU details and MySQL service status. Press Enter to close a status report. Use `q` to close a cheat sheet.

If Copilot does nothing, try `Ctrl+Shift+Super+F1` to test the GNOME launcher separately from keyd.
