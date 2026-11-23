# `worlds.<world>.antiXray`

Hiding what a client cannot legitimately see - players behind walls, and the blocks
in spigot.yml's anti-xray hidden-blocks list - by ray-tracing actual sightlines off the
main thread. The worker pool is sized globally under playerOcclusion.

13 options. Part of the [configuration reference](Configuration).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

Subsections: `hidePlayersBehindWalls`, `rayTraceReveal`


## `antiXray.hidePlayersBehindWalls`

Stop sending players that a client provably cannot see, so ESP has nothing to draw.

### `antiXray.hidePlayersBehindWalls.enabled`

`boolean`, default `false`

The server ray-traces line of sight between every pair of nearby players, off
the main thread, and withholds a player from a client only once every sightline is
PROVEN blocked by full opaque blocks. A wallhack then has nothing to render: the
hidden player was never sent. The sightlines go to the target's eye - whoever
looks or shoots out through an opening has their eye in it - and to the center,
face centers and corners of their inflated hitbox.
The engine only ever errs toward visible. Glass, stairs, slabs, fences and liquids
all count see-through, an unloaded section counts see-through, and a hidden player
is shown again the moment the trace no longer describes where the two stand: a
verdict over a second old, a target moved further than expandBox (a pearl, a
knockback, a fall), a viewer moved further than twice that. Two players who hit
each other are not hidden from each other for five seconds. A false hide is a
player you can legitimately see who is not on your screen, which loses fights,
while a false show merely lets ESP glimpse someone who was nearly visible anyway.
What remains audible or visible regardless: effects of things a hidden player DOES
to the world - an opening door, a placed block - which the viewer sees change
anyway, and their tab-list entry: existence, not position.
Default: false (vanilla behaviour)


### `antiXray.hidePlayersBehindWalls.muteHiddenPlayers`

`boolean`, default `true`

Also withhold the sounds a hidden player makes - hurt, bow, eating and the
other player-attributed sounds - from viewers they are hidden from. A sound packet
carries exact coordinates, so without this every hit a hidden player takes is a
free wallhack ping; footsteps already vanish with the movement packets either way.
Turn it off to keep the culling purely visual: players stay hidden from sight but
remain audible, as vanilla range rules would have them. Default: true


### `antiXray.hidePlayersBehindWalls.onlyWhileSneaking`

`boolean`, default `true`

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


### `antiXray.hidePlayersBehindWalls.minDistance`

`decimal`, default `8.0`

Closer than this many blocks, a player is never hidden, wall or no wall.
Both halves of the trade collapse at close range. The anti-ESP value is smallest:
an enemy a few blocks away is expected, audible and about to be met anyway - and
since a hidden player sends no movement packets, hiding them also silences the
footstep sounds a vanilla client would render, which with onlyWhileSneaking off
removes legitimate information. The pop-in risk is largest: a peek across a near
corner sweeps the screen far faster than the same movement at distance, so the
expandBox pre-reveal has the least room to absorb it exactly where a mistake is
most visible.
Never less than the attack reach plus a block (7 with the default 6-block reach):
a player who can hit you from where they stand is never hidden from you. Default: 8.0


### `antiXray.hidePlayersBehindWalls.hideDelayTicks`

`integer`, default `20`

Ticks a sightline must stay blocked before the player is hidden. Revealing is
immediate - within a tick or two of a sightline opening - but hiding waits this
long, so someone flickering behind pillars never pops in and out, and the
information a wallhack gets is merely this many ticks stale. Lower is stricter
anti-ESP; raise it if corner fights ever feel off. Default: 20 (one second)


### `antiXray.hidePlayersBehindWalls.expandBox`

`decimal`, default `0.75`

How far, in blocks, the target's hitbox is inflated before rays are aimed at
its corners. This is what turns pop-in into pre-reveal: a corner-peeking player
becomes visible while their model edge is still this far behind the wall, so by
the time any pixel of them should be on screen they already are. Larger is safer
for gameplay and weaker against ESP hugging corners. Default: 0.75


### `antiXray.hidePlayersBehindWalls.maxTraceDistance`

`decimal`, default `0.0`

Beyond this many blocks, pairs are not traced and stay always visible.
0 covers the full tracked range, which is what you want - ESP at any tracked
distance is actionable. A positive value bounds the engine's work on very
crowded servers at the cost of long-range ESP working again past it. Default: 0


### `antiXray.hidePlayersBehindWalls.snapshotReuseTicks`

`integer`, default `20`

How many ticks a viewer's chunk snapshot may be reused across trace rounds
before it is rebuilt. The snapshot holds chunk REFERENCES, so block edits are
seen live through it; only chunk load/unload state ages, and a stale cell can
only lean VISIBLE (the engine's promised fail direction). Rebuilding it was the
single most expensive main-thread step of the player half (up to ~441 chunk
lookups per viewer per round). 0 rebuilds every round - the pre-reuse behavior.
Default: 20 (one second)


## `antiXray.rayTraceReveal`

Hide the hidden-blocks list COMPLETELY and ray-trace what each player can
genuinely see back in.

### `antiXray.rayTraceReveal.enabled`

`boolean`, default `false`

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


### `antiXray.rayTraceReveal.maxTraceDistance`

`decimal`, default `48.0`

How far, in blocks, sightlines are traced. Candidates beyond this stay hidden
until approached. Larger sees ravine walls sooner and traces more. Default: 48.0


### `antiXray.rayTraceReveal.playersPerTick`

`integer`, default `20`

How many players may START a trace round in one tick. Each round walks the
chunk square around that player collecting candidates, so running every player
every tick costs (players x chunks) chunk-map lookups per tick - 10.7% of the
server thread in a 180-player capture. With this set players take turns: each
one gets a round every ceil(players / this) ticks.
That is the wait for a player's NEXT ROUND, not the wait for a given block. A
round only tests revealBudgetPerTick candidates, and a player standing in a cave
wall of coal can have thousands in range, so a newly exposed ore is reached after
(its position in that player's candidate stream / revealBudgetPerTick) rounds -
which at the defaults, with a couple of thousand candidates and 200 players, can
be several hundred ticks. It renders as stone until then. Raise
revealBudgetPerTick, lower maxTraceDistance, or lower this, if that matters more
than the scan cost.
Traces already finished are still delivered to every player every tick, so
nothing waits longer to APPEAR once its round is done.
0 considers every player every tick. Default: 20


### `antiXray.rayTraceReveal.revealBudgetPerTick`

`integer`, default `40`

Most candidate blocks one player's trace round will test per tick. Keeps a
cave wall full of coal from monopolising the workers; blocks over the budget are
simply tested on the following ticks. Default: 40


### `antiXray.rayTraceReveal.idleRoundInterval`

`integer`, default `10`

When a player's round finds nothing left to trace, their next one waits up to
this many ticks, or until their eyes move into another block. Standing still in
a base, a player otherwise re-tests every tick the blocks already revealed around
them. The cost: a block exposed next to a player who stands still renders as
stone for up to this long. 1 or less: a round every turn. Default: 10
