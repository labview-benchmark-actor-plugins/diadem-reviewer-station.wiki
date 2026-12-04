# DRS-REQ-006: DETT decoding

## Status

Accepted

## Statement

The converter's DETT reader shall decode LBA's public trace `dett-1.6.7.det` to the values that `dett-1.6.7.expected.json` records for it.

## Rationale

LBA's public trace and its expected decode prove the vendored reader without real data ([[ADR-0003]], [[ADR-0013]], [[ADR-0015]]).

## Acceptance Criteria

1. Both files are fetched from `labview-benchmark-actor` at `ext-v2.0.1`, and the trace's SHA-256 is checked first against `sha256` in the expected file.
2. The decoded `isOverflowed`, `startIndex`, `messageCount`, `countsByEventType`, `firstEpochUs`, `lastEpochUs`, `timeOrdered`, `runs` and `eventsSha256` equal the expected values.
3. It runs on a machine with no NI software.

## Verification

Test ([[T-006]]).

## TestID

[[T-006]]

## CodeRef

docs/architecture/adr/ADR-0003-converter-in-node-reusing-lba-dett-reader.md; docs/architecture/adr/ADR-0013-where-it-runs.md

## RTM Status

Planned
