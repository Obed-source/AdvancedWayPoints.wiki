# Sharing

`/wp share <id> <player>`, or the *Share* button in the edit menu, sends an online player a request in chat with **[Accept]** and **[Decline]** buttons.

- If they accept, they get their own copy, visible right away.
- The copy is independent. Renaming or deleting it doesn't change the original.
- The sender pays the share cost, if there is one.

## Options

```yaml
share:
  enabled: true
  request-timeout-seconds: 60
  respect-target-limit: true
```

| Option | Default | Description |
|---|---|---|
| `share.enabled` | `true` | Sharing of normal waypoints |
| `share.request-timeout-seconds` | `60` | Seconds before an unanswered request expires |
| `share.respect-target-limit` | `true` | Refuse the share when the receiver reached their waypoint limit |
| `death-waypoint.share.enabled` | `false` | Sharing of death waypoints, separate switch |

Players need `wp.share`.

## Costs

`costs.share` sets the cost of sharing a normal waypoint, and `death-waypoint.costs.share` the cost of sharing a death waypoint. See [Economy and Costs](Economy-and-Costs).

## For developers

`WaypointShareEvent` is fired before the copy is given and can be cancelled. See [Developer API](Developer-API).
