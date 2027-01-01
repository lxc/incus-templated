# incus-templated

[![CI](https://github.com/lxc/incus-templated/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/lxc/incus-templated/actions)
[![Coverage 80%](https://img.shields.io/badge/coverage-91%25-brightgreen)](https://github.com/lxc/incus-templated/actions)
[![License Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

Render any Go template from [Incus](https://linuxcontainers.org/incus/) instance labels and deploy it on every instance lifecycle event via `ievent`, with optional `format`, `validate`, and `reload` steps. A [Caddy](https://caddyserver.com/) reverse proxy preset ships built in; Nginx, HAProxy, Traefik, Envoy, Prometheus `file_sd`, CoreDNS or BIND DNS zones, and any other file-configured service are a template away.

```yaml
services:
  caddy:
    image: docker.io/library/caddy:2.11.4-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - config:/config
      - data:/data

  api:
    image: docker.io/library/busybox:latest
    command: httpd -f -p 8080
    labels:
      edge: "api.example.com,upstream=8080"

volumes:
  config:
  data:
```

With `--target edge,preset=caddy,instance=caddy-1,project=default`, `incus-templated` discovers `api`, resolves its Incus bridge IPv4 address, and deploys the Caddyfile directly into Caddy's `config` volume:

```caddyfile
{
	admin localhost:2019
}

api.example.com {
	reverse_proxy 10.0.1.42:8080
}
```

Scale, stop, start, rename, or live-migrate instances and the target file updates within milliseconds of the Incus event.

---

## How It Works

`incus-templated` communicates with Incus over the Incus API (events, storage volume SFTP, and container exec), or writes directly to the local filesystem for co-located services. With the Caddy preset:

```mermaid
flowchart TD
    IncusDaemon["Incus Daemon (API & Events)"] -->|instance lifecycle events| Chain["ievent Chain<br/>(source &rarr; debounce &rarr; enricher)"]
    Chain --> Plugin["incus-templated Plugin"]

    subgraph Storage["Incus Storage Pool"]
        Vol[("custom/config volume<br/>mounted at /config")]
    end

    subgraph Caddy["Serving Caddy Container"]
        CaddyProc["caddy:2.11.4-alpine<br/>(admin localhost:2019)"]
    end

    Plugin -->|"1. Write staged file via SFTP (Caddyfile.tmp)"| Vol
    Plugin -->|"2. Exec 'caddy fmt' & 'caddy validate'"| CaddyProc
    Plugin -->|"3. Atomic rename (Caddyfile.tmp &rarr; Caddyfile)"| Vol
    Plugin -->|"4. Exec 'caddy reload'"| CaddyProc

    Vol -.->|mounted at /config| CaddyProc
```

1. **Monitors Fleet**: Subscribes to the Incus event stream and tracks running instances carrying target labels, including label, IP address, and cluster member changes.
2. **Direct Storage Volume SFTP**: Resolves the disk device backing the target path and writes directly to the custom storage volume over SFTP (`conn.GetStoragePoolVolumeFileSFTP`), falling back to instance rootfs SFTP when no volume device is attached.
3. **Safe Rendering, Formatting & Validation**: Renders the Go template in memory, stages to `<path>.tmp`, and runs the target's optional `format` and `validate` commands (`caddy fmt` and `caddy validate` for `preset=caddy`). A failing check leaves the live file untouched.
4. **Atomic Swap & Reload**: Atomically replaces the target via `sftp.PosixRename` (or `os.Rename` locally), preserving existing file permissions (`0644` for new files), then runs the optional `reload` command (`caddy reload`) via container exec.
5. **Reboot & Crash Survival**: If the target instance restarts or the host reboots, it starts with the persisted file on the volume. If it is stopped during a reconcile, `incus-templated` still stages and swaps the file onto the volume; if the instance started while the file was being written, `reload` runs so it does not serve stale config.

---

## Features

- **Any Template, Any Consumer**: Each target renders a Go `text/template` with `.Label`, `.Flags`, and `.Instances` (name, project, cluster `.Location`, labels, config, devices, interfaces/IPv4) plus `json`, `join`, `split`, and `required` template funcs. `format`, `validate`, and `reload` are optional argv commands with `{staging}` and `{path}` placeholders, so consumers that watch files themselves (like Prometheus `file_sd`) need none.
- **OCI-First, Local Filesystem Supported**: Deploying `incus-templated` as an isolated OCI container targeting Incus instances (`--target <label>,instance=<inst>,project=<proj>`) is preferred for credential and process isolation. Co-located host or VM deployment (`--target <label>,path=<path>`) is also supported. Targets can be repeated, comma/space-separated, or defined in a YAML `--config` file.
- **Zero Admin Port Exposure**: With `preset=caddy`, Caddy's Admin API stays on container loopback (`localhost:2019`). No admin port is published to the host or network.
- **Direct Storage Volume SFTP**: Writes straight to the target instance's custom storage volume over the Incus API; `incus-templated` needs no host filesystem access or shared mounts.
- **Fault-Isolated Rendering**: When a render fails (for example via `required`), each instance is rendered individually so broken instances are left out while healthy ones still deploy.
- **Single-Goroutine Concurrency & Warm Gating**: State reconciliation runs on a single goroutine with zero mutexes, and deployments are gated until the initial fleet sweep completes (`ChainWarm`).
- **Built-in Caddy Preset**: Supports both compressed and structured labels, automatic load balancing across replicas, domain redirects, network selection, custom root Caddyfile templates, and per-vhost templates from `--templates-dir` or inline.
- **Observability**: HTTP endpoints on `:9153` for liveness (`/health`), fleet readiness (`/ready`), Prometheus metrics (`/metrics` with `--metrics`, including `templated_render_failed` and `templated_render_instances_left_out`), and runtime profiling (`/debug/pprof` with `--pprof`).

---

## Quick Start

Running `incus-templated` as an OCI container alongside your workloads via `incus-compose` is the **preferred** deployment model: it keeps Incus credentials isolated from data-plane containers and writes directly into custom storage volumes over SFTP. If your consuming service runs directly on the host OS or inside a VM, local filesystem targets (`path=`) are also supported (see [Alternative: Local OS Deployment](#alternative-local-os-deployment)).

### 1. Generate an Incus Trust Token

```bash
echo "INCUS_TOKEN=$(incus config trust add --quiet incus-templated)" > .env
```

`incus-compose` loads `.env` automatically without `--os-env`. On first boot, `incus-templated` enrolls a client TLS certificate and persists it in `/var/lib/incus-templated`; subsequent restarts reuse it without needing the token again.

### 2. Run with `incus-compose` (Preferred)

Create `compose.yaml`:

```yaml
name: default

services:
  caddy:
    image: docker.io/library/caddy:2.11.4-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - config:/config
      - data:/data
    command: |
      sh -c 'if [ ! -f /config/Caddyfile ]; then echo -e "{\n\tadmin localhost:2019\n}\n:80 {\n\trespond \"Caddy initializing...\" 503\n}\n" > /config/Caddyfile; fi; exec caddy run --config /config/Caddyfile --adapter caddyfile'
    healthcheck:
      # 127.0.0.1, not localhost: Caddy's admin listens on IPv4 and localhost may resolve to ::1.
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1:2019/config/"]
      interval: 5s
      retries: 12

  incus-templated:
    image: ghcr.io/lxc/incus-templated/incus-templated:1.0.0-beta.2
    restart: unless-stopped
    depends_on:
      caddy:
        condition: service_healthy
    # ports:
    #   - "9153:9153"
    environment:
      INCUS_TEMPLATED_INCUS: "${INCUS_TEMPLATED_INCUS:-https://10.0.1.1:8443}"
      INCUS_TEMPLATED_DATA_DIR: /var/lib/incus-templated
      INCUS_TEMPLATED_TARGETS: "edge,preset=caddy,instance=caddy-1,project=default"
      INCUS_TEMPLATED_HTTP_ADDRESS: ":9153"
      INCUS_TEMPLATED_LOG: "INFO"
    secrets:
      - token
    volumes:
      - incus-templated:/var/lib/incus-templated

secrets:
  token:
    environment: INCUS_TOKEN

volumes:
  config:
  data:
  incus-templated:
```

Start the stack:

```bash
incus-compose up -d
```

### 3. Route Your First Service

Add labels to any container or virtual machine:

```yaml
services:
  web:
    image: docker.io/library/nginx:alpine
    labels:
      edge: "http://web.example.test,upstream=80"
```

The `http://` prefix keeps this test on plain HTTP; with a bare domain, Caddy obtains a certificate and redirects HTTP to HTTPS. Deploy the service and test the route on the Incus host:

```bash
incus-compose up -d web
curl -H "Host: web.example.test" http://127.0.0.1/
```

### Alternative: Local OS Deployment

While the OCI container approach above is preferred, you can also run `incus-templated` directly on a host or VM alongside a local service by passing `path=` instead of `instance=` and `project=`:

```bash
# Write directly to /etc/caddy/Caddyfile and reload the local Caddy daemon
incus-templated run \
  --target edge,preset=caddy,path=/etc/caddy/Caddyfile \
  --remote default \
  --use-remote
```

If systemd manages the local service, override the reload command (or use a YAML `--config` file):

```bash
incus-templated run \
  --target "edge,preset=caddy,path=/etc/caddy/Caddyfile,reload='systemctl try-reload-or-restart caddy'" \
  --remote default \
  --use-remote
```

---

## Beyond Caddy (`--config`)

For a full multi-target Caddy deployment (split external/internal Caddy instances, shared Let's Encrypt certificates, custom target templates, and per-vhost templates), see the [Caddy example](https://incus-compose.org/templated/examples/caddy/).

Use `--config` (or `INCUS_TEMPLATED_CONFIG`) to declare multiple targets and command lists in YAML. Any consumer works - Prometheus `file_sd` watches the file itself and needs no commands:

```yaml
templates_dir: /etc/incus-templated/templates

targets:
  - label: edge
    preset: caddy
    instance: caddy-1
    project: default

  - label: prom
    instance: prometheus
    project: monitoring
    path: /etc/prometheus/sd/incus.json
    template: file_sd.json.tmpl
    flags:
      job: node

  - label: lb
    path: /etc/haproxy/haproxy.cfg
    template: haproxy.cfg.tmpl
    validate: [haproxy, -c, -f, "{staging}"]
    reload: [systemctl, reload, haproxy]
```

See the full [Prometheus `file_sd` example](https://incus-compose.org/templated/examples/prometheus/) and [Templates](https://incus-compose.org/templated/templates/) guide for template data, funcs, and cluster member routing.

---

## Labels Reference

Any running instance carrying `user.label.<label>` or `user.label.<label>.*` (written under `labels:` in `compose.yaml`) is passed to that target's template as `.Label` and `.Labels`. For custom templates, you define whatever sub-keys your template reads.

For the built-in Caddy preset bound to prefix `edge` (`--target edge,preset=caddy,instance=caddy-1,project=default` or `--target edge,preset=caddy,path=/etc/caddy/Caddyfile`):

### Compressed Format

| Label in `compose.yaml` | Description                                                                                                                                                                                                                                              |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `edge`                  | **(Required)** Domain name(s) with optional flags (e.g. `,upstream=8080`, `,network=incusbr0`, `,redir=https://new.com{uri}`, `,template=custom.caddyfile`, or custom flags like `,resolvers='1.1.1.1 1.0.0.1'`). Separate multiple domains with spaces. |
| `edge.redirs`           | Alternate redirection domain(s) mapping to the primary domain (e.g. `www.example.com,uri old.example.com,no-uri` or `,template=redir.caddyfile`).                                                                                                        |
| `edge.service`          | Custom service name override (defaults to `user.incus-compose.service`).                                                                                                                                                                                 |

### Structured Format

For multi-route or cleaner compose definitions, use indexed keys `<label>.<n>.*` (do not mix compressed and structured formats for the same target label on one instance):

| Label in `compose.yaml` | Description                                                                   |
| ----------------------- | ----------------------------------------------------------------------------- |
| `edge.<n>.domain`       | **(Required)** Domain name(s) for route `<n>`.                                |
| `edge.<n>.upstream`     | Upstream port (e.g. `8080`) or `host:port`.                                   |
| `edge.<n>.template`     | Per-vhost template file or inline template for route `<n>`.                   |
| `edge.<n>.network`      | Incus network to take the instance's IPv4 address from.                       |
| `edge.<n>.redir`        | Canonical redirect target instead of an upstream.                             |
| `edge.<n>.redirs.<m>`   | Alias redirect domain with optional `,uri`, `,no-uri`, or `,template=<file>`. |

---

## Documentation

Full documentation is available at [incus-compose.org/templated](https://incus-compose.org/templated/):

- **[Getting Started](https://incus-compose.org/templated/getting-started/)** - Installation, prerequisites, and first deployment
- **[Architecture & Security](https://incus-compose.org/templated/architecture/)** - Process isolation, volume resolution, and concurrency model
- **[Configuration Reference](https://incus-compose.org/templated/configuration/)** - Targets, presets, the YAML config file, canonical `INCUS_TEMPLATED_*` environment variables, and HTTP endpoints
- **[Labels & Routing](https://incus-compose.org/templated/labels/)** - Generic instance label matching, IPv4 resolution, and Caddy compressed/structured label specifications
- **[Templates](https://incus-compose.org/templated/templates/)** - Template data, funcs, Prometheus and cluster examples, and the Caddy preset
- **[Examples](https://incus-compose.org/templated/examples/)** - Complete stacks for the Caddy preset and Prometheus `file_sd`
- **[Deployment & Operations](https://incus-compose.org/templated/deployment/)** - Hardening, reboot behavior, and troubleshooting

---

## Support & Community

- **Bug Reports & Issues**: [github.com/lxc/incus-templated/issues](https://github.com/lxc/incus-templated/issues)
- **Community Forum**: [discuss.linuxcontainers.org](https://discuss.linuxcontainers.org)

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md) before submitting pull requests.

---

## License

[Apache 2.0](LICENSE)
