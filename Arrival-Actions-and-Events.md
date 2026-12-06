There are two ways to hook into a transfer. Events tell you about every player that leaves or arrives. An arrival action is a piece of work that the code starting a teleport sends along with the player, to run on whatever sector they end up on.

## PlayerLeaveSectorEvent

Fired on the sector the player is leaving, on the server thread, before their state is captured. Cancel it and the player stays. You tell them why, the plugin says nothing.

```java
@EventHandler
public void onLeave(PlayerLeaveSectorEvent event) {
    if (combatTags.isTagged(event.getPlayer())) {
        event.setCancelled(true);
        event.getPlayer().sendActionBar(Component.text("You can't leave this sector during a fight."));
    }
}
```

After a cancel the player can't leave again for 2 seconds. Someone walking along the border fires the event once every 2 seconds, not on every move.

`getCause()` says how they're leaving: `MOVE` (over a border), `NETHER_PORTAL`, `END_PORTAL`, `END_GATEWAY`, `RESPAWN` (at a bed on another sector) or `PLUGIN` (a `teleport` call). Check it if you only want to block some of these.

## PlayerArriveSectorEvent

Fired on the new sector, inside the player's `PlayerJoinEvent` at `LOWEST` priority. By then their state and player data are applied and they stand where they arrived. `getFromSector()` gives the id of the sector they came from and `getCause()` the same cause as above.

A normal login through the proxy doesn't fire it. Only a transfer does.

```java
@EventHandler
public void onArrive(PlayerArriveSectorEvent event) {
    Sector here = Sectors.get().currentSector();
    event.getPlayer().sendActionBar(Component.text("Entered " + here.name()));
}
```

## Arrival actions

Use one when the code that starts the teleport knows what should happen afterwards. A warp command that greets the player at the warp, say, or a quest plugin that wants to open the next step for the player on the other side.

```java
ArrivalAction<String> welcome = sectors.registerArrivalAction(
        SectorsKey.of(this, "welcome"),
        DataCodec.STRING,
        (player, warpName) -> player.sendMessage(Component.text("Welcome to " + warpName)));

// later, in the warp command
sectors.teleport(player, warp.position(), welcome, warp.name());
```

The handler runs where the player ends up. After a teleport within the same sector, that's right after it. After a transfer it's the target sector, at the end of the join, after `PlayerArriveSectorEvent`. Because the target runs its own copy of the handler, register the action in `onEnable` on every sector.

The action runs at most once. It doesn't run when the teleport fails or the player never makes it to the target. The payload is encoded when you call `teleport` and can be at most 64 KiB.

If the handler throws, the exception is logged and the player stays online. If no plugin on the target registered the key, that's logged too and the player arrives without the action.

The handler runs during `PlayerJoinEvent`, so other plugins' join listeners run after it. A plugin that teleports everyone to spawn on join will move the player away again. Some things, like opening an inventory, also work better one tick later:

```java
(player, payload) -> Bukkit.getScheduler().runTask(this, () -> player.openInventory(menu(payload)))
```
