# DRS-REQ-024: Trace check before DIAdem

## Status

Proposed

## Statement

The station shall check an LBA run's DETT and NI I/O Trace files and their timing against the capture with the converter's own trace rules, from one command whose only inputs are the run folder and, optionally, the expected UTC offset, and shall report a verdict without writing anything.

## Rationale

DETT and NI I/O Trace are recorded by hand, and LBA guides the developer to save them into the run folder (LBA-REQ-129). A trace that conversion would refuse, or that belongs to another run, must be found when the traces are saved, not when DIAdem is opened. The check calls the trace inspection that `convertRun` calls, so it cannot drift from it ([[ADR-0014]], amendment 1).

## Acceptance Criteria

1. Each trace refusal of `convertRun` on a synthetic run gives a `fail` finding whose `reason` is the refusal's code, including traces that span too long a time for the `Uniform` group ([[DRS-REQ-011]]). A run whose `Uniform` group is refused for its own resource samples gives no trace finding.
2. Each synthetic run that `convertRun` accepts, with its traces within the capture, gives `pass` or `warn`: `warn` for a `.det` without its `.txt`, a `.nitrace` without an export and a run with no trace files, except a confirmed Linux capture ([[DRS-REQ-028]]). The result is a `drs-trace-check@1` object with the fields of the first table below, aggregates only: no path, file name, file content or event text.
3. A DETT pair whose UTC offset differs from the expected offset modulo 24 hours gives `fail`, with `reason` `utc-offset-mismatch`. A capture offset must equal the expected offset exactly. The expected offset validates evidence; it cannot supply missing dating metadata or clear a converter refusal.
4. A trace with no events or calls, or whose span does not overlap the capture's, gives `fail`. A trace that extends more than 2 s ([[ADR-0014]], amendment 1) before the capture start or after its stop gives `warn`; one within 2 s gives no finding. An NI I/O Trace export of exactly 1000 calls, NI I/O Trace's default Call history depth (NI I/O Trace help, Capture Options), whose first call is more than 2 s after the capture start gives `warn` with the id `iotrace-history-depth`, because the calls before it were probably dropped; another count, or a first call within 2 s, gives no such finding.
5. `tools/check-traces.ps1 -RunFolder <run> [-ExpectUtcOffset <+hh:mm>]` follows the argument rules of `tools/open-review.ps1`, takes no station root and neither detects nor contacts DIAdem. With a DIAdem stub whose detection would fail the case, the run folder's tree digest is unchanged and nothing is written anywhere, whatever the outcome.

| Field | Value |
| --- | --- |
| `schema` | `drs-trace-check@1`. |
| `verdict` | `fail` if a finding fails, else `warn` if one warns, else `pass`. |
| `inputs` | `{ dettDet, dettTxt, ioTraceCapture, ioTraceExport }`: whether `NITraces` holds a `.det`, a `.txt`, a `.nitrace`, and an `.xml` or `.csv` export. |
| `utcOffset` | `{ minutes, source }`: the capture offset (`capture`), else the DETT pair's offset (`dett-pair`), in minutes east of UTC; without either, the expected offset (`expected`); without that, `null` (`none`). An expected-only value is not a dating source. |
| `capture` | `{ spanS }`: the capture's duration in seconds from `capture.json`, or `null`. |
| `dett`, `ioTrace` | `{ events, firstS, lastS }` and `{ calls, firstS, lastS }`: the count, and the first and last instant in seconds from the capture start; `null` where not known. |
| `findings` | `[{ id, level, reason, message, fix }]`: `level` `fail` or `warn`; `reason` the converter's refusal code, or `null`; `message` and `fix` one sentence each, the fix actionable. |

On exit 0, whatever the verdict, stdout is one line, `{"code":0,"check":{...}}`, in ASCII, with other characters
as JSON `\u` escapes; on any other code, stdout is empty and stderr is one line, `<cause>. <fix hint>`. The codes,
in the second table, are those of [[DRS-REQ-018]]'s table that apply:

| Code | Cause |
| --- | --- |
| 0 | Checked: the verdict is in the result. |
| 1 | The station cannot run: Node.js 24 or later is not on `PATH`, a station file is missing, or an unexpected error. |
| 2 | Bad arguments: no `-RunFolder`, a run folder that is not an absolute path on a local drive or not a folder, or an `-ExpectUtcOffset` that is not `+hh:mm` or `-hh:mm` from -12:00 to +14:00. |
| 4 | Not a finished LBA run: a folder not named `run-<uuid>`, or a `capture.json` that is missing or refused. |

LBA blocks the review on `fail`, asks the developer to confirm on `warn`, and opens the review without asking on
`pass`, or when the verdict is `warn` and `no-traces` is the only finding. The check gives `no-traces` only when
`NITraces` is absent or was listed without a trace file, the capture is not confirmed Linux, and never beside a `fail` finding.
PowerShell's `-File` splits a negative offset such as `-05:00` into two arguments, so the entry joins them again;
`-ExpectUtcOffset:-05:00` arrives whole.

## Verification

Test ([[T-024]]).

## TestID

[[T-024]]

## CodeRef

src/trace-check.mjs; src/convert.mjs; src/uniform.mjs; tools/check-traces.ps1; tools/drs-entry.ps1; tools/drs-entry.mjs; test/trace-check.test.mjs; test/check-traces.test.mjs; test/nitraces.test.mjs; test/helpers/open-review.mjs; docs/architecture/adr/ADR-0014-trace-recording-convention.md; docs/architecture/adr/ADR-0024-text-only-dett-and-split-iotrace-exports.md

## RTM Status

Partial
