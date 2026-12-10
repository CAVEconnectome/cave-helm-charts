# cave-diver

Helm chart for **CAVE Diver** — a Flask API + React SPA for diving into CAVE
connectivity and feature-space explorer data. It deploys as a **local** CAVE
service, served at `/cave-diver` on every hostname the cluster answers on
(`<cluster_prefix>.<domainName>` plus each `cluster.dns_entries` alias),
alongside tourguide/dash/etc.

```sh
helm repo add cave https://caveconnectome.github.io/cave-helm-charts/
helm install cave-diver cave/cave-diver -f values.yaml
```

## Required values

| Value | Description |
|---|---|
| `cluster.globalServer` | Bare hostname of the CAVE global server, e.g. `global.daf-apis.com` (set as `GLOBAL_SERVER`, which the app normalizes to `https://<host>`, plus the middle-auth `AUTH_*` URLs — mirrors the tourguide chart). |
| `cluster.cluster_prefix` / `cluster.domainName` | Build the default Ingress host `<prefix>.<domain>`. |
| `cluster.dns_entries` | Further hostnames the cluster answers on. Each gets an Ingress rule; a host left out is a 404 from the ingress. |
| `caveDiver.deploymentConfig.files` | Must hold at least one `datastacks/<name>.yaml` (see below). The render fails otherwise, because the app refuses to start without one. |
| `cluster.dockerRegistry` | Image registry (default `docker.io/caveconnectome`). |

The image is `<dockerRegistry>/cave-diver:<tag>`, where `tag` defaults to the
chart `appVersion` (`v`-prefixed). These cluster-level values are normally
supplied by the Terraform-rendered `cluster.yaml` (see terraform-google-cave).

## Path prefix

The app is hardcoded to serve under **`/cave-diver`** (backend blueprint + SPA
routes; frontend Vite `base` / router basename). The Ingress routes
`path: /cave-diver` to it with **no rewrite** — the app owns the prefix. Health
is at `/cave-diver/api/v1/healthz` (unauthenticated; used by all probes).

Do **not** add the `x-forwarded-prefix` annotation that other charts carry.
The path is not rewritten, so the app already sees `/cave-diver`; a forwarded
prefix would be applied on top and doubled in every redirect.

## Authorization

Authentication and the per-datastack `view` permission check both go through
the global server's auth service (`AUTH_*` are derived from
`cluster.globalServer`). The check runs under each caller's own token, so the
chart supplies no service credential and there is none to configure.

## Concurrency & scaling — important

- **`CDV_WORKERS` MUST stay 1.** The stale-while-revalidate poll-ticket store,
  the L1 caches, and the revalidation thread pool live in one process's memory;
  a `/decorations/poll` must reach the process that minted its ticket. Running
  multiple gunicorn workers breaks this (and duplicates caches).
- **Per-pod concurrency comes from threads** (`caveDiver.threads` →
  `CDV_THREADS`, gunicorn `gthread`). The work is I/O-bound (CAVE + GCS), so
  threads release the GIL during the wait.
- **Scale OUT with pods** — CPU-based KEDA `ScaledObject` (or HPA fallback when
  `keda.enabled=false`). cave-diver exposes no `/metrics`, so there is no
  active-requests trigger.
- **Two replicas by default, one disrupted at a time.** Caches and poll
  tickets are per-pod, so `minReplicas: 2`, a surge-first rolling update and a
  `PodDisruptionBudget` (`maxUnavailable: 1`) keep a rollout or node drain
  from being a cold start for everyone.
- **Shutdown has three windows.** A `preStop` sleep (`preStopSeconds`, 10s)
  lets the ingress stop routing to the pod; gunicorn then gets
  `gracefulTimeout` (90s) to finish requests; what remains of
  `terminationGracePeriodSeconds` (120s) lets the worker-exit hook stop
  refreshers and drain GCS cache writes. The chart rejects values where the
  grace period does not exceed the first two combined.
- **Keep-alive outlasts the ingress.** `keepAlive` (75s) is above
  ingress-nginx's 60s upstream keep-alive, so the app never closes an idle
  connection the ingress is about to reuse (a sporadic 502 otherwise).
- **Probes tolerate a busy pod.** Health is served from the same thread pool
  as user requests. Readiness allows a few slow answers; liveness is slower
  again, because a restart discards every cache and ticket on the pod.
- **Memory.** `cacheMemoryBudgetMb` (256) caps all in-process caches
  together; the least-recently-used entry is evicted over it. Measured on
  v1dd with image 2.2.9 under the default 1Gi limit: about 160 MiB idle and
  a peak near 610 MiB with every allowed table attached and 8 concurrent
  requests. Raise the limit and the budget together.
- **Node pool.** Defaults to `cluster.standardPool`. The pod needs 768Mi
  unrequested on a node, which an `e2-small` lightweight node does not
  have (pods stay Pending with `NotTriggerScaleUp ... Insufficient
  memory`). Set `caveDiver.nodePool` to a preemptible pool with larger
  nodes, such as `cluster.meshPool`, to pay less: the in-process caches
  front the GCS cache, so losing a pod costs re-reads only. Enable
  `caveDiver.gcs` for that to hold.
- **Operator guide.** The ordered checklist for turning the service on is
  `docs/deploying.md` in the cave-diver repository.
- **Cookie session affinity** (Ingress) pins a browser to a pod so its poll
  finds its ticket. Cookie — not ClientIP — so institutional-NAT users (one
  shared egress IP) still spread across pods, and throughput is unaffected.

## Optional GCS L2 cache

Off by default (`caveDiver.gcs.enabled=false`) → L1-only per-pod cache. Enable
to persist decoration + synapse caches to GCS so cold pods warm in ~30ms:

```yaml
caveDiver:
  serviceAccountName: cave-diver
  gcs:
    enabled: true
    bucket: my-cdv-cache-bucket
    prefix: cache/
```

The companion Terraform modules create or reference the durable buckets in
the static layer, then create the `cave-diver` Kubernetes ServiceAccount and
least-privilege Google ServiceAccount in the cluster layer. They bind the
identities with GKE Workload Identity and grant bucket IAM. No JSON key is
created. For clusters without Workload Identity, `credentialsSecret` can name
an existing Secret containing `credentialsFilename` (default
`google-secret.json`).

The runtime identity needs `roles/storage.objectUser` on the cache bucket:
normal caching reads and writes objects, while personal-recipe DELETE requires
object deletion. The bucket lifecycle policy remains deployment-owned.

## Deployment configuration with `readFile`

The image intentionally contains no YAML configuration. The chart projects
`caveDiver.deploymentConfig.files` into `/app/config`, preserving each map key
as its relative path. Keep the actual files in the deployment repository and
use a Helmfile `.gotmpl` values file so YAML is never copied into Terraform or
the chart:

```yaml
# cave-diver.yaml.gotmpl
caveDiver:
  deploymentConfig:
    files:
      datastacks/minnie65_public.yaml: |-
{{ readFile "../cave-diver/datastacks/minnie65_public.yaml" | indent 8 }}
      aligned_volumes/minnie65.yaml: |-
{{ readFile "../cave-diver/aligned_volumes/minnie65.yaml" | indent 8 }}
      recipes/minnie65_public/default.yaml: |-
{{ readFile "../cave-diver/recipes/minnie65_public/default.yaml" | indent 8 }}
      examples/minnie65_public/proofread-cell.yaml: |-
{{ readFile "../cave-diver/examples/minnie65_public/proofread-cell.yaml" | indent 8 }}
    binaryFiles:
      examples/minnie65_public/_assets/proofread-cell.webp: {{ readFile "../cave-diver/examples/minnie65_public/_assets/proofread-cell.webp" | b64enc | quote }}
```

Then add the rendered values file after the generated defaults in Helmfile:

```yaml
values:
  - cluster.yaml
  - cave-diver.defaults.yaml
  - cave-diver.yaml.gotmpl
```

Paths must be relative and may not contain a `..` segment. ConfigMaps have a
1 MiB total-size limit, so large assets belong in GCS rather than
`binaryFiles`. Any deployment-config change alters a pod-template checksum and
therefore rolls the Deployment.

## Recipe and feature-table content in GCS

The effective recipe catalog is a cascade, always scoped to one datastack:

1. deployment files under `/app/config/recipes/<datastack>/`;
2. dataset files under
   `<contentBaseUri>/recipes/<datastack>/`, overlaid by recipe id;
3. personal recipes in the userdata bucket (`caveDiver.userdata.bucket`), which is separate from the cache bucket.

Set the independently updated dataset layer and feature-table catalog with:

```yaml
caveDiver:
  contentBaseUri: gs://my-cdv-content/
  featureTablesBaseUri: gs://my-cdv-content/
```

The pod identity needs `roles/storage.objectViewer` on content buckets. Dataset
recipe updates are observed through the app's stale-while-revalidate catalog
cache (five-minute soft TTL by default), without a Helm release or pod restart.

Deployment recipes are the stable baseline and require a rollout because the
registry validates them at boot. Personal recipes remain user-scoped and are
read/written through the API.

Feature tables default to the mounted `/app/config/feature_tables/` tree when
`featureTablesBaseUri` is empty. `contentBaseUri` is optional; when empty, the
shared recipe catalog consists only of deployment files.
