# `worlds.<world>.mobAi`

Mob AI: what mobs perceive, how often they think, and how far they plan.

12 options. Part of the [configuration reference](Configuration).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

Subsections: `dab`


### `mobAi.disable`

`boolean`, default `false`

When enabled, entity AI will be disabled.
This has the same effect as Spigot's "nerf-spawner-mobs" option, but applies to all entities.


### `mobAi.senseRefreshTicks`

`integer`, default `1`

How many ticks a mob may reuse its line-of-sight answers before re-testing them.
Asking


### `mobAi.throttleAggressiveTicks`

`boolean`, default `false`

Let mobs that are chasing something take the same one-tick-in-four skip every other
active entity already takes.
Spigot's activation range skips a quarter of the ticks of entities it considers active,
but never of an entity it considers immune - and


### `mobAi.reduceMeleeAttackSearches`

`boolean`, default `false`

Cut the redundant path searches the melee-attack goal runs. Two of them.
The goal selector asks the goal


### `mobAi.keepMeleeAttackGoalActive`

`boolean`, default `false`

Keep the melee-attack goal running while its target is alive and within the mob's
home range, instead of dropping it the moment the mob runs out of path.
Mobs constructed with the goal's  flag - iron golems, wolves, zombies
chasing villagers - already behave exactly this way. Mobs constructed without it, which
includes every zombie chasing a player, quit the goal as soon as their path completes;
the goal selector restarts it on the next pass, and each restart costs a full
SYNCHRONOUS A*, because


### `mobAi.pathfindingMaxNodes`

`integer`, default `0`

### `mobAi.pathfindingRange`

`decimal`, default `-1.0`

## `mobAi.dab`

### `mobAi.dab.enabled`

`boolean`, default `false`

Master switch. Default: false (vanilla behaviour)


### `mobAi.dab.startDistance`

`integer`, default `12`

Full-rate radius in blocks: mobs within it always select goals every tick.
Default: 12


### `mobAi.dab.activationDistMod`

`integer`, default `8`

### `mobAi.dab.maxTickFreq`

`integer`, default `20`

Interval ceiling in ticks - also what mobs outside every player's activation
scan use. Default: 20 (once a second)


### `mobAi.dab.blacklistedTypes`

`java.util.List<String>`, default `-`

Entity types excluded from the throttle, by vanilla save name (for example
,
