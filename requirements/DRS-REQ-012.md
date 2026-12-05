# DRS-REQ-012: Event rates in 1 ms bins

## Status

Accepted

## Statement

The converter shall count DETT events and NI I/O Trace calls in 1 ms bins as waveform channels of the `Uniform` group.

## Rationale

1 ms bins make the trace stamps uniform signals with a band up to about 390 Hz ([[ADR-0010]], [[ADR-0011]]).

## Acceptance Criteria

1. There is one channel for all DETT events, one per DETT event type and one for NI I/O Trace calls, each with `wf_increment` 0.001 and [[DRS-REQ-011]]'s other waveform properties.
2. The bins start with the 0.1 s grid, and each 100 bins sum to the events of the matching 0.1 s interval.
3. Each channel sums to the number of events or calls it counts; an event at a bin's start counts in that bin.

## Verification

Test ([[T-012]]).

## TestID

[[T-012]]

## CodeRef

src/uniform.mjs; src/convert.mjs; src/tdms-writer.mjs; src/synthetic-run.mjs; test/uniform.test.mjs; docs/architecture/adr/ADR-0010-sv-analyses-that-fit.md; docs/architecture/adr/ADR-0011-sv-analyses-that-do-not-fit.md

## RTM Status

Implemented
