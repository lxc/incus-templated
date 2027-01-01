# incus-templated

Config files that follow your [Incus](https://linuxcontainers.org/incus/) instances: a Go template per target, re-rendered and deployed on every instance lifecycle event.

`incus-templated` watches the Incus event stream, renders a Go template from instance labels, checks the result with your own format and validate commands, and writes it into an instance's storage volume over SFTP or onto the local filesystem.

The built-in Caddy preset does this for Caddyfiles, as shown below. [Prometheus `file_sd`](examples/prometheus.md) needs only a template, and [Templates](templates.md) covers any other service configured from files: Nginx, HAProxy, Traefik, Envoy, CoreDNS or BIND zones.

```mermaid
flowchart TD
    Incus["Incus API (Events & Control)"] -->|instance events| Chain["ievent Chain<br/>(source &rarr; debounce &rarr; enricher)"]
    Chain --> Plugin["incus-templated Plugin"]

    subgraph Storage["Incus Storage Pool"]
        Vol[("custom/config volume<br/>mounted at /config")]
    end

    subgraph Caddy["Serving Caddy Container"]
        CaddyProc["caddy:2.11.4-alpine<br/>(admin localhost:2019)"]
    end

    Plugin -->|"1. SFTP write (Caddyfile.tmp)"| Vol
    Plugin -->|"2. Incus exec ('caddy fmt' & 'caddy validate')"| CaddyProc
    Plugin -->|"3. SFTP atomic rename (Caddyfile.tmp &rarr; Caddyfile)"| Vol
    Plugin -->|"4. Incus exec ('caddy reload')"| CaddyProc
```

## Quick Example

Label a service in `compose.yaml`:

```yaml
services:
  api:
    image: docker.io/library/busybox:latest
    command: httpd -f -p 8080
    labels:
      edge: "api.example.com,upstream=8080"
```

Run `incus-templated` with a target for that label:

```bash
incus-templated run --target edge,preset=caddy,instance=caddy-1,project=default
```

It discovers `api`, resolves its IPv4 address, and deploys this Caddyfile into the `caddy-1` instance:

```caddyfile
{
	admin localhost:2019
}

api.example.com {
	reverse_proxy 10.0.1.42:8080
}
```

When you scale, stop, start, or rename instances, the file is rendered again and Caddy reloads. [Getting Started](getting-started.md) has the complete stack.

---

## Key Highlights

- **Any template**: each target renders its own Go template with the labeled instances' names, labels, addresses, cluster member and devices. The Caddy preset adds per-vhost templates on top.
- **Checked before it is live**: the file is staged, run through your optional format and validate commands, and swapped in atomically. A file that fails validation never replaces the live one.
- **Survives reboots**: files are written to the instance's own storage volume, so the service starts with the current file, even when `incus-templated` is down.
- **No exposed admin port**: Caddy's admin API stays on `localhost:2019` inside its container; reloads run through Incus exec.
- **No churn on startup**: nothing is deployed until every monitored project has been read once.

---

## Documentation

- [Getting Started](getting-started.md) - prerequisites and a first deployment with Caddy
- [Configuration Reference](configuration.md) - targets, presets, the config file, flags, environment variables, and HTTP endpoints
- [Deployment & Operations](deployment.md) - hardening, reboot behavior, and troubleshooting
- [Labels & Routing](labels.md) - how labels select instances, and the Caddy preset's label reference
- [Templates](templates.md) - template data and funcs, the Caddy preset, and per-vhost templates
- [Examples](examples/index.md) - complete stacks for Caddy and Prometheus
- [Architecture & Security](architecture.md) - process isolation, volume resolution, and the concurrency model
