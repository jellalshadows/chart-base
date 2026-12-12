# Roadmap

chart-base 1.x is released and its contract is frozen ([ADR-0058](adr/0058-the-1-0-contract-and-how-it-stays-frozen.md)).
This page holds what guides new work, what is still open, what waits for a major and what stays out. Release history
is in the [CHANGELOG](../CHANGELOG.md); the road from 1.0 to 1.6.1 is told in the [case study](case-study-1.x.md).

## Principles

- **Integrations are off by default.** Anything that needs another system (Prometheus Operator, KEDA, NetworkPolicy, Gateway API, External Secrets Operator, ...) is activated only with an explicit `enabled: true`.
- **Posture is on by default.** Pod Security `restricted`, PodDisruptionBudget, topology spread, preStop, `progressDeadlineSeconds` and mandatory resource requests. Lowering the posture is explicit, key by key.
- **The contract is curated.** Every new key comes with a schema using `additionalProperties: false`, `required` wherever a `null` would silently change a default, and `fail` guards for cross-key rules. A new key is additive and optional ([ADR-0064](adr/0064-from-1-0-0-a-new-key-is-optional.md)); changing a default, renaming a key, or rejecting or changing a value an earlier release accepted is breaking, and waits for a major.
- **One workload per alias.** No feature introduces several workloads or several Services per alias, because that would break alias-safety.
- **Every feature ships complete.** helm-unittest tests written test-first (negative cases included), a scenario in `ci/` or an extension of one, a check in `e2e.sh` whenever the e2e installs an operator or CRD, rows in the values table, an ADR in `docs/adr/`, and the affected guides updated.
- **Every new CI dependency is pinned and maintained.** Each operator or CRD installed in CI is pinned by version and kept current by Renovate, and the rejected list in [Out of scope](#out-of-scope) is respected.

## Open decisions

Each is additive, so it can ship in a 1.x minor when a real umbrella asks for it.

- **Init containers and sidecars** ([ADR-0051](adr/0051-init-containers-and-sidecars-are-two-maps-in-one-start-order.md)): a per-entry `automountToken: false` (today every entry gets the token when the pod does), `lifecycle` on an entry, a sidecar port exposed in the Service.
- **External Secrets** ([ADR-0053](adr/0053-externalsecret-datafrom-template-files-and-an-envfrom-switch.md), [ADR-0054](adr/0054-env-externalsecretkeyref-references-the-components-own-secret.md)): `dataFrom` `find`, `sourceRef` and `metadataPolicy`; `template.templateFrom`, a Secret `type` and custom delimiters; `refreshPolicy`, `deletionPolicy`, `immutable`, `creationPolicy`; a second mount of the Secret in the main container; `optional` on `externalSecretKeyRef`. Decoded content behind `envFrom` and a `template.data` value without a template action fail today, so they can be accepted later without a breaking change, but not the reverse.
- **Autoscaling** ([ADR-0055](adr/0055-hpa-behavior-and-metrics-are-validated-pass-throughs.md), [ADR-0056](adr/0056-keda-scaledobject-a-curated-block-with-a-triggers-map.md)): `tolerance` once the Kubernetes floor reaches 1.35; a chart-rendered TriggerAuthentication and a ScaledJob; a check of the variables a `...FromEnv` parameter names.

## Waits for a major

From 1.0.0 a change that rejects a value that renders today, or renders it differently, is a major
([ADR-0058](adr/0058-the-1-0-contract-and-how-it-stays-frozen.md)). These wait for one:

- **Reject `strategy` and `progressDeadlineSeconds` on a non-Deployment type.** A `statefulset`, a `cronjob` and a `job` ignore them, and their schema descriptions say so; a guard would fail values that render on 1.6.0 ([ADR-0071](adr/0071-a-statefulset-workload-type-with-a-claim-per-pod.md)).
- **Pruning a pass-through object** (`securityContext`, `podSecurityContext`, `affinity`, whose `null` keys render today), the first breaking part of the chart-wide `null` rule ([ADR-0070](adr/0070-a-null-means-absent-chart-wide.md)).
- **A `null` inside a list** (an overlay replaces a list whole), its second breaking part.

## Out of scope

- **DaemonSet.** It conflicts with Pod Security `restricted`.
- **SealedSecrets, plain Secrets and SecretProviderClass.** They would add a second path for secrets next to External Secrets Operator.
- **cert-manager Certificate.** TLS is terminated at the Gateway.
- **ClusterRole and ClusterRoleBinding.** Cluster-scoped RBAC breaks multi-tenancy.
- **A chart-created PersistentVolumeClaim for Deployments.** It causes Multi-Attach errors; use an `ephemeral` volume, or a `statefulset` with a `volumeClaimTemplate` entry ([ADR-0071](adr/0071-a-statefulset-workload-type-with-a-claim-per-pod.md)).
- **Several workloads, or non-native containers, per alias.** It breaks the one-workload-per-alias model.
- **Helm tests.** The e2e already validates the chart and Argo CD does not run them.
- **`nameOverride` and `fullnameOverride`** ([ADR-0009](adr/0009-no-name-overrides.md)), **gating on `.Capabilities`** ([ADR-0012](adr/0012-no-capabilities-gating.md)) and **resource presets** ([ADR-0014](adr/0014-resource-requests-required.md)).
- **`diagnosticMode`.** `kubectl debug` already covers diagnosis.

Only with real demand: VPA, Argo Rollouts, KEDA ScaledJob, TLS/TCP/UDP Routes and ListenerSet. Until then,
`extraObjects` renders what the chart does not offer.

## Known gaps

- The kind e2e runs on Helm 4.3 only. Helm 3.22 is covered by CI's lint job (render, kubeconform, alias contract), and was installed on clusters once, in the 1.0.0 validation.
- Whether `commonLabels` reaches the objects other controllers derive from the chart's (KEDA's `keda-hpa-*` HPA, ReplicaSets) is not checked.
- The link check runs offline: links outside the repository are not checked.

## 1.0.0 criteria

All four were met on 2026-11-17, when 1.0.0 was released.

1. Every feature release (0.2.0 to 0.11.0) and the cosign signing step published, each with its e2e green on Kubernetes 1.33 and 1.37.
2. The chart validated by the first real domain umbrella, deployed with helmfile ([domain-boutique](https://github.com/jellalshadows/domain-boutique)), and its findings answered in 0.12.0.
3. The contract frozen: [ADR-0058](adr/0058-the-1-0-contract-and-how-it-stays-frozen.md), `tests/contract_test.yaml`, and CI failing on a removed or renamed values key.
4. A dated comparison matrix in the README ([How it compares](../README.md#how-it-compares)).

1.0.0 itself changed no contract; it was cut after scenarios C1-C10 against the published 0.12.0 found no defect of the
chart ([case study](case-study-1.x.md)).
