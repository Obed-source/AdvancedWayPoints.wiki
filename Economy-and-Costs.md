# Economy and Costs

Creating, sharing and teleporting can cost money (Vault) or items from the player's inventory. Every cost is off by default.

- `wp.bypass.cost` skips every cost.
- Paid costs are never given back, not even when the waypoint is deleted.
- Money costs need Vault and an economy plugin. Without them, money costs are not charged.

## Format

```yaml
costs:
  create:
    enabled: false
    type: MONEY          # MONEY or ITEM
    money: 100.0         # used when type is MONEY
    item:                # used when type is ITEM
      material: DIAMOND
      amount: 1
      nbt-key: ""        # optional persistent data key, e.g. "myplugin:token"
      nbt-value: ""      # optional value the key must have (empty = any value)
      custom-model-data: 0   # optional, 0 = any
      name: ""           # optional display name the item must have (color codes allowed)
  share:
    enabled: false
    type: MONEY
    money: 50.0
    item: {material: DIAMOND, amount: 1, nbt-key: "", nbt-value: "", custom-model-data: 0, name: ""}
  teleport:
    enabled: false
    type: MONEY
    money: 25.0
    item: {material: ENDER_PEARL, amount: 1, nbt-key: "", nbt-value: "", custom-model-data: 0, name: ""}
```

Death waypoints have their own `teleport` and `share` costs under `death-waypoint.costs`, in the same format.

## Examples

Teleporting costs 2 ender pearls:

```yaml
costs:
  teleport:
    enabled: true
    type: ITEM
    item: {material: ENDER_PEARL, amount: 2, nbt-key: "", nbt-value: "", custom-model-data: 0, name: ""}
```

Creating a waypoint costs one custom token from another plugin, matched by its persistent data key:

```yaml
costs:
  create:
    enabled: true
    type: ITEM
    item: {material: PAPER, amount: 1, nbt-key: "myplugin:waypoint_token", nbt-value: "", custom-model-data: 0, name: ""}
```

## Showing the cost to players

Menu lore lines can show the cost with `{teleport_price}` and `{share_price}` (edit them in the language file, under `menu`). PlaceholderAPI also has `%awp_cost_<action>%`, see [PlaceholderAPI](PlaceholderAPI).
