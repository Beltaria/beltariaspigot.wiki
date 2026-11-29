# `worlds.<world>.chunks`

Chunk loading, saving, ticking and lighting for this world.

15 options. Part of the [configuration reference](Configuration).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.


### `chunks.disableSaving`

`boolean`, default `false`

When enabled, this option will disable saving world chunks.


### `chunks.unloadDelay`

`integer`, default `0`

### `chunks.unloadEventCooldown`

`integer`, default `0`

### `chunks.skipUnmodifiedUnloadSaves`

`boolean`, default `false`

### `chunks.inhabitedTimeSaveThreshold`

`integer`, default `1200`

### `chunks.autoSaveInterval`

`integer`, default `-1`

### `chunks.maxAutoSaveChunksPerTick`

`integer`, default `24`

### `chunks.neverSaveEntitiesWithMetadata`

`java.util.List<String>`, default `-`

### `chunks.tickDistance`

`integer`, default `-1`

### `chunks.useSpigotTickingSelection`

`boolean`, default `false`

When enabled, uses Spigot's alternative chunk ticking selection algorithm.
This algorithm limits the number of chunks processed each tick and randomly
selects chunks around players for ticking, improving performance at the cost
of deviating from vanilla chunk ticking behaviour (for example, plant growth
rates may differ).
When disabled, uses PandaSpigot's chunk ticking implementation based on
the vanilla 1.9 algorithm, which more closely matches vanilla 1.8/1.9
behaviour while still providing performance optimizations.
Default: false


### `chunks.generationThreads`

`integer`, default `-1`

### `chunks.maxAsyncInstallsPerTick`

`integer`, default `3`

### `chunks.useStarlight`

`boolean`, default `false`

### `chunks.deferLightUpdates`

`boolean`, default `false`

### `chunks.maxTileEntityNbtBytes`

`integer`, default `0`
