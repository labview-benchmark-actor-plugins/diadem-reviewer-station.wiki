# DRS-REQ-009: Trace files and the DETT pair

## Status

Accepted

## Statement

The converter shall refuse a run whose `NITraces` folder holds duplicate `.det`, `.txt`, `.nitrace` or `.csv` files, a DETT `.txt` paired with a `.det` that does not match it event for event, or a `.det` over the reader limits of [[ADR-0003]].

## Rationale

The `.det` holds the reference clock and the text export the VI names, joined row by row; one convention and sized limits let the converter find and read each trace ([[ADR-0003]], [[ADR-0014]]).

## Acceptance Criteria

1. A folder with duplicate `.det`, `.txt`, `.nitrace` or `.csv` files is refused, naming the files. A text-only `.txt` and a split XML set are governed by [[DRS-REQ-029]].
2. A pair is refused, naming the first bad row, when the counts differ, a row's number is not its position, or a row's time, after the UTC offset, is more than 1 µs from its event's.
3. A matching pair fills `VI`, `Event` and `Details` of `DettEvents` row for row.
4. A `.det` alone is converted with empty text channels; `absent_inputs` names the `.txt`.
5. The reader gets `maxInputBytes` 256 MiB and `maxRecords` 8,000,000; with `--dett-max-records 500` the public trace is refused, naming the file, `limit-records`, the limit and both remedies.

## Verification

Test ([[T-009]]).

## TestID

[[T-009]]

## CodeRef

src/convert.mjs; src/text-exports.mjs; src/bounded-read.mjs; src/dett.mjs; src/synthetic-run.mjs; bin/drs-convert.mjs; test/nitraces.test.mjs; test/dett-limits.test.mjs; docs/architecture/adr/ADR-0003-converter-in-node-reusing-lba-dett-reader.md; docs/architecture/adr/ADR-0014-trace-recording-convention.md

## RTM Status

Implemented
