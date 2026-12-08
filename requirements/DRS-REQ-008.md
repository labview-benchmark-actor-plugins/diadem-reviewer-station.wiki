# DRS-REQ-008: UTC offset of text exports

## Status

Accepted

## Statement

The converter shall convert a local time of day from a text export only with the UTC offset derived from the DETT `.det` and `.txt` pair, recorded at capture start in `capture.json` as `meta.utcOffsetMinutes` with `meta.stopUtcOffsetMinutes` also recorded at stop, or given with `--utc-offset`; an explicit offset shall agree with capture metadata when present.

## Rationale

A text export has no date or UTC offset; the pair, capture metadata or explicit input provides that evidence, unlike the converting machine's current time zone ([[ADR-0005]], [[ADR-0024]]).

## Acceptance Criteria

1. A pair recorded at +02:00, converted in another time zone, gives `utc_offset_minutes` 120 and `utc_offset_source` `dett-pair`.
2. A pair whose offset changes between rows is refused, naming the first row where it changes.
3. A run needing an offset, with no pair, capture metadata or `--utc-offset`, is refused; with only `--utc-offset`, `utc_offset_source` is `operator`.
4. An explicit offset that does not agree with the pair's offset modulo 24 hours or with capture metadata is refused; one that agrees is stored with its source.
5. A text export whose times span more than 12 hours, and a DETT export in relative time, are refused.
6. The pair's offset is wrapped into (-12:00, +14:00]: a pair recorded at -05:00 gives `utc_offset_minutes` -300. A pair offset in (+12:00, +14:00] is a whole day from one in (-12:00, -10:00], so without `--utc-offset` it is refused, naming both offsets and `--utc-offset`.
7. An I/O Trace time of day takes the date nearest `T0` in local time: with `T0` just after local midnight, calls just before midnight take the day before.
8. A pair whose first row is within 1 µs of 00:00:00, as a relative export's is, is refused without `--utc-offset`; with an agreeing `--utc-offset` it is converted.
9. The 12-hour span includes each I/O Trace call's end (the XML's output time; the CSV's start time plus its duration): one call from 06:00 to 19:00 around `T0` at 12:00 is refused in both formats.
10. The span of I/O Trace calls is measured on their times of day in the order recorded, each start against the latest start before it: one more than 12 hours after it on its day is a step back across midnight and one more than 12 hours before it crosses midnight forward, one at most 1 s before it (the out-of-order tolerance) is out of order, and one more than 1 s and at most 12 hours before it is refused with `time-span` as of ambiguous order, before the first call is dated nearest `T0` and the others follow it ([[ADR-0005]], amendment 1, item 6): with `T0` at 00:00, calls at 09:00 and 22:00 are refused; with `T0` at 12:00, calls at 23:00 and 01:00 are converted as 2 hours apart; with `T0` at 13:00, calls at 13:00 and 01:30 are refused; with `T0` at 00:00, calls at 00:00:00.5 and 23:59:59.8 are converted as out of order and calls at 00:30 and 23:00 are refused; a step back of exactly 1 s is converted, and steps back of 1.001 s and of exactly 12 hours are refused.

## Verification

Test ([[T-008]]).

## TestID

[[T-008]]

## CodeRef

src/text-exports.mjs; src/convert.mjs; src/synthetic-run.mjs; bin/drs-convert.mjs; test/utc-offset.test.mjs; docs/architecture/adr/ADR-0005-utc-offset-and-dates-for-text-exports.md; docs/architecture/adr/ADR-0024-text-only-dett-and-split-iotrace-exports.md

## RTM Status

Implemented
