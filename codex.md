# Codex and Ollama shortcuts

Open this sheet with `cheat codex`. Run commands in Zsh from the directory you want the agent to work in.

## Start a session

| Command | What it does |
| --- | --- |
| `codex` | Start the usual ChatGPT session |
| `lcodex` | Start local Codex with the Ollama profile, currently Qwen 3.5 4B at 16K |
| `codexgit` | Start Codex with workspace writes and on-request approvals |
| `lcodex -m qwen35-codex:4b-16k` | Select the 4B model explicitly |
| `lcodex -m qwen35-codex:9b-16k` | Select the larger 9B model |
| `lcodex -m codex-local/qwen2.5-coder:7b-16k` | Start Qwen Coder |
| `lcodex -m qwen3.5:9b` | Use the original tag with its own context settings |
| `source ~/.config/zsh/codex.zsh` | Load the local launcher and remove the old fzf wrappers in this tab |

The local profile disables apps and plugins to reduce prompt size. The explicit form is `lcodex --disable apps --disable plugins -m qwen35-codex:9b-16k`. The `codexgit` alias runs `codex --sandbox workspace-write --ask-for-approval on-request`.

## Native session menus

| Scope | ChatGPT | Ollama |
| --- | --- | --- |
| Pick in this directory | `codex resume` | `lcodex resume` |
| Pick across directories | `codex resume --all` | `lcodex resume --all` |
| Latest in this directory | `codex resume --last` | `lcodex resume --last` |
| Latest across directories | `codex resume --all --last` | `lcodex resume --all --last` |
| Open a known ID | `codex resume SESSION_ID` | `lcodex resume SESSION_ID` |

Both commands open the built-in Codex picker. `codex` uses `~/.codex` and `lcodex` uses `~/.codex-ollama`. The two homes share the account sign-in on this machine. Use the matching launcher even for a session ID. The old `command codex --profile ollama-launch resume` shortcut looks in the wrong home.

Type to search, use ↑/↓ to select, Enter to resume, Esc to start a new chat or Ctrl+C to quit. Use Tab to focus the directory, status or sort controls and ←/→ to change them. Select Archived to recover an older chat.

## Manage sessions

| Command | What it does |
| --- | --- |
| `lcodex archive SESSION_ID` | Move a local chat to Archived |
| `lcodex unarchive SESSION_ID` | Restore it to Active |
| `lcodex delete SESSION_ID` | Permanently delete a saved session after confirmation |

For ChatGPT, use `codex` in place of `lcodex`. Ctrl+A archives the selection, Ctrl+T shows the transcript and Ctrl+E expands details. In an active session, use `/model` to change models, `/permissions` to review permissions and F2 to inspect warnings. In Zellij, toggle Ctrl+Alt+G if a key is intercepted.

## Start and check Ollama

Unlock and mount LinuxDrive first. If the mount check prints nothing, wait for the SSD before starting the service.

```sh
findmnt /run/media/$USER/LinuxDrive
sudo systemctl start ollama
ollama list
```

Use `ollama ps` or `watch -n 1 ollama ps` during a response to check the processor and context. A 16K tag should show `16384`. Use `gpumode` or `gpustatus` to check [NVIDIA graphics modes](nvidia.md). Run `sudo systemctl stop ollama` before ejecting the SSD.

## Add a model to /model

After downloading a model, for example with `ollama pull qwen3.5:4b`, run the workstation helper.

```sh
python3 ~/Documents/workstation-setup/scripts/ollama-context.py
```

It creates missing 16K variants for compatible local models and refreshes the picker. Restart `lcodex`, type `/model` and choose a tag ending in `-16k`. Check a saved setting with `ollama show --modelfile qwen35-codex:4b-16k`.

To rebuild the dedicated Ollama profile as well, run `python3 ~/Documents/workstation-setup/scripts/ollama-context.py --restore`. This replaces the local profile and saves the previous version if changed. See `~/Documents/workstation-setup/LOCAL-CODEX.md` for rebuilds after an existing model's weights change.
