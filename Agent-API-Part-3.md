# Local correlator agent API (E7) (part 3 of 3)

## DIAdem driver (FC-LAYOUT, #55)

[src/agent-diadem-driver.mjs](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/src/agent-diadem-driver.mjs) implements the interface above with
`evidence: "diadem"`; `drs-agent --driver=diadem` and `drs-agent --mcp --driver=diadem` select it.
Run it from the station's checkout, on the Windows station with the licensed DIAdem 2026 ([[ADR-0009]]). Success says
`done (DIAdem driver; acceptance is separate)`: a driver result is not an FC-AT verdict.

- **Route ([[DRS-REQ-018]]).** `open` with no DRS Review in DIAdem runs `tools\open-review.ps1 -RunFolder <run>
  -StationRoot <root>`, the production entry: it converts the run, opens the review and holds the launch mutex.
  Its exit codes become `diadem-failed` (1 station, 8 layout not confirmed), `bad-run-folder` (2 not a local
  folder, 4 not a convertible finished run), `root-in-run` (3), `diadem-unavailable` (5, 6) and `diadem-busy`
  (7, including a DIAdem whose Data Portal is not empty). Every other call goes to one long-lived
  `tools\diadem-agent.ps1` child: 64-bit PowerShell, `DIAdem.ToCommand` through `tools\drs-entry.ps1`, and
  `ScriptStart` of `diadem\agent-bridge.vbs`, which runs the open review's own user commands
  (`DrsSetCursor`, `DrsStepFrame`, `DrsStepMarker`, `DrsStepGap`, `DrsStepDett`, `DrsStepVisa`,
  `DrsAddStationMarker`, `DrsRemoveStationMarker`). Before its first DIAdem contact the child runs the support
  preflight of `tools\open-review.ps1` ([[DRS-REQ-019]], `diadem-support.json` through `tools\drs-entry.mjs`): no
  registered 64-bit DIAdem, or one that a release `diadem-support.json` does not list, is `diadem-unavailable`
  without contacting DIAdem. The child holds the launch mutex for each call, never starts
  DIAdem (no DIAdem is `absent`), refuses more than one DIAdem or a locked interface with `diadem-busy`, and never
  saves or closes anything. Text crosses as hex of its UTF-16 code units (a surrogate pair as its two units) and
  instants as their IEEE 754 bits, so values are exact.
- **What it checks.** After every command the bridge reads what VIEW shows: the review's `run.tdms`, the caption's
  shown row, that the caption finished at the cursor, the picture's file name, each group's row count, and the
  FC-INDEX counts and first rows at the shown frame. The driver checks them against `run.tdms` as DIAdem loaded it
  and returns that file's state at DIAdem's own cursor; a disagreement is `diadem-mismatch`, never repaired.
  A step's row must be in its group, at the cursor, match its filter and lie in its direction; a boundary
  (`step-boundary`) leaves the cursor where it was. A DETT `vi` selector is resolved to the run's raw VI first; one
  that names no VI of the run is a boundary without calling DIAdem.
- **Opening.** An open review of the same run is reused; one of another run, or a sheet other than the DRS
  Review, is `not-review-layout`, as is any later command once DIAdem no longer shows the run's review.
  Without `instantS` or `markerId`, `open` sets the cursor to the default instant 0, as the stub does; like every
  cursor set, this clears the review's step selection, so a tied-marker step does not carry over. P6: with one of
  them the cursor is set there. The cursor must read back exactly.
- **Station markers ([[ADR-0008]]).** `marker.add` and `marker.remove` run the review's own edit, which writes only
  the station sidecar through `tools\station-marker.mjs`, converts the run again and reopens the review at the
  cursor. Labels DIAdem cannot read are refused (`label-unreadable`) and ids that are not one station marker
  (`station-marker-not-found`) before DIAdem is called. Every command first checks that the sidecar's station
  markers are the ones of the `run.tdms` that DIAdem shows: the same ids, and each time to the nanosecond (the
  converter and the check share `t0 + round(instantMs × 10⁶)` ns, and a TDMS timestamp round-trips its nanoseconds
  exactly), in the same row order: by time, ties in sidecar order, as the converter orders them. A sidecar changed
  outside the review, even a marker moved by 500 ns or two markers at one instant swapped, is `review-stale`; `cursor.set`
  and `cursor.step` refuse it before resolving a selector or calling DIAdem, so the cursor and the step selection
  stay as they were. Capture and DETT markers are read-only. The run folder is never written.
- **REPORT.** `report.cursor` and `report.clip` run `DrsReportCursor` and `DrsReportClip` of `diadem\report.vbs`
  (slice B1, E5 and P7) in the review through the bridge. B1 renders the pages in DIAdem REPORT and publishes one PDF
  in the station run's `reports` folder; the result is its full `path` (redacted like every path), `pageCount`,
  `rendered: true`, `acceptance: false` and B1's `elapsedMs`. The driver resolves the clip's selectors to Markers
  rows as the stub does and sends a selector that names no marker as row 0, so B1 refuses it. Each
  `[DRS-REPORT:<code>]` refusal of B1 is an `AgentError` with that code and B1's message (redacted into `detail`);
  the bridge finds the marker anywhere in the error text and drops the words DIAdem puts before an error raised in a
  registered user command;
  a refusal code that is not B1's is `diadem-failed`. After the report the driver checks the readout, that the
  cursor did not move, and that the PDF exists in the station run's `reports` folder; otherwise `diadem-mismatch`.
  The stub report is never used for them.
- **No fallback.** Off Windows, without a registered 64-bit `DIAdem.ToCommand`, or where PowerShell cannot start,
  every command fails with `diadem-unavailable`; the stub is never used instead. The driver prints and logs
  nothing; the shared agent audits each command as for the stub. `drs-agent` loads the driver module only for
  `--driver=diadem`.
- **Deadlines.** Every automation call has a deadline: 120 s for each call of `open` (including
  `tools\open-review.ps1`), 600 s for a `report.clip` (200 pages measured at about 5 min), and 60 s
  for every other call, `report.cursor` included. Past it the command fails with `diadem-timeout`, the PowerShell child is killed and the next
  call starts a new one. DIAdem may still run the stopped command, so the driver's automation remembers it: after a
  call or an `open` killed at its deadline, or an agent child that ended with a request unanswered or answered it with a line that is not JSON, the next call or
  `open` is refused once with `diadem-busy` before anything is spawned or written, so the user inspects DIAdem; the call
  after it proceeds. That is one refusal however many calls stopped before it. A spawn that never started, an idle
  child's exit or an answered error sets nothing. Malformed or unsolicited output puts the child out of step, so it is
  dropped and killed (busy once only if a request was in flight). One `diademDriverFactory` shares its automation across the review
  sessions it creates, so the refusal survives a new session, but not a restart of the Node.js process: after a
  restart, inspecting DIAdem is the operator's responsibility. `tools\diadem-agent.ps1` also refuses an abandoned launch
  mutex once ("A previous DRS launch or agent call stopped unexpectedly. Inspect DIAdem before retrying; no command
  was sent."), as `tools\open-review.ps1` does, but that is a secondary check: Windows destroys a named mutex when its
  last handle closes, so a killed child that held the only handle leaves nothing abandoned.

| Code | Cause |
| --- | --- |
| `diadem-unavailable` | no 64-bit DIAdem automation on this host |
| `diadem-busy` | another DIAdem, a launch in progress, a locked interface, or the first call after a stopped one |
| `diadem-failed` | the automation or a review command failed; see the DIAdem window |
| `diadem-timeout` | an automation call outlived its deadline; the child was stopped and the next call is refused once as `diadem-busy` |
| `not-review-layout` | DIAdem does not show this run's DRS Review |
| `diadem-mismatch` | VIEW's cursor, picture or E1 counts disagree with `run.tdms` |
| `review-stale` | the station sidecar changed outside the open review |

The report codes of `diadem/report.vbs` are listed with the commands above.

E4's two-run comparison (`tools\open-review.ps1 -CompareRunFolder`, [[ADR-0019]] decision 7, #86) is not an E7
command. While a review compares two runs, the driver moves run A's cursor and reads run A's state; a station
marker edit is refused, with the review's message naming the comparison.


## Host-free validation and baseline addition

`test/agent.test.mjs` checks known answers, RFC 4231 HMAC output, privacy including errors,
operator reveal/revoke, marker boundaries, station I/O failures and unchanged input bytes.
It checks the stub's reports against `diadem/report.vbs`: names and `-N` suffixes, page rows, `#N` selectors
and every refusal, with its codes equal to those `report.vbs` raises. Its synthetic 200-page clip over 2,048 markers
(and a 2,048-frame clip refused as `clip-too-long` before any page) runs the real producer and store in a
64 MiB-heap Node child, with an allocation-sensitive marker-copy guard that stops the old
amplification before heap exhaustion; it checks every output page, trace and marker.
Regressions also check lazy page protection, awaited writes, write/close failures and
ownership-safe cleanup when a report path has been replaced or renamed away, also a reports folder replaced by a file (`report-target`).
`test/agent-stdio.test.mjs` checks real Node CLI/MCP subprocesses, protocol-only stdout,
same-command parity, malformed/oversized input and transport failures.
`test/agent-diadem-driver.test.mjs` runs the DIAdem driver against a scripted fake of the automation route that
records every call: P6, every step kind and direction against the stub's answers, station marker edits in the
sidecar only, refusals (no DIAdem, each `tools\open-review.ps1` exit code, automation failure, another sheet or run, mismatch,
stale sidecar including a 500 ns move or two tied markers swapped and before any cursor call, unknown id,
unreadable label), the REPORT wiring (B1's result, the clip's
rows and deadline, every B1 refusal code and message, a moved cursor or a PDF outside `reports`), exact marker nanoseconds through
converter, `run.tdms` and reader, deadlines and the one `diadem-busy` refusal after a timeout or a lost child (also
in a second session of the same factory, not after an idle exit), a superseded child's late exit or line, UTF-16 code units in the hex
transport, the PowerShell child protocol and `--driver` selection, with unchanged run folder bytes. On Windows it
also runs the real `tools\diadem-agent.ps1` on the DIAdem stand-ins: one JSON line per request, exact doubles,
`absent`, `diadem-busy`, an abandoned mutex refused once as `diadem-busy` without DIAdem contact before the next call proceeds, a child killed at its deadline as the mutex's only holder followed by one `diadem-busy` refusal without contact and then a run, and the support preflight refusing without DIAdem contact.
On Windows, `test/review-steps.test.mjs` also runs `diadem/agent-bridge.vbs` on the VBScript stand-ins of
`test/review-steps.wsf`: every step kind lands where the stub's does, the readout matches run.tdms, and each refusal
carries its agent error code.
Only the existing synthetic generator is used; no operator/customer captures are read.

**Exact A7 addition:** `test/approvals/agent-stub-transcript.approved.json`, produced by
`test/agent-approvals.test.mjs`: all eight commands and all step kinds, known FC-INDEX ties,
redacted state/arguments, station edits, non-rendered report metadata and one invalid command. Its two report
paths show the deterministic `stub-<name>.json` names of `diadem/report.vbs` (before B1 they were random).
The synthetic-only test salt/id generator is deterministic; production uses random values.
Only the two open path fields and generated report path fields receive the [[ADR-0020]]
`<work>`, `<station>` and `run-<uuid>` placeholders. No arbitrary strings/whole-output regex
are masked. Latencies are asserted in tests, not normalized into an approval.

Read the **entire** `.received.json` before deliberate local promotion:
`npm run approve -- agent-stub-transcript`. Tests never update approved files.
No A1–A6 baseline is changed, no received/capture/log/report file is committed, and
an A7 match does not mark [[DRS-REQ-023]] or laptop acceptance passed.

---

Generated from [docs/agent-api.md](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/docs/agent-api.md) on `develop`. Edit the source in the repository, not this page.

