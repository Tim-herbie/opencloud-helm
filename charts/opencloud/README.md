<img src="https://helm.sh/img/helm.svg" width="100px" heigth="100px">

# OpenCloud Helm Charts

Welcome to the **OpenCloud Helm Charts** repository! This repository is intended as a community-driven space for developing and maintaining Helm charts for deploying OpenCloud on Kubernetes.

## 📑 Table of Contents

- [About](#-about)
- [Community](#-community)
- [Contributing](#-contributing)
- [Prerequisites](#prerequisites)
- [Installing the Helm Charts](#-installing-the-helm-charts)
- [Architecture](#architecture)
  - [Component Interaction Diagram](#component-interaction-diagram)
- [Configuration](#configuration)
  - [Global Settings](#global-settings)
  - [Image Settings](#image-settings)
  - [OpenCloud Settings](#opencloud-settings)
  - [OIDC Settings](#oidc-settings)
  - [Collabora Settings](#collabora-settings)
  - [Guest Links](#guest-links)
  - [Thumbnails and imagor](#thumbnails-and-imagor)
  - [Web Extensions Settings](#web-extensions-settings)
- [Upgrading to OpenCloud 9](#upgrading-to-opencloud-9)
- [Gateway API Configuration](#gateway-api-configuration)
  - [HTTPRoute Settings](#httproute-settings)
- [Setting Up Gateway API with Talos, Cilium, and cert-manager](#setting-up-gateway-api-with-talos-cilium-and-cert-manager)
- [License](#-license)
- [Community Maintained](#community-maintained)

## 🚀 About

This repository is created to **welcome contributions from the community**. It does not contain official charts from OpenCloud GmbH and is **not officially supported by OpenCloud GmbH**. Instead, these charts are maintained by the open-source community.

OpenCloud is a cloud collaboration platform that provides file sync and share, document collaboration, and more. This Helm chart deploys OpenCloud with the **integrated identity manager (IDM)** by default — no external Keycloak, PostgreSQL, or MinIO required. Collabora (document editing) is bundled. Optionally, external OIDC (Keycloak, Auth0, etc.), external S3 storage, and ClamAV virus scanning can be configured.

## 💬 Community

Join our Matrix chat for discussions about OpenCloud Helm Charts:
- [OpenCloud Helm on Matrix](https://matrix.to/#/%23opencloud-helm:matrix.org)

For general OpenCloud discussions:
- [OpenCloud on Matrix](https://matrix.to/#/%23opencloud:matrix.org)
- [OpenCloud on Mastodon](https://social.opencloud.eu/@OpenCloud)
- [GitHub Discussions](https://github.com/orgs/opencloud-eu/discussions)

## 💡 Contributing

We encourage contributions from the community! If you'd like to contribute:
- Fork this repository
- Submit a Pull Request
- Discuss and collaborate on issues

Please ensure that your PR follows best practices and includes necessary documentation.

## Prerequisites

- Kubernetes 1.33+
- Helm 3.18.0+
- PV provisioner support in the underlying infrastructure (if persistence is enabled)
- Gateway API compatible ingress controller (e.g., Cilium Gateway) for HTTPS routing

## 📦 Installation

### Quick Start (Helm)

Deploy OpenCloud with the integrated IDM (no external Keycloak, PostgreSQL, or MinIO) in a single `helm install`. Works out of the box with a Gateway API-compatible ingress controller (e.g., Cilium Gateway).

```bash
# Navigate to the chart directory first
cd /path/to/helm-repo/charts/opencloud

# Then run the installation command
helm install opencloud . \
  --namespace opencloud \
  --create-namespace \
  --set httpRoute.enabled=true \
  --set httpRoute.gateway.name=cilium-gateway \
  --set httpRoute.gateway.namespace=kube-system \
  --set httpRoute.gateway.sectionName=opencloud
```

Verify the deployment:

```bash
kubectl get pods -n opencloud
```

Uninstall (PVCs are retained by Helm to preserve data — delete them manually if you want a clean slate):

```bash
helm uninstall opencloud -n opencloud
# Optional: drop retained PVCs
kubectl -n opencloud delete pvc -l app.kubernetes.io/instance=opencloud
```

> **Note:** Never delete the namespace — only use `helm uninstall`. This ensures PVCs always stay.

### Full Stack with FluxCD

For deploying the full stack with external Keycloak (OIDC), OpenLDAP (user management), and ClamAV (virus scanning), self-contained FluxCD HelmReleases live in `deployments/flux/`. No Helmfile or Timoni bundle required — each manifest is self-contained (inline database config, realm import, HTTPRoutes, HTTP→HTTPS redirects).

```bash
# One command: -R recurses into all subdirectories (keycloak/, openldap/,
# clamav/, opencloud/) and applies every .yaml in one shot.
kubectl apply -R -f charts/opencloud/deployments/flux/
```

Each `HelmRelease` is reconciled by the FluxCD `helm-controller`.

Reconcile after a change (edit a value, bump the chart, etc.):

```bash
for hr in $(kubectl get hr -A -o jsonpath='{range .items[*]}{.metadata.namespace}/{.metadata.name}{" "}{end}'); do flux reconcile helmrelease "$(echo $hr | cut -d/ -f2)" -n "$(echo $hr | cut -d/ -f1)"; done
```

Remove the full stack (deletes the HelmReleases; Flux's helm-controller then runs `helm uninstall` for each, dropping the chart-rendered Deployments / Services / ConfigMaps / HTTPRoutes / Secrets. **PVCs are retained by Helm** to preserve data — delete them manually if you want a clean slate):

```bash
kubectl delete -R -f charts/opencloud/deployments/flux/
# Optional: drop retained PVCs
kubectl -n opencloud delete pvc -l app.kubernetes.io/instance=opencloud
kubectl -n keycloak  delete pvc -l app.kubernetes.io/instance=keycloak-postgresql
kubectl -n openldap  delete pvc -l app.kubernetes.io/instance=openldap
```

> **Note:** Never delete the namespace — only flux-delete the HelmReleases or `helm uninstall`. This ensures PVCs always stay.

### Choosing a storage backend

The chart defaults to **`decomposed`** (PVC-backed metadata + blobs, no external S3). To switch, edit `charts/opencloud/deployments/flux/opencloud/opencloud.yaml` (Flux) or `values.yaml` (Helm):

| Backend | What to change | Effect |
|---------|---------------|--------|
| **Decomposed (default)** | nothing — `storage.mode: decomposed` | PVC stores metadata + blobs; no S3; `Recreate` rollout strategy (default) |
| **Decomposed + RWX** | under `storage.decomposed.persistence`, set `accessMode: ReadWriteMany` + `opencloud.updateStrategy.type: RollingUpdate` | Opt-in RollingUpdate + multiple replicas (requires CephFS / NFS / shared filesystem, flock + xattrs) |
| **PosixFS** | `storage.mode: posixfs` | PVC stores user files directly; simpler but no decomposed metadata tree |
| **S3 / external S3** | set `storage.mode: s3`, `storage.s3.enabled: true`, and `storage.s3.external.endpoint` | OpenCloud talks to your external S3 / Ceph / MinIO; `Recreate` by default, `RollingUpdate` only with `updateStrategy.type: RollingUpdate` + RWX data PVC |

> ⚠️ **Rollout strategy**: default is `Recreate` (safe for decomposedfs, RWO and RWX single-replica). `RollingUpdate` requires explicit `opencloud.updateStrategy.type: RollingUpdate` **plus** `ReadWriteMany` on all PVCs. Switching from RWO→RWX requires recreating the PVC or creating a new one with `existingClaim`.

The flux folder's `opencloud.yaml` keeps the `s3` block as a commented-out template — switch back to S3 by uncommenting it and the matching `s3secret` Secret in `secrets.yaml`, then `flux reconcile helmrelease opencloud-oc1 -n opencloud`.

## Architecture

This Helm chart deploys the following components:

1. **OpenCloud** - Main application with integrated IDM. The collaboration (WOPI) service runs inside this process and is served on the main domain under `/wopi` and `/collaboration`.
2. **Collabora** - Online document editor (CODE - Collabora Online Development Edition)
3. **Yjs** - Real-time collaboration server for Markdown, `.ocnote`, Excalidraw and Apollon, reached through the OpenCloud proxy at `/yjs`
4. **Tika** - Full-text search extractor
5. **imagor** (optional, `imagor.enabled`) - Thumbnail generator for HEIC, HEIF and AVIF previews

The following are **optional external** dependencies (deploy separately, e.g., via FluxCD):
- **Keycloak** - OIDC authentication (when `oidc.issuerUrl` is set)
- **OpenLDAP** - User directory for external user management
- **ClamAV** - Virus scanning (when `antivirus.enabled` is true)
- **External S3** - Object storage (when `storage.mode` is `s3`)

All services are deployed with `ClusterIP` type, which means they are only accessible within the Kubernetes cluster. You need to configure your own ingress controller (e.g., Cilium Gateway API) to expose the services externally.

### Component Interaction Diagram

The following diagram shows how the different components interact with each other:

```mermaid
graph TD
    User[User Browser] -->|Accesses| Gateway[Gateway API]
    
    subgraph "OpenCloud System"
        Gateway -->|cloud.opencloud.test incl. /wopi and /yjs| OpenCloud[OpenCloud Pod incl. WOPI]
        Gateway -->|collabora.opencloud.test| Collabora[Collabora Pod]
        Gateway -->|keycloak.opencloud.test| Keycloak[Keycloak Pod - external]
        
        OpenCloud -->|Authentication| Keycloak
        OpenCloud -->|File Storage| Storage[(PVC / External S3)]
        OpenCloud -->|/yjs| Yjs[Yjs Pod]
        OpenCloud -->|Text extraction| Tika[Tika Pod]
        OpenCloud -.->|Previews, optional| Imagor[imagor Pod]
        
        Collabora -->|WOPI on cloud.opencloud.test| OpenCloud
    end
    
    classDef pod fill:#f9f,stroke:#333,stroke-width:2px;
    classDef gateway fill:#bbf,stroke:#333,stroke-width:2px;
    classDef user fill:#bfb,stroke:#333,stroke-width:2px;
    classDef storage fill:#ffd,stroke:#333,stroke-width:2px;
    
    class OpenCloud,Collabora,Keycloak,Yjs,Tika,Imagor pod;
    class Storage storage;
    class Gateway gateway;
    class User user;
```

Key interactions:

1. **User to Gateway**: 
   - Users access all services through the Gateway API using different hostnames

2. **OpenCloud Pod**:
   - Main application that users interact with
   - Authenticates users via Keycloak (external OIDC) or integrated IDM (default)
   - Stores files in a PVC (posixfs/decomposed) or external S3
   - Runs the collaboration (WOPI) service in-process, served on the main domain

3. **Collabora Pod**:
   - Office document editor
   - Talks WOPI to OpenCloud on the main domain (no separate `wopiserver` domain)

4. **Keycloak Pod** (external, optional):
   - Handles authentication for all services (when `oidc.issuerUrl` is set)
   - Deployed separately (e.g., via FluxCD HelmRelease); this chart does not
     manage its HTTPRoute — deploy and configure it alongside your Keycloak
     installation (see `deployments/flux/keycloak/keycloak.yaml` for an example)

## Configuration

The following table lists the configurable parameters of the OpenCloud chart and their default values.

### Using Private Registries

The chart supports using private container registries through global overrides. This is useful for:
- Air-gapped environments
- Corporate registry mirrors
- Pull-through caches

To use a private registry for all images:

```bash
helm install opencloud ./charts/opencloud \
  --set global.image.registry=my-registry.com \
  --set global.image.pullPolicy=Always
```

This will prepend `my-registry.com/` to all image references in the chart. For example:
- `collabora/code:26.04.6.1.1` becomes `my-registry.com/collabora/code:26.04.6.1.1`
- `opencloudeu/opencloud-rolling:9.2.0` becomes `my-registry.com/opencloudeu/opencloud-rolling:9.2.0`

### Global Settings

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `namespace` | Deprecated: Namespace is now controlled by Helm (.Release.Namespace) | (removed) |
| `global.domain.opencloud` | Domain for OpenCloud | `cloud.opencloud.test` |
| `global.domain.oidc` | Domain for OIDC provider (used when `oidc.issuerUrl` is set) | `keycloak.opencloud.test` |
| `global.domain.collabora` | Domain for Collabora | `collabora.opencloud.test` |
| `global.domain.companion` | Domain for Companion | `companion.opencloud.test` |
| `global.tls.external` | Indicate TLS will be provided externally. Configures opencloud to use "https://" URLS | `true` |
| `global.tls.enabled` | Enable TLS (set to false when using gateway TLS termination externally) | `false` |
| `global.tls.secretName` | secretName for TLS certificate | `""` |
| `global.storage.storageClass` | Storage class for persistent volumes | `""` |
| `global.image.registry` | Global registry override for all images (e.g., `my-registry.com`) | `""` |
| `global.image.pullPolicy` | Global pull policy override for all images (`Always`, `IfNotPresent`, `Never`) | `""` |

### Image Settings

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `image.registry` | OpenCloud image registry | `docker.io` |
| `image.repository` | OpenCloud image repository | `opencloudeu/opencloud-rolling` |
| `image.tag` | OpenCloud image tag | `9.2.0` |
| `image.pullPolicy` | Image pull policy | `IfNotPresent` |
| `image.pullSecrets` | Image pull secrets | `[]` |

### OpenCloud Settings

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `opencloud.enabled` | Enable OpenCloud | `true` |
| `opencloud.graphAvailableRoles` | Comma-separated list of available roles for the graph service | `b1e2218d-eef8-4d4c-b82d-0f1a1b48f3b5,a8d5fe5e-96e3-418d-825b-534dbdf22b99,fb6c3e19-e378-47e5-b277-9732f9de6e21,58c63c02-1d89-4572-916a-870abc5a1b7d,2d00ce52-1fc2-4dbc-8b95-a73b73395f5a,1c996275-f1c9-4e71-abdf-a42f6495e960,312c0871-5ef7-4b3a-85b6-0e4074c64049,aa97fe03-7980-45ac-9e50-b325749fd7e6` |
| `opencloud.replicas` | Number of replicas (Note: When using multiple replicas, persistence should be disabled or use a storage class that supports ReadWriteMany access mode) | `1` |
| `opencloud.logLevel` | Log level | `info` |
| `opencloud.logColor` | Enable log color | `false` |
| `opencloud.logPretty` | Enable pretty logging | `false` |
| `opencloud.insecure` | Insecure mode (for self-signed certificates) | `true` |
| `opencloud.ocHttpApiInsecure` | Disable TLS certificate validation for OpenCloud HTTP API connections | `false` |
| `opencloud.frontendCheckForUpdates` | Enable frontend update checks | `false` |
| `opencloud.existingSecret` | Name of the existing secret | `` |
| `opencloud.adminPassword` | Admin password | `admin` |
| `opencloud.createDemoUsers` | Create demo users (default `true` for integrated IDM) | `true` |
| `opencloud.asyncUploads` | Keep upload sessions available during postprocessing | `true` |
| `opencloud.additionalServices` | Services to start in addition to the defaults. Services needed by enabled features are added automatically: `antivirus` and `postprocessing` (ClamAV), `policies`, `collaboration` (Collabora), `notifications` (SMTP). | `[]` |
| `opencloud.excludeServices` | Services to exclude from starting. With `oidc.issuerUrl` set, `idp` is excluded automatically, and `idm` too when `ldap.keepIdm` is `false`. | `[]` |
| `opencloud.ldap.keepIdm` | Keep the bundled IDM as the user directory with an external OIDC provider. `false`: `OC_LDAP_*` points at `opencloud.ldap.uri` and `idm` is excluded automatically. `true`: accounts stay in IDM, which keeps running. | `false` |
| `opencloud.ldap.secretRef` | Existing Secret with `reva-ldap-bind-password` / `graph-ldap-bind-password` (used when `idp` is excluded and `ldap.keepIdm` is false) | `""` |
| `opencloud.theme.urls.imprint` | Imprint URL shown in the web UI footer (empty = hidden) | `https://opencloud.eu/en/legal-notice` |
| `opencloud.theme.urls.privacy` | Privacy policy URL shown in the web UI footer (empty = hidden) | `https://opencloud.eu/en/data-protection-notice` |
| `opencloud.theme.urls.accessibility` | Accessibility statement URL shown in the web UI footer (empty = hidden) | `https://opencloud.eu/en/accessibility-statement` |
| `opencloud.theme.urls.accessDeniedHelp` | Help URL shown on the "access denied" page (empty = hidden) | `""` |
| `opencloud.resources` | CPU/Memory resource requests/limits | `128m/128Mi` requests, `4/10Gi` limits |
| `opencloud.persistence.data.enabled` | Enable persistence for data | `true` |
| `opencloud.persistence.data.existingClaim` | Name of existing PVC to use | `""` |
| `opencloud.persistence.data.size` | Size of the persistent volume for data | `30Gi` |
| `opencloud.persistence.data.storageClass` | Storage class | `""` |
| `opencloud.persistence.data.accessMode` | Access mode (RWO or RWX) | `ReadWriteOnce` |
| `opencloud.initSecrets.existingSecret` | Use a pre-created Secret for init credentials (see [Init Secrets](#init-secrets)) | `""` |
| `opencloud.smtp.enabled` | Enable SMTP. This also starts the `notifications` service automatically; `host` and `port` must be set. | `false` |
| `opencloud.smtp.host` | SMTP host | `` |
| `opencloud.smtp.port` | SMTP port | `587` |
| `opencloud.smtp.sender` | SMTP sender | `` |
| `opencloud.smtp.existingSecret` | Name of the existing secret | `` |
| `opencloud.smtp.username` | SMTP username | `` |
| `opencloud.smtp.password` | SMTP password | `` |
| `opencloud.smtp.insecure` | SMTP insecure | `false` |
| `opencloud.smtp.authentication` | SMTP authentication | `plain` |
| `opencloud.smtp.encryption` | SMTP encryption | `starttls` |
| `opencloud.storage.mode` | Choice between `s3`, `posixfs`, or `decomposed` for user files | `decomposed` |
| `opencloud.proxyTls` | Use TLS between proxy and OpenCloud | `false` |
| `opencloud.gatewayGrpcAddr` | gRPC address for the REVA gateway | `0.0.0.0:9142` |
| `opencloud.proxyEnableBasicAuth` | Enable basic auth for proxy | `false` |
| `opencloud.sharingPublicShareMustHavePassword` | Require password for public shares | `false` |
| `opencloud.sharingPublicWriteableShareMustHavePassword` | Require a password for writable public shares (only when `sharingPublicShareMustHavePassword` is `false`) | `false` |
| `opencloud.passwordPolicyBannedPasswordsList` | File name for banned password list | `banned-password-list.txt` |
| `opencloud.defaultLanguage` | Default language for services and the web UI (ISO 639-1, e.g. `de`). Empty = English | `""` |
| `opencloud.spacesDefaultQuota` | Default quota in bytes for new project spaces (`OC_SPACES_DEFAULT_QUOTA`, read by graph and frontend). Empty = OpenCloud default of 1 GB; `0` = no default quota. Existing spaces are not changed. Personal-space quotas per role: `opencloud.config.proxyRoleQuotas` | `""` |
| `opencloud.archiverMaxSize` | Max size in bytes of zip archives for folder downloads. Empty = OpenCloud default | `""` |
| `opencloud.storageUsersEventsNumConsumers` | Number of concurrent storage-users event consumers for upload postprocessing (`STORAGE_USERS_EVENTS_NUM_CONSUMERS`). Only effective with `opencloud.asyncUploads`. Empty = OpenCloud default | `""` |
| `opencloud.guestLinks.enabled` | Enable guest access by email (see [Guest Links](#guest-links)). Requires `opencloud.smtp.enabled` | `false` |
| `opencloud.thumbnails.maxInputImageFileSize` | Largest source image that gets a preview, e.g. `50MB`. Empty = OpenCloud default | `""` |
| `opencloud.thumbnails.additionalSourceTypes` | Extra MIME types previews are requested for | `[]` |
| `opencloud.antivirus.workers` | Number of concurrent antivirus scan workers (`ANTIVIRUS_WORKERS`) | `10` |
| `opencloud.antivirus.maxScanSize` | Largest file that is scanned, e.g. `100MB`. Keep at or below clamd's `StreamMaxLength`. Empty = OpenCloud default | `""` |
| `opencloud.antivirus.maxScanSizeMode` | Handling of files above `maxScanSize`: `partial` or `skip`. Empty = OpenCloud default | `""` |
| `opencloud.searchExtractorType` | Search extractor type | `tika` |
| `opencloud.grpcMaxReceivedMessageSize` | Max gRPC received message size | `102400000` |
| `opencloud.proxyAutoprovisionAccounts` | Autoprovision accounts via proxy | `true` |
| `opencloud.frontendReadonlyUserAttributes` | Readonly user attributes in frontend | `user.onPremisesSamAccountName,user.displayName,user.mail,user.passwordProfile,user.accountEnabled,user.appRoleAssignments` |
| `opencloud.proxyRoleAssignmentDriver` | Role assignment driver for proxy | `oidc` |
| `opencloud.proxyOidcRewriteWellknown` | Rewrite OIDC .well-known endpoint | `true` |
| `opencloud.proxyUserOidcClaim` | OIDC claim for user | `preferred_username` |
| `opencloud.proxyUserCs3Claim` | CS3 claim for user | `username` |
| `opencloud.graphAssignDefaultUserRole` | Assign default user role in graph | `false` |
| `opencloud.graphUsernameMatch` | Username match strategy for graph | `none` |
| `opencloud.proxyRoleAssignmentOidcClaim` | OIDC claim for role assignment | `roles` |
| `opencloud.proxyOidcAccessTokenVerifyMethod` | OIDC access token verify method | `jwt` |
| `opencloud.oidc.scope` | OIDC scope for web | `openid profile email groups roles` |
| `opencloud.oidc.proxyRoleMapping` | OIDC `role_mapping` merged into `role_assignment.oidc_role_mapper` without replacing built-in proxy policies; the claim is set via `opencloud.proxyRoleAssignmentOidcClaim` | `[]` |
| `opencloud.config.proxyRoleQuotas` | Role UUID to storage quota in bytes; merged into the proxy configuration without replacing built-in proxy policies | `{}` |
| `opencloud.policies.enabled` | Mount configured OPA Rego policies into OpenCloud | `false` |
| `opencloud.policies.policies` | OPA Rego policy files mounted at `/etc/opencloud/policies` | `[]` |
| `opencloud.nats.internalEndpoint` | Internal NATS endpoint | `127.0.0.1:9233` |
| `opencloud.nats.host` | NATS host | `0.0.0.0` |
| `opencloud.nats.port` | NATS port | `9233` |
| `opencloud.cspConfigFileLocation` | CSP config file location | `/etc/opencloud/csp.yaml` |
| `opencloud.storage.systemDriver` | Storage system driver | `decomposed` |

### Yjs Real-time Collaboration Settings

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `yjs.enabled` | Enable the Yjs collaboration service | `true` |
| `yjs.resources` | Kubernetes resource requests and limits; tune memory for expected concurrent editing sessions | `64Mi` memory request, `256Mi` memory limit |

For example, to increase Yjs memory for a busier deployment:

```yaml
yjs:
  resources:
    requests:
      memory: 128Mi
    limits:
      memory: 512Mi
```

### OpenCloud S3 Storage Settings

The following options configure an external S3-compatible provider (AWS S3, Ceph, MinIO deployed externally, etc.) for user file storage. The chart no longer ships a bundled MinIO instance — deploy MinIO/S3 separately if you need object storage.

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `opencloud.storage.s3.enabled` | Enable external S3 storage | `false` |
| `opencloud.storage.s3.external.endpoint` | External S3 endpoint URL | `""` |
| `opencloud.storage.s3.external.region` | External S3 region | `default` |
| `opencloud.storage.s3.external.existingSecret` | Name of the existing secret (keys: `accessKey`, `secretKey`) | `""` |
| `opencloud.storage.s3.external.accessKey` | External S3 access key (inline; use existingSecret for production) | `""` |
| `opencloud.storage.s3.external.secretKey` | External S3 secret key (inline; use existingSecret for production) | `""` |
| `opencloud.storage.s3.external.bucket` | External S3 bucket | `""` |
| `opencloud.storage.s3.external.createBucket` | Create bucket if it doesn't exist | `true` |

To use external S3, set `opencloud.storage.mode: s3`, `opencloud.storage.s3.enabled: true`, and configure the `storage.s3.external.*` fields (or reference a pre-created Secret via `existingSecret`).

### OpenCloud PosixFS Storage Settings

The following options allow setting up a POSIX-compatible filesystem (such as NFS or CephFS) for user file storage instead of S3. This is useful for environments where object storage is not available or not desired.

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `opencloud.storage.posixfs.idCacheStore` | ID cache store of the posix driver. Only `nats-js-kv` is supported (`redis-sentinel` was removed in OpenCloud 9.1.1) | `nats-js-kv` |
| `opencloud.storage.posixfs.rootPath` | Path of storage root directory in openCloud pod | `/var/lib/opencloud/storage` |
| `opencloud.storage.posixfs.persistence.enabled` | Enable persistence for PosixFS | `true` |
| `opencloud.storage.posixfs.persistence.existingClaim` | Name of existing PVC instead of the settings below | `""` |
| `opencloud.storage.posixfs.persistence.size` | Size of the PosixFS persistent volume | `30Gi` |
| `opencloud.storage.posixfs.persistence.storageClass` | Storage class for PosixFS volume | `""` |
| `opencloud.storage.posixfs.persistence.accessMode` | Access mode for PosixFS volume | `ReadWriteOnce` |

**Note:** When using `posixfs` mode, ensure that the underlying storage supports the required access mode (e.g., `ReadWriteMany` for multiple replicas). The underlying filesystem must support `flock` and `xattrs` so for NFS the minimum version is 4.2.

> **Warning: CephFS and Backup Compatibility**
>
> When using `posixfs` with **CephFS** as the underlying storage, be aware that CephFS snapshot and clone operations may not work correctly in some Ceph versions. This can cause backup tools (e.g., Velero, Kasten) to fail when trying to snapshot the PVC.
>
> If you rely on PVC-level backups, consider using the **`decomposed`** storage driver instead. The `decomposed` driver stores metadata on the PVC and is more compatible with CephFS snapshot/clone operations.
>
> Alternatively, verify that your Ceph version supports CephFS snapshots properly before relying on PVC-level backups with `posixfs`.

### OpenCloud Decomposed Storage Settings

The `decomposed` storage driver stores all metadata and blobs on a PVC (no S3 required). It is a good alternative to `posixfs` when using CephFS, as it is more compatible with CephFS snapshot/clone operations.

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `opencloud.storage.decomposed.maxConcurrency` | Maximum number of concurrent operations | `100` |
| `opencloud.storage.decomposed.rootPath` | Path of storage root directory in openCloud pod | `/var/lib/opencloud/storage` |
| `opencloud.storage.decomposed.persistence.enabled` | Enable persistence for decomposed storage | `true` |
| `opencloud.storage.decomposed.persistence.existingClaim` | Name of existing PVC instead of the settings below | `""` |
| `opencloud.storage.decomposed.persistence.size` | Size of the decomposed persistent volume | `30Gi` |
| `opencloud.storage.decomposed.persistence.storageClass` | Storage class for decomposed volume | `""` |
| `opencloud.storage.decomposed.persistence.accessMode` | Access mode for decomposed volume | `ReadWriteOnce` |

### NATS Messaging Configuration

> 💡 The secret referenced by `caSecretName` **must contain a key named `ca.crt`** with the root CA certificate used to verify the external NATS server.
> Example:
>
> ```bash
> kubectl create secret generic opencloud-nats-ca \
>   --from-file=ca.crt=./path/to/nats-ca.pem \
>   --namespace your-namespace
> ```

### Init Secrets

OpenCloud requires internal service credentials (JWT, IDM passwords, transfer secrets, UUIDs, etc.). Instead of running `opencloud init` at startup, the chart injects all credentials as runtime environment variables from a Kubernetes Secret. This eliminates init-time config generation, making deployments fully stateless and restart-safe.

By default, the chart auto-generates and persists these credentials across Helm upgrades.

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `opencloud.initSecrets.existingSecret` | Use a pre-created Secret instead of auto-generating | `""` |

**New installs**: No action needed — the chart generates stable secrets and UUIDs automatically.

**Existing installs upgrading to this version**: No breaking changes. The chart creates a new `*-init` Secret alongside existing resources. If you manage secrets externally, set `opencloud.initSecrets.existingSecret` to your secret name. Required keys:

```
# Secrets (random strings)
jwtSecret, machineAuthApiKey, transferSecret, serviceAccountSecret,
idmServicePassword, idmRevaServicePassword, idmIdpServicePassword,
collaborationWopiSecret, systemUserApiKey, urlSigningSecret,
thumbnailsTransferSecret

# UUIDs (stable v4 UUIDs)
systemUserID, adminUserID, serviceAccountID, graphApplicationID,
storageUsersMountID
```

`thumbnailsTransferSecret` is only read by OpenCloud 8.x; OpenCloud 9.x ignores it. Keep the key so existing Secrets stay valid.

The chart maps these keys to the correct runtime ENV vars for each OpenCloud service, including per-service LDAP bind passwords (e.g., `USERS_LDAP_BIND_PASSWORD` ← `idmRevaServicePassword`).

### Credential Migration Job

When upgrading from an older chart version that stored credentials in a config PVC (e.g., `/config/opencloud.yaml`), a one-time migration job can extract the existing passwords and write them into the `*-init` Secret so that OpenCloud can restart without regenerating credentials.

The job runs as a `post-upgrade` Helm hook. It:
1. Reads `idp.ldap.bind_password`, `idm.service_user_passwords.idm_password`, and `idm.service_user_passwords.reva_password` from the legacy config file on the PVC.
2. Patches those values into the init Secret (`opencloud.initSecrets.existingSecret` or the auto-generated `<release>-init`).
3. Triggers a rolling restart of the OpenCloud deployment.

The job and its RBAC resources (ServiceAccount, Role, RoleBinding) are cleaned up automatically at the start of the **next** `helm upgrade` (`before-hook-creation` delete policy), so they remain available for troubleshooting after each run.

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `opencloud.migration.enabled` | Enable the credential migration job hook | `false` |
| `opencloud.migration.configPvcClaimName` | Name of the legacy config PVC to read credentials from | `<release>-opencloud-config` |

**Example:**

```yaml
opencloud:
  migration:
    enabled: true
    configPvcClaimName: "my-old-opencloud-config"
```

> **Note:** This job only needs to run once. After a successful migration, the credentials live in the init Secret and the legacy PVC is no longer required.



The chart uses the **bundled IDP** (LibreGraph Connect) and **bundled IDM** (LibreIDM LDAP) by default. Those are two different services:

| Piece | What it is | Bundled process | External replacement |
| ----- | ---------- | --------------- | -------------------- |
| **IDP** | Login (OIDC) | `idp` | Authentik, Keycloak, Authelia, Auth0 (set `oidc.issuerUrl`; `idp` is excluded automatically) |
| **IDM** | User directory (LDAP) | `idm` | OpenLDAP / AD (`OC_LDAP_*` from `opencloud.ldap`; `idm` is excluded automatically with `oidc.issuerUrl` and `ldap.keepIdm: false`) |

When `oidc.issuerUrl` is set, the chart excludes `idp` and sets `OC_LDAP_*` from `opencloud.ldap` (default `ldaps://openldap.openldap.svc.cluster.local:636`). With `ldap.keepIdm: false` (the default) `idm` is excluded as well. Set `opencloud.ldap.keepIdm: true` to keep accounts in the bundled IDM instead. You don't need to list `idp` or `idm` in `opencloud.excludeServices` for this.

`keepIdm` selects the directory; it does not migrate users. Do not toggle it on an existing installation without migrating the user directory and checking user IDs, ownership, and shares.

### OIDC Settings

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `oidc.issuerUrl` | OIDC Issuer URL (leave empty for the bundled IDP). Setting it excludes `idp` automatically, and `idm` too unless `ldap.keepIdm` is `true`. | `""` |
| `oidc.clientId` | OIDC Client ID | `"web"` |
| `oidc.accountUrl` | Account management URL (optional; derived from `issuerUrl` if empty) | `""` |
| `oidc.oidcIdpInsecure` | Disable TLS certificate validation for OIDC provider | `false` |
| `oidc.scope` | OIDC scope for web client | `"openid profile email groups roles"` |
| `oidc.cors.enabled` | Enable CORS | `true` |
| `oidc.cors.allowAllOrigins` | Allow all origins | `true` |
| `oidc.cors.origins` | Allowed origins (if `allowAllOrigins` is `false`) | `[]` |
| `oidc.cors.methods` | Allowed HTTP methods | `"GET,POST,PUT,DELETE,OPTIONS"` |
| `oidc.cors.headers` | Allowed headers | `"Origin,Accept,Authorization,Content-Type,Cache-Control"` |
| `oidc.cors.exposedHeaders` | Exposed headers | `"Access-Control-Allow-Origin,Access-Control-Allow-Credentials"` |
| `oidc.cors.allowCredentials` | Allow credentials | `"true"` |
| `oidc.cors.maxAge` | Max age in seconds | `"3600"` |

#### Example: External OIDC + bundled IDM

Login goes to the external OIDC provider. Users autoprovision into IDM.

```yaml
oidc:
  issuerUrl: "https://auth.example.com/application/o/opencloud/"
  clientId: "web"
  accountUrl: "https://auth.example.com/if/user/#/settings"
  scope: "openid profile email groups"

opencloud:
  createDemoUsers: false
  ldap:
    keepIdm: true
  excludeServices:
    - idp
  proxyOidcAccessTokenVerifyMethod: "none"
  proxyRoleAssignmentOidcClaim: "groups"
  proxyAutoprovisionClaimUsername: "preferred_username"
  oidc:
    scope: "openid profile email groups"
```

#### Example: External OIDC + OpenLDAP

With `oidc.issuerUrl` set and `ldap.keepIdm: false` (the default), the chart excludes `idp` and `idm` and points LDAP at `opencloud.ldap.uri`. Deploy OpenLDAP yourself (the chart does not ship it).

```yaml
oidc:
  issuerUrl: "https://keycloak.example.com/realms/openCloud"
  clientId: "opencloud-web"
  accountUrl: "https://keycloak.example.com/realms/openCloud/account"

opencloud:
  createDemoUsers: false
  ldap:
    uri: "ldaps://openldap.openldap.svc.cluster.local:636"
    bindDN: "cn=admin,dc=opencloud,dc=eu"
    adminPassword: "changeme"
```

### Collabora Settings

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `collabora.enabled` | Enable Collabora | `true` |
| `collabora.image.repository` | Collabora image repository | `collabora/code` |
| `collabora.image.tag` | Collabora image tag | `26.04.6.1.1` |
| `collabora.image.pullPolicy` | Image pull policy | `IfNotPresent` |
| `collabora.existingSecret` | Name of the existing secret | `` |
| `collabora.admin.username` | Admin username | `admin` |
| `collabora.admin.password` | Admin password | `admin` |
| `collabora.ssl.enabled` | Enable SSL | `false` |
| `collabora.ssl.verification` | SSL verification | `true` |
| `collabora.resources` | CPU/Memory resource requests/limits | `100m/256Mi` requests, `4/10Gi` limits |

The collaboration (WOPI) service has no settings of its own: it starts inside the OpenCloud process whenever `collabora.enabled` or `collabora.external.enabled` is `true`, and is served on `global.domain.opencloud`.

### Guest Links

OpenCloud 9 can share files and folders with people who have no account, by email address (the `auth-guest` service). Guests get a single-use link and a PIN by email, so SMTP is required:

```yaml
opencloud:
  guestLinks:
    enabled: true
  smtp:
    enabled: true          # also starts the notifications service
    host: smtp.example.com
    port: "587"
    sender: "OpenCloud <noreply@example.com>"
```

The chart fails to render if `guestLinks.enabled` is `true` without `smtp.enabled`.

The chart does not run `opencloud init`, so the `opencloud init --diff` step from the upstream upgrade guide does not apply. The `auth-guest` service account is read from `OC_SERVICE_ACCOUNT_ID` / `OC_SERVICE_ACCOUNT_SECRET`, which the chart already injects from the init Secret. Guest tokens are stored under `/var/lib/opencloud/auth-guest` on the data PVC.

Guest sessions are signed with a key derived from `OC_JWT_SECRET` (`jwtSecret` in the init Secret). If that secret changes, all guests are logged out and request a new link. Shares and guest links themselves stay valid. Session lifetime, PIN lifetime and rate limits are configurable with the `AUTH_GUEST_*` variables via `opencloud.env`.

### Thumbnails and imagor

As of OpenCloud 9 the `webdav` service owns the thumbnail cache (`/var/lib/opencloud/thumbnails/cache` on the data PVC) and the built-in generator creates the previews. No action is needed for the defaults. After upgrading from 8.x, the old cache folder `/var/lib/opencloud/thumbnails/files` is unused and can be deleted once previews show up.

The OpenCloud image cannot decode HEIC, HEIF and AVIF. Enable the optional imagor generator for those:

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `imagor.enabled` | Deploy imagor and send preview requests to it (`WEBDAV_THUMBNAILS_GENERATOR_URL`) | `false` |
| `imagor.image.repository` | imagor image (`ghcr.io/cshum/imagor-magick` adds PSD, XCF, BMP at the cost of speed, memory and attack surface) | `shumc/imagor` |
| `imagor.image.tag` | imagor image tag | `1.10.4` |
| `imagor.maxSourceSize` | Largest source image in bytes | `50000000` |
| `imagor.sourceTypes` | MIME types announced for previews (merged with `opencloud.thumbnails.additionalSourceTypes`) | HEIC, HEIF, AVIF and their sequences |
| `imagor.resources` | CPU/Memory resource requests/limits | `100m/256Mi` requests, `2/1Gi` limits |

imagor runs as a ClusterIP service only. It does not authenticate requests, so do not expose it through the Gateway or an Ingress. URL loading is disabled; it only processes images OpenCloud uploads to it.

### Web Extensions Settings

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `webExtensions.enabled` | Enable web extensions | `true` |
| `webExtensions.image.registry` | Registry for web extensions images | `docker.io` |
| `webExtensions.image.repository` | Repository for web extensions images | `opencloudeu/web-extensions` |
| `webExtensions.image.pullPolicy` | Image pull policy | `IfNotPresent` |
| `webExtensions.extensions.drawio.enabled` | Enable Draw.io extension | `true` |
| `webExtensions.extensions.drawio.tag` | Draw.io image tag | `draw-io-2.2.0` |
| `webExtensions.extensions.externalsites.enabled` | Enable External Sites extension | `true` |
| `webExtensions.extensions.externalsites.tag` | External Sites image tag | `external-sites-2.1.0` |
| `webExtensions.extensions.importer.enabled` | Enable Importer extension | `true` |
| `webExtensions.extensions.importer.tag` | Importer image tag (1.x and 2.x image layouts both work) | `importer-2.0.2` |
| `webExtensions.extensions.jsonviewer.enabled` | Enable JSON Viewer extension | `true` |
| `webExtensions.extensions.jsonviewer.tag` | JSON Viewer image tag | `json-viewer-2.1.0` |
| `webExtensions.extensions.progressbars.enabled` | Enable Progress Bars extension | `true` |
| `webExtensions.extensions.progressbars.tag` | Progress Bars image tag | `progress-bars-2.1.0` |
| `webExtensions.extensions.unzip.enabled` | Enable Unzip extension | `true` |
| `webExtensions.extensions.unzip.tag` | Unzip image tag | `unzip-2.1.0` |
| `webExtensions.extensions.arcade.enabled` | Enable Arcade extension | `false` |
| `webExtensions.extensions.arcade.tag` | Arcade image tag | `arcade-3.0.0` |
| `webExtensions.extensions.calculator.enabled` | Enable Calculator extension | `false` |
| `webExtensions.extensions.calculator.tag` | Calculator image tag | `calculator-2.1.0` |
| `webExtensions.extensions.cast.enabled` | Enable Cast extension | `false` |
| `webExtensions.extensions.cast.tag` | Cast image tag | `cast-1.0.0` |
| `webExtensions.extensions.maps.enabled` | Enable Maps extension | `false` |
| `webExtensions.extensions.maps.tag` | Maps image tag | `maps-3.1.1` |
| `webExtensions.extensions.pastebin.enabled` | Enable Pastebin extension | `false` |
| `webExtensions.extensions.pastebin.tag` | Pastebin image tag | `pastebin-2.1.0` |
| `webExtensions.extensions.excalidraw.enabled` | Enable Excalidraw whiteboards (live collaboration via Yjs). Adds "Whiteboard" to the files "New" menu and quick-create bar | `false` |
| `webExtensions.extensions.excalidraw.tag` | Excalidraw image tag | `excalidraw-1.3.0` |
| `webExtensions.extensions.apollon.enabled` | Enable Apollon UML diagrams (live collaboration via Yjs) | `false` |
| `webExtensions.extensions.apollon.tag` | Apollon image tag | `apollon-1.1.1` |
| `webExtensions.extensions.bpmn.enabled` | Enable BPMN diagrams | `false` |
| `webExtensions.extensions.bpmn.tag` | BPMN image tag | `bpmn-1.1.2` |

Excalidraw and Apollon need `yjs.enabled: true` (the default) for live collaboration; without it each user edits alone.

## Upgrading to OpenCloud 9

Upstream guides: [Upgrade 9.x.x (rolling, from 8.x)](https://docs.opencloud.eu/docs/next/admin/maintenance/upgrade/upgrade-9.x.x) and [Upgrade 9.1.x (production, from 7.2.x)](https://docs.opencloud.eu/docs/admin/maintenance/upgrade/production/upgrade-9.1.x). What they mean for this chart:

| Upstream change | Chart |
| --------------- | ----- |
| `opencloud init --diff` config migration (`auth_guest.service_account`) | Not needed: the chart runs without `opencloud.yaml` and injects the service account by env |
| Guest links (`auth-guest`) | Off by default; see [Guest Links](#guest-links) |
| Push-based thumbnailer, cache moves to `thumbnails/cache` | Works with defaults. Delete `/var/lib/opencloud/thumbnails/files` after checking previews. `THUMBNAILS_TRANSFER_TOKEN` is ignored by 9.x |
| `GRAPH_SPACES_DEFAULT_QUOTA` renamed to `OC_SPACES_DEFAULT_QUOTA` | Use `opencloud.spacesDefaultQuota`. If you set the old name via `opencloud.env`, remove it |
| Redis removed as cache/store backend (9.1.1) | `idCacheStore: redis-sentinel` is now rejected by the schema |
| Search index is versioned since 8.x | Coming from 7.x: run `opencloud search index --all-spaces --force-rescan` in the pod, then remove `/var/lib/opencloud/search/bleve` |
| Reverse proxy must forward `/wopi`, `/collaboration`, `/yjs` | Covered: the HTTPRoute/Ingress forwards the whole main domain |

## Ingress Configuration

This chart supports standard Kubernetes Ingress resources for exposing services. For environments requiring specific ingress controller features, annotation presets are available.

### Ingress Settings

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `ingress.enabled` | Enable Ingress resources | `false` |
| `ingress.ingressClassName` | Ingress class name (e.g., nginx, traefik) | `""` |
| `ingress.annotationsPreset` | Preset for ingress controller annotations | `""` |
| `ingress.annotations` | Custom annotations for all ingress resources | `{}` |


## Gateway API Configuration

This chart includes HTTPRoute resources that can be used to expose the OpenCloud and (optionally) Keycloak services externally. The HTTPRoutes are configured to route traffic to the respective services.

### HTTPRoute Settings

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `httpRoute.enabled` | Enable HTTPRoutes | `false` |
| `httpRoute.gateway.name` | Gateway name | `opencloud-gateway` |
| `httpRoute.gateway.namespace` | Gateway namespace | `""` (defaults to Release.Namespace) |
| `httpRoute.gateway.sectionName` | Gateway section name prefix | `""` (defaults to multiple route-specific section names for the routes listed below) |
| `httpRoute.gateway.exactSectionName` | Exact Gateway section name for all generated HTTPRoutes on an external Gateway | `""` |
| `httpRoute.gateway.httpSectionName` | Exact Gateway section name for HTTP redirect routes on an external Gateway | `""` |
| `httpRoute.opencloud.routeName` | Name of the OpenCloud HTTPS HTTPRoute | `""` (defaults to `{{ release-name }}-httproute`) |
| `httpRoute.opencloud.redirectRouteName` | Name of the OpenCloud HTTP→HTTPS redirect HTTPRoute | `""` (defaults to `{{ release-name }}-http-redirect`) |
| `httpRoute.collabora.routeName` | Name of the Collabora HTTPS HTTPRoute | `""` (defaults to `{{ release-name }}-collabora-httproute`) |
| `httpRoute.collabora.redirectRouteName` | Name of the Collabora HTTP→HTTPS redirect HTTPRoute | `""` (defaults to `{{ release-name }}-collabora-http-redirect`) |

The following HTTPRoutes are created when `httpRoute.enabled` is set to `true`:

1. **OpenCloud HTTPRoute** (default names: `{{ release-name }}-httproute` and `{{ release-name }}-http-redirect`):
   - Hostname: `global.domain.opencloud`
   - Service: `{{ release-name }}-opencloud`
   - Port: 9200
   - Headers: HTTP→HTTPS redirect and Permissions-Policy header

2. **Collabora HTTPRoute** (when `collabora.enabled` is `true`; default names: `{{ release-name }}-collabora-httproute` and `{{ release-name }}-collabora-http-redirect`):
   - Hostname: `global.domain.collabora`
   - Service: `{{ release-name }}-collabora`
   - Port: 9980

There is no separate WOPI route: the WOPI endpoints (`/wopi`, `/collaboration`) and `/yjs` are served by OpenCloud on `global.domain.opencloud` and covered by the OpenCloud HTTPRoute.

The HTTPRoute resource names can be customized via the `httpRoute.<component>.routeName` / `httpRoute.<component>.redirectRouteName` values listed above. If left empty, the default names are used.

> **Note:** This chart no longer manages a Keycloak HTTPRoute. When using external OIDC, deploy and manage the Keycloak HTTPRoute alongside your Keycloak deployment (see `deployments/flux/keycloak/keycloak.yaml` for an example using `extraManifests`).

All HTTPRoutes use the Gateway specified by `httpRoute.gateway.name` and `httpRoute.gateway.namespace`. The listener section names are chosen in this order:

1. If `httpRoute.gateway.httpSectionName` is set and you reuse an external Gateway (`httpRoute.gateway.create=false`), HTTP redirect routes use that exact listener name.
2. If `httpRoute.gateway.exactSectionName` is set and you reuse an external Gateway, all generated HTTPRoutes use that exact listener name.
3. If `httpRoute.gateway.sectionName` is set, the chart treats it as a prefix and appends the route-specific suffixes, for example `${sectionName}-proxy-https` or `${sectionName}-collabora-http`.
4. If none of the overrides are set and `httpRoute.gateway.create` is `true`, the chart creates the Gateway with its default per-component listener names.

## Setting Up Gateway API with Talos, Cilium, and cert-manager

This section provides a practical guide to setting up the Gateway API with Talos, Cilium, and cert-manager for OpenCloud.

### Prerequisites

- Talos Kubernetes cluster up and running
- kubectl configured to access your cluster
- Helm 3 installed

### Step 1: Install Cilium with Gateway API Support

First, install Cilium with Gateway API support using Helm:

```bash
# Add the Cilium Helm repository
helm repo add cilium https://helm.cilium.io/

# Install Cilium with Gateway API enabled
helm install cilium cilium/cilium \
  --namespace kube-system \
  --set gatewayAPI.enabled=true \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=<your-kubernetes-api-server-ip> \
  --set k8sServicePort=6443
```

### Step 2: Install cert-manager

Install cert-manager to manage TLS certificates:

```bash
# install the default cert manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.17.0/cert-manager.yaml
```

### Step 3: Create a ClusterIssuer for cert-manager

Create a ClusterIssuer for cert-manager to issue certificates:

```yaml
# cluster-issuer.yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned-issuer
spec:
  selfSigned: {}
```

Apply the ClusterIssuer:

```bash
kubectl apply -f cluster-issuer.yaml
```

### Step 4: Create a Wildcard Certificate for OpenCloud Domains

Create a wildcard certificate for all OpenCloud subdomains:

```yaml
# certificate.yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: opencloud-wildcard-tls
  namespace: kube-system
spec:
  secretName: opencloud-wildcard-tls
  dnsNames:
    - "opencloud.test"
    - "*.opencloud.test"
  issuerRef:
    name: selfsigned-issuer
    kind: ClusterIssuer
```

Apply the certificate:

```bash
kubectl apply -f certificate.yaml
```

### Step 4: Configure DNS

Configure your DNS to point to the Gateway IP address. You can use a wildcard DNS record or individual records for each service:

```
*.opencloud.test  IN  A  192.168.178.77  # Replace with your Gateway IP
```

Alternatively, for local testing, you can add entries to your `/etc/hosts` file:

```
192.168.178.77  cloud.opencloud.test
192.168.178.77  keycloak.opencloud.test
192.168.178.77  collabora.opencloud.test
192.168.178.77  companion.opencloud.test
```

### Step 5: Install OpenCloud

Finally, install OpenCloud using Helm. This will create the necessary HTTPRoute
and Gateway resources:

```bash
helm install opencloud . \
  --namespace opencloud \
  --create-namespace \
  --set httpRoute.enabled=true \
  --set httpRoute.gateway.create=true \
  --set httpRoute.gateway.className=cilium \
  --set httpRoute.gateway.annotations."io\.cilium/lb-ipam-ips"="192.168.178.77"
```

### Troubleshooting

If Collabora cannot open documents (WOPI runs inside OpenCloud on the main domain), ensure that:

1. The certificate for `global.domain.opencloud` and `global.domain.collabora` is properly created in the kube-system namespace
2. Collabora can reach `https://<global.domain.opencloud>/wopi` (with self-signed certificates set `collabora.ssl.verification: false`)
3. The Gateway routes both domains
4. The ReferenceGrant is properly configured to allow the Gateway to access the TLS certificates

You can check the status of the certificates:

```bash
kubectl get certificates -n kube-system
```

Or check the logs of the Collabora pod:

```bash
kubectl logs -n opencloud -l app.kubernetes.io/component=collabora
```

You can also check the status of the HTTPRoutes:

```bash
kubectl get httproutes -n opencloud
```

## 📜 License

This project is licensed under the **AGPLv3** licence. See the [LICENSE](../../LICENSE) file for more details.

## Community Maintained

This repository is **community-maintained** and **not officially supported by OpenCloud GmbH**. Use at your own risk, and feel free to contribute to improve the project!
