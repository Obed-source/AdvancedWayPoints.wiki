# config.yml

Every option of `plugins/AdvancedWayPoints/config.yml`. Run `/wp restart` after editing it.

Feature options have their own pages:

| Section | Page |
|---|---|
| `waypoints.name` | [Limits and Restrictions](Limits-and-Restrictions#names) |
| `waypoints.default-limit` | [Limits and Restrictions](Limits-and-Restrictions#waypoint-limit) |
| `waypoints.icons`, colors and defaults | [Floating Labels](Floating-Labels#icons-and-colors) |
| `restrictions` | [Limits and Restrictions](Limits-and-Restrictions) |
| `display` | [Floating Labels](Floating-Labels) |
| `input`, `menus` | [Menus](Menus) |
| `share` | [Sharing](Sharing) |
| `teleport` | [Teleport](Teleport) |
| `death-waypoint` | [Death Waypoints](Death-Waypoints) |
| `costs` | [Economy and Costs](Economy-and-Costs) |
| `updater` | [Updates](Updates) |
| `colors` | [Floating Labels](Floating-Labels#icons-and-colors) |

## General

| Option | Default | Description |
|---|---|---|
| `config-version` | `3` | Used to update the file automatically. Don't edit it |
| `language` | `en` | Language file inside `lang/`: `en`, `es`, `fr`, `de`, `pt`, or any file you add (e.g. `it` for `lang/it.yml`). Falls back to English if the file doesn't exist |
| `message-prefix` | `"&8[&b&lWaypoints&8] &r"` | Text before every chat message. Supports `&` codes and `&#RRGGBB` |
| `debug` | `false` | Extra log output |

## Command

| Option | Default | Description |
|---|---|---|
| `command.name` | `waypoints` | Main command name (full server restart needed) |
| `command.aliases` | `[wp]` | Aliases of the main command |
| `command.no-args-action` | `menu` | What the command does without arguments: `menu` or `help` |

## Storage

| Option | Default | Description |
|---|---|---|
| `storage.file` | `waypoints.db` | SQLite file inside the plugin folder |

## Waypoints

| Option | Default | Description |
|---|---|---|
| `waypoints.show-on-create` | `true` | Show a waypoint right after it is created |
| `waypoints.newest-first` | `false` | Order of non favorite waypoints: `false` = oldest first, `true` = newest first |

## Chat list and help

| Option | Default | Description |
|---|---|---|
| `list.page-size` | `8` | Waypoints per page in `/wp list` |
| `list.show-id-on-hover` | `false` | Show the waypoint ID when hovering an entry. Shift + click always inserts it into the chat |
| `list.date-format` | `"dd/MM/yyyy HH:mm"` | Format of creation dates ([Java DateTimeFormatter](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html)) |
| `help.page-size` | `8` | Commands per page in `/wp help` and `/wp admin help` |
