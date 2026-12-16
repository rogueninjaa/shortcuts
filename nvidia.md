# NVIDIA GPU modes

On this Ubuntu hybrid graphics laptop, `prime-select` chooses which graphics profile is used. Check the selected profile with:

```bash
prime-select query
```

| Profile | Command | What it selects |
| --- | --- | --- |
| Intel | `sudo prime-select intel` | Integrated Intel graphics only; the NVIDIA driver is normally inactive. |
| On-demand | `sudo prime-select on-demand` | Intel for normal desktop use, with NVIDIA available for applications that request it. |
| NVIDIA | `sudo prime-select nvidia` | NVIDIA as the primary graphics GPU. |

After changing profiles, save your work and reboot for the change to take effect. Then run `prime-select query` again. `nvidia-smi` can show NVIDIA driver and GPU status when the NVIDIA driver is loaded; an error saying it cannot communicate with the driver is expected in Intel mode.

## Current setup note

The documented Zsh helper names `gpumode`, `gpustatus`, `intelmode`, `ondemandmode` and `nvidiamode` are not currently available: `~/.zshrc` has a guarded source line for `~/.config/zsh/gpu.zsh`, but that file is missing. Use the `prime-select` commands above for now. `prime-select query` currently reports `intel` on this laptop.
