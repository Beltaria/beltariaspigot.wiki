# `movement`

Server-side validation of where a client claims to be.

12 options. Part of the [configuration reference](Configuration).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

Subsections: `silentClientPhysics`


### `movement.verticalDesyncTolerance`

`decimal`, default `0`

How far, in blocks, a player's claimed height may differ from the height the server's
own collision resolution produced before the move counts as . 1.8 ships
this test as


### `movement.validateWhileStuck`

`boolean`, default `false`

Keep validating movement for a player who is already inside a block. Vanilla skips
the entire setback - both the  and the  tests -
whenever the player was intersecting a block before the move, so that someone embedded
in terrain is not rubber-banded forever. The side effect is that being inside any block
at all turns the server's wall check off and the client is believed wherever it says it
is, which is what both the ender pearl and the boat routes into a claimed base rely on.
With this enabled the


### `movement.maxPacketsPerTick`

`integer`, default `0`

### `movement.enderPearlSafeLanding`

`boolean`, default `false`

## `movement.silentClientPhysics`

### `movement.silentClientPhysics.enabled`

`boolean`, default `false`

Default: false (vanilla behaviour: a silent client's player does not move)


### `movement.silentClientPhysics.afterTicks`

`integer`, default `5`

Silent ticks, while airborne or moving, before the server takes over. Default: 5


### `movement.silentClientPhysics.idleAfterTicks`

`integer`, default `25`

Silent ticks, while standing still on the ground, before the server takes over.
Keep it above 20, the interval an idle vanilla client reports at. Default: 25


### `movement.silentClientPhysics.resyncDistance`

`decimal`, default `1.0`

How far, in blocks, the client's first position may be from the simulated one and still
be accepted. Default: 1.0


### `movement.silentClientPhysics.hoverAllowanceBlocks`

`decimal`, default `3.0`

Accepted height above the simulation, summed over hoverWindowTicks, past which the client
is resynced anyway. Default: 3.0


### `movement.silentClientPhysics.hoverWindowTicks`

`integer`, default `100`

Window for the height allowance, in ticks. Default: 100


### `movement.silentClientPhysics.teleportGraceTicks`

`integer`, default `100`

### `movement.silentClientPhysics.logResyncs`

`boolean`, default `true`

Log each resync with the silence length and the distance. Default: true
