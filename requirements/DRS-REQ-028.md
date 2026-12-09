# DRS-REQ-028: Linux runs without traces

## Status

Proposed

## Statement

The station shall convert and open an LBA run captured on Linux without DETT and NI I/O Trace files and copied to another host, and its trace check shall give no finding for the absence of those files on such a run.

## Rationale

DETT and NI I/O Trace are Windows-only; their absence on the Linux manual-test host is expected, not a finding to file (#80, [[ADR-0014]]).

## Acceptance Criteria

1. A synthetic Linux run without `NITraces`, or with an empty `NITraces`, converts and its trace check gives `pass` with no findings. Confirm Linux only when both `capture.json.plane` and `capture.json.meta.plane` equal `LINUX`, as emitted by LBA. Windows, missing, unknown or conflicting origin fields retain the `no-traces` warning; the review host, paths and other OS labels do not establish origin.
2. Foreign absolute paths in capture metadata are unused: adding them leaves conversion output byte-identical apart from the `source_digest` root property, which fingerprints the changed `capture.json` bytes ([[DRS-REQ-027]]). Capture-recorded UTC offsets are preserved; conversion and checking leave the source run unchanged.
3. Actual trace files on a Linux run still receive the normal checks, warnings and refusals. The exemption suppresses only the expected absence finding.
4. A real Linux workstation run copied to the laptop converts and opens in DIAdem; record only permitted aggregates. Synthetic tests do not satisfy this native criterion.

## Verification

Test ([[T-028]]).

## TestID

[[T-028]]

## CodeRef

src/trace-check.mjs; src/convert.mjs; test/trace-check.test.mjs; docs/architecture/adr/ADR-0014-trace-recording-convention.md

## RTM Status

Partial
