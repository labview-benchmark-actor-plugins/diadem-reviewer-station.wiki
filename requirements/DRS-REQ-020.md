# DRS-REQ-020: Ecosystem requirements snapshot to TDMS

## Status

Proposed

## Statement

The converter shall convert an `ecosystem-requirements@1` snapshot to `requirements.tdms` under `<stationRoot>`.

## Rationale

A reviewer sees each ecosystem repository's requirements status and API confidence level in DIAdem. The levels are computed by one builder in the ecosystem's CI and only shown here ([[ADR-0018]]).

## Acceptance Criteria

1. A file whose `schema` is not `ecosystem-requirements@1`, or that fails the schema, is refused with one line, before anything is written.
2. A synthetic snapshot converts to one group per repository, with the root properties, group properties and channels of [[ADR-0018]], decision 2. Each value read back equals the snapshot's. An API element without a name converts to an empty string.
3. Every API level below L4, and every repository level below L4, carries the label `heuristic`. An `UNKNOWN` level carries its reason.
4. The conversion writes only under `<stationRoot>` and reads nothing but the snapshot file.

## Verification

Test ([[T-020]]).

## TestID

[[T-020]]

## CodeRef

bin/drs-requirements.mjs; src/requirements.mjs; src/requirements-schema.mjs; vendor/ecosystem-requirements/; test/requirements*.test.mjs; test/fixtures/requirements/; docs/architecture/adr/ADR-0018-ecosystem-requirements-review.md

## RTM Status

Implemented
