# Architecture Decision Records — diadem-reviewer-station

> Standards baseline: `repo-standards-review` v0.15.0. ADRs support the 42010
> architecture description. Format: Status / Context / Decision / Consequences /
> Traces-to.

## Index

| ADR | Title | Status | Traces to |
| --- | --- | --- | --- |
| [[ADR-0001]] | Follow the ecosystem repository standard: gitflow, the RSR consumer kit and a generated wiki | Accepted | [[DRS-REQ-001]], [[DRS-REQ-002]], [[DRS-REQ-003]], [[DRS-REQ-004]] |
| [[ADR-0002]] | Convert each run's inputs to one station TDMS file | Accepted | [[DRS-REQ-005]], [[DRS-REQ-014]] |
| [[ADR-0003]] | Write the converter in Node.js and reuse LBA's DETT reader | Accepted | [[DRS-REQ-006]], [[DRS-REQ-009]] |
| [[ADR-0004]] | Use the DETT clock as the reference time base | Accepted | [[DRS-REQ-007]], [[DRS-REQ-013]] |
| [[ADR-0005]] | Derive the UTC offset and the date of text-export times | Accepted | [[DRS-REQ-008]] |
| [[ADR-0006]] | Lay out the specialist's view in DIAdem VIEW on one cursor | Accepted | [[DRS-REQ-015]] |
| [[ADR-0007]] | Show the frame at the cursor as a picture, not as a video | Accepted | [[DRS-REQ-015]] |
| [[ADR-0008]] | Carry markers as events on the shared time base, and keep station markers beside the run | Accepted | [[DRS-REQ-010]], [[DRS-REQ-014]] |
| [[ADR-0009]] | Search, compare and report runs with DataFinder, run alignment and REPORT | Accepted | [[DRS-REQ-005]] |
| [[ADR-0010]] | Apply the sound and vibration analyses that the sample rates support | Accepted | [[DRS-REQ-011]], [[DRS-REQ-012]] |
| [[ADR-0011]] | Leave out the sound and vibration analyses that do not fit LBA's signals | Accepted | [[DRS-REQ-012]] |
| [[ADR-0012]] | Use Measurement Data Viewer as the fallback, on the station's TDMS | Accepted | [[DRS-REQ-005]] |
| [[ADR-0013]] | Run the station on the operator's laptop, and test the converter anywhere | Accepted | [[DRS-REQ-006]], [[DRS-REQ-016]] |
| [[ADR-0014]] | Record the DETT trace and the NI I/O Trace by one convention beside the capture | Accepted | [[DRS-REQ-009]], [[DRS-REQ-013]], [[DRS-REQ-024]], [[DRS-REQ-028]] |
| [[ADR-0015]] | Test with synthetic runs and LBA's public trace; keep real runs and their products on the laptop | Accepted | [[DRS-REQ-016]] |
| [[ADR-0016]] | Stay beside LBA's reviewer station, not inside its sign-off gate | Accepted | none (scope) |
| [[ADR-0017]] | Run the station on each DIAdem license holder's machine, started from LBA | Proposed | [[DRS-REQ-018]], [[DRS-REQ-019]], [[DRS-REQ-022]] |
| [[ADR-0018]] | Review the ecosystem's requirements and API confidence in DIAdem | Proposed | [[DRS-REQ-020]], [[DRS-REQ-021]], [[DRS-REQ-022]] |
| [[ADR-0019]] | The frame correlator in DIAdem | Proposed | [[DRS-REQ-023]] |
| [[ADR-0020]] | Approve the station's outputs against committed baselines | Proposed | [[DRS-REQ-005]], [[DRS-REQ-007]], [[DRS-REQ-008]], [[DRS-REQ-009]], [[DRS-REQ-010]], [[DRS-REQ-011]], [[DRS-REQ-012]], [[DRS-REQ-013]], [[DRS-REQ-014]], [[DRS-REQ-015]], [[DRS-REQ-016]], [[DRS-REQ-020]], [[DRS-REQ-021]], [[DRS-REQ-023]] |
| [[ADR-0022]] | Gate releases on A5 and A6 verdicts posted as same-commit statuses | Proposed | [[DRS-REQ-025]] |
| [[ADR-0023]] | Draft findings for LBA with explicit locators and deterministic fingerprints | Proposed | [[DRS-REQ-027]] |
| [[ADR-0024]] | Read text-only DETT and split NI I/O Trace exports | Proposed | [[DRS-REQ-009]], [[DRS-REQ-024]], [[DRS-REQ-029]] |

---

Generated from [docs/architecture/adr/README.md](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/docs/architecture/adr/README.md) on `develop`. Edit the source in the repository, not this page.


<!-- sections -->
- [[ADR-0001]]
- [[ADR-0002]]
- [[ADR-0003]]
- [[ADR-0004]]
- [[ADR-0005]]
- [[ADR-0006]]
- [[ADR-0007]]
- [[ADR-0008]]
- [[ADR-0009]]
- [[ADR-0010]]
- [[ADR-0011]]
- [[ADR-0012]]
- [[ADR-0013]]
- [[ADR-0014]]
- [[ADR-0015]]
- [[ADR-0016]]
- [[ADR-0017]]
- [[ADR-0018]]
- [[ADR-0019]]
- [[ADR-0020]]
- [[ADR-0022]]
- [[ADR-0023]]
- [[ADR-0024]]
<!-- /sections -->
