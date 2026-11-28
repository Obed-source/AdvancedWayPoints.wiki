# Floating Labels

Every visible waypoint is drawn as a Text Display label that faces the player, with the distance next to the name.

![Waypoint label](https://i.ibb.co/YTcv7xRj/awp-one-waypoint.jpg)

- Each label is shown only to its owner.
- Labels are visible through blocks and fully lit, even underground or at night.
- Far waypoints are drawn in their real direction at `max-render-distance` and grow so they stay readable.
- A waypoint in another world stays selected and shows up again when the player returns to that world.

## View modes

Players switch with `/wp mode` or the ender pearl / ender eye button in the menu.

| Mode | Behavior |
|---|---|
| One at a time | Showing a waypoint hides the previous one. Showing the same one again hides it |
| Accumulate | Every waypoint you show stays visible until you hide it |

![Accumulate mode](https://i.ibb.co/gMDZYKP8/awp-many-waypoints-same-time.jpg)

## Label text

```yaml
display:
  format: "{icon_color}{icon} {text_color}{name}{distance}"
```

| Placeholder | Value |
|---|---|
| `{icon}` | Symbol of the waypoint |
| `{icon_color}` | Color code of the icon |
| `{text_color}` | Color code of the name |
| `{name}` | Waypoint name |
| `{distance}` | Distance, formatted by `display.distance.format` |

### Distance

```yaml
display:
  distance:
    enabled: true
    format: " &7({distance})"   # {distance} inside is the raw value, e.g. 30m
    meters: "{value}m"
    kilometers: "{value}km"
    kilometers-from: 1000        # use km from this many blocks
```

## Size and range

| Option | Default | Description |
|---|---|---|
| `display.scale.base` | `1.0` | Base size of the label |
| `display.scale.grow-with-distance` | `true` | Grow far labels so they stay readable |
| `display.scale.reference-distance` | `12.0` | Distance where the label has its base size |
| `display.scale.max` | `4.0` | Largest size a label can reach |
| `display.max-render-distance` | `28.0` | Far waypoints are drawn at this distance, in their direction. Keep it below the entity tracking range in `spigot.yml`; 28 is safe on every server |
| `display.hide-within` | `0.0` | Hide the label when closer than this (0 = never) |
| `display.height-offset` | `1.5` | Height above the saved position |

## Look and movement

| Option | Default | Description |
|---|---|---|
| `display.see-through` | `true` | Visible through blocks |
| `display.text-shadow` | `true` | Text shadow |
| `display.full-bright` | `true` | Always fully lit |
| `display.line-width` | `200` | Maximum line width before wrapping |
| `display.text-opacity` | `255` | Text opacity, 0 to 255 |
| `display.update-interval-ticks` | `1` | How often labels follow the player (1 = smoothest, 2 to 4 recommended on busy servers) |
| `display.smooth-movement-ticks` | `1` | Interpolation between updates (Minecraft 1.20.2+) |
| `waypoints.background-alpha` | `160` | Background opacity, 0 (transparent) to 255 (solid) |

## Icons and colors

New waypoints get an icon and colors from these options:

| Option | Default | Description |
|---|---|---|
| `waypoints.icons` | 30 symbols | Icons players can pick. Most color emoji show as a box in the Minecraft font, prefer plain symbols |
| `waypoints.default-icon` | `•` | Icon used when `random-icon` is false |
| `waypoints.random-icon` | `true` | Random icon on creation |
| `waypoints.default-icon-without-permission` | `false` | Players without `wp.icon` always get `default-icon` |
| `waypoints.random-icon-color` | `true` | Random icon color on creation |
| `waypoints.random-text-color` | `false` | Random text color on creation |
| `waypoints.default-text-color` | `white` | Default text color |
| `waypoints.default-icon-color` | `white` | Default icon color |
| `waypoints.default-background-color` | `black` | Default background color |

Colors are defined in the `colors:` section. Each entry has a hex value and the dye shown in the picker:

```yaml
colors:
  red: {hex: "#FF5555", material: RED_DYE}
```

Add your own entries to offer more colors. The name players see comes from `colors.<key>` in the language file.
