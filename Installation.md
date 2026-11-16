Choose a native installation or Docker. These examples follow the current [installation guide](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/guides/installation.md); use the corresponding documentation tag when installing an older release.

## Native Linux

Download the archive for your architecture and `SHA256SUMS` from [Releases](https://github.com/Trifocals3537/Tessarr/releases). Linux mounting needs FUSE support and a compatible runtime, commonly `libfuse2` on Ubuntu and Debian. Install rclone if you select that backend.

For an x86-64 archive, run these commands in the download directory:

```bash
sha256sum --check --ignore-missing SHA256SUMS
tar -xzf tessarr_Linux_x86_64.tar.gz
install -Dm755 tessarr ~/.local/bin/tessarr
mkdir -p ~/.tessarr
~/.local/bin/tessarr --config ~/.tessarr --set-auth admin
~/.local/bin/tessarr --config ~/.tessarr
```

Stop if checksum verification fails. ARM64 users should select and extract the ARM64 archive instead. The credential command prompts for a password; it does not require placing the password in a command or service file.

Current native builds listen on `127.0.0.1:8282` by default. On the same computer, open `http://127.0.0.1:8282`. For a remote seedbox, create a tunnel from your own computer:

```bash
ssh -L 8282:127.0.0.1:8282 user@seedbox
```

Keep that tunnel open and visit the same loopback URL locally. For permanent remote access, follow the proxy and listener guidance in [Configuration](https://github.com/Trifocals3537/Tessarr/wiki/Configuration).

### Run as a user service

The Linux release archive includes a systemd user-service template:

```bash
mkdir -p ~/.config/systemd/user
install -m 0644 tessarr.service ~/.config/systemd/user/tessarr.service
systemctl --user daemon-reload
systemctl --user enable --now tessarr
systemctl --user status tessarr
```

Stop any foreground Tessarr process before starting the service. The supplied service uses `~/.tessarr`. Managed hosts may require their own supervisor or administrator-enabled user lingering; see the full installation guide for those cases.

## Docker

This example uses the repository's `beta` image. Use a released version tag when you need a fixed deployment, and check that version's instructions.

```yaml
services:
  tessarr:
    image: ghcr.io/trifocals3537/tessarr:beta
    container_name: tessarr
    ports:
      - "127.0.0.1:8282:8282"
    environment:
      PUID: "1000"
      PGID: "1000"
    volumes:
      - ./configs:/app
      - /mnt:/mnt:rshared
    devices:
      - /dev/fuse:/dev/fuse:rwm
    cap_add:
      - SYS_ADMIN
    security_opt:
      - apparmor:unconfined
    restart: unless-stopped
```

Replace `PUID` and `PGID` with the service account's IDs. This Linux example enables FUSE mounting; the host must permit it. The persistent configuration directory is `/app` inside the current image.

Initialize credentials before starting the published service:

```bash
mkdir -p configs
docker compose run --rm tessarr /usr/bin/tessarr --config /app --set-auth admin
docker compose up -d
```

Open `http://127.0.0.1:8282` on the Docker host. The example publishes only to the host's loopback interface. Containerized Arr clients need a shared network or another explicitly reachable address; `localhost` inside an Arr container refers to that container.

When a separate media container consumes the FUSE mount, configure read-only `rslave` propagation as described in [Mounts and Playback](https://github.com/Trifocals3537/Tessarr/wiki/Mounts-and-Playback).

## Validate and upgrade

For an existing native configuration:

```bash
~/.local/bin/tessarr --config ~/.tessarr --check-config
```

Before upgrading, stop the service cleanly and back up the complete state directory, working binary or image version, and service configuration. Preserve `auth.json` along with `config.json`. Allow the old mount to detach before starting the replacement, then test imports and playback. The [migration guide](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/guides/migration-from-decypharr.md) covers copying existing Decypharr state into a separate Tessarr directory.
