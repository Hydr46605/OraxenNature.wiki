# Commands and Permissions
## Commands

All OraxenNature commands start with `/on` or `/oraxennature`.

-   `/on reload <all|block_populator|tree_populator|growth_config>`:
    -   **Description:** Reloads specified plugin configurations. Use `all` to reload all configurations.
    -   **Permission:** `oraxennature.reload`

-   `/on set <config_file> <path> <value>`:
    -   **Description:** Sets a specific configuration value in the given config file.
    -   **Example:** `/on set block_populator blocks.my_block.enabled true`
    -   **Permission:** `oraxennature.set`

-   `/on get <config_file> <path>`:
    -   **Description:** Retrieves a specific configuration value from the given config file.
    -   **Example:** `/on get block_populator blocks.my_block.enabled`
    -   **Permission:** `oraxennature.get`

-   `/on debug <true|false>`:
    -   **Description:** Toggles debug mode for more verbose logging in the console.
    -   **Permission:** `oraxennature.debug`

-   `/on editor`:
    -   **Description:** Opens an in-game GUI editor for managing block populators, tree populators, and growth configurations.
    -   **Permission:** `oraxennature.admin`

-   `/on help`:
    -   **Description:** Displays the help message for OraxenNature commands.
    -   **Permission:** (No specific permission, generallly accessible)

## Permissions

-   `oraxennature.admin`:
    -   **Description:** Grants access to all OraxenNature administration commands.
    -   **Default:** `op` (operators)
    -   **Children:** Includes `oraxennature.reload`, `oraxennature.set`, `oraxennature.get`, `oraxennature.debug`.

-   `oraxennature.reload`:
    -   **Description:** Allows reloading OraxenNature configurations.
    -   **Default:** `op`

-   `oraxennature.set`:
    -   **Description:** Allows setting OraxenNature configuration values in-game.
    -   **Default:** `op`

-   `oraxennature.get`:
    -   **Description:** Allows getting OraxenNature configuration values in-game.
    -   **Default:** `op`

-   `oraxennature.debug`:
    -   **Description:** Allows toggling OraxenNature debug mode.
    -   **Default:** `op`