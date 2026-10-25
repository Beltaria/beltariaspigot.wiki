# Global configuration

Settings that apply to the whole server. These sit at the root of `pandaspigot.yml`.

Per-world settings live in the [per-world reference](Configuration-Per-World).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

## Contents

- [Top level](#top-level) - 12 options
- [`asyncChunks`](#asyncchunks) - 7 options
- [`asyncEntityTracker`](#asyncentitytracker) - 4 options
- [`asyncPathfinding`](#asyncpathfinding) - 6 options
- [`books`](#books) - 3 options
- [`chunkPacketCache`](#chunkpacketcache) - 2 options
- [`combat`](#combat) - 5 options
- [`dynamicLore`](#dynamiclore) - 1 option
- [`movedPlayerScan`](#movedplayerscan) - 2 options
- [`playerOcclusion`](#playerocclusion) - 1 option
- [`pregen`](#pregen) - 3 options
- [`randomTick`](#randomtick) - 2 options
- [`tickWorkers`](#tickworkers) - 1 option
- [`watchdog`](#watchdog) - 2 options

## Larger sections

- [`connection`](Configuration-Global-Connection) - 12 options
- [`movement`](Configuration-Global-Movement) - 12 options

## Top level

Options that sit directly at the root of the file.


### `trackPluginScoreboards`

`boolean`, default `false`

On servers with plugins that constantly churn through scoreboards, there is a risk of
degraded GC performance due to the number of scoreboards held on by weak references.
Most plugins don't even need the (vanilla) functionality that requires all plugin
scoreboards to be tracked by the server. Instead, only track scoreboards when an
objective is added with a non-dummy criteria.
Default: false (deviates from vanilla; PandaSpigot's default - true tracks every plugin
scoreboard as vanilla does)


### `betterSpawnProtection`

`boolean`, default `true`

Protect spawn from explosions, which vanilla spawn protection does not cover.
Default: true (deviates from vanilla; PandaSpigot's default)


### `optimizeSuffocationCheck`

`boolean`, default `false`

Run the suffocation check every tenth tick instead of every tick (a Paper backport).
A mob inside a block takes its first suffocation damage up to nine ticks later than
vanilla; the damage rate after that is unchanged. Players are always checked.
Default: false (vanilla behaviour)


### `honourTicksPerAnimalSpawns`

`boolean`, default `false`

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

`boolean`, default `false`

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

`boolean`, default `true`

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


### `handlePacketsBetweenTicks`

`boolean`, default `false`

Handle the packets players send as they arrive, instead of only at the start of the
next tick. The server runs received packets at the start of each tick and idles for the
rest of it, so every action - a hit, a block placed, a potion thrown - waits 0 to 50 ms,
25 on average, before anything happens. With this on, the idle time between ticks is
used to run them, on the main thread, in arrival order, never during a tick and never
past the moment the next tick is due. A tick therefore starts with exactly the packets
handled that it would have handled anyway, in the same order - only their effects go
out sooner. Modern Minecraft handles packets the same way.
The time spent handling them is charged to the tick they follow, so /mspt and the
tpsbar still report the main thread's whole load, and Timings lists it as 'Packets
between ticks'. spark's profiler still samples it; only spark's tick-duration
statistics, bounded by the tick start and end events, no longer include it.
Everything else posted to the main thread runs in the gap the same way - async chunk
callbacks, disconnects, a /beltariareload apply - and is counted under the same name.
A plugin that assumes packets are handled between ServerTickStartEvent and
ServerTickEndEvent sees them outside that bracket.
Default: false (vanilla behaviour)


### `asyncPlayerFileWrites`

`boolean`, default `true`

Write player .dat files and statistics on a background thread. The snapshot is
still taken on the main thread - that is what keeps a save from racing the live
inventory - and only the gzip, the write and the rename move off it; a read that
arrives before the bytes land is served the pending snapshot, so nothing observes a
stale file. Shutdown waits for the queue to drain.
Turn it off to write inline on the main thread, as vanilla does, if you would rather
pay the tick time than have saves in flight - on a stalling disk that shows up as
'Player file IO did not drain within 60s' at shutdown. Turning it off by reload takes
effect at the next start: until then saves keep going through the thread, in order.
Default: true (deviates from vanilla)


### `chunkCompressionLevel`

`integer`, default `1`

zlib level for chunks written to region files, 1 (fastest) to 9 (smallest); -1 is
vanilla's 6. Any level reads back everywhere: the format is the same, only the size and
the time differ. Measured on the production world (26,211 chunks): level 6 costs
1.32 ms a chunk for 95.8 MB, level 1 0.31 ms for 127.7 MB (+33 %), level 2 0.42 ms for
122.2 MB. Compression was 88 % of the File IO Thread's CPU at level 6. Takes effect
on reload. Default: 1 (deviates from vanilla)


### `playerAutoSaveRate`

`integer`, default `-1`

Ticks between saves of the same player. Player auto-saving is incremental (the
Paper model): each tick, players whose last save is older than this are written a
few at a time, replacing the burst that saved everyone in one tick at the autosave
boundary. Any save (periodic, disconnect, shutdown) resets a player's clock, and
/save-all still saves everyone immediately. Server-wide, because player saving is
server-wide. -1 follows bukkit.yml's ticks-per.autosave. 0 disables periodic player
saving. Default: -1


### `maxPlayerAutoSavePerTick`

`integer`, default `-1`

Most players written in one tick by the incremental saver. -1 picks automatically:
20 when the resolved rate is 100 ticks or less, otherwise 10 (Paper's rule).
Default: -1


### `lagCompensation`

`boolean`, default `true`

Measure block breaking and eating/drinking against wall clock rather than against the
tick counter, so they still take the time the client expects when the server falls
behind. Turn it off to time both in server ticks, as vanilla does - worth knowing if
you run an anti-cheat that compares elapsed server ticks against expected dig time.
Default: true (deviates from vanilla; Paper applies this unconditionally)


## `asyncChunks`

The asynchronous chunk system: loads every requested chunk off the main thread
and, when generation is enabled, shapes new terrain on one dedicated thread per
world. Population and everything that mutates the live world stay on the main
thread. With enabled=false the server uses the original synchronous pipeline,
byte for byte, and starts no new threads.


### `asyncChunks.enabled`

`boolean`, default `false`

Master switch. Applies to worlds using the standard region-file loader;
worlds with a custom chunk loader keep the synchronous pipeline regardless.


### `asyncChunks.loadThreads`

`integer`, default `-1`

Size of the shared chunk load thread pool. -1 = automatic
(half the CPU cores, at least 2, at most 6). Threads start on demand, so this is
a ceiling: the pool grows only while every loader is busy. Readers of one region
file run in parallel; beyond the disk's queue depth more loaders only wait.


### `asyncChunks.generation`

`boolean`, default `true`

Shape new terrain on dedicated generation threads (per world).
When false - or for worlds using a plugin ChunkGenerator - generation still
runs on the main thread; loading stays asynchronous either way.


### `asyncChunks.generationThreads`

`integer`, default `1`

Generation threads per world - the default for EVERY world, each of which builds
its own pool; a world's chunks.generationThreads under worlds.<name> overrides it.
Threads start on demand, so this is a ceiling: a world that generates nothing starts
none, and one that generates a little starts few. Each thread shapes chunks on its
own copy of the world's generator,
producing byte-identical terrain regardless of the count; only structure-start
creation serializes between them. 1 preserves the original single-thread
behaviour; half the CPU cores is a good value for /fillworld pre-generation runs.
Clamped to 1..16. Worlds with a plugin ChunkGenerator or FLAT/DEBUG generators
effectively stay at 1 (their shape passes serialize on the generation lock).
Default: 1


### `asyncChunks.decoration`

`boolean`, default `true`

Decorate new terrain off the main thread as well: trees, ores, lakes, dungeons,
structures, the animal spawn pass - everything vanilla runs on the main thread
once a chunk's neighbours exist. A freshly shaped chunk is held back from the
world while one 'Beltaria Chunk Decoration' thread per world decorates it and its
neighbours together, and is installed - with its Bukkit populators, events and
entity spawns - only once everything that writes into it has run. Like the main-
thread pass, decoration never generates a neighbour it reaches into: a write into a
chunk that does not exist is dropped in both (none were seen in 33,000 windows).
Where two windows' features overlap, which one lands last depends on the order the
chunks arrive, on main as off it. Requires asyncChunks.enabled, generation on a
generation thread and chunks.useStarlight for the world; worlds without them keep
decorating on the main thread. Chunks a plugin demands synchronously are decorated
on the main thread as before. Default: true


### `asyncChunks.preloadLoginChunk`

`boolean`, default `false`

Load a joining player's arrival chunk off the main thread before the join runs.
PlayerJoinEvent fires before the player is added to the world, when the chunk is
usually not loaded yet: a plugin reading the block under the player from that
event (CoreProtect does on every join) loaded it synchronously on the main thread.
With this on, the join waits (in the login state) until the chunk of the player's
saved position - or the world spawn for a new player - is loaded asynchronously.
A plugin moving the player elsewhere at PlayerSpawnLocationEvent is not predicted.
Default: false


### `asyncChunks.debugChecks`

`boolean`, default `false`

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

`boolean`, default `false`

Master switch.


### `asyncEntityTracker.threads`

`integer`, default `-1`

Worker pool size. -1 = automatic (a quarter of the CPU cores, at least 1,
at most 4). Explicit values are clamped to 1..8.
Read once, when the pool is first built, and the pool is never resized: changing
this needs a restart. A reload that changes it is logged and otherwise ignored.


### `asyncEntityTracker.minEntitiesPerThread`

`integer`, default `100`

Only fan out when at least this many eligible entities exist per worker;
below that the synchronous path runs, the handoff not being worth it.


### `asyncEntityTracker.debugChecks`

`boolean`, default `false`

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

`boolean`, default `false`

Master switch.


### `asyncPathfinding.threads`

`integer`, default `-1`

Worker pool size. -1 = automatic (a quarter of the CPU cores, at least 1, at
most 4). Explicit values are clamped to 1..8. 0 is legal and means the main thread
runs every search itself at apply time, which isolates the deferral from the
threading when comparing behaviour.


### `asyncPathfinding.maxWaitTicks`

`integer`, default `2`

How many ticks a mob may wait for its search before the main thread runs it
inline. Bounds how stale an applied path can be, and stops a saturated or wedged
pool from freezing mobs rather than merely slowing them.


### `asyncPathfinding.maxPendingSearches`

`integer`, default `512`

Maximum searches in flight at once. Above this, dispatch falls back to the
synchronous search, so a mob surge cannot grow the queue without bound.


### `asyncPathfinding.maxDisplacement`

`decimal`, default `4.0`

Discard a finished search if the mob has moved more than this many blocks
since it was dispatched - the path would start somewhere the mob no longer is.
Catches teleports, portals and knockback, not ordinary walking.


### `asyncPathfinding.debugChecks`

`boolean`, default `false`

Enable internal thread-discipline checks: assert the apply phase runs on the
main thread and trap tile-entity access from a worker. Costs a little; for
tracking down plugin or fork bugs.


## `books`

Written books: the NBT they carry has a long exploit history.


### `books.enabled`

`boolean`, default `true`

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

`integer`, default `2560`

### `books.maxTotalSizeMultiplier`

`decimal`, default `0.98`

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

`boolean`, default `false`

Master switch.


### `chunkPacketCache.maxMegabytes`

`integer`, default `128`

The most memory the cached chunk packets may hold, in megabytes. A frame (about
120 KB per chunk column) is kept for later viewers of the same chunk for up to 5
seconds; past this budget the least recently used are released early. Unbounded,
a login wave held every chunk sent in those seconds: gigabytes at 300 players.


## `combat`

Server-wide combat rules. Per-world PvP tuning lives under worlds.


### `combat.disableKnockbackEnchantment`

`boolean`, default `false`

Stop the Knockback enchantment being obtainable. It is no longer offered by enchanting
tables, and no longer appears in loot or villager trades, so it cannot be come by in
normal play.
The enchantment itself still works. An item that already carries it, or one handed out
by a command or a plugin, knocks back exactly as vanilla - so a Knockback sword remains
something you can deliberately give out. Anvils can still combine it onto an item.
Default: false (vanilla behaviour)


### `combat.disablePunchEnchantment`

`boolean`, default `false`

Stop the Punch enchantment being obtainable, the same way as knockback above: no
enchanting table offer, no loot, no villager trade. A Punch bow that already exists
still fires arrows with the extra knockback.
Default: false (vanilla behaviour)


### `combat.disableFishingRodPlayerCombat`

`boolean`, default `false`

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
invulnerable players, a player just respawned or dead, one still inside the hurt window
of the last hit, everyone in a world with pvp off, and team-mates with friendly fire
off. Since no damage event is fired, a plugin that vetoes one no longer keeps a
player un-hooked - use ProjectileCollideEvent for that.
Default: false (vanilla behaviour)


### `combat.ignoreUseItemRightAfterDrop`

`boolean`, default `false`

Ignore a use-item packet that raced a drop by the same player. The 1.8 client
decides "start eating/blocking" against its own inventory before the server has
acknowledged a drop, so pressing drop while beginning to eat or block sends a use for
a stack the server has already thrown away. Acting on that stale use is what produces
the stuck-eating and phantom-blocking desyncs.
Two things must both hold: a drop (Q or Ctrl+Q) landed within a tick, and the item the
client declared in the use packet is not the one the server holds - the whole stack
is gone, or it is a different item. The count is not compared: the client only takes a
dropped item off its stack when the server says so, so eating the rest of a stack right
after dropping one works as usual. The second test is what keeps this from swallowing
legitimate actions - including a player holding the drop key down, who on a bare time
window could never right-click at all. Plugins never see an ignored use.
An ignored use is answered with the authoritative held slot, so the client aborts the
use it began locally instead of finishing an animation the server never started.
Default: false (vanilla behaviour)


### `combat.hideTrackedPlayerInfo`

`boolean`, default `false`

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
  - effect packets with the level replaced by nonsense and the remaining time by the
    maximum (the real one tells level I from II). The swirl colour itself is
    sent unchanged - it is information vanilla draws, and rewriting it would change
    what players see - so which effects someone has stays readable; how strong they
    are does not.
  - armour and held items with the damage value zeroed, but only for items that use
    that field as durability. On everything else it is the variant - wool colour,
    potion type, skull type - and is left alone. Enchantment levels are flattened to
    one, which keeps the glint while hiding how good the gear is. Custom names and
    dyed leather colours are untouched, since clients do render those. Wear alone
    sends no packet, so the number of hits someone's armour took is not counted out.
The subject always receives their own real values, so nothing changes for the player
the data is about.
This raises the cost of cheating, it does not end it: health can still be estimated
from hurt animations, sounds and knockback, and the attribute packet still carries the
modifiers that Speed, Slowness and Health Boost attach, so those three levels remain
readable. Note also that a scoreboard health
objective in belowName or the player list broadcasts health by design, through a
different packet this does not touch - check your plugins before relying on this.
Default: false (vanilla behaviour)


## `dynamicLore`

The lore plugins draw on items as they are sent to players (dynamic lore sections).


### `dynamicLore.order`

`java.util.List<String>`, default `-`

Top to bottom: plugin names (as /plugins shows them, any case) whose lore sections go
there, and "item" for the item's own stored lore. A plugin not listed comes after the
listed ones; the stored lore comes first if "item" is not listed. Example:
[BeltariaGear, item, Runes]. Read for every item sent: a /beltariareload applies it to
the next items.
Default: [item] (the stored lore, then every section in plugin load order)


## `movedPlayerScan`

The candidate scan of the entity tracker's moved-player pass, on the tickWorkers
pool. For every player that moved far enough to rescan, the tracker walks every chunk
within tracking range looking for entities to start showing them - nearly all reading,
~3 ms/tick of the main thread at 600 spread-out players, for ~0.1 ms of actual adds.
With this on, the walk runs on the workers while the main thread does the tracker's
entry loop, and only the adds run on main, each re-checked there.


### `movedPlayerScan.enabled`

`boolean`, default `false`

Master switch. Read every tick, so /breload flips it live.


### `movedPlayerScan.minPlayers`

`integer`, default `4`

Fan out only when at least this many players will rescan this tick, one worker
range per that many players (never more ranges than the pool has threads); below
it the synchronous walk runs. Default: 4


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

`integer`, default `1`

Worker threads for the ray tracing. 1 comfortably covers hundreds of visible
player pairs; raise it only if the engine's own log line reports it falling behind.
Clamped to 1..4. Read once at startup; changing it needs a restart.


## `pregen`

Pacing for the /fillworld pre-generator. The defaults reproduce the tuned
built-in behaviour; raise them together with asyncChunks.generationThreads on
hardware that has headroom. All values are read live, so they can be adjusted
between fills without a restart.


### `pregen.window`

`integer`, default `32`

Max chunk requests a fill keeps in flight. Enough to keep the generation
and loader threads fed; scaled up automatically when generationThreads > 1.
Default: 32


### `pregen.installBacklogLimit`

`integer`, default `8`

Stop submitting new chunks while this many finished chunks await their
main-thread install (backpressure - see the fillworld patch notes). Scaled up
automatically when generationThreads > 1. Default: 8


### `pregen.probeBudget`

`integer`, default `200`

Max on-disk existence probes per tick when skipping already-generated
chunks. A probe is a cached region-header read on the main thread.
Default: 200


## `randomTick`

The random block tick pass, gathered on the tickWorkers pool. Per tick the server
walks every chunk in tick range of a player and rolls randomTickSpeed positions per
non-empty section; nearly all of that is READING (the player-range test, the rolls,
the section reads - ~13 ms/tick of the main thread at 600 spread-out players) against
~1 ms for the block effects. With this on, the reading runs on the workers while the
main thread ticks entities and runs the tracker, and only the effects run on main, at
the end of the world's tick, each against a fresh re-read of its block. Rates are
vanilla's; the order is not: rolled blocks tick after entities, so their block changes
reach clients one tick (50 ms) later, and a block that became ticking earlier in the
same pass is not ticked in it.


### `randomTick.enabled`

`boolean`, default `false`

Master switch. Read every tick, so /breload flips it live.


### `randomTick.minChunksPerThread`

`integer`, default `512`

The pass only goes to the workers when the last tick selected at least this many
chunks per worker it would use (one range per this many, never wider than the pool);
below that the synchronous pass runs, unchanged, and the log says so once. Default: 512


## `tickWorkers`

The worker pool behind the tick's worker passes (randomTick below). Each of those
passes reads a lot and applies a little: the reading runs on this pool while the main
thread goes on with the rest of the tick, and the result is applied on main when it is
joined. The passes share this one width and may overlap each other on it.


### `tickWorkers.threads`

`integer`, default `-1`

Pool size. -1 = automatic (a quarter of the CPU cores, at least 1, at most 4).
Explicit values are clamped to 1..8. Read once: the pool is built on first use and
never resized, so a change needs a restart (/breload reports it).


## `watchdog`

Watchdog early warning, ahead of Spigot's kill timeout.


### `watchdog.earlyWarningSeconds`

`integer`, default `0`

Seconds the main thread may be unresponsive before the watchdog starts printing
thread dumps, without waiting for the full timeout that kills the server. A hang
usually ends in a dump taken at the moment of death, long after the cause; dumping
early and repeatedly shows what the thread was actually doing while it stalled.
Must be lower than Spigot's watchdog timeout-time to have any effect.
0 or less disables early warning. Default: 0


### `watchdog.earlyWarningIntervalSeconds`

`integer`, default `5`

How often, in seconds, to repeat the early-warning dump while the server remains
unresponsive. Default: 5
