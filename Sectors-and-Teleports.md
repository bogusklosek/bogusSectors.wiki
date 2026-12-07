## Looking up sectors

```java
Sector here = sectors.currentSector();
Sector spawn = sectors.sector("spawn");
Sector there = sectors.sectorAt(WorldType.OVERWORLD, 1200, -340);
List<Sector> all = sectors.sectors();
```

`currentSector()` is this server, with the player count and MSPT of this moment. The others come from the list the backend sent up to 5 seconds ago, so their numbers can lag a little.

`sector(id)` and `sectorAt(world, x, z)` return null when no active sector matches. A `Sector` carries its id, name, type, world, bounds, spawn, online and max players, and MSPT. `full()` is true once every slot is taken, and a full sector turns players away until someone leaves.

## Teleporting

```java
SectorPosition target = new SectorPosition(WorldType.NETHER, 250.5, 70, -80.5, 0f, 0f);
sectors.teleport(player, target).thenAccept(result -> {
    if (result == TeleportResult.TARGET_FULL) {
        player.sendMessage(Component.text("That sector is full."));
    }
});
```

If the position lies in this sector, it's a normal Paper teleport. Otherwise the player is transferred to the sector that holds it, in any world. They land on the nearest point outside that sector's border trigger zone, and the usual transfer cooldown applies, the same as walking over a border.

Call it on the server thread. The future completes there too. It fails only when the backend took the transfer but its outcome is unknown. The player is kicked then, because the proxy may still move them.

| Result | Meaning |
| --- | --- |
| `TELEPORTED` | The position was in this sector and the player stands there. |
| `TRANSFERRED` | The player is on the way to the other sector and leaves this server shortly. |
| `CANCELLED` | A plugin cancelled the teleport or the player's departure. |
| `NO_SECTOR` | No active sector holds the position, or the one that holds it went down. |
| `TARGET_FULL` | The target sector is full. |
| `ON_COOLDOWN` | The player crossed into this sector moments ago. |
| `ALREADY_TRANSFERRING` | The player is already being moved, or their last save hasn't reached the backend yet. |
| `UNAVAILABLE` | The backend or the proxy can't be reached. Try again later. |

To run code on the player once they get there, pass an arrival action: see [Arrival Actions and Events](Arrival-Actions-and-Events).

## Finding a player

```java
sectors.findPlayer("Notch").thenAccept(found -> {
    if (found == null) {
        sender.sendMessage(Component.text("Notch isn't online."));
        return;
    }
    sender.sendMessage(Component.text("Notch is on " + found.sectorId() + "."));
});
```

`findPlayer` takes a UUID or a name, and the name doesn't have to match case. You get a `NetworkPlayer` with the player's id, name and sector id, or null when they're on no sector. Someone still connecting to their first sector counts as not online.

The proxy answers it, so every call goes through the backend and back. Call it from any thread. The future completes on the server thread, and it fails when the backend or the proxy can't be reached.

## Is the player leaving?

`sectors.isTransferring(player)` is true from the moment a player starts leaving for another sector until they quit this server, or until the transfer is refused and they stay. Check it before you start something that needs the player to stay, like opening a menu. Server thread only.
