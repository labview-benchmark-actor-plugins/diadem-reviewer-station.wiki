# DRS-REQ-016: No capture data in the repository

## Status

Accepted

## Statement

The repository shall hold no file taken or derived from an operator's capture or trace unless `test/fixtures/APPROVED.md` lists it with the link of its approval item on the ecosystem's fixture discussion ([[ADR-0015]]).

## Rationale

The repository is public; a capture holds screen pictures, VI and resource names, paths and hardware names ([[ADR-0013]], [[ADR-0015]]).

## Acceptance Criteria

1. A CI check fails on a tracked file of a kind that [[ADR-0015]] lists, and on a path or text holding `run-` and a UUID, unless `APPROVED.md` lists it with an approval link.
2. A test commit of each kind fails the check, and passes once listed with a link.
3. The check runs on every pull request and on every push to `develop`.

## Verification

Test ([[T-016]]).

## TestID

[[T-016]]

## CodeRef

tools/data_boundary_check.py; tests/test_data_boundary_check.py; test/fixtures/APPROVED.md; .github/workflows/data-boundary.yml; docs/architecture/adr/ADR-0013-where-it-runs.md; docs/architecture/adr/ADR-0015-fixtures-and-data-boundary.md

## RTM Status

Implemented
