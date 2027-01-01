# Getting Started

This guide deploys Caddy and `incus-templated` on Incus with `incus-compose`, then routes a first application through it.

---

## Prerequisites

- **Incus**, listening on the network. Check with `incus config get core.https_address`; if it is empty, run `incus config set core.https_address=:8443`.
- **`incus-compose`**. Its [Getting Started](https://incus-compose.org/compose/getting-started/) covers installation and the Incus versions it supports.

---

## Step 1: Create a Trust Token

`incus-templated` talks to Incus over HTTPS and enrolls itself with a one-time trust token. Write the token and your Incus address into a `.env` file next to your `compose.yaml`:

```bash
echo "INCUS_TOKEN=$(incus config trust add --quiet incus-templated)" > .env
echo "INCUS_TEMPLATED_INCUS=https://10.0.1.1:8443" >> .env
```

Replace `10.0.1.1` with an address of the Incus server that containers can reach, such as the bridge address. `incus-compose` loads `.env` automatically.

This token gives full access to Incus. To limit it to some projects, see [Restrict the Certificate](deployment.md#restrict-the-certificate).

---

## Step 2: Define `compose.yaml`

`name: default` sets the Incus project, matching `project=default` in the target. `incus-compose` names instances `<service>-<n>`, so the `caddy` service becomes the instance `caddy-1`.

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
    environment:
      INCUS_TEMPLATED_INCUS: "${INCUS_TEMPLATED_INCUS}"
      INCUS_TEMPLATED_TARGETS: "edge,preset=caddy,instance=caddy-1,project=default"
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

The volumes hold:

- **`config`**: the Caddyfile. `incus-templated` writes to this volume over SFTP.
- **`data`**: Caddy's TLS certificates.
- **`incus-templated`**: the enrolled client certificate (`client.crt` and `client.key`), so the token is needed only once.

Start the stack:

```bash
incus-compose up -d
```

On first start, `incus-templated` reads the token from `/run/secrets/token`, generates a client certificate, and enrolls it with Incus. Later starts reuse the certificate.

---

## Step 3: Route an Application

Add a service with an `edge` label to `compose.yaml`:

```yaml
services:
  web:
    image: docker.io/library/nginx:alpine
    labels:
      edge: "http://web.example.test,upstream=80"
```

The `http://` prefix keeps this test on plain HTTP. With a bare domain such as `web.example.com`, Caddy obtains a certificate and redirects HTTP to HTTPS.

Deploy the service:

```bash
incus-compose up -d web
```

`incus-templated` sees the new instance, resolves its IPv4 address, writes the Caddyfile, validates it inside the Caddy container, and reloads Caddy.

On the Incus host, check that Caddy routes to it:

```bash
curl -H "Host: web.example.test" http://127.0.0.1/
```

---

## Step 4: Check Readiness

`incus-templated` serves health endpoints on port `9153`. The stack does not publish the port, so ask from inside the container:

```bash
incus-compose exec incus-templated wget -qO- http://127.0.0.1:9153/ready
```

It prints `ready` once every monitored project has been read, and fails with a `503` before that or while Incus is unreachable. See [HTTP Endpoints](configuration.md#http-endpoints) for the others.

---

## Alternative: Without a Container

If Caddy runs directly on a host or in a VM, run `incus-templated` next to it and give the target a `path=` instead of `instance=` and `project=`:

```bash
incus-templated run \
  --target edge,preset=caddy,path=/etc/caddy/Caddyfile \
  --remote default \
  --use-remote
```

It writes the file to the local filesystem and runs the `caddy` commands on the same machine. `--use-remote` connects with your Incus CLI configuration, and `--remote` names a remote in it; run `incus remote list` to see yours.

---

## Next Steps

- [Labels & Routing](labels.md): redirects, load balancing, and network selection.
- [Templates](templates.md): customize site blocks or render files for other services.
- [Configuration Reference](configuration.md): every flag and target option.
- [Examples](examples/index.md): complete stacks, including Prometheus `file_sd`.
