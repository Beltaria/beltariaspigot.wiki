# `worlds.<world>.oreMultipliers`

Per-world multipliers on how many ore veins generate per chunk, applied at
decoration time on top of the world's generator settings. 0 disables an ore
entirely, 2.0 doubles it; 'all' composes with every entry (all: 0 turns this
world's ores off wholesale). Counts are scaled, not vein sizes or depth ranges,
so ore distribution keeps its vanilla shape. Only affects chunks generated
AFTER the change - existing chunks keep whatever they were decorated with.
Defaults of 1.0 are bit-identical to vanilla generation.

10 options. Part of the [configuration reference](Configuration).

*Generated from the server sources — do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.


### `oreMultipliers.all`

`decimal` · default `1.0`

Master multiplier composed with every entry below.


### `oreMultipliers.coal`

`decimal` · default `1.0`

### `oreMultipliers.iron`

`decimal` · default `1.0`

### `oreMultipliers.gold`

`decimal` · default `1.0`

### `oreMultipliers.redstone`

`decimal` · default `1.0`

### `oreMultipliers.diamond`

`decimal` · default `1.0`

### `oreMultipliers.lapis`

`decimal` · default `1.0`

### `oreMultipliers.emerald`

`decimal` · default `1.0`

Extreme-hills emerald singles.


### `oreMultipliers.quartz`

`decimal` · default `1.0`

Nether quartz.


### `oreMultipliers.stoneVariants`

`decimal` · default `1.0`

The stone-variant pockets placed by the same pass:
dirt, gravel, granite, diorite, andesite.
