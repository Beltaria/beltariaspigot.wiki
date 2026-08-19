# Commands

Commands BeltariaSpigot adds on top of vanilla and Bukkit. Everything else is
unchanged, except `/reload`, which stays registered but refuses and explains why.

*Generated from the server sources — do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

| Command | Permission | What it does |
| --- | --- | --- |
| [`/mspt`](#mspt) | `bukkit.command.mspt` | Gets the server's tick durations |
| [`/fillworld`](#fillworld) | `beltaria.command.fillworld` | Pre-generates chunks around a point, off the main thread, at bounded memory |
| [`/tpsbar`](#tpsbar) | `beltaria.command.tpsbar` | Toggles an action-bar HUD showing TPS, MSPT and your ping |
| [`/beltariareload`](#beltariareload) | `beltaria.command.reload` | Reloads pandaspigot.yml without restarting or reloading plugins |

## `/mspt`

Gets the server's tick durations.

```
/mspt
```

**Permission:** `bukkit.command.mspt`

Per-tick durations, which TPS averages away.


## `/fillworld`

Pre-generates chunks around a point, off the main thread, at bounded memory.

```
/fillworld <world> <radiusChunks> [centerChunkX centerChunkZ] | /fillworld stop <world> | /fillworld status
```

**Permission:** `beltaria.command.fillworld`

Async world pre-generation.


## `/tpsbar`

Toggles an action-bar HUD showing TPS, MSPT and your ping.

```
/tpsbar [player]
```

**Permission:** `beltaria.command.tpsbar`

Per-player performance HUD.


## `/beltariareload`

Reloads pandaspigot.yml without restarting or reloading plugins.

```
/beltariareload
```

**Permission:** `beltaria.command.reload` · **Aliases:** `/breload`, `/kbreload`

Reload pandaspigot.yml without /reload.
