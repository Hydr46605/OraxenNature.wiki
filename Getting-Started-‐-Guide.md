# Getting Started - Guide
## Installation

1.  Download the latest `OraxenNature.jar` from the [GitHub Releases](https://github.com/Hydr46605/OraxenNature/releases) or from [Modrinth](https://modrinth.com/plugin/oraxennature).
2.  Place the `OraxenNature.jar` file into your server's `plugins` folder.
3.  Restart your server.
4.  (Optional) Edit the generated configuration files in the `plugins/OraxenNature` folder.

## Commands

OraxenNature provides the following in-game commands:

-   `/on reload <all|block_populator|tree_populator|growth_config>`: Reloads plugin configurations.
-   `/on set <config_file> <path> <value>`: Sets a configuration value (e.g., `/on set block_populator blocks.my_block.enabled true`).
-   `/on get <config_file> <path>`: Gets a configuration value (e.g., `/on get block_populator blocks.my_block.enabled`).
-   `/on debug <true|false>`: Toggles debug mode for more verbose logging.
-   `/on editor`: Opens an in-game GUI editor for managing block populators, tree populators, and growth configurations.
-   `/on help`: Displays the help message.

## Permissions

-   `oraxennature.admin`: Allows access to all OraxenNature admin commands (default: op).
-   `oraxennature.reload`: Allows reloading OraxenNature configurations (default: op).
-   `oraxennature.set`: Allows setting OraxenNature configuration values in-game (default: op).
-   `oraxennature.get`: Allows getting OraxenNature configuration values in-game (default: op).
-   `oraxennature.debug`: Allows toggling OraxenNature debug mode (default: op).