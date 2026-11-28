# git-ops

GitOps repository for the homelab Kubernetes cluster. [Argo CD](https://argo-cd.readthedocs.io/) watches this repo and syncs the cluster to match it, using Kustomize (and Helm charts rendered through Kustomize).

## How it works

An app-of-apps pattern: `bootstrap/root-app.yaml` is applied once by hand, and it manages everything under `apps/`.

```
root-app                      (bootstrap/root-app.yaml)
└── apps/
    ├── platform              Application     → platform/
    ├── hello-app             ApplicationSet  → projects/hello-world-app/overlays/{dev,staging,prod}
    └── forgejo-runner        ApplicationSet  → runners/forgejo-runner/overlays/dev
```

All applications sync automatically with `prune` and `selfHeal` enabled. Changes merged to `main` are applied to the cluster, resources removed from Git are deleted, and manual edits in the cluster are reverted.

## Repository layout

| Path | Contents |
| --- | --- |
| `bootstrap/` | `argocd` namespace and the root application |
| `apps/` | Argo CD `Application` and `ApplicationSet` definitions |
| `platform/` | Cluster-wide services |
| `projects/` | Application workloads (Kustomize base and per-environment overlays) |
| `runners/` | CI runners |

## Components

### Platform

| Component | Version | Namespace | Purpose |
| --- | --- | --- | --- |
| [External Secrets Operator](https://external-secrets.io/) | chart `0.9.16` | `external-secrets` | Syncs secrets from OpenBao into Kubernetes |
| `ClusterSecretStore` (`openbao-secret-store`) | — | cluster-scoped | Connects to OpenBao (KV v2 at `secret/`) using AppRole auth |
| [metrics-server](https://github.com/kubernetes-sigs/metrics-server) | chart `3.13.1` | `kube-system` | Resource metrics, run with `--kubelet-insecure-tls` |

### hello-world-app

| Environment | Namespace | Replicas | Image |
| --- | --- | --- | --- |
| dev | `hello-dev` | 1 | `192.168.4.241:3000/homelab/hello-world-app:<tag>` |
| staging | `hello-staging` | 1 | `nginx` placeholder |
| prod | `hello-prod` | 3 | `nginx` placeholder |

Resource names are prefixed with the environment (for example `dev-hello-world-app`). The app receives `BAO_ADDR`, `BAO_ROLE_ID` and `BAO_SECRET_ID`; the credentials come from an `ExternalSecret`.

The dev image tag in `overlays/dev/patch-image.yaml` is updated by automated commits from `forgejo-platform-bot`.

### forgejo-runner

A Forgejo Actions runner in the `forgejo-runner` namespace. The pod has an init container that registers the runner, a privileged Docker-in-Docker sidecar, and the runner daemon. It offers the `ubuntu-latest` and `self-hosted` labels, both backed by `node:20-bookworm`.

Runner data is stored in an `emptyDir`, so it is lost when the pod is replaced and registration runs again.

## External dependencies

| Service | Address |
| --- | --- |
| Forgejo (Git and container registry) | `http://192.168.4.241:3000` |
| OpenBao | `http://192.168.4.239:8200` |

Both are reached over plain HTTP. Cluster nodes must be configured to pull images from the Forgejo registry over HTTP.

## Secrets

No secret values should be committed here. External Secrets Operator reads them from OpenBao.

| OpenBao key (under `secret/`) | Properties | Used by |
| --- | --- | --- |
| `forgejo/runner` | `token`, `url` | forgejo-runner |
| `hello-world-app-role` | `role-id` | hello-world-app |
| `hello-world-approle` | `secret-id` | hello-world-app |

The one secret created by hand is the AppRole secret ID that the `ClusterSecretStore` uses to log in to OpenBao (see step 3 below).

## Bootstrap

You need `kubectl` access to the cluster, a running and unsealed OpenBao with the keys above, and this repository available in Forgejo. If the repository is private, add its credentials to Argo CD.

1. Install Argo CD. `argocd-install.yaml` only creates the namespace, so the upstream manifests are applied separately:

   ```bash
   kubectl apply -f bootstrap/argocd-install.yaml
   kubectl apply -n argocd --server-side --force-conflicts \
     -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   ```

2. Enable Helm chart rendering in Kustomize, which `platform/` requires:

   ```bash
   kubectl patch configmap argocd-cm -n argocd --type merge \
     -p '{"data":{"kustomize.buildOptions":"--enable-helm"}}'
   kubectl rollout restart deployment argocd-repo-server -n argocd
   ```

3. Create the OpenBao AppRole secret:

   ```bash
   kubectl create namespace external-secrets
   read -rs SECRET_ID   # paste the AppRole secret ID, then press Enter
   kubectl create secret generic openbao-approle-secret \
     -n external-secrets --from-literal=secret-id="$SECRET_ID"
   unset SECRET_ID
   ```

4. Apply the root application:

   ```bash
   kubectl apply -f bootstrap/root-app.yaml
   ```

## Making changes

Preview the rendered manifests before pushing:

```bash
kubectl kustomize projects/hello-world-app/overlays/dev
kubectl kustomize runners/forgejo-runner/overlays/dev
kubectl kustomize --enable-helm platform   # requires helm
```

- **Add an environment:** create `overlays/<env>/` and add `- env: <env>` to the list in the matching `ApplicationSet`.
- **Add an application:** put its manifests under `projects/<name>/` and add an `Application` or `ApplicationSet` in `apps/`.
- **Add a platform service:** create `platform/<name>/` and list it in `platform/kustomization.yaml`.
