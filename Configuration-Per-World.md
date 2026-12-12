# Per-world configuration

Settings that can differ between worlds. They live under `worlds`:
`worlds.default` supplies the fallback for every world, and a world name in its place
overrides it for that world only - so `worlds.default.chunks.unloadDelay` sets it
everywhere and `worlds.world_nether.chunks.unloadDelay` overrides the nether.

Paths below are shown relative to `worlds.<world>`.

Server-wide settings live in the [global reference](Configuration-Global).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

## Contents

- [Top level](#top-level) - 5 options
- [`worlds.<world>.hoppers`](#worldsworldhoppers) - 1 option
- [`worlds.<world>.worldgen`](#worldsworldworldgen) - 3 options

## Larger sections

- [`worlds.<world>.antiXray`](Configuration-World-Anti-Xray) - 13 options
- [`worlds.<world>.cannons`](Configuration-World-Cannons) - 9 options
- [`worlds.<world>.chunks`](Configuration-World-Chunks) - 15 options
- [`worlds.<world>.combat`](Configuration-World-Combat) - 50 options
- [`worlds.<world>.entities`](Configuration-World-Entities) - 16 options
- [`worlds.<world>.mobAi`](Configuration-World-Mob-AI) - 12 options
- [`worlds.<world>.oreMultipliers`](Configuration-World-Ore-Multipliers) - 10 options

## Top level

Options that sit directly at `worlds.<world>`.


### `smoothTeleportation`

`boolean`, default `false`

This option makes it so that when players are teleported to a location
with the same rotation they currently have, the server will send a special
packet indicating that the client should not update it's rotation at all.
For example, normally constantly teleporting a player to their own location
will make moving their head very difficult, especially for players with higher latency.
With this option enabled, they will be able to move their head just like normal.


### `disablePlayerData`

`boolean`, default `false`

When enabled, this option disables reading and writing player data such as:
- Position
- Inventory
- Enderchest


### `redstoneImplementation`

`RedstoneImplementation`, default `RedstoneImplementation.VANILLA`

### `playerTrackingInterval`

`integer`, default `0`

### `moveEventMode`

`MoveEventMode`, default `MoveEventMode.VANILLA`

## `worlds.<world>.hoppers`

Hopper transfer behaviour.


### `hoppers.cooldownWhenFull`

`boolean`, default `true`

## `worlds.<world>.worldgen`

World generation settings that go beyond the generator's own options.


## `worldgen.secretSeeds`

### `worldgen.secretSeeds.decoration`

`boolean`, default `false`

### `worldgen.secretSeeds.structures`

`boolean`, default `false`

### `worldgen.secretSeeds.slimeChunks`

`boolean`, default `false`

Slime chunks. Moves every slime chunk in the world, so existing slime farms stop
working - only turn this on for a fresh world. Default: false
