# `worlds.<world>.entities`

Entity crowding, limits and cleanup. Mob BEHAVIOUR lives under mobAi.

15 options. Part of the [configuration reference](Configuration).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

Subsections: `vehicles`


### `entities.disableCollisions`

`boolean`, default `false`

When enabled, living entities no longer push each other (the per-tick collision
scan is skipped entirely). This is a large performance win on crowded worlds but
changes gameplay: mobs and players will overlap.
Default: false (vanilla behaviour)


### `entities.skipIgnoredPushSearches`

`boolean`, default `false`

CraftBukkit already lets a mob push other living entities only every other tick. When
enabled, the neighbour search is skipped on the ticks those pushes are ignored, unless the
world holds a boat, a minecart or another pushable entity that is not alive. About half
the push searches of a crowd of mobs. The cost: Spigot's max-entity-collisions count is
reset on those ticks as if a neighbour had been found, so in a very dense crowd a mob can
push one neighbour more or less on a tick.
Default: false


## `entities.vehicles`

Boats and minecarts. They are the only entities in the game with a collision box of
their own, which puts them on a much more expensive tick path than any mob, and none
of the options above reach them.

### `entities.vehicles.disableCollisions`

`boolean`, default `false`

When enabled, boats and minecarts no longer push each other and the per-tick scan
that finds them to push is skipped entirely.
This is the vehicle counterpart of entities.disableCollisions, and is a separate
option because it is a bigger behavioural change than that one: vehicles that cannot
push each other can come to rest inside one another, and a queue of carts on a rail
will no longer shunt along. Turning it on is right for a PvP or minigame server where
vehicles are scenery; it is wrong for a survival server with a rail network.
Measured with 1500 minecarts in one place, this scan alone was 27% of the server
thread. Default: false (vanilla behaviour)


### `entities.vehicles.maxCollisions`

`integer`, default `0`

Maximum number of nearby entities a moving vehicle will collide with in one
movement step. 0 is unlimited, which is vanilla.
This bounds the OTHER half of the cost. A moving vehicle asks the world for every
entity near it - and unlike anything else in the game a vehicle collides with mobs
and players too - so a pile of vehicles is quadratic: each one looks at all the
others, every tick. The overlaps are real, so nothing makes that scan cheaper; the
only way to bound it is to look at fewer of them, which is what this does. The limit
stops the scan itself, so the saving is the scan and not just its result.
Over the limit, a vehicle stops noticing further neighbours and may pass through
them. This matters far less than it sounds: a vehicle with dozens of things touching
it is already wedged, and the neighbours past the first few change nothing about
where it ends up. Spigot has taken exactly this trade for living entities since 1.8
under max-entity-collisions, whose default is 8.
8 mirrors that and is a sane setting. Default: 0 (vanilla behaviour)


### `entities.vehicles.obeyActivationRange`

`boolean`, default `false`

When enabled, an unmanned boat or minecart obeys Spigot's misc-activation-range
like anything else, instead of ticking forever wherever it is.
Vehicles are exempt from activation range today, and not deliberately: the exemption
is a rule that keeps entities which are off the ground or in water ticking, meant for
things in flight. A minecart on flat rail sets its vertical motion to zero, so it
never registers as standing on anything and is off the ground permanently; a boat is
permanently in water. Both are therefore immune for as long as they exist. A thousand
carts parked in a corner of the world nobody has visited for a week still cost a full
tick each, every tick.
A ridden vehicle is never affected - a player on a cart keeps it ticking, as do fire
and being a passenger of something else. Enabling this only reaches vehicles that are
both empty and far from every player, which then freeze until someone approaches.
That is the same bargain activation range already makes for mobs, and the reason it
is off by default is that it is not the bargain vanilla makes: minecart contraptions
beyond the activation range - hopper carts under a farm, a long automated line - will
stop while unattended. Default: false (vanilla behaviour)


### `entities.maxCramming`

`integer`, default `0`

Damage the mobs OVER this many sharing a block, as the maxEntityCramming game rule
does from 1.11 onwards. 0 disables it, which is 1.8's behaviour.
Only the surplus is damaged, not everything in the block: 100 mobs in one block with a
limit of 24 damages 76 of them, and the block settles at the limit instead of emptying.
(Vanilla damages the whole crowd; this is deliberately gentler, because with entity
collisions disabled mobs overlap far more readily than vanilla ever intended.)
Entities that cannot be pushed are neither counted nor damaged, which is the same
eligibility vanilla uses - so armour stands, item frames and dropped items are safe, and
an armour-stand build in one block is never culled.
Understand what this is for: it does not make a crowd cheaper to tick, it makes the
crowd smaller by killing things. It is a safety valve against pile-ups you did not
intend - a broken farm, a stacking plugin, a mob trap - not a way to run more mobs. If
you deliberately want thousands of mobs alive, leave this off.
Vanilla finds crowding inside the per-entity push scan, which is pairwise and is exactly
the cost entities.disableCollisions exists to remove, so that is not how this is done here:
occupancy is counted in a single pass over the entity list at the start of each tick. The
count is therefore taken before entities move that tick, which is accurate enough for a
limit measured in dozens.
Damage is 6, as vanilla, and lands about every ten ticks because ordinary damage
invulnerability applies. It arrives as SUFFOCATION, because 1.8 has no cramming damage
cause and adding one would change the API. Players are never counted and never crammed,
so a crowd cannot be used to kill one - a deliberate deviation from vanilla, which does
cram players.
One honest limitation: damage lands in the entity tick, so a pile OUTSIDE Spigot's
entity-activation-range is counted but not damaged until something activates it - an
AFK farm beyond activation range still piles up, then thins abruptly when a player
comes near. Vanilla shares this shape (its cramming lives in the push scan, which
inactive entities also skip); size the limit with that in mind.
Vanilla's own default is 24 if you want to mirror it. Default: 0 (1.8 behaviour)


### `entities.perChunkSaveLimit`

`java.util.Map<String,Integer>`, default `-`

Maximum number of entities of a given type saved to, and loaded from, a single
chunk - keyed by the vanilla save name (for example "Arrow: 100"). Chunks stuffed
with entities are a common lag machine and can stall the server when they load.
The limit is per type on purpose: a single combined cap would drop whatever came
last in iteration order, which can mean losing item frames, armor stands or
paintings from a build just because the chunk also held a pile of arrows.
Empty by default (no limits).


### `entities.maxLifespanTicks`

`java.util.Map<String,Integer>`, default `-`

Maximum lifespan, in ticks, per entity type - keyed by the vanilla save name
(for example "Arrow: 1200" removes arrows after one minute). Entities older than
their limit are removed, bounding entity accumulation from stuck projectiles on
long-running servers. Players are never affected. Empty by default (no limits).


### `entities.itemDespawnRateByType`

`java.util.Map<String,Integer>`, default `-`

Per-item despawn time in ticks, keyed by Bukkit material name (for example
"ARROW: 600" despawns dropped arrows after 30 seconds). Overrides Spigot's single
item-despawn-rate for the listed materials only; anything not listed keeps it.
Useful on PvP servers where arrows and blocks are the bulk of ground clutter but
dropped gear should stay long enough to be recovered. Empty by default.


### `entities.removeUnloadedProjectiles`

`boolean`, default `false`

Remove projectiles - arrows, snowballs, eggs, thrown potions, ender pearls -
that leave the loaded area. Such a projectile belongs to no chunk, is never
deactivated, and ticks for as long as the server runs. Mirrors PaperSpigot's
remove-unloaded.enderpearls / falling-blocks / tnt-entities. Default: false


### `entities.maxMapDecorations`

`integer`, default `0`

Maximum number of decorations (player/frame markers) a single map may hold.
Map icons are not always removed when the item frame holding them is destroyed,
so a map can accumulate them without bound until it is expensive to send.
0 disables the limit (vanilla behaviour). Default: 0


### `entities.optimizeTntMovement`

`boolean`, default `false`

### `entities.optimizeLiquidExplosions`

`boolean`, default `true`

Treat liquid as fully absorbing an explosion ray instead of tracing through it
(TacoSpigot). Close to what water and lava's blast resistance does in vanilla anyway,
but not bit-identical.
Default: true (deviates from vanilla; PandaSpigot's default)


### `entities.optimizeArmorStandMovement`

`boolean`, default `false`

### `entities.armorStandCollisionLookups`

`boolean`, default `true`

Armor stands look for entities inside their own bounding box every tick, so that a
rideable minecart driven into one gets pushed away. Turn this off to skip the scan;
stands then stop pushing minecarts. Paper ships the same switch as
armor-stands-do-collision-entity-lookups.
