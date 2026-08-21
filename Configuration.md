# Configuration reference

Every option in `pandaspigot.yml`, with its type, default and the same explanation the
server writes into the file it generates.

The file name is inherited from upstream PandaSpigot so existing configs and tooling keep
working. Options default to vanilla behaviour unless the description says otherwise.

*Generated from the server sources — do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

## Global — 49 options

- [All global settings](Configuration-Global)

## Per-world — 103 options

- [All per-world settings](Configuration-Per-World)
- [`antiXray`](Configuration-World-Anti-Xray) — 12 options
- [`chunks`](Configuration-World-Chunks) — 10 options
- [`combat`](Configuration-World-Combat) — 40 options
- [`entities`](Configuration-World-Entities) — 13 options
- [`mobAi`](Configuration-World-Mob-AI) — 12 options
- [`oreMultipliers`](Configuration-World-Ore-Multipliers) — 10 options

## Defaults that differ from vanilla

Everything else ships with vanilla behaviour.

| Option | Scope | Default |
| --- | --- | --- |
| `movement.verticalDesyncTolerance` | Global | `0.75` |
| `movement.validateWhileStuck` | Global | `true` |
| `movement.enderPearlSafeLanding` | Global | `true` |
| `combat.disableKnockbackEnchantment` | Global | `true` |
| `combat.disablePunchEnchantment` | Global | `true` |
| `combat.disableFishingRodPlayerCombat` | Global | `true` |
| `combat.ignoreUseItemRightAfterDrop` | Global | `true` |
| `mobAi.reduceMeleeAttackSearches` | Per-world | `true` |
| `mobAi.keepMeleeAttackGoalActive` | Per-world | `true` |
