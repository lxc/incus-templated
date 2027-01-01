# Deployment & Operations

How to harden, operate, and troubleshoot `incus-templated`. It builds on the stack from [Getting Started](getting-started.md).

---

## Hardening

### Restrict the Certificate

A plain trust token gives `incus-templated` full access to Incus. To limit it, restrict the token; Incus takes the restriction from the token, not from the client. List the monitored projects and every target's project, separated by commas:

```bash
echo "INCUS_TOKEN=$(incus config trust add incus-templated --restricted --projects <list> --quiet)" > .env
```

This replaces `.env`, so add `INCUS_TEMPLATED_INCUS` again. Then set `INCUS_TEMPLATED_RESTRICTED: "true"` on the service, so that it refuses to start with a certificate that is not restricted to those projects.

When the check fails, `incus-templated` logs the error and exits; with `restart: unless-stopped` it restarts and logs it again on each start. Restrict the existing entry with `incus config trust edit <fingerprint>`, then restart.

### Pin the Server Certificate

Without `--server-fingerprint`, `incus-templated` accepts any certificate the server presents. Pin it when the connection leaves the host:

```bash
incus info | grep certificate_fingerprint
```

Set the value as `INCUS_TEMPLATED_SERVER_FINGERPRINT`.

### Limit the Monitored Projects

By default, instances in every visible project can add routes. Name the projects to monitor instead:

```bash
incus-templated run \
  --project prod \
  --project staging \
  --target edge,preset=caddy,instance=caddy-1,project=default
```

In `compose.yaml`, set `INCUS_TEMPLATED_PROJECTS: "prod,staging"`. See [Labels Are Trusted Input](architecture.md#labels-are-trusted-input) for why this matters.

### Publish Port 9153 Only If Needed

The container's own healthcheck works without a published port. To reach the [HTTP endpoints](configuration.md#http-endpoints) from the host only, publish on loopback:

```yaml
services:
  incus-templated:
    ports:
      - "127.0.0.1:9153:9153"
```

---

## Reboots & Stopped Instances

Because `/config` is a storage volume, Caddy starts with the last deployed `Caddyfile` after a restart or a host reboot. It does not wait for `incus-templated`.

When an event arrives while Caddy is stopped:

1. `incus-templated` writes the new `Caddyfile` to the volume.
2. It skips format, validate, and reload, because nothing can run in a stopped instance.
3. Caddy reads the new file when it starts. If it started while the file was being written, `incus-templated` reloads it.

To keep routes while an application container is recreated, see [Keeping removed instances](configuration.md#keeping-removed-instances).

---

## Multiple Caddy Servers

Give each Caddy instance its own label and target:

```bash
incus-templated run \
  --target public,preset=caddy,instance=caddy-external,project=default \
  --target internal,preset=caddy,instance=caddy-internal,project=default
```

Instances labeled `user.label.public` are routed by `caddy-external`, and those labeled `user.label.internal` by `caddy-internal`. An instance can carry both. The [Caddy example](examples/caddy.md) is a complete stack of this kind.

---

## Troubleshooting

### Look at the Deployed File

```bash
incus-compose exec caddy cat /config/Caddyfile
```

### Read the Logs

```bash
incus-compose logs -f incus-templated
```

A failed command is logged with its output at every level except `ERROR`, as `retrying deployment`; the last attempt is logged as `deploying`. Set `INCUS_TEMPLATED_LOG` for more:

- `DEBUG` adds the startup configuration, skipped projects and instances, and the storage volume each file is written to.
- `TRACE` adds each event as it arrives and after debouncing, and the instances that are served.

### Check a Rejected File

A file that fails `format` or `validate` stays next to the live one as `Caddyfile.tmp`. Validate it by hand:

```bash
incus-compose exec caddy caddy validate --config /config/Caddyfile.tmp
```

### An Instance Is Missing from the File

- It is not running, or its project is not in `--project`.
- It does not carry the target's label. Check with `incus config show <instance> --expanded`.
- It failed to render and was left out. The log has `rendering; leaving the instance out` with the reason.

### Common Errors

**`opening SFTP session for volume <pool>/<volume>`**: Incus cannot open the volume mounted at the target path. Check that it exists with `incus storage volume list <pool> --project <project>`, and that a restricted certificate covers the project.

**`["caddy" "reload" ...] failed` with `connection refused`**: Caddy's admin API is not reachable. Check that Caddy is running and that its global block has `admin localhost:2019`; with `admin off`, Caddy cannot be reloaded. The file is already in place, but the deploy counts as failed: it is retried with backoff, and every later event tries again until a reload succeeds. For a local target whose service may be down, use a reload that tolerates it, such as `reload: [systemctl, try-reload-or-restart, caddy]`, or `no-reload`.

**`/ready` returns `503`**: the monitored projects are still being read, or Incus is unreachable. The response body says which.
