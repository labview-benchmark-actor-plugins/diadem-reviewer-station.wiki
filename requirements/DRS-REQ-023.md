# DRS-REQ-023: Frame correlator

## Status

Proposed

## Statement

The review layout shall act as the frame correlator of a LabVIEW-launch capture. On one cursor it shall offer every capability of LBA's frame correlator, and the extensions of [[ADR-0019]].

## Rationale

The operator's acceptance test for the DIAdem adoption (grant G25) is a DIAdem-based LabVIEW frame correlator with extended capabilities (#35). The station already shows the frame at the cursor ([[DRS-REQ-015]]); this requirement makes it a full correlator ([[ADR-0019]]).

## Acceptance Criteria

1. On the laptop, for a converted synthetic run with a gap, an unwritten frame, two markers, DETT events of two types and NI I/O Trace calls, each parity capability P1 to P7 of [[ADR-0019]] gives its known answer.
2. On the same run, each extension E1 to E5 of [[ADR-0019]] gives its known answer.
3. The `Frames` group holds the correlation channels of [[ADR-0019]], decision 3. For the synthetic run, each value equals its known answer, and a run without a trace gives the values [[ADR-0019]] names for that case.
4. The median and maximum delay from a cursor step to the new picture, with E1's text shown, are recorded over 100 steps (E6).
5. In the operator's acceptance run, on one real LabVIEW-launch capture opened from LBA 3.0.0 ([[DRS-REQ-018]]), each of P1 to E6 has a verdict. Only the verdicts, the timings and the notes are recorded, with no run data ([[DRS-REQ-016]]).

## Verification

Test ([[T-023]]), and Demonstration (the operator's acceptance run).

## TestID

[[T-023]]

## CodeRef

docs/architecture/adr/ADR-0019-frame-correlator-in-diadem.md

## RTM Status

Planned
