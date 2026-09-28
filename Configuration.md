# Configuration reference

Every option in `pandaspigot.yml`, with its type, default and the same explanation the
server writes into the file it generates.

The file name is inherited from upstream PandaSpigot so existing configs and tooling keep
working. Options default to vanilla behaviour unless the description says otherwise.

*Generated from the server sources — do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

## Global — 67 options

- [All global settings](Configuration-Global)
- [`connection`](Configuration-Global-Connection) — 8 options
- [`movement`](Configuration-Global-Movement) — 12 options

## Per-world — 116 options

- [All per-world settings](Configuration-Per-World)
- [`antiXray`](Configuration-World-Anti-Xray) — 12 options
- [`chunks`](Configuration-World-Chunks) — 12 options
- [`combat`](Configuration-World-Combat) — 46 options
- [`entities`](Configuration-World-Entities) — 14 options
- [`mobAi`](Configuration-World-Mob-AI) — 12 options
- [`oreMultipliers`](Configuration-World-Ore-Multipliers) — 10 options

## Defaults that differ from vanilla

Everything else ships with vanilla behaviour.

| Option | Scope | Default |
| --- | --- | --- |
| `trackPluginScoreboards` | Global | `false` |
| `betterSpawnProtection` | Global | `true` |
| `asyncPlayerFileWrites` | Global | `true` |
| `lagCompensation` | Global | `true` |
| `connection.packetLimiter` | Global | `—` |
| `timeUpdateFrequency` | Per-world | `100` |
| `entities.optimizeLiquidExplosions` | Per-world | `true` |
| `hoppers.cooldownWhenFull` | Per-world | `true` |
| `combat.attackReachWithoutLosSquared` | Per-world | `36.0` |
