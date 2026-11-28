# FAQ

### The label doesn't appear far away

Labels are drawn at `display.max-render-distance` (28 by default) in the waypoint's direction, because clients only render entities near them. If you raised it, keep it below the entity tracking range in `spigot.yml`.

### Can other players see my waypoints?

No. Each label is shown only to its owner. To give a waypoint to someone, use `/wp share <id> <player>`.

### The icon shows as a box

The Minecraft font doesn't include most color emoji. Use plain symbols like the ones in `waypoints.icons`.

### The anvil doesn't open when renaming

Anvil input needs Paper, Purpur, Folia or Spigot 1.21+. On other servers the plugin uses the next method (sign, command, chat). You can also set `input.type` yourself, see [Menus](Menus#typing-text-from-a-menu).

### Money costs are not charged

Money costs need Vault and an economy plugin. Also check that the action has `enabled: true` under `costs` and that the player doesn't have `wp.bypass.cost` (ops have it by default).

### Players can't teleport

`wp.teleport` and `wp.teleport.death` are op-only by default. Give them to your groups. Teleporting to another world also needs `wp.teleport.crossworld`.

### Players can't use some colors

Only the default colors are allowed without permission. Give `wp.color.<text|icon|background>.<color>` for the others, see [Permissions](Permissions#colors-and-names).

### How do I limit waypoints per rank?

Give `wp.limit.<n>` to each group. The highest one applies. See [Limits and Restrictions](Limits-and-Restrictions#waypoint-limit).

### Will updating reset my configuration?

No. New options are added and your values are kept. See [Updates](Updates#your-files-are-kept).

### Where is the data stored?

In `plugins/AdvancedWayPoints/waypoints.db` (SQLite). Back it up together with the rest of the plugin folder.

### I need help

Join the [Discord](https://discord.gg/Gwwqu9c4rz).
