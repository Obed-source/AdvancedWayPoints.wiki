# PlaceholderAPI

When PlaceholderAPI is installed, AdvancedWayPoints registers the identifier `awp`. No eCloud download is needed.

## General

| Placeholder | Value |
|---|---|
| `%awp_count%` | Waypoints the player owns |
| `%awp_limit%` | Waypoint limit |
| `%awp_remaining%` | Slots left |
| `%awp_visible_count%` | Visible waypoints |
| `%awp_favorites%` | Favorite waypoints |
| `%awp_mode%` | View mode (texts from `placeholders` in the language file) |
| `%awp_visible_list%` | Every visible waypoint |
| `%awp_visible_distances%` | Every visible waypoint with its distance |

## Selected waypoint

The last waypoint the player showed.

| Placeholder | Value |
|---|---|
| `%awp_selected_name%` | Name |
| `%awp_selected_icon%` | Icon |
| `%awp_selected_label%` | Full label text |
| `%awp_selected_distance%` | Distance, e.g. `30m` |
| `%awp_selected_distance_formatted%` | Distance styled by `display.distance.format`, e.g. ` (30m)` |
| `%awp_selected_distance_raw%` | Distance, number only |
| `%awp_selected_world%`, `%awp_selected_x%`, `%awp_selected_y%`, `%awp_selected_z%`, `%awp_selected_code%` | World, coordinates and ID |

## Nearest waypoint

| Placeholder | Value |
|---|---|
| `%awp_nearest_name%` | Name of the closest waypoint |
| `%awp_nearest_distance%` | Its distance |

## Death waypoints

| Placeholder | Value |
|---|---|
| `%awp_deaths_count%` | Death waypoints kept |
| `%awp_deaths_max%` | Maximum kept |
| `%awp_death_<field>%` | A field of the newest death waypoint |
| `%awp_death_<n>_<field>%` | A field of the n-th death waypoint (1 = newest) |

Example: `%awp_death_time_left%` shows the time left of the newest death waypoint.

## Any field of any waypoint

| Placeholder | Value |
|---|---|
| `%awp_nearest_<field>%` | Field of the closest waypoint |
| `%awp_selected_<field>%` | Field of the selected waypoint |
| `%awp_<field>_<id>%` | Field of the waypoint with that ID |

### Fields

`name`, `name_plain`, `code`, `icon`, `label`, `world`, `x`, `y`, `z`, `distance`, `distance_formatted`, `distance_raw`, `time_left`, `created`, `type`, `favorite`, `visible`

## Costs

| Placeholder | Value |
|---|---|
| `%awp_cost_<action>%` | Cost as this player would pay it, or the `placeholders.free` text |
| `%awp_cost_<action>_type%` | `MONEY`, `ITEM` or `NONE` |
| `%awp_cost_<action>_amount%` | Amount |
| `%awp_cost_<action>_item%` | Item material |

`<action>` is `create`, `share`, `teleport`, `death_share` or `death_teleport`.

## Example: scoreboard line

```
&bNext stop: &f%awp_selected_name% &7%awp_selected_distance%
```
