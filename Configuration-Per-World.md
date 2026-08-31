# Per-world configuration

Settings that can differ between worlds. They live under `worlds`:
`worlds.default` supplies the fallback for every world, and a world name in its place
overrides it for that world only — so `worlds.default.chunks.unloadDelay` sets it
everywhere and `worlds.world_nether.chunks.unloadDelay` overrides the nether.

Paths below are shown relative to `worlds.<world>`.

Server-wide settings live in the [global reference](Configuration-Global).

*Generated from the server sources — do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

## Contents

- [Top level](#top-level) — 6 options
- [`worlds.<world>.hoppers`](#worldsworldhoppers) — 1 option

## Larger sections

- [`worlds.<world>.antiXray`](Configuration-World-Anti-Xray) — 12 options
- [`worlds.<world>.chunks`](Configuration-World-Chunks) — 10 options
- [`worlds.<world>.combat`](Configuration-World-Combat) — 42 options
- [`worlds.<world>.entities`](Configuration-World-Entities) — 14 options
- [`worlds.<world>.mobAi`](Configuration-World-Mob-AI) — 12 options
- [`worlds.<world>.oreMultipliers`](Configuration-World-Ore-Multipliers) — 10 options

## Top level

Options that sit directly at `worlds.<world>`.


### `timeUpdateFrequency`

`integer` · default `100`

How many ticks in between sending time updates to players?
The vanilla option is 20 (every second), but PandaSpigot sets the default
to 100 (every 5 seconds). You would probably be fine setting this even
higher, unless you're constantly changing the time, or the server is lagging.
Default: 100 (deviates from vanilla; PandaSpigot's default)


### `smoothTeleportation`

`boolean` · default `false`

This option makes it so that when players are teleported to a location
with the same rotation they currently have, the server will send a special
packet indicating that the client should not update it's rotation at all.
For example, normally constantly teleporting a player to their own location
will make moving their head very difficult, especially for players with higher latency.
With this option enabled, they will be able to move their head just like normal.


### `disablePlayerData`

`boolean` · default `false`

When enabled, this option disables reading and writing player data such as:
- Position
- Inventory
- Enderchest


### `redstoneImplementation`

`RedstoneImplementation` · default `RedstoneImplementation.VANILLA`

Which redstone dust algorithm to use.
  VANILLA          - stock 1.8 behaviour (recursive re-scan of the wire network).
  EIGENCRAFT       - theosib's accelerator: walks the network breadth-first instead,
                     cutting power changes and block updates on large contraptions.
                     Same final power levels as vanilla. The order in which the
                     neighbours of the triggering wire are updated can still differ:
                     1.8 gives a block update no source position, and where it cannot
                     be recovered the walk picks a heading at random. EXPERIMENTAL
                     here, so verify your contraptions before relying on it.
  ALTERNATE_CURRENT- SpaceWalker's Alternate Current: rebuilds the wire network as a
                     graph and updates it in one pass. Fastest of the three, and like
                     EIGENCRAFT it changes wire update order, so also EXPERIMENTAL.
Default: VANILLA


### `playerTrackingInterval`

`integer` · default `0`

How often, in ticks, a player's movement is re-sent to the clients tracking them.
Vanilla uses 2; 1 sends every tick, which visibly smooths opponents in PvP because
the client interpolates over a shorter gap - at the cost of roughly doubling player
position traffic. Players only: mobs, items and projectiles keep their own intervals.
Applies to tracking entries created after the change, so existing players pick it up
on rejoin or world change. 0 or less keeps vanilla. Default: 0 (vanilla behaviour)


### `moveEventMode`

`MoveEventMode` · default `MoveEventMode.VANILLA`

What a movement packet must change before PlayerMoveEvent fires.
  VANILLA  - stock behaviour: position moved more than 1/16 of a block, or the
             view rotated more than 10 degrees. A player just looking around
             fires the event up to 20 times a second.
  POSITION - as VANILLA, but rotating alone never fires it.
  BLOCK    - fires only when the player enters a different block, cutting
             firings roughly 4-20x for a moving player. Region and border
             plugins keep working - their boundaries are block edges - but
             anything reading fine-grained movement from this event, such as
             PlayerMoveEvent-based anticheats (NoCheatPlus, AAC) or freeze
             plugins, will be blinded. Check your plugin list before using it.
In POSITION and BLOCK modes a cancelled event may snap the view back to a
rotation older than vanilla would; enabling smooth-teleportation avoids the
visible head jerk because the snapback then leaves rotation untouched.
Default: VANILLA


## `worlds.<world>.hoppers`

Hopper transfer behaviour.


### `hoppers.cooldownWhenFull`

`boolean` · default `true`

When a hopper attempts a transfer and moves nothing - its destination cannot
take the items, or what it tried to pull would not fit - it goes on its normal
ticks-per.hopper-transfer cooldown (spigot.yml, 8 ticks) instead of retrying
every tick. A stuck hopper otherwise re-scans its neighbours 20 times a second.
The pause means a transfer resumes up to hopper-transfer ticks later than
vanilla once space appears, which can nudge tick-exact sorting contraptions;
paper.yml's use-hopper-check is the older, off-by-default form of the same idea
and is unaffected by this option.
Default: true (deviates from vanilla; Paper ships cooldown-when-full on)
