# Permissions

The plugin grants nothing on its own beyond the defaults below. Use a permission plugin such as LuckPerms to change them.

## Player features

`wp.user` groups every player feature and is given to everyone by default.

| Permission | Default | Description |
|---|---|---|
| `wp.help` | everyone | `/wp help`. Negate it to hide the help |
| `wp.menu` | everyone | Open the waypoint menu |
| `wp.create` | everyone | Create waypoints |
| `wp.list` | everyone | `/wp list` |
| `wp.view` | everyone | Show or hide a waypoint |
| `wp.hide` | everyone | Hide waypoints from view |
| `wp.mode` | everyone | Change the view mode |
| `wp.rename` | everyone | Rename own waypoints |
| `wp.delete` | everyone | Delete own waypoints |
| `wp.share` | everyone | Share waypoints |
| `wp.favorite` | everyone | Mark favorites |
| `wp.icon` | everyone | Pick an icon |
| `wp.death` | everyone | Get a death waypoint when dying |

## Limits

| Permission | Default | Description |
|---|---|---|
| `wp.limit.<n>` | none | Maximum waypoints, e.g. `wp.limit.10`. If a player has several, the highest number applies. Without any, `waypoints.default-limit` is used (3 by default) |
| `wp.limit.unlimited` | op | No limit |

## Teleport

| Permission | Default | Description |
|---|---|---|
| `wp.teleport` | op | Teleport to own waypoints in the current world |
| `wp.teleport.death` | op | Teleport to own death waypoints |
| `wp.teleport.crossworld` | op | Teleport to own waypoints (normal and death) in another world |

## Colors and names

| Permission | Default | Description |
|---|---|---|
| `wp.color.text`, `wp.color.icon`, `wp.color.background` | everyone | Open each color picker |
| `wp.color.<type>.<color>` | op | Use a color, e.g. `wp.color.background.red`. The default colors in `config.yml` are always allowed |
| `wp.color.<type>.custom` | op | Custom colors by command: `#FF8800`, `&c`, `&#FF8800` |
| `wp.name.format` | op | Use `&` color and format codes in names |

`<type>` is `text`, `icon` or `background`. `<color>` is a key from the `colors:` section of `config.yml`.

Example: to let a VIP rank use gold text, give it `wp.color.text.orange`.

## Bypass

| Permission | Default | Description |
|---|---|---|
| `wp.bypass.restrictions` | op | Create waypoints in blocked worlds and regions |
| `wp.bypass.cost` | op | Never pay costs |

## Admin

| Permission | Default | Description |
|---|---|---|
| `wp.admin` | op | Every admin permission below |
| `wp.admin.help` | op | `/wp admin help` |
| `wp.admin.list` | op | `/wp admin list` |
| `wp.admin.menu` | op | `/wp admin menu` |
| `wp.admin.info` | op | `/wp admin info` |
| `wp.admin.tp` | op | `/wp admin tp`, to any world, never charged |
| `wp.admin.create` | op | `/wp admin create` |
| `wp.admin.rename` | op | `/wp admin rename` |
| `wp.admin.color` | op | `/wp admin color` |
| `wp.admin.delete` | op | `/wp admin delete` |
| `wp.admin.clear` | op | `/wp admin clear` |
| `wp.admin.restart` | op | `/wp restart` |
| `wp.admin.update` | op | Get a message on join when a new version is available |
