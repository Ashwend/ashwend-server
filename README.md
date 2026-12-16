# Ashwend dedicated server

Run your own server for [Ashwend](https://store.steampowered.com/app/4985910), a
multiplayer survival game on Steam. Your server shows up in the in-game server
browser, under Community, and in Steam's, and players join it with their own
copy of the game.

This repository holds the server's documentation and a ready-made compose file.
The server itself ships as a container image:

```
ghcr.io/ashwend/ashwend-server
```

Every server release is listed under [Releases](../../releases) with the tags it
published.

## What you need

- **A Linux x86-64 machine with Docker**, or a game panel (see
  [Game panels](#game-panels-pterodactyl-pelican)). ARM machines (a Raspberry Pi,
  Hetzner's CAX line, AWS Graviton) cannot run it: Steam's server library
  exists for x86-64 only.
- **Two UDP ports reachable from the internet: 7777 and 27016.** See
  [Ports](#ports).
- **Outbound internet access**, so the server can sign in to Steam and check
  each player's ticket.
- **Memory:** an empty server uses about 250 MB, and each player online adds
  about 3.5 MB on top of what the world's bases take: 2 GB is enough for 100
  players, 4 GB for 300.
- **A fast CPU core** matters more than many of them: two cores carry a
  server of fifty, and [Running a busy server](docs/performance.md) says what
  a hundred players or more need, from the machine and from its settings.

## Quick start

```bash
mkdir -p ashwend/data && cd ashwend
docker run -d --name ashwend --restart unless-stopped --stop-timeout 30 \
  -p 7777:7777/udp -p 27016:27016/udp \
  -e ASHWEND_SERVER_NAME="My Ashwend Server" \
  -e ASHWEND_ADMINS="<your SteamID64>" \
  -v "$PWD/data:/data" \
  ghcr.io/ashwend/ashwend-server:beta
```

Or download [`docker-compose.yml`](docker-compose.yml) into the folder, set the
server name and your SteamID64 in it, and run `docker compose up -d`.

The first start generates a new world, which takes a few seconds. Follow the log
with `docker logs -f ashwend` (or `docker compose logs -f`). When it prints
`Lightyear game server listening on 0.0.0.0:7777`, players can join.

Your SteamID64 is the 17-digit number starting `7656119` on your Steam profile
page. Putting it in `ASHWEND_ADMINS` gives you the in-game admin panel (see
[Administration](docs/administration.md)).

## Game panels (Pterodactyl, Pelican)

Hosts running Pterodactyl, Pelican or a panel built on them can use the egg in
[`pterodactyl/egg-ashwend.json`](pterodactyl/egg-ashwend.json). Import it in the
panel's admin area (Eggs, Import), either by uploading the file or from this
link:

```
https://raw.githubusercontent.com/Ashwend/ashwend-server/main/pterodactyl/egg-ashwend.json
```

Then create a server with the Ashwend egg and give it **two allocations**: the
primary one is the game port players connect to, and the second is Steam's query
port. Set the server's **Steam Query Port** setting to the second allocation's
number, or the server runs but is not listed. On a shared IP address this is
always needed, since 27016 is rarely yours: see
[Game panels and shared IP addresses](docs/game-panels.md), which also covers
what hosting providers can set up for their customers.

## Choosing a version

A server only admits players on **exactly** its own version. Players get their
version from Steam, so run the tag that matches the Steam branch your players
are on:

| Tag | What it runs |
| --- | --- |
| `beta` | The build on Steam's `beta` branch. |
| `latest` | The build on Steam's default branch, once the game is released. |
| `0.29` | The newest release in one line (production releases only). |
| `0.29.0-beta.1` | One exact build, for when you want to choose when to update. |

Until the game's store release, the default branch carries the beta as well, so
**run `beta`**. The server browser shows players whose version differs from
yours a "needs x.y.z" badge on your server instead of letting them fail to
connect.

## Ports

Both ports are UDP, and both need to reach the server:

| Port | What it is |
| --- | --- |
| 7777 | Game traffic. This is what players connect to. |
| 27016 | Steam's server browser query port. |

Forwarding only 7777 gives you a server that works for anyone who types your
address into **Direct connect**, but never appears in the server list, because
Steam cannot query it. That is the most common setup mistake. On a game panel or
a shared IP, the query port is a second port allocated to your server rather
than 27016 ([Game panels](docs/game-panels.md)).

## Updating

When a new version reaches Steam, update the server with it:

```bash
docker pull ghcr.io/ashwend/ashwend-server:beta
docker stop ashwend && docker rm ashwend
# then the same `docker run` as above
```

With compose: `docker compose pull && docker compose up -d`.

Update when your players' Steam client does, not before: a server on a newer
version than your players turns them away until Steam updates them.

## Stopping and backups

`docker stop ashwend` (or `docker compose stop`) saves the world before the
server exits. Give it the time to: the commands above allow 30 seconds. The
world is also saved automatically every 30 minutes, so only a crash or a forced
kill loses play, and at most that much.

Everything the server keeps is in the `data` folder: the world, the ban list and
the moderation log. Back up that folder and you have backed up the server.

## Licence

Running Ashwend servers is free, for yourself, for a community or as a hosting
company, under [the server licence](LICENSE.md). In short: do not sell anything
that changes how the game plays, do not call your server official, and you
answer for your server and for the data it keeps about its players.

## More

- [Configuration](docs/configuration.md): every setting, Steam login tokens, LAN
  servers.
- [Administration](docs/administration.md): admins, kicks and bans, the files in
  `data`.
- [The wipe cycle](docs/wipe-cycle.md): every world ends after 30 days and a new
  one begins.
- [Game panels and shared IP addresses](docs/game-panels.md): the second port a
  panel server needs, for renters and for hosting providers.
- [Running a busy server](docs/performance.md): choosing the machine, the
  system settings that matter with a hundred players or more, and how to tell
  whether the server is keeping up.
- [Troubleshooting](docs/troubleshooting.md): a server missing from the list,
  players turned away, what the server connects to.
