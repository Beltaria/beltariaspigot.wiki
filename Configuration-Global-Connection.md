# `connection`

Logins, proxies and abusive packet traffic.

13 options. Part of the [configuration reference](Configuration).

*Generated from the server sources - do not edit by hand.* Edits are overwritten on the next publish; change the `@Comment` on the field instead.


### `connection.proxyOnlineMode`

`boolean`, default `true`

Instructs the server how to handle player UUIDs and data when behind a proxy. Set to
match your proxy's online-mode setting.


### `connection.validateUsernames`

`boolean`, default `false`

Reject logins whose username is not a valid Minecraft name (letters, digits,
underscore, 1-16 chars). Protects offline/proxy servers from crafted usernames that
break scoreboards/teams or corrupt username-keyed files. Disable if you use Floodgate/
Geyser or another system that permits non-standard usernames.
Default: false (vanilla behaviour)


### `connection.keepAliveTimeoutSeconds`

`integer`, default `0`

Disconnect a player who has not answered a keep-alive packet within this many
seconds. Without it the only backstop is netty's 30s read timeout, so a dead
connection can linger as a ghost combat target. Keep this generous: 1.8 clients
behind proxies or ViaRewind can be slow to answer, and too low a value kicks
legitimate players. 0 disables the check (default, vanilla behaviour).


### `connection.unwritableTimeoutSeconds`

`integer`, default `60`

Disconnect a connection whose outbound buffer has been over netty's high-water
mark for this many seconds - a client that keeps sending but has stopped reading.
Nothing else bounds what such a connection makes the server hold: every chunk and
entity packet addressed to it accumulates in memory, several megabytes a second
for a moving player, for as long as the socket stays open. The clock restarts
whenever the buffer reaches a new low, but the server cannot see a client reading
what its own operating system has already received: a healthy client on a slow link
shows no progress for as long as that takes. Measured on a join's chunk burst: at
0.5 Mbit/s 15 closed it after 14 s, 60 kept it (and 0.25 Mbit/s) for the whole
download. Keep this at 60 or more.
0 disables the check (vanilla behaviour).


### `connection.pauseChunkSendsWhileUnwritable`

`boolean`, default `false`

Hold back the chunks queued for a player while their connection is over netty's
high-water mark, and resume when it drains. A join or a teleport queues 8-17 MB of
chunk packets; a client that stops reading made the server keep all of it in direct
memory until unwritableTimeoutSeconds: 100 such bots filled the 1.6 GB direct-memory
cap of a 1536M server in 7 seconds, and every connection's next allocation failed
(players kicked with OutOfDirectMemoryError). A client that reads gets the same
chunks in the same order, paced by its own link.
Default: false (vanilla behaviour)


### `connection.sendArrivalChunkFirst`

`boolean`, default `false`

Send a joining player the chunk they stand in before their position. Vanilla sends the
position first and the chunks on the player's next ticks; the 1.8 client starts its
world on the position, and while the chunk under it is missing it lowers the player
0.1 block a tick down to y=0. A player who logged out standing on bedrock is then inside
it when the chunk lands, and the client's collision ignores a block the player is
already in: on a single bedrock layer, measured, the client fell into the void. With
this on, the arrival chunk is loaded before the player joins the chunk map, so it is
queued at once, and it leaves through the usual chunk send just before the position.
Joins only (a proxy server switch is a join here); respawns and teleports unchanged.
Default: false (vanilla behaviour)


### `connection.boundAsyncChat`

`boolean`, default `false`

Count a chat message against the spam limit when it arrives, and run asynchronous
chat on a pool of asyncChatThreads threads. Spigot gives every non-command chat message
its own thread from an unbounded pool and tests the spam limit only once the message
has run, so a burst written at once is processed whole before the kick: 60 bots took
the server past 4,700 chat threads, the next thread could not be created and the
server stopped. With this on, the same +20 per message and the same limit decide, but
at arrival. One difference: the message over the limit is dropped, where vanilla shows
it before the kick; so is chat that arrives while the kick is on its way. A plugin that
cancels the kick keeps the player, who chats again once under the limit.
Default: false (vanilla behaviour)


### `connection.asyncChatThreads`

`integer`, default `16`

With boundAsyncChat: the threads of the asynchronous chat pool (read once, at the
first message; a change needs a restart). Messages beyond them wait their turn.
Default: 16


### `connection.coalesceMainThreadWrites`

`boolean`, default `true`

Send what the main thread writes to a player in one batch per connection: the
packets of a tick, of each batch of packets handled between ticks, leave together with
one flush at the end of the batch instead of one network write each. Same packets,
same order; keep-alives, kicks, transactions, teleports, explosions and a player's own
knockback still leave at once. Saves a thread wakeup and a send() per packet.
false sends each packet as it is written.


### `connection.logPlayerIpAddresses`

`boolean`, default `true`

Whether player IP addresses should be logged by the server. This does not impact
the ability of plugins to log the IP addresses of players.


### `connection.tabSpamIncrement`

`integer`, default `10`

### `connection.tabSpamLimit`

`integer`, default `500`

### `connection.packetLimiter`

`PacketLimiterConfig`, default `-`

Limits incoming packets from players. See Paper's documentation for more info:
https://docs.papermc.io/paper/reference/paper-global-configuration#packet-limiter
(note that "max-packet-rate" is renamed to "maxPacketRate")
PacketPlayInWindowClick is also limited by default, to 150/s averaged over 4s, dropping
the excess without kicking - far above any client or inventory-sorting mod, and only
there to stop a click flood being answered with a full window resend each time. This
default deviates from vanilla (no limit). It is added once to a file written before it
existed; set its maxPacketRate to 0 to turn it off.
maxPacketRate is packets per second averaged over the interval, not a count per interval.
