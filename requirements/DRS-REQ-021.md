# DRS-REQ-021: Ecosystem Review layout

## Status

Proposed

## Statement

The Ecosystem Review layout shall show, for each repository of a snapshot, its number of requirements at each normalized status, its API confidence level with its label, and beside that level the conclusion of ALW's `alw-judge` check run.

## Rationale

The operator and the partners review the ecosystem's requirements and API confidence in one DIAdem sheet ([[ADR-0018]]).

## Acceptance Criteria

1. On the laptop, the layout script builds the "DRS Ecosystem Review" sheet from a converted actual ecosystem snapshot, with one table row per repository showing the counts, the level, the label, the distribution, for `UNKNOWN` the reason, and beside the level the `alw-judge` conclusion: the snapshot's value for a repository with a run, and `none` for a repository without one.
2. Selecting a repository lists its requirements and its API elements.
3. The sheet shows the snapshot's scope and build time. No confidence below L4 is shown without `heuristic`.

## Verification

Test ([[T-021]]).

## TestID

[[T-021]]

## CodeRef

diadem/requirements.vbs; test/requirements-selection.wsf; test/review.test.mjs; docs/architecture/adr/ADR-0018-ecosystem-requirements-review.md; docs/testing/test-plan.md

## RTM Status

Partial
