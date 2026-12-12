# ADR-0072: The README links to the decision records instead of summarizing them

- **Status:** Accepted
- **Date:** 2026-12-12
- **Since:** docs (no release)
- **Related:** [ADR-0000](0000-record-architecture-decisions.md) (amended), [ADR-0025](0025-generated-english-readme.md) (amended)

## Context

- A decision was described in three places: the README's "Design decisions" list, one paragraph per record and about
  490 lines of the README; the record itself; and the curated [ten decisions](../decisions.md) page. ADR-0000
  numbered ADR *N* after README decision *N*, and ADR-0025 made every summary link to its record.
- The README is the first page a reader of the repository or of the packaged chart opens. A summary per record pushed
  the comparison, the versioning rules and the consumer rules far below the values table, and an amendment had to
  update a record's status line and its summary, which is one more place to drift.

## Decision

- The README's "Design decisions" section lists no decision: it links to [`docs/decisions.md`](../decisions.md) and to
  the [ADR index](README.md).
- An ADR number is the decision's own identifier. The ADR index is the only list of decisions.
- A change that makes a design decision ships its ADR and every guide or runbook it affects; there is no README summary
  to write.
- The rest of ADR-0000 (format, immutability, the link check, `docs/` not shipped) and of ADR-0025 (a generated README,
  in English, checked for drift in CI) is unchanged.

## Consequences

- The README is about 490 lines shorter, and a decision has one full description, its record.
- A reader of the packaged chart no longer gets a one-paragraph summary per decision; the README's links lead to the
  repository.
- The ten decisions with the most consequence keep a curated reading path in `docs/decisions.md`.

## Alternatives considered

### Shorter summaries in the README

One line per decision is still a third copy of the index, and still one more place to update on every amendment.

### A paragraph per row in the ADR index

The index carries one line per record so it can be scanned; a paragraph per row would turn it into the README's old
list.

## References

- [`README.md.gotmpl`](../../README.md.gotmpl), [`docs/decisions.md`](../decisions.md), [ADR index](README.md).
