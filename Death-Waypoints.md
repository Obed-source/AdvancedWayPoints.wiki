# Death Waypoints

When a player dies, a waypoint is created where they died. Its label shows the distance and a countdown. When the countdown reaches zero, the waypoint is removed.

![Death waypoint](https://i.ibb.co/nqLpkbS4/awp-death-waypoint-example.jpg)

- Death waypoints are always listed first in the menu, above favorites.
- Players can't change their look. Admins can.
- Players need `wp.death` (everyone has it by default).

![Death waypoint in the menu](https://i.ibb.co/GffFHMXx/awp-dead-waypoint-in-menu.jpg)

## Options

All options are under `death-waypoint:` in `config.yml`.

| Option | Default | Description |
|---|---|---|
| `enabled` | `true` | Turns death waypoints on or off |
| `duration-seconds` | `600` | Seconds until it disappears. `0` = never |
| `mode` | `ACCUMULATE` | `ACCUMULATE`: every death adds one, up to `max`, then the oldest is replaced. Each keeps its own countdown. `LATEST`: only the last death is kept |
| `max` | `3` | Maximum kept in `ACCUMULATE` mode |
| `show-automatically` | `true` | Show it right away (follows the player's view mode) |
| `counts-toward-limit` | `false` | Whether it uses one of the player's waypoint slots |
| `share.enabled` | `false` | Allow sharing death waypoints (independent from `share.enabled`) |
| `teleport.enabled` | `true` | Allow teleporting to them. Players also need `wp.teleport.death` |

## Where they are created

Death waypoints have their own world and region rules, separate from the rules for normal waypoints.

```yaml
death-waypoint:
  worlds:
    mode: blacklist     # disabled, whitelist or blacklist
    list: []
  regions:              # needs WorldGuard
    mode: disabled      # disabled, whitelist or blacklist
    list: []            # "region" or "world:region"
```

Example: no death waypoints in the PvP arena of `world`:

```yaml
death-waypoint:
  regions:
    mode: blacklist
    list:
      - "world:pvp_arena"
```

## Look

| Option | Default | Description |
|---|---|---|
| `icon` | `☠` | Icon |
| `icon-color` | `red` | Icon color (key from `colors:`) |
| `text-color` | `red` | Text color |
| `background-color` | `black` | Background color |
| `format` | `"{icon_color}{icon} {text_color}{name}{distance} &7⌛{time_left}"` | Label text. Same placeholders as `display.format`, plus `{time_left}` |
| `time-left.format` | `"{minutes}:{seconds}"` | Countdown under one hour |
| `time-left.hours-format` | `"{hours}:{minutes}:{seconds}"` | Countdown of one hour or more |

The name comes from `death.name` in the language file.

## Costs

Death waypoints have their own costs for teleporting and sharing, in the same format as the main `costs:` section. See [Economy and Costs](Economy-and-Costs).

```yaml
death-waypoint:
  costs:
    teleport:
      enabled: false
      type: MONEY
      money: 50.0
    share:
      enabled: false
      type: MONEY
      money: 50.0
```
