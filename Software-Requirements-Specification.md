# diadem-reviewer-station — Software Requirements Specification

> Standards baseline: `repo-standards-review` v0.15.0. Requirements follow
> ISO/IEC/IEEE 29148 §5 (requirement quality: verifiable, unambiguous,
> traceable). Requirement IDs are `DRS-REQ-NNN`; acceptance criteria are cited
> by position as `DRS-REQ-NNN.M`.

## Introduction

`diadem-reviewer-station` lets a technical specialist review a LabVIEW
Benchmark Actor (LBA) capture in DIAdem: its frames, its CPU, RAM, disk and GPU
curves, and the Desktop Execution Trace Toolkit and NI I/O Trace traces
recorded with the same run, on one time base.

The requirements of the station itself follow from the design pass
([#1](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/issues/1)).
[[DRS-REQ-001]] to [[DRS-REQ-004]] hold the repository standard that every ecosystem
member meets
([#2](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/issues/2),
[[ADR-0001]]). [[DRS-REQ-005]] to [[DRS-REQ-016]] hold what the design pass fixes
([[ADR-0002]] to [[ADR-0015]]). [[DRS-REQ-018]] to [[DRS-REQ-023]] hold the station's part of the
ecosystem's DIAdem adoption, under the operator's grant G25 ([[ADR-0017]],
[[ADR-0018]], [[ADR-0019]]). [[DRS-REQ-024]] checks a run's copied traces before LBA opens
the run in DIAdem
([#73](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/issues/73),
[[ADR-0014]]). [[DRS-REQ-029]] defines LBA 3.1.0's text-only DETT and split XML
collection contract ([[ADR-0024]]). [[DRS-REQ-025]] holds the release gate for the evidence that
only the DIAdem laptop can produce ([[ADR-0022]]). [[DRS-REQ-027]] defines read-only
finding drafts for LBA's preview and filing flow ([[ADR-0023]]). DRS-REQ-017 is reserved by
[#28](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/issues/28).

---

Each requirement has its own page (27 requirements):

- [[DRS-REQ-001]]: Consumer kit pin (Implemented)
- [[DRS-REQ-002]]: Generated wiki (Implemented)
- [[DRS-REQ-003]]: Gitflow base branches (Implemented)
- [[DRS-REQ-004]]: Wiki standard conformance (Implemented)
- [[DRS-REQ-005]]: Station TDMS file (Partial)
- [[DRS-REQ-006]]: DETT decoding (Implemented)
- [[DRS-REQ-007]]: Shared time axis (Implemented)
- [[DRS-REQ-008]]: UTC offset of text exports (Implemented)
- [[DRS-REQ-009]]: Trace files and the DETT pair (Implemented)
- [[DRS-REQ-010]]: Markers on the time axis (Implemented)
- [[DRS-REQ-011]]: Uniform hardware curves (Implemented)
- [[DRS-REQ-012]]: Event rates in 1 ms bins (Implemented)
- [[DRS-REQ-013]]: Spans, overflow and timing limits (Implemented)
- [[DRS-REQ-014]]: Run folders stay unchanged (Implemented)
- [[DRS-REQ-015]]: Frame at the cursor (Partial)
- [[DRS-REQ-016]]: No capture data in the repository (Implemented)
- [[DRS-REQ-018]]: Entry from LBA (Partial)
- [[DRS-REQ-019]]: Supported DIAdem releases (Implemented)
- [[DRS-REQ-020]]: Ecosystem requirements snapshot to TDMS (Implemented)
- [[DRS-REQ-021]]: Ecosystem Review layout (Partial)
- [[DRS-REQ-022]]: Snapshot entry from LBA (Partial)
- [[DRS-REQ-023]]: Frame correlator (Partial)
- [[DRS-REQ-024]]: Trace check before DIAdem (Partial)
- [[DRS-REQ-025]]: Native evidence release gate (Implemented)
- [[DRS-REQ-027]]: Read-only finding drafts for LBA (Partial)
- [[DRS-REQ-028]]: Linux runs without traces (Partial)
- [[DRS-REQ-029]]: Text-only DETT and split NI I/O Trace exports (Partial)

---

Generated from [docs/requirements/srs.md](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.

