# Commands

The base command is `/waypoints` with the alias `/wp`. Both can be renamed in `config.yml` (`command.name` and `command.aliases`, full restart needed).

`<id>` is the waypoint's short code. Shift + click an entry in `/wp list` to insert it into the chat, or set `list.show-id-on-hover: true` to see it on hover. The exact waypoint name also works.

## Player commands

| Command | Description | Permission |
|---|---|---|
| `/wp` | Opens the menu, or the help if `command.no-args-action` is `help` | `wp.menu` / `wp.help` |
| `/wp menu` | Opens the waypoint menu | `wp.menu` |
| `/wp create <name>` | Creates a waypoint where you stand | `wp.create` |
| `/wp list [page]` | Clickable list in chat. Click an entry to show or hide it, shift + click to insert its ID | `wp.list` |
| `/wp view <id>` | Shows or hides a waypoint | `wp.view` |
| `/wp hide <id>` | Hides a waypoint from view (it stays in your list) | `wp.hide` |
| `/wp hide all` | Hides every waypoint from view | `wp.hide` |
| `/wp mode` | Switches between *one at a time* and *accumulate* | `wp.mode` |
| `/wp rename <id> <name>` | Renames a waypoint | `wp.rename` |
| `/wp color <id> <text\|icon\|background> <color>` | Changes a color. Use a color key (`red`, `light_blue`...) or a custom value (`#FF8800`, `&c`, `&#FF8800`) | `wp.color.<type>` |
| `/wp favorite <id>` | Marks or unmarks a favorite | `wp.favorite` |
| `/wp share <id> <player>` | Offers a copy to an online player | `wp.share` |
| `/wp tp <id>` | Teleports to a waypoint | `wp.teleport` / `wp.teleport.death` |
| `/wp delete <id>` | Deletes a waypoint | `wp.delete` |
| `/wp help [page]` | Player help | `wp.help` |

## Admin commands

Admin commands work on online and offline players.

| Command | Description | Permission |
|---|---|---|
| `/wp admin help [page]` | Every command, player and admin | `wp.admin.help` |
| `/wp admin list <player> [page]` | Lists a player's waypoints | `wp.admin.list` |
| `/wp admin menu <player>` | Opens a player's waypoints in the menu | `wp.admin.menu` |
| `/wp admin info <player>` | Count, limit and view mode | `wp.admin.info` |
| `/wp admin tp <player> <id>` | Teleports to a player's waypoint | `wp.admin.tp` |
| `/wp admin create <player> <name>` | Creates a waypoint for a player at your position | `wp.admin.create` |
| `/wp admin rename <player> <id> <name>` | Renames a player's waypoint | `wp.admin.rename` |
| `/wp admin color <player> <id> <type> <color>` | Recolors a player's waypoint | `wp.admin.color` |
| `/wp admin delete <player> <id>` | Deletes a player's waypoint | `wp.admin.delete` |
| `/wp admin clear <player>` | Deletes all of a player's waypoints | `wp.admin.clear` |
| `/wp restart` | Reloads the configuration files (not the database) | `wp.admin.restart` |

`wp.admin` grants every admin permission. See [Permissions](Permissions).
