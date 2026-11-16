Choose the file-access method around the media server and host you run. Tessarr's download/staging directory, mount directory, and final library serve different purposes; every process that follows a symlink needs access to its target.

## Available methods

| Method | Requirements and behavior | Full guide |
| --- | --- | --- |
| DFS | Tessarr's streaming filesystem. Linux needs FUSE; Windows needs WinFsp. Configure a writable cache and appropriate file ownership. | [DFS](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/guides/mounting/dfs.md) |
| Rclone | Uses rclone's VFS. The native host needs rclone installed; external-rclone mode connects to an existing RC instance. | [Rclone](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/guides/mounting/rclone.md) |
| WebDAV | An authenticated HTTP file endpoint for clients that support it. No local FUSE mount is required. | [WebDAV](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/guides/mounting/webdav.md) |
| STRM library | Writes small files containing signed playback URLs into a dedicated export directory. The player must support URL-based `.strm` libraries. | [STRM](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/guides/mounting/strm.md) |

## Media containers consuming FUSE mounts

Keep the Tessarr host bind `rshared`. In a separate Plex, Jellyfin, or Emby container, make the media bind read-only with `rslave` propagation:

```yaml
services:
  jellyfin:
    volumes:
      - type: bind
        source: /mnt/tessarr
        target: /mnt/tessarr
        read_only: true
        bind:
          propagation: rslave
```

This lets host mount changes reach the already-running consumer. Recreate the consumer once after changing its bind configuration. On a managed host that does not allow this setting, restart the media application after Tessarr unmounts and remounts its filesystem.

See the [installation guide](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/guides/installation.md#media-server-containers) for the complete layout and verification commands.

## STRM setup

Open **Settings → STRM Library**, choose an empty dedicated export directory, and set **Application URL** to an address reachable from the player. Start with proxy delivery. The export can coexist with a mount or run with **No Mount** selected.

Tessarr needs write access to the export; the media server only needs read access. The URL inside each file must resolve from the media-server environment. `localhost` in that URL points to the media server's own host or container.

Treat signed STRM URLs as private playback links. Preserve the configuration and signing key during backup and restore. Use a new empty export root for deliberate signing-key rotation, following the full STRM guide.

## Playback check

Confirm that the actual media-server process can open the file, read from the beginning, seek to the middle, and read near the end. This checks more than a directory listing or successful metadata scan.

For disconnected mounts or import failures, continue with [Troubleshooting](https://github.com/Trifocals3537/Tessarr/wiki/Troubleshooting).
