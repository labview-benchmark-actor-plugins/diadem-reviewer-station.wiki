# diadem-reviewer-station — Test Plan (part 2 of 2)

| ID | Requirement | Level | Approach |
| --- | --- | --- | --- |
| [[T-023]] | [[DRS-REQ-023]] | Unit, and laptop | The Node test checks [[ADR-0019]] decision 3's correlation channels on a synthetic run with known answers and on a run without traces. For a written frame 166.6669921875 ms after `startMs` and a marker at `instantMs` 166.666992 (both 166,666,992 ns after `T0`), assert their `Time_s` values are equal and the frame's `MarkerCount` counts the marker. At exactly another written frame's instant, assert a DETT event and an I/O Trace call are each counted in that frame's window. For two written frames at one instant with a DETT event, an I/O Trace call and a marker in their interval, assert only the later frame counts them, the earlier frame's three counts and three first rows are 0, and both frames have the same `NextWrittenRow`. For each of `DettEvents`, `VisaCalls` and `Markers`, assert the sum of counts over written rows equals the number of that group's rows at or after the first written instant. For every row of `DettEvents`, `VisaCalls` and `Markers`, assert the last `Frames` row with `Time_s` at most that row's `Time_s` has a `ShownRow` equal to the written row whose window contains it; before the first written frame, `ShownRow` is 0 (and if no packet precedes the row, no frame is shown). Across all groups, assert `Time_s` order equals instant order, ties included. Against the host-free stub, script each E7 command on synthetic inputs with a gap, an unwritten frame, two markers, DETT events of two types and NI I/O Trace calls; assert its known answer and that no unrevealed name appears in output or the local log (#35). Separately, on the laptop, check P1 to P7 and E1 to E5 using authorized real data, a genuine second capture for E4 and station-side marker actions; time E6 over 100 steps with E1 shown. For native E7, Copilot CLI answers this fixed task list using only E7: step to the slowest VISA call, read the frame and E1 list there, add a station marker, and make the E5 report; record the verdict and check transcript redaction (#35). Unavailable native cases stay outstanding, not passed. The Node part also compares the correlation channels of the synthetic run, read back as canonical JSON, with an approved baseline (approval check A3, harness #39). |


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


## Approval checks (regression)

These checks compare outputs with reviewed baselines under [[ADR-0020]]. A1 to A4
and A7 use host-free synthetic fixtures; native A5 and A6 use authorized real data.
They supplement, not replace, acceptance tests or change requirement status.
A1, A2 and A4 are the Node harness (#39); A3 is FC-INDEX (#38); A5 and A6
come from the laptop layout work. The latter checks are planned, not CI tests.

| ID and baseline name | Output | Requirements guarded | Where it runs |
| --- | --- | --- | --- |
| A1 `convert-<case>.approved.json` | Each synthetic run in `test/convert.test.mjs`: `run.tdms` read back as canonical JSON, including file, group and channel properties, types, lengths and values. | [[DRS-REQ-005]], [[DRS-REQ-007]], [[DRS-REQ-010]], [[DRS-REQ-011]], [[DRS-REQ-012]], [[DRS-REQ-013]] | Node, CI (#39) |
| A2 `requirements-public.approved.json`, `requirements-local-private-unread.approved.json` | Both synthetic requirement fixtures' `requirements.tdms`, read back as canonical JSON with properties, types, lengths and values. | [[DRS-REQ-020]] | Node, CI (#39) |
| A3 `frames-correlation-<case>.approved.json` | Correlation channels and `interval_median_s` of each synthetic FC-INDEX case, read back from `run.tdms` as canonical JSON. | [[DRS-REQ-023]] | Node, CI (#38) |
| A4 `cli-drs-convert-*.approved.txt`, `cli-drs-requirements-*.approved.txt` | Each CLI's usage, one success summary and one line per refusal code reachable by the tests, with paths replaced by placeholders. | [[DRS-REQ-005]], [[DRS-REQ-008]], [[DRS-REQ-009]], [[DRS-REQ-014]], [[DRS-REQ-020]] | Node, CI (#39) |
| A5 `diadem-*.approved.json` on the laptop | Authorized real run's VIEW and REPORT state as JSON: sheets, areas, channels, cursor instant, `ShownRow`, E1 list and report fields. | [[DRS-REQ-015]], [[DRS-REQ-023]] | DIAdem laptop (layout work) |
| A6 screenshot baselines on the laptop | Screenshots of VIEW and the E5 report page for the authorized real run, compared with operator-approved screenshots. | [[DRS-REQ-015]], [[DRS-REQ-023]] | DIAdem laptop (layout and acceptance work) |
| A7 `agent-stub-transcript.approved.json` | E7 command transcript from `test/agent-approvals.test.mjs`: every command/step kind, exit code, cause and redacted JSON. `test/agent.test.mjs` and `test/agent-stdio.test.mjs` add known-answer, HMAC/leak, I/O/boundary and shared CLI/MCP checks. Stub JSON reports are not rendered NI REPORTs; see `docs/agent-api.md` for the exact baseline addition. | [[DRS-REQ-023]] | Node, CI (FC-AGENT-API, #44); no laptop acceptance claim |

Host-free JSON and text baselines are under `test/approvals/`; both A5 and A6
stay on the laptop outside the repository. A5 may export only its verdict and
tested code commit; A6 may additionally report size and pixel difference.
No real-derived baseline is committed ([[DRS-REQ-016]], [[ADR-0015]]). Release CI must
reject missing, failing or wrong-commit native evidence (#49); a passing Node
test is not a substitute.

---

Generated from [docs/testing/test-plan.md](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/docs/testing/test-plan.md) on `develop`. Edit the source in the repository, not this page.

