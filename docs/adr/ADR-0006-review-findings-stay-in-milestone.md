# ADR-0006: A review's findings stay in the reviewed milestone

**Date:** 2026-10-26

Chosen by the agent during the focus-kit 2026.10.27 migration, on
2026-10-26, taking the kit's default. The person may revisit it.

## Context

docs/05 §8 said each confirmed finding of a milestone review opens a new
milestone numbered with `.1`, placed after the reviewed one. That is how
Milestone 1.1 was opened by the milestone 1 review. The choice had no date
and no ADR, so the kit migration counts it as a rule to bring to the
template, whose §8 keeps the findings in the reviewed milestone.

## Decision

Each finding becomes a `[ ]` line in the same milestone, under its review
line, waiting for /propose; the milestone closes when they are `[x]`. A
review line ends with `· after all`. Milestone 1.1 stays as it is, as the
record of the milestone 1 review; the findings of the milestone 1.1 review
go under `m1.1-review`, and no Milestone 1.2 is opened.

## Consequences

* A milestone's paragraph and its review line stay the last word on what
  it holds; no milestone is added between two planned ones.
* Keeping the `.1` milestones instead is an amendment of this ADR and of
  docs/05 §8.
