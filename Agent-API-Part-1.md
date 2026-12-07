# Local correlator agent API (E7) (part 1 of 3)

FC-AGENT-API (#44), [[ADR-0019]] decision 5, [[DRS-REQ-023]].
The default driver (stub) is **Node-only**: it reads an already converted `run.tdms`; it does not launch DIAdem,
open a picture, interact with applications, listen on a socket, or make a rendered NI REPORT.
Its successful commands say `evidence: "stub"` and explicitly deny DIAdem acceptance.
`--driver=diadem` selects the [DIAdem driver](#diadem-driver-fc-layout-55), which drives the open DRS Review
on a licensed DIAdem 2026 station, including its REPORT commands; real-run acceptance (FC-AT) and E4 remain pending (#55).


## Transport and schema

Node 24 or later; no runtime dependencies or build step.

- `node bin\drs-agent.mjs`: newline-delimited JSON commands on stdin and one JSON result
  per line on stdout. Keep one process for a session. EOF ends it; the process exit code is
  the largest command exit code. For example, pipe a UTF-8 command file with
  `Get-Content .\commands.local.txt | node bin\drs-agent.mjs`. Keep that file private.
- `node bin\drs-agent.mjs --mcp`: MCP JSON-RPC 2.0 stdio, protocol `2025-06-18`
  (also `2024-11-05`), with `initialize`, `notifications/initialized`, `ping`,
  `tools/list` and `tools/call`. There is no network listener. Notifications have no response;
  stdout contains only protocol messages. EOF terminates the server.
- Both call the same `Agent.execute({command, arguments})` and validate the same
  [JSON schema](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/src/agent-command.schema.json); `$defs.result` describes the result envelope.
  MCP advertises exactly the eight command names below, with their argument schemas.
  Successful/execution-error tool results include identical JSON in `structuredContent` and
  text `content`; nonzero command exit sets `isError`. Invalid names/arguments use JSON-RPC
  `-32602`, with the common result in `error.data`. Malformed JSON uses `-32700`.
  A tool failure does not terminate the server. Input lines are capped at 1 MiB and must be UTF-8.
- A transport failure is fatal: an already failed output or a close during a write
  returns process exit code 1 rather than leaving a CLI/MCP caller waiting.
  The diagnostic is fixed and contains no exception, stack or private data;
  if stderr has also failed, the nonzero exit remains the failure signal.
- `--driver=stub` (the default) or `--driver=diadem`, with or without `--mcp`, selects the driver for the whole
  process. Any other argument, or a repeated one, is a usage error (exit 2).
- `--help` is transport help, not a command. There is **no** reveal argument, tool, or environment switch.

CLI request example (substitute an operator-approved run and a separate station root):

```json
{"command":"open","arguments":{"runDir":"C:\\captures\\run-<uuid>","stationRoot":"C:\\station","instantS":0.2}}
{"command":"state","arguments":{}}
{"command":"cursor.step","arguments":{"by":"visa","direction":"next","minimumDurationS":0.001}}
```

Every result has `schema: "diadem-reviewer-station/agent-result@1"`, `command`,
`exitCode`, one-line `cause`, `evidence`, `redacted`, `logged`, and `data`.
Exit codes: **0** completed, **1** refused/I/O/driver failure, **2** invalid command/arguments.
An unknown command is returned as `command: null`, never echoed as text.
Errors expose a fixed cause/fix hint, a code and a hashed detail, never a raw exception or stack.
Failed opens preserve the previously opened session. Failed steps preserve the cursor.


## Commands

All arguments are objects; unknown properties are refused. Instants are finite seconds relative
to `capture.json` `startMs`, within ±86,400 seconds, endpoints included. Converted input
uses the same schema bounds, so endpoint markers remain valid after reconversion and
reopening; rows beyond either bound are refused. Rows are 1-based; `ShownRow: 0` means no causal picture.
Station-side markers use the same bounds on initial load and every refresh.
An out-of-range sidecar is refused with `bad-input` before navigation or marker
addition changes the cursor or sidecar, even if it has not been reconverted.
Selectors accept an exact raw id/VI or its station HMAC from a previous result. Ambiguous marker
selectors are refused; labels are never selectors.

| Command | Arguments | Data |
| --- | --- | --- |
| `open` | `runDir`, `stationRoot`, optionally **one** of `instantS` or `markerId` | `{state}`; default instant is 0 |
| `cursor.set` | Exactly one of `instantS` or `markerId` | `{state}` |
| `cursor.step` | `by`, `direction`, filters as below | `{selection: {by,row,instantS}, state}` |
| `state` | `{}` | Cursor state below |
| `marker.add` | `label` (at most 80 Unicode code points, empty allowed; plain text that DIAdem 2026 can read, so a character such as an emoji is refused with `label-unreadable`, exit 1, and the sidecar is unchanged) | `{marker,state}`; generated station id at the cursor |
| `marker.remove` | `id` | `{marker,state}`; exactly one **station** marker, never a capture/DETT marker |
| `report.cursor` | `{}` | `{path,kind,pageCount,rendered,acceptance}`; the DIAdem driver adds `elapsedMs` |
| `report.clip` | `fromMarkerId`, `toMarkerId`: `#N` is row N of the Markers group, anything else the one marker whose non-empty id it matches | Same report metadata; one page per written frame in the closed interval, at most 200 |

Both report commands follow `diadem/report.vbs` (slice B1, E5 and P7), the DIAdem REPORT authority, and the stub
mirrors it: the same names, refusals and refusal order. A cursor report is named `cursor-at-<instant>`, a clip
`clip-<from>-to-<to>` with the marker instants (for example `+71.086600s`); when that name exists, `-2` to `-99`
is added, and a report never replaces a file. Refusals, all exit 1 and nothing saved:

| Code | When |
| --- | --- |
| `no-markers` | the run has no markers, so there is no clip |
| `marker-not-found` | a selector is not a row of the Markers group, or not exactly one marker's id |
| `clip-same-marker` | both selectors name the same marker |
| `clip-order` | the first marker is after the second |
| `clip-too-long` | more than 200 written frames lie between the markers |
| `empty-clip` | no written frame lies between the markers |
| `report-too-dense` | a page has more lines than fit at the smallest text size (more than 144) |
| `report-exists` | the name and its `-2` to `-99` variants exist |
| `report-target` | the station reports folder is unsafe, unavailable, or changed during the report |
| `report-failed` | the report could not be made |
| `report-busy` | DIAdem only: a REPORT sheet named `DRS Report` exists |
| `not-drs-review`, `no-cursor` | DIAdem only: the review was not opened by DRS, or its cursor has no position |

`test/agent.test.mjs` reads the codes `diadem/report.vbs` raises and requires them to be exactly these.

Stepping:

- `by: "frame"`: `direction` is `previous`, `next`, `first`, or `last`.
  `previous` is the previous distinct written instant relative to the **shown frame**;
  `next` is strictly after the current packet/cursor. Tied written packets resolve to the
  last written packet, including first/last. No next/previous match returns `step-boundary`.
- `by: "marker"` or `"gap"`: `previous`/`next`; gaps use FC-INDEX `Gap`.
- `by: "dett"`: `previous`/`next`, with `eventType` (int32), `vi`, or both (AND).
- `by: "visa"`: `previous`/`next`, with finite nonnegative `minimumDurationS`.
  A match is **strictly greater** than the threshold.
- Initially event stepping is strictly before/after the cursor. Repeated event steps with
  the same filters visit tied rows in stable source order; reversing direction visits the
  preceding tied row. Setting/opening the cursor or editing markers clears this row selection.
  The stub caches one filtered index per step kind, replacing it when that kind's filter
  changes. A first lookup uses binary search; repeated steps advance directly through the
  index, without rescanning the trace or recalculating every VI HMAC.
- Cursor changes refresh markers and construct the next state before committing the position
  or tied-row selection. A malformed/unreadable marker sidecar cannot turn a failed move into
  a skipped target on retry. Successful marker refreshes still invalidate stale marker selections.

State:

- `instantS`, `ShownRow`, and `frame` (null or `row`, `frameIndex`, `instantS`, `image`,
  `ageMs`, `intervalS`, `arrivalTimed`). Image is a reference only; the stub never reads a PNG.
- `curves`: `{group,channel,unit,sampleInstantS,value,availability}` for the hardware channels
  selected by the existing Uniform helper. The stub reports the **last source sample at or before
  the cursor**, not an interpolated/UI-measured value. Before/after the sample span, or for a
  nonfinite sample, `value` is null and `availability` is `not-sampled`; otherwise `sampled`.
  An absent GPU/channel is not fabricated. Numeric values, units and sample instants remain clear.
- `E1`: `fromS`, `untilS` (null for the final unbounded window), `dettCount`, `visaCount`,
  `markerCount`, and the corresponding `dett`, `visa`, `markers` lists.
  DETT entries have row, instant, numeric event type, VI, event and details.
  VISA entries have row, instant, duration, call (including resource), type and status code.
  Marker entries have row, instant, id, kind and label.
- `markers`: all current marker selectors, including station markers.

The stub checks FC-INDEX against the shared exact-nanosecond correlation helper on open,
then uses binary packet lookup, `ShownRow`, counts and first rows for E1.
Earlier written ties own no window; the shown row owns `[instant,nextWrittenInstant)`.
Before the first written frame E1 is empty. No backward frame scan or whole-trace scan
is performed to find the shown frame/E1 window; materializing returned lists has its own cost.

---

Generated from [docs/agent-api.md](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/docs/agent-api.md) on `develop`. Edit the source in the repository, not this page.

