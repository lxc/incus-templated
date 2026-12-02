---
description: How Incus instance labels feed any target template (Caddy, Nginx, HAProxy, Traefik, Prometheus file_sd, DNS zones), plus the built-in Caddy preset reference.
editor: markdown
published: true
title: Labels & Routing
leafwiki_id: erZCvElDR
leafwiki_title: Labels & Routing
leafwiki_created_at: "2026-09-15T22:05:21Z"
leafwiki_updated_at: "2026-09-15T22:05:21Z"
leafwiki_creator_id: system
leafwiki_last_author_id: system
---

# Labels & Routing

`incus-templated` selects running Incus containers and virtual machines by their labels and passes them into any Go template. That can drive anything you can render into a config file and optionally format, validate, and reload - reverse proxies and load balancers (Caddy, Nginx, HAProxy, Traefik, Envoy, Varnish), monitoring discovery (Prometheus `file_sd`, Blackbox Exporter), DNS servers (CoreDNS, BIND, PowerDNS, dnsmasq), or custom services.

The first part of this page covers how labels work for **any** target template. The second part is the complete label reference for the built-in **Caddy preset**, which ships as the main ready-to-use example.

---

## How Labels Work (Any Target)

Every target binds to one label prefix via `--target <label>,...` or `label:` in `--config` (see [Configuration](/configuration#targets)):

```bash
# Built-in Caddy preset (container or local OS)
--target edge,preset=caddy,instance=caddy-1,project=default
--target edge,preset=caddy,path=/etc/caddy/Caddyfile

# Any custom template (Nginx, HAProxy, Prometheus, CoreDNS, ...)
--target web,instance=nginx,project=edge,path=/etc/nginx/nginx.conf,template=nginx.conf.tmpl,validate='nginx -t -c {staging}',reload='nginx -s reload'
--target lb,path=/etc/haproxy/haproxy.cfg,template=haproxy.cfg.tmpl,validate='haproxy -c -f {staging}',reload='systemctl reload haproxy'
--target prom,instance=prometheus,project=monitoring,path=/etc/prometheus/sd/incus.json,template=file_sd.json.tmpl
```

Targets can be repeated, comma- or whitespace-separated in `--target` / `INCUS_TEMPLATED_TARGETS`, or listed in a YAML `--config` file so one `incus-templated` instance can drive multiple unrelated services at once.

### Label Prefixing & Compose Syntax

In Incus, user-defined labels live under the `user.label.` prefix. When using **`incus-compose`**, `user.label.` is automatically prepended to every key under `labels:`.

| In `compose.yaml` | In Incus (`incus config show <instance>`) | In a Go template |
|---|---|---|
| `labels: prom: "node"` | `user.label.prom: "node"` | `.Label` (`"node"`) |
| `labels: prom.port: "9100"` | `user.label.prom.port: "9100"` | `.Labels.port` (`"9100"`) |
| `labels: edge: "example.com,upstream=8080"` | `user.label.edge: "example.com,upstream=8080"` | `.Label` (read by `vhosts .`) |

### Matching Rules & Custom Label Schemas

A running instance is included in a target's `.Instances` slice whenever it carries `user.label.<label>` **or** any nested key `user.label.<label>.*`.

For custom templates, you define whatever sub-keys your template needs:

```yaml
services:
  node-exporter:
    image: quay.io/prometheus/node-exporter:v1.9.1
    labels:
      prom: node
      prom.port: "9100"

  backend:
    image: my-api:latest
    labels:
      lb.backend: api
      lb.port: "8080"
      lb.weight: "10"
```

Inside the template, `.Label` holds the root value (`"node"`), `.Labels` holds every sub-key with `<label>.` stripped (`{{ .Labels.port }}`, `{{ .Labels.weight }}`), and `.Config`, `.Devices`, `.Interfaces`, `.Location`, and `.IPv4` expose the rest of the instance metadata. See [Templates](/templates) for the full template data model and funcs.

---

## IPv4 Address Resolution

Every template can call `.IPv4 "<network>"` on an instance (and the Caddy preset uses the same resolution when `network=` is set):

1. **Target Network Matching**:
   When a network name is provided (e.g. `.IPv4 "internal"` in a template, or `,network=internal` / `<L>.<n>.network` in Caddy labels), `incus-templated` looks for an interface attached to `internal` and returns its first non-loopback IPv4 address.
2. **First Available Non-Loopback IPv4**:
   If no network is specified (or the specified network is not attached), `incus-templated` falls back to the first non-loopback IPv4 address across all attached interfaces.
3. **Loopback & Invalid Address Exclusion**:
   Addresses in `127.0.0.0/8` (loopback) or unparseable addresses are skipped automatically.

---

## Caddy Preset Labels

The built-in `preset=caddy` reads a structured set of labels through its `vhosts` template func to generate reverse proxy blocks, load-balanced upstreams, and redirects. You can combine `preset=caddy` with your own root `template=` to customize the global block or static sites while keeping the preset's commands:

```bash
--target edge,preset=caddy,instance=caddy-prod,project=default,template=edge.caddyfile
```

### Compressed Labels Reference

For a Caddy target bound to prefix `edge`:

| Label | Description | Example |
|---|---|---|
| `user.label.edge` | **(Required)** Domain name(s) to match, with optional flags (e.g. `upstream=8080`, `network=<iface>`, `redir=<url>`, `template=<file>`, `resolvers='1.1.1.1 1.0.0.1'`). Multiple domains are separated by spaces. | `api.example.com,upstream=8080` or `app.lan,network=eth0,template=spa.caddyfile` |
| `user.label.edge.redirs` | Plain redirection domain(s) mapping to primary domain. Options: `,uri` (default), `,no-uri`, or `,template=<file>`. | `www.example.com,no-uri old.example.com,template=redir.caddyfile` |
| `user.label.edge.service` | Custom service name override (defaults to `user.incus-compose.service`). Groups instance replicas together. | `payments-api` |

### Structured Labels Format

As an alternative to compressed single-string label values, the Caddy preset supports a structured label format using individual key-value pairs:

```yaml
services:
  wiki:
    labels:
      caddy-external.0.domain: example.com
      caddy-external.0.upstream: "8080"
      caddy-external.0.redirs.0: www.example.com,uri
      caddy-external.0.redirs.1: wiki.example.com,uri
      caddy-external.0.redirs.2: docs.example.com,uri
      caddy-internal.0.domain: example.com
      caddy-internal.0.upstream: "8080"
      caddy-internal.0.template: internal_acme.caddyfile
      caddy-internal.0.redirs.0: www.example.com,uri,template=internal_acme.caddyfile
      caddy-internal.0.redirs.1: wiki.example.com,uri,template=internal_acme.caddyfile
      caddy-internal.0.redirs.2: docs.example.com,uri,template=internal_acme.caddyfile
```

#### Schema & Keys

For target label `<L>` and route index `<n>` (non-negative integer):

| Label Key | Description | Example |
|---|---|---|
| `<L>.<n>.domain` | **(Required)** Domain name(s) to match for route `<n>`. | `example.com` |
| `<L>.<n>.upstream` | Upstream port (e.g. `8080`), `host:port`, or `none`/`false` to omit `reverse_proxy`. | `"8080"` |
| `<L>.<n>.template` | Custom Caddyfile site template (file in `--templates-dir` or inline) for route `<n>`. | `internal_acme.caddyfile` |
| `<L>.<n>.network` | Network interface name for IP resolution. | `eth0` |
| `<L>.<n>.redir` | Canonical redirect target (instead of upstream). Preserves `{uri}` unless `<L>.<n>.uri` is `"false"`. | `https://new.example.com{uri}` |
| `<L>.<n>.redirs.<m>` | Alias redirect domain with optional flags (e.g. `,uri`, `,no-uri`, `,template=<file>`). | `www.example.com,uri` |
| `<L>.<n>.<flag>` | Any extra key-value pair passed to the vhost template as `.Flags.<flag>`. | `resolvers: "1.1.1.1 1.0.0.1"` |

#### Rules

- **Service is once per instance**: Service name is set per instance (`user.label.<L>.service` or compose service), not per route index.
- **No mixing formats on a single instance**: An instance must use either compressed labels or structured labels for a given target label. Mixing both formats on the same instance logs an error and skips the instance. Different instances in the same project can use different formats.
- **Required domain**: Each route index `<n>` must define `.domain`. If omitted, an error is logged and route `<n>` is skipped.
- **Sparse indices**: Index gaps are valid (e.g. indices `0` and `2` without `1`). Routes are sorted and evaluated numerically.
- **Redirection indices**: Multiple redirect domains use `.redirs.<m>` with ascending numeric indices `<m>`.

---

## Caddy Routing Patterns & Examples

### 1. Simple Reverse Proxy

Routes `http://web.example.test` to port `8080` of the `web` container:

```yaml
services:
  web:
    image: docker.io/library/nginx:alpine
    labels:
      edge: "web.example.test,upstream=8080"
```

Rendered Caddyfile:
```caddyfile
web.example.test {
	reverse_proxy 10.0.1.15:8080
}
```

### 2. Multi-Domain Routing

To match multiple domains for the same service, separate them with spaces:

```yaml
services:
  portal:
    image: docker.io/library/nginx:alpine
    labels:
      edge: "portal.example.com app.example.com,upstream=80"
```

Rendered Caddyfile:
```caddyfile
portal.example.com app.example.com {
	reverse_proxy 10.0.1.18:80
}
```

### 3. Automatic Load Balancing (Multiple Replicas)

When multiple instances define the same `edge` target label, `incus-templated` merges their upstreams into a single sorted load-balanced `reverse_proxy` directive:

```yaml
services:
  api1:
    image: docker.io/library/busybox:latest
    command: httpd -f -p 8080
    labels:
      edge: "api.example.com,upstream=8080"

  api2:
    image: docker.io/library/busybox:latest
    command: httpd -f -p 8080
    labels:
      edge: "api.example.com,upstream=8080"
```

Rendered Caddyfile:
```caddyfile
api.example.com {
	reverse_proxy 10.0.1.20:8080 10.0.1.21:8080
}
```

If `api1` stops, `incus-templated` detects the stop event and updates Caddy to route solely to `api2`. When `api1` restarts, it is automatically restored to the pool.

### 4. Canonical Domain Redirect

To redirect one domain to another:

```yaml
services:
  old-site:
    image: docker.io/library/busybox:latest
    command: sh -c "sleep infinity"
    labels:
      edge: "old.example.com,redir=https://new.example.com{uri}"
```

Rendered Caddyfile:
```caddyfile
old.example.com {
	redir https://new.example.com{uri} permanent
}
```

### 5. Plain Redirections (`<label>.redirs`)

To redirect alternate or legacy domains (such as `www.` or alias domains) to the primary domain without running separate containers:

```yaml
services:
  web:
    image: docker.io/library/nginx:alpine
    labels:
      edge: "example.com,upstream=80"
      edge.redirs: "www.example.com,uri old.example.com,no-uri"
```

Rendered Caddyfile:
```caddyfile
example.com {
	reverse_proxy 10.0.1.15:80
}

www.example.com {
	redir https://example.com{uri} permanent
}

old.example.com {
	redir https://example.com permanent
}
```

Flag options per domain:
- `uri` (default if omitted): preserves the request path and query (`redir https://example.com{uri} permanent`).
- `no-uri`: drops the request path and redirects to root (`redir https://example.com permanent`).
- `template=<file>`: custom template file in `--templates-dir` or absolute path (e.g. `template=redir.caddyfile`) to render the redirect block instead of the default `redir` block.

### 6. Multi-Network Instance (Specific Network)

If an instance is connected to both a private management network (`mgmt`) and an internal service bridge (`appbr0`), explicitly pick the interface for reverse proxying via the `network` flag:

```yaml
services:
  backend:
    image: docker.io/library/nginx:alpine
    labels:
      edge: "backend.internal,upstream=8000,network=appbr0"
```

---

## Next Steps

- Write templates for any service or customize Caddy blocks in [Templates](/templates).
- See a full non-Caddy stack in the [Prometheus Example](/examples/prometheus).
- See structured labels and multiple Caddy targets in the [Caddy Example](/examples/caddy).
