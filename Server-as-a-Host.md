This page documents various flows and steps you should take to implement Server-as-a-Host (SaaH) yourself.

> Note that this assumes you've implemented _host logic_, which is a much more in-depth and complex topic.

### Acting Hosts
In SaaH, there are no "functional hosts". That is, the server handles all of the logic for the game as a client host might do. However, it does allow for _acting hosts_ to make changes to the game while in the lobby, i.e., change settings and start the game.

The general idea behind SaaH is to keep these acting hosts from completing host behaviour; for example, when a player sabotages a system, the host takes over the countdown and handling of that system.

Note that acting hosts are entirely a server-side concept; as far as acting hosts are concerned, they _are_ the host of the game, and no one else.

### Setting the server as the host
You can tell clients that the server is the host by simply sending a `JoinGameMessage` and a `LeaveGameMessage

### Setting acting hosts
When nothing that requires host behaviour is happening, the server is safe to set clients as being acting hosts.

### Joining players
When players join, the host performs various different things; such as spawning the player and handling their cosmetic updates. Of course, this would be a problem with acting hosts who think that they're the host as they'd try to spawn the player at the same time as the server, causing desync.



### Leaving players

### Starting the game

### Partial SaaH

### Acting Hosts

### Getting host settings