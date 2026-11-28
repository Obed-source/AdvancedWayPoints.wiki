# Menus

## Waypoint menu

`/wp menu` lists every waypoint as a map with its world, coordinates, distance, creation date and status.

![Waypoint menu](https://i.ibb.co/5XQZ1cKP/awp-favorite-still.png)

| Action | Result |
|---|---|
| Left click | Show or hide the waypoint |
| Right click | Open the edit menu |
| Shift + left click | Teleport, if the player has permission and `teleport.shortcut` is on |

Order of the list:

1. Death waypoints, always first.
2. Favorites, in the order they were marked.
3. The rest, by creation date (`waypoints.newest-first` chooses oldest or newest first).

The bottom row holds the view mode switch, *hide all*, pagination, *create waypoint here* and *close*.

## Edit menu

Right click a waypoint to open it.

![Edit menu](https://i.ibb.co/tPqFkXQC/awp-edit-menu-still.png)

- Rename
- Text color
- Icon
- Icon color
- Background color
- Add to / remove from favorites
- Share
- Teleport (shown when `teleport.in-edit-menu` is true, and to admins)
- Delete, with a confirmation menu

Death waypoints show a skull instead of the look options, because players can't change their look.

## Buttons without permission

```yaml
menus:
  hide-items-without-permission: false
```

`false` shows the button with a "no permission" line in its lore. `true` hides it.

## Typing text from a menu

When a menu needs text (a new name, the player to share with), the plugin uses one of these methods:

| `input.type` | How it works |
|---|---|
| `ANVIL` (default) | Anvil rename field. Needs Paper, Purpur, Folia or Spigot 1.21+ |
| `SIGN` | A temporary sign that only that player edits |
| `COMMAND` | A clickable chat message that writes the command for the player |
| `CHAT` | The next chat message is used as the value |

If the selected method isn't available on your server, the next one in that order is used.

| Option | Default | Description |
|---|---|---|
| `input.timeout-seconds` | `60` | Seconds before a sign or chat input is cancelled |
| `input.cancel-word` | `cancel` | Word that cancels chat input |

## menus.yml

`menus.yml` holds the layout of every menu. The texts (titles, names, lore) are in the language file under `menu`.

| Key | Meaning |
|---|---|
| `rows` | Menu height, 1 to 6 |
| `content-slots` | Where the list is drawn, in order, e.g. `"10-16, 19-25, 28-34"`. Slot 0 is the top left corner. Change the first slot to choose where the list starts |
| `material` | Item type ([Material list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)) |
| `slot` / `slots` | One slot, or several: `"0-8, 45"` |
| `custom-model-data` | Optional, for resource packs |
| `enabled` | `false` hides the button |

Pagination buttons are always shown. The `-disabled` variants are used when there is no other page.

### Menus in the file

| Section | Menu |
|---|---|
| `main` | Waypoint list. `waypoint.material` and `waypoint.favorite-material` set the item of each waypoint; `glow-when-visible` adds a glow to visible ones |
| `edit` | Options of one waypoint |
| `color` | Color picker (text, icon and background) |
| `icon` | Icon picker. `icon-item.material` and `selected-material` set the item of each icon |
| `confirm-delete` | Delete confirmation |

Example: move the *close* button of the main menu and use a custom model:

```yaml
main:
  items:
    close: {material: BARRIER, slot: 49, custom-model-data: 1001}
```
