# deadlock

Linux/Proton config for Deadlock — CompLock pack plus chosen optional mods.
Game files live on the NTFS Steam library (`/mnt/windows/SteamLibrary`), the Wine
prefix lives on btrfs (`~/.local/share/deadlock-prefix`, symlinked from
`steamapps/compatdata/1422450` so Proton can create `dosdevices/c:`).

## Files

- `video.txt` — `r_texture_stream_mip_bias 4`, MBOIT off, distance-field
  reflections/shadows/AO off, half-res noisy effects. Fullscreen 1600x900,
  fps uncapped. Copy to
  `~/.local/share/Steam/userdata/<id>/1422450/local/cfg/video.txt`
  (or `game/citadel/cfg/video.txt` if it exists — it takes priority).
- `gameinfo.gi` — CompLock's engine block: no cloth, no ragdolls, tick lines off,
  damage batching. Copy to `game/citadel/gameinfo.gi`.
- `mods.txt` — the pak list in `game/citadel/addons`.

## Addons

| pak | mod |
| --- | --- |
| 01 | HUD++ (CompLock) |
| 02 | Particle Pruning, stock tracers |
| 03 | Sound stack update cap |
| 05 | jcStani's HP Bars |
| 06 | Low detail map |
| 07 | No Cloth |
| 08 | Thicker Outlines (DX11 variant, renamed from pak06) |
| 11 | Lower Gun Sounds |
| 26 | Sinner's Light Fix — green bulb + beep |

Sources: deadlockconfig.com (CompLock), Rintachi Optimization Pack (paks 08/11/26).

## Notes

- After a Deadlock patch, re-drop the paks and `gameinfo.gi` — updates wipe addons.
- Changing anything in the in-game Video menu rewrites `video.txt`; re-copy it.
- If matchmaking stops working, remove `gameinfo.gi` and verify game files first.
- Launch options: `__NV_PRIME_RENDER_OFFLOAD=1 __VK_LAYER_NV_optimus=NVIDIA_only gamemoderun %command%`
  — the offload env is required because the internal panel is wired to the Intel iGPU.
