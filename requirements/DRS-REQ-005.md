# DRS-REQ-005: Station TDMS file

## Status

Accepted

## Statement

The converter shall write each run's inputs to one TDMS file, `run.tdms`, in the layout `diadem-reviewer-station/run@1` of [[ADR-0002]].

## Rationale

DIAdem, LabVIEW and Measurement Data Viewer read TDMS directly; DataFinder indexes one file per run ([[ADR-0002]], [[ADR-0009]], [[ADR-0012]]).

## Acceptance Criteria

1. For a synthetic run with every input, a TDMS reader finds the groups `Frames`, `Resources`, `Gpu`, `DettEvents`, `VisaCalls`, `Markers` and `Uniform`, and the root property `drs_schema` = `diadem-reviewer-station/run@1`.
2. Every group except `Uniform` has a float64 channel `Time_s` and a timestamp channel `Time`, both as long as its value channels, and its `Time_s` never decreases.
3. Every `Uniform` channel has `wf_start_offset`, `wf_start_time`, `wf_increment` and `wf_samples`; none is named `Time_s` or `Time`.
4. The root holds the properties of [[ADR-0002]] and [[ADR-0009]], and a run without a trace names it in `absent_inputs`.
5. On the laptop, Measurement Data Viewer 0.6.0 opens a real run's `run.tdms` and draws `Resources`, `Gpu` and `DettEvents` on one axis by their `Time` channels.

## Verification

Test ([[T-005]]).

## TestID

[[T-005]]

## CodeRef

src/convert.mjs; src/tdms-writer.mjs; src/synthetic-run.mjs; bin/drs-convert.mjs; test/convert.test.mjs; test/tdms-writer.test.mjs; test/nptdms-crosscheck.test.mjs; test/helpers/tdms-read.mjs; docs/architecture/adr/ADR-0002-convert-inputs-to-station-tdms.md; docs/architecture/adr/ADR-0009-search-compare-report-runs.md; docs/architecture/adr/ADR-0012-fallback-measurement-data-viewer.md

## RTM Status

Partial
