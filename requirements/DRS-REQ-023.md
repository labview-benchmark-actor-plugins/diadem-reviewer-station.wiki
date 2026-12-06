# DRS-REQ-023: Frame correlator

## Status

Proposed

## Statement

The review layout shall act as the frame correlator of a LabVIEW-launch capture. On one cursor it shall offer every capability of LBA's frame correlator, and the extensions of [[ADR-0019]].

## Rationale

The operator's acceptance test for the DIAdem adoption (grant G25) is a DIAdem-based LabVIEW frame correlator with extended capabilities (#35). The station already shows the frame at the cursor ([[DRS-REQ-015]]); this requirement makes it a full correlator ([[ADR-0019]]).

## Acceptance Criteria

1. On the laptop, for a converted synthetic run with a gap, an unwritten frame, two markers, DETT events of two types and NI I/O Trace calls, each parity capability P1 to P7 of [[ADR-0019]] gives its known answer.
2. On the same run, each extension E1 to E5 and E7 of [[ADR-0019]] gives its known answer.
3. On the synthetic run, each E7 command gives its known answer, and no unrevealed name appears in its output or its local log (#35).
4. The `Frames` group holds the correlation channels of [[ADR-0019]], decision 3. For the synthetic run, each value equals its known answer, and a run without a trace gives the values [[ADR-0019]] names for that case.
5. The median and maximum delay from a cursor step to the new picture, with E1's text shown, are recorded over 100 steps (E6).
6. In the operator's acceptance run, on one real LabVIEW-launch capture opened from LBA 3.0.0 ([[DRS-REQ-018]]), each of P1 to E7 has a verdict. For E7, Copilot CLI on the laptop answers the fixed task list in #35 using only E7; the redaction check runs on its transcript. Only the verdicts, the timings and the notes are recorded, with no run data ([[DRS-REQ-016]]).

## Verification

Test ([[T-023]]), and Demonstration (the operator's acceptance run).
The Node-only E7 contract/stub and A7 regression are described in
the agent API ([[Agent-API]]); they do not replace the DIAdem driver or real laptop acceptance.

## TestID

[[T-023]]

## CodeRef

docs/architecture/adr/ADR-0019-frame-correlator-in-diadem.md; src/correlate.mjs; test/correlate.test.mjs; docs/agent-api.md; src/agent.mjs; src/agent-command.schema.json; src/agent-driver.mjs; src/agent-stub.mjs; src/agent-store.mjs; src/agent-stdio.mjs; bin/drs-agent.mjs; test/agent.test.mjs; test/agent-stdio.test.mjs; test/agent-approvals.test.mjs; test/approvals/agent-stub-transcript.approved.json

## RTM Status

Planned
