# `worlds.<world>.chunks`

Chunk loading, saving, ticking and lighting for this world.

8 options. Part of the [configuration reference](Configuration).

*Generated from the server sources — do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.


### `chunks.disableSaving`

`boolean` · default `false`

When enabled, this option will disable saving world chunks.


### `chunks.unloadDelay`

`integer` · default `0`

Delay unloading a queued chunk by this many ticks, so chunks players repeatedly
re-cross (near spawn, arenas, borders) are not thrashed load->save->unload->reload.
0 disables the delay (vanilla behaviour). A value like 200 (10s) is a reasonable
starting point; verify memory behaviour before raising it. Default: 0


### `chunks.incrementalSavesPerTick`

`integer` · default `0`

Save at most this many dirty chunks each tick, continuously, instead of leaving
them all for the periodic auto-save. That both flattens the auto-save spike and
shrinks how much work is pending when the server dies, so a crash loses less. The
auto-save still runs and still saves whatever is left. A value like 4 is a sane
starting point. 0 disables it (vanilla behaviour). Default: 0


### `chunks.tickDistance`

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


### `chunks.useSpigotTickingSelection`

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


### `chunks.maxAsyncInstallsPerTick`

`integer` · default `3`

With the async chunk system on, at most this many finished chunks are installed
into this world per tick from the regular tick pump. Installing a chunk triggers
population - live cross-chunk block writes on the main thread - so a burst of
finished loads must not dump all of that into a single tick. Chunks the main
thread is actively waiting on bypass the budget. 0 = unlimited. Default: 3


### `chunks.useStarlight`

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


### `chunks.maxTileEntityNbtBytes`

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
