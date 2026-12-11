# `worlds.<world>.entities`

Entity crowding, limits and cleanup. Mob BEHAVIOUR lives under mobAi.

16 options. Part of the [configuration reference](Configuration).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

Subsections: `vehicles`


### `entities.disableCollisions`

`boolean`, default `false`

### `entities.skipIgnoredPushSearches`

`boolean`, default `false`

## `entities.vehicles`

### `entities.vehicles.disableCollisions`

`boolean`, default `false`

### `entities.vehicles.maxCollisions`

`integer`, default `0`

### `entities.vehicles.obeyActivationRange`

`boolean`, default `false`

### `entities.maxCramming`

`integer`, default `0`

### `entities.perChunkSaveLimit`

`java.util.Map<String,Integer>`, default `-`

Maximum number of entities of a given type saved to, and loaded from, a single
chunk - keyed by the vanilla save name (for example


### `entities.maxLifespanTicks`

`java.util.Map<String,Integer>`, default `-`

Maximum lifespan, in ticks, per entity type - keyed by the vanilla save name
(for example


### `entities.itemDespawnRateByType`

`java.util.Map<String,Integer>`, default `-`

Per-item despawn time in ticks, keyed by Bukkit material name (for example


### `entities.removeUnloadedProjectiles`

`boolean`, default `false`

### `entities.maxMapDecorations`

`integer`, default `0`

### `entities.optimizeTntMovement`

`boolean`, default `false`

### `entities.tntMovesInWater`

`boolean`, default `false`

### `entities.optimizeLiquidExplosions`

`boolean`, default `true`

### `entities.optimizeArmorStandMovement`

`boolean`, default `false`

### `entities.armorStandCollisionLookups`

`boolean`, default `true`
