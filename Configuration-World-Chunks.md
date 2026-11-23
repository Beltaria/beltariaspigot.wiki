# `worlds.<world>.chunks`

Chunk loading, saving, ticking and lighting for this world.

15 options. Part of the [configuration reference](Configuration).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.


### `chunks.disableSaving`

`boolean`, default `false`

When enabled, this option will disable saving world chunks.


### `chunks.unloadDelay`

`integer`, default `0`

Delay unloading a queued chunk by this many ticks, so chunks players repeatedly
re-cross (near spawn, arenas, borders) are not thrashed load->save->unload->reload.
0 disables the delay (vanilla behaviour). A value like 200 (10s) is a reasonable
starting point; verify memory behaviour before raising it. Default: 0


### `chunks.unloadEventCooldown`

`integer`, default `0`

After a plugin cancels a chunk's ChunkUnloadEvent, do not offer that chunk for
unload again for this many ticks. Without it, a plugin holding chunks loaded (region
protection, spawn keep-alive) has each held chunk re-queued, re-popped and re-refused
continuously - measured at ~0.8ms/tick of pure queue churn plus the event spam the
plugin has to answer. The plugin is still asked, once per window; a chunk it stops
refusing unloads at most one window late. 600 (30s) matches bukkit.yml's default
chunk-gc period. 0 re-offers immediately.
Default: 0 (vanilla behaviour)


### `chunks.skipUnmodifiedUnloadSaves`

`boolean`, default `false`

Do not write a chunk to disk when it unloads if nothing in it changed since it
was loaded or last written. Vanilla 1.8 rewrites every chunk it unloads; players
flying over terrain already on disk made ~100 such saves a second, serialized on the
main thread. Only chunks with no entity and no tile entity are ever skipped. Still
written: any block or light change, any chunk holding an entity or a tile entity (their
changes do not all mark the chunk: hoppers, plugins, a ridden vehicle), a biome change,
a chunk whose last write failed or is still queued, pending block ticks, a chunk never
written yet, and InhabitedTime grown by inhabitedTimeSaveThreshold ticks or more; below that
threshold the InhabitedTime growth is the one thing a skipped save leaves behind.
Written/skipped/unmodified counts are logged every 5 minutes either way, so the log
shows what enabling it would save. Default: false


### `chunks.inhabitedTimeSaveThreshold`

`integer`, default `1200`

With skipUnmodifiedUnloadSaves: an otherwise unmodified chunk is still written once
its InhabitedTime (local difficulty, which saturates at 3,600,000 ticks) has grown by
this many ticks since it was loaded or written. 0 writes on any growth, which keeps
nearly every save: InhabitedTime grows for every chunk a player watched.
Default: 1200 (one minute)


### `chunks.autoSaveInterval`

`integer`, default `-1`

Ticks between saves of the same chunk. Chunk auto-saving is incremental (the Paper
model): there is no periodic burst that sweeps every loaded chunk in one tick -
instead a few chunks are written every tick, each at most once per this interval,
so the total write volume matches vanilla with the spike spread flat. The autosave
boundary still writes level.dat and fires WorldSaveEvent. Explicit saves
(/save-all, plugin World.save(), shutdown) are still immediate full sweeps, and
/save-off now silences the periodic save completely, level data included.
-1 follows bukkit.yml's ticks-per.autosave (default 6000 = 5 minutes). 0 disables
periodic saving for this world entirely. Replaces the old incremental-saves-per-tick
option, which is inert if still present. Default: -1


### `chunks.maxAutoSaveChunksPerTick`

`integer`, default `24`

Most chunks written per tick by the incremental saver. Raise it only if chunks
fall behind their interval on a world with a huge resident chunk count (the
default sustains 24 * ticks-per.autosave chunk saves per period - 144000 at the
defaults). 0 or less stops chunk auto-saving entirely. Default: 24


### `chunks.neverSaveEntitiesWithMetadata`

`java.util.List<String>`, default `-`

Bukkit metadata keys that keep an entity out of the chunk file. An entity carrying
any of these keys still lives, ticks and is seen by players; it is simply skipped
when its chunk is written, so it can never be left behind on disk.
This exists for plugins that spawn entities they respawn themselves - shopkeepers,
NPCs, holograms. 1.8 has no per-entity 'do not save' flag, so their only defence is
to remove their entities while the world is being saved and put them back a tick
later. That defence assumes the whole save happens inside that one tick, which is
true of the vanilla burst and not of incremental saving: chunks are written a few
per tick across the whole interval above, on ticks where those entities are back in
the world. The copy that reaches the file is loaded again on the next start, beside
the one the plugin spawns itself - one villager becomes two.
Shopkeepers tags every shop entity with the metadata key 'shopkeeper', so listing
that key is the whole fix for it, with nothing to change in the plugin:
    neverSaveEntitiesWithMetadata:
      - shopkeeper
Keys are matched exactly, case-sensitively, and are read on every chunk save, so
/beltariareload applies a change at once. A plugin can do the same thing one entity
at a time through Entity#setPersistent(false); both are consulted.
This only stops new writes: an entity already in the file stays there until it is
removed in game. Write it as a list, with the entries indented under the key - the
parser rejects a list written at the same indentation as its key.
Empty by default (vanilla behaviour).


### `chunks.tickDistance`

`integer`, default `-1`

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


### `chunks.useSpigotTickingSelection`

`boolean`, default `false`

When enabled, uses Spigot's alternative chunk ticking selection algorithm.
This algorithm limits the number of chunks processed each tick and randomly
selects chunks around players for ticking, improving performance at the cost
of deviating from vanilla chunk ticking behaviour (for example, plant growth
rates may differ).
When disabled, uses PandaSpigot's chunk ticking implementation based on
the vanilla 1.9 algorithm, which more closely matches vanilla 1.8/1.9
behaviour while still providing performance optimizations.
Default: false


### `chunks.generationThreads`

`integer`, default `-1`

Generation threads for THIS world. -1 inherits asyncChunks.generationThreads, the
global default. The pool is built once per world, so three worlds at a global 8
are 24 threads; give the nether and the end 1 here and leave the overworld on the
global value. Clamped to 1..16. Read once when the world is built - needs a
restart. Default: -1


### `chunks.maxAsyncInstallsPerTick`

`integer`, default `3`

With the async chunk system on, at most this many finished chunks are installed
into this world per tick from the regular tick pump. Installing a chunk triggers
population - live cross-chunk block writes on the main thread - so a burst of
finished loads must not dump all of that into a single tick. Chunks the main
thread is actively waiting on bypass the budget. 0 = unlimited. Default: 3


### `chunks.useStarlight`

`boolean`, default `false`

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


### `chunks.deferLightUpdates`

`boolean`, default `false`

With useStarlight: the light updates of the blocks changed during scheduled block
ticks (redstone), entity ticking and plugin tasks run once per chunk when that
phase ends, instead of once per changed block. A row of redstone lamps switching
together relit the same area once per lamp. Every light read (the light getters,
chunk packets, saves, Bukkit chunk snapshots) runs what is pending first, so no
reader sees light that is out of date.
Default: false


### `chunks.maxTileEntityNbtBytes`

`integer`, default `0`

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
