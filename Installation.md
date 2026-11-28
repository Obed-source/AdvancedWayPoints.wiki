# Installation

## Requirements

| | |
|---|---|
| Server | Spigot, Paper, Purpur or Folia |
| Minecraft | 1.19.4 or newer |
| Java | 17 or newer |
| Optional | WorldGuard (regions), Vault + an economy plugin (money costs), PlaceholderAPI (placeholders) |

## Steps

1. Download `AdvancedWayPoints-<version>.jar` from the [latest release](https://github.com/Obed-source/AdvancedWayPoints/releases/latest).
2. Put it in your server's `plugins/` folder.
3. Restart the server.
4. Join and type `/wp create home`.

The label of your new waypoint appears right away. Open `/wp menu` to see it in the list.

## Files created

After the first start, `plugins/AdvancedWayPoints/` contains:

| File | What it holds |
|---|---|
| `config.yml` | Main options. See [Configuration](Configuration). |
| `menus.yml` | Menu layouts. See [Menus](Menus#menusyml). |
| `sounds.yml` | Sounds of every action. See [Sounds](Sounds). |
| `lang/en.yml`, `es.yml`, `fr.yml`, `de.yml`, `pt.yml` | Every text players read. See [Languages and Messages](Languages-and-Messages). |
| `waypoints.db` | SQLite database with every waypoint. Don't edit it while the server runs. |

## Changing the language

Set `language` in `config.yml` to `en`, `es`, `fr`, `de` or `pt` and run `/wp restart`.

## Applying changes

`/wp restart` reloads `config.yml`, `menus.yml`, `sounds.yml` and the language file. The database is not touched. Changing the command name or aliases needs a full server restart.
