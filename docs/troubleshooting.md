# Troubleshooting

Start with the log: `docker logs ashwend` (or `docker compose logs`).

## The server is not in the server list

- **UDP 27016 is not reachable.** Steam finds and lists servers through this
  port. Forward it as well as 7777, both UDP. A server reachable on 7777 alone
  works through Direct connect but is never listed.
- **On a game panel, the query port is not one of the server's allocations.**
  A panel only lets allocated ports through. Add a second port to the server and
  set Steam Query Port to its number ([Game panels](game-panels.md)).
- **The ports were remapped.** The server tells Steam the ports it listens on,
  so `-p 7778:7777/udp`-style mappings send players to the wrong place. Publish
  the same numbers on both sides (see [Configuration](configuration.md)).
- **No outbound internet.** The server signs in to Steam at start; without a
  route out it cannot be listed and cannot check players.
- **It is a `no-auth` server.** Those are never listed; join them with Direct
  connect.

## Players are turned away

A server admits only players on exactly its own version. If the browser shows
"needs x.y.z" on your server, you and your players are on different builds:

- Players on Steam's beta branch need the `beta` tag (or the matching version),
  players on the default branch need `latest`.
- After an update, Steam may take a while to reach every player. Pull the new
  image when your players have the new version.

A player told "Steam knows this server by another address than the one you
joined" came in by an address Steam does not know the server by. Steam ties each
player's sign-in to the address they joined, so another server cannot sign in as
them with it. Joining from the server list, or by the server's public address,
always matches. A proxy's or a DDoS shield's address does not, and neither does
any address when the server's own traffic out to Steam leaves by another
address than players reach it on. A LAN address is fine, and so is one in
`100.64.0.0/10`, the range Tailscale hands out.

## The server lags when it is busy

See [Running a busy server](performance.md): how to tell whether the machine
or its settings are the limit, and what to change.

## The server stops right after starting

- **`Failed to load module '~/.steam/sdkarm64/steamclient.so'`**: the machine is
  ARM. The server needs an x86-64 machine.
- **A `no-auth` server refuses to start**: it will not listen on all addresses
  unless `ASHWEND_ALLOW_UNAUTHENTICATED_LAN=1` is set. Read the warning in
  [Configuration](configuration.md) first.
- **An error about the wipe cycle's length**: `ASHWEND_WIPE_DAYS` differs from
  the saved world's. Remove the setting or start a new world (see
  [the wipe cycle](wipe-cycle.md)).

## What the server connects to

- **Steam**, always: to sign in, to check each player's ticket and to list the
  server.

Nothing else: no gameplay data and no crash reports leave it (a crash is
written to the server's log). Players connect to the server; the server does
not connect to them.
