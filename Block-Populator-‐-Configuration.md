# Block Populator Configuration

This page details the configuration options for custom block populators in OraxenNature. These configurations are found in `block_populator.yml`.
Each block populator is defined under the `blocks` section with a unique identifier (ex. `example_custom_block`).

## Common Configuration Options

-   `enabled`: `true` or `false`. Whether this block populator is active.
-   `oraxen_id`: The Oraxen ID of the custom block to be populated.
-   `iterations`: Number of placement attempts per chunk. Can be a single number or a range (e.g., `20-80`).
-   `min_y`: Minimum Y-coordinate for block placement.
-   `max_y`: Maximum Y-coordinate for block placement.
-   `vein_size`: Size of the block vein/cluster. Can be a single number or a range (e.g., `3-7`).
-   `chance`: Probability of the custom block spawning per iteration (0.0-1.0).
-   `cluster_chance`: Probability of forming a vein/cluster if `vein_size` > 1 (0.0-1.0).
-   `replaceable_materials`: A list of vanilla Minecraft materials that the custom block can replace.
-   `place_on`: (Optional) A list of block types that the custom block can be placed on. Overrides `replaceable_materials` if provided.
-   `place_below`: (Optional) A list of block types that the custom block can be placed below. Overrides `replaceable_materials` if provided.
-   `air_only`: `true` or `false`. If true, `place_on` and `place_below` only consider air blocks.
-   `worlds`: A list of world names where this populator will be active.
-   `biomes`: A list of biome names where this populator will be active.

## Example: `example_custom_block`

```yaml
example_custom_block:
  enabled: false
  oraxen_id: "my_custom_block"
  iterations: 50
  min_y: 10
  max_y: 60
  vein_size: 5
  chance: 0.05
  cluster_chance: 0.8
  replaceable_materials:
    - STONE
    - GRANITE
  place_on: # Optional
    - STONE
  place_below: # Optional
    - STONE
  air_only: false # Optional
  worlds:
    - world
    - world_nether
  biomes:
    - PLAINS
    - FOREST
```

## Example: `example_surface_ore`

This example demonstrates configuration for surface-level block population.

```yaml
example_surface_ore:
  enabled: false
  oraxen_id: "my_surface_ore"
  surface_iterations: 10
  surface_min_y: 60
  surface_max_y: 90
  surface_vein_size: 3
  surface_chance: 0.01
  surface_cluster_chance: 0.5
  surface_replaceable_materials:
    - GRASS_BLOCK
    - DIRT
  surface_place_on:
    - GRASS_BLOCK
  surface_place_below: []
  surface_air_only: false
  surface_worlds:
    - world
  surface_biomes:
    - PLAINS
    - FOREST
```