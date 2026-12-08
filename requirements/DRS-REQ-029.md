# DRS-REQ-029: Text-only DETT and split NI I/O Trace exports

## Status

Proposed

## Statement

The converter and read-only trace check shall accept a DETT text-only export and a contiguous split NI I/O Trace XML set copied into an LBA run, and place their records on the capture time base without inventing unavailable binary metadata.

## Rationale

LBA 3.1.0 collects one `dett.txt` and the base plus numbered NI I/O Trace XML parts after Stop. The run must remain reviewable from its copied files, with dates derived from capture-time evidence rather than the review machine's current time zone ([[ADR-0024]]).

## Acceptance Criteria

1. LBA 3.1.0 records `meta.utcOffsetMinutes` and `meta.stopUtcOffsetMinutes` in `capture.json` as integer minutes east of UTC at capture start and stop. DRS validates their range, refuses partial metadata (only one field present), and refuses local-time trace conversion if the offsets differ; it never consults the current process time zone. Older captures without either field may use a matching DETT pair or an explicit `--utc-offset`.
2. A single DETT `.txt` without `.det` is parsed in the default seven-column, tab-separated absolute-time format, dated relative to `capture.json` using the captured offset, and represented as text-only. `DettEvents` identifies `source_format` as `text-only`, sets `overflow_status` to `unknown`, and omits binary-only overflow, start-index and message-count fields. Missing offset, malformed or non-sequential rows, row-limit excess, or ambiguous spans are refused. A text-only first row within 1 µs of midnight is refused with `dett-text-relative-ambiguous`, even with capture/explicit UTC offsets: those cannot prove an absolute rather than relative time origin. Existing paired-DETT validation is unchanged. `absent_inputs` still reports the missing binary input, without hiding text-only events in review/report; numeric event types remain unknown, so a run-close comparison anchor is unavailable.
3. One unsplit NI I/O Trace XML file remains valid. A split set is one base XML followed by contiguous parts named `<base>.000001.xml`, `<base>.000002.xml`, and so on. DRS parses each document separately, concatenates calls in numeric part order, preserves duplicate calls at boundaries, and refuses a missing base, gap, competing base, or malformed part.
4. The combined XML input is limited to 256 MiB before parsing. CSV remains the fallback only when no XML set exists; `.nitrace` remains an archive and is not parsed.
5. Conversion and `check-traces` share discovery, ordering, offset and parse rules. A passing check's run folder remains unchanged; every refusal produces a `fail` finding with the converter's refusal code.
6. NI I/O Trace XML `input` and `output` times are `hh:mm:ss` with an optional period or comma followed by 1–9 fractional digits; both separators give the same nanoseconds. Any other form is refused with `bad-export`, as is one export whose times mix the two separators, also when it is a part of a split set; a split set whose files each use one separator, but not the same one, is refused with `split-traces` ([[ADR-0014]], amendment 3). DETT text times remain period-only, and the CSV fallback is unchanged.

## Verification

Test ([[T-029]]).

## TestID

[[T-029]]

## CodeRef

src/convert.mjs; src/text-exports.mjs; src/trace-check.mjs; src/compare.mjs; src/agent-stub.mjs; diadem/review.vbs; diadem/report.vbs; test/nitraces.test.mjs; test/trace-check.test.mjs; test/check-traces.test.mjs; test/review-report.test.mjs; test/review-report.wsf; docs/architecture/adr/ADR-0024-text-only-dett-and-split-iotrace-exports.md; docs/architecture/adr/ADR-0014-trace-recording-convention.md

## RTM Status

Partial
