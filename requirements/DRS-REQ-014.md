# DRS-REQ-014: Run folders stay unchanged

## Status

Accepted

## Statement

The converter shall write no file inside an LBA run folder.

## Rationale

The run folder is LBA's record of the capture, and LBA writes its markers there ([[ADR-0002]], [[ADR-0008]]).

## Acceptance Criteria

1. With a synthetic run folder made read-only, a conversion succeeds and writes only under `<stationRoot>\run-<uuid>\`.
2. Every run-folder file's name, size and SHA-256 are unchanged by a conversion that merges a `markers.station.json`.
3. A `<stationRoot>` inside a `captures\run-*` folder is refused before any input is read.

## Verification

Test ([[T-014]]).

## TestID

[[T-014]]

## CodeRef

src/convert.mjs; bin/drs-convert.mjs; test/run-folder-unchanged.test.mjs; docs/architecture/adr/ADR-0002-convert-inputs-to-station-tdms.md; docs/architecture/adr/ADR-0008-markers-as-events-and-station-sidecar.md

## RTM Status

Implemented
