# Testing guide

chart-base is tested in layers. Each layer is cheap where it can be and realistic where it has to be,
and each one proves something the others cannot. This guide is for contributors and reviewers: for every
layer it says what it proves, where it lives, how to run it locally and where CI runs it. Tool
installation is in the [development guide](development.md#tools-and-versions). All commands run from
the repository root.

Contents:

- [Overview](#overview)
- [Unit tests](#unit-tests)
- [Lint on Helm 3 and 4](#lint-on-helm-3-and-4)
- [Manifest validation with kubeconform](#manifest-validation-with-kubeconform)
- [The alias contract](#the-alias-contract)
- [The 1.0 contract](#the-10-contract)
- [README recipes](#readme-recipes)
- [End-to-end on kind](#end-to-end-on-kind)
- [Umbrella lifecycle on kind](#umbrella-lifecycle-on-kind)
- [Documentation checks](#documentation-checks)
- [Workflow checks](#workflow-checks)
- [Release signing checks](#release-signing-checks)
- [Mutation testing as a review practice](#mutation-testing-as-a-review-practice)
- [Definition of done for a feature](#definition-of-done-for-a-feature)

## Overview

| Layer | Proves | Runs locally without Docker | CI job |
|---|---|---|---|
| Unit tests | What the templates render, and what the schema and guards reject | Yes | `unit tests` |
| `helm lint --strict` | The chart lints on every scenario, on real Helm 3.22 and 4.3 | Yes | `lint` |
| kubeconform | The rendered manifests are valid for Kubernetes 1.33 and 1.37 | Yes (needs network) | `lint` |
| Alias contract | Several aliases in one umbrella work and stay independent; a `--reuse-values` upgrade from 1.0.0 or the previous release renders as a fresh install, a `null` key added since 1.0.0 included | Yes (git, with the tags) | `lint` |
| 1.0 contract | No values key is removed or renamed, and every new key is listed (names, selectors and label keys: the unit tests) | Yes (jq) | `lint` |
| README recipes | Every YAML block under the README's `## Recipes` renders and is valid for Kubernetes 1.33 and 1.37 | Yes (needs network) | `lint` |
| End-to-end | The manifests really install and run in a cluster, kindnet enforces the NetworkPolicies as rendered, and the API server grants what the RBAC objects say | No (needs kind) | `e2e` |
| Umbrella lifecycle | An umbrella with a Deployment, a CronJob and a Job alias survives an install, a values change, a rollback and an uninstall: the object set of each revision, no object recreated, no selector changed, the Job hook run per phase, nothing left | No (needs kind) | `e2e` |
| Documentation | The README is not stale; every link and anchor resolves | Yes | `docs` |
| Workflows | The workflow files are sound; the PR title is a conventional commit | Yes (actionlint) | `workflows`, `pr-title` |
| Release signing | The signing steps of `release.yaml` verify a real signed release, and refuse a wrong identity, a missing bundle type and a bad digest | Yes (needs network; cosign, jq, yq, curl) | `release signing checks (cosign)` |

A single required check, `ci-ok`, depends on all the jobs. chart-testing (`ct`) is deliberately not used
([ADR-0023](../adr/0023-no-chart-testing.md)).

## Unit tests

**What it proves.** The rendered manifests for each workload type and flag combination, the contract
(names, labels, `envFrom`, mounts, hook annotations, checksums), and the negative cases: every rule of
`values.schema.json` and every guard of `templates/validate.yaml` fails with the expected message.

**Where it lives.**

- Suites in `tests/<area>_test.yaml`, one per workload type, object or block of values (`deployment`, `grpcroute`,
  `common_labels`, ...). `<area>_guards_test.yaml` holds the schema rules and guards of an area, `validate_test.yaml`
  the guards that span areas, `schema_test.yaml` the schema, and `contract_test.yaml` [the 1.0 contract](#the-10-contract).
  The first line of each file says what it covers: `grep '^suite:' tests/*_test.yaml` lists them. A suite renders
  only the templates it lists, so the schema and guard suites list `templates/validate.yaml`.
- Shared values in `tests/values/`: `base.yaml`, the minimum valid values every suite starts from, and the inputs of
  single suites or cases, loaded as values files the way an umbrella feeds chart-base
  ([pitfalls](development.md#pitfalls)).
- Snapshots in `tests/__snapshot__/`, one per `ci/` scenario: a change to the rendered manifests shows as a snapshot
  diff, which is what reviewers read ([updating them](development.md#the-tdd-loop)).
- **Schema tests** use `failedTemplate` with an `errorPattern` that matches one error's path and message, for example
  `"/image/repository': minLength"`, never `errorMessage` or a pattern that spans two errors: Helm's schema library
  collects an object's errors while it ranges over a Go map, so they come in no fixed order. `errorMessage` stays
  right for a guard, whose message is one error.
- **Guard tests** assert the `chart-base[<alias>]: ...` messages, including the boundaries: a 63-character name
  passes and a 64-character one fails, and the same for 52 and 53 on a CronJob or a StatefulSet, and for 54 and 55
  with `keda.enabled`.

**Run locally.**

```bash
helm unittest --strict .
```

**In CI.** The `unit tests` job, with Helm 4.3.0 and helm-unittest 1.1.2.

**Limit.** helm-unittest embeds its own Helm engine and reads the rendered manifests as YAML 1.2, so it proves neither
Helm 4 behavior nor how Kubernetes reads a YAML 1.1 boolean: [lint](#lint-on-helm-3-and-4) and
[kubeconform](#manifest-validation-with-kubeconform) do ([pitfalls](development.md#pitfalls)).

## Lint on Helm 3 and 4

**What it proves.** `helm lint --strict` passes, with the real Helm binaries, on every `ci/` scenario: `deployment`,
`worker` (a Deployment without a Service), `statefulset`, `cronjob`, `job`, `keda` (a Deployment scaled by a
ScaledObject), `full` (every other Deployment feature at once) and `port-names` (its only port is named `on`). CI runs
it on Helm 3.22.0 and 4.3.0, because Helm 3 still receives security fixes and consumers still use it
([ADR-0019](../adr/0019-helm-4-first-helm-3-tested.md)).

**Lint fails on schema errors, not on guards.** In lint mode Helm prints a guard's message as an INFO line
(`level=INFO msg="funcMap fail"` on Helm 4, `[INFO] Fail:` on Helm 3) and exits 0, and it renders under the
placeholder release name `test-release` ([ADR-0044](../adr/0044-guards-fail-the-render-helm-lint-reports-them.md)).
Such a line in a lint log is a guard that fails the render with those values under that release name. A guard is
proven by its unit test and by a render (`helm template`, which the next layer runs on every scenario), never by
lint.

**Where it lives.** `ci/*-values.yaml` and the `lint` job of `.github/workflows/ci.yaml`. The Helm matrix is bumped by
hand ([Renovate runbook](../runbooks/renovate.md#what-renovate-does-not-manage)).

**Run locally**, with whichever Helm you have installed:

```bash
for values in ci/*-values.yaml; do
  helm lint --strict . -f "$values"
done
```

## Manifest validation with kubeconform

**What it proves.** Each `ci/` scenario, rendered with `helm template --kube-version`, is valid against
the strict Kubernetes JSON schemas for Kubernetes 1.33 and 1.37, and against the CRD schemas for the
Gateway API, External Secrets, Prometheus Operator and KEDA kinds. Both schema sources are pinned to a commit in the
script, so a run does not change when an upstream catalog changes. The KEDA schema does not hold every bound of the
CRD (`minReplicaCount: -1` passes it); the chart's schema rejects those before a render.

kubeconform parses the manifests with the same YAML library as Helm's client (YAML 1.1 rules), so it is the layer that
sees a value YAML 1.1 reads as a boolean: the `port-names` scenario's port `on`, rendered without `quote`, would fail
here with a `got boolean` error.

**Where it lives.** `.github/scripts/validate-manifests.sh <chart-dir> <kubernetes-version>`, run on the oldest and
the newest supported versions ([ADR-0018](../adr/0018-kubernetes-version-floor.md)).

**Run locally.** Needs `helm` and `kubeconform` on `PATH` and network access to fetch the schemas:

```bash
.github/scripts/validate-manifests.sh . 1.33.12
.github/scripts/validate-manifests.sh . 1.37.0
```

Each scenario ends with a `Summary:` line that must report `Invalid: 0, Errors: 0`.

**In CI.** The `lint` job, on both Helm versions, with kubeconform 0.8.0 verified against the published
checksums.

## The alias contract

**What it proves.** That chart-base works the way it is consumed: as several aliased dependencies of an umbrella.
The script builds a **throwaway umbrella** in a temporary directory with three aliases, `api`, `worker` and a
hyphenated `nightly-cleanup` (a CronJob), renders it as the release `vending` in the namespace `platform`, and checks:

- **Identity:** `<alias>.enabled` adds or removes the component; objects are named `<release>-<alias>`, no two aliases
  render the same `kind/name`, and `helm.sh/chart` keeps the real chart name; the schema is enforced per alias and
  names the alias in the error, so a typo under an alias fails; an uppercase alias is rejected.
- **Isolation:** each integration stays inside its component: the monitors, the NetworkPolicies and their sibling
  references (`fromComponents`, `toComponents`), the Roles and RoleBindings (subjects in the release namespace, two
  aliases binding `view` without a duplicated name), `commonLabels`, `commonAnnotations` and `extraObjects`.
- **A `null` in every values layer**, with a one-alias umbrella: U0, the `null` in the umbrella's own values; U1, the
  same plus `--set api.replicas=2`; F, an override file; S, `--set`. Helm 4.3 drops a `null` of the umbrella's own
  values in U0 only and Helm 3.22 never, which is why CI runs the script on both. For every block that accepts a
  `null`, an entry or a field set to `null` must be absent in every layer, and a `null` on a required key must fail
  with an error that names the alias. One check covers each row of the
  [null table of the consuming guide](consuming.md#what-a-null-does-in-each-values-layer).
- **The R layer:** a `--reuse-values` upgrade ([ADR-0064](../adr/0064-from-1-0-0-a-new-key-is-optional.md),
  [ADR-0070](../adr/0070-a-null-means-absent-chart-wide.md)). Every `ci/` scenario is rendered with the `values.yaml`
  of v1.0.0 and of the previous release as its defaults, which is what Helm renders on such an upgrade, and must
  render as with the chart's own defaults; each key added since 1.0.0 that has a default, set to `null`, must render
  as the key absent. A failure prints each release, scenario and key that differs.

**Where it lives.** `.github/scripts/alias-contract.sh <chart-dir>`. It uses a relative `file://` repository (Helm
treats only paths that start with `/` as absolute, which breaks with Windows drive letters) and adds a `NOTES.txt` to
the umbrella (Helm 4 skips subchart schema validation in `helm lint` when the umbrella has no `templates/`).

**Run locally.** Needs `helm`, `yq` (mikefarah, v4) and `git`, with the release tags in the clone
(`git fetch --tags`) for the R layer:

```bash
.github/scripts/alias-contract.sh .
```

It ends with `alias contract: all checks passed`.

**In CI.** The `lint` job, on Helm 3.22.0 and 4.3.0; its checkout has `fetch-depth: 0`, which fetches the tags.

## The 1.0 contract

**What it proves.** That the frozen part of the chart ([ADR-0058](../adr/0058-the-1-0-contract-and-how-it-stays-frozen.md))
has not changed: the object names, the selector labels, the main container's and the chart's volume names, the label and
annotation keys the chart writes, and every values key name. Two layers share it:

- `tests/contract_test.yaml`, a unit suite, pins the names, selectors and keys on the four workload types. A failure
  there is a breaking change for every consumer.
- `.github/scripts/contract-keys.sh` lists every key a values file can set, as a path read from `values.schema.json`
  (`ports[].name`, `volumes.<name>.subPath`, through every `$ref`), and compares it with the committed
  `tests/contract/keys.txt`: a key that is gone fails (a removed or renamed key is a major change), and so does a key
  that is not in the list (a new key is committed with the list). With `--base <commit>` it fails when the list lost a
  line against `<commit>`, unless the pull request title is a breaking Conventional Commit (`type!:`), so a pull
  request cannot pass the compare by rewriting the list.

**Run locally.** Needs `jq`:

```bash
.github/scripts/contract-keys.sh .                                               # compare
.github/scripts/contract-keys.sh --add .                                         # add the new keys to the list
.github/scripts/contract-keys.sh --base main . "feat!: remove image.pullPolicy"  # the pull request check
```

`--add` never removes a line, so after a rename the old key stays listed and the compare keeps failing; a removal for
a major is a line deleted by hand.

**In CI.** The unit suite in the `unit tests` job; the compare and, on a pull request, the base check against
`github.event.pull_request.base.sha` in the `lint` job.

## README recipes

**What it proves.** That every recipe of the README is values a consumer can paste: each YAML block under `## Recipes`
renders through a throwaway umbrella with real Helm, and the manifests are valid for Kubernetes 1.33.12 and 1.37.0 with
the pinned schemas of [kubeconform](#manifest-validation-with-kubeconform). A recipe that drifts from the chart fails
here, not in a consumer's pipeline.

**Where it lives.** `.github/scripts/readme-recipes.sh <chart-dir> [<out-dir>]`. It reads the generated `README.md`
from `## Recipes` to the next `## ` heading and takes every block fenced exactly `` ```yaml `` (other fences are
skipped):

- a block with a top-level `apiVersion` and `kind` is a **manifest**, validated as written;
- a block whose first line is `# values-<name>.yaml` is an **override file**, rendered with `-f` over the block before
  it;
- every other block is **umbrella values**: each top-level key is an alias, except `global` and keys that start with
  `x-` (YAML anchors only), rendered as the release `vending` and piped to `kubeconform -strict`.

Every failure names the README line, the recipe and the Kubernetes version. `<out-dir>` keeps each block's umbrella,
ready for `helm install`.

**Run locally.** Needs `helm`, `kubeconform` and `yq` (mikefarah, v4) on `PATH`, and network access. Regenerate the
README first (helm-docs), since the script reads the generated file:

```bash
.github/scripts/readme-recipes.sh .
```

**In CI.** The `lint` job, on Helm 3.22.0 and 4.3.0.

## End-to-end on kind

**What it proves.** That the manifests are accepted and work in a real cluster, under the same
restrictions consumers have. The other layers never start a pod.

**Where it lives.** `.github/scripts/e2e.sh <chart-dir>` and the `e2e` job of the workflow. It needs Docker and kind,
so it is **not** run locally as part of the usual loop.

The cluster: two legs, Kubernetes 1.33 (kind v0.32.0) and 1.37 (kind v0.33.0), each node image pinned by digest;
Helm 4.3.0; and kind's default CNI, kindnet, which enforces NetworkPolicy. The script installs the Gateway API CRDs,
the Prometheus Operator CRDs (no operator: the e2e proves that the API server accepts the monitors, not that anything
scrapes them), the External Secrets Operator with a `fake` ClusterSecretStore, KEDA and metrics-server, at the
versions of the `*_VERSION` variables of `ci.yaml`. KEDA 2.21 is tested by its project on Kubernetes 1.34 to 1.36, so
both legs run it outside that window, where it only logs a warning; a KEDA release that fails on one leg gets a pin
per leg. The scenarios run in a namespace `vending` that enforces Pod Security `restricted`, which validates the secure
defaults ([ADR-0013](../adr/0013-secure-by-default.md)), next to what an operator would create by hand: a Secret, a
PriorityClass, the sources of the scenarios' volumes and two PersistentVolumeClaims. The image,
`registry.k8s.io/e2e-test-images/agnhost:2.66.1`, runs as a non-root arbitrary UID with a read-only filesystem, serves
HTTP with `netexec`, and has a shell for the checks.

Each scenario is installed with `helm upgrade --install ... --wait --timeout 5m` from its
`ci/<name>-values.yaml`. What each one asserts:

| Scenario | Assertions |
|---|---|
| `deployment` | The Deployment becomes Ready in the restricted namespace. A second upgrade with `--set config.APP_MODE=api-v2` creates a new ReplicaSet: a config change rolls the pods (the checksum annotation). Then two in-place upgrades on Helm 4.3's server-side apply: the claim `e2e-data` as a `persistentVolumeClaim` volume with `strategy: {type: RollingUpdate, rollingUpdate: {maxSurge: 0, maxUnavailable: 1}}` (Ready with the claim mounted), then `strategy: {type: Recreate}` (`spec.strategy` is exactly `{"type":"Recreate"}`). Its init containers and sidecar: the stored `initContainers` are `setup`, `side`, `wait-side` in that order and only `side` carries `restartPolicy: Always`; `wait-side`, which connects to the sidecar on `127.0.0.1:8081`, exited 0 at its first attempt (the runtime proof of the start order); the main container reads `/work/marker`, which `setup` wrote on an `emptyDir`, and a write to `/work`, mounted read-only, fails with `Read-only file system`. |
| `worker` | The worker becomes Ready and there is no Service named for it. It has a PodMonitor labelled `release: e2e` whose endpoint port is the container port `metrics`, and no ServiceMonitor. Its ExternalSecret has `envFrom: false` and one source, an extract of `/sales/certs` with `decodingStrategy: Base64`: the Secret holds exactly `tls.crt` and `tls.key`; `tls.crt`, mounted with `items` at `/etc/certs/tls/tls.crt`, holds the decoded text, and `tls.key` is not a file of the mount; the variable `TLS_KEY` (an `externalSecretKeyRef`) holds the decoded `tls.key`, and no key of the Secret is a variable of the container. |
| `keda` | A Deployment without a Service, scaled by a ScaledObject with one `cron` trigger active one minute a year (1 January, 00:00 to 00:01 UTC) and `minReplicaCount: 0`. The ScaledObject becomes `Ready`, KEDA's HPA `keda-hpa-keda-chart-base` targets the Deployment `keda-chart-base`, and KEDA scales the Deployment to 0 (polled for up to 120 seconds). A second upgrade succeeds and the count stays 0: the chart renders no `replicas`, which would conflict with KEDA under Helm 4 ([ADR-0056](../adr/0056-keda-scaledobject-a-curated-block-with-a-triggers-map.md)). Then the switch to the chart's HPA at zero (`keda.enabled: false`, `autoscaling.enabled: true`): the ScaledObject and KEDA's HPA are gone, the chart's HPA reports `ScalingActive` `False` with the reason `ScalingDisabled`, and the Deployment stays at 0, the trap of the [upgrade guide](../upgrading.md#switching-back-to-the-hpa). Last, the switch to KEDA in one upgrade ([upgrade guide](../upgrading.md#switching-to-keda)): an upgrade with `autoscaling.kedaHandover: true` marks the chart's HPA `validations.keda.sh/hpa-ownership: "false"`, then one upgrade turns the HPA off and KEDA on; the ScaledObject is `Ready`, the chart's HPA is gone and KEDA's HPA targets the Deployment. |
| `cronjob` | A Job created manually from the CronJob (`kubectl create job --from=cronjob/...`) completes within 180 seconds: a restricted pod that reads its config from the ConfigMap, its `env` references (`fieldRef`, `resourceFieldRef`) and the `e2e-shared` Secret injected with `envFrom` and a prefix. Service links are off: `KUBERNETES_SERVICE_HOST` is set, `DEPLOYMENT_CHART_BASE_SERVICE_HOST` (the `deployment` scenario's Service) is not. Its volumes: each run fails if its marker is already on its `ephemeral` volume, writes to an `emptyDir`, and appends its pod name to a file on the existing claim `e2e-runs`; a second manual run must print the first run's pod name. The first run's ephemeral claim (`<pod>-scratch`) is owned by its pod, carries `app.kubernetes.io/instance`, and is gone once the pod is deleted. |
| `job` | The `pre-deploy` hook Job succeeds and its log contains `migrations-ok`: it saw `APP_MODE`, `DB_PASSWORD` (from the ExternalSecret, as a variable and as the mounted file `/etc/app-secrets/DB_PASSWORD`) and `/config/migrations.yaml`, all created as hooks before it ran. A second deploy with `--set-string podAnnotations.revision=2` succeeds, so the Job hook is recreated instead of hitting `field is immutable` ([ADR-0007](../adr/0007-jobs-as-helm-hooks.md)). With a sidecar `side` that the main command reaches first, the hook still completes, its pod is `Succeeded` and the sidecar is terminated. |
| `full` | The ExternalSecret becomes Ready, with `data`, an extract of `/sales/config`, a templated `DATABASE_URL` (`Merge`) and a mount at `/etc/app-secrets`: the Secret holds exactly `DATABASE_URL`, `DB_PASSWORD`, `LOG_LEVEL` and `api-key`; `DB_PASSWORD`, which both sources bring, is the value from `data`; `DATABASE_URL` is rendered from it; the Secret carries the chart's labels; and `api-key` (no variable name) is a variable of the main container. The API server accepts the HTTPRoute (its two rules in order) and the GRPCRoute, and the Service port carries `appProtocol: http`. The Reloader annotations are exactly `e2e-files,e2e-shared,full-chart-base-secrets` (Secrets) and `e2e-rules` (ConfigMaps). In a pod, the `medium: Memory` volume is `tmpfs`; the Secret `e2e-files`, mounted beneath the config-files mount, is readable and read-only; the key `alerts` of `e2e-rules`, mounted with `items`, `defaultMode`, `subPath` and `optional: false`, holds what the script wrote. The Deployment carries `strategy`, `minReadySeconds` and `revisionHistoryLimit`; a pod carries `priorityClassName: e2e-high` resolved to priority 1000, `enableServiceLinks: false`, the `dnsConfig` option and the `hostAliases` entry. The ServiceMonitor and the PrometheusRule are labelled `release: e2e`, there is no PodMonitor, and the NetworkPolicy (both policy types, an `ipBlock` `except`, an `endPort`), the Role (`resourceNames`, a subresource) and the RoleBindings `full-chart-base` and `full-chart-base.view` are accepted. With the sidecar `shipper`, the API server stores the HPA's two metrics as `ContainerResource` of the main container, the HPA stores its `behavior` as rendered, and metrics-server reports the sidecar's usage next to the main container's. `commonLabels` and `commonAnnotations` are on every one of the release's 18 objects in the cluster, read object by object; the Service carries its own annotation; the pod carries the common label and not the annotation; the Secret written by External Secrets carries the common label; and the extra object `full-chart-base.settings` holds `mode: e2e` with the chart's labels. |
| `port-names` | The API server accepts the component whose only port is named `on`, and stores `on` as a string in the Service port name and `targetPort`, the container port name, the Ingress backend port name and the ServiceMonitor endpoint port. |
| `statefulset` | A StatefulSet of two pods (`Parallel`) with a `volumeClaimTemplate` entry `data`: it becomes Ready with 2 ready pods and `serviceName` naming its Service; the Service is headless (`clusterIP: None`); the claims `data-statefulset-chart-base-0` and `-1` are `Bound`, and the pod `-1` mounts its own; a marker written on the claim of pod `-0` is read by the pod that replaces it (a pod's claim outlives the pod). The stored `updateStrategy`, which the scenario does not set, is `RollingUpdate` with `partition: 0` ([ADR-0071](../adr/0071-a-statefulset-workload-type-with-a-claim-per-pod.md)). Then one upgrade with `statefulset: {updateStrategy: {type: OnDelete}}`: `spec.updateStrategy` is exactly `{"type":"OnDelete"}`. |

**What the e2e does not show.** It runs one node, Helm 4.3 only and kindnet only, and generates no load: no scaling
on a metric (it checks the HPA's stored metrics and metrics-server's reported usage, not the controller's arithmetic),
no restart on a Secret rotation (Reloader is not installed), no Multi-Attach rollout failure, no sidecar that never
starts. The ADRs record what was measured against an API server instead, for example
[ADR-0050](../adr/0050-existing-claim-on-a-deployment-and-strategy-rollingupdate-null.md) for volumes and
[ADR-0056](../adr/0056-keda-scaledobject-a-curated-block-with-a-triggers-map.md) for KEDA.

After the scenarios, the **NetworkPolicy checks**: a throwaway umbrella `shop` in a namespace `netpol` with a
default-deny NetworkPolicy, probed from its own pods and from a pod `probe` in a namespace `monitoring`. `api` allows
`fromComponents: [web]` and `metricsFromNamespaces: [monitoring]` (an `http` port, 8080, and a `metrics` port, 9090,
where nothing listens); `web` allows no ingress source and isolates its egress to the cluster DNS and
`toComponents: [api, front]`; `migrate` is a `pre-deploy` Job with its egress isolated to the cluster DNS; `front` is
the README's fronting-proxy recipe (its main container serves 8080, which is not in its `ports`; its sidecar `proxy`
serves the `ports` entry `http`, 8081; `fromComponents: [web]`). Each probe is `agnhost connect` with a 3-second
timeout, retried for up to 10 seconds: an allowed connection connects or is `REFUSED` (nothing listens), a denied one
is a `TIMEOUT`. kindnet fails open, so the **first** check is a deny.

| Check (with the default-deny) | Expected |
|---|---|
| `monitoring/probe` → `shop-web.netpol.svc.cluster.local:8080` | Denied: neither `web`'s policy nor the default-deny allows a source. Fails as "NetworkPolicy is not enforced". |
| The install itself, and the `migrate` Job's log | The Job logged `dns-ok`: under the default-deny it reached the cluster DNS only through its own policy, a hook created before it ([ADR-0041](../adr/0041-job-component-networkpolicy-is-a-hook.md)). The policy is gone after the install (`hook-succeeded`). |
| `web` → `shop-api:8080` | Allowed: DNS by Service name, `web`'s `toComponents: [api]` and `api`'s `fromComponents: [web]`. |
| `web` → the `probe` pod's IP, port 8080 | Denied: `web`'s rules allow only the cluster DNS, `api` and `front`. |
| `monitoring/probe` → `shop-api.netpol.svc.cluster.local:9090` | Allowed (`REFUSED`): `metricsFromNamespaces` opens the `metrics` port. |
| `monitoring/probe` → `shop-api.netpol.svc.cluster.local:8080` | Denied: the monitoring namespace reaches only the metrics port. |
| `web` → `shop-front:8081` | Allowed, and served by the sidecar `proxy`: kindnet resolves the NetworkPolicy's named port on the main container. |
| `web` → `front`'s pod IP, port 8080 | Denied: `front`'s policy opens only the entries of its `ports`, so the application's own port is closed to a client that bypasses the proxy. |

| Check (default-deny deleted: the chart's policies alone) | Expected |
|---|---|
| `api` → the `probe` pod's IP, port 8080 | Allowed: `api`'s policy isolates ingress only (`egress.enabled: false`). The probe also waits until the deletion is enforced. |
| `monitoring/probe` → `shop-web.netpol.svc.cluster.local:8080` | Denied by `web`'s own policy: it isolates `web`'s ingress and allows no source. |
| `web` → the `probe` pod's IP, port 8080 | Denied by `web`'s own policy: it isolates `web`'s egress. |

No check depends on an `ipBlock` matching a pod IP, which kindnet does and some CNIs never do.

Last, the **RBAC checks**: a throwaway umbrella `ops` in a namespace `rbac`, next to a ServiceAccount `e2e-existing`
that says `automountServiceAccountToken: false`, as a platform team would create one. `api` runs as `e2e-existing`
with `automountToken: true` and `rbac.rules` on leases, the ConfigMap `ops-api-state` and `pods/log`; `viewer` has
`rbac.clusterRoles: [view]`; `migrate`, a `pre-deploy` Job, lists ConfigMaps with its own token, which only its hook
Role and RoleBinding allow. `kubectl auth can-i` exits 1 for an error as for a "no", and answers "no" with a warning
for an unknown resource type or verb, so the script compares its output, fails on a warning, and checks every "no"
after a "yes" for the same ServiceAccount and resource type.

| Check | Expected |
|---|---|
| The install itself, and the `migrate` Job's log | The Job logged `rbac-ok`: it called the API through its own Role and RoleBinding, hooks of its phase ([ADR-0043](../adr/0043-job-component-rbac-is-a-hook.md)). They and its ServiceAccount are gone after the install (`hook-succeeded`). |
| `can-i` as `e2e-existing`: `get pods --subresource=log`, then `get pods` | `yes`, then `no`: a rule on a subresource does not allow its parent. |
| `can-i` as `e2e-existing`: `create leases.coordination.k8s.io`, then `delete leases.coordination.k8s.io` | `yes`, then `no`: the listed verbs only. |
| `can-i` as `e2e-existing`: `get configmaps/ops-api-state`, then `get configmaps/ops-api-other` | `yes`, then `no`: the listed names only. |
| `can-i` as `ops-viewer`: `list pods` and `create pods` in `rbac`, then `list pods` in `default` | `yes`, `no`, `no`: the ClusterRole `view`, granted in `rbac` only. |
| `api`'s pod spec and the ServiceAccounts | The pod runs as `e2e-existing` with the token mounted, while the ServiceAccount still says `false` (the pod's field wins); the chart created no ServiceAccount `ops-api`. |
| From `api`'s pod, with its own token: GET the leases, then GET the Secrets of `rbac` | HTTP 200 (its Role allows it), then 403 (no rule allows it). |

On failure the script prints the objects and events of the failing check's namespace, describes what explains a
failure there, and prints the relevant logs (KEDA's operator, metrics-server, kindnet, the hook Jobs).

**Upgrading from an older release (`E2E_UPGRADE_FROM`).** Unset in CI, where every scenario is a fresh install. Set
it to a directory holding an older chart-base with its `ci/` (the published package has none): each scenario that
release holds is installed from it first and upgraded to the candidate, every object of the older release must keep
its `uid` and its selector, and the checks above then run on the upgraded releases.

```bash
mkdir -p /tmp/v0.11.0 && git archive v0.11.0 | tar -x -C /tmp/v0.11.0
E2E_UPGRADE_FROM=/tmp/v0.11.0 .github/scripts/e2e.sh .
```

**In CI.** The `e2e` job, one leg per Kubernetes version, with `timeout-minutes: 30`. To debug a failure, read the
failing step in the job log first: the `FAIL:` message names what the script expected and prints what it found.
Reproducing it needs a local kind cluster on the same Kubernetes version and the `*_VERSION` variables the script
reads (`GATEWAY_API_VERSION`, `ESO_CHART_VERSION`, `PROMETHEUS_OPERATOR_VERSION`, `KEDA_CHART_VERSION`,
`METRICS_SERVER_CHART_VERSION`).

## Umbrella lifecycle on kind

**What it proves.** That an umbrella of chart-base aliases goes through the life of a release without recreating an
object or moving a selector: the e2e installs and upgrades, but never rolls back or uninstalls.

**Where it lives.** `.github/scripts/umbrella-lifecycle.sh <chart-dir> [<from-chart-ref>]`, after `e2e.sh` on the
same cluster. It installs a throwaway umbrella with three aliases, `api` (a Deployment, `config.APP_MODE: v1`),
`nightly` (a suspended CronJob) and `migrate` (a `pre-deploy` Job), as the release `life` in a namespace that enforces
Pod Security `restricted`:

| Step | Checks |
|---|---|
| Install (revision 1) | The release's objects (`helm get manifest`) are in the cluster, among them the Deployment, the CronJob and the ServiceAccount; the Job hook succeeded. Each object's `uid` and selector are recorded. |
| Upgrade to the candidate (only with `<from-chart-ref>`) | The same objects as revision 1, each with its `uid` and selector; the Job hook ran again (a new Job that succeeded). |
| A values change (`config.APP_MODE: v2` and an `extraObjects` ConfigMap) | Revision 1's objects plus `ConfigMap/life-api.settings`, which holds `mode: v2`; revision 1's `uid`s and selectors; the Job hook ran again; `api` rolled (its pod template revision grew: the checksum annotation). |
| `helm rollback life 1` | Revision 1's objects again and `life-api.settings` deleted; the `uid`s and selectors; `api`'s pod template labels are revision 1's (with `<from-chart-ref>`, the older chart's labels are back); no Job hook ran (chart-base's hooks are `pre-install,pre-upgrade`, never a rollback hook). |
| `helm uninstall` | Polled every 2 seconds for up to 120: nothing labelled `app.kubernetes.io/instance=life` is left but the Job `life-migrate`, a hook, which `helm uninstall` never deletes ([ADR-0007](../adr/0007-jobs-as-helm-hooks.md)); the script then deletes it. |

Each step prints `ok - umbrella lifecycle: <step>: ...`; the first failure prints `FAIL: umbrella lifecycle: <step>:
...` with what was expected and found, then the release history, the namespace's objects and events and the Job's log.
With `<from-chart-ref>` (an OCI reference with its version, or a chart directory), revision 1 is that chart and the
candidate arrives by upgrade, with the same values:

```bash
.github/scripts/umbrella-lifecycle.sh . oci://ghcr.io/jellalshadows/charts/chart-base:0.11.0
```

**In CI.** The `e2e` job, both legs, without `<from-chart-ref>`.

## Documentation checks

**What it proves.** The README is not stale, and every link and anchor in the Markdown files resolves. Both checks run
in the `docs` job.

**README drift.** `README.md` is generated from `README.md.gotmpl` and the comments of `values.yaml`
([ADR-0025](../adr/0025-generated-english-readme.md)). The second command must print nothing and exit 0:

```bash
helm-docs --chart-search-root . --template-files README.md.gotmpl
git diff --exit-code README.md
```

**Link check.** lychee runs offline: it checks that files and anchors exist, not external URLs. Links to this
repository's GitHub URLs (used by the README so that they also work inside the packaged chart) are remapped to the
checkout; on Windows with Git Bash, use `file:///$(cygpath -m "$PWD")/` as the replacement:

```bash
lychee --offline --include-fragments --no-progress \
  --remap "https://github.com/jellalshadows/chart-base/(blob|tree)/main/ file://$PWD/" \
  './**/*.md'
```

## Workflow checks

- **actionlint** lints the workflow files (`actionlint` from the repository root, no arguments).
- **zizmor** audits the workflows for security problems. It runs in CI through its action, with
  `advanced-security: false` so that findings fail the job.
- **PR title** (`pr-title` job): the title must be a conventional commit, because the squash-merge uses it
  as the commit message that release-please reads.

Workflow hygiene follows one rule set: `permissions: {}` at workflow level and only what a job needs,
actions pinned by commit SHA with a version comment, `persist-credentials: false`, and tool versions in
`*_VERSION` variables with a `# renovate:` comment ([ADR-0024](../adr/0024-renovate.md)).

## Release signing checks

**What it proves.** That the signing logic of `.github/workflows/release.yaml` works before a release depends on it:
a signing failure after the push cannot be undone, because published versions are never overwritten. The script
extracts the real `run:` blocks of the signing steps with yq (by step name) and runs them against a real signed
release, so it tests the workflow as written: the Sigstore bundle check must accept the provenance and signature
bundles and reject a bundle type that does not exist and a different signer identity; the overwrite guard's digest
extraction must return the right digest from the real manifest headers; and `Digest to sign` must prefer the pushed
digest and refuse a missing or malformed one. A missing or renamed step fails the script with its name.

**Where it lives.** `.github/scripts/release-signing.sh <repository root>`. The fixture is chart-base 0.2.0, pinned
by digest (already signed and attested); `REF=ghcr.io/jellalshadows/charts/chart-base@sha256:<digest>` checks another
published release instead. Registry access is anonymous (an empty `DOCKER_CONFIG`), so a local Docker credential store
does not interfere.

**Run locally.** Needs network access and `cosign`, `jq`, `yq` (mikefarah, v4) and `curl` on `PATH`:

```bash
.github/scripts/release-signing.sh .
```

**In CI.** The `release signing checks (cosign)` job, with the cosign version that `release.yaml` declares in
`COSIGN_VERSION` (read from that file, so a cosign bump from Renovate is exercised in its own pull request). The job
signs nothing and needs only `contents: read`; the signing itself needs the release workflow's OIDC identity and runs
only in a real release.

## Mutation testing as a review practice

A passing test proves nothing until you have seen it fail. When you write or review a test, **break the
template on purpose** and check that the right test goes red:

1. Change one thing the test claims to protect: remove a `required` from the schema, flip a default,
   drop a label, change `toJson` to `toString`, delete the guard's `fail`.
2. Run `helm unittest --strict .`.
3. The test that is meant to guard that behavior must fail, with a message that points to the cause. If
   nothing fails, the behavior is untested. If a test unrelated to the change fails and the intended one
   does not, the intended test asserts the wrong thing.
4. Restore the template.

This is the second half of the TDD loop: the test failed once before the template existed, and it still
fails when the template is broken. Reviewers can ask for the mutation they tried, or run one themselves
on the pull request.

## Definition of done for a feature

From [the principles of the roadmap](../roadmap.md#principles) ("Every feature ships complete"), a feature is
done when the pull request contains:

- helm-unittest tests written test-first, negative cases included;
- a scenario in `ci/`, or an extension of an existing one;
- a check in `e2e.sh` against the real system in kind, whenever an operator or CRD is installed in the
  e2e;
- updated snapshots, with the diff reviewed;
- the rows in the values table (a `# --` comment in `values.yaml`, README regenerated);
- its documentation: a new ADR in `docs/adr/` (context, decision, consequences, rejected alternatives) with its row
  in the [ADR index](../adr/README.md), and updates to the roadmap and the affected guides and runbooks.
