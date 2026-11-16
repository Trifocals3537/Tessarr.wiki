Add Tessarr as a download client in each Arr application. Use the qBittorrent-compatible client for torrents/Debrid and the SABnzbd-compatible client for Usenet. Both interfaces share Tessarr's application listener.

## Connect the download client

In Sonarr or Radarr, open **Settings → Download Clients → Add** and choose the appropriate client type.

| Field | Torrent client | Usenet client |
| --- | --- | --- |
| Client type | qBittorrent | SABnzbd |
| Host | Tessarr address reachable from the Arr process | Same |
| Port | Configured Tessarr port, normally `8282` | Same |
| URL base | Tessarr's configured subpath, if used | Tessarr's subpath followed by `/sabnzbd` |
| Category | A distinct category such as `sonarr` or `radarr` | Same |

The project's [Arr guide](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/guides/arrs.mdx) documents its connection convention: the **Username** is the Arr application's own reachable URL, such as `http://sonarr:8989`, and the **Password** is that Arr application's API key. This lets Tessarr identify the connecting Arr instance. Keep the API key private and verify the instance under Tessarr **Settings → Arrs**.

Use **Test**, then **Save**. For the complete SABnzbd-specific fields and behavior, see the [SABnzbd integration reference](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/guides/usenet/sabnzbd.mdx).

## Verify the network path

Tessarr must be reachable from the Arr process, and the Arr URL supplied to Tessarr must be reachable in the opposite direction. In Docker, service names work only where the relevant containers share a network. A loopback address points to the process's own host or container.

## Make imported paths accessible

The Arr application must be able to read the path Tessarr reports for completed output. Identical paths are easiest to maintain:

```yaml
# Give both services the same view of this host directory.
volumes:
  - /mnt/media:/mnt/media
```

If the paths intentionally differ, configure an Arr **Remote Path Mapping** for the Tessarr download client. Map the reported download path to the corresponding local path, preserving the file's relative location.

For symlink output, the Arr process and final media server must also be able to resolve the mount target. A successful download-client test does not prove those filesystem permissions and paths are correct.

## First import and cleanup

Submit one small authorized item. Check Tessarr's queue, the reported output path, the Arr import result, and playback from the final library.

Queue cleanup is configured globally under **Settings → Arrs → Queue Cleanup Actions**. Review its rules before enabling automatic actions. Invalid paths should be corrected through storage access or remote-path mapping; forcing an import does not repair an inaccessible path.

For provider-specific uncached behavior, see [Configuration](https://github.com/Trifocals3537/Tessarr/wiki/Configuration).
