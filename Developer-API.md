# Developer API

AdvancedWayPoints registers its API in Bukkit's `ServicesManager`.

## Setup

1. Add the AdvancedWayPoints jar to your project as a compile-only dependency, for example in Gradle:

   ```groovy
   dependencies {
       compileOnly files('libs/AdvancedWayPoints-1.0.0.jar')
   }
   ```

2. Add a soft dependency to your `plugin.yml`:

   ```yaml
   softdepend: [AdvancedWayPoints]
   ```

3. Get the API after AdvancedWayPoints is enabled:

   ```java
   AdvancedWaypointsAPI api = AdvancedWaypointsAPI.get();
   ```

`get()` throws `IllegalStateException` when AdvancedWayPoints is not enabled.

## Threads

Futures complete on a background thread. Switch back to the server thread (or the entity's region thread on Folia) before touching the world or players.

```java
api.getWaypoints(player.getUniqueId()).thenAccept(list ->
    Bukkit.getScheduler().runTask(myPlugin, () ->
        player.sendMessage("You have " + list.size() + " waypoints")));
```

## Methods

Package `io.github.obedsource.advancedwaypoints.api`.

| Method | Description |
|---|---|
| `CompletableFuture<List<Waypoint>> getWaypoints(UUID owner)` | Copies of every waypoint of a player, online or offline |
| `Optional<List<Waypoint>> getCachedWaypoints(UUID owner)` | Copies of an online player's waypoints, from memory. Empty when the player is not loaded |
| `CompletableFuture<Waypoint> createWaypoint(UUID owner, String name, Location location)` | Creates a waypoint. Name rules apply; limits, costs and region rules don't. Completes exceptionally when the name is invalid or the event was cancelled |
| `CompletableFuture<Boolean> deleteWaypoint(UUID owner, String code)` | Deletes a waypoint. `false` when it doesn't exist or the event was cancelled |
| `boolean showWaypoint(Player player, String code)` | Shows one of the player's waypoints (respects the view mode) |
| `boolean hideWaypoint(Player player, String code)` | Hides one of the player's waypoints from view |
| `void hideAll(Player player)` | Hides every waypoint of the player |
| `List<String> getVisibleWaypoints(Player player)` | IDs of the visible waypoints, in selection order |
| `int getLimit(Player player)` | Maximum waypoints the player may own |
| `OptionalDouble getDistance(Player player, String code)` | Distance in blocks, when both are in the same world |

## Waypoint

`Waypoint` objects returned by the API are copies. Changing them doesn't change the stored waypoint.

| Getter | Value |
|---|---|
| `getId()` | Database ID |
| `getOwner()` | Owner UUID |
| `getCode()` | Short ID used in commands |
| `getName()` | Name, with color codes |
| `getWorld()`, `getX()`, `getY()`, `getZ()` | Position |
| `getBlockX()`, `getBlockY()`, `getBlockZ()` | Block position |
| `toLocation()` | Bukkit `Location`, or `null` when the world is not loaded |
| `getTextColor()`, `getIcon()`, `getIconColor()`, `getBackgroundArgb()` | Look |
| `isFavorite()`, `getFavoriteAt()` | Favorite state and when it was marked |
| `getCreatedAt()` | Creation time, epoch milliseconds |
| `getType()`, `isDeath()` | `WaypointType.NORMAL` or `WaypointType.DEATH` |
| `getExpiresAt()`, `isExpired(long now)` | Expiry of death waypoints |

## Events

Package `io.github.obedsource.advancedwaypoints.api.event`. Every event extends `WaypointEvent`, which has `getWaypoint()`.

| Event | Cancellable | Fired when | Extra |
|---|---|---|---|
| `WaypointCreateEvent` | yes | Before a waypoint is created | |
| `WaypointDeleteEvent` | yes | Before a waypoint is deleted | |
| `WaypointShareEvent` | yes | Before a shared copy is given | `getTarget()`: receiver UUID |
| `WaypointUpdateEvent` | no | After a waypoint changes (`getWaypoint()` is the new state) | `getChange()`: `NAME`, `TEXT_COLOR`, `BACKGROUND_COLOR`, `ICON_COLOR`, `ICON`, `FAVORITE` |
| `WaypointVisibilityEvent` | no | When a waypoint is shown or hidden | `getPlayer()`, `isVisible()` |

### Example: block waypoints named "spawn"

```java
@EventHandler
public void onCreate(WaypointCreateEvent event) {
    if (event.getWaypoint().getName().equalsIgnoreCase("spawn")) {
        event.setCancelled(true);
    }
}
```

## Building from source

```
./gradlew build
```

The jar is written to `build/libs/`. Source code: [github.com/Obed-source/AdvancedWayPoints](https://github.com/Obed-source/AdvancedWayPoints).
