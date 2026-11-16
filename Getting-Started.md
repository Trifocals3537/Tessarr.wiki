Tessarr acts as the download client between an Arr application and a Debrid or Usenet provider. The Arr application still handles searching, naming, and library organization.

## What you need

- A supported host or container environment with storage for Tessarr's state, staging directory, and any cache or Usenet buffer.
- A Debrid account, Usenet account, or both. Provider subscriptions are separate from Tessarr.
- Sonarr, Radarr, or another compatible Arr application if you want automated imports.
- A playback method that your media server can access.

Supported Debrid integrations include Real-Debrid, TorBox, AllDebrid, Debrid-Link, and Premiumize. Usenet providers connect through their NNTP settings.

## Choose the deployment

Native Linux is the primary path described for seedboxes and user-managed Linux hosts. Docker is also supported. Start with [Installation](https://github.com/Trifocals3537/Tessarr/wiki/Installation) for the appropriate prerequisites and authentication steps.

## Choose how the media server reads files

| Method | Use it when |
| --- | --- |
| DFS | You want a local streaming filesystem and the host supports FUSE or WinFsp |
| Rclone | You want rclone's VFS features or already maintain an rclone setup |
| WebDAV | Your client can read an authenticated network endpoint |
| STRM library | Your player supports URL-based `.strm` libraries and you want a mountless export |

See [Mounts and Playback](https://github.com/Trifocals3537/Tessarr/wiki/Mounts-and-Playback) for the differences and shared-path requirements.

## Complete first-run setup

1. Create administrator credentials using the installation guide, then open the Web UI.
2. Add the provider account or NNTP servers you will use.
3. Choose a staging/download directory accessible to the relevant Arr application.
4. Configure the selected mount or playback method and its writable cache paths.
5. Complete setup and keep any newly displayed API token in a secure location.
6. Add the appropriate client in Sonarr or Radarr using [Arr Integration](https://github.com/Trifocals3537/Tessarr/wiki/Arr-Integration).

## Verify one complete workflow

Use a small media item you are authorized to access. Confirm that the Arr client test passes, the job appears in Tessarr, the import succeeds, and the media server can read and seek through the resulting file. For symlinks, check that the final media-server process can resolve the target.

Once that works, add other providers and tune concurrency or caching gradually. The [setup wizard reference](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/guides/quick-start.mdx) provides the full walkthrough.
