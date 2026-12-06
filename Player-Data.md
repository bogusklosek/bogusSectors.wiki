Player data is your plugin's data about a player that goes with them to every sector and is saved with the rest of their state on the backend. You don't need your own database or a master server for it.

## Keys

Every piece of data has a `SectorsKey`. Make it from your plugin, so the namespace is your plugin name in lowercase and two plugins never collide:

```java
SectorsKey key = SectorsKey.of(this, "kills");   // "myplugin:kills"
```

A namespace may hold `a-z`, `0-9`, `.`, `_` and `-`. The value may also hold `/`. Anything else throws `IllegalArgumentException`.

## Codecs

A `DataCodec` turns your value into bytes and back. `DataCodec.STRING` (UTF-8) and `DataCodec.INT` come with the api. For anything else use `DataCodec.of(encoder, decoder)`, or implement the interface.

Saved data outlives your plugin version, and during a rollout two sectors can run different versions. Pick a format a newer version can still read: protobuf, or a version byte in front of your own format.

## Registering and using it

```java
PlayerDataKey<Integer> kills = sectors.registerPlayerData(SectorsKey.of(this, "kills"), DataCodec.INT);

@EventHandler
public void onDeath(PlayerDeathEvent event) {
    Player killer = event.getEntity().getKiller();
    if (killer == null) return;
    Integer current = kills.get(killer);
    kills.set(killer, current == null ? 1 : current + 1);
}
```

Register each key once, in `onEnable`. A second registration of the same key throws `IllegalStateException`.

`get` and `set` work from any thread, from the player's `PlayerJoinEvent` until their `PlayerQuitEvent`. `set(player, null)` removes the value.

A few rules:

- Store immutable values. `get` hands you the instance it holds, and only `set` records a change.
- An encoded value can be at most 64 KiB. A bigger one throws `IllegalArgumentException`.
- `set` throws `IllegalStateException` when the player isn't on this sector.
- A change made while the player is being transferred, after their state already left this sector, is lost.
