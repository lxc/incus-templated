---
description: Caddy reverse proxy routes generated from instance labels with the built-in preset.
editor: markdown
published: true
title: Caddy
leafwiki_id: JOQbf-iFR
leafwiki_title: Caddy
leafwiki_created_at: "2026-11-15T14:46:23Z"
leafwiki_updated_at: "2026-11-15T14:46:23Z"
leafwiki_creator_id: system
leafwiki_last_author_id: system
---

# Caddy

For a single Caddy instance, start with the walkthrough in
[Getting Started](/getting-started): a Caddy container, `incus-templated`, and
an application whose label becomes a site block. A basic target needs only the
label, the instance, and its project:

```bash
--target edge,preset=caddy,instance=caddy-1,project=default
```

The rest of this page walks through a full multi-target production stack with
split **external** (public) and **internal** (LAN) Caddy instances, static site
hosting, shared Let's Encrypt certificates, custom target templates, and
per-vhost templates.

- [Labels & Routing](/labels) - generic label matching, Caddy compressed and
  structured label syntax, load balancing, redirects, and network selection.
- [Templates](/templates#caddy-preset) - the preset's template and per-vhost
  templates.
- [Deployment & Operations](/deployment) - volume lifecycle, reboot survival,
  and troubleshooting.

---

## Split External & Internal Caddy

In this deployment, a single `incus-templated` container manages two Caddy
instances:

- **`external`**: publishes ports `80` and `443`, serves public routes, and
  obtains Let's Encrypt ACME certificates stored in the shared `data` volume.
- **`internal`**: listens on the internal network only (for split-horizon DNS)
  and mounts the same `data` volume so it reuses the Let's Encrypt certificates
  acquired by `external` without running its own ACME challenge.

## Layout

```text
.
|-- .env
|-- compose.yaml
|-- sites/
|   `-- example.com/
|       `-- index.html
`-- templates/
    |-- external.caddyfile
    |-- internal.caddyfile
    |-- internal_acme.caddyfile
    |-- mail.caddyfile
    `-- mail_internal.caddyfile
```

## `compose.yaml`

```yaml
name: caddy

services:
  external:
    image: docker.io/library/caddy:2.11.4-alpine
    container_name: external
    restart: unless-stopped
    volumes:
      - config-external:/config
      - logs-external:/var/log/caddy/
      - data:/data
      - ./sites:/var/www:ro
    command: |
      sh -c 'if [ ! -f /config/Caddyfile ]; then echo -e "{\n\tadmin localhost:2019\n}\n:80 {\n\trespond \"Caddy initializing...\" 503\n}\n" > /config/Caddyfile; fi; exec caddy run --config /config/Caddyfile --adapter caddyfile'
    healthcheck:
      # 127.0.0.1, not localhost: Caddy's admin listens on IPv4 and localhost may resolve to ::1.
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1:2019/config/"]
      interval: 5s
      retries: 12
    ports:
      - published: 80
        target: 80
      - published: 443
        target: 443
    networks:
      default:
        ipv4_address: 10.0.1.5/24
        x-incus:
          ipv4.gateway: 10.0.1.1

  internal:
    image: docker.io/library/caddy:2.11.4-alpine
    container_name: internal
    restart: unless-stopped
    volumes:
      - config-internal:/config
      - logs-internal:/var/log/caddy/
      - data:/data
      - ./sites:/var/www:ro
    command: |
      sh -c 'if [ ! -f /config/Caddyfile ]; then echo -e "{\n\tadmin localhost:2019\n}\n:80 {\n\trespond \"Caddy initializing...\" 503\n}\n" > /config/Caddyfile; fi; exec caddy run --config /config/Caddyfile --adapter caddyfile'
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1:2019/config/"]
      interval: 5s
      retries: 12
    networks:
      default:
        ipv4_address: 10.0.1.6/24
        x-incus:
          ipv4.gateway: 10.0.1.1

  templated:
    image: ghcr.io/lxc/incus-templated/incus-templated:1.0.0-beta.2
    container_name: templated
    restart: unless-stopped
    depends_on:
      external:
        condition: service_healthy
      internal:
        condition: service_healthy
    environment:
      INCUS_TEMPLATED_INCUS: "${INCUS_TEMPLATED_INCUS}"
      INCUS_TEMPLATED_DATA_DIR: "/var/lib/incus-templated"
      INCUS_TEMPLATED_TARGETS: >-
        caddy-external,preset=caddy,project=caddy,instance=external,template=external.caddyfile
        caddy-internal,preset=caddy,project=caddy,instance=internal,template=internal.caddyfile
      INCUS_TEMPLATED_HTTP_ADDRESS: ":9153"
      INCUS_TEMPLATED_LOG: "INFO"
      INCUS_TEMPLATED_TEMPLATES_DIR: "/etc/incus-templated/templates"
    secrets:
      - token
    volumes:
      - incus-templated:/var/lib/incus-templated
      - ./templates:/etc/incus-templated/templates:ro

secrets:
  token:
    environment: INCUS_TOKEN

volumes:
  config-external:
  logs-external:
  config-internal:
  logs-internal:
  data:
  incus-templated:

networks:
  default:
    external: true
    name: incusbr0
```

Each Caddy container gets its own `config-*` and `logs-*` volume while sharing
`data` and `./sites`. Both targets use `preset=caddy` so `incus-templated`
still supplies `/config/Caddyfile`, `caddy fmt`, `caddy validate`, and
`caddy reload`, while replacing the root template with `external.caddyfile` and
`internal.caddyfile`.

---

## Templates

### `templates/external.caddyfile`

Target template for `external`. Keeps static redirects and static sites in the
file, then appends every vhost discovered from `caddy-external` labels:

```caddyfile
{
	admin localhost:2019
}

www.example.com {
	redir https://example.com
}

legacy.example.org {
	redir https://example.com
}

example.com:443 {
	log {
		output file /var/log/caddy/example.com-access.log
	}

	root * /var/www/example.com
	encode
	handle_errors {
		rewrite * /
		file_server
	}
	file_server
}
{{- range vhosts . }}

{{ vhost . }}
{{- end }}
```

### `templates/internal.caddyfile`

Target template for `internal`. Serves the same static site using the
certificate fetched by `external`, then appends every vhost discovered from
`caddy-internal` labels:

```caddyfile
{
	admin localhost:2019
}

example.com {
	tls /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/example.com/example.com.crt /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/example.com/example.com.key
	log {
		output file /var/log/caddy/example.com-access.log
	}

	root * /var/www/example.com
	encode
	handle_errors {
		rewrite * /
		file_server
	}
	file_server
}
{{- range vhosts . }}

{{ vhost . }}
{{- end }}
```

### `templates/internal_acme.caddyfile`

Per-vhost template for `caddy-internal` routes. Reuses `external`'s Let's
Encrypt certificate from `/data` and writes a per-domain access log for both
reverse proxies and redirects:

```caddyfile
{{ .Domain }} {
	tls /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/{{ .Domain }}/{{ .Domain }}.crt /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/{{ .Domain }}/{{ .Domain }}.key
	log {
		output file /var/log/caddy/{{ .Domain }}-access.log
	}
{{- if .Redirect }}
	redir {{ .Redirect }} permanent
{{- else if .Upstreams }}
	reverse_proxy {{ range $i, $u := .Upstreams }}{{ if $i }} {{ end }}{{ $u }}{{ end }}
{{- end }}
}
```

### `templates/mail.caddyfile`

Per-vhost template for `caddy-external` when an upstream (such as Mailu or a
webmail gateway) expects explicit `X-Real-IP` and `X-Forwarded-Proto` headers:

```caddyfile
{{ .Domain }} {
	reverse_proxy {{ index .Upstreams 0 }} {
		header_up X-Real-IP {remote_host}
		header_up X-Forwarded-Proto {scheme}
	}
}
```

### `templates/mail_internal.caddyfile`

Per-vhost template for `caddy-internal` combining shared certificate reuse,
per-domain logging, and the forwarded headers:

```caddyfile
{{ .Domain }} {
	tls /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/{{ .Domain }}/{{ .Domain }}.crt /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/{{ .Domain }}/{{ .Domain }}.key
	log {
		output file /var/log/caddy/{{ .Domain }}-access.log
	}
{{- if .Redirect }}
	redir {{ .Redirect }} permanent
{{- else if .Upstreams }}
	reverse_proxy {{ range $i, $u := .Upstreams }}{{ if $i }} {{ end }}{{ $u }}{{ end }} {
		header_up X-Real-IP {remote_host}
		header_up X-Forwarded-Proto {scheme}
	}
{{- end }}
}
```

---

## Labeling Workloads

Services in any Incus project can expose themselves to `external`, `internal`,
or both using compressed or structured labels.

### Public + internal app with alias redirects

```yaml
services:
  docs:
    image: my-docs:latest
    labels:
      caddy-external.0.domain: docs.example.com
      caddy-external.0.upstream: "8080"
      caddy-external.0.redirs.0: www.docs.example.com,uri
      caddy-external.0.redirs.1: wiki.example.com,uri
      caddy-internal.0.domain: docs.example.com
      caddy-internal.0.upstream: "8080"
      caddy-internal.0.template: internal_acme.caddyfile
      caddy-internal.0.redirs.0: www.docs.example.com,uri,template=internal_acme.caddyfile
      caddy-internal.0.redirs.1: wiki.example.com,uri,template=internal_acme.caddyfile
```

### Internal-only app with a public redirect

Publish a redirect on `external` (so `external` still fetches the ACME
certificate and redirects external visitors) while proxying directly on
`internal`:

```yaml
services:
  tracker:
    image: my-tracker:latest
    labels:
      caddy-external: "tracker.example.com,redir=https://example.com{uri}"
      caddy-internal: "tracker.example.com,upstream=8001,template=internal_acme.caddyfile"
```

### Multi-domain service with custom proxy headers

```yaml
services:
  mail:
    image: my-mail-front:latest
    labels:
      caddy-external.0.domain: mail.example.com
      caddy-external.0.upstream: "80"
      caddy-external.0.template: mail.caddyfile
      caddy-external.1.domain: webmail.example.com
      caddy-external.1.upstream: "80"
      caddy-external.1.template: mail.caddyfile
      caddy-internal.0.domain: mail.example.com
      caddy-internal.0.upstream: "80"
      caddy-internal.0.template: mail_internal.caddyfile
      caddy-internal.1.domain: webmail.example.com
      caddy-internal.1.upstream: "80"
      caddy-internal.1.template: mail_internal.caddyfile
```

---

## Run It

Create `.env` with a one-time trust token and your Incus HTTPS endpoint:

```bash
cat <<EOF > .env
INCUS_TOKEN=$(incus config trust add --quiet incus-templated)
INCUS_TEMPLATED_INCUS=https://10.0.1.1:8443
EOF
```

Start the stack:

```bash
incus-compose up -d
```

### Inspect the Rendered Caddyfiles

`external` receives the public ACME-managed routes:

```bash
incus-compose exec external cat /config/Caddyfile
```

```caddyfile
{
	admin localhost:2019
}

www.example.com {
	redir https://example.com
}

legacy.example.org {
	redir https://example.com
}

example.com:443 {
	log {
		output file /var/log/caddy/example.com-access.log
	}

	root * /var/www/example.com
	encode
	handle_errors {
		rewrite * /
		file_server
	}
	file_server
}

docs.example.com {
	reverse_proxy 10.10.0.17:8080
}

www.docs.example.com {
	redir https://docs.example.com{uri} permanent
}

wiki.example.com {
	redir https://docs.example.com{uri} permanent
}

tracker.example.com {
	redir https://example.com{uri} permanent
}

mail.example.com {
	reverse_proxy 10.10.0.25:80 {
		header_up X-Real-IP {remote_host}
		header_up X-Forwarded-Proto {scheme}
	}
}

webmail.example.com {
	reverse_proxy 10.10.0.25:80 {
		header_up X-Real-IP {remote_host}
		header_up X-Forwarded-Proto {scheme}
	}
}
```

`internal` receives the LAN routes reusing the shared certificates:

```bash
incus-compose exec internal cat /config/Caddyfile
```

```caddyfile
{
	admin localhost:2019
}

example.com {
	tls /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/example.com/example.com.crt /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/example.com/example.com.key
	log {
		output file /var/log/caddy/example.com-access.log
	}

	root * /var/www/example.com
	encode
	handle_errors {
		rewrite * /
		file_server
	}
	file_server
}

docs.example.com {
	tls /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/docs.example.com/docs.example.com.crt /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/docs.example.com/docs.example.com.key
	log {
		output file /var/log/caddy/docs.example.com-access.log
	}
	reverse_proxy 10.10.0.17:8080
}

www.docs.example.com {
	tls /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/www.docs.example.com/www.docs.example.com.crt /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/www.docs.example.com/www.docs.example.com.key
	log {
		output file /var/log/caddy/www.docs.example.com-access.log
	}
	redir https://docs.example.com{uri} permanent
}

wiki.example.com {
	tls /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/wiki.example.com/wiki.example.com.crt /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/wiki.example.com/wiki.example.com.key
	log {
		output file /var/log/caddy/wiki.example.com-access.log
	}
	redir https://docs.example.com{uri} permanent
}

tracker.example.com {
	tls /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/tracker.example.com/tracker.example.com.crt /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/tracker.example.com/tracker.example.com.key
	log {
		output file /var/log/caddy/tracker.example.com-access.log
	}
	reverse_proxy 10.10.0.18:8001
}

mail.example.com {
	tls /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/mail.example.com/mail.example.com.crt /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/mail.example.com/mail.example.com.key
	log {
		output file /var/log/caddy/mail.example.com-access.log
	}
	reverse_proxy 10.10.0.25:80 {
		header_up X-Real-IP {remote_host}
		header_up X-Forwarded-Proto {scheme}
	}
}

webmail.example.com {
	tls /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/webmail.example.com/webmail.example.com.crt /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/webmail.example.com/webmail.example.com.key
	log {
		output file /var/log/caddy/webmail.example.com-access.log
	}
	reverse_proxy 10.10.0.25:80 {
		header_up X-Real-IP {remote_host}
		header_up X-Forwarded-Proto {scheme}
	}
}
```

---

## Notes

- **Certificate ordering**: `internal` references certificate files created by
  `external` under `/data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/<domain>/`.
  A new domain must first obtain its certificate through `external` (so the
  `.crt` and `.key` exist on the shared `data` volume) before `caddy validate`
  inside `internal` will accept a block referencing those files.
- **Internal-only domains without ACME**: If a domain only exists on `internal`
  and never goes through `external`, omit `template=internal_acme.caddyfile` so
  it uses the default vhost block (or Caddy's `tls internal`).
- **Split-horizon DNS**: Point public DNS records to `external` and internal
  LAN DNS records to `internal` (`10.0.1.6`).
- **Template reloading**: The target templates (`external.caddyfile`,
  `internal.caddyfile`) are read once at startup, so restart `templated`
  (`incus-compose restart templated`) after editing them. Per-vhost templates
  (`internal_acme.caddyfile`, `mail.caddyfile`, `mail_internal.caddyfile`) are
  re-read from `./templates` on every render and apply on the next event.
