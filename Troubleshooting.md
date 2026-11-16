Start with the version, service logs, and the path used by the failing process. Keep a copy of the working state before making configuration changes.

## The Web UI will not open

For a native user service:

```bash
systemctl --user status tessarr
journalctl --user -u tessarr -n 100 --no-pager
```

For Docker:

```bash
docker compose ps
docker compose logs --tail=100 tessarr
```

Test the listener from its own host:

```bash
curl --fail http://127.0.0.1:8282/version
```

Adjust the address, port, and subpath for your deployment. A native loopback listener needs an SSH tunnel or proxy for remote access. A container must have the intended published port or shared network.

## Login fails through a proxy

Set `app_url` to the exact browser-facing origin, including `https://` where appropriate, and verify any `url_base` subpath. Check that the proxy reaches the intended listener. HTTPS-only UI deployments should use secure session cookies.

Do not delete the state directory to reset setup. Restore or repair the existing configuration and use the documented credential command when a password reset is needed.

## Arr connects but files do not import

Inspect the exact completed path reported by Tessarr from inside the Arr environment. Confirm directory access, permissions, category, and remote-path mapping. For symlinks, also verify the mount target from inside the media-server environment.

See [Arr Integration](https://github.com/Trifocals3537/Tessarr/wiki/Arr-Integration) for the expected path relationship.

## Transport endpoint is not connected

Compare the host and consumer views of the same mount:

```bash
stat /mnt/tessarr
docker exec jellyfin stat /mnt/tessarr
```

Replace the example mount and container names. If the host succeeds but the consumer fails after a remount, the consumer may hold a stale bind. Reattach it by restarting the affected media container, then use read-only `rslave` propagation to make future remounts visible.

If the host also fails, inspect Tessarr's logs and stop it cleanly before recovering the disconnected FUSE mount. Follow the [full troubleshooting guide](https://github.com/Trifocals3537/Tessarr/blob/main/docs/src/content/docs/help/troubleshooting.md) for the appropriate unmount procedure.

## Provider errors and buffering

Check the provider account, current credentials, available slots or connection allowance, and the exact error. For Usenet, distinguish missing articles from access failures and timeouts. For Debrid, distinguish provider API rate limits from CDN streaming limits. Increasing every worker or connection limit at once can make resource pressure worse.

Verify free cache/buffer space and test access from the media-server process. If needed, enable debug logging briefly, reproduce once, and redact credentials, tokens, signed URLs, and private paths before sharing logs.

## Validate existing configuration

```bash
~/.local/bin/tessarr --config ~/.tessarr --check-config
```

Check the effective service or container environment too; an override can change the value used at runtime.

## Report a problem

Include the Tessarr version or commit, operating system, native/Docker deployment, steps to reproduce, expected and actual behavior, and a short redacted log excerpt in [an issue](https://github.com/Trifocals3537/Tessarr/issues/new/choose).

Report security vulnerabilities through the [private reporting route](https://github.com/Trifocals3537/Tessarr/security/advisories/new) described in the [security policy](https://github.com/Trifocals3537/Tessarr/security/policy).
