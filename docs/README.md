# chart-base documentation

The [README](../README.md) is the reference for consumers: quick start, recipes and every value. This directory
holds the reasoning and the procedures behind it.

## Start here

| Page | Read it to |
|---|---|
| [Ten decisions that shape chart-base](decisions.md) | See the decisions with the most consequence, each with its problem, the rejected alternative and its cost |
| [From 1.0 to 1.6.1 without breaking the contract](case-study-1.x.md) | See how eight 1.x releases kept the 1.0 contract, and what the checks caught |

## Reference

| Page | For |
|---|---|
| [Architecture decision records](adr/README.md) | One record per design decision: context, decision, consequences and the alternatives considered |
| [Roadmap](roadmap.md) | The principles every change follows, open decisions, what waits for a major and what is out of scope |
| [Upgrade guide](upgrading.md) | Moving from 0.x to 1.x, and the procedures some changes need (ServiceAccount, KEDA, StatefulSet) |

## Guides

| Guide | For |
|---|---|
| [Consuming chart-base from a domain umbrella](guides/consuming.md) | Platform teams writing a domain umbrella chart and deploying it |
| [Development](guides/development.md) | Contributors: tools, the TDD loop, the repository layout and known pitfalls |
| [Testing](guides/testing.md) | Contributors and reviewers: every test layer, what it proves and how to run it |

## Runbooks

| Runbook | When |
|---|---|
| [Cutting a release](runbooks/release.md) | Every release: from merged pull requests to a verified package on GHCR |
| [Re-publishing or signing a tag](runbooks/republish-a-tag.md) | A release was tagged but its publish job failed, or a published version has no cosign signature |
| [Rotating the release GitHub App key](runbooks/rotate-release-app-key.md) | A scheduled rotation, or a key that may have leaked |
| [Renovate](runbooks/renovate.md) | Reviewing dependency pull requests, tracking a new tool, debugging Renovate |

## Conventions

- English, Markdown, LF line endings. Links inside `docs/` are relative; CI checks every link and anchor (`docs` job).
- `docs/` is not part of the published chart and never triggers a release
  ([ADR-0000](adr/0000-record-architecture-decisions.md)).
- A change updates the documentation it affects in the same pull request: a new ADR, the guides and the runbooks.
