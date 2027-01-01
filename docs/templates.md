# Templates

Every target renders one Go [`text/template`](https://pkg.go.dev/text/template) into one file. A target names its template with `template=<file>` (resolved against `--templates-dir` unless absolute) or takes one from a preset (`preset=caddy`).

A target's own template file is read once, at startup; restart `incus-templated` after editing it. Caddy per-vhost templates are read again on every render, so edits to them apply on the next event.

---

## Template Data

The template is executed with:

| Field | Type | Description |
|---|---|---|
| `.Label` | `string` | The target's label. |
| `.Flags` | `map[string]string` | The target's own extra `key=value` options (e.g. `job=incus`). |
| `.Instances` | `[]Instance` | Every **running** instance carrying the label, sorted by project, then name. |

Each `Instance`:

| Field | Type | Description |
|---|---|---|
| `.Name` | `string` | Instance name. |
| `.Project` | `string` | Incus project. |
| `.Location` | `string` | Cluster member the instance runs on; `none` on a standalone server. |
| `.Label` | `string` | Value of `user.label.<label>`. |
| `.Labels` | `map[string]string` | Keys below the label with the prefix cut: `user.label.prom.port` is `.Labels.port`. |
| `.Config` | `map[string]string` | Full expanded configuration, without `volatile.*` keys. |
| `.Devices` | `map[string]map[string]string` | Expanded devices by name. |
| `.Interfaces` | `[]Interface` | One per NIC: `.Network`, `.Project`, `.IPv4`, `.IPv6`. |
| `.IPv4 "<network>"` | method | First non-loopback IPv4 on that network, or on any network when it has none; `.IPv4 ""` for any. |

A label change, an address change, or a move to another cluster member re-renders the target.

### Missing Values

A label or flag that is not set renders as an empty string, not as `<no value>`. Test for it with `{{ if .Labels.port }}`. Where an empty value would pass the target's checks but be wrong, wrap it in `required` to fail the render instead.

### Failed Renders

When a render fails, the error is logged and each instance is rendered on its own:

- Instances that fail alone are left out of the file, and the rest are deployed.
- When every instance fails, or none does alone, the fault is the target's, and the live file stays as it is.

This finds the right instance only while its part of the output depends on that instance alone. A template that reads across `.Instances` (`index .Instances 1`, `len .Instances`, `$.Instances` inside the `range`) can have an instance left out for a fault that is not its own.

## Template Funcs

Besides the Go built-ins (`index`, `printf`, `len`, `range`, ...):

| Func | Description |
|---|---|
| `json <value>` | JSON-encode a value: `{{ json .Name }}` gives `"web-1"`. |
| `join <list> <sep>` | `strings.Join`. |
| `split <string> <sep>` | `strings.Split`. |
| `required <msg> <value>` | `<value>`, or fail the render with `<msg>` when it is empty. |
| `vhosts .` | Caddy: group the instances into site blocks (see [Caddy Preset](#caddy-preset)). |
| `vhost <v>` | Caddy: render one site block. |

Caddy per-vhost templates get `json`, `join`, `split` and `required` too.

---

## Examples

### Prometheus `file_sd`

Prometheus watches the file itself, so the target needs no commands. [Examples](examples/prometheus.md) has the complete stack, with Prometheus reading the file from its own volume:

```bash
incus-templated run --templates-dir /etc/incus-templated/templates \
  --target prom,path=/etc/prometheus/sd/incus.json,template=file_sd.json.tmpl,job=incus
```

```text
{{/* /etc/incus-templated/templates/file_sd.json.tmpl */}}
[
{{- range $i, $inst := .Instances }}{{ if $i }},{{ end }}
  {
    "targets": [{{ json (printf "%s:%s" ($inst.IPv4 "") $inst.Labels.port) }}],
    "labels": {
      "job": {{ json $.Flags.job }},
      "instance": {{ json $inst.Name }},
      "project": {{ json $inst.Project }},
      "location": {{ json $inst.Location }}
    }
  }
{{- end }}
]
```

```yaml
services:
  node-exporter:
    image: quay.io/prometheus/node-exporter:v1.9.1
    labels:
      prom: node
      prom.port: "9100"
```

### Upstreams on the cluster member's address

When instances sit on a per-member NAT bridge and are reached through a proxy device on the member's address, the upstream depends on where the instance runs. `.Location` follows the instance across members, so the mapping lives in the template. Keep the member addresses on the target as flags (`member.node1=10.0.0.11`) and look them up by location:

```text
{{- range .Instances }}
{{ .Labels.domain }} {
	reverse_proxy {{ required (printf "no member.%s flag" .Location) (index $.Flags (printf "member.%s" .Location)) }}:{{ .Labels.upstream }}
}
{{- end }}
```

```bash
--target edge,path=/etc/caddy/Caddyfile,template=members.caddyfile,format='caddy fmt --overwrite {staging}',reload='caddy reload --config {path}',member.node1=10.0.0.11,member.node2=10.0.0.12
```

Without `required`, an instance on a member with no flag would render `reverse_proxy :8122`, which `caddy validate` accepts and Caddy proxies to localhost. With it, that instance is left out and logged with `no member.node3 flag`, and the other instances keep deploying.

---

## Caddy Preset

`preset=caddy` renders this template (see [Configuration](configuration.md#presets) for the commands it sets):

```caddyfile
{
	admin localhost:2019
}
{{- range vhosts . }}

{{ vhost . }}
{{- end }}
```

`vhosts .` reads the target's instances with the [label rules](labels.md): domains, `upstream=`, `network=`, `redir=`, redirection domains, structured `.N.` routes, and load balancing across instances sharing a domain. `vhost` renders one site block with the block's own `template=` or the default below.

To change the global options block, copy the template above into your own file and point the target at it: `--target edge,preset=caddy,instance=caddy-1,project=default,template=edge.caddyfile`. The preset still provides the commands.

### Default Vhost Template

```caddyfile
{{ .Domain }} {
{{- if .Redirect }}
	redir {{ .Redirect }} permanent
{{- else if .Upstreams }}
	reverse_proxy {{ range $i, $u := .Upstreams }}{{ if $i }} {{ end }}{{ $u }}{{ end }}
{{- end }}
}
```

### Vhost Variables

A per-vhost template is executed with one site block:

| Variable | Type | Description |
|---|---|---|
| `.Domain` | `string` | The domain(s) defined on the instance (`user.label.<prefix>`). |
| `.Service` | `string` | The service name if defined (`user.label.<prefix>.service` or `user.incus-compose.service`). |
| `.Upstreams` | `[]string` | Sorted list of resolved upstream addresses (e.g. `["10.0.1.5:8080", "10.0.1.6:8080"]`). |
| `.Redirect` | `string` | The redirect URL if configured via `redir=<url>` flag on domain. |
| `.Template` | `string` | The raw template name or inline template string (`template=<path>` flag). |
| `.Flags` | `map[string]string` | Custom flags parsed from label definitions (e.g. `example.com,flag1=value1,resolvers='1.1.1.1 1.0.0.1'`). Single or double quotes preserve spaces and commas. |

### Per-Vhost Templates

A label's `template=<value>` flag, or the structured `<n>.template` key, replaces the default template for that site. The value is a file name or the template itself.

#### From the templates directory

Store templates in a directory `incus-templated` can read and pass it as `--templates-dir`. A value with a file extension, such as `spa_site.caddyfile`, is a file in that directory, or an absolute path. If the file does not exist, the instance [fails to render](#failed-renders) and is left out.

```yaml
services:
  web:
    image: docker.io/library/nginx:alpine
    labels:
      edge: "spa.example.com,upstream=8080,template=spa_site.caddyfile"
```

#### Inline

A value that contains `{` or a line break, or has no file extension, is the template itself. Structured labels take it as it is:

```yaml
services:
  web:
    image: docker.io/library/nginx:alpine
    labels:
      edge.0.domain: spa.example.com
      edge.0.upstream: "8080"
      edge.0.template: |
        {{ .Domain }} {
          encode gzip zstd
          reverse_proxy {{ index .Upstreams 0 }}
        }
```

In a compressed label, put the template in quotes, `template='...'`; spaces end an unquoted value.

### Per-Vhost Examples

#### Example 1: Compression and Security Headers

```caddyfile
# /etc/incus-templated/templates/secure_proxy.caddyfile
{{ .Domain }} {
	encode gzip zstd

	header {
		Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
		X-Content-Type-Options "nosniff"
		X-Frame-Options "DENY"
		Referrer-Policy "strict-origin-when-cross-origin"
	}

	reverse_proxy {{ range $i, $u := .Upstreams }}{{ if $i }} {{ end }}{{ $u }}{{ end }}
}
```

**Usage in Compose**:
```yaml
services:
  app:
    image: my-app:latest
    labels:
      edge: "secure.example.com,upstream=3000,template=secure_proxy.caddyfile"
```

#### Example 2: Single-Page Application with an API

Serves static files and proxies `/api/*` to the instance. Caddy reads the files itself, so `/var/www/dist` must be mounted in the Caddy container:

```caddyfile
# /etc/incus-templated/templates/spa_app.caddyfile
{{ .Domain }} {
	handle /api/* {
		reverse_proxy {{ index .Upstreams 0 }}
	}

	handle {
		root * /var/www/dist
		try_files {path} /index.html
		file_server
	}
}
```

#### Example 3: PHP-FPM FastCGI Site

Connects to a container running `php-fpm`. Caddy serves the static files and looks up the PHP scripts, so mount the site at `/var/www/html` in both containers:

```caddyfile
# /etc/incus-templated/templates/php_site.caddyfile
{{ .Domain }} {
	root * /var/www/html
	php_fastcgi {{ index .Upstreams 0 }}
	file_server
}
```

**Usage in Compose**:
```yaml
services:
  wordpress:
    image: docker.io/library/wordpress:fpm-alpine
    labels:
      edge: "blog.example.com,upstream=9000,template=php_site.caddyfile"
```

#### Example 4: Streaming Responses

Sends each part of a response to the client immediately instead of buffering it. WebSockets do not need this:

```caddyfile
# /etc/incus-templated/templates/streaming_proxy.caddyfile
{{ .Domain }} {
	reverse_proxy {{ range $i, $u := .Upstreams }}{{ if $i }} {{ end }}{{ $u }}{{ end }} {
		flush_interval -1
	}
}
```

---

## Validation Safety

Every rendered file is written to `<path>.tmp` and checked by the target's `format` and `validate` commands before it replaces the live file. With the Caddy preset that is `caddy fmt` and `caddy validate`, run inside the Caddy container.

If either fails:

- The command's output is logged.
- The live file is not touched, so the service keeps its working configuration. The `.tmp` file is left for inspection.
- Every change to that file is held back, for all instances, until the cause is fixed. Unlike a [failed render](#failed-renders), a failed check cannot be traced to one instance.
