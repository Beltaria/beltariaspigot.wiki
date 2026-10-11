# `connection`

Logins, proxies and abusive packet traffic.

9 options. Part of the [configuration reference](Configuration).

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
