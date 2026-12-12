# Home Lab Infrastructure

A small home lab built from repurposed hardware. The primary server provides Minecraft hosting, network file storage, and media streaming through Jellyfin. The environment runs Ubuntu with CasaOS and Docker.

## Overview

### Primary Server

**Hardware:** HP ProDesk
**Purpose:** Home Server / NAS / Minecraft Server / Jellyfin Media Server

| Component      | Specification                 |
| -------------- | ----------------------------- |
| CPU            | Intel Core i5-4590 @ 3.30 GHz |
| CPU cores      | 4 cores / 4 threads           |
| RAM            | 16 GB DDR3                    |
| System storage | 128 GB SSD                    |
| Data storage   | 1 TB HDD                      |
| Network        | Ethernet                      |
| OS             | Ubuntu                        |
| Management     | SSH + CasaOS                  |
| Containers     | Docker                        |

### Services

Currently hosted services:

* Minecraft Java Edition server (Paper, running in a Docker container)
* Network file sharing / NAS
* Jellyfin media server
* CasaOS management dashboard
* AdGuard Home

Currently disabled (plugins removed, can be re-added later):

* Minecraft Bedrock crossplay (Geyser / Floodgate)
* BlueMap web map
* Multi-version client support (ViaVersion / ViaBackwards)

---

# 1. Operating System

Ubuntu was installed on the 128 GB SSD.

The 1 TB HDD is used primarily for data storage.

The general storage layout is:

```text
SSD
└── Ubuntu / system files

HDD
└── /mnt/storage
    ├── Media
    │   ├── Movies
    │   ├── Shows
    │   └── Music
    ├── Shared          (SMB network share)
    └── Minecraft
        └── data        (mounted into the Minecraft container as /data)
```

The separation between the system drive and data drive allows the operating system to be reinstalled without unnecessarily affecting the media and Minecraft data.

---

# 2. Storage

The 1 TB HDD was formatted as EXT4 and mounted at:

```text
/mnt/storage
```

The storage drive is intended for:

* Media
* Minecraft server files
* Network file storage
* Other future server data

The server's SSD is reserved primarily for Ubuntu and system files.

## Storage Troubleshooting

The final configuration uses:

```text
/mnt/storage
```

as the persistent storage location.

When troubleshooting mounts, useful commands include:

```bash
lsblk -f
```

```bash
df -h
```

```bash
mount
```

```bash
sudo mount -a
```

After modifying `/etc/fstab`, systemd may need to be reloaded:

```bash
sudo systemctl daemon-reload
```

---

# 3. Network File Sharing / NAS

A network share was created on the server so other computers on the local network can access files.

The share requires authentication rather than unrestricted guest access.

This allows Windows computers to access the server's storage through the network.

General workflow:

```text
Windows PC
    |
    | SMB
    v
Ubuntu Server
    |
    v
/mnt/storage/Shared
```

The NAS is primarily intended for:

* Moving files between computers
* Storing media
* Accessing server files from Windows
* Managing the media library

---

# 4. SSH

SSH was enabled on the Ubuntu server for remote administration.

This allows the server to be managed without connecting a monitor and keyboard.

Typical connection:

```bash
ssh <username>@<SERVER_IP>
```

SSH is used for:

* Installing software
* Managing services
* Editing configuration files
* Managing the Minecraft container
* Troubleshooting
* General Linux administration

---

# 5. CasaOS

CasaOS was installed to provide a web-based management interface for the server.

CasaOS makes it easier to:

* Manage Docker applications
* View storage
* Monitor the server
* Install applications
* Manage containers

Docker's data directory was moved from the default location to the server's storage drive.

The Docker data location was configured so application data could use the larger 1 TB HDD.

After changing Docker's storage configuration, Docker needed to be restarted before the change became active.

---

# 6. Minecraft Server

The server hosts a Minecraft Java Edition server using Paper, running as a Docker container on CasaOS.

The container uses the `itzg/minecraft-server` image, which is configured through environment variables in a compose file.

### Server software

* Paper (latest version, updated automatically; see Section 11)
* WorldEdit (installed through the container, see "Plugins" below)

The Minecraft server is accessible from both the local network and the Internet.

## Container Configuration

The container was installed in CasaOS using "Install a customized app" and a compose file.

Current configuration:

```yaml
services:
  minecraft:
    image: itzg/minecraft-server:latest
    container_name: minecraft
    restart: unless-stopped
    stdin_open: true
    tty: true
    ports:
      - "25565:25565"        # Java
      # - "19132:19132/udp"  # Bedrock/Geyser (only needed if Geyser is re-added)
      # - "8100:8100"        # BlueMap (only needed if BlueMap is re-added)
    environment:
      EULA: "TRUE"
      TYPE: "PAPER"
      VERSION: "LATEST"
      MEMORY: "4G"
      TZ: "America/New_York"
      MODRINTH_PROJECTS: "worldedit"
    volumes:
      - /mnt/storage/Minecraft/data:/data
```

Key points:

| Setting                  | Purpose                                                              |
| ------------------------ | -------------------------------------------------------------------- |
| `TYPE: PAPER`            | Runs Paper instead of vanilla                                        |
| `VERSION: LATEST`        | Checks for the newest Paper build every time the container starts    |
| `MEMORY: 4G`             | Java heap size for the server                                        |
| `MODRINTH_PROJECTS`      | Plugins the container downloads and keeps updated on each start      |
| `restart: unless-stopped`| The server starts automatically at boot; no manual start script      |
| Volume mount             | Host `/mnt/storage/Minecraft/data` appears as `/data` in the container |

All Minecraft files (world folders, `server.properties`, `plugins/`, `ops.json`, `whitelist.json`) live in:

```text
/mnt/storage/Minecraft/data
```

The container runs as UID 1000, so files in this folder must be owned by UID 1000:

```bash
sudo chown -R 1000:1000 /mnt/storage/Minecraft/data
```

Because the image can overwrite `server.properties` on restart, server settings should be changed through environment variables in the compose file where possible.

## Managing the Server

The old `start.sh` script is no longer used. The container starts automatically.

Useful commands:

```bash
docker logs -f minecraft        # View live logs
docker stop minecraft           # Stop (saves the world cleanly)
docker start minecraft          # Start
docker restart -t 60 minecraft  # Restart, allowing 60 seconds to save
```

### Operator / console access

Run console commands with `rcon-cli`:

```bash
docker exec -i minecraft rcon-cli
```

Then type commands such as:

```text
op <MinecraftUsername>
```

Or run a single command directly:

```bash
docker exec minecraft rcon-cli op <MinecraftUsername>
```

Alternatively, attach to the console with `docker attach minecraft`. Detach with `Ctrl+P` then `Ctrl+Q`. Do not use `Ctrl+C`, since it can stop the container. `rcon-cli` is the safer option.

To make operator status persistent across container rebuilds, an `OPS` environment variable can be added to the compose file.

## Plugins

Paper plugins can be managed in two ways:

1. **Through the container (preferred).** Add the plugin's Modrinth project name to `MODRINTH_PROJECTS` (comma-separated, for example `"worldedit,worldguard"`). On each start, the container downloads the version that matches the current Minecraft version. Not every plugin is published on Modrinth.
2. **Manually.** Place the plugin jar in `/mnt/storage/Minecraft/data/plugins/`, fix ownership with `chown`, and restart the container. Manually installed plugins must be updated by hand.

Currently installed:

* WorldEdit (via `MODRINTH_PROJECTS`)

Verify plugins loaded by checking `docker logs minecraft`.

## Migration from the Manual Paper Install

The Minecraft server was originally a manual Paper install started with `./start.sh`, along with Geyser, Floodgate, ViaVersion, ViaBackwards, and BlueMap. Because of ongoing problems with that install and the goal of running everything as containers, it was migrated to the `itzg/minecraft-server` container.

Migration and world restore procedure:

1. Stop the old server cleanly with `stop` and make sure `start.sh` is no longer running (so port 25565 is free). Take a fresh backup first.
2. Create and start the container. On its first start with an empty data folder, it generates a **new** world.
3. Stop the container:

   ```bash
   docker stop minecraft
   ```

4. Move the generated world aside rather than deleting it:

   ```bash
   cd /mnt/storage/Minecraft/data
   mkdir -p ../new-world-trash
   mv world world_nether world_the_end ../new-world-trash/
   ```

5. Copy the old `world`, `world_nether`, and `world_the_end` folders into `/mnt/storage/Minecraft/data/` (use `cp`, not `mv`, so the original backup is untouched).
6. Fix ownership:

   ```bash
   sudo chown -R 1000:1000 /mnt/storage/Minecraft/data
   ```

7. Verify `level-name` matches the world folder name:

   ```bash
   grep level-name /mnt/storage/Minecraft/data/server.properties
   ```

8. Start the container and watch the logs:

   ```bash
   docker start minecraft
   docker logs -f minecraft
   ```

Notes:

* Because the old server was also Paper, `world_nether` and `world_the_end` could be copied as-is. A migration from Paper to vanilla would require merging them into the main world folder.
* Loading an older world on a newer version upgrades it permanently. It cannot be downgraded, so keep an untouched backup.
* `whitelist.json` and `ops.json` do not come over automatically and must be copied separately if needed.
* If the server loads a brand-new world, the world files are in the wrong place or `level-name` does not match.

---

# 7. Minecraft Networking

The server was assigned a static local IP address through the router.

This is important because port forwarding needs to consistently point to the same machine.

Network architecture:

```text
Internet
   |
   v
Router
   |
   | Port forwarding (TCP 25565)
   v
HP ProDesk
   |
   v
Docker (minecraft container)
   |
   v
Paper Minecraft Server
```

The standard Java Minecraft port is:

```text
25565 TCP
```

The router forwards this port to the server's local IP, and Docker publishes it to the container.

Migrating to a container did not require any router changes, because the server's IP address and the port stayed the same.

The server was tested successfully from outside the local network.

Dynamic DNS is configured so players can connect with a hostname instead of a numeric public IP. See `networking-doc.md` for details.

---

# 8. Bedrock Crossplay (Currently Disabled)

Bedrock compatibility was previously provided by Geyser and Floodgate:

* **Geyser** translates Bedrock network traffic so Bedrock players can connect to the Java server.
* **Floodgate** lets Bedrock players authenticate without a Java Edition account.

Bedrock traffic used `19132 UDP`.

These plugins were removed during the container migration and are not currently installed, so Bedrock players cannot connect.

To re-enable Bedrock crossplay later:

1. Add the Geyser and Floodgate plugins (through `MODRINTH_PROJECTS` or the `plugins/` folder).
2. Uncomment/add the `19132:19132/udp` port mapping in the compose file.
3. Make sure the router forwards `UDP 19132` to the server.
4. Set `enforce-secure-profile=false` (Bedrock players could not send chat messages until this was changed from `true`). Because the container image can overwrite `server.properties`, set it as an environment variable (`ENFORCE_SECURE_PROFILE: "false"`) rather than editing the file directly.
5. Note that Floodgate usernames get a prefix (such as `.Name`), which matters for commands like `op` and the whitelist.

---

# 9. Multiple Minecraft Versions (Currently Disabled)

ViaVersion and ViaBackwards were previously used so clients on different Java versions could connect.

They were removed during the container migration. The server now runs the latest Paper version, so players need a matching Java client version. These plugins can be re-added later the same way as any other plugin (see "Plugins" in Section 6).

---

# 10. BlueMap (Currently Disabled)

BlueMap previously provided an interactive web-based 3D map of the Minecraft world on port `8100`.

It was removed during the container migration. To re-enable it, add the BlueMap plugin and publish port `8100` in the compose file.

---

# 11. Minecraft Backups and Updates

## Backups

The Minecraft world should be backed up regularly.

Important directories (now under `/mnt/storage/Minecraft/data`):

```text
world/
plugins/
```

A backup should be performed before major changes such as:

* Paper updates
* Plugin updates
* Minecraft version changes
* Major configuration changes

A backup folder exists in `/mnt/storage/`. A backup of the Minecraft world is created every day at 3:00 AM, and backups older than 7 days are automatically deleted.

After the migration to Docker, the backup script's source path was updated from the old install's `world` folder to:

```text
/mnt/storage/Minecraft/data
```

The backup should be verified periodically:

* Check that the newest backup's date and size look current.
* List the contents with `tar -tzf <backup>.tar.gz | head` and confirm it includes the world folders from `data/`.
* Compare the backed-up `level.dat` against the live one in `data/world/`.

Recommended practice for backing up a running server is to flush the world to disk first:

```bash
docker exec minecraft rcon-cli save-off
docker exec minecraft rcon-cli save-all flush
# ...run the backup here...
docker exec minecraft rcon-cli save-on
```

## Automatic Updates

With `VERSION: LATEST`, the container checks for the newest Paper build on every start and downloads it if one is available. Plugins listed in `MODRINTH_PROJECTS` are updated at the same time.

A root cron job restarts the container nightly at 4:00 AM, one hour after the backup, if the container is currently running:

```text
0 4 * * * [ "$(docker inspect -f '{{.State.Running}}' minecraft)" = "true" ] && docker restart -t 60 minecraft
```

The `-t 60` gives the server 60 seconds to save and shut down cleanly.

Caveats:

* Upgrading the world to a newer version is one-way, so the 3:00 AM backup is the safety net.
* Plugins can lag behind a brand-new Minecraft release and may fail to load until they are updated.
* If this becomes a problem, pin `VERSION` to a specific release and update it manually.

The `itzg/minecraft-server` image itself (Java and startup scripts) is not updated by the restart. Update it occasionally with:

```bash
docker pull itzg/minecraft-server:latest
```

and then recreate the container (for example, through CasaOS). The world and plugins are on the bind mount, so nothing is lost.

---

# 12. Jellyfin

Jellyfin was installed through CasaOS/Docker to provide a self-hosted media server.

The media library is stored on the 1 TB HDD rather than inside the Docker container.

Host:

```text
/mnt/storage/Media
```

Container:

```text
/media
```

This distinction is important because Docker containers see the mounted directory using the container path.

For example:

```text
Host:
 /mnt/storage/Media/Movies

Jellyfin container:
 /media/Movies
```

## Media Organization

Movies use:

```text
Movies/
└── Movie Name (Year)/
    └── Movie Name (Year).mp4
```

Example:

```text
Movies/
└── Interstellar (2014)/
    └── Interstellar (2014).mp4
```

TV shows use:

```text
Shows/
└── Show Name/
    └── Season 01/
        ├── Show Name - S01E01.mp4
        ├── Show Name - S01E02.mp4
        └── ...
```

Correct naming allows Jellyfin to automatically identify media and retrieve metadata.

---

# 13. DVD Media

Physical DVDs can be converted into MKV files using MakeMKV and then into MP4 files using HandBrake.

Typical workflow:

```text
DVD
 |
 v
MakeMKV
 |
 v
MKV file
 |
 v
HandBrake
 |
 v
MP4 file
 |
 v
Media folder
 |
 v
Jellyfin
```

MakeMKV was used with an external USB DVD drive.

DVDs may contain AC3/Dolby Digital audio.

---

# 14. Jellyfin Troubleshooting

After reinstalling the Jellyfin container, playback failed with:

```text
Playback failed because the media is not supported by this client
```

FFmpeg logs showed:

```text
Error opening input: No such file or directory
```

The important path was:

```text
file:/Media/Shows/...
```

while the Docker mount was intended to use:

```text
/media
```

Linux paths are case-sensitive.

Therefore:

```text
/Media
```

and:

```text
/media
```

are different paths.

When troubleshooting Jellyfin Docker deployments, verify both:

1. The host path
2. The container path

The media files themselves should remain outside the container so reinstalling Jellyfin does not delete the library.

---

# 15. Hardware and Other Systems

Several older computers were evaluated as potential servers or gaming systems.

The current primary server was selected because the HP ProDesk provided a good balance of:

* Low power consumption
* 4-core Intel CPU
* 16 GB RAM
* SSD system storage
* 1 TB HDD
* Ethernet
* Small physical footprint

The server does not require a dedicated GPU for its current workloads.

---

# 16. Current Architecture

The current home lab can be summarized as:

```text
                         INTERNET
                            |
                            v
                       Home Router
                       /          \
                      /            \
             Minecraft port       LAN
              (TCP 25565)           |
                    |               v
                    v          Local Devices
             HP ProDesk Server
                    |
                 Docker / CasaOS
                    |
          +---------+---------+
          |         |         |
          v         v         v
     Minecraft   Jellyfin    NAS
     (Paper +                (SMB)
     WorldEdit)
```

---

# 17. Current Server Goals

Completed:

* [x] Ubuntu server
* [x] SSH administration
* [x] 16 GB RAM upgrade
* [x] 1 TB storage upgrade
* [x] Network file sharing
* [x] CasaOS
* [x] Docker
* [x] Minecraft Java server
* [x] Internet-accessible Minecraft server
* [x] Jellyfin
* [x] DVD media workflow
* [x] Minecraft migrated to a Docker container
* [x] Automatic Minecraft/Paper updates (nightly restart)
* [x] Minecraft plugin management through the container (WorldEdit)
* [x] Minecraft backups updated for the container

Previously completed but currently disabled (plugins removed):

* [ ] Bedrock crossplay (Geyser / Floodgate)
* [ ] Java version compatibility (ViaVersion / ViaBackwards)
* [ ] BlueMap

Future improvements:

* [ ] Better remote access
* [ ] Monitoring
* [ ] UPS
* [ ] Automated OS and container image updates
* [ ] Improved Jellyfin transcoding
* [ ] Additional Docker services
* [ ] Re-add Bedrock crossplay, multi-version support, and BlueMap if needed
* [ ] Verify or move to `itzg/mc-backup` for container-native Minecraft backups
* [ ] Configure Nginx Proxy Manager
* [ ] Configure WireGuard for VPN

---

# 18. Lessons Learned

Some of the most useful lessons from building this server:

### Docker containers have their own filesystem view

A host path such as:

```text
/mnt/storage/Media
```

can appear inside a container as:

```text
/media
```

The same applies to Minecraft: the host's `/mnt/storage/Minecraft/data` is `/data` inside the container. Scripts that run on the host (such as backups) must use the host path.

### Static local IPs are important for servers

Port forwarding and other services depend on the server keeping the same LAN address.

### Backups should happen before changes

Always back up important data before:

* OS changes
* Docker changes
* Minecraft updates
* plugin updates
* storage changes

### Check scheduled jobs after moving a service

After the Minecraft server moved into a container, the nightly backup kept running and looked healthy, but it was still pointed at the old world folder. A backup that runs successfully is not necessarily backing up the right data. Verify paths, dates, and contents after any migration.

### Logs are extremely useful

Rather than guessing, server logs can often identify the exact cause of a problem.

For example, the Jellyfin FFmpeg error immediately showed that the application was trying to access a nonexistent path.

---

# 19. Security Notes

This server is exposed to the Internet, so security is important.

Current/future security measures include:

* SSH authentication
* Minecraft whitelist
* Limited port forwarding
* Strong passwords
* Regular updates (Minecraft and plugins update automatically with the nightly restart)
* Minecraft backups
* Avoiding unnecessary exposed services
* Not publishing the container's RCON port (25575); `rcon-cli` is used from inside the container

---

# 20. Repository Purpose

This repository documents the construction and maintenance of the home lab.

The goal is not only to record the final configuration, but also to document:

* Why components were selected
* How services were configured
* Problems encountered
* Troubleshooting procedures
* Important commands
* Future improvements

This makes the repository useful as both a personal reference and a demonstration of practical IT, networking, Linux, virtualization/container, and server administration skills.
