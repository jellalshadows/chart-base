# Consuming chart-base from a domain umbrella

This guide is for platform teams that write an umbrella chart for a business domain and deploy it.
The [README](../../README.md) has the quick start, the recipes and the values table; this guide
explains the model behind them, the reason for each rule, and what to expect when something is wrong.
chart-base is tested on Helm 4.3.0 and 3.22.0 ([ADR-0019](../adr/0019-helm-4-first-helm-3-tested.md)). *Source
reading* marks a behavior read in the upstream source and not run.

Contents:

- [The model](#the-model)
- [The umbrella `Chart.yaml`](#the-umbrella-chartyaml)
- [Values: nested under the alias](#values-nested-under-the-alias)
- [What a null does in each values layer](#what-a-null-does-in-each-values-layer)
- [Rules](#rules)
- [Init containers and sidecars](#init-containers-and-sidecars)
- [Secrets from External Secrets](#secrets-from-external-secrets)
- [Secrets created by operators](#secrets-created-by-operators)
- [Autoscaling: the HPA and KEDA](#autoscaling-the-hpa-and-keda)
- [A StatefulSet: a claim per pod](#a-statefulset-a-claim-per-pod)
- [Common labels and annotations, and extra objects](#common-labels-and-annotations-and-extra-objects)
- [Failure behavior](#failure-behavior)
- [Recommendations for umbrella authors](#recommendations-for-umbrella-authors)
- [Upgrading chart-base](#upgrading-chart-base)
- [Verifying what you deploy](#verifying-what-you-deploy)

## The model

- **One umbrella chart per business domain** (for example `vending`).
- **One `chart-base` dependency per component**, each with a different `alias` (`sales`, `machines`,
  `front-web`). One alias renders **one workload**: a Deployment, a StatefulSet (1.6.0), a CronJob or a
  Job, plus the objects that belong to it (Service, ConfigMaps, ExternalSecret, and so on). A worker is a
  Deployment with `service.enabled: false`.
- **One Helm release per domain.** The umbrella is installed once, so every component of the domain
  is upgraded and rolled back together. This is the accepted trade-off of the model: a broken
  component can fail the deploy of the whole domain. chart-base reduces the risk by failing at
  render time on invalid values, before anything reaches the cluster (see
  [Failure behavior](#failure-behavior)).
- chart-base is an **application chart**, not a library chart, so that Helm validates every alias's
  values against chart-base's `values.schema.json`
  ([ADR-0001](../adr/0001-application-chart-consumed-through-aliases.md)).

Every object is named `<release>-<alias>` (`vending-sales`); the ConfigMaps and the Secret add a
suffix (`-env`, `-files`, `-secrets`)
([ADR-0008](../adr/0008-names-are-release-alias-and-never-truncated.md)). There are no
`nameOverride` or `fullnameOverride` keys: the alias is the identity
([ADR-0009](../adr/0009-no-name-overrides.md)).

## The umbrella `Chart.yaml`

This is the quick start's file, one dependency per component. `<chart-base version>` is a placeholder:
the current version is in the [README quick start](../../README.md#quick-start) and in the
[CHANGELOG](../../CHANGELOG.md).

```yaml
# vending/Chart.yaml
apiVersion: v2
name: vending
version: 0.1.0
dependencies:
  - name: chart-base
    version: <chart-base version>
    repository: oci://ghcr.io/jellalshadows/charts
    alias: sales
    condition: sales.enabled
  - name: chart-base
    version: <chart-base version>
    repository: oci://ghcr.io/jellalshadows/charts
    alias: machines
    condition: machines.enabled
```

| Line | Meaning |
|---|---|
| `apiVersion: v2`, `name`, `version` | An ordinary Helm 3/4 chart. The umbrella has its own version, independent of chart-base's. |
| `name: chart-base` | The chart to pull. The same name is repeated once per component. |
| `version: <chart-base version>` | An exact chart-base version. It must be **identical in every entry** (see [Rules](#rules)). |
| `repository: oci://ghcr.io/jellalshadows/charts` | The OCI registry that holds the chart, public on GHCR ([ADR-0003](../adr/0003-oci-on-ghcr.md)). It must be the same URL in every entry. With OCI there is no `helm repo add`. |
| `alias: sales` | The name of the component. Helm renames the subchart to the alias, so the alias becomes the key for the component's values and the `<alias>` part of every object name. |
| `condition: sales.enabled` | Helm reads this path in the umbrella's values and drops the whole component when it is `false`. |

```bash
helm dependency update vending/     # downloads chart-base into vending/charts/ and writes Chart.lock
helm template vending vending/      # renders vending-sales, vending-machines, ...
```

chart-base requires Kubernetes 1.33 or later. Its `kubeVersion` is `>=1.33.0-0`, and a guard in the
templates repeats the check because Helm does not check a subchart's `kubeVersion`
([ADR-0018](../adr/0018-kubernetes-version-floor.md)).

## Values: nested under the alias

All configuration of a component lives under its alias, in one values file for the whole umbrella
(the recipes in the [README](../../README.md#recipes) show complete examples):

```yaml
# vending/values.yaml
sales:
  enabled: true
  image: {repository: ghcr.io/acme/sales, tag: "1.4.2"}
  resources:
    requests: {cpu: 250m, memory: 512Mi}
machines:
  enabled: false
```

- **`global` is reserved for toggling.** Helm injects `global` into every alias. chart-base accepts
  the key and never reads it, so nothing in a component's behavior may depend on it. Use `global`
  in the umbrella only to switch components on and off.
- **`enabled` is reserved for `condition: <alias>.enabled`.** chart-base accepts it and ignores it.
- **Every other key is checked.** The schema is strict: an unknown key under an alias is an error, not
  an ignored value ([ADR-0011](../adr/0011-strict-draft-07-schema.md)). Required keys such as
  `image.repository`, an image tag or digest, and `resources.requests` must be present
  ([ADR-0014](../adr/0014-resource-requests-required.md)).
- **Quote a map key that YAML 1.1 reads as a boolean** (`on`, `yes`, `no`, `y`, `n`, `off`, lowercase, capitalized or
  uppercase). From a values file, unquoted, it reaches the chart as `true` or `false`, and two such keys collide
  silently: two sidecars `on` and `yes` render ONE container `"true"`. A quoted key (`"on":`) and a `--set` path keep
  the word.
- **A `null` does not always delete a key**: what it does depends on the values layer and on the map
  ([next section](#what-a-null-does-in-each-values-layer)). chart-base's schema marks as `required` the keys whose
  deletion would silently change a default, so such a `null` fails instead of flipping the default
  ([ADR-0027](../adr/0027-required-keys-in-the-schema.md)).

## What a null does in each values layer

Helm deletes a key set to `null` only when the chart's own `values.yaml` defines it; from 1.5.0 chart-base removes a
`null` map entry or optional member itself ([ADR-0070](../adr/0070-a-null-means-absent-chart-wide.md)). Helm 4.3 adds
one exception of its own: it drops a `null` written in the umbrella's own values while nothing is passed for that
component. So the result depends on where the `null` is written:

- **Passed:** from `-f` or `--set`; from the umbrella's own values on Helm 3.22; from the umbrella's own values on
  Helm 4.3 when a `-f` or `--set` value names that alias.
- **Umbrella only (Helm 4.3):** from the umbrella's own values on Helm 4.3 while nothing is passed for that alias.

Each row is pinned on both Helm versions by the alias contract ([testing guide](testing.md#the-alias-contract)).

| The `null` is written on | Passed | Umbrella only (Helm 4.3) |
|---|---|---|
| a chart default the schema requires ([ADR-0027](../adr/0027-required-keys-in-the-schema.md): `serviceAccount.automountToken`, `job.ttlSecondsAfterFinished`, `podSecurityContext`, `keda.minReplicaCount` and `keda.maxReplicaCount`; [ADR-0053](../adr/0053-externalsecret-datafrom-template-files-and-an-envfrom-switch.md): `externalSecret.envFrom`, `externalSecret.template` and its `mergePolicy`) | Helm removes it; the render fails (`missing property`) | ignored: the default stays (nothing fails when the default is valid; `resources` and `image.repository` then fail the schema like the next row) |
| a key that an enabled block needs ([ADR-0047](../adr/0047-when-enabled-keys-required-externalsecret-source-probe-port-names.md): `cronjob.schedule`, `externalSecret.secretStoreRef.kind` and `.name`, `httpRoute.parentRefs`, `ingress.hosts`; [ADR-0061](../adr/0061-reserved-metadata-keys-and-a-required-ingress-class.md): `ingress.className`) | Helm removes it; the render fails (`missing property`) | ignored: the default (`""`, `[]`) stays and fails the schema (`minLength: got 0, want 1`, `minItems`); for `secretStoreRef.kind` the default `ClusterSecretStore` stays and renders |
| any other chart default (`podSecurityContext.runAsUser`, `securityContext.readOnlyRootFilesystem`, `ingress.className` while the Ingress is off) | the default is gone | ignored: the default stays |
| a whole map that the chart's `values.yaml` defines (`config`, `env`, `podLabels`, `podAnnotations`, `nodeSelector`, `configFiles.files`, `volumes`, `initContainers`, `sidecars`, `keda`, `commonLabels`, `commonAnnotations`, `service.annotations`, `extraObjects`), and `autoscaling.behavior` and the list `autoscaling.metrics` | cleared (`keda: null` is KEDA off; `metrics: null` renders the built-in targets) | same result |
| a whole map that the chart's `values.yaml` does not define (`resources.requests`) | schema error `got null, want object` | Helm drops it, and the required `requests` is then missing (`missing property 'requests'`) |
| a required field of an entry or of a closed object (`valueFrom`, a source's `key`, a hook's `httpGet.port` or `exec.command`, a probe's `exec.command`), the only member of a `valueFrom` or a hook (every member `null`), or a reserved key of a label or annotation map ([ADR-0068](../adr/0068-schema-checks-on-map-keys-report-the-right-path.md)) | schema error (`got null, want …`, `'oneOf' failed, none matched`, `false schema`) | Helm drops it: a reserved key is then absent, a required field is missing (`missing property`), and a `valueFrom` or a hook left without a member fails the `oneOf` |
| a key inside a pass-through object (`affinity.<key>`) | rendered as `null` in the manifest | dropped |
| one entry of a map (`config.<KEY>`, `env.<NAME>`, a key of a label or annotation map, `nodeSelector.<key>`, a file of `configFiles.files`, an entry of `volumes`, `initContainers`, `sidecars`, `externalSecret.data`, `externalSecret.template.data`, `keda.triggers` or `extraObjects`, an entry of `resources.limits` or of `resources.requests` other than `cpu` and `memory`); an optional member of a closed object (`lifecycle.postStart`, a hook's handler next to another one, `strategy.rollingUpdate` or its `maxSurge`, `dnsConfig.options`, `ports[].servicePort`, a direction of `autoscaling.behavior`, a field of a main-container probe, a `valueFrom` source next to another one); an optional field below one of these, through maps (a list is kept as written) | removed by chart-base; a `commonLabels` or `commonAnnotations` value for the same key then applies ([ADR-0070](../adr/0070-a-null-means-absent-chart-wide.md) lists every case) | removed |

When passed, a `null` stays an error on a required field, as the only member of a `valueFrom` or a hook, on a reserved
key (row 6) and inside a list; a pass-through object renders it (row 7). What follows for overlays:

- **An overlay removes what a lower layer set** by setting it to `null`: one entry of a map (`env.<NAME>: null`,
  `keda.triggers.<name>: null`), one optional field of it, or a whole map that the chart's `values.yaml` defines
  (`commonLabels: null`). It switches a variable to another source by setting the inherited one to `null` next to it
  (`valueFrom: {externalSecretKeyRef: null, secretKeyRef: {name: pg, key: password}}`), and a volume to another type by
  setting the previous type's fields to `null`. A list (`externalSecret.dataFrom`, `autoscaling.metrics`) is replaced
  whole, and a `null` item in it is a schema error.
- **No `--set` below a removed entry.** An environment that removes an entry with `null` must not pass a `--set` below
  that entry: Helm itself fails (`failed parsing --set data: unable to parse key: interface conversion: interface {} is
  nil, not map[string]interface {}`).
- **A removal can leave a block invalid.** `externalSecret.data: null` with `externalSecret.enabled: true` and no
  `dataFrom` entry fails the source guard. A `behavior` whose every direction is `null` is not rendered, and a direction
  whose every field is `null` renders `{}`, which the API server fills with its defaults; Umbrella only (Helm 4.3), the
  same `null`s leave a `behavior` or a direction empty, which fails `minProperties`.
- **On Helm 4, lint and template an umbrella with the same `-f`/`--set` values the deploy uses**: a `null` in the
  umbrella's own values is ignored until a value is passed for that component.

## Rules

What an umbrella must get right, each with its reason.

**One `chart-base` version and one repository URL for every alias of an umbrella.**
Helm's named templates (`define`) are global across an umbrella's subcharts. With two versions of
the same chart in one umbrella, their template definitions collide and one version ends up rendering
every alias; and `helm package` drops one of the versions. Pin the same `version:` and the same
`repository:` in every entry
([ADR-0001](../adr/0001-application-chart-consumed-through-aliases.md)).

**Aliases are lowercase kebab-case, and `<release>-<alias>` must fit in 63 characters (52 for a CronJob or a
StatefulSet).**
Object names must be valid DNS-1035 labels, which forbids uppercase. The lower limit leaves room for what a controller
appends: a CronJob's controller adds an 11-character timestamp to the name of every Job it creates, and the StatefulSet
controller writes the name, with a hash of up to 10 characters, in a label of every pod. chart-base fails the render
for a name that is invalid or too long and never truncates it, because two truncated names can collide. Renaming an
alias renames every object of the component, so Helm deletes the old objects and creates new ones
([ADR-0008](../adr/0008-names-are-release-alias-and-never-truncated.md),
[ADR-0071](../adr/0071-a-statefulset-workload-type-with-a-claim-per-pod.md)).

**Toggle components with a real boolean: `sales.enabled: false`.**
Helm only honors a boolean at the `condition` path. With a string such as `"false"`, Helm logs a warning ("returned
non-bool value") and does not apply the condition, so the component stays in the release (source reading of Helm 3.22.0
and 4.3.0); chart-base's schema, which declares `enabled` as a boolean, then rejects the value at render time. Write
`false`, not `"false"`, and be careful with tooling that turns every value into a string
([ADR-0011](../adr/0011-strict-draft-07-schema.md)).

**Quote image tags: `tag: "1.10"`.**
YAML reads an unquoted `1.10` as the number 1.1. The schema only accepts a string for `image.tag`, so an
unquoted tag fails at render time ("got number, want string") instead of deploying `1.1`.

**Turning on autoscaling or KEDA for a running component scales it to 1 once.**
With `autoscaling.enabled: true` or `keda.enabled: true` the workload no longer sets `spec.replicas`, so that the
autoscaler and Helm do not fight over it. On an existing release, Kubernetes treats the removed field as the default
of 1 replica (measured on a Deployment, on kube-apiserver 1.33.0 and 1.37.0), and then the autoscaler scales it (source
reading). Expect a single dip when you enable it on a component that is already serving traffic.

**KEDA needs its CRDs, its operator and its metrics API server, and one autoscaler per component.**
The KEDA chart installs them, and its admission webhook, by default (the e2e runs 2.21.0). Without the CRDs the whole
release fails at install ([ADR-0012](../adr/0012-no-capabilities-gating.md)); without the operator a ScaledObject
cannot be deleted (its finalizer); without the metrics API server, which serves `external.metrics.k8s.io`, the HPA
KEDA creates reads no trigger but `cpu` and `memory` (source reading of the KEDA chart). The optional webhook is what
denies a second autoscaler of a Deployment. `autoscaling.enabled` and `keda.enabled` together fail the render; a
running component switches with the [upgrade guide](../upgrading.md#switching-to-keda)
([ADR-0056](../adr/0056-keda-scaledobject-a-curated-block-with-a-triggers-map.md);
[more](#autoscaling-the-hpa-and-keda)).

**`externalSecret` needs External Secrets Operator 0.16 or later, with its default template delimiters.**
The chart renders `external-secrets.io/v1`, which External Secrets serves from 0.16.0 and alone from 0.17.0 (source
reading; the e2e runs 2.11.0 only). The guard that rejects a constant in `template.data` looks for `{{`: a cluster
whose External Secrets controller runs with other delimiters cannot use `template.data`
([ADR-0053](../adr/0053-externalsecret-datafrom-template-files-and-an-envfrom-switch.md);
[more](#secrets-from-external-secrets)).

**Install [Stakater Reloader](https://github.com/stakater/Reloader) with `reloadStrategy: annotations`.**
Config changes roll the pods through a checksum annotation, inside the deploy. A Secret that External Secrets syncs, or
a Secret or ConfigMap that an operator or another team maintains, changes outside it, and the chart never sees its
content. With `reloadOnChange: true` (the default) chart-base lists them in Reloader annotations on the Deployment or
StatefulSet, so their changes reach the pods; without Reloader in the cluster the annotations do nothing. The
`annotations` strategy, set in Reloader's own installation, avoids drift between the cluster and what GitOps tools
render ([ADR-0006](../adr/0006-checksum-for-config-reloader-for-secrets.md),
[ADR-0033](../adr/0033-component-level-reload-on-change.md)).

**A Gateway whose listener allows routes from the application namespace.**
An HTTPRoute is accepted only if the listener it attaches to allows it. By default a Gateway
listener only accepts routes from the Gateway's own namespace, so configure `allowedRoutes` on the
listener that the route's `parentRefs` point to
([ADR-0016](../adr/0016-httproute-first-ingress-optional.md)).

**Label the monitors and rules for your Prometheus.**
With its default values, kube-prometheus-stack (checked on chart version 91.8.2) selects only the monitors and rules
labelled `release: <its release name>`: an object without the label is created and silently ignored. Set
`metrics.labels.release` and `prometheusRule.labels.release` to that name, or configure kube-prometheus-stack to select
every object ([README recipe](../../README.md#prometheus-monitoring-kube-prometheus-stack);
[ADR-0038](../adr/0038-one-metrics-endpoint-servicemonitor-or-podmonitor.md),
[ADR-0039](../adr/0039-prometheus-rules-travel-with-the-component.md)).

**NetworkPolicy: a CNI that enforces it, and the namespaces of your Gateway's proxies and of Prometheus.**
`networkPolicy` renders a standard NetworkPolicy, and only the CNI enforces it: on one that does not, the object is
created and nothing is restricted (on EKS, network policy must be enabled in the VPC CNI). The policy allows sources
by namespace name, so list in `fromNamespaces` the namespace of the Gateway's proxy pods (with Envoy Gateway's default
mode, the namespace Envoy Gateway runs in, not the Gateway's) or of the ingress controller's pods, and Prometheus' in
`metricsFromNamespaces`; the render fails without them. Traffic a standard NetworkPolicy cannot select (Cilium's
Ingress or Gateway, a controller on the host network) is allowed elsewhere, for example with a CiliumNetworkPolicy, and
`networkPolicy.ingress.routeTrafficAllowedElsewhere: true` tells the route guard so; it opens nothing. With
`egress.enabled`, the defaults allow DNS to the `kube-system` pods labelled `k8s-app: kube-dns` on port 53: OpenShift
and NodeLocal DNSCache need an `egress.dns` override, and a component that calls the Kubernetes API needs the API
server's endpoint IPs and port in `toCIDRs` (the
[NetworkPolicy recipe](../../README.md#zero-trust-inside-a-domain-umbrella-networkpolicy) has the values). While
`egress.enabled` is `false` the egress destination lists must stay empty (an overlay that turns egress off clears them
with `[]`). Do not use `ipBlock` for pods or Services: some CNIs never match pod traffic with a CIDR
([ADR-0040](../adr/0040-networkpolicy-per-component-with-sibling-references.md)).

**RBAC: a ServiceAccount of the component, a token for what the pods use, and a deployer that holds what it grants.**
`rbac.rules` renders a Role `<fullname>` and a RoleBinding for the pods' ServiceAccount, and `rbac.clusterRoles` a
RoleBinding `<fullname>.<ClusterRole>` per existing ClusterRole, in the release namespace only
([ADR-0042](../adr/0042-existing-serviceaccount-and-namespaced-rbac.md)).

- **Render with the real `--namespace`.** The subject carries the release namespace; without the flag Helm falls back
  to `HELM_NAMESPACE`, the kubeconfig context or `default`, and piping that render into `kubectl apply -n <namespace>`
  can grant the roles to a ServiceAccount of another namespace.
- **A ServiceAccount of the component, with a token.** The render fails for the namespace's `default` ServiceAccount,
  whose permissions every pod of the namespace without its own ServiceAccount gets, and without
  `serviceAccount.automountToken: true`, unless no ClusterRole is bound and `use` is the only verb of every rule (an
  OpenShift SCC `use` grant is checked by admission without a token: source reading).
- **The deployer must hold what it grants**, unless it may `escalate` or `bind`: a CI deployer with the namespace's
  `admin` ClusterRole can grant only what `admin` holds, while Argo CD's and Flux's controllers, bound to
  cluster-admin-like roles by default, can grant more.
- **A ClusterRole is bound by name, and its rules are not checked.** Only `cluster-admin` (and `*`) is rejected; read
  any other's rules, and Kubernetes' *RBAC Good Practices* on what grants more than it names, before you bind it
  (`edit` and `admin` let the pods act as any ServiceAccount of the namespace).

**An existing ServiceAccount: it must exist first, and it brings its own settings.**
With `serviceAccount.create: false` and `serviceAccount.name`, the pods run as a ServiceAccount the chart does not
create, for example one that a platform team annotated with a cloud identity (the
[README recipe](../../README.md#an-existing-serviceaccount-with-a-cloud-identity-eks-irsa-gke-and-azure-workload-identity)
covers the identities). It must exist before the pods: the API server rejects them otherwise. Its `imagePullSecrets`
are added to pods that set none, and its deprecated `kubernetes.io/enforce-mountable-secrets` annotation rejects pods
that reference a Secret it does not list, the component's `externalSecret` Secret included. Its annotations are its
owner's: `serviceAccount.annotations` fails the render with `create: false` (an override file clears inherited
annotations with `serviceAccount.annotations: null`; `{}` clears nothing). Handing the chart's own ServiceAccount over
under its name takes two deploys, or, on a `job` component, whose ServiceAccount is a hook, a create by its owner after
a successful deploy ([upgrade guide](../upgrading.md#keeping-the-charts-serviceaccount-under-its-name)).

**`extraObjects`: named by the chart, in the release namespace, checked only by kind.**
An extra object is named `<release>-<alias>.<key>`, installed in the release namespace and rendered as written. A custom
kind needs its CRD in the cluster, or the whole release fails, and a kubeconform schema location. An extra autoscaler
or budget of the component's own pods fights the chart: use `autoscaling`, `keda` and `pdb`
([more](#common-labels-and-annotations-and-extra-objects)).

**Job components: expect them to run as Helm hooks.**
A component with `workload.type: job` is rendered as a Helm hook (`job.phase: pre-deploy` by default, or
`post-deploy`), and its ServiceAccount, ConfigMaps, ExternalSecret, NetworkPolicy, Role, RoleBindings and extra objects
are hooks of the same phase. Hook resources are not part of the release, so `helm uninstall` does not delete them
([ADR-0007](../adr/0007-jobs-as-helm-hooks.md)). The exception is the component's PrometheusRule: a regular release
object, deleted by `helm uninstall`, and on the first install created only if the pre-deploy hook succeeds
([ADR-0039](../adr/0039-prometheus-rules-travel-with-the-component.md)). If Helm's `--timeout` expires while the Job
still runs, Helm deletes those support resources under the running pod: keep `job.activeDeadlineSeconds` below
`--timeout`. With `networkPolicy` or `rbac` on, let the Job retry its first connections and API calls for a few
seconds: a new policy or binding takes effect some time after it is created (the e2e's Job makes up to 20 attempts, one
second apart; [ADR-0041](../adr/0041-job-component-networkpolicy-is-a-hook.md),
[ADR-0043](../adr/0043-job-component-rbac-is-a-hook.md)). A pre-deploy Job's `serviceAccount.name` must not name a
ServiceAccount that a sibling component creates: it does not exist yet when the Job runs on the first install.

## Init containers and sidecars

A component's `initContainers` and `sidecars` ([ADR-0051](../adr/0051-init-containers-and-sidecars-are-two-maps-in-one-start-order.md)) live in its pod. What a consumer must know:

- **The start order.** Every container starts in ascending `order` (default 0 for an init container, 1000 for a
  sidecar), init containers first on a tie, then by name; the next one starts once an init container has finished, or
  once a sidecar has started (it runs, and its `startupProbe` passed if it has one: kubelet source reading). To start a
  sidecar before an init container, lower the sidecar's `order`. A sidecar whose `startupProbe` depends on the main
  container never starts, and the pod with it.
- **Probes reach a container on the pod IP** (kubelet source reading), and a probe takes no `host` (Pod Security
  rejects one from policy v1.34). So a health server that listens on `localhost` by default must be told to listen on
  `0.0.0.0`, or the container is probed with `exec` from inside (cloud-sql-proxy's `--http-address` defaults to
  `localhost`, oauth2-proxy's to `127.0.0.1:4180`). Otherwise a sidecar's `startupProbe` never passes and the pod stays
  in `Init`, and a fronting proxy that listens on 127.0.0.1 is unreachable through the Service.
- **What the pod shares.** Every container gets the ServiceAccount token when `serviceAccount.automountToken` is true,
  and with it the component's `rbac` grants and its cloud identity; the NetworkPolicy allowances (an init container
  that calls out needs its destination under `networkPolicy.egress`); `podSecurityContext` (one `fsGroup` for every
  volume: a shared volume isolates nothing); `imagePullSecrets`; the network namespace (a probe by number reaches
  whatever listens on that port). The token directory is reserved in every container's mounts.
- **Resources.** Every container counts: the `order` changes what the scheduler reserves for the pod, the QoS class
  and LimitRange defaults cover every container, and a ResourceQuota on cpu or memory needs the tracked value on init
  containers and sidecars too. The HPA's built-in targets measure the main container once there is a sidecar
  ([ADR-0052](../adr/0052-hpa-targets-measure-the-main-container-with-sidecars.md)).
- **Container names** are lowercase DNS-1123 labels, unique in the pod (the main container is named after the
  component).
- **Batch components.** A sidecar on a `job` or `cronjob` needs `job.activeDeadlineSeconds`: a sidecar that exits
  before it has started is restarted with back-off and never counts as a failure, so without a deadline the run never
  fails (source reading). A sidecar should exit on SIGTERM, otherwise the run lasts up to
  `terminationGracePeriodSeconds` longer; its exit code does not count for the pod's phase, and a hook Job with a
  sidecar completes once the main container is done (source reading; the e2e checks the completion).

## Secrets from External Secrets

A component's `externalSecret` ([ADR-0053](../adr/0053-externalsecret-datafrom-template-files-and-an-envfrom-switch.md), [ADR-0054](../adr/0054-env-externalsecretkeyref-references-the-components-own-secret.md)) renders one ExternalSecret and its
Secret `<fullname>-secrets`; its prerequisites are in [Rules](#rules). What a consumer must know:

- **The precedence.** Inside the Secret: the `dataFrom` entries in list order (a later entry wins), then `data`, then
  `template.data` (under `mergePolicy: Merge`, the chart's default; under a templated `Replace` only the templated keys
  exist) (External Secrets 2.11.0 source reading, and its code run in a harness). In the container: the imported
  `envFrom` sources, then `config`, then the Secret (while `externalSecret.envFrom` is true), then `env`; each later
  one wins. A key that an extract brings replaces a `config` key of the same name, the chart cannot see it, and the
  `env` duplicate check does not either; it can also set a process-level variable such as `HTTPS_PROXY` or
  `JAVA_TOOL_OPTIONS`: extract only remote secrets whose members you control.
- **`envFrom: true` makes every key a variable**, whatever its name (kubelet source reading; the e2e shows that
  `api-key` becomes one), also the keys that `items` projects as files. So the chart requires variable names for the
  keys that reach the Secret and rejects decoded content (`decodingStrategy: Base64`), unless the block is templated
  with `Replace` (the sources are then template inputs only): binary content in a variable keeps the container from
  starting on some kubelet and container runtime versions, or beyond 128 KiB
  ([ADR-0053](../adr/0053-externalsecret-datafrom-template-files-and-an-envfrom-switch.md) lists them). Files,
  certificates and decoded content go with `envFrom: false`, `mountPath` and one
  `env.<NAME>.valueFrom.externalSecretKeyRef` per variable.
- **The values.** A template is written quoted in a values file, never with `--set` (`--set-literal` or `--set-json`
  carry it), and in a helmfile `.gotmpl` values file as ``{{ `{{ .password }}` }}``. `version` is a string: quote a
  numeric version. An overlay replaces the whole `dataFrom` list; a `--set` of one item (`dataFrom[0].extract.key=...`)
  silently drops the other entries when the list comes from the umbrella's own `values.yaml`
  ([ADR-0053](../adr/0053-externalsecret-datafrom-template-files-and-an-envfrom-switch.md)). Vary a remote key per
  environment in one templated values file.
- **Rollouts.** A template is not part of the deploy's rollout: editing it changes the ExternalSecret alone, Helm
  returns without rolling a pod, and the change arrives later through Reloader (outside `--wait` and
  `progressDeadlineSeconds`), never for variables when Reloader is absent or `reloadOnChange` is false. For a file the
  deploy must roll and wait for, use `configFiles` with `${VAR}` placeholders. A template that calls a
  non-deterministic function (`bcrypt`, `htpasswd`, `randAlphaNum`, `randBytes`, `uuidv4`, `now`, `genPrivateKey`)
  changes the Secret at every `refreshInterval`, a restart each time with `reloadOnChange: true` (source reading). A
  `subPath` mount never follows a change of the Secret (source reading).
- **A templated Secret** carries the chart's labels (`template.metadata.labels`) and none of the ExternalSecret's
  annotations (source reading; the e2e checks the labels).
- **While the Secret or a key is missing** (source reading, not run): with `envFrom` the container waits in
  `CreateContainerConfigError`, with a mount the pod stays `Pending` with `FailedMount` events, and a missing `env` or
  `items` key keeps the container from being created. A Deployment then fails at `progressDeadlineSeconds`, a CronJob
  run hangs unless `job.activeDeadlineSeconds` is set, and a hook Job waits until Helm's `--timeout`.
- **A failing sync and Helm.** Only Helm 4's `--wait` looks at the ExternalSecret, and only once External Secrets has
  written `Ready=False`: it then waits the whole `--timeout`; an upgrade that changes the ExternalSecret alone can
  return on its earlier `Ready=True`, and Helm 3.22 never waits for it. The errors of a template appear as
  `SecretSyncedError` and a Warning event on the ExternalSecret, not in Helm, and a source that returns nothing is
  reported `Ready=True` and creates no Secret (source reading): watch the ExternalSecret's events.

## Secrets created by operators

Some Secrets are created inside the cluster by an operator, not synced from a secret manager: the `<cluster>-app`
Secret of a CloudNativePG cluster, the Secret of a Strimzi `KafkaUser`. Reference them by name, in `env` (one key) or
`envFrom` (the whole Secret), instead of copying them through `externalSecret`
([README recipe](../../README.md#operator-created-secrets-and-pod-metadata-cloudnativepg-strimzi-opentelemetry),
[ADR-0031](../adr/0031-existing-secrets-referenced-by-name.md)). The values never appear in your values file, and
rotating the Secret restarts a Deployment's pods through Reloader (a CronJob run or a Job hook reads the current Secret
when it starts). A reference to an object that does not exist is not caught at render time, and the pods wait as for a
[missing ExternalSecret key](#secrets-from-external-secrets). On a CronJob the stuck run stays active
(`job.activeDeadlineSeconds` defaults to `null`) and the default `concurrencyPolicy: Forbid` skips every later run: set
`job.activeDeadlineSeconds` on CronJobs that reference external objects.

## Autoscaling: the HPA and KEDA

A Deployment or StatefulSet component scales with the chart's HorizontalPodAutoscaler (`autoscaling`,
[ADR-0052](../adr/0052-hpa-targets-measure-the-main-container-with-sidecars.md),
[ADR-0055](../adr/0055-hpa-behavior-and-metrics-are-validated-pass-throughs.md)) or with a KEDA ScaledObject (`keda`,
[ADR-0056](../adr/0056-keda-scaledobject-a-curated-block-with-a-triggers-map.md)), never with both. What a consumer
must know:

- **A non-empty `autoscaling.metrics` is the whole list.** It replaces the built-in CPU and memory targets: restate the
  CPU target in it to keep it, and set `targetMemoryUtilizationPercentage: null` (the render fails otherwise). It is
  rendered as written: a `Resource` entry on a component with sidecars measures the whole pod, a `ContainerResource`
  entry with `container: <alias>` the main container. A `Pods`, `Object` or `External` metric needs an adapter that
  serves it (prometheus-adapter, a cloud adapter); the chart cannot see whether one does.
- **`behavior`** shapes the scaling in Kubernetes' own form, on the chart's HPA (`autoscaling.behavior`) or on the HPA
  KEDA creates (`keda.behavior`); the API server stores it as rendered. What the HPA controller does with it is
  Kubernetes source reading, not run.
- **KEDA owns an HPA of its own**, `keda-hpa-<fullname>`, which is not part of the release: with `keda.enabled` the
  resource name is at most 54 characters. Only the operator removes the ScaledObject's finalizer: with the operator
  down, `helm uninstall --wait` fails at its timeout and a switch back to the HPA leaves the ScaledObject `Terminating`.
- **Helm 4 `--wait` reads the ScaledObject's `Ready` condition** (Helm 3 does not look). An upgrade that does not
  change it while its trigger source is down fails at the `--timeout`, unless a `fallback` keeps it Ready. A new or
  changed ScaledObject can pass before KEDA's operator has reported, so `--wait` is no proof that it is Ready: gate on
  `kubectl wait --for=condition=Ready`, as the kind e2e does (measured with KEDA 2.21.0).
- **A `...FromEnv` parameter reads the main container's environment**: its `envFrom`, the component's Secret included
  while `externalSecret.envFrom` is true, and its `env`. Under KEDA's restricted Secret access
  (`permissions.operator.restrict.secret` in the KEDA chart) the scaler fails: use an `authenticationRef` to a
  ClusterTriggerAuthentication then. The chart checks neither a scaler's metadata nor the variable a `...FromEnv`
  names.
- **`cpu` and `memory` triggers** measure the whole pod, sidecars included, unless `metadata.containerName` names the
  main container (the alias) or a non-null sidecar; they need `metricType` `Utilization` or `AverageValue`, and cannot
  scale from zero, so the render fails when only they scale a `minReplicaCount: 0` component.
- **Scale to zero is written on purpose** (`minReplicaCount: 0`; the chart's default is 1, KEDA's own 0). At zero the
  component has no pod behind its Service or route.
- **The PodDisruptionBudget must allow one eviction at the replica floor**, in every mode
  ([ADR-0062](../adr/0062-a-pdb-never-blocks-a-drain-at-the-replica-floor.md)). The floor is `max(keda.minReplicaCount,
  1)` with KEDA, `autoscaling.minReplicas` with the HPA, otherwise `replicas` (at 0 nothing is checked). The render
  fails, naming the floor's source, when `pdb.minAvailable` reaches the floor (a percentage once rounded up, as the
  disruption controller does: `"50%"` of 1 pod is 1) or when `pdb.maxUnavailable` is `0` or `"0%"`. A budget that
  blocks evictions on purpose (a quorum) is `pdb.enabled: false` and a PodDisruptionBudget in `extraObjects`, which the
  chart does not check.
- **A native sidecar's usage is reported** by metrics-server next to the main container's (source reading; the kind
  e2e asserts it), so a `ContainerResource` metric or a `containerName` may name a sidecar, never an init container.
- **Switching a running component** between the chart's HPA and KEDA follows the upgrade guide: from the HPA to KEDA
  in one upgrade is denied by KEDA's webhook ([switching to KEDA](../upgrading.md#switching-to-keda)), and from KEDA
  back to the HPA at zero replicas leaves the component at zero
  ([switching back to the HPA](../upgrading.md#switching-back-to-the-hpa)).

## A StatefulSet: a claim per pod

`workload.type: statefulset` (1.6.0) runs the component as a StatefulSet, for a component that keeps data on a disk of
its own per pod ([ADR-0071](../adr/0071-a-statefulset-workload-type-with-a-claim-per-pod.md)). The pod template, the
probes, the containers, the volumes and the integrations are the Deployment's; what differs:

- **A claim per pod.** A `volumes` entry of type `volumeClaimTemplate` takes the fields of an `ephemeral` entry
  (`size`, `accessMode`, `storageClassName`) and is mounted like any volume, but each pod gets its own claim,
  `<volume>-<fullname>-<ordinal>`, which outlives the pod: a rollout, a restart or a reschedule keeps the data. The
  claims also stay after `helm uninstall` and a scale-down unless `statefulset.persistentVolumeClaimRetentionPolicy`
  says `Delete`. The type fails on any other workload type.
- **A headless Service.** The alias's Service, under the same name, has `clusterIP: None`: each ready pod is
  `<fullname>-<ordinal>.<fullname>.<namespace>.svc`, and the Service's name returns every ready pod's address.
  `service.type` must be `ClusterIP`; traffic from outside the cluster goes through `httpRoute`, `grpcRoute` or
  `ingress`. Without a Service (`service.enabled: false`) the pods have no DNS name.
- **The rollout** is `statefulset.updateStrategy` (`RollingUpdate`, with an optional `partition`, or `OnDelete`) and
  `statefulset.podManagementPolicy` (`OrderedReady`, the default, starts the pods one after the other; `Parallel`
  starts them together). `strategy` and `progressDeadlineSeconds` are ignored. The chart always renders
  `updateStrategy` (`{type: RollingUpdate, rollingUpdate: {partition: 0}}` by default), so a later switch to `OnDelete`
  takes one upgrade. Rendered for Kubernetes 1.37 or later, where the `MaxUnavailableStatefulSet` feature gate defaults
  on, `rollingUpdate` also carries `maxUnavailable: 1`, a constant (`helm template` renders for Helm's built-in
  Kubernetes version unless you pass `--kube-version`).
- **Fixed after the first install:** `podManagementPolicy`, `serviceName` (`service.enabled`) and the claim templates
  (a `volumeClaimTemplate` entry added, removed or renamed, its size, access mode or class). The API server refuses
  such an upgrade; the [upgrade guide](../upgrading.md#what-cannot-change-once-the-statefulset-exists) has the
  procedure. A claim template carries the two selector labels only, never `commonLabels`.
- **One pod for an existing `ReadWriteOnce` claim.** A `persistentVolumeClaim` entry declared `ReadWriteOnce` or
  `ReadWriteOncePod` needs `replicas` 0 or 1 and no HPA (or `keda.maxReplicaCount: 1`), as on a Deployment but without
  the strategy term; for a claim per pod, use a `volumeClaimTemplate` entry.
- **The name** `<release>-<alias>` is at most 52 characters, as a CronJob's ([Rules](#rules)).

## Common labels and annotations, and extra objects

`commonLabels` and `commonAnnotations` are per alias (`global` is not read). The common labels join every labels map the
chart writes (every object's metadata, the pod templates, the CronJob's job template, an `ephemeral` claim template and
the ExternalSecret's `template.metadata.labels`), never a selector and never a StatefulSet's claim template, which the
API server never lets change ([ADR-0071](../adr/0071-a-statefulset-workload-type-with-a-claim-per-pod.md)); the common annotations join every object's
metadata, never a template's. A per-object map wins on a shared key. `extraObjects` renders objects the chart does not
offer ([ADR-0057](../adr/0057-common-labels-and-annotations-service-annotations-and-extraobjects.md)). What to know:

1. **The first mistakes and what to write.** A list fails with `at '/extraObjects': got array, want null or object`:
   write a map keyed by the object's key. A `metadata.name` fails with `at '/extraObjects/<key>/metadata': additional
   properties 'name' not allowed`: the chart names the object `<fullname>.<key>` (`vending-api.settings`), and
   `metadata` takes `labels` and `annotations` only (no `namespace`: the release namespace).
2. **Quote a key that YAML 1.1 reads as a boolean** ([Values](#values-nested-under-the-alias)): an unquoted `on` names
   the object `<fullname>.true`, the key guard passes it, and two such keys make one object without an error.
3. **Only `helm template` catches some mistakes**: the guards of `extraObjects`, and in an umbrella an `-f`
   `extraObjects.<key>.kind: null` or `apiVersion: null` (`got null, want string`) ([why](#failure-behavior)).
4. **An extra autoscaler on the component's Deployment fights the chart**, with the chart's autoscalers off too: the
   chart then renders `spec.replicas`, which Helm 3 resets at every upgrade and Helm 4 can conflict on. Use
   `autoscaling` or `keda`, and `pdb` for a budget of the component's own pods (two budgets over one pod make the
   eviction API refuse every eviction of it).
5. **`helm.sh/resource-policy: keep` in `commonAnnotations`** keeps the regular objects on uninstall, never a `job`
   component's hooks: Helm deletes a hook without reading it
   ([ADR-0042](../adr/0042-existing-serviceaccount-and-namespaced-rbac.md)).
6. **A controller may refuse an extra object's name**: one that copies the name into a label value (63 characters) or
   a DNS label may refuse its `.` or its length (up to 127 characters), and fails at reconcile, not at install
   (unverified in general).
7. **An extra object is an open pass-through below `apiVersion`, `kind` and `metadata`.** The chart checks nothing else
   and gives it no Reloader entry unless the component references it, no checksum and no validation of its content. It
   passes kinds the chart does not offer as features (a SealedSecret, a SecretProviderClass, a cert-manager
   Certificate, a PersistentVolumeClaim); a plain `Secret` is rejected: the integrated secret path is `externalSecret`.
8. **A reserved key's message names the key's own path** (`at '/podLabels/app.kubernetes.io~1name': false schema`, a
   `/` in the key written `~1`). Which maps reject which keys: `commonLabels`, `podLabels`, `metrics.labels`,
   `prometheusRule.labels` and an extra object's own labels reject the chart's label keys (`app.kubernetes.io/name`,
   `instance`, `part-of`, `version`, `managed-by`, `helm.sh/chart`; not `app.kubernetes.io/component`, which the chart
   does not write); every annotations map of an object's or a pod template's metadata (`commonAnnotations`,
   `podAnnotations`, `service.annotations`, `ingress.annotations`, `serviceAccount.annotations` and an extra object's
   own annotations) rejects `helm.sh/hook*`, `meta.helm.sh/*`, `checksum/config-env` and `checksum/config-files`, and
   `commonAnnotations` also the two Reloader keys the chart computes (`secret.reloader.stakater.com/reload`,
   `configmap.reloader.stakater.com/reload`)
   ([ADR-0061](../adr/0061-reserved-metadata-keys-and-a-required-ingress-class.md)). The labels and annotations of a
   PrometheusRule's rules are alert fields, not metadata, and reject nothing.
9. **Changing `commonLabels` rolls a Deployment's or a StatefulSet's pods** (the pod template changes); the next
   CronJob run and the next Job get them. `commonAnnotations` roll nothing.

The rejected kinds, each failing the render with a remedy and then `set extraObjects.<key>: null`: the built-in
workloads, `Service`, `Endpoints`, `EndpointSlice`, `Secret`, `List`, a kind ending in `List` and any object with a
top-level `items`, a `RoleBinding` keyed like an entry of `rbac.clusterRoles`, and the cluster-scoped built-in kinds
(compared by API group and kind, case-insensitively, any version). Not detected: a cluster-scoped custom kind, a custom
workload kind. On a `job` component every extra object is a hook of the Job's phase, like its support resources.

## Failure behavior

**At render time**, before anything reaches the cluster. Rendering and schema validation are local, so these fail at
`helm template` and at `helm install` / `helm upgrade` alike:

- **A schema error**: an unknown key, a wrong type, a missing required key. The error names the alias. Several schema
  errors come in no fixed order (Helm's schema library ranges over a map), so a pipeline that compares them sorts their
  lines first. A key of another workload type (`strategy` on a CronJob) is ignored, not rejected, except the
  integrations of a Deployment or a StatefulSet (`httpRoute`, `grpcRoute`, `ingress`, `autoscaling`, `keda`,
  `metrics`), which fail when they are enabled on a CronJob or a Job, and the `statefulset` block and a
  `volumeClaimTemplate` entry, which fail on any type but `statefulset`.
- **A guard**: a rule across several keys or names that the schema cannot express, such as a name over the length
  limit, a PodDisruptionBudget that allows no eviction at the replica floor, a route without a source in the
  component's NetworkPolicy, or `rbac` for the namespace's `default` ServiceAccount. Its message starts with
  `chart-base[<alias>]:` and names the keys; the sections above, and the ADRs they link, describe the guards of each
  block.

**`helm lint` is not the gate.** It does not fail on a guard: it prints the message as an INFO line (`funcMap fail` on
Helm 4, `[INFO] Fail:` on Helm 3), exits 0, and renders under the placeholder release name `test-release`, so the name
guards judge a name the deploy never uses. Through an umbrella it also passes a `null` from an `-f` file that deletes a
required key (`api.rbac: null`, an extra object's `kind: null`), which `helm template` rejects. Gate the pipeline on
`helm template` with the deploy's real values, release name and `--namespace`
([ADR-0044](../adr/0044-guards-fail-the-render-helm-lint-reports-them.md)).

**At install or upgrade**, when Helm talks to the cluster (`helm template` and `helm lint` do not catch these):

- A kind whose CRD is not installed (HTTPRoute, ExternalSecret, ServiceMonitor, PodMonitor, PrometheusRule,
  ScaledObject): Helm cannot build the object, so the release fails cleanly. chart-base does not skip such objects
  ([ADR-0012](../adr/0012-no-capabilities-gating.md)).
- Where KEDA's admission webhook runs, a ScaledObject for a Deployment that an HPA already scales: the webhook denies
  it (`the workload '<fullname>' of type 'apps/v1.Deployment' is already managed by the hpa '<fullname>'`) and the
  release fails, unless an earlier upgrade set `autoscaling.kedaHandover: true`
  ([switching to KEDA](../upgrading.md#switching-to-keda)).
- A Role or a RoleBinding that grants a permission the deployer does not hold: the API server rejects it with
  `is attempting to grant RBAC permissions not currently held`, and the release fails; the objects already created
  stay. An upgrade that changes a Role needs every rule of it held again
  ([ADR-0042](../adr/0042-existing-serviceaccount-and-namespaced-rbac.md)).
- On Helm 4, for a release that Helm 4 installed, a switch to `strategy: {type: Recreate}` of a Deployment created
  without `strategy`, or with `{type: RollingUpdate}` only: the API server rejects the `rollingUpdate` it defaulted,
  next to Recreate (`spec.strategy.rollingUpdate: Forbidden`). The
  [upgrade guide](../upgrading.md#switching-a-deployment-to-recreate-on-helm-4) has the ways around it
  ([ADR-0050](../adr/0050-existing-claim-on-a-deployment-and-strategy-rollingupdate-null.md)).

**At rollout**, in the cluster:

- A Deployment that cannot become healthy (crash loop, an image that never pulls, a probe that never passes).
  chart-base sets `progressDeadlineSeconds: 240`, so after 240 seconds the Deployment controller marks the rollout
  failed with `ProgressDeadlineExceeded`, before Helm's default `--timeout` of 5 minutes. Helm 4.3's status watcher
  then stops and reports `status: Failed, message: Progress deadline exceeded`; Helm 3's legacy wait keeps waiting
  until `--timeout`. Neither shows the pod's own reason: find it with `kubectl describe` and the events. A component
  that legitimately needs longer raises `progressDeadlineSeconds` under its alias
  ([ADR-0017](../adr/0017-progress-deadline-240s.md)).
- Helm only waits for a Deployment when you pass `--wait`, `--rollback-on-failure` (Helm 4) or `--atomic` (Helm 3).
  Without one of them, `helm upgrade` returns once the manifests are applied and a stuck rollout never fails the
  release: use one in the pipeline that deploys the umbrella.
- Helm 3's `--wait` counts Ready pods, not available ones, and only `replicas - maxUnavailable` of them: with
  `maxUnavailable` at or above `replicas` it returns before any new pod is Ready (one replica, a 20-second probe: Helm
  3.22.0 returned after 2 to 3 seconds, Helm 4.3.0 after 22 to 23), and with `minReadySeconds` before the pods count as
  available. On Helm 3, follow such an upgrade with `kubectl rollout status`.
- A `pre-deploy` Job that fails: Helm waits for hooks of kind Job and fails the release, so a broken migration stops
  the deploy before the other resources of the release are updated ([ADR-0007](../adr/0007-jobs-as-helm-hooks.md)).
- A pod that cannot be created or started, for a reason the render cannot see: a volume whose ConfigMap, Secret or
  claim does not exist; an existing ServiceAccount (`serviceAccount.name`), a `priorityClassName` or a
  `runtimeClassName` that names nothing, so admission rejects every pod
  ([ADR-0036](../adr/0036-rollout-and-runtime-knobs-are-validated-pass-throughs.md)); an init container or a sidecar
  that cannot start; a `subPath` file of a claim, an `emptyDir` or an ephemeral volume mounted beneath a ConfigMap or
  Secret mount (the kubelet creates that mount point as a directory: source reading). A Deployment's rollout then fails
  at `progressDeadlineSeconds`, a Job hook makes Helm wait until `--timeout` (or `job.activeDeadlineSeconds`), and a
  CronJob's runs hang or never start (not verified for every cause).
- A `ReadWriteOnce` or `ReadWriteOncePod` claim belongs to one component (source reading, unverified): a CronJob or a
  Job that shares a running Deployment's claim waits on another node for the attachment, and with
  `concurrencyPolicy: Forbid` and no `job.activeDeadlineSeconds` every later run is skipped without an error. Set
  `job.activeDeadlineSeconds` to turn the wait into a failed Job.

**Never reported by Helm**: the objects are created and the release succeeds, because only the Prometheus Operator,
the CNI or the authorizer reads them.

- A monitor or a PrometheusRule that Prometheus does not select ([Rules](#rules)), and a `scrapeTimeout` greater than
  `interval`, which the operator rejects ([ADR-0038](../adr/0038-one-metrics-endpoint-servicemonitor-or-podmonitor.md)).
- A rule whose PromQL does not parse, where the operator's admission webhook is not deployed: the operator skips the
  whole PrometheusRule with a Warning event. Where it is (kube-prometheus-stack's default), the PrometheusRule is
  rejected when Helm applies it and the whole umbrella's install or upgrade fails
  ([ADR-0039](../adr/0039-prometheus-rules-travel-with-the-component.md)).
- A NetworkPolicy that the CNI does not enforce, an alias or a namespace that matches nothing, DNS settings that do
  not match the cluster, and the time the CNI takes to program a new policy.
- An RBAC rule with a typo, or a ClusterRole that does not exist: it grants nothing.
  `kubectl auth can-i --list --as=system:serviceaccount:<namespace>:<name> -n <namespace>` shows what a ServiceAccount
  may do. Another workload that runs as the same existing ServiceAccount gets the same permissions.

## Recommendations for umbrella authors

These are practices for the umbrella, not features of chart-base.

1. **Ship at least one real template in the umbrella**, for example `templates/NOTES.txt`. Helm 4 skips subchart
   schema validation in `helm lint` when `templates/` is missing, so a template-less umbrella can pass `helm lint` with
   invalid values; the repository's [`alias-contract.sh`](../../.github/scripts/alias-contract.sh) adds a `NOTES.txt`
   to its throwaway umbrella for that reason.
2. **Give the umbrella its own root `values.schema.json`.** chart-base validates the keys under each
   alias, but an umbrella's own top-level keys are not its business: a mistyped alias key (`apii:` for
   `api:`) is just another unknown key at the root and is silently ignored, and the values under it are never
   applied. A root schema with
   `additionalProperties: false` and the list of aliases catches the typo.
3. **Render once with every component enabled.** Helm removes a disabled component before it validates the values
   (source reading of Helm 3.22.0 and 4.3.0), so `helm template` accepts an invalid key under an alias whose `enabled`
   is `false`. Keep a values file (or a CI job) that turns every component on, and run `helm template` (with the
   release name and `--namespace` of a real deploy) and `helm lint --strict` with it, so a problem in a component that
   is off in some environments is still found ([why `helm template`](#failure-behavior)).

## Upgrading chart-base

Read [`CHANGELOG.md`](../../CHANGELOG.md) for every version between the current one and the target,
and the [upgrade guide](../upgrading.md) for what to change in your values.

- From 1.0.0, only a major (`feat!:` or `fix!:`) removes or renames a values key, an object name or a selector label
  ([ADR-0058](../adr/0058-the-1-0-contract-and-how-it-stays-frozen.md)). Before 1.0 a breaking change bumped the minor.
- Bump the `version:` in **every** dependency entry of the umbrella at the same time (one version per
  umbrella), then run `helm dependency update` and commit the updated `Chart.lock`.
- Bumping chart-base never restarts pods by itself: `helm.sh/chart` is not a pod label and the config checksums hash
  only the ConfigMaps' data ([ADR-0010](../adr/0010-chart-version-never-restarts-pods.md)). A breaking release that
  changes the pod template on purpose restarts them once and says so in the upgrade guide: 0.3.0
  ([ADR-0035](../adr/0035-service-links-off-by-default.md)) and 0.12.0
  ([ADR-0063](../adr/0063-the-chart-does-not-write-app-kubernetes-io-component.md)).

## Verifying what you deploy

Every published version has a provenance attestation and, from the signing step on, a cosign signature
([ADR-0022](../adr/0022-provenance-with-actions-attest.md),
[ADR-0034](../adr/0034-keyless-cosign-signatures.md)). Versions published before signing existed are signed by a manual
sign-only run (see the [re-publish runbook](../runbooks/republish-a-tag.md)), so check that a version is signed
before you rely on it. The [README](../../README.md#versioning-and-releases) has the commands, with the exact identity
and issuer: `gh attestation verify` proves which workflow built the digest, and `cosign verify ... | jq -e ...` proves
that the `release.yaml` workflow on `main` signed it (plain `cosign verify` also accepts the attestation, hence the
`jq` filter on the signature type).

Flux verifies these signatures from 2.8 on, with `spec.verify.provider: cosign` on the `HelmChart`
([Flux documentation](https://fluxcd.io/flux/components/source/helmcharts/#verification)): cosign v3 bundle support
arrived in source-controller 1.8 ([PR #1961](https://github.com/fluxcd/source-controller/pull/1961)). Flux 2.7 and
older read only legacy `.sig` signatures, which chart-base does not publish
([issue #1923](https://github.com/fluxcd/source-controller/issues/1923)). Like plain `cosign verify`, Flux accepts
either bundle, the provenance or the signature: it proves that `release.yaml@main` vouched for the digest, not that the
cosign signature in particular exists; to require the signature, use the README's `cosign verify ... | jq` command. The
example below uses the field names of the Flux documentation and was not tested on a cluster here:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmChart
metadata:
  name: chart-base
spec:
  interval: 5m0s
  chart: chart-base
  version: <chart-base version>
  sourceRef:
    kind: HelmRepository   # a HelmRepository with type: oci and url: oci://ghcr.io/jellalshadows/charts
    name: chart-base
  verify:
    provider: cosign
    matchOIDCIdentity:
      - issuer: ^https://token\.actions\.githubusercontent\.com$
        subject: ^https://github\.com/jellalshadows/chart-base/\.github/workflows/release\.yaml@refs/heads/main$
```

A `HelmRelease` that uses a `chartRef` to this `HelmChart`, or a chart spec of its own, needs the same verification;
this guide does not cover those variants.
