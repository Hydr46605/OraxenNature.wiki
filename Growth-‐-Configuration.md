# Growth Configuration

This page details the configuration options for the custom growth system in OraxenNature. These configurations are found in `growth_config.yml`.
Each growable block is defined under the `growable_blocks` section with a unique identifier (ex., `my_custom_crop`).

## Configuration Options

-   `initial_oraxen_id`: The Oraxen ID of the block's initial stage.
-   `growth_stages`: A list of Oraxen IDs representing the subsequent growth stages. The last ID in the list is the final stage.
-   `growth_interval_seconds`: The time in seconds between growth attempts.
-   `growth_conditions`: Conditions that must be met for the block to grow.
    -   `light_level_min`: Minimum light level required for growth.
    -   `light_level_max`: Maximum light level required for growth.
    -   *(More conditions like `block_below`, `biomes`, `worlds` can be added here in the future)*
-   `decay_conditions`: Conditions that, if met, will cause the block to decay (revert to an earlier stage or disappear).
    -   `light_level_min`: Minimum light level for decay.
    -   `light_level_max`: Maximum light level for decay.
    -   *(More decay conditions can be added here in the future)*

## Example: `my_custom_crop`

```yaml
my_custom_crop:
  initial_oraxen_id: "my_crop_stage_0"
  growth_stages:
    - "my_crop_stage_1"
    - "my_crop_stage_2"
    - "my_crop_stage_3" # Final stage
  growth_interval_seconds: 60 # Attempts to grow every 60 seconds
  growth_conditions:
    light_level_min: 9
    light_level_max: 15
  decay_conditions:
    light_level_min: 0
    light_level_max: 7
```

## Example: `my_glowing_crystal`

```yaml
my_glowing_crystal:
  initial_oraxen_id: "glowing_crystal_dim"
  growth_stages:
    - "glowing_crystal_bright"
  growth_interval_seconds: 300
  growth_conditions:
    light_level_min: 0
    light_level_max: 7 # Grows in darkness
  decay_conditions:
    light_level_min: 8
    light_level_max: 15 # Decays in light
```