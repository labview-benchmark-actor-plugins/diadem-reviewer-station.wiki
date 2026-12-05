# DRS-REQ-013: Spans, overflow and timing limits

## Status

Accepted

## Statement

The converter shall record, for each input of a run, its first and last instant on the shared time axis, its known timing limits and, for the DETT trace, whether it overflowed.

## Rationale

A partial or overflowed trace is still converted; its limits show as properties ([[ADR-0004]], [[ADR-0014]]).

## Acceptance Criteria

1. Each group except `Uniform` holds `span_first_s` and `span_last_s`, equal to its first and last `Time_s`.
2. `DettEvents` holds `isOverflowed`, `startIndex` and `messageCount` from the `.det`; a synthetic overflowed trace gives `isOverflowed` true.
3. `VisaCalls` holds `call_count` and `clock_assumed` = `host-local`, and `Gpu` holds `utilization_lag_s`.
4. A trace whose first instant is after the first frame has `late_start` true; otherwise false.

## Verification

Test ([[T-013]]).

## TestID

[[T-013]]

## CodeRef

src/convert.mjs; src/tdms-writer.mjs; src/synthetic-run.mjs; bin/drs-convert.mjs; test/convert.test.mjs; docs/architecture/adr/ADR-0004-dett-reference-time-base.md; docs/architecture/adr/ADR-0014-trace-recording-convention.md

## RTM Status

Implemented
