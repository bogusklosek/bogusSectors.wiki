A channel connects your plugin on every sector. The backend relays the messages, so you don't need Redis or a master server of your own.

```java
SectorChannel<String> announcements = sectors.registerChannel(
        SectorsKey.of(this, "announcements"),
        DataCodec.STRING,
        (fromSector, text) -> Bukkit.broadcast(Component.text(text)));

// in a command, on whichever sector it runs
Bukkit.broadcast(Component.text(text));
announcements.sendToAll(text);
```

`sendToAll` goes to every other sector, not back to the sender. `sendTo(sectorId, message)` goes to one sector. Both work from any thread.

The handler gets the id of the sector that sent the message, and runs on the server thread. If it throws, the exception is logged. A sector that never registered the channel drops its messages.

Delivery is best effort:

- `sendToAll` and `sendTo` return false when nothing was sent, because the backend is unreachable or the connection to it is backed up.
- A sector that is down or too slow to keep up misses the message. Nothing retries it.
- An encoded message can be at most 64 KiB. A bigger one throws `IllegalArgumentException`.

So don't use a channel for anything that must not get lost, like money. Keep that in your own database or in [player data](Player-Data), and use the channel to tell other sectors that something changed.
