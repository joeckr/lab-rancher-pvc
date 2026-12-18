# GitOps with Flux CD

This repository publishes the `pvc-rancher` wrapper Helm chart ([`deploy/helm/`](../deploy/helm/)) to GitHub Container Registry (GHCR) as an OCI artifact so **Flux CD** can reconcile local-path storage provisioning declaratively.

```text
Git Repo (main) — deploy/helm/
  └── release.yml ──> GHCR OCI Chart (pvc-rancher) ──> Flux HelmRelease ──> local-path-storage
```

---

## Reconciling `pvc-rancher` via Flux `HelmRelease`

Point a Flux `OCIRepository` and `HelmRelease` at the published OCI chart from GHCR:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: pvc-rancher
  namespace: flux-system
spec:
  interval: 1h
  url: oci://ghcr.io/joeckr/charts/pvc-rancher
  ref:
    semver: ">=0.1.0"
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: pvc-rancher
  namespace: flux-system
spec:
  interval: 1h
  targetNamespace: local-path-storage
  chartRef:
    kind: OCIRepository
    name: pvc-rancher
    namespace: flux-system
  values:
    namespace:
      create: true
      name: local-path-storage
    local-path-provisioner:
      namespaceOverride: local-path-storage
      nodePathMap:
        - node: DEFAULT_PATH_FOR_NON_LISTED_NODES
          paths:
            - /var/local/local-path-provisioner
```

> [!NOTE]
> When `namespace.create` is `true`, do not enable `spec.install.createNamespace: true` on the `HelmRelease` — the chart creates and labels `local-path-storage` with `pod-security.kubernetes.io/enforce: privileged` directly.
