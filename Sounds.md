# sounds.yml

One sound per action. The same action plays the same sound from a command or from a menu.

```yaml
enabled: true        # master switch
category: MASTER     # MASTER, MUSIC, RECORDS, WEATHER, BLOCKS, HOSTILE, NEUTRAL, PLAYERS, AMBIENT, VOICE

sounds:
  create: {sound: "minecraft:entity.experience_orb.pickup", volume: 1.0, pitch: 1.2, enabled: true}
```

| Key | Description |
|---|---|
| `sound` | Namespaced sound key available in Minecraft 1.19.4+, e.g. `minecraft:ui.button.click` ([sound list](https://minecraft.wiki/w/Sounds.json#Java_Edition_values)) |
| `volume` | `0.0` to `1.0`. Higher values only make it audible from farther away |
| `pitch` | `0.5` to `2.0` |
| `enabled` | `false` mutes only that action |

## Actions

| Action | When it plays |
|---|---|
| `create` | Waypoint created |
| `delete` | Waypoint deleted |
| `rename` | Name changed |
| `color` | Text, icon or background color changed |
| `icon` | Icon changed |
| `favorite-add` / `favorite-remove` | Added to / removed from favorites |
| `share-send` / `share-receive` | Waypoint shared (sender) / received (receiver) |
| `show` / `hide` | Waypoint shown / hidden |
| `hide-all` | Every waypoint hidden |
| `mode` | View mode changed |
| `list` | Chat list opened |
| `help` | Help page opened |
| `error` | Any error (invalid name, limit reached, not allowed here...) |
| `no-permission` | Missing permission |
| `menu-open` | Menu opened |
| `menu-click` | Menu button clicked |
| `menu-page` | Menu page changed |
| `menu-back` | Back button |
| `input-open` / `input-cancel` | Text input opened / cancelled |
| `teleport` | Teleport |
| `teleport-countdown` | Each countdown message before a teleport |
| `restart` | `/wp restart` |
