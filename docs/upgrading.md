# Upgrade guide

Every 1.x release so far is backward-compatible: a values file that renders with 1.0.0 renders the same manifests with
every later 1.x, but for the version in the `helm.sh/chart` label
([ADR-0058](adr/0058-the-1-0-contract-and-how-it-stays-frozen.md),
[ADR-0064](adr/0064-from-1-0-0-a-new-key-is-optional.md)). A breaking release carries `!` in its pull request title
(`feat!:` or `fix!:`) and, from 1.0.0, bumps the major version; there has been none since 1.0.0. Before 1.0 a breaking
release bumped the minor: 0.2.0, 0.3.0, 0.6.0, 0.7.0 and 0.12.0.

This page holds what an upgrade can ask of you: the [path from 0.x to 1.x](#from-0x-to-1x), and procedures for a
running release that apply whatever its version. The [changelog](../CHANGELOG.md) lists every release, and
[Upgrading chart-base](guides/consuming.md#upgrading-chart-base) covers the versioning rules and how to bump an umbrella.

## Every upgrade: a direct install must not use `--reuse-values`

`helm upgrade --reuse-values` renders the new chart with the previous release's values, the old chart's defaults
included, instead of the new chart's defaults. A release that installs chart-base directly (not through an umbrella)
then misses every key the new version requires, and the upgrade fails validation before anything reaches the cluster.
Use `--reset-then-reuse-values`, which starts from the new chart's defaults and applies your previous values on top, or
pass your values files again. Umbrellas are not affected.

Five 0.x releases added required keys; an upgrade to one of them with `--reuse-values` fails with an error that
contains:

| Upgrade to | Error |
|---|---|
| 0.3.0 | `missing property 'enableServiceLinks'` and `'/cronjob': missing property 'suspend'` |
| 0.4.0 | `missing properties 'metrics', 'prometheusRule'` |
| 0.5.0 | `missing property 'networkPolicy'` |
| 0.6.0 | `missing property 'rbac'` |
| 0.9.0 | `at '/externalSecret': missing properties 'envFrom', 'template'`, whether or not the release uses `externalSecret` |

An upgrade that skips releases fails with the lines of every release it crosses: from 0.4.x straight to 0.9.0,
`missing properties 'rbac', 'networkPolicy'` and the `externalSecret` line. 0.10.0, 0.11.0 and 0.12.0 add no required
key outside the new `keda` block, so from 0.9.x or later a `--reuse-values` upgrade renders, unless an upgrade from
0.9.x also turns KEDA on (`at '/keda': missing properties 'minReplicaCount', 'maxReplicaCount'`: write both keys). All
measured on Helm 4.3.0 and 3.22.0, by real upgrades and by rendering each release's `values.yaml` as the defaults.

From 1.0.0 a new key is optional, never required, so a `--reuse-values` upgrade within 1.x renders; CI checks that shape
on every pull request ([the alias contract](guides/testing.md#the-alias-contract)). Up to 1.4.x it still failed when
your values set a key added after 1.0.0 to `null`; 1.5.0 fixed that ([ADR-0070](adr/0070-a-null-means-absent-chart-wide.md)).
The flag still never reads the new chart's defaults, so `--reset-then-reuse-values` remains the safe choice.

## From 0.x to 1.x

1.0.0 changed no values, template or object: it made the contract of 0.12.0 binding, so 0.12.0 is the last release that
can ask for a change. One upgrade can cross several releases: before 1.0.0 was cut, each of the 12 published 0.x
releases was upgraded straight to 0.12.0 on kind ([case study](case-study-1.x.md)).

Before the upgrade, render every environment with the target version, exactly the `-f` and `--set` values its deploy
uses, and every component enabled: `helm template` runs the schema and the guards, and each value the new version
rejects fails there, naming its key. `helm lint` is not enough, because it reports a guard as an INFO line
([ADR-0044](adr/0044-guards-fail-the-render-helm-lint-reports-them.md);
[recommendations for umbrella authors](guides/consuming.md#recommendations-for-umbrella-authors)). Then start at the
first heading below whose target is newer than your version, and work through every step to the end. A step that does
not match your values needs nothing.

### 0.1.x → 0.2.0

1. **`externalSecret.reloadOnChange` moved to the component's `reloadOnChange`**
   ([ADR-0033](adr/0033-component-level-reload-on-change.md)). If you set it, move it:
   `<alias>.externalSecret.reloadOnChange: false` becomes `<alias>.reloadOnChange: false`. The old key fails with
   `additional properties 'reloadOnChange' not allowed`; the default is still `true`.

### 0.2.x → 0.3.0

2. **Service links are off** ([ADR-0035](adr/0035-service-links-off-by-default.md)). Every pod template gets
   `enableServiceLinks: false`: Deployments roll once, and CronJob and Job pods get it at their next run.
   `KUBERNETES_SERVICE_HOST` and `KUBERNETES_SERVICE_PORT` are still injected. A component that reads another Service's
   link variables (`VENDING_SALES_SERVICE_HOST`) uses its DNS name instead (`vending-sales`), or sets
   `<alias>.enableServiceLinks: true`.
3. **A CronJob suspended by hand: set `<alias>.cronjob.suspend: true` first.** 0.3.0 renders `suspend: false` on every
   CronJob. A client-side upgrade (Helm 3, or Helm 4 on a release installed client-side) writes it over a suspension
   made with `kubectl patch`; Helm 4's server-side apply can fail with a field-manager conflict instead, which
   `--force-conflicts` overrides. A resumed CronJob without `startingDeadlineSeconds` has its missed runs scheduled at once.

### 0.4.0 → 0.4.1

4. **0.4.1 quotes every string it renders from values**, so Kubernetes receives it as written. Values that 0.4.0
   trimmed or dropped now fail `helm upgrade`: an Ingress path `null`, `~`, `Null` or `NULL` (with
   `pathType: ImplementationSpecific`; set `""` or remove it) or with a leading space, and an `ingress.className` or
   `externalSecret.secretStoreRef.name` with surrounding whitespace or a ` #` comment (remove them). Objects change
   where 0.4.0 cut or renamed: an Ingress path that contains ` #` or ends with a space is sent whole, which can change
   the routing of an existing Ingress; a `config` or `configFiles.files` key that YAML 1.1 reads as a boolean or a
   number (`ON`, `010`) keeps its name, so the ConfigMap changes once and a Deployment rolls.

### 0.5.x → 0.6.0

5. **`serviceAccount.annotations` with `serviceAccount.create: false` fail the render**
   ([ADR-0042](adr/0042-existing-serviceaccount-and-namespaced-rbac.md)). 0.5.0 ignored them: the pods ran as the
   namespace's `default` ServiceAccount, which never carried them. Remove them, and the same objects render; an override
   file clears inherited annotations with `serviceAccount.annotations: null` (`{}` does not: Helm merges maps). If the
   pods need them (a cloud identity), set `create: true` instead: the pods move to the chart's `<fullname>` and roll once.

### 0.6.x → 0.7.0

Three changes alter a working object without a render error:

6. **A map-form config file loses every key whose value is `null` or empty (`key:`)**, from any values layer, outside
   lists ([ADR-0045](adr/0045-null-in-configfiles-and-resources-is-absent.md)). The ConfigMap changes once. It matters
   where an empty value means something: an OpenTelemetry Collector section enabled by a bare `grpc:` fails its
   validation, and a Spring property blanked with a bare key silently falls back to the jar's value. Search the
   0.6.0 render of each environment for `null` in its `<fullname>-files` ConfigMaps, then write `key: {}` for a section
   with its defaults, `key: ""` for an empty value, or the string form of the file for a literal `null`.
7. **A `null` entry of `resources.limits`, or of `resources.requests` other than `cpu` and `memory`, renders
   nothing** (ADR-0045). 0.6.0 rendered it, and the API server stored `"0"`, a zero limit. What an upgrade does to such
   a stored zero was not measured: check the component's limits afterwards.
8. **`configFiles.mountPath` is sent as written**
   ([ADR-0046](adr/0046-configfiles-mountpath-compared-normalized-rendered-as-written.md)): a trailing space or a ` #`
   comment, which 0.6.0 cut, now names another directory. Remove them.

Other values now fail the render, naming the key. Two need care once fixed:

9. **A main-container probe on a port name that `ports` does not declare**
   ([ADR-0047](adr/0047-when-enabled-keys-required-externalsecret-source-probe-port-names.md)). The kubelet never runs
   such a probe, so a release can run today with one and now fails to upgrade. Once fixed, a liveness probe runs for the
   first time: check its path and thresholds before the rollout.
10. **A misspelt key or a `null` in an entry of `httpRoute.parentRefs` or `httpRoute.matches`**
    ([ADR-0048](adr/0048-httproute-parentrefs-and-matches-are-closed.md)). On Helm 3.22, and on Helm 4.3 for a release
    that Helm 3 installed, the API server dropped such a field and the route was wider (`pathh: /api` matched every
    request): the fixed route matches less.

The others: an enabled `externalSecret` without a source; a `null` `cronjob.schedule`,
`externalSecret.secretStoreRef.kind` or `.name`, `httpRoute.parentRefs` or `ingress.hosts` while its block is enabled
(write the value); a `configFiles.mountPath` that is `/tmp`, `/` or the ServiceAccount token directory once normalized.

### 0.9.x → 0.10.0

Nothing to change. 0.10.0 adds KEDA ([ADR-0056](adr/0056-keda-scaledobject-a-curated-block-with-a-triggers-map.md)):
moving a running component from the chart's HPA to KEDA fails in one upgrade at KEDA's webhook, and back at zero
replicas stays at zero. Follow [Switching to KEDA](#switching-to-keda) and [Switching back to the HPA](#switching-back-to-the-hpa).

### 0.11.x → 0.12.0

0.12.0 is the 1.0 contract in one breaking release ([ADR-0058](adr/0058-the-1-0-contract-and-how-it-stays-frozen.md)):
values that rendered with 0.11.0 can fail, and each failure names the key. Nothing is recreated: the selector labels,
the object names and every values key are unchanged.

11. **Every Deployment rolls once: the chart no longer writes `app.kubernetes.io/component`**
    ([ADR-0063](adr/0063-the-chart-does-not-write-app-kubernetes-io-component.md)), which held the workload type and was
    never a selector label. Check dashboards, alerts, log queries and policies that select on it (the workload's `kind`
    says the same); set it with Kubernetes' meaning through `commonLabels` or `podLabels` if you need it.
12. **Probes are closed**, on the main container as on the sidecars
    ([ADR-0059](adr/0059-one-probe-contract-for-every-container.md)). The error starts with
    `at '/probes/<kind>': 'allOf' failed`, and the next line names the field:

    | Values that rendered with 0.11.0 | 0.12.0 fails with | Remedy |
    |---|---|---|
    | A gRPC port given by name: `grpc: {port: grpc}` | `at '/probes/readiness/grpc/port': got string, want integer` | The port number; the API server rejected the name at install |
    | `httpGet.host` or `tcpSocket.host` | `at '/probes/liveness/httpGet': additional properties 'host' not allowed` | Remove it; Pod Security `baseline` rejects it from policy version 1.34 |
    | A misspelt field: `initialDelaySecond` | `at '/probes/liveness': additional properties 'initialDelaySecond' not allowed` | The right name; the API server dropped the field, and the probe ran without it |
    | Liveness or startup `successThreshold` above 1 | `at '/probes/liveness/successThreshold': maximum: got 2, want 1` | 1, or remove it; the API server rejected it at install |
    | Readiness `terminationGracePeriodSeconds` | `at '/probes/readiness/terminationGracePeriodSeconds': got number, want null` | Remove it; the API server rejected it at install |

13. **The main container gets the checks the sidecars already had**
    ([ADR-0060](adr/0060-the-main-container-takes-the-entries-checks-and-one-token-directory-rule.md)), on values that
    rendered with 0.11.0 and never worked: a `lifecycle` hook on a port name that `ports` does not declare (the hook
    never ran); a `subPath` of a `configMap` or `secret` volume with `items` that names none of their paths (the kubelet
    mounted an empty directory); UID 0 with `runAsNonRoot: true`, on the container or inherited from
    `podSecurityContext` (the kubelet never started it: give the main container a non-zero `securityContext.runAsUser`);
    and `configFiles.mountPath` at the ServiceAccount token directory, now with the token off too.
14. **A PodDisruptionBudget must allow one eviction at the replica floor**
    ([ADR-0062](adr/0062-a-pdb-never-blocks-a-drain-at-the-replica-floor.md)): `replicas: 2` with `pdb.minAvailable: 2`
    fails, for example. The message names the floor and the remedies; the rule is in
    [Autoscaling: the HPA and KEDA](guides/consuming.md#autoscaling-the-hpa-and-keda).
15. **Reserved keys in `podLabels`, `podAnnotations`, `ingress.annotations` and `serviceAccount.annotations`**
    ([ADR-0061](adr/0061-reserved-metadata-keys-and-a-required-ingress-class.md)): in `podLabels`, the chart's label
    keys (`app.kubernetes.io/name`, `instance`, `part-of`, `version`, `managed-by`) and `helm.sh/chart`; in the
    annotation maps, `helm.sh/hook*`, `meta.helm.sh/*`, `checksum/config-env` and `checksum/config-files`. Remove the
    key; for the version label of an image pinned by digest alone, set a version-shaped `image.tag` next to the digest.
    Up to 1.3.0 the error names another key's path (`at '/prometheusRule': invalid propertyName '...'`); from 1.3.1 it
    names the key's own ([ADR-0068](adr/0068-schema-checks-on-map-keys-report-the-right-path.md)).
16. **`ingress.className` is required while the Ingress is enabled** (ADR-0061), where 0.11.0 could render an Ingress
    without a class for the cluster's default IngressClass to take. A `null` class now fails in every values layer
    (`at '/ingress': missing property 'className'`, or `minLength: got 0, want 1` where Helm drops the `null` and the
    default `""` applies): name the class. With the Ingress disabled, a `null` class still renders.

From 0.12.0 to the latest 1.x nothing more changes in your values.

## Keeping the chart's ServiceAccount under its name

Moving a component to an existing ServiceAccount under another name (`serviceAccount.name`) rolls its pods, and Helm
deletes the chart's ServiceAccount once the new objects are applied: with `automountToken: true`, pods of the old
revision that still run lose API access about 10 seconds later.

To keep the chart's own ServiceAccount, `<fullname>`, and hand it over to its owner (for example because a cloud
identity's trust policy names it), deploy a `deployment`, `statefulset` or `cronjob` component twice:

1. With `create: true`, add `helm.sh/resource-policy: keep` to `serviceAccount.annotations`, and deploy.
2. Set `create: false` and `name: <fullname>`, remove the annotations from the values (`null` in an override file),
   and deploy. Helm keeps the ServiceAccount, and the annotation stays on it: from now on its owner manages it.

In one deploy instead, Helm deletes the ServiceAccount while the pods do not roll (their template names the same
ServiceAccount): the running pods' token is rejected once the API server's token cache expires, and every new pod is
rejected because the ServiceAccount does not exist.

A `job` component's ServiceAccount is a hook of the Job's phase (`before-hook-creation,hook-succeeded`), which Helm
deletes whatever `helm.sh/resource-policy` says (measured with Helm 4.3.0 and 3.22.0), so there is nothing to hand
over. After a successful deploy, check that it is gone (`kubectl get serviceaccount <fullname> -n <namespace>
--ignore-not-found` prints nothing), have its owner create `<fullname>`, then deploy with `create: false` and
`name: <fullname>`, the annotations removed. Do not create it while the chart still renders the hook (`create: true`): the next deploy's
`before-hook-creation` deletes it by name (a source reading of Helm's `pkg/action/hooks.go`).

## Switching to KEDA

A workload has one autoscaler: `autoscaling.enabled` and `keda.enabled` together fail the render. Where KEDA's
admission webhook runs (the KEDA chart's default), a release with the chart's HPA cannot switch in one upgrade: Helm
creates the ScaledObject before it deletes the HPA, and the webhook denies it (Helm 4.3 adds
`server-side apply failed for object ...` after `failed to create resource:`):

```text
Error: UPGRADE FAILED: failed to create resource: admission webhook "vscaledobject.kb.io" denied the request: the workload '<fullname>' of type 'apps/v1.Deployment' is already managed by the hpa '<fullname>'
```

The release is then `failed`, and a retry fails the same way (measured on kube-apiserver 1.33.0 and 1.37.0 with KEDA
2.21.0's webhook, Helm 4.3.0 and 3.22.0). Three paths work, in this order of preference:

1. **Mark the HPA, then switch (from 1.1.0).** First an upgrade with `autoscaling.kedaHandover: true`, which puts
   `validations.keda.sh/hpa-ownership: "false"` on the chart's HPA and changes nothing else
   ([ADR-0065](adr/0065-an-opt-in-handover-from-the-chart-s-hpa-to-keda.md)); then the upgrade with
   `keda.enabled: true` and `autoscaling.enabled: false` in the same values layer. KEDA's webhook skips an HPA with that
   annotation (KEDA v2.21.0 source), and Helm then deletes the HPA (the kind e2e asserts the switch). The chart renders
   no `replicas` while either autoscaler is on, so an HPA scales the workload throughout. The key is read only while
   `autoscaling.enabled` is `true`, so it can stay; do not make it a default, since KEDA's webhook ignores a marked HPA.
2. **Delete the HPA, then upgrade:** `kubectl delete hpa <fullname>`, then the upgrade with `keda.enabled: true` and
   `autoscaling.enabled: false` in the same values layer. The replica count is kept (measured, both Helm versions);
   between the two commands nothing scales the workload.
3. **Two upgrades without the mark**, for a pipeline that cannot run `kubectl` on a chart before 1.1.0: first
   `autoscaling.enabled: false` with `replicas` set to the current count (otherwise it drops to the default, 1), then
   `keda.enabled: true`, which removes `replicas` again: the count drops to 1 (measured) until KEDA's HPA raises it to
   `minReplicaCount` (source reading). On Helm 4 the first upgrade fails with an apply conflict on `.spec.replicas` if the count was
   changed through the scale subresource while `replicas` was still rendered: restate the current count
   (`--force-conflicts` applies the rendered count, not the live one; measured with Helm 4.3.0).

Two settings do not carry over. Restate the minimum in `keda`: `keda.minReplicaCount` defaults to 1,
`autoscaling.minReplicas` to 2, and with one pod the PodDisruptionBudget's default of one unavailable pod lets a node
drain evict it. With sidecars, the HPA's built-in targets measure the main container
([ADR-0052](adr/0052-hpa-targets-measure-the-main-container-with-sidecars.md)), while a KEDA `cpu` or `memory` trigger
measures the whole pod unless `metadata.containerName` names the alias.

## Switching back to the HPA

KEDA to the chart's HPA (`keda.enabled: false`, `autoscaling.enabled: true`) works in one upgrade while the workload
has at least one replica: the count is kept, and the ScaledObject is deleted (measured). At zero replicas the upgrade
succeeds and the component stays at zero: the HPA controller never scales up from 0 while `minReplicas` is 1 or more
(`ScalingActive` False, reason `ScalingDisabled`: Kubernetes source at v1.33.12 and v1.37.0, asserted by the kind
e2e), the chart renders no `replicas` while `autoscaling.enabled`, and KEDA does not restore the count. Two ways out:

- raise the count first, with an upgrade that sets `keda.minReplicaCount: 1` or more and, where they are set,
  `keda.cooldownPeriod: null` and `keda.initialCooldownPeriod: null` (the render fails with them next to a minimum of
  1 or more); KEDA raises the count at its next poll (KEDA 2.21.0 source); switch once the workload has a pod;
- or switch first and, once the ScaledObject is gone, run `kubectl scale deployment <fullname> --replicas=<n>`: nothing
  scales it back to zero, and the HPA scales from there (source reading).

A `kubectl scale` while KEDA still holds the component at zero is undone at KEDA's next poll. Switching KEDA off to
fixed replicas (`autoscaling.enabled: false`) is not affected: the chart renders `replicas` again.

## Switching a Deployment to `Recreate` on Helm 4

On Helm 4, for a release that Helm 4 installed, a Deployment that exists without `strategy`, or with
`{type: RollingUpdate}` only, cannot switch to `{type: Recreate}` in one upgrade: Helm 4 applies server-side, the
`rollingUpdate` that the API server defaulted stays, and the API rejects it:

```text
spec.strategy.rollingUpdate: Forbidden: may not be specified when strategy `type` is 'Recreate'
```

Measured on kube-apiserver 1.33.0 and 1.37.0 with Helm 4.3.0. Helm 3.22.0 switches in place, and so does a release that
Helm 3 installed, which `--server-side auto` keeps on client-side apply (source reading). Three routes, each measured
([ADR-0050](adr/0050-existing-claim-on-a-deployment-and-strategy-rollingupdate-null.md)): stay on
`{type: RollingUpdate, rollingUpdate: {maxSurge: 0, maxUnavailable: 1}}`, which adds no pod either; switch to Recreate
in a later upgrade, once Helm owns both `rollingUpdate` keys; or run that one upgrade with `--server-side=false`. It
matters first for a Deployment that gains an existing `ReadWriteOnce` claim, which needs a strategy that adds no pod.
Over values that set `rollingUpdate`, an override file switches with `strategy: {type: Recreate, rollingUpdate: null}`.

## What cannot change once the StatefulSet exists

The API server refuses an update of a StatefulSet's `serviceName`, `podManagementPolicy` and claim templates, so the
upgrade fails at the StatefulSet. With chart-base that is a change of:

- `statefulset.podManagementPolicy`, or `service.enabled` (it decides `serviceName`);
- a `volumeClaimTemplate` entry added, removed or renamed, or its `size`, `accessMode` or `storageClassName`.

`commonLabels` is not among them: a claim template carries the two selector labels only, which never change. To apply
such a change, delete the StatefulSet without its pods, then upgrade; the new StatefulSet adopts the running pods and
the existing claims (the selector labels are the same), and rolls the pods when their template changed:

```sh
kubectl delete statefulset <fullname> --cascade=orphan
helm upgrade ...
```

A new claim template applies to new claims only: an existing claim keeps its size, which a resize of the claim itself
changes (when its StorageClass allows expansion).

## Switching an existing component from `deployment` to `statefulset`

The upgrade deletes the Deployment and creates the StatefulSet: the pods are replaced, under new names. A component
with a Service cannot switch in one upgrade: the Service becomes headless, and the API server refuses to change a
Service's cluster IP once set (`spec.clusterIPs[0]: may not change once set`). Delete the Service first
(`kubectl delete service <fullname>`), then upgrade: the component has no Service between the two commands.
