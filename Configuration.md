# Configuration reference

Every option in `pandaspigot.yml`, with its type, default and the same explanation the
server writes into the file it generates.

The file name is inherited from upstream PandaSpigot so existing configs and tooling keep
working. Options default to vanilla behaviour unless the description says otherwise.

**Generated from the server sources - do not edit this page by hand.** Edits are
overwritten on the next publish; change the `@Comment` on the field instead.

- [Global options](#global-options) — 47
- [Per-world options](#per-world-options) — 99

## Global options

These sit at the root of `pandaspigot.yml`.

#### `trackPluginScoreboards`

`boolean` · default `false`

On servers with plugins that constantly churn through scoreboards, there is a risk of
degraded GC performance due to the number of scoreboards held on by weak references.
Most plugins don't even need the (vanilla) functionality that requires all plugin
scoreboards to be tracked by the server. Instead, only track scoreboards when an
objective is added with a non-dummy criteria.


#### `betterSpawnProtection`

`boolean` · default `true`

Protect spawn from explosions


#### `optimizeSuffocationCheck`

`boolean` · default `true`

Whether to enable the optimize suffocation check.


#### `honourTicksPerAnimalSpawns`

`boolean` · default `false`

Make bukkit.yml's ticks-per.animal-spawns actually control how often land
animals get a spawn pass.
In vanilla the setting alone cannot do it. The spawner gates each creature type
on three flags, and land animals are the only type that also requires a fourth,
hardcoded one: world time % 400. Both derive from the same clock, so any
animal-spawns value that divides 400 lands on exactly one pass per 400 ticks -
setting it to 1, 20 or 400 all behave identically. The setting can only ever make
animals rarer than every 400 ticks, never more frequent, which is why a server
that looks empty of animals stays that way no matter what is configured.
Monsters are unaffected either way: they do not carry that extra flag, which is
why they spawn correctly while animals do not. Bats and squid are likewise
unaffected - they already honour animal-spawns fully.
With this enabled, the hardcoded 400 is replaced by the configured interval, so
the setting means what it says. Leaving animal-spawns at its default of 400 then
reproduces vanilla exactly; lowering it is what repopulates a world whose chunks
were generated without animals, which is the usual case with a custom world
generator, since those skip the generation-time animal pass vanilla relies on.
The per-world mob cap still applies, so a low value fills the population faster
and then does nothing rather than overfilling. It does cost a spawn pass per
interval, so do not set animal-spawns to 1 and walk away without watching the
tick time.
Default: false (vanilla behaviour)


#### `logSyncChunkLoads`

`boolean` · default `false`

Log a stack trace whenever a chunk is loaded or generated synchronously on the
main thread while the server is running, rate-limited to one per second.
Synchronous loads stall the tick on region-file I/O (or worse, world
generation), so this is the diagnostic to run before and after enabling the
async chunk system: before, it shows what would benefit; after, anything it
still prints is a code path the async system is not covering.
The -Dbeltaria.debug-sync-loads=true startup flag enables the same detector
without a config edit, for one-off runs on live servers.
Default: false


#### `tpsCatchup`

`boolean` · default `true`

After a stall, run ticks back to back until the lost wall-clock time is made up.
The tick loop paces itself by when the next tick is DUE, so falling behind simply
means it stops sleeping: a one-second pause - a long GC, a stop-the-world plugin,
a disk stall - is followed by twenty ticks executed as fast as the thread can run
them. Every one of those is a full entity tick and a full tracking pass, so the
burst lands on the network threads all at once, and mobs and players visibly move
in fast-forward while it drains.
Turning this off drops the backlog instead: the tick that was late still runs
immediately, the make-up ticks never happen, and normal pacing resumes. It adds no
delay of its own - a server whose ticks genuinely take longer than 50ms is not
slowed further, it simply stops accumulating a debt it would later pay in one
lump. The cost is that in-game time falls behind wall-clock time by whatever was
lost, so day/night, growth and scheduled tasks drift by that much. On a PvP server
that is a good trade; on one where timing accuracy matters, it is not.
Default: true (the existing behaviour)


### `asyncChunks`

The asynchronous chunk system: loads every requested chunk off the main thread
and, when generation is enabled, shapes new terrain on one dedicated thread per
world. Population and everything that mutates the live world stay on the main
thread. With enabled=false the server uses the original synchronous pipeline,
byte for byte, and starts no new threads.

A section; its options are listed below.

#### `asyncChunks.enabled`

`boolean` · default `false`

Master switch. Applies to worlds using the standard region-file loader;
worlds with a custom chunk loader keep the synchronous pipeline regardless.


#### `asyncChunks.loadThreads`

`integer` · default `-1`

Size of the shared chunk load thread pool. -1 = automatic
(half the CPU cores, at least 2, at most 6).


#### `asyncChunks.generation`

`boolean` · default `true`

Shape new terrain on dedicated generation threads (per world).
When false - or for worlds using a plugin ChunkGenerator - generation still
runs on the main thread; loading stays asynchronous either way.


#### `asyncChunks.generationThreads`

`integer` · default `1`

Generation threads per world. Each thread shapes chunks on its own copy of
the world's generator, producing byte-identical terrain regardless of the
count; only structure-start creation serializes between them. 1 preserves the
original single-thread behaviour; half the CPU cores is a good value for
/fillworld pre-generation runs. Clamped to 1..16. Worlds with a plugin
ChunkGenerator or FLAT/DEBUG generators effectively stay at 1 (their shape
passes serialize on the generation lock). Default: 1


#### `asyncChunks.debugChecks`

`boolean` · default `false`

Enable internal thread-discipline assertions (main-thread checks on the
population path). Costs a little; for tracking down plugin or fork bugs.


### `pregen`

Pacing for the /fillworld pre-generator. The defaults reproduce the tuned
built-in behaviour; raise them together with asyncChunks.generationThreads on
hardware that has headroom. All values are read live, so they can be adjusted
between fills without a restart.

A section; its options are listed below.

#### `pregen.window`

`integer` · default `32`

Max chunk requests a fill keeps in flight. Enough to keep the generation
and loader threads fed; scaled up automatically when generationThreads > 1.
Default: 32


#### `pregen.installBacklogLimit`

`integer` · default `8`

Stop submitting new chunks while this many finished chunks await their
main-thread install (backpressure - see the fillworld patch notes). Scaled up
automatically when generationThreads > 1. Default: 8


#### `pregen.probeBudget`

`integer` · default `200`

Max on-disk existence probes per tick when skipping already-generated
chunks. A probe is a cached region-header read on the main thread.
Default: 200


### `asyncEntityTracker`

The multithreaded entity tracker: movement, velocity, metadata and attribute
deltas for tracked entities are computed and their packets constructed on a worker
pool, from per-entity snapshots taken on the main thread - workers read no live
entity state at all. While they run, the main thread processes the player-tracking
entries (the expensive ones) in parallel instead of waiting, then joins and flushes
the workers' per-connection packet buffers; every side effect - packet sends, Bukkit
velocity events, item-frame map updates, view-range enter/leave - stays on the main
thread. Entities tracked by plugin-modified tracker entries, and players, always use
the original path. With enabled=false the server runs the original synchronous
tracker, byte for byte, and starts no new threads. Read once at world creation;
changing it needs a restart.

A section; its options are listed below.

#### `asyncEntityTracker.enabled`

`boolean` · default `false`

Master switch.


#### `asyncEntityTracker.threads`

`integer` · default `-1`

Worker pool size. -1 = automatic (a quarter of the CPU cores, at least 1,
at most 4). Explicit values are clamped to 1..8.
Read once, when the pool is first built, and the pool is never resized: changing
this needs a restart. A reload that changes it is logged and otherwise ignored.


#### `asyncEntityTracker.minEntitiesPerThread`

`integer` · default `100`

Only fan out when at least this many eligible entities exist per worker;
below that the synchronous path runs, the handoff not being worth it.


#### `asyncEntityTracker.debugChecks`

`boolean` · default `false`

Enable internal thread-discipline checks (join-stall logging, flush-window
verification). Costs a little; for tracking down plugin or fork bugs.


### `asyncPathfinding`

Asynchronous pathfinding: the A* searches movement goals ask for are handed to a
worker pool and applied on the main thread a tick or two later, instead of stalling
the tick that asked for them.
A worker never touches an Entity or the World. Every live value a search reads is
captured on the main thread when the goal asks - position, size, whether the mob is
in water or lava, its fall tolerance, the resolved destination, and the navigator's
own door/water flags - and each worker owns a private scratch pathfinder, so no two
searches share state and none of them read anything the main thread is writing except
raw block ids, where a stale read costs at most a path one tick out of date.
Searches whose answer a goal consumes immediately as a yes/no - can I even start? -
always run synchronously, as does any navigator that is not one of the three vanilla
classes, so plugin navigators are untouched. If the pool is saturated or wedged the
main thread runs the search itself rather than letting mobs freeze. See also
mobAi.keepMeleeAttackGoalActive, which decides how often that path is taken.
With enabled=false the server runs the original synchronous search, byte for byte,
and starts no new threads. Read once at world creation; changing it needs a restart.

A section; its options are listed below.

#### `asyncPathfinding.enabled`

`boolean` · default `false`

Master switch.


#### `asyncPathfinding.threads`

`integer` · default `-1`

Worker pool size. -1 = automatic (a quarter of the CPU cores, at least 1, at
most 4). Explicit values are clamped to 1..8. 0 is legal and means the main thread
runs every search itself at apply time, which isolates the deferral from the
threading when comparing behaviour.


#### `asyncPathfinding.maxWaitTicks`

`integer` · default `2`

How many ticks a mob may wait for its search before the main thread runs it
inline. Bounds how stale an applied path can be, and stops a saturated or wedged
pool from freezing mobs rather than merely slowing them.


#### `asyncPathfinding.maxPendingSearches`

`integer` · default `512`

Maximum searches in flight at once. Above this, dispatch falls back to the
synchronous search, so a mob surge cannot grow the queue without bound.


#### `asyncPathfinding.maxDisplacement`

`decimal` · default `4.0`

Discard a finished search if the mob has moved more than this many blocks
since it was dispatched - the path would start somewhere the mob no longer is.
Catches teleports, portals and knockback, not ordinary walking.


#### `asyncPathfinding.debugChecks`

`boolean` · default `false`

Enable internal thread-discipline checks: assert the apply phase runs on the
main thread and trap tile-entity access from a worker. Costs a little; for
tracking down plugin or fork bugs.


### `playerOcclusion`

The worker pool behind the per-world antiXray section - both halves of it, the
player culling (antiXray.hidePlayersBehindWalls) and the block reveal
(antiXray.rayTraceReveal) run their sightline traces on these threads.
This section lives here, apart from the feature's own knobs, because ONE pool serves
every world: the per-world antiXray block decides where the features are on and how
they behave there, while a thread count has to have a single value for the whole server
- the same split asyncChunks, asyncPathfinding and asyncEntityTracker already use.
No world enabled = no threads started.

A section; its options are listed below.

#### `playerOcclusion.threads`

`integer` · default `1`

Worker threads for the ray tracing. 1 comfortably covers hundreds of visible
player pairs; raise it only if the engine's own log line reports it falling behind.
Clamped to 1..4. Read once at startup; changing it needs a restart.


### `chunkPacketCache`

Serialize, obfuscate and compress each chunk packet ONCE and share the finished
bytes across every player who needs that chunk, instead of redoing all three per
receiving player.
Compression is where the netty threads actually spend their time, and stock 1.8
deflates the same spawn chunks once per joining player. With this on, a join flood or
a respawn arena costs one compression per chunk per invalidation instead of one per
viewer. Cached frames are dropped the moment a block in the chunk changes and expire
on their own after five seconds regardless, which also bounds how stale neighbouring
light can be.
Connections whose pipeline is not the stock server's - ViaVersion or ProtocolLib
installed on the BACKEND, for example - automatically fall back to the ordinary path,
per connection, so nothing breaks; they just do not benefit. Behind a proxy that
carries ViaVersion itself, every backend connection is eligible.
While enabled, chunks are sent as single packets rather than spigot's bulk packet
(a shared frame cannot be spliced into per-player bulks); the per-packet overhead
this re-adds is a few bytes against payloads of tens of kilobytes. Default: false

A section; its options are listed below.

#### `chunkPacketCache.enabled`

`boolean` · default `false`

Master switch.


### `books`

Written books: the NBT they carry has a long exploit history.

A section; its options are listed below.

#### `books.enabled`

`boolean` · default `true`

Whether books can be written. Books carry arbitrary player-authored NBT that the
server stores and hands back out, which has made them the vehicle for a long line of
dupe and crash exploits, so a server that expects to be an early target may prefer to
turn writing off before the next one is found rather than after.
This covers writing and signing only - the MC|BEdit and MC|BSign payloads. Existing
books still stack, trade, drop and read exactly as before, and book and quill can still
be crafted; the pages simply never change. A blocked edit is dropped silently, the way
the client already handles an edit the server declines.
Can be overridden per player with the permission beltariaspigot.usebooks, which
operators hold by default.
Default: true (vanilla behaviour)


#### `books.maxPageSize`

`integer` · default `2560`

#### `books.maxTotalSizeMultiplier`

`decimal` · default `0.98d`

### `watchdog`

Watchdog early warning, ahead of Spigot's kill timeout.

A section; its options are listed below.

#### `watchdog.earlyWarningSeconds`

`integer` · default `0`

Seconds the main thread may be unresponsive before the watchdog starts printing
thread dumps, without waiting for the full timeout that kills the server. A hang
usually ends in a dump taken at the moment of death, long after the cause; dumping
early and repeatedly shows what the thread was actually doing while it stalled.
Must be lower than Spigot's watchdog timeout-time to have any effect.
0 or less disables early warning. Default: 0


#### `watchdog.earlyWarningIntervalSeconds`

`integer` · default `5`

How often, in seconds, to repeat the early-warning dump while the server remains
unresponsive. Default: 5


### `movement`

Server-side validation of where a client claims to be.

A section; its options are listed below.

#### `movement.verticalDesyncTolerance`

`decimal` · default `0.75d`

How far, in blocks, a player's claimed height may differ from the height the server's
own collision resolution produced before the move counts as "moved wrongly". 1.8 ships
this test as "if (d12 > -0.5 || d12 < 0.5)", which is true for every number, so the
vertical part of the check has never actually run: a player below a floor can claim to
be standing above it and be believed. The horizontal components were always checked.
Kept above the 0.6 block step height by default, because a player walking up a slab can
resolve the step slightly differently from the server and rubber-banding stairs would be
worse than the exploit. Lower it to 0.5 for what vanilla appears to have intended.
0 or less restores 1.8 behaviour and disables the check.
Default: 0.75 (deviates from vanilla)


#### `movement.validateWhileStuck`

`boolean` · default `true`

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
Default: true (deviates from vanilla)


#### `movement.maxPacketsPerTick`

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


#### `movement.enderPearlSafeLanding`

`boolean` · default `true`

Refuse an ender pearl teleport that would leave the player inside a solid block.
1.8 teleports the thrower to the pearl's own position, and a pearl is a 0.25 cube while
a player is 0.6 x 1.8: a gap the pearl passes through often does not fit the player. The
server has no push-out for a player stuck in a block - instead the stuck state disables
the movement handler's wall check, after which the client is believed wherever it says
it is. That is how a pearl thrown at the underside of a claimed base puts the thrower
inside it. When the landing is blocked the pearl is still consumed and the player simply
does not move.
This also refuses pearls that 1.8 players legitimately throw to stick inside a wall.
Default: true (deviates from vanilla)


### `combat`

Server-wide combat rules. Per-world PvP tuning lives under worlds.

A section; its options are listed below.

#### `combat.disableKnockbackEnchantment`

`boolean` · default `true`

Stop the Knockback enchantment being obtainable. It is no longer offered by enchanting
tables, and no longer appears in loot or villager trades, so it cannot be come by in
normal play.
The enchantment itself still works. An item that already carries it, or one handed out
by a command or a plugin, knocks back exactly as vanilla - so a Knockback sword remains
something you can deliberately give out. Anvils can still combine it onto an item.
Default: true (deviates from vanilla)


#### `combat.disablePunchEnchantment`

`boolean` · default `true`

Stop the Punch enchantment being obtainable, the same way as knockback above: no
enchanting table offer, no loot, no villager trade. A Punch bow that already exists
still fires arrows with the extra knockback.
Default: true (deviates from vanilla)


#### `combat.disableFishingRodPlayerCombat`

`boolean` · default `true`

Stop a fishing rod working as a weapon against players. The bobber still hooks them,
still costs the rod its durability and still fires PlayerFishEvent, so rod mechanics and
the plugins built on them keep working - it simply no longer hits or drags anyone.
1.8 has the bobber deal 0 damage on contact, which sounds harmless and is not. A zero
damage hit still runs the whole damage path: knockback away from the bobber, the hurt
animation, invulnerability ticks that then swallow a real hit landing in the same window,
and an EntityDamageByEntityEvent that combat plugins read as PvP and tag on. Reeling in
adds a second pull, this time toward whoever cast it. Between them that is the rod as it
is used in 1.8 PvP.
Mobs are not affected either way - a rod still hits and reels those in as vanilla.
Default: true (deviates from vanilla)


#### `combat.ignoreUseItemRightAfterDrop`

`boolean` · default `true`

Ignore a use-item packet that raced a drop by the same player. The 1.8 client
decides "start eating/blocking" against its own inventory before the server has
acknowledged a drop, so pressing drop while beginning to eat or block sends a use for
a stack the server has already thrown away. Acting on that stale use is what produces
the stuck-eating and phantom-blocking desyncs.
Two things must both hold: the drop landed within a tick, and the held stack the client
declared in the use packet disagrees with the one the server actually holds. The second
test is what keeps this from swallowing legitimate actions - a player dropping items
while using something unrelated agrees with the server and is unaffected, including one
holding the drop key down, who on a bare time window could never right-click at all.
An ignored use is answered with the authoritative held slot, so the client aborts the
use it began locally instead of finishing an animation the server never started.
Default: true (deviates from vanilla)


#### `combat.hideTrackedPlayerInfo`

`boolean` · default `false`

Stop sending other players information about someone that a vanilla client never
displays. The server broadcasts each player's exact health, the colour identifying
their active potion effects, and the full item stacks of their armour including
durability and enchantment levels, to everyone tracking them. Vanilla ignores all of
it; modified clients render it as health bars, effect lists and armour HUDs.
With this on, players other than the subject receive:
  - the subject's maximum health in place of their current health. Max health is
    already broadcast in the attribute packet, so this reveals nothing new, and the
    death animation is driven by a separate status packet and still plays.
  - a fixed potion colour instead of the one mixed from their active effects. The
    colour is what draws the swirl particles, so the swirls still appear exactly as
    in vanilla; only which effects produced them becomes unreadable. A player with
    no effects still sends none, so they do not gain swirls.
  - armour and held items with the damage value zeroed, but only for items that use
    that field as durability. On everything else it is the variant - wool colour,
    potion type, skull type - and is left alone. Enchantment levels are flattened to
    one, which keeps the glint while hiding how good the gear is. Custom names and
    dyed leather colours are untouched, since clients do render those.
The subject always receives their own real values, so nothing changes for the player
the data is about.
This raises the cost of cheating, it does not end it: health can still be estimated
from hurt animations, sounds and knockback. Note also that a scoreboard health
objective in belowName or the player list broadcasts health by design, through a
different packet this does not touch - check your plugins before relying on this.
Default: false (vanilla behaviour)


### `connection`

Logins, proxies and abusive packet traffic.

A section; its options are listed below.

#### `connection.proxyOnlineMode`

`boolean` · default `true`

Instructs the server how to handle player UUIDs and data when behind a proxy. Set to
match your proxy's online-mode setting.


#### `connection.validateUsernames`

`boolean` · default `true`

Reject logins whose username is not a valid Minecraft name (letters, digits,
underscore, 1-16 chars). Protects offline/proxy servers from crafted usernames that
break scoreboards/teams or corrupt username-keyed files. Disable if you use Floodgate/
Geyser or another system that permits non-standard usernames.


#### `connection.keepAliveTimeoutSeconds`

`integer` · default `0`

Disconnect a player who has not answered a keep-alive packet within this many
seconds. Without it the only backstop is netty's 30s read timeout, so a dead
connection can linger as a ghost combat target. Keep this generous: 1.8 clients
behind proxies or ViaRewind can be slow to answer, and too low a value kicks
legitimate players. 0 disables the check (default, vanilla behaviour).


#### `connection.logPlayerIpAddresses`

`boolean` · default `true`

Whether player IP addresses should be logged by the server. This does not impact
the ability of plugins to log the IP addresses of players.


#### `connection.tabSpamIncrement`

`integer` · default `10`

#### `connection.tabSpamLimit`

`integer` · default `500`

#### `connection.packetLimiter`

`PacketLimiterConfig` · default `—`

Limits incoming packets from players. See Paper's documentation for more info:
https://docs.papermc.io/paper/reference/paper-global-configuration#packet-limiter
(note that "max-packet-rate" is renamed to "maxPacketRate")


## Per-world options

Per-world settings live under `worlds`. `worlds.default` supplies the fallback for every
world; a world name in its place overrides it for that world only — so
`worlds.default.chunks.delayChunkUnloads` sets it everywhere and
`worlds.world_nether.chunks.delayChunkUnloads` overrides the nether.

Paths below are shown relative to `worlds.<world>`.

#### `timeUpdateFrequency`

`integer` · default `100`

How many ticks in between sending time updates to players?
The vanilla option is 20 (every second), but PandaSpigot sets the default
to 100 (every 5 seconds). You would probably be fine setting this even
higher, unless you're constantly changing the time, or the server is lagging.


#### `smoothTeleportation`

`boolean` · default `false`

This option makes it so that when players are teleported to a location
with the same rotation they currently have, the server will send a special
packet indicating that the client should not update it's rotation at all.
For example, normally constantly teleporting a player to their own location
will make moving their head very difficult, especially for players with higher latency.
With this option enabled, they will be able to move their head just like normal.


#### `disablePlayerData`

`boolean` · default `false`

When enabled, this option disables reading and writing player data such as:
- Position
- Inventory
- Enderchest


#### `redstoneImplementation`

`RedstoneImplementation` · default `RedstoneImplementation.VANILLA`

Which redstone dust algorithm to use.
  VANILLA          - stock 1.8 behaviour (recursive re-scan of the wire network).
  EIGENCRAFT       - theosib's accelerator: walks the network breadth-first instead,
                     cutting power changes and block updates on large contraptions.
                     Matches vanilla results; EXPERIMENTAL here, so verify your
                     contraptions before relying on it in production.
  ALTERNATE_CURRENT- SpaceWalker's Alternate Current: rebuilds the wire network as a
                     graph and updates it in one pass. Fastest of the three, and like
                     EIGENCRAFT it changes wire update order, so also EXPERIMENTAL.
Default: VANILLA


#### `playerTrackingInterval`

`integer` · default `0`

How often, in ticks, a player's movement is re-sent to the clients tracking them.
Vanilla uses 2; 1 sends every tick, which visibly smooths opponents in PvP because
the client interpolates over a shorter gap - at the cost of roughly doubling player
position traffic. Players only: mobs, items and projectiles keep their own intervals.
Applies to tracking entries created after the change, so existing players pick it up
on rejoin or world change. 0 or less keeps vanilla. Default: 0 (vanilla behaviour)


#### `moveEventMode`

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


### `oreMultipliers`

Per-world multipliers on how many ore veins generate per chunk, applied at
decoration time on top of the world's generator settings. 0 disables an ore
entirely, 2.0 doubles it; 'all' composes with every entry (all: 0 turns this
world's ores off wholesale). Counts are scaled, not vein sizes or depth ranges,
so ore distribution keeps its vanilla shape. Only affects chunks generated
AFTER the change - existing chunks keep whatever they were decorated with.
Defaults of 1.0 are bit-identical to vanilla generation.

A section; its options are listed below.

#### `oreMultipliers.all`

`decimal` · default `1.0`

Master multiplier composed with every entry below.


#### `oreMultipliers.coal`

`decimal` · default `1.0`

#### `oreMultipliers.iron`

`decimal` · default `1.0`

#### `oreMultipliers.gold`

`decimal` · default `1.0`

#### `oreMultipliers.redstone`

`decimal` · default `1.0`

#### `oreMultipliers.diamond`

`decimal` · default `1.0`

#### `oreMultipliers.lapis`

`decimal` · default `1.0`

#### `oreMultipliers.emerald`

`decimal` · default `1.0`

Extreme-hills emerald singles.


#### `oreMultipliers.quartz`

`decimal` · default `1.0`

Nether quartz.


#### `oreMultipliers.stoneVariants`

`decimal` · default `1.0`

The stone-variant pockets placed by the same pass:
dirt, gravel, granite, diorite, andesite.


### `chunks`

Chunk loading, saving, ticking and lighting for this world.

A section; its options are listed below.

#### `chunks.disableSaving`

`boolean` · default `false`

When enabled, this option will disable saving world chunks.


#### `chunks.unloadDelay`

`integer` · default `0`

Delay unloading a queued chunk by this many ticks, so chunks players repeatedly
re-cross (near spawn, arenas, borders) are not thrashed load->save->unload->reload.
0 disables the delay (vanilla behaviour). A value like 200 (10s) is a reasonable
starting point; verify memory behaviour before raising it. Default: 0


#### `chunks.incrementalSavesPerTick`

`integer` · default `0`

Save at most this many dirty chunks each tick, continuously, instead of leaving
them all for the periodic auto-save. That both flattens the auto-save spike and
shrinks how much work is pending when the server dies, so a crash loses less. The
auto-save still runs and still saves whatever is left. A value like 4 is a sane
starting point. 0 disables it (vanilla behaviour). Default: 0


#### `chunks.tickDistance`

`integer` · default `-1`

How far from a player, in chunks, a chunk still receives random block ticks and
the weather work that runs beside them: crop, sapling, cactus and cane growth,
grass and mycelium spread, leaf decay, fire spread, vine growth, and lightning,
ice and snow.
Chunks beyond this are still generated, still kept loaded and still sent to the
client, so render distance is unchanged - they simply stop receiving those ticks.
That is what lets a world serve a large view-distance without paying the whole of
its tick cost: random ticking is per chunk section per tick, so it is the part
that scales worst with view distance. Setting this to 5 with view-distance 12 is
the useful shape: players see twelve chunks, the server random-ticks five.
It never exceeds view-distance, since there is nothing to tick beyond what is sent.
What this does NOT stop, because none of it is driven by the chunk tick list:
  - redstone of every kind. Scheduled ticks (repeaters, comparators, torches,
    pistons) and neighbour updates only require the chunk to be loaded, and a
    send-only chunk is loaded.
  - tile entities: furnaces, hoppers, droppers, brewing stands, mob spawners.
    These tick on a loaded check too.
  - entity ticking, which is Spigot's entity activation range, and mob spawning,
    which has its own radius.
So contraptions and hopper- or furnace-driven farms keep running out in the
send-only band; what stops there is growth and weather.
-1 follows view-distance. 0 is treated as 1, so the ground around a player always
ticks and a mistaken 0 cannot stop growth everywhere. Default: -1 (current
behaviour)


#### `chunks.useSpigotTickingSelection`

`boolean` · default `false`

When enabled, uses Spigot's alternative chunk ticking selection algorithm.
This algorithm limits the number of chunks processed each tick and randomly
selects chunks around players for ticking, improving performance at the cost
of deviating from vanilla chunk ticking behaviour (for example, plant growth
rates may differ).
When disabled, uses PandaSpigot's chunk ticking implementation based on
the vanilla 1.9 algorithm, which more closely matches vanilla 1.8/1.9
behaviour while still providing performance optimizations.
Default: false


#### `chunks.maxAsyncInstallsPerTick`

`integer` · default `3`

With the async chunk system on, at most this many finished chunks are installed
into this world per tick from the regular tick pump. Installing a chunk triggers
population - live cross-chunk block writes on the main thread - so a burst of
finished loads must not dump all of that into a single tick. Chunks the main
thread is actively waiting on bypass the budget. 0 = unlimited. Default: 3


#### `chunks.useStarlight`

`boolean` · default `false`

Use the Starlight lighting engine (Spottedleaf's rewrite, ported to 1.8.8 via
Canyon and PandaSpigot PR 429) instead of the vanilla light engine.

It is more CORRECT than vanilla: 1.8 leaves genuinely wrong light behind - which
is why it pokes random blocks every tick hoping to heal it - and it lights
worldgen lava that vanilla leaves permanently dark. Vanilla's random light
updates become unnecessary and are disabled while this is on.

With the async chunk system, freshly generated chunks are self-lit on the
generation thread (sky columns, emitters and the big flood fill); the main
thread only exchanges border light with the neighbours at install. The
remaining main-thread cost is per-block updates and population batches,
which the engine already batches per populated chunk. Already-generated
terrain is unaffected either way, since chunks keep the light saved with them.

This is also the recommended engine for /fillworld pre-generation runs.
Default: false


#### `chunks.maxTileEntityNbtBytes`

`integer` · default `0`

Skip sending a tile entity to clients when its NBT exceeds this many bytes.
Oversized tile entity data is a 'chunk ban': every client that loads the chunk is
kicked or crashed trying to read it. The block still exists and still works; only
the payload is withheld, and its position is logged so it can be cleaned up.
Only tile entities that send data on chunk load are affected - mob spawners,
signs, skulls, banners, command blocks, beacons and flower pots. Containers such
as chests and furnaces never send their contents this way, so they are unaffected.
Legitimate data here is a few KB at most; the realistic worst case is a command
block, whose command can reach ~32KB. 65536 therefore never fires on real content
while still catching abuse, which runs to hundreds of KB or more. Use 16384 for a
tighter limit if you do not rely on very long command blocks.
0 disables the check. Default: 0


### `entities`

Entity crowding, limits and cleanup. Mob BEHAVIOUR lives under mobAi.

A section; its options are listed below.

#### `entities.disableCollisions`

`boolean` · default `false`

When enabled, living entities no longer push each other (the per-tick collision
scan is skipped entirely). This is a large performance win on crowded worlds but
changes gameplay: mobs and players will overlap and entity cramming is disabled.
Default: false (vanilla behaviour)


### `entities.vehicles`

Boats and minecarts. They are the only entities in the game with a collision box of
their own, which puts them on a much more expensive tick path than any mob, and none
of the options above reach them.

A section; its options are listed below.

#### `entities.vehicles.disableCollisions`

`boolean` · default `false`

When enabled, boats and minecarts no longer push each other and the per-tick scan
that finds them to push is skipped entirely.
This is the vehicle counterpart of entities.disableCollisions, and is a separate
option because it is a bigger behavioural change than that one: vehicles that cannot
push each other can come to rest inside one another, and a queue of carts on a rail
will no longer shunt along. Turning it on is right for a PvP or minigame server where
vehicles are scenery; it is wrong for a survival server with a rail network.
Measured with 1500 minecarts in one place, this scan alone was 27% of the server
thread. Default: false (vanilla behaviour)


#### `entities.vehicles.maxCollisions`

`integer` · default `0`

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


#### `entities.vehicles.obeyActivationRange`

`boolean` · default `false`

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


#### `entities.maxCramming`

`integer` · default `0`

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


#### `entities.perChunkSaveLimit`

`java.util.Map<String,Integer>` · default `—`

Maximum number of entities of a given type saved to, and loaded from, a single
chunk - keyed by the vanilla save name (for example "Arrow: 100"). Chunks stuffed
with entities are a common lag machine and can stall the server when they load.
The limit is per type on purpose: a single combined cap would drop whatever came
last in iteration order, which can mean losing item frames, armor stands or
paintings from a build just because the chunk also held a pile of arrows.
Empty by default (no limits).


#### `entities.maxLifespanTicks`

`java.util.Map<String,Integer>` · default `—`

Maximum lifespan, in ticks, per entity type - keyed by the vanilla save name
(for example "Arrow: 1200" removes arrows after one minute). Entities older than
their limit are removed, bounding entity accumulation from stuck projectiles on
long-running servers. Players are never affected. Empty by default (no limits).


#### `entities.itemDespawnRateByType`

`java.util.Map<String,Integer>` · default `—`

Per-item despawn time in ticks, keyed by Bukkit material name (for example
"ARROW: 600" despawns dropped arrows after 30 seconds). Overrides Spigot's single
item-despawn-rate for the listed materials only; anything not listed keeps it.
Useful on PvP servers where arrows and blocks are the bulk of ground clutter but
dropped gear should stay long enough to be recovered. Empty by default.


#### `entities.removeUnloadedProjectiles`

`boolean` · default `false`

Remove projectiles (arrows, snowballs, eggs, thrown potions) that end up in an
unloaded chunk, instead of leaving them to force chunk loads. Mirrors the existing
removeUnloadedEnderPearls/FallingBlocks/TNTEntities options. Default: false


#### `entities.maxMapDecorations`

`integer` · default `0`

Maximum number of decorations (player/frame markers) a single map may hold.
Map icons are not always removed when the item frame holding them is destroyed,
so a map can accumulate them without bound until it is expensive to send.
0 disables the limit (vanilla behaviour). Default: 0


#### `entities.optimizeTntMovement`

`boolean` · default `false`

#### `entities.optimizeLiquidExplosions`

`boolean` · default `true`

#### `entities.optimizeArmorStandMovement`

`boolean` · default `false`

### `mobAi`

Mob AI: what mobs perceive, how often they think, and how far they plan.

A section; its options are listed below.

#### `mobAi.disable`

`boolean` · default `false`

When enabled, entity AI will be disabled.
This has the same effect as Spigot's "nerf-spawner-mobs" option, but applies to all entities.


#### `mobAi.senseRefreshTicks`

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


#### `mobAi.throttleAggressiveTicks`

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


#### `mobAi.reduceMeleeAttackSearches`

`boolean` · default `true`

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
Default: true (deviates from vanilla, but only in how often a search runs)


#### `mobAi.keepMeleeAttackGoalActive`

`boolean` · default `true`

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
Default: true (deviates from vanilla)


#### `mobAi.pathfindingMaxNodes`

`integer` · default `3000`

Cap how many nodes one path search may expand before it gives up and returns the
best route it found so far.
1.8's A* has no node budget and no time budget - the only cutoff is a cost limit of
twice the follow range, so a mob with a large follow range on open ground can expand
several thousand nodes for a single search, and a mob that cannot reach its target
expands every reachable node in range before conceding. The algorithm already has a
correct partial exit for that case (it returns the closest node it reached); this just
reaches it sooner, so the worst case is bounded instead of open-ended.
The default is high enough that ordinary searches finish long before hitting it and
return exactly what vanilla would - it clips only the pathological ones. Lower it if
you would rather mobs solve long detours in several steps as they advance. Any value
below 1 removes the cap entirely.
Default: 3000


#### `mobAi.pathfindingRange`

`decimal` · default `-1.0D`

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


### `mobAi.dab`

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

A section; its options are listed below.

#### `mobAi.dab.enabled`

`boolean` · default `false`

Master switch. Default: false (vanilla behaviour)


#### `mobAi.dab.startDistance`

`integer` · default `12`

Full-rate radius in blocks: mobs within it always select goals every tick.
Default: 12


#### `mobAi.dab.activationDistMod`

`integer` · default `8`

Right-shift applied to the squared distance to derive the interval; smaller
values throttle more aggressively. With the default 8, a mob 32 blocks out
re-decides every 4 ticks, 64 blocks out every 16. Default: 8


#### `mobAi.dab.maxTickFreq`

`integer` · default `20`

Interval ceiling in ticks - also what mobs outside every player's activation
scan use. Default: 20 (once a second)


#### `mobAi.dab.blacklistedTypes`

`java.util.List<String>` · default `—`

Entity types excluded from the throttle, by vanilla save name (for example
"Creeper", "Villager"). Resolved when an entity is created: editing this list
(or flipping enabled) applies to entities spawned after the reload, not to ones
already alive. Empty by default.


### `antiXray`

Hiding what a client cannot legitimately see - players behind walls, and the blocks
in spigot.yml's anti-xray hidden-blocks list - by ray-tracing actual sightlines off the
main thread. The worker pool is sized globally under playerOcclusion.

A section; its options are listed below.

### `antiXray.hidePlayersBehindWalls`

Stop sending players that a client provably cannot see, so ESP has nothing to draw.

A section; its options are listed below.

#### `antiXray.hidePlayersBehindWalls.enabled`

`boolean` · default `false`

The server ray-traces line of sight between every pair of nearby players, off
the main thread, and withholds a player from a client only once every sightline is
PROVEN blocked by full opaque blocks. A wallhack then has nothing to render: the
hidden player was never sent.
The engine only ever errs toward visible. Glass, stairs, slabs, fences and liquids
all count see-through, an unloaded section counts see-through, and a stale trace
keeps the player shown - because a false hide is a player you can legitimately see
who is not on your screen, which loses fights, while a false show merely lets ESP
glimpse someone who was nearly visible anyway.
What remains audible or visible regardless: effects of things a hidden player DOES
to the world - an opening door, a placed block - which the viewer sees change
anyway, and their tab-list entry: existence, not position.
Default: false (vanilla behaviour)


#### `antiXray.hidePlayersBehindWalls.muteHiddenPlayers`

`boolean` · default `true`

Also withhold the sounds a hidden player makes - hurt, bow, eating and the
other player-attributed sounds - from viewers they are hidden from. A sound packet
carries exact coordinates, so without this every hit a hidden player takes is a
free wallhack ping; footsteps already vanish with the movement packets either way.
Turn it off to keep the culling purely visual: players stay hidden from sight but
remain audible, as vanilla range rules would have them. Default: true


#### `antiXray.hidePlayersBehindWalls.onlyWhileSneaking`

`boolean` · default `true`

Only hide players who are currently sneaking.
Vanilla renders a non-sneaking player's name tag THROUGH walls - that is normal,
legitimate information, and every client shows it. Hiding a non-sneaking player
server-side therefore removes something a vanilla player is supposed to see, not
just something ESP sees. Sneaking is vanilla's own "hide me": the name tag
disappears behind walls, so culling a sneaking player changes nothing legitimate
at all - ESP loses the body, honest clients lose nothing.
true  - vanilla-faithful: sneak to be invisible to wallhacks, walk to keep your
        name tag. What players already expect from sneaking.
false - maximum anti-ESP: everyone behind a wall is hidden, and through-wall name
        tags stop working - a real gameplay change your players will notice.
A hidden player who stops sneaking is revealed immediately, not after a delay -
their name tag is information the viewer is entitled to. Default: true


#### `antiXray.hidePlayersBehindWalls.minDistance`

`decimal` · default `8.0`

Closer than this many blocks, a player is never hidden, wall or no wall.
Both halves of the trade collapse at close range. The anti-ESP value is smallest:
an enemy a few blocks away is expected, audible and about to be met anyway - and
since a hidden player sends no movement packets, hiding them also silences the
footstep sounds a vanilla client would render, which with onlyWhileSneaking off
removes legitimate information. The pop-in risk is largest: a peek across a near
corner sweeps the screen far faster than the same movement at distance, so the
expandBox pre-reveal has the least room to absorb it exactly where a mistake is
most visible.
0 culls at any range. Default: 8.0


#### `antiXray.hidePlayersBehindWalls.hideDelayTicks`

`integer` · default `20`

Ticks a sightline must stay blocked before the player is hidden. Revealing is
immediate - within a tick or two of a sightline opening - but hiding waits this
long, so someone flickering behind pillars never pops in and out, and the
information a wallhack gets is merely this many ticks stale. Lower is stricter
anti-ESP; raise it if corner fights ever feel off. Default: 20 (one second)


#### `antiXray.hidePlayersBehindWalls.expandBox`

`decimal` · default `0.75`

How far, in blocks, the target's hitbox is inflated before rays are aimed at
its corners. This is what turns pop-in into pre-reveal: a corner-peeking player
becomes visible while their model edge is still this far behind the wall, so by
the time any pixel of them should be on screen they already are. Larger is safer
for gameplay and weaker against ESP hugging corners. Default: 0.75


#### `antiXray.hidePlayersBehindWalls.maxTraceDistance`

`decimal` · default `0.0`

Beyond this many blocks, pairs are not traced and stay always visible.
0 covers the full tracked range, which is what you want - ESP at any tracked
distance is actionable. A positive value bounds the engine's work on very
crowded servers at the cost of long-range ESP working again past it. Default: 0


### `antiXray.rayTraceReveal`

Hide the hidden-blocks list COMPLETELY and ray-trace what each player can
genuinely see back in.

A section; its options are listed below.

#### `antiXray.rayTraceReveal.enabled`

`boolean` · default `false`

What Spigot's own anti-xray cannot do, and this adds: Spigot only obfuscates a
listed block when NO air touches it, so every ore in a cave wall, every chest in a
room and every spawner in a dungeon is sent to the client in the clear - cave xray
and chest ESP work fine against it. With this on, every block in spigot.yml's
anti-xray hidden-blocks list is stripped from chunk packets outright, exposed or
not, and the server ray-traces each player's actual sightlines off the main
thread, sending real blocks back one by one as they become genuinely visible.
A hidden tile entity's data is withheld along with its block, so a spawner's type
is not readable from the chunk either.
Requires spigot.yml anti-xray enabled; engine-mode 1 is the natural pairing (with
mode 2 the listed blocks are hidden like this while the rest keep mode 2's fake-ore
noise). Add 54 (chest) and 52 (mob spawner) to hidden-blocks to cover tiles.
What players notice: blocks appear as they come into view - with the corner
tolerance below it happens just before the block's edge is on screen, so in normal
play it is invisible. Two honest limits, shared with every implementation: a block
UPDATE next to an ore still reveals it to everyone watching the chunk (Spigot's own
dig-reveal behaviour), and a revealed block stays revealed until the chunk is
resent. Default: false


#### `antiXray.rayTraceReveal.maxTraceDistance`

`decimal` · default `48.0D`

How far, in blocks, sightlines are traced. Candidates beyond this stay hidden
until approached. Larger sees ravine walls sooner and traces more. Default: 48.0


#### `antiXray.rayTraceReveal.revealBudgetPerTick`

`integer` · default `40`

Most candidate blocks one player's trace round will test per tick. Keeps a
cave wall full of coal from monopolising the workers; blocks over the budget are
simply tested on the following ticks. Default: 40


### `combat`

Everything PvP: reach, timing, knockback, sprint and projectiles.

A section; its options are listed below.

#### `combat.invulnerabilityTicks`

`integer` · default `-1`

How many ticks a player stays invulnerable after taking a hit. Vanilla is 20 (half
a second) and it is what caps the hit rate of 1.8 combat: the counter also gates the
half-window in which a stronger hit still lands, so lowering it lets combos connect
faster and raises effective DPS, closer to 1.7 PvP. Players only - mobs keep vanilla
timing. Retune your knockback settings alongside it, since hits land more often.
-1 keeps whatever vanilla set. Default: -1 (vanilla behaviour)


#### `combat.maxHitRewindTicks`

`integer` · default `0`

Compensate for attacker latency when validating attack reach. The target's
current position is checked first, exactly as vanilla does; only when that fails
is the target's recent position history also tested, going back at most this many
ticks and never further than the attacker's own ping. It can therefore only admit
hits vanilla would reject, never reject one vanilla accepts. This deliberately
loosens hit validation, so keep the window tight - 5 ticks covers 250ms of
latency. Only players are rewound. 0 disables it. Default: 0 (vanilla behaviour)


#### `combat.attackReachSquared`

`decimal` · default `36.0`

Maximum SQUARED distance at which an attack packet on an entity is accepted.
36.0 = 6 blocks, the vanilla with-line-of-sight cap. This is the server-side
acceptance test only - it does not extend how far the client can aim.


#### `combat.attackReachWithoutLosSquared`

`decimal` · default `36.0`

The cap used instead when the attacker has NO line of sight to the target.
Vanilla uses 9.0 (3 blocks); PandaSpigot's GH-244 hit-registration fix removed the
nerf because the single vanilla ray voids real hits, and the default here keeps
that: equal caps, in which case no line-of-sight ray is traced at all. Lower it
below attackReachSquared to re-enable the nerf - 9.0 for vanilla, or a softer
12.75 as some PvP forks ship - ideally together with threeRayLineOfSight so the
nerf only hits genuinely obstructed attacks.


#### `combat.threeRayLineOfSight`

`boolean` · default `false`

When the no-line-of-sight nerf is active, test sight with three rays (head, 2/3
and 1/3 of the target's height, any clear ray passes) instead of vanilla's single
eye-to-eye ray, which a fence or slab edge clips while the target is plainly
visible. No effect while the reach caps are equal. Default: false


#### `combat.sprintResetOnHit`

`boolean` · default `true`

Whether landing a hit while sprinting resets the sprint, as in vanilla. That
reset is what makes w-tapping a skill: sprint knockback has to be re-earned before
every hit. Setting this to false lets players keep sprinting through their hits,
which raises sustained knockback a lot - test it before using it in production.
Default: true (vanilla behaviour)


#### `combat.desyncFreeSprintReset`

`boolean` · default `false`

Changes HOW sprintResetOnHit resets the sprint. Vanilla's reset
(setSprinting(false)) also rewrites the sprint bit the client sees, which is what
causes the familiar sprint flicker and speed hiccup after every hit. With this on,
a hit disarms only the server-side sprint-hit bonus: the next hit gets no sprint
knockback until the attacker w-taps (the client's stop+start sprint re-arms it),
but the client's sprint state, particles and speed are never touched. W-tapping
stays a skill; the desync goes away. Kohi-lineage servers ship this behaviour.
Only meaningful while sprintResetOnHit is true. Default: false (vanilla behaviour)


#### `combat.suppressSprintEchoes`

`boolean` · default `false`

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


#### `combat.flushKnockbackImmediately`

`boolean` · default `false`

Flush the victim's connection the moment their knockback velocity packet is
written, instead of leaving it for the end-of-tick consolidated flush. The packet
reaches the client up to a full tick's processing earlier, which is the honest
version of what PvP forks sell as "async knockback" - same latency win, no extra
threads. Only the victim's own connection is flushed early; every other viewer
keeps the batched flush. Costs one extra syscall per landed hit.
Default: false (batched, as before)


#### `combat.projectilesHitIntersectingTargets`

`boolean` · default `false`

Make a thrown projectile (potion, snowball, egg, pearl - anything using the
projectile sweep) hit a target whose hitbox it is already inside. The swept-ray
test needs an entry point, so a projectile spawned or arriving inside the box has
none and passes straight through - the classic point-blank splash potion that
doesn't splash. When the boxes intersect the hit is synthesized instead.
Default: false (vanilla behaviour)


#### `combat.projectilePassThroughBlocks`

`java.util.List<String>` · default `—`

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


#### `combat.arrowKnockbackMultiplier`

`decimal` · default `1.0`

Multiplies the horizontal knockback an arrow deals on hit, on top of whatever
Punch adds. 1.0 is vanilla and 0 removes arrow knockback entirely. Applies to
every arrow, including those fired by skeletons and dispensers. Default: 1.0


#### `combat.randomArrowTrajectory`

`boolean` · default `true`

This option controls whether or not to add a bit of randomness to an arrow's trajectory.
By default, this is true (vanilla behaviour)


#### `combat.randomArrowDamage`

`boolean` · default `true`

This option controls whether or not there is a chance for arrow crits to deal extra damage.
By default, this is true (vanilla behaviour)


### `combat.knockback`

These options control velocity players receive when damaged.

A section; its options are listed below.

#### `combat.knockback.friction`

`decimal` · default `2.0`

#### `combat.knockback.frictionVertical`

`decimal` · default `-1.0`

Friction divisor applied to the victim's vertical motion only. Any value
<= 0 means "use friction" for all three axes, which is the vanilla shape.
Default: -1.0 (inherit friction)


#### `combat.knockback.horizontal`

`decimal` · default `0.4`

#### `combat.knockback.vertical`

`decimal` · default `0.4`

#### `combat.knockback.verticalLimit`

`decimal` · default `0.4000000059604645`

#### `combat.knockback.verticalMin`

`decimal` · default `-10.0`

Lower clamp on the victim's vertical motion after knockback, the mirror of
verticalLimit. The default of -10.0 is below any reachable fall speed and so
never clamps (vanilla behaviour); raise it (e.g. -0.5) to soften how hard a
falling player gets spiked downward by a hit.


#### `combat.knockback.extraHorizontal`

`decimal` · default `0.5`

#### `combat.knockback.extraVertical`

`decimal` · default `0.1`

#### `combat.knockback.wtapExtraHorizontal`

`decimal` · default `0.5`

Extra knockback applied by a sprint hit, tunable separately from the
Knockback-enchant extra above. A hit that is both sprinting and enchanted uses
this pair for the whole bonus (the sprint state decides which pair applies).
Defaults equal extraHorizontal/extraVertical, which is exactly vanilla.


#### `combat.knockback.wtapExtraVertical`

`decimal` · default `0.1`

#### `combat.knockback.pointBlankUsesLookDirection`

`boolean` · default `false`

When attacker and victim overlap (a point-blank hit), vanilla picks a random
knockback direction. When enabled, the victim is pushed the way the attacker is
facing instead, so close-quarters hits stay predictable: a hit from behind
always pushes forward. Default: false (vanilla behaviour)


### `combat.knockback.projectiles`

Per-projectile knockback. Each projectile whose override flag is true uses its
own horizontal/vertical pair in place of the base values above for the knockback
of its hit; overrides left off change nothing. This tunes the base impulse only -
the Punch bonus on arrows is separate and scaled by arrowKnockbackMultiplier.

A section; its options are listed below.

### `combat.knockback.projectiles.rod`

A section; its options are listed below.

#### `combat.knockback.projectiles.rod.override`

`boolean` · default `false`

Use these values instead of the base horizontal/vertical for this projectile.


#### `combat.knockback.projectiles.rod.horizontal`

`decimal` · default `0.4`

#### `combat.knockback.projectiles.rod.vertical`

`decimal` · default `0.4`

### `combat.knockback.projectiles.arrow`

A section; its options are listed below.

#### `combat.knockback.projectiles.arrow.override`

`boolean` · default `false`

Use these values instead of the base horizontal/vertical for this projectile.


#### `combat.knockback.projectiles.arrow.horizontal`

`decimal` · default `0.4`

#### `combat.knockback.projectiles.arrow.vertical`

`decimal` · default `0.4`

### `combat.knockback.projectiles.snowball`

A section; its options are listed below.

#### `combat.knockback.projectiles.snowball.override`

`boolean` · default `false`

Use these values instead of the base horizontal/vertical for this projectile.


#### `combat.knockback.projectiles.snowball.horizontal`

`decimal` · default `0.4`

#### `combat.knockback.projectiles.snowball.vertical`

`decimal` · default `0.4`

### `combat.knockback.projectiles.egg`

A section; its options are listed below.

#### `combat.knockback.projectiles.egg.override`

`boolean` · default `false`

Use these values instead of the base horizontal/vertical for this projectile.


#### `combat.knockback.projectiles.egg.horizontal`

`decimal` · default `0.4`

#### `combat.knockback.projectiles.egg.vertical`

`decimal` · default `0.4`

### `combat.knockback.projectiles.pearl`

A section; its options are listed below.

#### `combat.knockback.projectiles.pearl.override`

`boolean` · default `false`

Use these values instead of the base horizontal/vertical for this projectile.


#### `combat.knockback.projectiles.pearl.horizontal`

`decimal` · default `0.4`

#### `combat.knockback.projectiles.pearl.vertical`

`decimal` · default `0.4`
