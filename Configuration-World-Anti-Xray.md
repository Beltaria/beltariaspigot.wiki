# `worlds.<world>.antiXray`

13 options. Part of the [configuration reference](Configuration).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.

Subsections: `hidePlayersBehindWalls`, `rayTraceReveal`


## `antiXray.hidePlayersBehindWalls`

Stop sending players that a client provably cannot see, so ESP has nothing to draw.

### `antiXray.hidePlayersBehindWalls.enabled`

`boolean`, default `false`

### `antiXray.hidePlayersBehindWalls.muteHiddenPlayers`

`boolean`, default `true`

### `antiXray.hidePlayersBehindWalls.onlyWhileSneaking`

`boolean`, default `true`

Only hide players who are currently sneaking.
Vanilla renders a non-sneaking player's name tag THROUGH walls - that is normal,
legitimate information, and every client shows it. Hiding a non-sneaking player
server-side therefore removes something a vanilla player is supposed to see, not
just something ESP sees. Sneaking is vanilla's own


### `antiXray.hidePlayersBehindWalls.minDistance`

`decimal`, default `8.0`

### `antiXray.hidePlayersBehindWalls.hideDelayTicks`

`integer`, default `20`

### `antiXray.hidePlayersBehindWalls.expandBox`

`decimal`, default `0.75`

### `antiXray.hidePlayersBehindWalls.maxTraceDistance`

`decimal`, default `0.0`

### `antiXray.hidePlayersBehindWalls.snapshotReuseTicks`

`integer`, default `20`

## `antiXray.rayTraceReveal`

Hide the hidden-blocks list COMPLETELY and ray-trace what each player can
genuinely see back in.

### `antiXray.rayTraceReveal.enabled`

`boolean`, default `false`

### `antiXray.rayTraceReveal.maxTraceDistance`

`decimal`, default `48.0`

How far, in blocks, sightlines are traced. Candidates beyond this stay hidden
until approached. Larger sees ravine walls sooner and traces more. Default: 48.0


### `antiXray.rayTraceReveal.playersPerTick`

`integer`, default `20`

### `antiXray.rayTraceReveal.revealBudgetPerTick`

`integer`, default `40`

### `antiXray.rayTraceReveal.idleRoundInterval`

`integer`, default `10`
