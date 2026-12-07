# diadem-reviewer-station — Test Plan (part 2 of 3)

| ID | Requirement | Level | Approach |
| --- | --- | --- | --- |
| [[T-023]] | [[DRS-REQ-023]] | Unit, and laptop | The Node test checks [[ADR-0019]] decision 3's correlation channels on a synthetic run with known answers and on a run without traces. For a written frame 166.6669921875 ms after `startMs` and a marker at `instantMs` 166.666992 (both 166,666,992 ns after `T0`), assert their `Time_s` values are equal and the frame's `MarkerCount` counts the marker. At exactly another written frame's instant, assert a DETT event and an I/O Trace call are each counted in that frame's window. For two written frames at one instant with a DETT event, an I/O Trace call and a marker in their interval, assert only the later frame counts them, the earlier frame's three counts and three first rows are 0, and both frames have the same `NextWrittenRow`. For each of `DettEvents`, `VisaCalls` and `Markers`, assert the sum of counts over written rows equals the number of that group's rows at or after the first written instant. For every row of `DettEvents`, `VisaCalls` and `Markers`, assert the last `Frames` row with `Time_s` at most that row's `Time_s` has a `ShownRow` equal to the written row whose window contains it; before the first written frame, `ShownRow` is 0 (and if no packet precedes the row, no frame is shown). Across all groups, assert `Time_s` order equals instant order, ties included. Against the host-free stub, script each E7 command on synthetic inputs with a gap, an unwritten frame, two markers, DETT events of two types and NI I/O Trace calls; assert its known answer and that no unrevealed name appears in output or the local log (#35). Separately, on the laptop, check P1 to P7 and E1 to E5 using authorized real data, a genuine second capture for E4 and station-side marker actions; time E6 over 100 steps with E1 shown. For native E7, Copilot CLI answers this fixed task list using only E7: step to the slowest VISA call, read the frame and E1 list there, add a station marker, and make the E5 report; record the verdict and check transcript redaction (#35). Unavailable native cases stay outstanding, not passed. The Node part also compares the correlation channels of the synthetic run, read back as canonical JSON, with an approved baseline (approval check A3, harness #39). |
| [[T-024]] | [[DRS-REQ-024]] | Unit, and laptop | Run the trace check (`src/trace-check.mjs`) on synthetic runs (`test/trace-check.test.mjs`). For each trace refusal fixture of [[T-008]], [[T-009]] and [[T-012]] (two files of each kind, `NITraces` that is not a folder, a `.det` that is not a trace or over the input limit, a `.txt` without its `.det`, a renumbered row, a row 2 µs late, a time that is not a time of day, a malformed row, a pair whose offset changes, a pair over 12 hours, an ambiguous pair offset, a pair export that starts at 00:00:00, XML and CSV exports with no UTC offset, an XML that is not XML, calls over 12 hours, and traces too long for the `Uniform` group), assert that `convertRun` refuses it and that the check gives `fail` with that code as `reason`, and no `no-traces` finding beside it. For each run `convertRun` accepts (pairs at +01:00, -05:00 and +12:00, with and without an I/O Trace XML, CSV or `.nitrace`; a `.det` alone; a `.nitrace` alone; no traces; an empty `NITraces`), assert `pass` or the expected `warn` findings, and assert every field of one result. Assert that an agreeing expected offset passes and a differing one fails with `utc-offset-mismatch`, and that a trace with no events or calls, or wholly before or after the capture, fails while one more than 2 s beyond either end warns and one exactly 2 s beyond does not; assert that an I/O Trace export of exactly 1000 calls, NI I/O Trace's default Call history depth (NI I/O Trace help, Capture Options), whose first call is more than 2 s after the capture start warns `iotrace-history-depth`, while 999 or 1001 calls starting as late, or 1000 starting within 2 s, give no such finding; assert that a `capture.json` without a duration warns, that a `Uniform` refusal from the run's own samples gives no finding, and that a folder that is not a run is refused without its path. Each case asserts the run folder's tree digest unchanged and nothing written beside it. Run `tools/check-traces.ps1` with LBA's exact command line (`powershell.exe` on Windows, `pwsh` elsewhere) and DIAdem stubbed with no registration, so that a detection would fail the case (`test/check-traces.test.mjs`): for each argument refusal of `open-review.ps1` that applies, each malformed or out-of-range `-ExpectUtcOffset`, a folder that is not a run, a run without `capture.json` or with one that is not JSON, Node.js not on `PATH` and each missing station file, assert its code, one line on stderr and empty stdout; for a run with no traces, a `.nitrace` alone, and an XML without a pair, and `-ExpectUtcOffset` given as `-05:00`, `-ExpectUtcOffset:-09:30` and `-12:00`, assert exit 0 and one ASCII JSON line; in every case assert the fixture tree unchanged and no DIAdem call. On the laptop, run the check once on an authorized real capture, hashing every run-folder file before and after, and record only the verdict, the finding ids and levels and the counts, privately. |
| [[T-025]] | [[DRS-REQ-025]] | Unit, and repository | Feed the gate mocked status lists (`test/native-evidence-gate.test.mjs`): assert that `success` with a verdict on both `drs/A5` and `drs/A6` on the commit passes, and that each of these fails with one line per context naming the cause and the fix: both missing, only one, `failure`, `error`, `pending`, posted by a bot, `success` without a verdict, both only on the parent commit, only the self-test contexts, a newer failure over an older success, and a status API that cannot be read. Assert that the description guard refuses a path, a file name, a run id, a name, a link and free text, that a payload with another context, state or link is refused, and that only the latest failed gate run per event and branch is re-run, ignoring a run that skipped its job. With a temporary git repository and tiny synthetic JSON files and PNG images (`test/native-evidence.test.mjs`), assert that the poster refuses a HEAD other than the claimed commit, an uncommitted or untracked file, evidence inside a working tree, received files older than the checkout, a real post from CI, and an A6 record that is missing, lists other images or names another SHA-256, and that it posts nothing then; assert the A5 and A6 verdicts and counts, that a dry run prints the statuses and posts nothing, and that a post sends only the statuses and re-runs the failed gate. Assert that `tools/package_release.py` refuses a commit that fails the gate before creating any output, and calls the gate on the exact commit (`tests/test_package_release.py`). On the pull request, the `native-evidence-self-test` label runs the gate on the head with `drs/self-test/A5` and `drs/self-test/A6`: record it failing without them, failing with one or with a `failure`, passing with both, and failing on a new head that has none. Assert that the `main` ruleset requires `native-evidence`. The real contexts are first posted by the laptop run of A5 and A6 (FC-LAYOUT, #55). |


The [[T-021]] selector uses NI's documented [channel-table context menu](https://www.ni.com/docs/en-US/bundle/diadem/page/contextmenu/objects/contextmenu_objects_imenupoint.htm) and [ActiveRow](https://www.ni.com/docs/en-US/bundle/diadem/page/scriptview/properties/view_property_activerow_itochanneltableint.htm). Highlighting a cell alone is not the activation gesture; no chart cursor needs to move.


### [[T-015]] operator trial

1. Convert the authorized finished capture with `drs-convert <runFolder>
   --station-root <dir>`, outside the original capture. From the repository root
   in a laptop PowerShell, run `.\tools\open-review.ps1 -Tdms <converted run.tdms>`,
   the developer route of the station's entry; it checks the DIAdem release against
   `diadem-support.json` before DIAdem contact, as the LBA route does.
   Missing or blank `-Tdms` is refused before generation or DIAdem contact.
   If DIAdem is already open, use `-UseOpenDIAdem` only when
   you intend to switch to the review sheet and there are no loaded channels
   (NI's `EXAMPLE` data shown at DIAdem start counts). Proceed only when it prints
   `DRS Review opened`; any other ending, or a DIAdem error dialog, is a launch
   failure. A launch failure exits with a code from the table under [[DRS-REQ-018]] and
   one line of cause and fix hint. A run whose header is refused (not a DRS run, or its capture folder
   is missing) is never loaded; a failure after loading removes the groups, root
   properties and `DRS Review` sheet that the attempt added and restores prior
   root-property values and the previous VIEW cursor callback list, including
   failures after event registration. NI documents
   [`OnCursorChanged`](https://www.ni.com/docs/en-US/bundle/diadem/page/scriptview/events/view_events_cursorchanged.htm)
   as a read/write string property. An incomplete rollback is reported with the original
   failure: stop and inspect it rather than retrying blindly. To measure launch time, use
   `Measure-Command { .\tools\open-review.ps1 -Tdms <converted run.tdms> }`
   (with the same switch if appropriate). This is VIEW setup time, **not**
   a Benchmark Actor capture time.

   For retests after editing registered user commands, establish that the new
   code is loaded; a file edit alone is not proof. NI documents
   [`ScriptCmdReset`](https://www.ni.com/docs/en-US/bundle/diadem/page/comoff/scriptcmdreset.htm)
   as an end-of-script restart that reinitializes all script-global variables
   and user commands and deletes variables created with `GlobalDim`. Use it
   only with explicit operator permission covering that script-engine state.
   Permission to reset DRS-owned Data Portal groups does not cover this wider
   effect. The launcher does not reset the engine automatically.

2. If the verified real review is already open, **do not relaunch**. Do not run
   `check-synthetic.vbs` or generate invented input for this trial.
   In **DRS Review**, move the free crosshair in any populated plot. The resource,
   disk, GPU, DETT, VISA and marker plots share seconds from the run start. Use
   `DrsZoomAll` in SCRIPT with bounds derived from the actual frame times to
   zoom all six together. Compare the visible graphic, caption and event table
   with the original recorded images and channel values:

   | Cursor position | Expected graphic and caption |
   | --- | --- |
   | Before the first written frame | No picture; the first written frame is still ahead. |
   | At a written frame's recorded instant | The latest written frame at that instant; zero cursor distance. |
   | Between two distinct written instants, nearer the later one | The earlier causal picture remains; the nearer frame is still in the future. |
   | At an actual unwritten packet | The preceding written picture remains; the caption identifies the unwritten nearest packet. |
   | After the last packet | The last written picture remains; the caption identifies the past-end position. |

   If the capture contains no unwritten packet, report that check as **not
   exercised**, not passed. Do not inject a packet, remove a real image or
   relabel another condition to fill the case. The replay can establish the
   applicable cases without completing full [[T-015]].
3. Set all plot bounds to the full recorded span with `DrsZoomAll`, then in
   SCRIPT run `Call DrsTimeCursorSteps()`. It alternates between the first and
   last written frames for 100 steps and measures from setting X through the
   callback and `View.Refresh()` (DIAdem stopwatch 49), and reports the median
   and maximum in ms in the DIAdem logfile. This is not a monitor scan-out
   measurement. Missing callbacks or missing PNGs are failures, not samples.
   Offline, `cscript //nologo test\review-cursor.wsf` checks the **same** cursor
   row selection but does not verify rendering or performance.
4. Keep the finished-capture replay separate from the fresh Actor-to-picture
   trial (#50). With explicit recording approval and no customer data or
   secrets visible, start a genuine Benchmark Actor capture. Start the elapsed
   measurement at Actor run start, convert and open that capture, and stop at
   the first visually verified correct picture. If either endpoint cannot be
   observed, record the step as blocked. Do not substitute replay, conversion,
   launcher or cursor latency for this measurement.
5. Record only verdict and aggregate timings for the run; never export paths,
   screenshots, logs, capture IDs, traces or hardware names. Keep free-text
   feedback local until sanitized. For each of **launch**, **SCRIPT**, **VIEW**,
   and **Actor to VIEW**, record *unassisted / needed help / blocked* plus one
   improvement. Link it to the relevant draft in
   [ecosystem #74](https://github.com/svelderrainruiz/ecosystem/issues/74);
   retest the changed step before promoting the draft to a release requirement.

---

Generated from [docs/testing/test-plan.md](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/docs/testing/test-plan.md) on `develop`. Edit the source in the repository, not this page.

