# `worlds.<world>.combat`

Everything PvP: reach, timing, knockback, sprint and projectiles.

50 options. Part of the [configuration reference](Configuration).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

Subsections: `armorDurability`, `knockback`, `splashPotions`


### `combat.invulnerabilityTicks`

`integer`, default `-1`

### `combat.damageOverTimeKeepsHitWindow`

`boolean`, default `false`

### `combat.deterministicProtection`

`boolean`, default `false`

### `combat.maxHitRewindTicks`

`integer`, default `0`

### `combat.attackReachSquared`

`decimal`, default `36.0`

### `combat.attackReachWithoutLosSquared`

`decimal`, default `36.0`

### `combat.threeRayLineOfSight`

`boolean`, default `false`

### `combat.sprintResetOnHit`

`boolean`, default `true`

### `combat.desyncFreeSprintReset`

`boolean`, default `false`

### `combat.suppressSprintEchoes`

`boolean`, default `false`

### `combat.projectilesHitIntersectingTargets`

`boolean`, default `false`

### `combat.projectilePassThroughBlocks`

`java.util.List<String>`, default `-`

## `combat.splashPotions`

Splash potions thrown by players: self-pots that land at once, and lag
compensation for the thrower's ping. Both off by default (vanilla behaviour).

### `combat.splashPotions.instantSelfHit`

`boolean`, default `false`

### `combat.splashPotions.selfHitMinPitch`

`decimal`, default `0.0`

### `combat.splashPotions.lagCompensationMaxTicks`

`integer`, default `0`

Advance a splash potion thrown by a player by their one-way latency (half their
ping) the moment it is spawned, as if the server had received the throw when the
client made it - the same idea as the block-break lag compensation. At most this
many ticks: 2 is reached from a ping of 150 ms, 3 from 250 ms. Capped at ;
0 disables it. The ping is the keep-alive round trip, which a client can inflate by
answering late, so any client can claim the whole allowance - keep it small.
Default: 0 (vanilla behaviour)


### `combat.splashPotions.sendHealthAtOnce`

`boolean`, default `false`

### `combat.sendHealthOnDamage`

`boolean`, default `false`

### `combat.relayKnockbackMovementTicks`

`integer`, default `0`

### `combat.arrowKnockbackMultiplier`

`decimal`, default `1.0`

### `combat.randomArrowTrajectory`

`boolean`, default `true`

This option controls whether or not to add a bit of randomness to an arrow's trajectory.
By default, this is true (vanilla behaviour)


### `combat.randomArrowDamage`

`boolean`, default `true`

This option controls whether or not there is a chance for arrow crits to deal extra damage.
By default, this is true (vanilla behaviour)


## `combat.armorDurability`

### `combat.armorDurability.lossMultiplier`

`decimal`, default `1.0`

### `combat.armorDurability.maxPerHit`

`integer`, default `0`

## `combat.knockback`

These options control velocity players receive when damaged.

### `combat.knockback.friction`

`decimal`, default `2.0`

### `combat.knockback.frictionVertical`

`decimal`, default `-1.0`

Friction divisor applied to the victim's vertical motion only. Any value
<= 0 means


### `combat.knockback.horizontal`

`decimal`, default `0.4`

### `combat.knockback.vertical`

`decimal`, default `0.4`

### `combat.knockback.verticalLimit`

`decimal`, default `0.4000000059604645`

### `combat.knockback.verticalMin`

`decimal`, default `-10.0`

### `combat.knockback.extraHorizontal`

`decimal`, default `0.5`

### `combat.knockback.extraVertical`

`decimal`, default `0.1`

### `combat.knockback.wtapExtraHorizontal`

`decimal`, default `0.5`

### `combat.knockback.wtapExtraVertical`

`decimal`, default `0.1`

### `combat.knockback.pointBlankUsesLookDirection`

`boolean`, default `false`

### `combat.knockback.proportionalResistance`

`boolean`, default `false`

## `combat.knockback.projectiles`

## `combat.knockback.projectiles.rod`

### `combat.knockback.projectiles.rod.override`

`boolean`, default `false`

Use these values instead of the base horizontal/vertical for this projectile.


### `combat.knockback.projectiles.rod.horizontal`

`decimal`, default `0.4`

### `combat.knockback.projectiles.rod.vertical`

`decimal`, default `0.4`

## `combat.knockback.projectiles.arrow`

### `combat.knockback.projectiles.arrow.override`

`boolean`, default `false`

Use these values instead of the base horizontal/vertical for this projectile.


### `combat.knockback.projectiles.arrow.horizontal`

`decimal`, default `0.4`

### `combat.knockback.projectiles.arrow.vertical`

`decimal`, default `0.4`

## `combat.knockback.projectiles.snowball`

### `combat.knockback.projectiles.snowball.override`

`boolean`, default `false`

Use these values instead of the base horizontal/vertical for this projectile.


### `combat.knockback.projectiles.snowball.horizontal`

`decimal`, default `0.4`

### `combat.knockback.projectiles.snowball.vertical`

`decimal`, default `0.4`

## `combat.knockback.projectiles.egg`

### `combat.knockback.projectiles.egg.override`

`boolean`, default `false`

Use these values instead of the base horizontal/vertical for this projectile.


### `combat.knockback.projectiles.egg.horizontal`

`decimal`, default `0.4`

### `combat.knockback.projectiles.egg.vertical`

`decimal`, default `0.4`

## `combat.knockback.projectiles.pearl`

### `combat.knockback.projectiles.pearl.override`

`boolean`, default `false`

Use these values instead of the base horizontal/vertical for this projectile.


### `combat.knockback.projectiles.pearl.horizontal`

`decimal`, default `0.4`

### `combat.knockback.projectiles.pearl.vertical`

`decimal`, default `0.4`
