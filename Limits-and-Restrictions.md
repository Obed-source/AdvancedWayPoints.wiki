# Limits and Restrictions

## Waypoint limit

| Setting | Effect |
|---|---|
| `waypoints.default-limit: 3` | Limit for players without any `wp.limit.<n>` permission |
| `wp.limit.<n>` | Limit of `n` waypoints. If a player has several, the highest applies |
| `wp.limit.unlimited` | No limit |

Example with LuckPerms:

```
/lp group default permission set wp.limit.5
/lp group vip permission set wp.limit.20
```

Death waypoints don't use a slot unless `death-waypoint.counts-toward-limit` is `true`.

## Worlds

```yaml
restrictions:
  worlds:
    mode: blacklist   # disabled, whitelist or blacklist
    list: []
```

| Mode | Waypoints can be created |
|---|---|
| `disabled` | In every world |
| `whitelist` | Only in the listed worlds |
| `blacklist` | In every world except the listed ones |

## WorldGuard regions

Only used when WorldGuard is installed.

```yaml
restrictions:
  regions:
    mode: disabled    # disabled, whitelist or blacklist
    list: []          # "region" or "world:region"
```

Example: no waypoints at spawn:

```yaml
restrictions:
  regions:
    mode: blacklist
    list:
      - "world:spawn"
```

Players get a message when a spot is not allowed. `wp.bypass.restrictions` ignores world and region rules.

Death waypoints have their own world and region rules, see [Death Waypoints](Death-Waypoints#where-they-are-created).

## Names

```yaml
waypoints:
  name:
    max-length: 32
    allowed-characters: '\p{L}\p{N} '
```

| Option | Default | Description |
|---|---|---|
| `max-length` | `32` | Maximum length. Color codes are not counted |
| `allowed-characters` | `'\p{L}\p{N} '` | Allowed characters, as a regular expression character class. The default allows any letter (accents included), digits and spaces |

Players with `wp.name.format` can also use `&` color and format codes.
