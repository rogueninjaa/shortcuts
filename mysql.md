# MySQL and Dadbod

## Everyday coursework workflow

1. In the terminal, start MySQL with `sudo systemctl start mysql`. This workstation starts it on demand.
2. In Neovim, press `Space D`, move to the connection for the coursework database and press `Enter`. Choose **New query** or reopen a file under **Saved queries**.
3. Type `SELECT DATABASE(), CURRENT_USER();`. Press `Esc`, then `Space S` to run the buffer. To run just one statement, select its lines with `V` and a motion, then press `Space S`.
4. Read the result in the output split. Use `Ctrl+w p` to return to the previous window. Use `Space W` to give a scratch query a name such as `exercise.sql`; use `:w` for later edits. **Saving does not execute SQL** in this setup. Opening a table helper can execute its query immediately.

## Terminal

| I want to… | Command |
| --- | --- |
| Start / stop / restart | `sudo systemctl start mysql` / `sudo systemctl stop mysql` / `sudo systemctl restart mysql` |
| Check service health / boot policy | `systemctl status mysql` / `systemctl is-enabled mysql` |
| Open the local coursework login | `mysql --protocol=SOCKET -u student` (append a database name to select it) |
| Administer local users and grants | `sudo mysql` |
| Connect to a password-based account | `mysql -h HOST -u USER -p DATABASE` (enter password at the prompt) |
| Run an existing SQL file | `mysql -u student DATABASE < exercise.sql` or, inside the client, `source /path/to/exercise.sql` |
| Export one coursework schema | `mysqldump -u student --single-transaction --no-tablespaces DATABASE > fresh-dump.sql` |
| Restore a dump into an empty schema | `mysql -u student EMPTY_DATABASE < fresh-dump.sql` (create the schema first; inspect the file for explicit database names) |
| Exit the MySQL client | `\q` |

Replace uppercase names with your own. Use a new filename for exports; shell redirection overwrites existing files. The short export command covers tables, data, views and triggers when the account has access. Use the workstation backup procedure for routines and events.

## Inside MySQL

| I want to… | SQL |
| --- | --- |
| List visible databases / select one | `SHOW DATABASES;` / `USE tp01;` |
| Check current schema and effective account | `SELECT DATABASE(), CURRENT_USER();` |
| Inspect tables and columns | `SHOW TABLES;` / `DESCRIBE table_name;` |
| See the table definition or sample rows | `SHOW CREATE TABLE table_name;` / `SELECT * FROM table_name LIMIT 10;` |
| See my permissions | `SHOW GRANTS;` |
| Create a new lab using the existing student grant | `CREATE DATABASE tp01;` (choose an unused name beginning with `tp`) |
| Give the existing student account access to a separate schema | As administrator, run `CREATE DATABASE coursework;` then `GRANT ALL PRIVILEGES ON coursework.* TO 'student'@'localhost';` |

In Dadbod, a schema-specific connection keeps the database selected between runs. With a server-level connection, run `USE tp01;` and your SQL together, or use qualified names such as `tp01.table_name`.

## Neovim keys by window

Keys below come from the installed LazyVim SQL extra and Dadbod plugins. Uppercase letters require Shift. For example, `Space S` means tap Space, then press Shift+s in Normal or Visual mode.

| Where | Keys or command | Action |
| --- | --- | --- |
| Anywhere | `Space D` / `:DBUIToggle` | Toggle the database sidebar. `:DBUI` opens it. |
| Anywhere | `:DBUIAddConnection` | Enter a URL, then a display name. For the local socket account use `mysql://student@localhost/DATABASE` or `mysql://student@localhost/`. |
| Sidebar | `j` / `k`, then `Enter` or `o` | Move and open, expand or collapse the item. Double-click also opens it. |
| Sidebar | `S` / `R` / `H` | Open item in vertical split / refresh / toggle details. |
| Sidebar | `A` / `r` / `d` | Add a connection / rename or edit an eligible item / delete the selected eligible item. |
| Sidebar | `J` / `K`, `Ctrl+j` / `Ctrl+k` | Next / previous sibling, last / first sibling. |
| Sidebar | `Ctrl+p` / `Ctrl+n`, `?` / `q` | Parent / child node, show help / close sidebar. |
| Connected SQL query | `Space S` / Visual `Space S` | Execute the whole buffer / only the selected text. Review the scope before running writes. |
| Connected SQL query | `Space W` / `Space E` | Name and save a temporary query / edit bind parameters. |
| SQL insert mode | `Ctrl+Space`, `Ctrl+n` / `Ctrl+p`, `Enter` | Show completion, move through candidates, accept the selected item (blink.cmp with Dadbod). |
| Result | `vic` then `y` (or `yic`), `yh` | Select and copy a cell, or copy the column headers. |
| Result | `Ctrl+]` / `Space R` | Follow a supported foreign key / toggle expanded MySQL output (reruns the query). |
| Result | `R` / `r` / `Ctrl+c` / `gq` | Rerun the query / recall its first line on the command line / cancel a running query / close the result. |
| Any split | `Ctrl+w` then `h`, `j`, `k` or `l` | Focus left, down, up or right. This also works in the sidebar, where plain `Ctrl+j/k` navigate nodes. |

Use `:verbose nmap <leader>S` or `:verbose xmap <leader>S` inside a connected query to check its mapping. If Zellij intercepts a key, `Ctrl+Alt+g` toggles its locked mode on this workstation.
