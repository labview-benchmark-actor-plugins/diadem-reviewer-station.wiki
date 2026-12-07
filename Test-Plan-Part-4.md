# diadem-reviewer-station — Test Plan (part 4 of 5)

| ID | Requirement | Level | Approach |
| --- | --- | --- | --- |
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
   For E6 ([[T-023]], #48), with E1 shown, open the review and, before any step or
   cursor move, run
   `Call ScriptStart("<station>\diadem\time-steps.vbs", "DrsTimeMenuSteps")`,
   which also leaves its report in the global variable `DrsTimeStepsReport`; it
   refuses a review already stepped, or with its cursor moved, even back. Its
   first sample is the review's first step after it opened, a frame step from
   where the open left the cursor, reported apart; nothing is read or listed
   before it, and caches are not warmed. It then takes 20 steps of each event
   kind from the first written frame: marker, gap, DETT through the run's
   rarest event type and VI at two or more times, and VISA through calls slower
   than the run's 95th percentile duration (reading the run for these filters
   is timed apart, and the report names them by type, count and threshold, with
   no VI name or path). Frame steps then fill the 100 steps that moved the
   cursor. Only a step that finds no row turns the direction. Each kind's first
   step includes making its list of rows, once per review open and filter, and
   is reported apart. A step to a row tied with the cursor's time leaves the
   cursor where it is, and a step at a boundary finds no row: both are
   reported apart, as stationary and boundary steps, and are not E6 samples.
   The moves that showed another frame, a new picture, are also reported
   apart. A kind with fewer than two distinct times to go to has no E6
   samples; 20 of its boundary steps are timed instead, so a step that searches
   its whole list and finds nothing is timed. Each kind's start puts the cursor
   at the first written frame and redraws VIEW whole, untimed, and processes
   the message queue before its first sample starts. Each step is its own call
   into the review's user commands, as from the context menu, and each sample
   runs from the step until VIEW has drawn the cursor, picture and text box it
   changed (`ProcessMessages`). A loop inside `review.vbs` would end its samples
   before VIEW draws: on the laptop's real run it gave about 13 ms against
   about 85 ms with the drawing (#77). It also times 20 callbacks without a
   redraw, to separate the review's own work from VIEW's drawing, and returns
   the cursor where the review opened it. It writes, overall and per kind, the
   count, median and maximum in ms of the moves, the moves to a new picture,
   and the stationary and boundary steps, to the DIAdem logfile. The limit is a
   median of at most 1000 ms and a maximum of at most 2000 ms; the operator
   gives the verdict. A callback that did not finish at the cursor is a
   failure, not a sample. Every sample counts toward the maximum, the first
   included, whatever it waits for: a list being made, the disk that holds the
   run waking up, or anything else. None is excluded. The review runs on the
   run as it is stored, on the capture drive, with no power setting changed,
   and the timing itself warms no cache: nothing is read or listed before the
   first sample. Reads outside the review, such as a hash check of the run's
   files, are recorded with their time. A second run starts the script at least
   35 s after the review opened again, with no disk access meanwhile, so that
   its first sample is the step after an idle wait. The native evidence names
   the drive type and gives that idle-wake result. On the laptop, a USB disk
   that had spun down after 30 s idle took about 3.3 to 3.5 s for its first
   read, against 23 to 45 ms awake (#81).
   E6 measured at
   7ec59629ca1cb62365894d58cddd96e8c6ecfd276f60c5c52b4396016d753b91
   on the laptop's real run, held on an external USB hard disk with a 30 s
   Windows idle timeout (#81); verdict pending FC-AT (operator). Each run made
   100 moves, 0 stationary steps and 23 boundary steps (max 2.8 ms).
   - Run 1, cold, with the script started right after the review opened: median
     71.9 ms, max 100.8 ms, and a first sample of 100.8 ms. The run's files had
     been read 1 minute before run 1 started, for the hash check.
   - Run 2, started 45 s after the review opened again: median 71.0 ms, max
     1198.3 ms (one gap move; every other kind's max was at most 90.8 ms), and
     a first sample after the idle wait of 69.1 ms. The run's files had been
     read 2 minutes before run 2 started, for the hash check, so whether that
     step read the disk is not established.
   - Every kind's first step took at most 100.8 ms; for the marker, gap, DETT
     and VISA kinds it includes making the list. Lists were made from 982
     frames, 300 DETT events, 1,000 VISA calls and 0 markers, with every
     channel that has rows, the VI included, read in one block.

   | Kind | First step, run 1 / run 2 (ms) | Moves per run | Median over moves, run 1 / run 2 (ms) | Max over moves, run 1 / run 2 (ms) |
   | --- | --- | --- | --- | --- |
   | frame | 100.8 / 69.1 | 40 | 70.1 / 68.8 | 100.8 / 80.6 |
   | marker | 0 markers: 20 boundary steps, first 1.2 / 1.3 ms, max 2.8 / 1.3 ms | 0 | none | none |
   | gap (7 of 982 frames) | 78.9 / 67.2 | 20 | 71.7 / 70.0 | 78.9 / 1198.3 |
   | DETT, type 25 and one VI (75 of 300 events) | 69.4 / 73.8 | 20 | 79.2 / 76.5 | 90.3 / 90.8 |
   | VISA, slower than 11.5 ms (46 of 1,000 calls) | 75.4 / 75.7 | 20 | 75.1 / 72.6 | 85.7 / 76.6 |

   The cause of the 1198.3 ms gap move is not established.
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

