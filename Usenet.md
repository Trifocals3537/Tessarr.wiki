Tessarr connects directly to NNTP providers and exposes a SABnzbd-compatible interface to Arr applications. A separate SABnzbd or NZBGet process is not required for this path.

## Add an NNTP provider

Enter the provider's supplied hostname, port, username, and password. Enable TLS when the provider supports it, and keep the configured connection count within the account's allowance.

Example configuration fragment with placeholder credentials:

```json
{
  "usenet": {
    "providers": [
      {
        "host": "news.example.com",
        "port": 563,
        "username": "YOUR_USERNAME",
        "password": "YOUR_PASSWORD",
        "ssl": true,
        "max_connections": 10,
        "priority": 1
      }
    ]
  }
}
```

Replace every connection value with the details for your account. The hostname is a placeholder, and ten connections is an example rather than a universal provider limit.

For multiple providers, lower numeric priority means higher preference. The optional `backbone` setting helps identify providers that share an article spool; use it only when you know the backbone.

## Balance processing and playback

- Provider `max_connections` limits that provider's pool.
- Usenet `max_connections` limits per-file streaming work.
- `processing_max_connections` controls per-file parsing and NZB-processing connections.
- The shared `max_active_downloads` setting also affects torrent jobs.
- Keep the Usenet disk buffer on writable storage with sufficient free space.

Start conservatively and change one limit at a time. More connections can increase pressure on the provider, storage, and host.

## Connect Sonarr or Radarr

Use the SABnzbd client and `/sabnzbd` URL base described in [Arr Integration](https://github.com/Trifocals3537/Tessarr/wiki/Arr-Integration). Tessarr does not support SABnzbd pause/resume or queue-priority changes; submit downloads when they are ready to process.

## Diagnose rejected NZBs

Open **Stats → Overview → NZB Rejections**. Missing articles, invalid NZB content, authentication failures, timeouts, and unavailable providers are different conditions. Match the rejection reason and time with the relevant log entry before changing connection settings or trying another release.

The [Usenet reference](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/guides/usenet/overview.md) covers provider failover, buffering, and availability checks. The [SABnzbd reference](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/guides/usenet/sabnzbd.mdx) explains API compatibility and rejection responses.
