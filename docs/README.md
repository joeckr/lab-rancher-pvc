# Documentation

Detailed documentation for `lab-rancher-pvc` lives in this directory, keeping the root [`README.md`](../README.md) focused on a high-level overview and quick start.

## Contents

- [Deployment Methods](deployment.md) — Talos Linux node storage (`/var/local/local-path-provisioner`, `extraMounts`, dedicated disk `UserVolumeConfig`), Helm deployment (`deploy/helm/`), and full configuration reference.
- [GitOps (Flux CD)](gitops.md) — Reconciling the published GHCR OCI wrapper chart (`pvc-rancher`) via Flux `OCIRepository` and `HelmRelease`.
- [Security & Hardened Architecture](security.md) — Architecture & security model, why `local-path-storage` requires the `privileged` PSA label, and controller pod `restricted` PSS hardening.
- [Testing & Validation](testing.md) — Static checks (`hk`, `helm lint`, `trivy config`), verifying StorageClass/controller health, and end-to-end PVC provisioning from a `restricted` workload namespace.
