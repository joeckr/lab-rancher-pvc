# lab-rancher-pvc

A wrapper Helm chart (`pvc-rancher`) around Rancher's official [Local Path Provisioner](https://github.com/rancher/local-path-provisioner) chart (`oci://ghcr.io/rancher/local-path-provisioner/charts`), tailored and hardened for **Talos Linux** clusters enforcing Kubernetes **Pod Security Standards (PSS)** `restricted` profiles.

---

## Features

- **Upstream OCI Dependency (`deploy/helm/`)**:
  - Declares the official `local-path-provisioner` OCI chart (`v0.0.37`, locked via `Chart.lock`) as a Helm dependency instead of forking upstream templates.
  - Automated creation and labeling of the isolated `local-path-storage` namespace with `pod-security.kubernetes.io/enforce: privileged` (`templates/namespace.yaml`) so transient `hostPath` helper pods run while workload namespaces stay `restricted`.
  - Pre-configured Talos Linux persistent storage path defaults (`/var/local/local-path-provisioner`) and `WaitForFirstConsumer` binding mode.
  - Hardened controller `podSecurityContext` and container `securityContext` defaults strictly complying with PSS `restricted` (`UID/GID 65534`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile: RuntimeDefault`).
- **Structured Documentation (`docs/`)**:
  - Dedicated documentation directory for Talos mount configuration, deployment & configuration reference, GitOps reconciliation, security architecture, and PVC provisioning verification.
- **Environment & Tooling (`mise` & `hk`)**:
  - `mise.toml`: Tool version management (`helm`, `betterleaks`, `addlicense`, `trivy`, `actionlint`, `shellcheck`, `zizmor`, `hk`, `pkl`, `tombi`, `yamllint`) and task aliases.
  - `hk.pkl`: Git hooks and checks enforcing Conventional Commits, branch protection, secret scanning (`betterleaks`), Helm linting (`deploy/helm/`), IaC misconfiguration scanning (`trivy config`), workflow linting (`actionlint`), security audits (`zizmor`), YAML/TOML linting, shell checking (`shellcheck`), and license checks.
- **GitHub Actions CI (`.github/workflows/`)**:
  - Reusable workflows powered by [`joeckr/ci-templates`](https://github.com/joeckr/ci-templates) (`v1.25.0`):
    - `lint.yml`: Lints GitHub Actions workflows (`actionlint`), Conventional Commits (`commitlint`), and shell scripts (`shellcheck`).
    - `security.yml`: Scans commits and PRs for secret leaks (`betterleaks`), IaC misconfigurations (`trivy-config` across `deploy/` skipping vendored subcharts), and workflow security audits (`zizmor`).
    - `release.yml`: Automated Semantic Versioning, git tagging, release notes, `deploy/helm/Chart.yaml` version syncing, and publishing the Helm chart to GHCR as an OCI artifact.
    - `test_release.yml`: PR dry-run preview for Semantic Versioning and Helm chart packaging.

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [Deployment Methods](docs/deployment.md) — Talos Linux node storage (`/var/local/local-path-provisioner`, `extraMounts`, dedicated disk `UserVolumeConfig`), Helm install (`deploy/helm/`), and Configuration Reference.
- [GitOps (Flux CD)](docs/gitops.md) — Reconciling the published `pvc-rancher` OCI chart via Flux `OCIRepository` and `HelmRelease`.
- [Security & Hardened Architecture](docs/security.md) — Architecture diagram, why `local-path-storage` requires `privileged` PSA while workload namespaces remain `restricted`, and controller hardening matrix.
- [Testing & Validation](docs/testing.md) — Static checks, StorageClass verification, and testing dynamic PVC provisioning from a `restricted` workload namespace.

---

## Directory Structure

```text
.
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── dependabot-auto-merge.yml
│       ├── lint.yml                 # Lints workflows, commits, and shell scripts
│       ├── security.yml             # Secret scanning, Trivy config scan, and workflow audits
│       ├── release.yml              # Semantic release and Helm chart publishing to GHCR
│       └── test_release.yml         # PR dry-run test for releases and chart packaging
├── deploy/
│   └── helm/
│       ├── Chart.yaml               # Wrapper chart definition & upstream OCI dependency
│       ├── Chart.lock               # Locked upstream local-path-provisioner chart digest
│       ├── values.yaml              # Namespace PSA settings & upstream subchart overrides
│       ├── .helmignore              # Ignore rules for chart packaging
│       └── templates/
│           ├── _helpers.tpl         # Wrapper chart naming and label helpers
│           └── namespace.yaml       # Namespace manifest with privileged PSA labels
├── docs/
│   ├── README.md                    # Documentation index
│   ├── deployment.md                # Talos storage setup, Helm install, and configuration reference
│   ├── gitops.md                    # Flux CD GitOps reconciliation guide
│   ├── security.md                  # Security model, PSA rationale, and controller hardening
│   └── testing.md                   # Validation and restricted PVC provisioning test
├── scripts/
│   └── template.sh                  # Helper script placeholder
├── hk.pkl                           # hk git hooks and checks configuration
├── mise.toml                        # Mise tools and tasks
└── README.md
```

---

## Quick Start & Tasks

### Setup

```sh
# Install tools and git hooks
mise run install
```

### Available Tasks

Run tasks using `mise run <task>`:

| Task | Description | Command |
|---|---|---|
| `install` | Install tools, configure git hooks, and apply GitHub repo settings | `hk install --mise` (depends on `repo-settings`) |
| `repo-settings` | Enable delete-branch-on-merge, security alerts, and branch ruleset via `gh` | `gh repo edit ...` |
| `hk` (or `check`) | Run all project linters and checks | `hk check --all` |
| `helm-d` | Build Helm chart dependencies | `helm dependency build deploy/helm/` |
| `helm-l` | Lint Helm chart | `helm lint deploy/helm/` |
| `helm-t` | Render templates to `rendered.yaml` | `helm template test deploy/helm/ > rendered.yaml` |
| `helm-i` | Install Helm chart to cluster | `helm install test deploy/helm/` |
| `helm-u` | Uninstall Helm chart from cluster | `helm uninstall test` |
| `play` | Test rendered manifests locally with Podman Play Kube | `podman play kube rendered.yaml --publish-all` |
| `play-d` | Stop and remove Podman Play Kube pods | `podman play kube rendered.yaml --down` |
| `logs` | View Podman Compose logs | `podman compose logs -f` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 --skip-dirs deploy/helm/charts deploy` |
| `trivy-fs` | Scan filesystem for vulnerabilities | `trivy fs .` |

---

## Conventional Commits & Releases

Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat: add new feature` -> Triggers a **minor** release (e.g., `v0.1.0` -> `v0.2.0`).
- `fix: resolve issue` -> Triggers a **patch** release (e.g., `v0.1.0` -> `v0.1.1`).
- `feat!: breaking change` -> Triggers a **major** release.
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> Maintenance changes (no release bump).

Upon merging to `main`, the `release.yml` workflow automatically computes the next version, updates `version` and `appVersion` in `deploy/helm/Chart.yaml`, creates a Git tag, publishes a GitHub Release, and packages and pushes the Helm chart to GHCR.

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

Please refer to the `LICENSE` file for details.
