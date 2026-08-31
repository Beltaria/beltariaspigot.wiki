# Global configuration

Settings that apply to the whole server. These sit at the root of `pandaspigot.yml`.

Per-world settings live in the [per-world reference](Configuration-Per-World).

*Generated from the server sources — do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

## Contents

- [Top level](#top-level) — 9 options
- [`asyncChunks`](#asyncchunks) — 5 options
- [`asyncEntityTracker`](#asyncentitytracker) — 4 options
- [`asyncPathfinding`](#asyncpathfinding) — 6 options
- [`books`](#books) — 3 options
- [`chunkPacketCache`](#chunkpacketcache) — 1 option
- [`combat`](#combat) — 6 options
- [`connection`](#connection) — 7 options
- [`movement`](#movement) — 4 options
- [`playerOcclusion`](#playerocclusion) — 1 option
- [`pregen`](#pregen) — 3 options
- [`watchdog`](#watchdog) — 3 options

## Top level

Options that sit directly at the root of the file.


### `trackPluginScoreboards`

`boolean` · default `false`

On servers with plugins that constantly churn through scoreboards, there is a risk of
degraded GC performance due to the number of scoreboards held on by weak references.
Most plugins don't even need the (vanilla) functionality that requires all plugin
scoreboards to be tracked by the server. Instead, only track scoreboards when an
objective is added with a non-dummy criteria.
Default: false (deviates from vanilla; PandaSpigot's default - true tracks every plugin
scoreboard as vanilla does)


### `betterSpawnProtection`

`boolean` · default `true`

Protect spawn from explosions, which vanilla spawn protection does not cover.
Default: true (deviates from vanilla; PandaSpigot's default)


### `optimizeSuffocationCheck`

`boolean` · default `false`

Run the suffocation check every tenth tick instead of every tick (a Paper backport).
An entity inside a block takes its first suffocation damage up to nine ticks later than
vanilla; the damage rate after that is unchanged.
Default: false (vanilla behaviour)


### `honourTicksPerAnimalSpawns`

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


### `logSyncChunkLoads`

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


### `tpsCatchup`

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


### `asyncPlayerFileWrites`

`boolean` · default `true`

Write player .dat files and statistics on a background thread. The snapshot is
still taken on the main thread - that is what keeps a save from racing the live
inventory - and only the gzip, the write and the rename move off it; a read that
arrives before the bytes land is served the pending snapshot, so nothing observes a
stale file. Shutdown waits for the queue to drain.
Turn it off to write inline on the main thread, as vanilla does, if you would rather
pay the tick time than have saves in flight - on a stalling disk that shows up as
'Player file IO did not drain within 60s' at shutdown.
Default: true (deviates from vanilla)


### `playerAutoSaveRate`

`integer` · default `-1`

Ticks between saves of the same player. Player auto-saving is incremental (the
Paper model): each tick, players whose last save is older than this are written a
few at a time, replacing the burst that saved everyone in one tick at the autosave
boundary. Any save (periodic, disconnect, shutdown) resets a player's clock, and
/save-all still saves everyone immediately. Server-wide, because player saving is
server-wide. -1 follows bukkit.yml's ticks-per.autosave. 0 disables periodic player
saving. Default: -1


### `maxPlayerAutoSavePerTick`

`integer` · default `-1`

Most players written in one tick by the incremental saver. -1 picks automatically:
20 when the resolved rate is 100 ticks or less, otherwise 10 (Paper's rule).
Default: -1


## `asyncChunks`

The asynchronous chunk system: loads every requested chunk off the main thread
and, when generation is enabled, shapes new terrain on one dedicated thread per
world. Population and everything that mutates the live world stay on the main
thread. With enabled=false the server uses the original synchronous pipeline,
byte for byte, and starts no new threads.


### `asyncChunks.enabled`

`boolean` · default `false`

Master switch. Applies to worlds using the standard region-file loader;
worlds with a custom chunk loader keep the synchronous pipeline regardless.


### `asyncChunks.loadThreads`

`integer` · default `-1`

Size of the shared chunk load thread pool. -1 = automatic
(half the CPU cores, at least 2, at most 6).


### `asyncChunks.generation`

`boolean` · default `true`

Shape new terrain on dedicated generation threads (per world).
When false - or for worlds using a plugin ChunkGenerator - generation still
runs on the main thread; loading stays asynchronous either way.


### `asyncChunks.generationThreads`

`integer` · default `1`

Generation threads per world. Each thread shapes chunks on its own copy of
the world's generator, producing byte-identical terrain regardless of the
count; only structure-start creation serializes between them. 1 preserves the
original single-thread behaviour; half the CPU cores is a good value for
/fillworld pre-generation runs. Clamped to 1..16. Worlds with a plugin
ChunkGenerator or FLAT/DEBUG generators effectively stay at 1 (their shape
passes serialize on the generation lock). Default: 1


### `asyncChunks.debugChecks`

`boolean` · default `false`

Enable internal thread-discipline assertions (main-thread checks on the
population path). Costs a little; for tracking down plugin or fork bugs.


## `asyncEntityTracker`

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


### `asyncEntityTracker.enabled`

`boolean` · default `false`

Master switch.


### `asyncEntityTracker.threads`

`integer` · default `-1`

Worker pool size. -1 = automatic (a quarter of the CPU cores, at least 1,
at most 4). Explicit values are clamped to 1..8.
Read once, when the pool is first built, and the pool is never resized: changing
this needs a restart. A reload that changes it is logged and otherwise ignored.


### `asyncEntityTracker.minEntitiesPerThread`

`integer` · default `100`

Only fan out when at least this many eligible entities exist per worker;
below that the synchronous path runs, the handoff not being worth it.


### `asyncEntityTracker.debugChecks`

`boolean` · default `false`

Enable internal thread-discipline checks (join-stall logging, flush-window
verification). Costs a little; for tracking down plugin or fork bugs.


## `asyncPathfinding`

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


### `asyncPathfinding.enabled`

`boolean` · default `false`

Master switch.


### `asyncPathfinding.threads`

`integer` · default `-1`

Worker pool size. -1 = automatic (a quarter of the CPU cores, at least 1, at
most 4). Explicit values are clamped to 1..8. 0 is legal and means the main thread
runs every search itself at apply time, which isolates the deferral from the
threading when comparing behaviour.


### `asyncPathfinding.maxWaitTicks`

`integer` · default `2`

How many ticks a mob may wait for its search before the main thread runs it
inline. Bounds how stale an applied path can be, and stops a saturated or wedged
pool from freezing mobs rather than merely slowing them.


### `asyncPathfinding.maxPendingSearches`

`integer` · default `512`

Maximum searches in flight at once. Above this, dispatch falls back to the
synchronous search, so a mob surge cannot grow the queue without bound.


### `asyncPathfinding.maxDisplacement`

`decimal` · default `4.0`

Discard a finished search if the mob has moved more than this many blocks
since it was dispatched - the path would start somewhere the mob no longer is.
Catches teleports, portals and knockback, not ordinary walking.


### `asyncPathfinding.debugChecks`

`boolean` · default `false`

Enable internal thread-discipline checks: assert the apply phase runs on the
main thread and trap tile-entity access from a worker. Costs a little; for
tracking down plugin or fork bugs.


## `books`

Written books: the NBT they carry has a long exploit history.


### `books.enabled`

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


### `books.maxPageSize`

`integer` · default `2560`

### `books.maxTotalSizeMultiplier`

`decimal` · default `0.98`

## `chunkPacketCache`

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
this re-adds is a few bytes against payloads of tens of kilobytes.
One trade to know about if you also run anti-xray: the bulk packet obfuscates on the
netty thread, while a single chunk packet obfuscates on the main thread as it is built.
The pass runs once per chunk here instead of once per viewer, but it runs on the tick
thread, so a join flood moves that work onto MSPT. Default: false


### `chunkPacketCache.enabled`

`boolean` · default `false`

Master switch.


## `combat`

Server-wide combat rules. Per-world PvP tuning lives under worlds.


### `combat.disableKnockbackEnchantment`

`boolean` · default `false`

Stop the Knockback enchantment being obtainable. It is no longer offered by enchanting
tables, and no longer appears in loot or villager trades, so it cannot be come by in
normal play.
The enchantment itself still works. An item that already carries it, or one handed out
by a command or a plugin, knocks back exactly as vanilla - so a Knockback sword remains
something you can deliberately give out. Anvils can still combine it onto an item.
Default: false (vanilla behaviour)


### `combat.disablePunchEnchantment`

`boolean` · default `false`

Stop the Punch enchantment being obtainable, the same way as knockback above: no
enchanting table offer, no loot, no villager trade. A Punch bow that already exists
still fires arrows with the extra knockback.
Default: false (vanilla behaviour)


### `combat.lagCompensation`

`boolean` · default `true`

Measure block breaking and eating/drinking against wall clock rather than against the
tick counter, so they still take the time the client expects when the server falls
behind. Turn it off to time both in server ticks, as vanilla does - worth knowing if
you run an anti-cheat that compares elapsed server ticks against expected dig time.
Default: true (deviates from vanilla; Paper applies this unconditionally)


### `combat.disableFishingRodPlayerCombat`

`boolean` · default `false`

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
A player the rod could not have hit anyway is not hooked either: creative and otherwise
invulnerable players, everyone in a world with pvp off, and team-mates with friendly
fire off. Since no damage event is fired, a plugin that vetoes one no longer keeps a
player un-hooked - use ProjectileCollideEvent for that.
Default: false (vanilla behaviour)


### `combat.ignoreUseItemRightAfterDrop`

`boolean` · default `false`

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
Default: false (vanilla behaviour)


### `combat.hideTrackedPlayerInfo`

`boolean` · default `false`

Stop sending other players information about someone that a vanilla client never
displays. The server broadcasts each player's exact health, the colour identifying
their active potion effects, and the full item stacks of their armour including
durability and enchantment levels, to everyone tracking them. Vanilla ignores all of
it; modified clients render it as health bars, effect lists and armour HUDs.
With this on, players other than the subject receive:
  - a flat 1 health while the subject is alive, so the field says only that they are.
    Zero passes through, because the client advances the death animation for as long
    as its copy of this field stays at or below zero.
  - zero absorption hearts. Nothing renders another player's absorption, while the
    real value falls by exactly the damage each hit did.
  - effect packets with the level replaced by nonsense. The swirl colour itself is
    sent unchanged - it is information vanilla draws, and rewriting it would change
    what players see - so which effects someone has stays readable; how strong they
    are does not.
  - armour and held items with the damage value zeroed, but only for items that use
    that field as durability. On everything else it is the variant - wool colour,
    potion type, skull type - and is left alone. Enchantment levels are flattened to
    one, which keeps the glint while hiding how good the gear is. Custom names and
    dyed leather colours are untouched, since clients do render those.
The subject always receives their own real values, so nothing changes for the player
the data is about.
This raises the cost of cheating, it does not end it: health can still be estimated
from hurt animations, sounds and knockback, and the attribute packet still carries the
modifiers that Speed, Slowness and Health Boost attach, so those three levels remain
readable. Note also that a scoreboard health
objective in belowName or the player list broadcasts health by design, through a
different packet this does not touch - check your plugins before relying on this.
Default: false (vanilla behaviour)


## `connection`

Logins, proxies and abusive packet traffic.


### `connection.proxyOnlineMode`

`boolean` · default `true`

Instructs the server how to handle player UUIDs and data when behind a proxy. Set to
match your proxy's online-mode setting.


### `connection.validateUsernames`

`boolean` · default `false`

Reject logins whose username is not a valid Minecraft name (letters, digits,
underscore, 1-16 chars). Protects offline/proxy servers from crafted usernames that
break scoreboards/teams or corrupt username-keyed files. Disable if you use Floodgate/
Geyser or another system that permits non-standard usernames.
Default: false (vanilla behaviour)


### `connection.keepAliveTimeoutSeconds`

`integer` · default `0`

Disconnect a player who has not answered a keep-alive packet within this many
seconds. Without it the only backstop is netty's 30s read timeout, so a dead
connection can linger as a ghost combat target. Keep this generous: 1.8 clients
behind proxies or ViaRewind can be slow to answer, and too low a value kicks
legitimate players. 0 disables the check (default, vanilla behaviour).


### `connection.logPlayerIpAddresses`

`boolean` · default `true`

Whether player IP addresses should be logged by the server. This does not impact
the ability of plugins to log the IP addresses of players.


### `connection.tabSpamIncrement`

`integer` · default `10`

### `connection.tabSpamLimit`

`integer` · default `500`

### `connection.packetLimiter`

`PacketLimiterConfig` · default `—`

Limits incoming packets from players. See Paper's documentation for more info:
https://docs.papermc.io/paper/reference/paper-global-configuration#packet-limiter
(note that "max-packet-rate" is renamed to "maxPacketRate")


## `movement`

Server-side validation of where a client claims to be.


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


## `playerOcclusion`

The worker pool behind the per-world antiXray section - both halves of it, the
player culling (antiXray.hidePlayersBehindWalls) and the block reveal
(antiXray.rayTraceReveal) run their sightline traces on these threads.
This section lives here, apart from the feature's own knobs, because ONE pool serves
every world: the per-world antiXray block decides where the features are on and how
they behave there, while a thread count has to have a single value for the whole server
- the same split asyncChunks, asyncPathfinding and asyncEntityTracker already use.
No world enabled = no threads started.


### `playerOcclusion.threads`

`integer` · default `1`

Worker threads for the ray tracing. 1 comfortably covers hundreds of visible
player pairs; raise it only if the engine's own log line reports it falling behind.
Clamped to 1..4. Read once at startup; changing it needs a restart.


## `pregen`

Pacing for the /fillworld pre-generator. The defaults reproduce the tuned
built-in behaviour; raise them together with asyncChunks.generationThreads on
hardware that has headroom. All values are read live, so they can be adjusted
between fills without a restart.


### `pregen.window`

`integer` · default `32`

Max chunk requests a fill keeps in flight. Enough to keep the generation
and loader threads fed; scaled up automatically when generationThreads > 1.
Default: 32


### `pregen.installBacklogLimit`

`integer` · default `8`

Stop submitting new chunks while this many finished chunks await their
main-thread install (backpressure - see the fillworld patch notes). Scaled up
automatically when generationThreads > 1. Default: 8


### `pregen.probeBudget`

`integer` · default `200`

Max on-disk existence probes per tick when skipping already-generated
chunks. A probe is a cached region-header read on the main thread.
Default: 200


## `watchdog`

Watchdog early warning, ahead of Spigot's kill timeout.


### `watchdog.earlyWarningSeconds`

`integer` · default `0`

Seconds the main thread may be unresponsive before the watchdog starts printing
thread dumps, without waiting for the full timeout that kills the server. A hang
usually ends in a dump taken at the moment of death, long after the cause; dumping
early and repeatedly shows what the thread was actually doing while it stalled.
Must be lower than Spigot's watchdog timeout-time to have any effect.
0 or less disables early warning. Default: 0


### `watchdog.earlyWarningIntervalSeconds`

`integer` · default `5`

How often, in seconds, to repeat the early-warning dump while the server remains
unresponsive. Default: 5


### `watchdog.dupeSentinelIntervalTicks`

`integer` · default `0`

Ticks between sweeps of the duplication sentinel, which walks loaded entities
and inventories read-only and warns about the states that precede an item dupe:
two live entities sharing a UUID, an entity registered in the wrong chunk slice,
one ItemStack object referenced from two slots, a stack with a non-positive count.
A finding names the offender; report it upstream. Runs on the main thread, so keep
the interval large (1200 = once a minute). 0 or less disables the sweep. Default: 0
