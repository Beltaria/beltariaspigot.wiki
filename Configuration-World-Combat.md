# `worlds.<world>.combat`

Everything PvP: reach, timing, knockback, sprint and projectiles.

50 options. Part of the [configuration reference](Configuration).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

Subsections: `armorDurability`, `knockback`, `splashPotions`


### `combat.invulnerabilityTicks`

`integer`, default `-1`

How many ticks a player stays invulnerable after taking a hit. Vanilla is 20 (half
a second) and it is what caps the hit rate of 1.8 combat: the counter also gates the
half-window in which a stronger hit still lands, so lowering it lets combos connect
faster and raises effective DPS, closer to 1.7 PvP. Players only - mobs keep vanilla
timing. Retune your knockback settings alongside it, since hits land more often.
Written to a player when they join, when they respawn, when they move to a world
configured differently and after /beltariareload - so a plugin calling
setMaximumNoDamageTicks or setNoDamageTicks afterwards keeps the last word.
-1 keeps vanilla's 20; a player arriving from a world with another value, or still
carrying one after a reload, gets 20 back. Default: -1 (vanilla behaviour)


### `combat.damageOverTimeKeepsHitWindow`

`boolean`, default `false`

In vanilla a poison or wither tick, burning, fire, lava, a cactus, suffocation,
drowning and starvation open the same invulnerability window as a sword hit. A hit
landing in the next 10 ticks then deals only its damage minus that 1 and gets no
knockback and no hurt effect: 4 hits in 10 under Poison I, 5 in 6 under Poison II.
With this on, that damage keeps a window of its own: it hurts at exactly vanilla's
rate, an open hit window still blocks it as in vanilla, and it never weakens a hit.
It also stops resending the player's motion on every tick, which cut a knockback
still in flight. Default: false (vanilla behaviour)


### `combat.deterministicProtection`

`boolean`, default `false`

Take the average of the Protection roll instead of rolling it. Vanilla rolls the
protection points of the whole armour set afresh on every hit: a full Protection IV set
takes between 40 % and 80 % less damage from one hit to the next, 60 % on average, so
two identical fights can end differently for no reason a player can act on. With this
on every hit takes the average - 60 % less for that set - so the protection is the same
over any number of hits and no single hit is a lottery. Applies to players and mobs
alike, and to everything the roll covers: Protection, and Fire, Blast and Projectile
Protection and Feather Falling against their own damage. The armour points, Resistance,
and the shorter burning and weaker explosion knockback those enchantments give are
unchanged.
Default: false (vanilla behaviour)


### `combat.maxHitRewindTicks`

`integer`, default `0`

Compensate for attacker latency when validating attack reach. The target's
current position is checked first, exactly as vanilla does; only when that fails
is the target's recent position history also tested, going back at most this many
ticks and never further than the attacker's own ping. It can therefore only admit
hits vanilla would reject, never reject one vanilla accepts. This deliberately
loosens hit validation, so keep the window tight - 5 ticks covers 250ms of
latency. The ping is the keep-alive round trip, which a client can inflate by
answering late: this window is the most that buys. Only players are rewound.
0 disables it. Default: 0 (vanilla behaviour)


### `combat.attackReachSquared`

`decimal`, default `36.0`

Maximum SQUARED distance at which an attack packet on an entity is accepted.
36.0 = 6 blocks, the vanilla with-line-of-sight cap. This is the server-side
acceptance test only - it does not extend how far the client can aim.


### `combat.attackReachWithoutLosSquared`

`decimal`, default `36.0`

The cap used instead when the attacker has NO line of sight to the target.
Vanilla uses 9.0 (3 blocks); PandaSpigot's GH-244 hit-registration fix removed the
nerf because the single vanilla ray voids real hits, and the default here keeps
that: equal caps, in which case no line-of-sight ray is traced at all. Lower it
below attackReachSquared to re-enable the nerf - 9.0 for vanilla, or a softer
12.75 as some PvP forks ship - ideally together with threeRayLineOfSight so the
nerf only hits genuinely obstructed attacks.
Default: 36.0 (deviates from vanilla; PandaSpigot's GH-244 default)


### `combat.threeRayLineOfSight`

`boolean`, default `false`

When the no-line-of-sight nerf is active, test sight with three rays (head, 2/3
and 1/3 of the target's height, any clear ray passes) instead of vanilla's single
eye-to-eye ray, which a fence or slab edge clips while the target is plainly
visible. No effect while the reach caps are equal. Default: false


### `combat.sprintResetOnHit`

`boolean`, default `true`

Whether landing a hit while sprinting resets the sprint, as in vanilla. That
reset is what makes w-tapping a skill: sprint knockback has to be re-earned before
every hit. Setting this to false keeps the server's sprint through a hit, which
raises sustained knockback a lot against mobs. Against players it changes much
less: a 1.8 client ends its own sprint when it lands a hit on a player and tells
the server, so only hits handled before that arrives keep the bonus. Test it
before using it in production.
Default: true (vanilla behaviour)


### `combat.desyncFreeSprintReset`

`boolean`, default `false`

Changes HOW sprintResetOnHit resets the sprint. Vanilla's reset
(setSprinting(false)) also rewrites the sprint bit the client sees, which is what
causes the familiar sprint flicker and speed hiccup after every hit. With this on,
a hit disarms only the server-side sprint-hit bonus: the next hit gets no sprint
knockback until the attacker w-taps (the client's stop+start sprint re-arms it),
but the client's sprint state, particles and speed are never touched. W-tapping
stays a skill; the desync goes away. Kohi-lineage servers ship this behaviour.
Only meaningful while sprintResetOnHit is true. Default: false (vanilla behaviour)


### `combat.suppressSprintEchoes`

`boolean`, default `false`

Stop echoing a player's own sprint state back at them. The client resets its own
sprint on every landed knockback hit and reports the stop+start to the server, and
the server echoes both back as metadata and movement-speed attribute packets. At
ping above w-tap speed the echo of the stop lands after the client already
re-sprinted, flipping its sprint off for a moment - the half of the sprint flicker
that desyncFreeSprintReset alone does not remove (that option only stops the
server-originated reset; this one stops the reflection of the client's own).
With this on, self-directed sprint updates that merely confirm what the client
itself reported are dropped; anything else - a plugin forcing sprint state, a
cancelled toggle-sprint event, a real speed change from a potion - still goes
through. Other players always see the normal packets. Works with or without
desyncFreeSprintReset; combine both for the full fix.
Default: false (vanilla behaviour)


### `combat.projectilesHitIntersectingTargets`

`boolean`, default `false`

Make a thrown projectile (potion, snowball, egg, pearl - anything using the
projectile sweep) hit a target whose hitbox it is already inside. The swept-ray
test needs an entry point, so a projectile spawned or arriving inside the box has
none and passes straight through - the classic point-blank splash potion that
doesn't splash. When the boxes intersect the hit is synthesized instead.
Default: false (vanilla behaviour)


### `combat.projectilePassThroughBlocks`

`java.util.List<String>`, default `-`

Blocks that thrown projectiles pass through instead of landing on, keyed by Bukkit
material name.
A thrown projectile is traced against a block's shape box rather than its collision
box, so blocks you walk straight through still stop one: open fence gates, cobwebs,
tripwire and its hooks, torches, levers, buttons, redstone dust, signs and plants.
Arrows are traced the other way and already ignore all of them, which is why an
arrow flies through an open gate and an ender pearl does not.
Listing a block only takes effect where it has no collision box at that position, so
a closed fence gate still stops a pearl while an open one no longer does, and listing
a solid block such as STONE does nothing at all.
This covers every thrown projectile, not just pearls - adding WEB lets splash
potions, snowballs, eggs and bottles o' enchanting through it as well. Arrows and
fishing hooks are never affected.
Write it as a list, with the entries indented under the key - the parser rejects a
list written at the same indentation as its key:
    projectilePassThroughBlocks:
      - FENCE_GATE
      - WEB
A useful set on a PvP server is the six wooden fence gates plus WEB, TRIPWIRE and
TRIPWIRE_HOOK.
Empty by default (vanilla behaviour).


## `combat.splashPotions`

Splash potions thrown by players: self-pots that land at once, and lag
compensation for the thrower's ping. Both off by default (vanilla behaviour).

### `combat.splashPotions.instantSelfHit`

`boolean`, default `false`

Let a self-pot (a beneficial splash potion a player throws for themselves, see
selfHitMinPitch) hit that player on its first tick.
In vanilla a thrown potion ignores its own thrower for its first 5 ticks, so a
self-pot has to fall to the ground first: 2 ticks after the throw is handled, or
about 150 ms at zero ping, and a sprinting player has already run past the spot
and gets a weaker heal. With this on, the throw counts as a direct hit on the
thrower - full strength, in the tick the throw is handled, and the splash is
centred on the thrower's feet, where a vanilla self-pot lands, so players nearby
are splashed by distance as before. Default: false (vanilla behaviour)


### `combat.splashPotions.selfHitMinPitch`

`decimal`, default `0.0`

How far down (pitch, 90 = straight down, 0 = level) a player must be looking for a
throw to count as a self-pot. The pitch does not have to tell a self-pot from a
potion thrown at someone: a potion with a harmful effect (harming, poison,
slowness, weakness...) never is one, and a beneficial one is not when its
trajectory meets another player they can see before a block - a heal thrown at
a teammate. Both fly as in vanilla.
So a run-pot thrown ahead while sprinting splashes at once from the default.
Only used while instantSelfHit is on. Default: 0.0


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

Send a player splashed by a potion their new health at once. Otherwise it reaches
them with the entity updates at the end of the tick, and as the health packet only
on their next movement packet - a tick later. Only the players the splash affected
get the extra packet. Default: false (vanilla behaviour)


### `combat.sendHealthOnDamage`

`boolean`, default `false`

Send a player who takes damage - a hit, an arrow, a fall - their new health at once.
Otherwise it reaches them with the entity updates at the end of the tick, or as the
health packet on their next movement packet, whichever comes first: 0 to 50 ms after
the knockback and the hurt flash, which are sent the moment the hit is handled. The
absorption hearts of a golden apple are sent at once too when the hit took some. Only
the damaged player gets the extra packets. Default: false (vanilla behaviour)


### `combat.relayKnockbackMovementTicks`

`integer`, default `0`

For this many ticks after a player receives knockback, send each position they report
to the players who see them as soon as it is handled, instead of with the entity
updates at the end of the tick. The attacker's client does not simulate the knockback
of another player: it only shows the positions the server relays, so the recoil it
sees waits for the victim's client to move and then for the end of the server tick,
0 to 50 ms, 25 on average. This removes the second wait. The positions sent are the
ones the victim's client reported, nothing is predicted. Most useful together with
handlePacketsBetweenTicks, which handles those positions as they arrive. Around 20
(one second) covers the flight and the victim's reaction. 0 turns it off.
Default: 0 (vanilla behaviour)


### `combat.arrowKnockbackMultiplier`

`decimal`, default `1.0`

Multiplies the extra horizontal knockback the Punch enchantment adds to an arrow
hit. The knockback every arrow deals is not affected (knockback.projectiles.arrow
sets that). 1.0 is vanilla and 0 removes Punch's extra push. Applies to every
arrow, including those fired by skeletons and dispensers. Default: 1.0


### `combat.randomArrowTrajectory`

`boolean`, default `true`

This option controls whether or not to add a bit of randomness to an arrow's trajectory.
By default, this is true (vanilla behaviour)


### `combat.randomArrowDamage`

`boolean`, default `true`

This option controls whether or not there is a chance for arrow crits to deal extra damage.
By default, this is true (vanilla behaviour)


## `combat.armorDurability`

What each armor piece loses in durability when its wearer takes a hit. Vanilla
charges the hit's damage divided by four, at least one point, so a server-side damage
multiplier wears armor out proportionally faster.
lossMultiplier scales the WEAR, not the damage: 0.5 halves how fast armor wears out
and so undoes a 2x damage multiplier exactly, while 2.0 wears it out twice as fast.
Nobody takes more or less damage either way. The one-point floor stays.
maxPerHit caps what a piece can lose per hit, 0 = no cap; 1 is Paper-1.7's 'one
durability point per hit'. Unbreaking and PlayerItemDamageEvent still see the result.
Defaults: lossMultiplier 1.0, maxPerHit 0 (vanilla behaviour)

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
<= 0 means "use friction" for all three axes, which is the vanilla shape.
Default: -1.0 (inherit friction)


### `combat.knockback.horizontal`

`decimal`, default `0.4`

### `combat.knockback.vertical`

`decimal`, default `0.4`

### `combat.knockback.verticalLimit`

`decimal`, default `0.4000000059604645`

### `combat.knockback.verticalMin`

`decimal`, default `-10.0`

Lower clamp on the victim's vertical motion after knockback, the mirror of
verticalLimit. The default of -10.0 is below any reachable fall speed and so
never clamps (vanilla behaviour); raise it (e.g. -0.5) to soften how hard a
falling player gets spiked downward by a hit.


### `combat.knockback.extraHorizontal`

`decimal`, default `0.5`

### `combat.knockback.extraVertical`

`decimal`, default `0.1`

### `combat.knockback.wtapExtraHorizontal`

`decimal`, default `0.5`

Extra knockback applied by a sprint hit, tunable separately from the
Knockback-enchant extra above. A hit that is both sprinting and enchanted uses
this pair for the whole bonus (the sprint state decides which pair applies).
Defaults equal extraHorizontal/extraVertical, which is exactly vanilla.


### `combat.knockback.wtapExtraVertical`

`decimal`, default `0.1`

### `combat.knockback.pointBlankUsesLookDirection`

`boolean`, default `false`

When attacker and victim overlap (a point-blank hit), vanilla picks a random
knockback direction. When enabled, the victim is pushed the way the attacker is
facing instead, so close-quarters hits stay predictable: a hit from behind
always pushes forward. Default: false (vanilla behaviour)


### `combat.knockback.proportionalResistance`

`boolean`, default `false`

How a mob's knockback resistance (generic.knockbackResistance) acts. Vanilla rolls
the dice on every hit: at 0.5, one hit in two takes the full base knockback and the
other none, while the sprint/Knockback-enchant extra and an arrow's Punch ignore the
attribute entirely. When enabled, every hit on a target that is not a player takes
all three scaled by (1 - resistance), with no dice: 0.5 is always half the push, 1.0
never moves. Players are never affected, so PvP knockback stays exactly as configured.
Default: false (vanilla behaviour)


## `combat.knockback.projectiles`

Per-projectile knockback. Each projectile whose override flag is true uses its
own horizontal/vertical pair in place of the base values above for the knockback
of its hit; overrides left off change nothing. This tunes the base impulse only -
the Punch bonus on arrows is separate and scaled by arrowKnockbackMultiplier.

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
