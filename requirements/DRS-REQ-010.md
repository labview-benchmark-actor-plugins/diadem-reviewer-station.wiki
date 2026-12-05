# DRS-REQ-010: Markers on the time axis

## Status

Accepted

## Statement

The converter shall put every LBA marker, DETT user-defined event and station marker of a run into the `Markers` group at its instant on the shared time axis.

## Rationale

A tag set in LBA, in the traced VI or in DIAdem becomes one kind of event for the cursor and every search ([[ADR-0008]]).

## Acceptance Criteria

1. A synthetic `capture.json` with a user marker, an agent cue and a GPU-edge cue gives one row each, in time order, at `Time_s` within 1e-9 s of `instantMs` / 1000 ([[ADR-0019]], decision 3, computes it from the instant's integer nanoseconds), with [[ADR-0008]]'s fields (empty or NaN when missing).
2. Each DETT User Defined event gives a row of kind `dett-user-event` at its DETT time, with its details text as the label.
3. Each entry of `markers.station.json` in the station's run folder gives a row of kind `station-marker` at its `instantMs`, and a second conversion gives the same rows.

## Verification

Test ([[T-010]]).

## TestID

[[T-010]]

## CodeRef

src/convert.mjs; test/markers.test.mjs; test/run-folder-unchanged.test.mjs; docs/architecture/adr/ADR-0008-markers-as-events-and-station-sidecar.md

## RTM Status

Implemented
