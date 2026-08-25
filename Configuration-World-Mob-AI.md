# `worlds.<world>.mobAi`

Mob AI: what mobs perceive, how often they think, and how far they plan.

12 options. Part of the [configuration reference](Configuration).

*Generated from the server sources — do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

Subsections: `dab`


### `mobAi.disable`

`boolean` · default `false`

When enabled, entity AI will be disabled.
This has the same effect as Spigot's "nerf-spawner-mobs" option, but applies to all entities.


### `mobAi.senseRefreshTicks`

`integer` · default `1`

How many ticks a mob may reuse its line-of-sight answers before re-testing them.
Asking "can I see that?" traces a ray through the world, and vanilla discards every
answer at the end of the tick, so a crowd all watching the same player costs one ray
trace per mob per tick. The answer barely changes at that rate: the goals that consume
it already tolerate losing sight of a target for a full 60 ticks before acting on it.
Raising this makes a mob's perception up to that many ticks stale - it can keep swinging
for a fraction of a second after you break line of sight, and take the same fraction to
notice you reappear. It affects what MOBS perceive only; nothing a player does is
validated through this. 4 is a good setting on a crowded world.
1 disables the reuse entirely. Default: 1 (vanilla behaviour)


### `mobAi.throttleAggressiveTicks`

`boolean` · default `false`

Let mobs that are chasing something take the same one-tick-in-four skip every other
active entity already takes.
Spigot's activation range skips a quarter of the ticks of entities it considers active,
but never of an entity it considers immune - and "is chasing something" is one of the
immunities. The consequence is that the mobs costing the most are the exact mobs that
never skip anything: a swarm all targeting one player ticks 100% of ticks, by design.
This does not let a chasing mob stop ticking, and does not change activation range - a
mob mid-pursuit still never freezes because it wandered too far from a player. It only
lets it update three ticks in four instead of four. Be clear about what a skipped tick
means: no movement, no goal updates and no attack-cooldown countdown happen on it, so a
chasing mob covers ground about 25% slower and, against a kiting player, swings about
25% less often. (A mob actually trading hits keeps full-rate ticking - being recently
hurt is its own immunity - so stand-and-fight melee is much less affected.) This is a
combat-balance trade, not a free skip; it buys about a quarter of all mob AI and
movement cost on a crowded world.
Default: false (vanilla behaviour)


### `mobAi.reduceMeleeAttackSearches`

`boolean` · default `false`

Cut the redundant path searches the melee-attack goal runs. Two of them.
The goal selector asks the goal "can you start?" every third tick for every mob that
has a target but is not attacking, and vanilla answers with a full A* every time, with
no cooldown - unlike the 4-11 tick one it uses once it is running. When the target
cannot be reached that search repeats forever, so a mob at the foot of a walled-off
player searches six times a second indefinitely. With this on, a search that did not
reach the target arms a 6-21 tick backoff, dropped the moment the target changes or
moves a full block. A mob that CAN reach its target is never delayed, and a moving
target is never throttled.
The other: on starting, the goal zeroed its repath cooldown, which made it recompute
the identical search on the very next tick and discard the one it had just been handed.
With this on it keeps that path and seeds the cooldown normally, so the mob follows a
path computed one tick earlier - about a quarter of a block of staleness against a
sprinting player.
Default: false (vanilla behaviour; enabling it changes only how often a search runs)


### `mobAi.keepMeleeAttackGoalActive`

`boolean` · default `false`

Keep the melee-attack goal running while its target is alive and within the mob's
home range, instead of dropping it the moment the mob runs out of path.
Mobs constructed with the goal's "long memory" flag - iron golems, wolves, zombies
chasing villagers - already behave exactly this way. Mobs constructed without it, which
includes every zombie chasing a player, quit the goal as soon as their path completes;
the goal selector restarts it on the next pass, and each restart costs a full
SYNCHRONOUS A*, because "can you start?" has to be answered on the spot and cannot be
handed to a worker. A crowd swarming one player finishes paths constantly, so that
restart cost dominates everything else - measured at roughly half the server thread
with 2000 zombies on a single player. Held open, the goal repaths through its own
4-11 tick throttle instead, which is both rate limited and eligible to run off-thread.
The visible change is that an aggravated mob is stickier: it no longer briefly releases
the goal on arrival and let a wander goal step it away. Attack timing is unaffected -
the attack cooldown is a field that already survived the restarts.
Default: false (vanilla behaviour)


### `mobAi.pathfindingMaxNodes`

`integer` · default `0`

Cap how many nodes one path search may expand before it gives up and returns the
best route it found so far.
1.8's A* has no node budget and no time budget - the only cutoff is a cost limit of
twice the follow range, so a mob with a large follow range on open ground can expand
several thousand nodes for a single search, and a mob that cannot reach its target
expands every reachable node in range before conceding. The algorithm already has a
correct partial exit for that case (it returns the closest node it reached); this just
reaches it sooner, so the worst case is bounded instead of open-ended.
3000 is high enough that ordinary searches finish long before hitting it and return
exactly what vanilla would - it clips only the pathological ones. Lower it if you would
rather mobs solve long detours in several steps as they advance. Any value below 1
leaves the search unbounded.
Default: 0 (vanilla behaviour)


### `mobAi.pathfindingRange`

`decimal` · default `-1.0`

Cap the radius a path search plans over, independently of the follow range.
Follow range is how far a mob notices and pursues you; 1.8 reuses it as the planning
radius too. It is 16 for most mobs but 35 for zombies, 40 for withers, 48 for blazes
and 64 for endermen, and search cost grows with the square of it - a zombie plans over
a 51-block cache, roughly five times the area a follow-range-16 mob does.
Setting this lower does not change what a mob notices, chases or attacks; it only
shortens how far ahead it plans. A goal beyond the range is pursued through an
intermediate point three-quarters of the range along the line to it - 1.8's search
only accepts nodes near the GOAL, so a shorter range alone would make far targets
unpathable outright rather than incrementally planned - and the mob re-plans as each
leg completes, which is what later Minecraft versions do. The visible trade is that a
mob is worse at solving a large structure in one go from far away, and legs are aimed
straight at the target, so a huge dead-end detour can take several re-plans to escape.
20-24 is the useful range if you want this; values below 4 are treated as 4.
Default: -1 (use the follow range, vanilla behaviour)


## `mobAi.dab`

Distance-tiered AI throttling (the DAB design from Pufferfish, adapted to 1.8's
goal selectors - 1.8 has no Brain system). Mobs re-decide WHAT to do (goal
selection, the expensive walk over every goal) at an interval derived from their
distance to the nearest player: interval = clamp(distanceSq >> activationDistMod,
1, maxTickFreq), and 1 - every tick, vanilla - inside startDistance. Goals that
are already running keep ticking every tick, and goals whose continue-condition
fails still stop immediately (the cheap prune is never throttled - only the full
re-selection walk is); the visible cost is that a distant mob may be up to
maxTickFreq ticks late to START a goal or to switch to a higher-priority one.
Combines multiplicatively with the chasing-entities activation-range tick-skip
for distant chasers - both are opt-in. Entity sensing and pathfinding cadence
are unaffected.

### `mobAi.dab.enabled`

`boolean` · default `false`

Master switch. Default: false (vanilla behaviour)


### `mobAi.dab.startDistance`

`integer` · default `12`

Full-rate radius in blocks: mobs within it always select goals every tick.
Default: 12


### `mobAi.dab.activationDistMod`

`integer` · default `8`

Right-shift applied to the squared distance to derive the interval; smaller
values throttle more aggressively. With the default 8, a mob 32 blocks out
re-decides every 4 ticks, 64 blocks out every 16. Default: 8


### `mobAi.dab.maxTickFreq`

`integer` · default `20`

Interval ceiling in ticks - also what mobs outside every player's activation
scan use. Default: 20 (once a second)


### `mobAi.dab.blacklistedTypes`

`java.util.List<String>` · default `—`

Entity types excluded from the throttle, by vanilla save name (for example
"Creeper", "Villager"). Resolved when an entity is created: editing this list
(or flipping enabled) applies to entities spawned after the reload, not to ones
already alive. Empty by default.
