# LazyVim

See [Beyond the Vim Tutor](vim.md) for editing exercises, worked answers and a practice plan.

Press `Esc` for Normal mode. Tap `Space` and pause to see the which-key menu. For example, tap `Space`, then `b`, and pause again to see buffer commands. Spaces between key names below mean successive presses. A plus sign means hold the keys together. Uppercase letters use Shift.

## MySQL with Dadbod

1. Start the server from a terminal with `sudo systemctl start mysql` if needed.
2. Press `Space D` to toggle the database sidebar. Select a connection with `j` / `k`, press `Enter`, then open **New query** or a file under **Saved queries**.
3. Type `SELECT DATABASE(), CURRENT_USER();`, press `Esc`, then `Space S`. If the database is NULL, choose a schema-specific connection or run `USE tp01;` together with your query.

| Where | Keys | Action |
| --- | --- | --- |
| Sidebar | `A` / `R` / `?` | Add a connection, refresh or show help |
| Query | `Space S` | Run the **whole buffer** in Normal mode |
| Query | `V`, select lines, then `Space S` | Run only the selection |
| Query | `Space W`, then later `:w` | Name a scratch query, then save edits without executing |
| Query | `Space E` | Edit bind parameters. This overrides the explorer key here. |
| Insert mode | `Ctrl+Space` | Request SQL completion |
| Results | `yic` / `yh` | Copy a cell or the headers |
| Results | `R` / `Space R` | Rerun or toggle expanded output. **Both execute SQL again.** |
| Results | `Ctrl+c` / `gq` | Cancel a running query or close the output |
| Any split | `Ctrl+w p` | Return to the previous window |

Use Shift for uppercase letters. Open queries through DBUI to get the connection and query keys. Table helpers can run immediately. The sidebar uses 26 columns and long SQL lines wrap at word boundaries without changing the file.

Run `cheat mysql` for [connection setup, server commands and more Dadbod keys](mysql.md). Check `:verbose nmap <leader>S` in the query if execution is missing.

## Open a file or switch buffers

A **buffer** holds a file you've opened. A **window** is a split that displays a buffer. To swap the file in the current split, use a buffer shortcut. To move the cursor to a split you can already see, use a window shortcut.

| I want to… | Keys |
| --- | --- |
| Toggle the file explorer at the project root | `Space e` |
| Open the explorer at Neovim's working directory (shown by `:pwd`) | `Space E` |
| Find a file by part of its name in the project | `Space f f`, type part of the name, then `Enter` |
| Search for text across project files | `Space /`, type the text, then `Enter` on a match |
| Pick from open buffers | `Space ,`, type part of a name, then `Enter` |
| Cycle to the previous or next buffer | `Shift+h` / `Shift+l` |
| Flip between the two buffers I last used in this window | `Space b b` |
| Close the current buffer and keep the split | `Space b d` |
| Reopen a recently used file | `Space f r` |

In the **Snacks explorer**, use `j` / `k` to select a row, `l` to expand a folder or open a file, and `h` to collapse a folder. Press `H` to show hidden files, `a` to add a file or directory, or `r` to rename the selected entry.

## Work in two windows

| I want to… | Keys |
| --- | --- |
| Split side by side | Press `Space`, then the pipe character (vertical bar) |
| Split into top and bottom windows | `Space -` |
| Focus the window to the left / below / above / right | `Ctrl+h` / `Ctrl+j` / `Ctrl+k` / `Ctrl+l` |
| Make the split wider / narrower | `Ctrl+Right` / `Ctrl+Left` |
| Zoom the current window and restore the layout | `Space w m` |
| Close this split | `Space w d` |

**Inside Zellij**, press `Ctrl+Alt+g` to lock Zellij before using `Ctrl+h` in LazyVim. In Zellij's normal mode, that key enters its pane-move mode. Press `Ctrl+Alt+g` again to restore Zellij shortcuts.

**Try it with these sheets.** Open `nvim lazyvim.md` from this repository. Press `Space` then the pipe character, use `Space f f` to open `zellij.md` in the new split, and press `Ctrl+h` to return to this file.

## Run coursework with F5

Check `:set filetype?` before running. These file types override the global C++ mapping. F5 saves the current file and opens a terminal in its directory.

| File type | F5 runs |
| --- | --- |
| Python | The nearest project's `.venv/bin/python` if executable, otherwise system `python3` |
| Java | `java` on the source file |
| JavaScript | `node` on the file |
| HTML, CSS, PHP | PHP server for the folder at `http://127.0.0.1:8000`. Stop it with `Ctrl+c` in the terminal. |

For SQL use `Space S`. F5 falls back to the C++ command outside the overrides above.

## Local C++ shortcuts

| Key | What the local mapping does |
| --- | --- |
| `F4` | Opens a vertical terminal and runs the existing executable named after the current file. For `main.cpp`, it runs `./main` from the working directory. |
| `F5` | Saves all files, compiles the working directory's `*.cpp` with C++20 into an executable named after the current file, then runs it if compilation succeeds. |
| `F6` | Saves the file, configures CMake in `build/`, builds it, then runs `./build/app` if the build succeeds. |

To look up a shortcut by description, press `Space s k` and type a word such as `window`. To see what defines one exact mapping, enter `:verbose nmap <C-h>`. [LazyVim keymap reference](https://www.lazyvim.org/keymaps)

## Avante

Press `Space a a` to ask, `Space a e` to edit, or `Space a t` to toggle the panel. Use `Space a h` for history, `Space a m` for models and `Space a s` to stop. Check the active provider before sharing code or query results.

## Neovim registers and the system clipboard

Ordinary `y`, `d`, `c` and `p` use Neovim's registers. Deleting text preserves the system clipboard, including text copied from another application.

| I want to… | Keys |
| --- | --- |
| Paste something copied outside Neovim after the cursor | `"+p` |
| Paste it before the cursor | `"+P` |
| Copy selected text to the system clipboard | Select in Visual mode, then `"+y` |
| Copy the current line to the system clipboard | `"+yy` |
| Paste the last Neovim yank or deletion | `p` |

Type the double quote, plus sign, then the command in sequence. For example, delete a line with `dd`, then paste the external clipboard with `"+p`. The `+` register explicitly accesses the system clipboard.

## Clear search highlighting

Press `Ctrl+c` in Normal mode to clear search highlighting and Flash matches from `f`, `F`, `t` and `T`. This is a local mapping. Flash keeps syntax colors during character jumps. In Insert mode, press it once to return to Normal mode and again to clear highlighting. `n` and `N` still navigate the search matches. LazyVim also clears highlighting with `Esc`.

Custom shortcuts live in `~/.config/nvim/lua/config/keymaps.lua`. Inspect this one with `:verbose nmap <C-c>`. After editing and saving the file, reload it with `:luafile ~/.config/nvim/lua/config/keymaps.lua`. See the local workstation guide at `~/Documents/workstation-setup/NEOVIM-KEYMAPS.md` for modes, key notation and overrides.

## Show file information

In Normal mode, press `Ctrl+g` to show the current filename and cursor position. Zellij uses `Ctrl+Alt+g` to lock or unlock its shortcuts.
