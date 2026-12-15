# Global configuration

Settings that apply to the whole server. These sit at the root of `pandaspigot.yml`.

Per-world settings live in the [per-world reference](Configuration-Per-World).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

## Contents

- [Top level](#top-level) - 14 options
- [`anvil`](#anvil) - 1 option
- [`asyncChunks`](#asyncchunks) - 7 options
- [`asyncEntityTracker`](#asyncentitytracker) - 4 options
- [`asyncPathfinding`](#asyncpathfinding) - 6 options
- [`books`](#books) - 3 options
- [`chunkPacketCache`](#chunkpacketcache) - 2 options
- [`combat`](#combat) - 5 options
- [`dynamicLore`](#dynamiclore) - 1 option
- [`explosionRays`](#explosionrays) - 2 options
- [`movedPlayerScan`](#movedplayerscan) - 2 options
- [`playerOcclusion`](#playerocclusion) - 1 option
- [`pregen`](#pregen) - 3 options
- [`randomTick`](#randomtick) - 2 options
- [`tickWorkers`](#tickworkers) - 1 option
- [`watchdog`](#watchdog) - 2 options

## Larger sections

- [`connection`](Configuration-Global-Connection) - 13 options
- [`movement`](Configuration-Global-Movement) - 12 options

## Top level

Options that sit directly at the root of the file.


### `trackPluginScoreboards`

`boolean`, default `false`

On servers with plugins that constantly churn through scoreboards, there is a risk of
degraded GC performance due to the number of scoreboards held on by weak references.
Most plugins don't even need the (vanilla) functionality that requires all plugin
scoreboards to be tracked by the server. Instead, only track scoreboards when an
objective is added with a non-dummy criteria.
Default: false (deviates from vanilla; PandaSpigot's default - true tracks every plugin
scoreboard as vanilla does)


### `betterSpawnProtection`

`boolean`, default `true`

Protect spawn from explosions, which vanilla spawn protection does not cover.
Default: true (deviates from vanilla; PandaSpigot's default)


### `optimizeSuffocationCheck`

`boolean`, default `false`

### `honourTicksPerAnimalSpawns`

`boolean`, default `false`

### `logSyncChunkLoads`

`boolean`, default `false`

### `instantRespawn`

`boolean`, default `false`

### `tpsCatchup`

`boolean`, default `true`

### `handlePacketsBetweenTicks`

`boolean`, default `false`

### `asyncPlayerFileWrites`

`boolean`, default `true`

### `chunkCompressionLevel`

`integer`, default `1`

### `playerAutoSaveRate`

`integer`, default `-1`

### `maxPlayerAutoSavePerTick`

`integer`, default `-1`

### `lagCompensation`

`boolean`, default `true`

### `containerLineOfSight`

`boolean`, default `true`

## `anvil`

Anvil costs.


### `anvil.maxLevelCost`

`integer`, default `39`

Most levels an anvil operation costs a player not in creative, 1 to 39. Vanilla
refuses any operation costing 40 levels or more (), and since every
use doubles an item's prior-work penalty, a repaired or enchanted item soon can never
be worked again. With a cap, such an operation costs the cap instead and goes
through: repairs, merges, books and renames alike. The prior-work penalty stored on
the item still grows as vanilla's does; only the levels shown and charged are capped.
Creative players are not affected (they pay nothing, and vanilla never refuses them).
A 1.8 client draws


## `asyncChunks`


### `asyncChunks.enabled`

`boolean`, default `false`

Master switch. Applies to worlds using the standard region-file loader;
worlds with a custom chunk loader keep the synchronous pipeline regardless.


### `asyncChunks.loadThreads`

`integer`, default `-1`

### `asyncChunks.generation`

`boolean`, default `true`

### `asyncChunks.generationThreads`

`integer`, default `1`

### `asyncChunks.decoration`

`boolean`, default `true`

### `asyncChunks.preloadLoginChunk`

`boolean`, default `false`

### `asyncChunks.debugChecks`

`boolean`, default `false`

Enable internal thread-discipline assertions (main-thread checks on the
population path). Costs a little; for tracking down plugin or fork bugs.


## `asyncEntityTracker`


### `asyncEntityTracker.enabled`

`boolean`, default `false`

Master switch.


### `asyncEntityTracker.threads`

`integer`, default `-1`

### `asyncEntityTracker.minEntitiesPerThread`

`integer`, default `100`

Only fan out when at least this many eligible entities exist per worker;
below that the synchronous path runs, the handoff not being worth it.


### `asyncEntityTracker.debugChecks`

`boolean`, default `false`

Enable internal thread-discipline checks (join-stall logging, flush-window
verification). Costs a little; for tracking down plugin or fork bugs.


## `asyncPathfinding`


### `asyncPathfinding.enabled`

`boolean`, default `false`

Master switch.


### `asyncPathfinding.threads`

`integer`, default `-1`

### `asyncPathfinding.maxWaitTicks`

`integer`, default `2`

### `asyncPathfinding.maxPendingSearches`

`integer`, default `512`

Maximum searches in flight at once. Above this, dispatch falls back to the
synchronous search, so a mob surge cannot grow the queue without bound.


### `asyncPathfinding.maxDisplacement`

`decimal`, default `4.0`

### `asyncPathfinding.debugChecks`

`boolean`, default `false`

## `books`

Written books: the NBT they carry has a long exploit history.


### `books.enabled`

`boolean`, default `true`

### `books.maxPageSize`

`integer`, default `2560`

### `books.maxTotalSizeMultiplier`

`decimal`, default `0.98`

## `chunkPacketCache`


### `chunkPacketCache.enabled`

`boolean`, default `false`

Master switch.


### `chunkPacketCache.maxMegabytes`

`integer`, default `128`

## `combat`

Server-wide combat rules. Per-world PvP tuning lives under worlds.


### `combat.disableKnockbackEnchantment`

`boolean`, default `false`

### `combat.disablePunchEnchantment`

`boolean`, default `false`

### `combat.disableFishingRodPlayerCombat`

`boolean`, default `false`

### `combat.ignoreUseItemRightAfterDrop`

`boolean`, default `false`

Ignore a use-item packet that raced a drop by the same player. The 1.8 client
decides


### `combat.hideTrackedPlayerInfo`

`boolean`, default `false`

## `dynamicLore`

The lore plugins draw on items as they are sent to players (dynamic lore sections).


### `dynamicLore.order`

`java.util.List<String>`, default `-`

Top to bottom: plugin names (as /plugins shows them, any case) whose lore sections go
there, and  for the item's own stored lore. A plugin not listed comes after the
listed ones; the stored lore comes first if


## `explosionRays`


### `explosionRays.enabled`

`boolean`, default `false`

Master switch. With enabled=false no thread is started and every search walks on the main thread.


### `explosionRays.threads`

`integer`, default `-1`

## `movedPlayerScan`


### `movedPlayerScan.enabled`

`boolean`, default `false`

Master switch. Read every tick, so /breload flips it live.


### `movedPlayerScan.minPlayers`

`integer`, default `4`

## `playerOcclusion`


### `playerOcclusion.threads`

`integer`, default `1`

## `pregen`


### `pregen.window`

`integer`, default `32`

### `pregen.installBacklogLimit`

`integer`, default `8`

### `pregen.probeBudget`

`integer`, default `200`

## `randomTick`


### `randomTick.enabled`

`boolean`, default `false`

Master switch. Read every tick, so /breload flips it live.


### `randomTick.minChunksPerThread`

`integer`, default `512`

## `tickWorkers`


### `tickWorkers.threads`

`integer`, default `-1`

## `watchdog`

Watchdog early warning, ahead of Spigot's kill timeout.


### `watchdog.earlyWarningSeconds`

`integer`, default `0`

### `watchdog.earlyWarningIntervalSeconds`

`integer`, default `5`

How often, in seconds, to repeat the early-warning dump while the server remains
unresponsive. Default: 5
