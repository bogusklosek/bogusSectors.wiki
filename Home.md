Sectors splits one Minecraft world across several Paper servers, one per sector. These pages are for people writing their own Paper plugins on top of it: finding out which sector holds a point, moving players between sectors, keeping data on a player wherever they go, and sending messages to the other sectors.

All of it goes through the `api` module. The Sectors plugin ships it, so your plugin only compiles against it.

- [Installation](Installation): the Gradle setup and how to get the service
- [Sectors and Teleports](Sectors-and-Teleports): looking up sectors and players, teleporting across them
- [Player Data](Player-Data): data that travels with the player
- [Arrival Actions and Events](Arrival-Actions-and-Events): doing something when a player leaves or arrives
- [Sector Channels](Sector-Channels): messages between sectors

The API exists for Paper only. The Velocity proxy and the backend have none.
