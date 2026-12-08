# C3 room server egg for Pelican

An egg for [Pelican Panel](https://pelican.dev) (and Pterodactyl) that runs
an online room server for C3, the unofficial Cossacks 3 remake. Players find
the room in the game's online list and play there.

The server runs the official image `ghcr.io/c3-unofficial-remake/c3-server`.

## Install

1. In the panel: **Admin → Eggs → Import**, and pick
   `egg-c3-room-server.json` (or paste its raw URL).
2. Create a server with this egg and one **UDP** allocation.
3. Fill in the variables:
   - **Hosting token**: the account hosting credential the room signs in with.
   - **Port**: the same number as the server's allocation.
   - **Public address**: the node's public IPv4, so players connect directly.
   - **Room name**, **Online name**, **Message of the day**: optional.
4. Give the server a Cossacks 3 install (the folder that holds `data/`):
   - upload it into `game/` in the server's files, or
   - add a host mount in **Admin → Mounts** and set **Game folder** to the
     mount's path inside the container.
5. Start it. The console shows `Hosted room '…'` once the room is up.

Workshop addons: mount the Cossacks 3 Workshop folder (`…/workshop/content/333420`)
and set **Workshop folders** to its path inside the container.

## Notes

- **Startup command:** the image has no shell and starts the server
  itself. The panel's startup command is shown for reference only, and every
  setting comes from the variables.
- **Port:** the image reads `C3_PORT`, not the panel's `SERVER_PORT`, so
  keep the **Port** variable equal to the allocation.
- **Stopping:** Stop ends a running match. To let a match finish first,
  create the drain file (`drain` in the server's files). The room then quits
  once nobody plays.
- **Data:** matches, addons, maps, logs and caches stay in the server's files.

## Versions

The image list has `latest` and pinned release tags. Online play needs the
exact same build as the players, so pick the tag of the current release.

Not approved by or affiliated with GSC Game World.
