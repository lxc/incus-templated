# Configuration Reference

`incus-templated` is configured via command-line flags or environment variables, and optionally a YAML file (`--config`) for targets.

Every flag has one environment variable, prefixed with `INCUS_TEMPLATED_`. The exception is `--remote`, which reads the standard `INCUS_REMOTE`. `--server-fingerprint` also accepts `SERVER_FINGERPRINT`.

---

## Configuration Flags & Environment Variables

| Flag | Environment Variable | Default | Description |
|---|---|---|---|
| `--incus` | `INCUS_TEMPLATED_INCUS` | | URL of the Incus API (e.g. `https://127.0.0.1:8443`). |
| `--server-fingerprint` | `INCUS_TEMPLATED_SERVER_FINGERPRINT` | | SHA-256 fingerprint of the Incus server certificate. Without it, the server certificate is not verified. |
| `--token` | `INCUS_TEMPLATED_TOKEN` | | One-time trust token. If omitted, read from the file `token` in `--secrets-dir`. |
| `--data-dir` | `INCUS_TEMPLATED_DATA_DIR` | `/var/lib/incus-templated` | Persistent directory storing the enrolled client TLS certificate. |
| `--secrets-dir` | `INCUS_TEMPLATED_SECRETS_DIR` | `/run/secrets` | Directory holding secret files (e.g. `/run/secrets/token`). |
| `--client-cert` | `INCUS_TEMPLATED_CLIENT_CERT` | | Path to an existing client TLS certificate (requires `--client-key`). |
| `--client-key` | `INCUS_TEMPLATED_CLIENT_KEY` | | Path to the private key for `--client-cert`. |
| `--restricted` | `INCUS_TEMPLATED_RESTRICTED` | `false` | Require the enrolled certificate to be restricted, and to cover `--project` and every target's project; the restriction is set on the trust token. |
| `--remote` | `INCUS_REMOTE` | | Remote from the Incus CLI configuration to connect as. Needs `--use-remote`; empty means the default remote. |
| `--use-remote` | `INCUS_TEMPLATED_USE_REMOTE` | `false` | Allow the Incus CLI configuration (`~/.config/incus`) to be used when there is no certificate and no token. |
| `--project` | `INCUS_TEMPLATED_PROJECTS` | | Monitored Incus project(s). Can be repeated. If empty, monitors all visible projects. |
| `--target` | `INCUS_TEMPLATED_TARGETS` | | File to render and where it goes. Repeatable, or separated by commas or spaces. See [Targets](#targets). |
| `--config` | `INCUS_TEMPLATED_CONFIG` | | YAML file with more targets and `templates_dir`. See [Config file](#config-file). |
| `--templates-dir` | `INCUS_TEMPLATED_TEMPLATES_DIR` | | Directory relative `template=` paths are resolved against. Overrides `templates_dir` from `--config`. |
| `--debounce-window` | `INCUS_TEMPLATED_DEBOUNCE_WINDOW` | `250ms` | Quiet period before flushing burst events to avoid redundant reloads. |
| `--http-address` | `INCUS_TEMPLATED_HTTP_ADDRESS` | `:9153` | Listening address for the [HTTP endpoints](#http-endpoints). Empty disables the server. |
| `--exclude` | `INCUS_TEMPLATED_EXCLUDES` | | Optional chain stage to leave out: `http` or `debounce`. Repeatable. |
| `--log` | `INCUS_TEMPLATED_LOG` | | Log level: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`. Empty logs at `INFO`; setting any level also logs each event that passes the chain. |
| `--metrics` | `INCUS_TEMPLATED_METRICS` | `false` | Serve Prometheus `/metrics` on `--http-address` and record the render gauges. See [Metrics](#metrics). |
| `--pprof` | `INCUS_TEMPLATED_PPROF` | `false` | Enable Go runtime `/debug/pprof` endpoints on `--http-address`. |
| `--workers` | `INCUS_TEMPLATED_WORKERS` | `16` | Maximum concurrent Incus API reads during fleet enrichment sweeps. |
| `--read-timeout` | `INCUS_TEMPLATED_READ_TIMEOUT` | `10s` | Timeout for a single read from the Incus daemon. |
| `--sweep-project-delay` | `INCUS_TEMPLATED_SWEEP_PROJECT_DELAY` | `30s` | Delay between one project and the next within a sweep. |
| `--sweep-read-delay` | `INCUS_TEMPLATED_SWEEP_READ_DELAY` | `5s` | Delay between reads within a single project sweep. |

---

## Targets

A target is one rendered file. On the command line it is a label followed by comma-separated options:

```text
<label>,instance=<inst>,project=<proj>[,path=<path>][,<option>=<value>...]   # inside an instance
<label>,path=<path>[,<option>=<value>...]                                    # local filesystem
```

It names:

- a **label**: instances carrying `user.label.<label>` (or any key below it, e.g. `user.label.<label>.0.domain`) feed it;
- **where it lands**: `instance=` and `project=` write inside an Incus instance, at `path=` or the preset's path; `path=` alone writes to the local filesystem;
- **the template**: `preset=<name>`, `template=<file>`, or both, where `template=` replaces the preset's template and keeps its commands;
- optional **commands**: `format`, `validate`, `reload`;
- an optional **remove delay**: see [Keeping removed instances](#keeping-removed-instances);
- any other `key=value`: passed to the template as `.Flags`.

### Deployment flow

1. Render the template; if the bytes match what was last deployed, stop.
2. Write `<path>.tmp` (over SFTP into the instance's storage volume or rootfs, or to the local filesystem).
3. Run `format`, then `validate`, each against the staging file. A non-zero exit aborts and keeps the live file untouched.
4. Atomically rename `<path>.tmp` over `<path>`.
5. Run `reload`.

A failed step is retried with backoff, up to 10 attempts.

Commands run without a shell, so the target instance does not need one. Two placeholders are substituted in every argument: `{staging}` (the `.tmp` file) and `{path}` (the live file). Instance targets run them inside that instance through Incus exec, local targets run them on the host.

When the target instance is stopped, the file is still swapped in and the commands are skipped, so it boots with the new file. If it started while the file was written, `reload` runs anyway, since the service may have read the previous file.

### Presets

`preset=caddy` fills in whatever the target leaves unset:

| Field | Value |
|---|---|
| template | the built-in [Caddy template](templates.md#caddy-preset) |
| path | `/config/Caddyfile` (instance targets only; local targets must set `path=`) |
| format | `caddy fmt --overwrite {staging}` |
| validate | `caddy validate --config {staging}` |
| reload | `caddy reload --config {path} --adapter caddyfile` |

Set a field to override it, or to an empty value to turn the step off: `validate=` or `no-validate` on a flag, `validate: []` in YAML.

### Keeping removed instances

An instance leaves the file as soon as it stops. Recreating a container for an update therefore drops its domain from Caddy for a moment, and browsers report an SSL protocol error because Caddy has no certificate loaded for it. `remove-delay` keeps the instance in the file, with its last address, for that long after it stops or is deleted:

```bash
--target edge,preset=caddy,instance=caddy-1,project=default,remove-delay=2m
```

In a config file the key is `remove_delay: 2m`. Once an instance with the same project and name runs again, it replaces the kept one at once. Until then Caddy answers `502` for that domain. Pick a delay longer than an update takes, and no longer:

- Scaling down keeps the removed replica as an upstream until the delay ends, so some requests fail unless the vhost template sets `lb_try_duration` or health checks.
- Incus may give the old address to another instance before the delay ends.
- The delay is not persisted: restarting `incus-templated` drops the kept instances.

### Examples

```bash
# Caddy in an Incus container.
incus-templated run --target edge,preset=caddy,instance=caddy-1,project=default

# Caddy on the same host, reloaded by systemd instead.
incus-templated run --target edge,preset=caddy,path=/etc/caddy/Caddyfile,reload='systemctl reload caddy'

# Prometheus file_sd: no commands, Prometheus watches the file.
incus-templated run --templates-dir /etc/incus-templated/templates \
  --target prom,path=/etc/prometheus/sd/incus.json,template=file_sd.json.tmpl,job=incus

# Several targets in one environment variable.
INCUS_TEMPLATED_TARGETS="public,preset=caddy,instance=caddy-prod,project=default internal,preset=caddy,instance=caddy-dev,project=infra" incus-templated run
```

Values containing spaces or commas are quoted: `reload='caddy reload --config {path}'`. A command given by flag is split on whitespace, so its arguments cannot contain spaces or quotes of their own; use the list form in a [config file](#config-file) for `sh -c '...'` or paths with spaces.

### Config file

Long commands read better in YAML. `--config` takes a file with `templates_dir` and a `targets` list using the same fields; commands are lists, and extra template values go under `flags:`. Unknown keys are rejected. A relative `templates_dir` is resolved against the directory of the config file. Targets from the file are added before those from `--target`.

```yaml
templates_dir: /etc/incus-templated/templates

targets:
  - label: edge
    preset: caddy
    instance: caddy-1
    project: default

  - label: prom
    path: /etc/prometheus/sd/incus.json
    template: file_sd.json.tmpl
    flags:
      job: incus

  - label: lb
    path: /etc/haproxy/haproxy.cfg
    template: haproxy.cfg.tmpl
    validate: [haproxy, -c, -f, "{staging}"]
    reload: [systemctl, reload, haproxy]
```

Every target is checked at startup: a label is required, `instance` needs `project`, a path is required, no two targets may write the same file, `remove-delay` must not be negative, and the template file must exist and parse. A bad target stops `incus-templated` before it connects.

---

## Authentication

`incus-templated` uses the first of these it finds:

1. the certificate and key given with `--client-cert` and `--client-key`;
2. the certificate it enrolled on an earlier run, in `--data-dir`;
3. a one-time trust token, which it redeems for a new certificate;
4. the Incus CLI configuration, only with `--use-remote`.

With none of them it exits.

### Trust Token

Recommended for containers. Create a token on the Incus host and put it in `.env`:

```bash
echo "INCUS_TOKEN=$(incus config trust add --quiet incus-templated)" > .env
```

Mount it as `/run/secrets/token` with a Compose secret:

```yaml
services:
  incus-templated:
    secrets:
      - token

secrets:
  token:
    environment: INCUS_TOKEN
```

On first run, `incus-templated` generates a client certificate, enrolls it with the token, and stores it in `--data-dir`. Keep that directory on a volume: the token works only once. To limit what the certificate can reach, see [Restrict the Certificate](deployment.md#restrict-the-certificate).

### Existing Certificate

If you manage certificates yourself, pass one that Incus already trusts:

```bash
incus-templated run \
  --incus https://10.0.1.1:8443 \
  --client-cert /etc/ssl/incus-templated.crt \
  --client-key /etc/ssl/incus-templated.key \
  --target edge,preset=caddy,instance=caddy-1,project=default
```

### Incus CLI Configuration

On a machine where the `incus` command is already configured:

```bash
incus-templated run \
  --remote my-remote \
  --use-remote \
  --target edge,preset=caddy,instance=caddy-1,project=default
```

---

## HTTP Endpoints

Served on `--http-address`, by default `:9153`.

| Endpoint | Enabled by | Response |
|---|---|---|
| `GET /health` | always | `200` while the HTTP server is running. |
| `GET /ready` | always | `200` once every monitored project has been read; `503` before that and while disconnected from Incus. |
| `GET /metrics` | `--metrics` | Prometheus metrics. |
| `GET /debug/pprof/` | `--pprof` | Go runtime profiles. Enable it only while profiling. |

`/ready` says nothing about the targets. A target that fails to render or deploy does not make the service unready; watch `/metrics` and the logs for that.

### Metrics

Each target is labeled with the file it writes: `target="<project>/<instance>:<path>"`, or `target="os:<path>"` for a local one.

| Metric | Description |
|---|---|
| `templated_render_failed{target}` | `1` while the target fails to render, so its live file is held as it was. A render that succeeds and then fails to deploy reads `0`; that failure is only logged. |
| `templated_render_instances_left_out{target}` | Instances left out of the last render because they [fail to render](templates.md#failed-renders) on their own. |

The endpoint also serves the gauges of the enricher, which reads instances from Incus, and the Go runtime metrics.

---

## Tuning

- **`--debounce-window`**: starting or scaling services sends many events at once. Debouncing waits until an instance has been quiet for this long and hands on only its last event, which saves renders and reloads. A longer window means fewer reloads and slower updates.
- **`--workers`**: how many reads from Incus run in parallel. On large clusters, more workers shorten the initial sweep.
- **`--exclude debounce`**: processes every event immediately.
- **`--exclude http`**: disables the HTTP server. The container image's healthcheck probes `/ready` on port `9153`, so it fails without the server or on another port; override it in that case.
