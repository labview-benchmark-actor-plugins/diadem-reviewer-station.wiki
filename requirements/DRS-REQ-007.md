# DRS-REQ-007: Shared time axis

## Status

Accepted

## Statement

The converter shall express every instant of a run as `Time_s`, seconds after `capture.json` `startMs`, on the host clock that stamps the DETT trace, with no fitted offset between inputs.

## Rationale

The operator declared the DETT timings canonical, and LBA's frames, samplers and DETT read one host clock ([[ADR-0004]]).

## Acceptance Criteria

1. For a synthetic run with known instants in every input, every `Time_s` is within 1e-7 s of its expected value.
2. DETT times use the reader's exact microseconds: an event 1 µs after `T0` has `Time_s` = 1e-6 within 1e-9 s.
3. Each group's `Time` equals `T0` plus its `Time_s` within 1 µs, and the root holds `t0_utc`, `t0_unix_ms` and `reference_clock` = `DETT`.
4. An offset added to all stamps of one input stays on the axis.

## Verification

Test ([[T-007]]).

## TestID

[[T-007]]

## CodeRef

src/convert.mjs; src/tdms-writer.mjs; src/synthetic-run.mjs; bin/drs-convert.mjs; test/convert.test.mjs; docs/architecture/adr/ADR-0004-dett-reference-time-base.md

## RTM Status

Implemented
