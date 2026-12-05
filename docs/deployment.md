# Deployment Methods

This repository packages a Kubernetes wrapper Helm chart ([`deploy/helm/`](../deploy/helm/)) around Rancher's official `local-path-provisioner` OCI chart (`oci://ghcr.io/rancher/local-path-provisioner/charts`), configured out of the box for **Talos Linux** and clusters enforcing Kubernetes **Pod Security Standards (PSS)** `restricted` profiles.

---

## 1. Talos Linux Node Storage

### Default: Persistent `/var` Partition (`/var/local/local-path-provisioner`)

On Talos Linux, `/var` is backed by the persistent `EPHEMERAL` partition and exposed to the `kubelet`. By setting `local-path-provisioner.nodePathMap` to `/var/local/local-path-provisioner` (the default in this chart), dynamic PV provisioning works out of the box without requiring additional disks or machine configuration patches.

If your Talos setup requires explicit `kubelet` bind-mount propagation for `/var/local/local-path-provisioner`, patch `machine.kubelet.extraMounts`:

```yaml
machine:
  kubelet:
    extraMounts:
      - destination: /var/local/local-path-provisioner
        type: bind
        source: /var/local/local-path-provisioner
        options:
          - bind
          - rshared
          - rw
```

### Optional: Dedicated Disk via Talos `UserVolumeConfig`

If you prefer to back local PVs with a dedicated secondary disk using a Talos `UserVolumeConfig` (which mounts under `/var/mnt/<name>`):

1. Apply a `UserVolumeConfig` and expose the mount to `kubelet`:

   ```yaml
   machine:
     kubelet:
       extraMounts:
         - destination: /var/mnt/local-path-provisioner
           type: bind
           source: /var/mnt/local-path-provisioner
           options:
             - bind
             - rshared
             - rw
   ---
   apiVersion: v1alpha1
   kind: UserVolumeConfig
   name: local-path-provisioner
   provisioning:
     diskSelector:
       match: "!system_disk"
     minSize: 100GB
     maxSize: 100GB
   ```

2. Override `nodePathMap` when installing the chart:

   ```yaml
   local-path-provisioner:
     nodePathMap:
       - node: DEFAULT_PATH_FOR_NON_LISTED_NODES
         paths:
           - /var/mnt/local-path-provisioner
   ```

---

## 2. Installing via Helm (`deploy/helm/`)

### Build Dependencies, Lint, and Render

Fetch the locked upstream subchart, lint, and render manifests locally:

```sh
# Download upstream chart dependency into deploy/helm/charts/
mise run helm-d

# Lint wrapper chart
mise run helm-l

# Render manifests to rendered.yaml
mise run helm-t
```

### Install to Cluster

Deploy the chart to your connected Kubernetes cluster:

```sh
mise run helm-i
# or:
# helm dependency build deploy/helm/
# helm install pvc-rancher deploy/helm/
```

> [!NOTE]
> When `namespace.create` is `true` (default), the chart creates and labels the `local-path-storage` namespace directly — do not pass `--create-namespace` to `helm install`. If `local-path-storage` already exists in your cluster, set `namespace.create=false` and ensure the namespace carries `pod-security.kubernetes.io/enforce=privileged`.

### Uninstall

```sh
mise run helm-u
```

---

## 3. Configuration Reference

Key parameters in [`deploy/helm/values.yaml`](../deploy/helm/values.yaml) (any upstream [local-path-provisioner chart value](https://github.com/rancher/local-path-provisioner/blob/v0.0.37/deploy/chart/local-path-provisioner/values.yaml) can be passed under `local-path-provisioner:`):

| Parameter | Description | Default |
|---|---|---|
| `namespace.create` | Create and label the target namespace | `true` |
| `namespace.name` | Target namespace name | `local-path-storage` |
| `namespace.podSecurity.enforce` | Pod Security Admission `enforce` level | `privileged` |
| `local-path-provisioner.namespaceOverride` | Namespace for subchart resources (keep aligned with `namespace.name`) | `local-path-storage` |
| `local-path-provisioner.nodePathMap` | Node path configuration for volume storage | `[{node: DEFAULT_PATH_FOR_NON_LISTED_NODES, paths: [/var/local/local-path-provisioner]}]` |
| `local-path-provisioner.storageClass.create` | Create StorageClass | `true` |
| `local-path-provisioner.storageClass.name` | StorageClass name | `local-path` |
| `local-path-provisioner.storageClass.provisionerName` | Provisioner identifier | `rancher.io/local-path` |
| `local-path-provisioner.storageClass.defaultClass` | Mark as cluster default StorageClass | `true` |
| `local-path-provisioner.storageClass.volumeBindingMode` | Binding mode (`Immediate` or `WaitForFirstConsumer`) | `WaitForFirstConsumer` |
| `local-path-provisioner.storageClass.reclaimPolicy` | Reclaim policy (`Delete` or `Retain`) | `Delete` |
| `local-path-provisioner.podSecurityContext.runAsNonRoot` | Enforce non-root pod execution on controller | `true` |
| `local-path-provisioner.podSecurityContext.runAsUser` | Controller UID | `65534` |
| `local-path-provisioner.securityContext.readOnlyRootFilesystem` | Read-only root filesystem on controller | `true` |
| `local-path-provisioner.securityContext.capabilities.drop` | Dropped capabilities on controller | `["ALL"]` |
