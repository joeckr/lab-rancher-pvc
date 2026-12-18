# Security & Hardened Architecture

Standard deployments of Rancher's `local-path-provisioner` encounter two hurdles on **Talos Linux** clusters enforcing Kubernetes **Pod Security Standards (PSS)** `restricted` profiles:

1. **Immutable Filesystem Layout**: Talos Linux enforces an immutable, read-only root filesystem (`/`) where `/opt/local-path-provisioner` is ephemeral or unwritable. Persistent local storage resides under `/var` (`/var/local/local-path-provisioner`).
2. **Pod Security Standards (`restricted`)**: Under cluster-wide `restricted` (or `baseline`) Pod Security Admission (PSA), Kubernetes rejects transient **helper pods** that mount node storage via `hostPath` and execute `mkdir`/`rm -rf` as root (`UID 0`).

---

## Architecture & Security Model

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Namespace: local-path-storage (PSA: privileged)                              │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ Controller Deployment (Upstream subchart, enforces PSS "restricted")   │  │
│  │  • runAsNonRoot: true (UID/GID 65534)                                  │  │
│  │  • readOnlyRootFilesystem: true                                        │  │
│  │  • allowPrivilegeEscalation: false                                     │  │
│  │  • capabilities.drop: ["ALL"]                                          │  │
│  │  • seccompProfile: RuntimeDefault                                      │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                        │
│                        Watches PVCs  │  Spawns transient                      │
│                        & Node status │  helper pods                           │
│                                      ▼                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ Ephemeral Helper Pods (mkdir -m 0777 / rm -rf)                         │  │
│  │  • HostPath Volume: /var/local/local-path-provisioner                  │  │
│  │  • Runs as root briefly to create/remove node volume directories       │  │
│  │  • priorityClassName: system-node-critical                             │  │
│  │  • Scoped CPU/memory requests & limits                                 │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                        │
└──────────────────────────────────────┼───────────────────────────────────────┘
                                       ▼ HostPath mount
┌──────────────────────────────────────────────────────────────────────────────┐
│ Talos Linux Node (Persistent storage at /var/local/local-path-provisioner)   │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Why the Namespace Requires the Privileged PSA Label

Kubernetes Pod Security Admission evaluates pod specifications against standard profiles before admitting them to the API:

- **Restricted & Baseline Profiles**: Strictly prohibit `hostPath` volumes (and `restricted` also prohibits root execution).
- **Helper Pod Requirement**: When a PVC is bound or deleted, `local-path-provisioner` launches a short-lived pod that mounts the node base path via `hostPath` to run `mkdir -m 0777 -p "$VOL_DIR"` or `rm -rf "$VOL_DIR"`. Creating `$VOL_DIR` with `0777` permissions ensures that non-root application pods running in `restricted` workload namespaces can write to their mounted PVCs without permission errors.
- **Solution**: The `local-path-storage` namespace is labeled with `pod-security.kubernetes.io/enforce: privileged` via [`deploy/helm/templates/namespace.yaml`](../deploy/helm/templates/namespace.yaml). This isolates elevated storage lifecycle operations to `local-path-storage` while keeping `restricted` enforcement intact across all workload namespaces.

---

## Controller Pod Hardening (Restricted PSS)

Even though `local-path-storage` permits privileged helper pods, the long-running controller `Deployment` is configured via upstream subchart values in [`deploy/helm/values.yaml`](../deploy/helm/values.yaml) to comply with the `restricted` standard:

| Security Dimension | Restricted Standard Requirement | Controller Configuration |
|---|---|---|
| **Non-Root Execution** | `runAsNonRoot: true` | `runAsNonRoot: true`, `runAsUser: 65534`, `runAsGroup: 65534`, `fsGroup: 65534` |
| **Root Filesystem** | Immutable best practice | `readOnlyRootFilesystem: true` |
| **Privilege Escalation** | `allowPrivilegeEscalation: false` | `allowPrivilegeEscalation: false` |
| **Linux Capabilities** | Drop `ALL` | `capabilities.drop: ["ALL"]` |
| **Seccomp Profile** | `RuntimeDefault` or `Localhost` | `seccompProfile: { type: RuntimeDefault }` |
| **Host Namespaces** | Disallow host network/PID/IPC | Private pod namespaces (`hostUsers: true`) |
| **IaC Misconfig Scanning** | Static policy checks in CI & hooks | `trivy config --severity CRITICAL,HIGH --exit-code 1 --skip-dirs deploy/helm/charts deploy` |
