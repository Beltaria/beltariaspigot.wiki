# `movement`

Server-side validation of where a client claims to be.

12 options. Part of the [configuration reference](Configuration).

*Generated from the server sources — do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

Subsections: `silentClientPhysics`


### `movement.verticalDesyncTolerance`

`decimal` · default `0`

How far, in blocks, a player's claimed height may differ from the height the server's
own collision resolution produced before the move counts as "moved wrongly". 1.8 ships
this test as "if (d12 > -0.5 || d12 < 0.5)", which is true for every number, so the
vertical part of the check has never actually run: a player below a floor can claim to
be standing above it and be believed. The horizontal components were always checked.
0 or less keeps 1.8 behaviour: the check stays off. To enable it, 0.75 stays above the
0.6 block step height, because a player walking up a slab can resolve the step slightly
differently from the server and rubber-banding stairs would be worse than the exploit;
0.5 is what vanilla appears to have intended.
Default: 0 (vanilla behaviour)


### `movement.validateWhileStuck`

`boolean` · default `false`

Keep validating movement for a player who is already inside a block. Vanilla skips
the entire setback - both the "moved wrongly" and the "ended up inside a block" tests -
whenever the player was intersecting a block before the move, so that someone embedded
in terrain is not rubber-banded forever. The side effect is that being inside any block
at all turns the server's wall check off and the client is believed wherever it says it
is, which is what both the ender pearl and the boat routes into a claimed base rely on.
With this enabled the "moved wrongly" test still applies while stuck. Escaping is not
affected: a block already overlapping a player does not resist their movement, so the
server agrees with the client and lets them out. A wall they are not yet inside does
resist, and that is the case this stops.
Default: false (vanilla behaviour)


### `movement.maxPacketsPerTick`

`integer` · default `0`

Most movement packets a single player may have handled in one server tick before the
rest of that tick's are dropped and the player is resynced. A client that freezes its
own socket without closing it is not disconnected - nothing times out for 30 seconds -
so it can move around locally and then release the whole queue at once. The main thread
drains its task queue to empty every tick, so all of it is handled with no tick in
between, and the per-packet distance limits are all satisfied because a long path
replayed as many short steps is short at every step.
Off by default. A server that hitches for a second produces the same shape - a queue
that built up while nothing was processed - and counting packets cannot tell the two
apart, so enabling this trades a rubber-band for everyone during a lag spike. It is also
not what keeps anyone out of a base: a burst that must satisfy the collision checks at
every step cannot cross a wall however fast it arrives. Enable it to bound how far a
player can travel in a single tick.
A normal client sends one or two per tick; 40 is about two seconds of ordinary movement.
0 or less disables the check. Default: 0
See also keep-alive-timeout-seconds, which bounds how long the freeze itself can last.


### `movement.enderPearlSafeLanding`

`boolean` · default `false`

Refuse an ender pearl teleport that would leave the player inside a solid block.
1.8 teleports the thrower to the pearl's own position, and a pearl is a 0.25 cube while
a player is 0.6 x 1.8: a gap the pearl passes through often does not fit the player. The
server has no push-out for a player stuck in a block - instead the stuck state disables
the movement handler's wall check, after which the client is believed wherever it says
it is. That is how a pearl thrown at the underside of a claimed base puts the thrower
inside it. When the landing is blocked the pearl is still consumed and the player simply
does not move.
This also refuses pearls that 1.8 players legitimately throw to stick inside a wall.
Default: false (vanilla behaviour)


## `movement.silentClientPhysics`

Keep a player moving when their client stops talking. A player's own physics - gravity,
the move, knockback, fall damage, fire - only runs when a movement packet arrives, so a
client that freezes (a resource pack reload, or a freeze on purpose) hangs mid-air for as
long as it likes, keeps a knockback it was dealt unapplied, and stands in lava unhurt.
With this on, once a client has been silent for afterTicks the server runs the player's
tick itself, from the velocity of its last two positions - or from the knockback the
server is still holding for it. What the server simulated is what happened: when the
client talks again, a position within resyncDistance of the simulated one is accepted
(a lag spike gives that, both sides simulating the same gravity); anything further, or
any silence that began with a knockback, teleports the client to where the server has
it, the way a moved-wrongly does. Short freezes repeated to hang in the air add up as a
height debt and are resynced past hoverAllowanceBlocks within hoverWindowTicks.
A client that keeps its connection sends a position every tick while moving or airborne,
so a healthy player never reaches the threshold; a player standing still reports only
every 20 ticks, which idleAfterTicks stays above. The cost falls on unstable connections:
a spike longer than afterTicks while airborne can end in a rubber-band the length of
the spike. Each resync is logged so that can be measured before this goes live.

### `movement.silentClientPhysics.enabled`

`boolean` · default `false`

Default: false (vanilla behaviour: a silent client's player does not move)


### `movement.silentClientPhysics.afterTicks`

`integer` · default `5`

Silent ticks, while airborne or moving, before the server takes over. Default: 5


### `movement.silentClientPhysics.idleAfterTicks`

`integer` · default `25`

Silent ticks, while standing still on the ground, before the server takes over.
Keep it above 20, the interval an idle vanilla client reports at. Default: 25


### `movement.silentClientPhysics.resyncDistance`

`decimal` · default `1.0`

How far, in blocks, the client's first position may be from the simulated one and still
be accepted. Default: 1.0


### `movement.silentClientPhysics.hoverAllowanceBlocks`

`decimal` · default `3.0`

Accepted height above the simulation, summed over hoverWindowTicks, past which the client
is resynced anyway. Default: 3.0


### `movement.silentClientPhysics.hoverWindowTicks`

`integer` · default `100`

Window for the height allowance, in ticks. Default: 100


### `movement.silentClientPhysics.teleportGraceTicks`

`integer` · default `100`

Ticks after a server teleport (a plugin's /tp, a respawn, a world change) before the
server may take over again. The client goes quiet while it loads the chunks it landed
in, and its positions from before the teleport say nothing about its velocity after it.
Default: 100


### `movement.silentClientPhysics.logResyncs`

`boolean` · default `true`

Log each resync with the silence length and the distance. Default: true
