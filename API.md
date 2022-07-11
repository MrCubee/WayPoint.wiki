# JAVA
If you want to interact with the plugin, you will have various events and courses available to help you.

## Interactions

### Get a player's waypoint.

Example:
```java
public WayPoint getPlayerWaypoint(final Player player, final String waypointName) {
    return WayPointStorage.getPlayerWayPoint(player, waypointName);
}
```
> The **Waypoint** class is extended Bukkit's Location class.
### Add a waypoint to the player.
Example:
```java
public void setPlayerWaypoint(Player player, String waypointName, Location waypointLocation) {
    WayPointStorage.addPlayerWaypoint(player, waypointName, waypointLocation);
}
```

### Deleted a player's waypoint.
Example:
```java
public WayPoint removePlayerWaypoint(final Player player, final String waypointName) {
    return WayPointStorage.removePlayerWaypoint(player, waypointName);
}
```

## Events

### PlayerStartGPSEvent
Call when the player turns on their GPS.

### PlayerStopGPSEvent
Call when the player turns off their GPS.

### PlayerCreateWaypointEvent
Call when the player creates a waypoint.

### PlayerRemoveWaypointEvent
Call when the player deletes a waypoint.

# Skript
If you want to interact with the plugin, you will have various events and courses available to help you.

## Interactions

### Get a player's waypoint.
```skript
get %player% waypoint[s]
```

### Add a waypoint to the player.
```skript
[add|set] %waypoint% to %player%
```

### Deleted a player's waypoint.
```skript
(remove|delete) %waypoint% from %player%
```
```skript
(remove|delete) %string% from %player%
```

## Events

### PlayerStartGPSEvent
Call when the player turns on their GPS.
```skript
on player start gps:
```

### PlayerStopGPSEvent
Call when the player turns off their GPS.
```skript
on player stop gps:
```

### PlayerCreateWaypointEvent
Call when the player creates a waypoint.
```skript
on player create waypoint:
```

### PlayerRemoveWaypointEvent
Call when the player deletes a waypoint.
```skript
on player remove waypoint:
```