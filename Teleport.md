# Teleport

Players can teleport to their waypoints with:

- Shift + left click in the menu (`teleport.shortcut`)
- The *Teleport* button of the edit menu (`teleport.in-edit-menu`)
- `/wp tp <id>`

## Permissions

| Permission | Default | Allows |
|---|---|---|
| `wp.teleport` | op | Own normal waypoints in the current world |
| `wp.teleport.death` | op | Own death waypoints in the current world |
| `wp.teleport.crossworld` | op | Own waypoints (normal and death) in another world |
| `wp.admin.tp` | op | `/wp admin tp`: any player's waypoints, any world, instant and never charged |

## Options

```yaml
teleport:
  enabled: true
  shortcut: true
  in-edit-menu: true
  countdown:
    enabled: false
    seconds: 5
    cancel-on: NONE
```

| Option | Default | Description |
|---|---|---|
| `teleport.enabled` | `true` | Teleporting to own normal waypoints |
| `teleport.shortcut` | `true` | Shift + left click in the menu teleports. The lore mentions it only to players with permission |
| `teleport.in-edit-menu` | `true` | Show the teleport button in the edit menu. `false` = only admins see it |
| `death-waypoint.teleport.enabled` | `true` | Teleporting to death waypoints |

## Countdown

With `teleport.countdown.enabled: true`, players wait before teleporting. Admin teleports are always instant.

| Option | Default | Description |
|---|---|---|
| `countdown.seconds` | `5` | Seconds to wait |
| `countdown.cancel-on` | `NONE` | `NONE`, `DAMAGE` (taking damage cancels it) or `MOVEMENT` (moving away cancels it, checked once per second) |

The countdown sends a message every 10 seconds, then every 5 seconds from 10, then every second from 5. Asking to teleport again, to the same waypoint or another one, cancels the running countdown.

Use `DAMAGE` on PvP servers so players can't use the teleport to escape a fight.

## Costs

`costs.teleport` and `death-waypoint.costs.teleport` set the cost of each teleport. The cost is charged when the teleport happens. See [Economy and Costs](Economy-and-Costs).
