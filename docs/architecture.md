# Architecture & Security

How `incus-templated` is isolated from the services it configures, how a file reaches an instance, and how events become deployments.

---

## Two-Process Security Model

`incus-templated` runs apart from the service it configures. With Caddy, that gives two isolated processes:

```mermaid
flowchart TD
    subgraph ControlPlane["Control Plane (Private)"]
        CC["incus-templated Controller"]
        Credentials[("Incus Client Certificate<br/>(/var/lib/incus-templated)")]
        CC --- Credentials
    end

    subgraph DataPlane["Data Plane (Public)"]
        Caddy["Caddy Reverse Proxy"]
        Ports["Public Ports 80 / 443"]
        Ports --- Caddy
    end

    IncusDaemon["Incus Daemon API<br/>(HTTPS / Unix Socket)"]

    CC -->|"1. Subscribes to events<br/>2. Discovers instances"| IncusDaemon
    CC -->|"3. SFTP directly to storage volume"| StorageVolume[("Incus Storage Volume<br/>(config)")]
    CC -->|"4. Exec 'caddy fmt', 'validate' & 'reload'"| Caddy

    StorageVolume -.->|mounted at /config| Caddy
```

### Process Separation Boundaries

| Property | `incus-templated` | `caddy` |
|---|---|---|
| **Role** | Control-plane event listener & config reconciler | Data-plane HTTP/HTTPS reverse proxy |
| **Network Exposure** | `:9153` for health and metrics; does not need to be published | Public ports `80` and `443` |
| **Incus Credentials** | Holds client TLS certificate or trust token | **None** (zero access to Incus API) |
| **Caddy Admin API** | Accesses via in-container exec (`caddy reload`) | Bound to `localhost:2019` inside container |
| **Disk Access** | Writes to storage volume via Incus SFTP | Mounts `/config` and `/data` storage volumes |

Because Caddy holds no Incus credentials and its Admin API is bound strictly to `localhost:2019`, a compromised proxy or backend finds no credentials for the Incus API.

### Labels Are Trusted Input

Anyone who can set `user.label.*` on an instance in a monitored project can change the rendered file. With the Caddy preset they can claim any domain, and an [inline template](templates.md#inline) can add arbitrary Caddyfile directives. Monitor only projects whose users you trust with that, using [`--project`](deployment.md#limit-the-monitored-projects).

---

## Storage Volume Resolution & Direct SFTP Deployer

A target instance keeps its file in an Incus custom storage volume, e.g. Caddy's `config` volume mounted at `/config`. The diagram follows the Caddy preset; any target with its own commands goes through the same steps.

`incus-templated` does not mount that volume itself. Everything goes through the Incus API:

```mermaid
sequenceDiagram
    participant P as incus-templated Plugin
    participant API as Incus API
    participant Vol as Incus Storage Volume
    participant C as Caddy Container

    P->>API: GetInstance(project, instance)
    API-->>P: Instance device configuration
    Note over P: resolveVolume finds the disk device<br/>mounted at /config

    alt Custom Storage Volume Attached
        P->>API: GetStoragePoolVolumeFileSFTP(pool, "custom", name)
        API-->>P: sftp.Client (volume root)
    else No Volume Device
        P->>API: GetInstanceFileSFTP(project, instance)
        API-->>P: sftp.Client (container root)
    end

    P->>Vol: Create & write /Caddyfile.tmp
    
    alt Container is Running
        P->>API: ExecInstance("caddy fmt --overwrite /config/Caddyfile.tmp")
        API->>C: caddy fmt
        C-->>P: exit code 0
        P->>API: ExecInstance("caddy validate --config /config/Caddyfile.tmp")
        API->>C: caddy validate
        C-->>P: exit code 0
        P->>Vol: sftp.PosixRename("/Caddyfile.tmp", "/Caddyfile")
        P->>API: ExecInstance("caddy reload --config /config/Caddyfile --adapter caddyfile")
        API->>C: caddy reload
    else Container is Stopped (Cold Staging)
        P->>Vol: sftp.PosixRename("/Caddyfile.tmp", "/Caddyfile")
        Note over P,Vol: Staged directly onto volume.<br/>Caddy boots with it on start.
    end
```

### Key Deployment Invariants

1. **Volume Resolution (`resolveVolume`)**:
   `deploy()` inspects the instance's expanded devices for a disk device whose mount path contains the target `path`, the deepest one if mounts are nested, and takes its `pool` and `source`. Without one, the file is written to the instance's root filesystem.
2. **Cold Staging (Reboot & Crash Survival)**:
   If the instance is stopped, the file is still updated, without checks, and the instance reads it on start. If the instance started while the file was being written, its `reload` runs, since the service may have read the previous file.
3. **Atomic Swapping**:
   `incus-templated` never writes directly over the live file. It writes to `<path>.tmp` and renames it with `sftp.PosixRename` after the target's `format` and `validate` commands succeed in the instance. The live file keeps its mode, and a new one is `0644`.
4. **Failure Isolation**:
   An instance that [fails to render](templates.md#failed-renders) is left out and the rest are deployed. A file that fails `format` or `validate` never replaces the live one.

### Local Deployment (`--target <label>,path=<path>`)

When `incus-templated` runs on the same host, container, or VM as the service reading the file:

- **Filesystem Staging**: Writes `<path>.tmp` in the target directory and atomically swaps it in via `os.Rename`. The live file keeps its mode, and a new one is `0644`.
- **Local Commands**: Runs the target's `format`, `validate` and `reload` on the local machine. A failed reload is retried; the file is already in place for the next start.
- **Same Event Loop**: Local and instance targets are reconciled together.

---

## Concurrency Model

All state in `templated.Plugin` (`instances`, `removed`, `chain`, and the hashes of what was last deployed) belongs to the goroutine running `p.Run(ctx)`:

```mermaid
flowchart LR
    subgraph ieventChain["ievent Chain"]
        Next["next(ev)"]
    end

    Event[Incoming Event] --> Handle["p.Handle(ev)"]
    Handle --> Next
    Handle -->|non-blocking send| Inbox[("p.inbox (chan *Event)")]
    
    subgraph RunLoop["p.Run(ctx) Single Goroutine"]
        Inbox --> RunSelect{select}
        CommandIn[p.commandIn] --> RunSelect
        Ctx[ctx.Done] --> RunSelect
        
        RunSelect -->|event| Process["processEvent()"]
        Process --> Reconcile["reconcile()"]
        Expired[p.expired] --> RunSelect
    end

    Reconcile -->|rendered bytes| Deploy["deploy goroutine<br/>(one per target)"]
    Deploy -->|hash on success| RunSelect
```

- **No Mutexes**: `Plugin` needs no locks or atomics, because no other goroutine touches its state.
- **Sequential Event Processing**: Events delivered by `Handle()` are placed into a buffered inbox channel (`p.inbox`) and forwarded along the `ievent` chain immediately.
- **Ordered Reconciles**: `processEvent()` and `reconcile()`, which renders every target, execute only on the `Run()` goroutine.
- **Deploys on the Side**: Each changed target is deployed on its own goroutine, so a slow reload does not block events. It gets the rendered bytes and sends back their hash on success. A newer render of the same target cancels the deploy still running.
- **Graceful Drain**: When the chain receives a shutdown command (`iutil.CommandDrain`), `p.Run` drains remaining events in `p.inbox` via `drainInbox()`, forwards the drain command to `p.commandOut`, and exits cleanly.

---

## Warm Gating on Chain State

`incus-templated` coordinates with the `ievent` enricher to avoid flapping routes during startup or daemon reconnection:

- **Cold State (`iutil.ChainCold`)**:
  When the process starts, the enricher performs an initial fleet sweep of all monitored projects. During this sweep, instance events are recorded into `p.instances`, but **all deployments are gated and paused**.
- **Warm State (`iutil.ChainWarm`)**:
  Once the sweep finishes, the enricher emits `ActionSweepEnd`. `incus-templated` transitions to `ChainWarm` and performs a single initial `reconcile()` deploying every target.
- **Disconnection Handling**:
  If the Incus event stream disconnects, the state drops to `ChainCold`. Every target keeps its last good file while `incus-templated` reconnects and re-synchronizes the fleet.
