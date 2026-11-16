Most settings are available in the Web UI under **Settings**. The [complete configuration reference](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/guides/configuration.md) describes the full JSON schema and defaults.

## State and directories

| Item | Purpose |
| --- | --- |
| Configuration directory | Native: the directory passed to `--config`, normally `~/.tessarr`. Current Docker image: `/app` |
| `config.json` | Application, provider, path, mount, and processing settings |
| `auth.json` | Private authentication state, including password hash, API token, and session secret |
| Download/staging directory | Completed output that Arr applications inspect and import |
| Mount directory | Streaming filesystem used by mount-based workflows |
| Cache and Usenet buffers | Writable working storage with enough available space |

Back up the entire state directory while Tessarr is stopped. Configuration files and generated STRM URLs can contain sensitive information; redact them before sharing diagnostics.

## Server and remote access

- `bind_address` and `port` define the listener. Native defaults are `127.0.0.1` and `8282`; the official container explicitly listens on all interfaces inside the container.
- `app_url` should match the browser-facing URL, including its HTTP or HTTPS scheme. It also needs to be reachable by the media server when STRM export uses it.
- `url_base` defines a reverse-proxy subpath. Include that subpath in clients and diagnostic URLs.
- `allowed_client_cidrs` restricts actual TCP peers. Proxy forwarding headers do not change the address used by this allowlist.

Keep authentication enabled for remote access and use a trusted TLS proxy. If the UI is HTTPS-only, `secure_session_cookie` should be enabled. Keep WebDAV authenticated when it is enabled, or use `disable_webdav` when it is unnecessary. Validate existing deployments with `--check-config` after listener or authentication changes.

## Provider selection and uncached downloads

Without a selected provider, Tessarr follows the configured provider order. It tries eligible cached sources before allowing an uncached pass.

The Arr-level `download_uncached` setting has three meanings:

| Value | Meaning |
| --- | --- |
| Omitted or `null` | Inherit each provider's uncached policy |
| `true` | Permit an uncached pass after cached sources miss |
| `false` | Require cached content for that Arr |

Leave the Arr override unset when provider-specific policy is what you want. An explicit `false` overrides a provider that otherwise permits uncached work.

## Processing, repair, and cleanup

`max_active_downloads` limits active torrent and NZB processing together. `job_queue_capacity` bounds admitted work, including queued and retrying imports. NNTP connection limits must also fit the provider account's allowance.

Health checking and Arr queue cleanup are separate controls. Review detected problems before enabling automatic repair or cleanup actions that remove releases, blocklist them, or trigger new searches. Keep `auto_repair` disabled if you want detection without automatic repair actions.

Some changes apply live; listener, provider, and active mount changes can require a restart. Follow the UI's restart requirement and preserve the effective environment or supervisor overrides when troubleshooting.

Continue with [Arr Integration](https://github.com/Trifocals3537/Tessarr/wiki/Arr-Integration) or [Mounts and Playback](https://github.com/Trifocals3537/Tessarr/wiki/Mounts-and-Playback).
