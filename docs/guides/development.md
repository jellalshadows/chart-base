# Development guide

This guide is for contributors: what to install, how the repository is laid out, the test-first loop,
how to change the values contract, the pitfalls that have already cost time, and how to commit and open a
pull request. The layers of tests are described in the [testing guide](testing.md).

Contents:

- [Tools and versions](#tools-and-versions)
- [Repository layout](#repository-layout)
- [The TDD loop](#the-tdd-loop)
- [Changing the values contract](#changing-the-values-contract)
- [Pitfalls](#pitfalls)
- [Commits and pull requests](#commits-and-pull-requests)

## Tools and versions

The versions CI uses are declared as `*_VERSION` variables at the top of
[`.github/workflows/ci.yaml`](../../.github/workflows/ci.yaml), which is the source of truth (Renovate
keeps them current, see [ADR-0024](../adr/0024-renovate.md)). At the time of writing:

| Tool | Version | Used for |
|---|---|---|
| Helm | 4.3.0 (CI also runs 3.22.0 in the `lint` job) | Rendering, linting, packaging ([ADR-0019](../adr/0019-helm-4-first-helm-3-tested.md)) |
| helm-unittest plugin | 1.1.2 | Unit tests and snapshots |
| helm-docs | 1.14.2 | Generating `README.md` |
| kubeconform | 0.8.0 | Validating rendered manifests |
| lychee | 0.24.2 | Checking Markdown links |
| actionlint | 1.7.12 | Linting workflows |
| yq (mikefarah, v4) | any v4 | Required by `alias-contract.sh`, `readme-recipes.sh`, `release-signing.sh`, `e2e.sh` and `umbrella-lifecycle.sh` |
| cosign | 3.1.3 (`COSIGN_VERSION` in `release.yaml`) | Required by `release-signing.sh` |
| jq | any 1.x | Required by `contract-keys.sh` and `release-signing.sh` |

**No Docker is needed locally.** Every layer but the end-to-end tests runs with plain binaries; the e2e needs Docker
(it runs kind), and it runs in CI ([testing guide](testing.md#end-to-end-on-kind)).

Tool setup, without touching your global Helm configuration:

```bash
# Put the standalone binaries (helm-docs, kubeconform, lychee, actionlint, yq, cosign, jq) in a directory on PATH.
mkdir -p "$HOME/.local/bin"
export PATH="$HOME/.local/bin:$PATH"

# Keep the Helm plugin in its own directory instead of Helm's default plugin directory.
export HELM_PLUGINS=<dir>          # any directory you own, for example one under $HOME
mkdir -p "$HELM_PLUGINS"
helm plugin install https://github.com/helm-unittest/helm-unittest.git --version v1.1.2 --verify=false
```

Export `HELM_PLUGINS` in every shell where you run the tests, so this project's plugin does not mix with yours.
`--verify=false` is what CI does on Helm 4, where a plugin from a Git source cannot be verified (the plugin's install
hook checks the binary it downloads against the release checksums); Helm 3 does not know the flag: drop it there.
Download the standalone tools at the versions of the table, and check their checksums as `ci.yaml` does.

## Repository layout

The top level of the repository, and why each entry is there:

| Path | What it is |
|---|---|
| `Chart.yaml` | The chart's metadata. The repository **is** the chart ([ADR-0002](../adr/0002-repository-is-the-chart.md)). `version` and the version in the README quick start are edited by release-please, not by hand. |
| `values.yaml` | The defaults and the public contract. Its `# --` comments become the values table of the README. |
| `values.schema.json` | The strict draft-07 schema, written by hand ([ADR-0011](../adr/0011-strict-draft-07-schema.md)). |
| `templates/` | The Kubernetes objects and helpers, described below. |
| `tests/` | The helm-unittest suites (`*_test.yaml`), the shared values files in `tests/values/`, the snapshots in `tests/__snapshot__/` and the key list of the 1.0 contract in `tests/contract/`. |
| `ci/` | One values file per scenario (`ci/<name>-values.yaml`), used by lint, kubeconform, snapshots and the e2e ([testing guide](testing.md#lint-on-helm-3-and-4)). |
| `README.md.gotmpl`, `README.md` | The README template (prose) and the **generated** README. Edit the template and `values.yaml`, never `README.md` ([ADR-0025](../adr/0025-generated-english-readme.md)). |
| `CHANGELOG.md` | Written by release-please. Do not edit it. |
| `docs/` | This documentation: ADRs, roadmap, guides and runbooks. Not part of the package, and never triggers a release ([ADR-0000](../adr/0000-record-architecture-decisions.md)). |
| `.github/workflows/` | `ci.yaml`, the checks that run on every pull request, and `release.yaml`, release and publishing ([ADR-0020](../adr/0020-release-please-and-publish-in-one-workflow.md)). |
| `.github/scripts/` | The scripts `ci.yaml` calls, each described with its layer in the [testing guide](testing.md#overview). |
| `.github/renovate.json` | Renovate configuration ([ADR-0024](../adr/0024-renovate.md)). |
| `release-please-config.json`, `.release-please-manifest.json` | release-please configuration and current version. |
| `.helmignore` | What `helm package` leaves out of the published archive: tests, CI files, `docs/`, the README template and the release tooling. |
| `.gitattributes` | `* text=auto eol=lf`: LF line endings everywhere (see [Pitfalls](#pitfalls)). |

### `templates/`

The object templates are one file per kind, named after it (`deployment.yaml`, `statefulset.yaml`, `hpa.yaml`,
`grpcroute.yaml`, ...; the two ConfigMaps are `configmap-env.yaml` and `configmap-files.yaml`), and
`extraobjects.yaml` renders the objects of `extraObjects`, one document per entry. The helpers are split by
responsibility so that each one can be developed and tested on its own:

| File | Responsibility |
|---|---|
| `_names.tpl` | The component name (the alias), `<release>-<component>` and the `fail` helper that prefixes errors with the component. |
| `_labels.tpl` | Selector labels (frozen from 1.0.0), the labels shared by pods and objects, and `helm.sh/chart`; the metadata helpers that merge a per-object map over `commonLabels` or `commonAnnotations` (`chart-base.labelsWith`, `chart-base.podLabels`, `chart-base.overCommon`, `chart-base.annotations`), so that a per-object value wins ([ADR-0057](../adr/0057-common-labels-and-annotations-service-annotations-and-extraobjects.md)). |
| `_extraobjects.tpl` | `chart-base.extraObjects` (the one accessor of `extraObjects`: the non-null entries without their null fields) and `chart-base.rejectedKinds` (the kinds an extra object cannot be, with the reason) ([ADR-0057](../adr/0057-common-labels-and-annotations-service-annotations-and-extraobjects.md)). |
| `_pod.tpl` | The image reference, the pods' ServiceAccount name (the chart's, an existing one, or `default`), the renderers of every container's `env` (`chart-base.env`, which translates `externalSecretKeyRef` into a `secretKeyRef` on `<fullname>-secrets`, [ADR-0054](../adr/0054-env-externalsecretkeyref-references-the-components-own-secret.md)) and of the main container's `envFrom`, and the pod spec shared by Deployment, StatefulSet, CronJob and Job. |
| `_containers.tpl` | Init containers and sidecars: `chart-base.containers` (the one accessor: the non-null entries without their null fields, in start order, each with its merged security context), the hardened default every entry starts from, one container, and `chart-base.hasSidecars` ([ADR-0051](../adr/0051-init-containers-and-sidecars-are-two-maps-in-one-start-order.md)). |
| `_externalsecret.tpl` | `chart-base.externalSecret`, the one accessor of the ExternalSecret that every template and guard reads (the pruned `data` and `template.data`, `dataFrom`, the delivered keys, whether it is injected or mounted), and the message for a key the Secret does not have ([ADR-0053](../adr/0053-externalsecret-datafrom-template-files-and-an-envfrom-switch.md)). |
| `_autoscaling.tpl` | `chart-base.utilizationMetric`: one built-in target of the HPA, `Resource` or `ContainerResource` of the main container ([ADR-0052](../adr/0052-hpa-targets-measure-the-main-container-with-sidecars.md)); `chart-base.scaleTargetRef`: the workload an autoscaler targets, the one writer of the target of the HPA and of the ScaledObject ([ADR-0055](../adr/0055-hpa-behavior-and-metrics-are-validated-pass-throughs.md)). |
| `_keda.tpl` | `chart-base.keda`, the one reader of the `keda` block for `scaledobject.yaml` and `validate.yaml`: the block, or an empty dict when it is absent or `null`, with the non-null entries of `keda.triggers` ([ADR-0056](../adr/0056-keda-scaledobject-a-curated-block-with-a-triggers-map.md)). |
| `_reloader.tpl` | The Reloader annotations for every Secret or ConfigMap that changes outside the deploy: the ExternalSecret's Secret, and every one referenced in the `env` of any container or the main container's `envFrom`, or mounted by `volumes` ([ADR-0033](../adr/0033-component-level-reload-on-change.md)); and the pod template annotations of the Deployment and the StatefulSet: the two config checksums, then `podAnnotations` over `commonAnnotations`. |
| `_service.tpl` | The port a Service exposes for a `ports` entry. |
| `_metrics.tpl` | The single scrape endpoint of the ServiceMonitor and the PodMonitor ([ADR-0038](../adr/0038-one-metrics-endpoint-servicemonitor-or-podmonitor.md)). |
| `_hooks.tpl` | The Helm hook annotations of `workload.type: job` and of its support resources ([ADR-0007](../adr/0007-jobs-as-helm-hooks.md)). |
| `_networkpolicy.tpl` | The peers of the NetworkPolicy: a sibling component of the release by alias, and namespaces by name ([ADR-0040](../adr/0040-networkpolicy-per-component-with-sibling-references.md)). |
| `_rbac.tpl` | A RoleBinding of the component, for the pods' ServiceAccount in the release namespace ([ADR-0042](../adr/0042-existing-serviceaccount-and-namespaced-rbac.md)). |
| `_values.tpl` | Helpers that read values for templates and guards: `chart-base.pruneNulls` ([ADR-0045](../adr/0045-null-in-configfiles-and-resources-is-absent.md)), `chart-base.chartEnvNames` (the variables the main container receives from the chart), `chart-base.cleanPath`, `chart-base.validateProbePorts`, `chart-base.longRunning` (true on a `deployment` or a `statefulset`, the workload types the routes, autoscalers, PodDisruptionBudget and monitors apply to) and `chart-base.statefulset` (the accessor of the `statefulset` block, [ADR-0071](../adr/0071-a-statefulset-workload-type-with-a-claim-per-pod.md)). |
| `_volumes.tpl` | The extra volumes: `chart-base.volumes` (the one accessor: the non-null entries without their null fields), a volume's source, the fields of each type, every mount of the main container for the path guards, the `items` paths, the read-only mounts, and `chart-base.claimTemplate`, the claim template of an `ephemeral` volume and of a `volumeClaimTemplate` entry ([ADR-0049](../adr/0049-volumes-are-a-map-of-typed-entries-mounted-in-the-main-container.md), [ADR-0071](../adr/0071-a-statefulset-workload-type-with-a-claim-per-pod.md)). |

`templates/validate.yaml` renders nothing. It holds the guards, `fail` calls for the rules the schema
cannot express: the alias and resource-name format and length, the Kubernetes 1.33 floor, and rules that
span several keys. It is the reason a bad name or a bad combination of values stops the release at
render time ([ADR-0008](../adr/0008-names-are-release-alias-and-never-truncated.md),
[ADR-0018](../adr/0018-kubernetes-version-floor.md)).

**At each bump of the Kubernetes floor**, or of the newest version the e2e runs, regenerate the cluster rows of
`chart-base.rejectedKinds`. They are mechanical: every type marked `+genclient:nonNamespaced` in `k8s.io/api` at the
floor's version or later (0.11.0 used v0.35.3) and at the newest version the e2e runs (v0.37.0), plus
`CustomResourceDefinition` and `APIService` (their own modules). Check them against
`kubectl api-resources --namespaced=false` of an API server of each version, and give each new row its test in
`tests/extraobjects_guards_test.yaml`.

Named templates in Helm are global across all charts of a release. Only the values are chart-base's public
contract: do not `include` a helper of chart-base from another chart.

## The TDD loop

No template exists without a test that failed first.

1. Write or extend the suite in `tests/<name>_test.yaml`, with the assertion for the behavior you want.
2. Run it and watch it fail **for the right reason**:

   ```bash
   helm unittest --strict .
   ```

3. Write the template change until the suite passes.
4. Refactor with the suite green.
5. Run the whole set before pushing: `helm unittest --strict .` (the command CI runs), then
   `helm lint --strict . -f ci/full-values.yaml` (CI lints every `ci/*-values.yaml`).

Snapshots (`tests/snapshot_test.yaml`, stored in `tests/__snapshot__/`) record the rendered manifests of
every `ci/` scenario. When you change a template on purpose:

```bash
helm unittest --strict -u .        # rewrites the snapshots
git diff tests/__snapshot__/       # read it: it must contain exactly the change you intended
```

Use `-u` only after an **intended** change, and always review the snapshot diff: it is what shows the
consumers of the chart, in the pull request, how their manifests change.

## Changing the values contract

The contract is `values.yaml` together with `values.schema.json`, and every key is public API. To add
or change a key:

1. **Test first** (see above), including the negative cases: the values that must be rejected.
2. **`values.yaml`**: add the key with its default and a `# --` comment on the line above. helm-docs
   turns that comment into the row of the values table, so write it for a consumer. From 1.0 on a key is never
   removed or renamed, and changing a default is a major ([ADR-0058](../adr/0058-the-1-0-contract-and-how-it-stays-frozen.md)).
3. **`values.schema.json`**: describe the key, with `additionalProperties: false` on every object of a
   fixed shape, so that a typo fails instead of being ignored
   ([ADR-0011](../adr/0011-strict-draft-07-schema.md)).
4. **`required`** for any key the templates rely on whose default is not `null`. Helm deletes a key set to
   `null`, and the schema never sees the deleted key, so without `required` a `null` silently flips
   the default (for example `serviceAccount.automountToken: null` would mount the token)
   ([ADR-0027](../adr/0027-required-keys-in-the-schema.md)). Keys whose default is `null` stay optional. **A key added
   after 1.0.0 is never required:** the templates read it absent as its default, a test sets it to `null`, and the
   chart must render with the previous release's `values.yaml` as its defaults, which is what a `--reuse-values`
   upgrade sees ([ADR-0064](../adr/0064-from-1-0-0-a-new-key-is-optional.md)). The R layer of the
   [alias contract](testing.md#the-alias-contract) checks it in CI.
5. **A guard in `templates/validate.yaml`** when the rule spans several keys or needs the release or the
   cluster version, which a schema cannot express (for example `autoscaling.minReplicas` against
   `maxReplicas`).
6. **Regenerate the README** and commit it with the change (CI fails on any difference in `README.md`):

   ```bash
   helm-docs --chart-search-root . --template-files README.md.gotmpl
   ```

7. **Add the key to the list of keys** and commit it with the change ([the 1.0 contract](testing.md#the-10-contract)):

   ```bash
   .github/scripts/contract-keys.sh --add .
   ```

8. Add the key to a `ci/` scenario when it needs an end-to-end check, and meet the
   [definition of done](testing.md#definition-of-done-for-a-feature) in the same pull request.

## Pitfalls

Each of these has already broken something. The reason is the important part.

- **CRLF line endings change checksums and break snapshots.** On Windows, Git can convert files to CRLF
  (`core.autocrlf=true`). A CRLF template renders different text, which produces a different
  `checksum/config-*` annotation, so snapshots that pass locally fail on the Linux runners of CI.
  `.gitattributes` (`* text=auto eol=lf`) forces LF, and you should keep your editor on LF too.
- **Numbers from values files are `float64`.** Helm reads a number from a values file as a float, and
  `toString` turns `10000000` into `"1e+07"`. That is why the ConfigMap templates render non-string
  values with `toJson`, and why `ttlSecondsAfterFinished` and `activeDeadlineSeconds` go through `int64`. The
  suites load `tests/values/large-numbers.yaml` as a values file instead of setting these numbers inline.
- **`quote` versus `toJson` for file contents.** `config` renders strings with `quote` and every other
  value with `toJson`, because a ConfigMap only holds strings. `configFiles` content is written with
  `quote` (a map-form file through `toYaml` first), never `toJson`, which would escape `<`, `>` and `&` as
  `\u003c`, `\u003e` and `\u0026`.
- **A string from values is rendered with `quote` or `toYaml`, never as a plain scalar.** Helm's client
  converts the rendered manifests to JSON with sigs.k8s.io/yaml, which resolves plain scalars with YAML 1.1
  rules: `on`, `off`, `yes`, `no`, `y`, `n`, `true` and `false`, capitalized or in capitals too, become booleans,
  `null` becomes null, and a key such as `010` becomes `8`. The object is then invalid, or a map key is silently
  renamed (a plain `config` key `ON` becomes the ConfigMap key `true`). The schema cannot exclude these words without rejecting valid values
  (`on` is a valid port name), so the template quotes. Only values the schema limits to an `enum`, and
  `pdb.minAvailable` and `pdb.maxUnavailable` (an integer must stay an integer), are rendered as they are.
- **helm-unittest does not read YAML like Kubernetes.** It reads the rendered manifests as YAML 1.2, where `on` and
  `yes` are strings, so an `equal` on a plain `on` passes whether or not the template quotes it. A test that a value
  stays a string uses `true`, `false` or `null`, keywords in both (the port-name tests use a port named `true`), and
  the `port-names` scenario covers `on` with [kubeconform](testing.md#manifest-validation-with-kubeconform).
- **A map that accepts `null` is read through `chart-base.pruneNulls`** (`templates/_values.tpl`), on a deep copy:
  `deepCopy (<value> | default dict)`, never `.Values` itself, and never a `deepCopy` of a nil (it aborts the
  render). The test is a nil test (`kindIs "invalid"`), never a truthiness test (`false` and `0` are values), and a
  field of a pruned map is tested with `hasKey`. Every reader and guard of that map converts with its schema:
  accepting `null` in the schema alone renders a file whose content is the text `null`
  ([ADR-0045](../adr/0045-null-in-configfiles-and-resources-is-absent.md)).
- **helm-unittest's defaults are not the chart's defaults.** Its default Kubernetes version is older than
  the chart's 1.33 floor and its default release name is not a valid resource name. That is why every
  suite sets `capabilities` (1.33) and a real lowercase, DNS-safe `release.name` (`vending`): resource names are
  `<release>-<alias>`, and the guard rejects names such as `RELEASE-NAME` or `vending.prod`. Suites that snapshot
  also pin `chart.version`, so that `helm.sh/chart` does not change in every release pull request.
- **`--set` turns integer-looking strings into numbers.** `--set tag=12` is the number 12, and the schema
  then rejects it as a tag. Use `--set-string` for values that must stay text (`e2e.sh` does this for
  `podAnnotations.revision`). Decimal and zero-padded values such as `1.10` or `007` stay strings with
  `--set`, but an unquoted `1.10` inside a values **file** is a number. Quote it in files.
- **`helm lint` does not fail on a guard**, and a unit test does not prove Helm 4 behavior: see what
  [lint](testing.md#lint-on-helm-3-and-4) and [the unit tests](testing.md#unit-tests) prove.

## Commits and pull requests

- **Conventional commits.** `feat:`, `fix:`, `docs:`, `test:`, `ci:`, `chore:`, `refactor:`. release-please
  derives the next version and the changelog from them; the [release runbook](../runbooks/release.md#how-the-version-is-decided)
  lists which type bumps what. Changing a default, renaming a key or removing one is breaking (`feat!:` or `fix!:`).
- **Pull requests are squash-merged and the PR title becomes the commit message on `main`.** The
  `pr-title` job fails a title that is not a conventional commit, so write the title as the commit you want
  in the history.
- **Only changes to the chart release it.** Commits that touch only `.github`, `tests`, `ci` or `docs` are
  excluded from releases by `exclude-paths` in `release-please-config.json`, so a documentation or CI
  change never publishes a new version ([ADR-0002](../adr/0002-repository-is-the-chart.md)).
- **Documentation ships with the change**, as the [definition of done](testing.md#definition-of-done-for-a-feature)
  lists.
