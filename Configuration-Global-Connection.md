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

### `connection.keepAliveTimeoutSeconds`

`integer`, default `0`

### `connection.unwritableTimeoutSeconds`

`integer`, default `60`

### `connection.pauseChunkSendsWhileUnwritable`

`boolean`, default `false`

### `connection.sendArrivalChunkFirst`

`boolean`, default `false`

### `connection.boundAsyncChat`

`boolean`, default `false`

### `connection.asyncChatThreads`

`integer`, default `16`

### `connection.coalesceMainThreadWrites`

`boolean`, default `true`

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
