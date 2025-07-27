# Tree Populator Configuration

This page details the configuration options for custom tree populators in OraxenNature. These configurations are found in `tree_populator.yml`.
Each tree populator is defined under the `trees` section with a unique identifier (ex. `example_advanced_tree`).

## Configuration Options

-   `enabled`: `true` or `false`. Whether this tree populator is active.
-   `log_oraxen_id`: The Oraxen ID of the custom log block for the tree.
-   `leaf_oraxen_id`: The Oraxen ID of the custom leaf block for the tree.
-   `min_y`: Minimum Y-coordinate for tree placement.
-   `max_y`: Maximum Y-coordinate for tree placement.
-   `chance`: Probability of the custom tree spawning per chunk (0.0-1.0).
-   `worlds`: A list of world names where this populator will be active.
-   `biomes`: A list of biome names where this populator will be active.

## Advanced Parameters

-   `trunk_height`: Base height of the tree trunk.
-   `branch_length_min`: Minimum length of a branch segment.
-   `branch_length_max`: Maximum length of a branch segment.
-   `branch_angle_variation`: Maximum angle deviation for branches in degrees.
-   `max_branches`: Maximum number of branches from a single point.
-   `leaf_radius`: Radius of the leaf canopy around branches.
-   `leaf_density`: Probability of placing a leaf block (0.0-1.0).
-   `tree_type`: The type of tree generation algorithm to use (e.g., `SIMPLE`, `BRANCHING`, `L_SYSTEM`).

## Example: `example_advanced_tree`

```yaml
trees:
  example_advanced_tree:
    enabled: false
    log_oraxen_id: "my_custom_log"
    leaf_oraxen_id: "my_custom_leaves"
    min_y: 60
    max_y: 100
    chance: 0.01
    worlds:
      - world
    biomes:
      - PLAINS
      - FOREST
    trunk_height: 5
    branch_length_min: 2
    branch_length_max: 4
    branch_angle_variation: 30
    max_branches: 5
    leaf_radius: 2
    leaf_density: 0.8
    tree_type: "BRANCHING"
```