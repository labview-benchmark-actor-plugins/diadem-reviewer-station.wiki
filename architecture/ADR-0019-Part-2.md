# ADR-0019: The frame correlator in DIAdem (part 2 of 2)

6. **Reports (E5, P7; #55).** `diadem/report.vbs` makes both reports as PDF
   files exported from DIAdem REPORT, one page at a time, under
   `<stationRoot>\run-<uuid>\reports\`. The review's context menu has
   **Report at cursor** and **Report clip between two markers...**, and the
   functions `DrsReportCursor`, `DrsReportClip(fromRow, toRow)` and
   `DrsReportClipByIds(fromId, toId)` return the path, the page count and the
   elapsed ms, so the E7 DIAdem driver calls the same code. A refusal raises
   an error whose text starts `[DRS-REPORT:<code>]` and saves nothing.
   - **Page.** The instant, the frame shown there (or for a P7 page, its own
     written frame, also one of several written at the same instant) and its
     picture, every `Resources` and `Gpu` curve's value with its unit and
     sample instant, and that frame's interval and E1 trace (counts, first VI
     and first call) with up to 8 rows each of the DETT events, I/O Trace
     calls and markers of its window, then how many more there are. Each
     missing state is stated on the page, not left out: no written frame yet,
     a picture missing from the capture folder, a curve not sampled (before
     the first sample, after the last or NaN), a trace input not in the run,
     an empty window. Text from the run is shown as text, never evaluated by
     DIAdem.
   - **Dense pages.** Every line is on the page; none is left out. The
     lines go beside the picture at 1.5 % of the page height; when they do
     not fit, also below the picture, at 1.5 %, 1.25 % and then 1 %, and
     then in two columns beside the picture at 1 %. A line too long for its
     column goes on in the next lines; when no layout holds the wrapped
     lines, each long line is cut to one line ending in `...`. 1 % (about
     6 pt on the letter landscape page DIAdem 2026 exported on the laptop)
     is the smallest size: a page that still does not fit is refused
     (`report-too-dense`), for E5 and for any P7 page, and nothing is saved.
   - **Line width.** Every line but the title is in Courier New (installed
     on every Windows), so its width is bounded, not averaged: a UTF-16 code
     unit below U+1100 counts 0.6 em, Courier New's fixed advance; every code
     unit from U+1100 up counts 1.2 em. That holds every East Asian Wide and
     Fullwidth block of the BMP, both halves of a surrogate pair and glyphs
     from a fallback font, so a width is never under-estimated; a few narrow
     characters above U+1100 (such as `…` or `→`) are counted wide, which
     costs only room. Wrapping and the
     `...` cut both use these bounds, and read a line only as far as its
     column's rows hold, so a text of any length (a DETT event detail has no
     limit) costs at most a column of lines. A text size is a percentage of the page
     height, so a column's width in em is its width in percent of the page
     width divided by size × height/width. DRS sets each report sheet's own
     orientation to landscape and reads that sheet's height/width ratio from
     DIAdem; it does not set the paper size, which DIAdem sets only for all
     of REPORT, the operator's setting.
   - **Clip ends.** Any two rows of the `Markers` group, LBA's or station
     markers, by row (1-based, as the Data Portal shows them) or by marker id.
     In the context menu a row is entered as `#` followed by digits only
     (`#3`), and any other input is an id; a marker whose id itself starts
     with `#` is chosen by its row. An id must match exactly one marker: an
     id that two or more markers share is refused as ambiguous
     (`marker-not-found`), and the operator chooses by row.
     The first marker must be the earlier: the clip is the closed interval
     from its instant to the second's, so a written frame at either marker is
     in it, and each written frame in it, tied frames included, gets its own
     page in time order. The same marker twice (`clip-same-marker`), a first
     marker after the second (`clip-order`), a marker that is not in the run
     (`marker-not-found`, also for an empty id, which LBA markers written
     without an id have), a run without markers (`no-markers`, by row or by
     id) and two
     markers with no written frame between them (`empty-clip`) are refused.
   - **Page limit.** A clip has at most 200 pages; more written frames are
     refused (`clip-too-long`) before any page is made. DIAdem builds and
     exports each page while the review waits: on the laptop's real run a
     clip took about 1.5 s per page (#55), so 200 pages keep DIAdem busy for
     about 5 minutes and give a PDF of about 40 MB. The operator chooses
     closer markers for a longer stretch.
   - **Files.** The name comes from the instants: `cursor-at-+S.SSSSSSs.pdf`
     and `clip-+S.SSSSSSs-to-+S.SSSSSSs.pdf`. A taken name gets `-2` up to
     `-99`, then the report is refused (`report-exists`); a file is never
     replaced, as the PDF is written under a new temporary name
     (`~partial-<name>-<token>.pdf`, the token 12 hex digits from a random
     GUID made by Windows, not from the clock, or the next free name, so a
     partial file left by a report that stopped is never appended to) and
     moved to its name only when every page is in it. The reports folder is
     checked again, creating nothing, against the same run folder before
     every page's export, before the publish and before the removal of the
     unfinished file (as [[T-014]].1 asks of the converter): a refusal there is
     `report-target` and names the unfinished file it left. After every
     export the unfinished file must exist (else `report-failed`, naming the
     page), and its size and last-written time are recorded. One test decides
     ownership: the file exists with the recorded size and last-written time.
     Before every export after the first and before the publish, after the
     folder's check, the file must still be owned, else `report-target`: it
     changed or disappeared, and nothing is exported or published (an empty
     folder put in place of `reports` passes the folder's check, but would
     otherwise get the later pages alone). The file is removed only while the
     folder passes its check and the file is owned; otherwise it is left and
     named. The window between a check and DIAdem's own write cannot be closed
     from VBScript. A reports folder that cannot be created (a file of that
     name, or a run folder that denies it) is `report-target`. The reports
     folder must be in
     the station's folder for the run (`report-target`): never in a
     `captures\run-*` folder, in the LBA run folder, in any folder holding an
     LBA run file (or a `run-<uuid>` folder holding `NITraces`, by its long
     name when the path gives an 8.3 short name), in any `NITraces` folder,
     in the target of a `NITraces` link or junction (in a folder above it, or
     `%USERPROFILE%\NITraces`, resolved with Node.js because VBScript cannot
     read a junction's target), or through a link or junction ([[DRS-REQ-014]]). The report
     only reads `run.tdms` and the capture's pictures. A review DRS did not
     open (`not-drs-review`), a cursor without a position (`no-cursor`), a
     `DRS Report` sheet already in REPORT (`report-busy`) and a failed export
     (`report-failed`) are refused too; the operator's REPORT sheets are left
     as they were. Every page is exported with `Append` TRUE: on the laptop's
     DIAdem 2026 an export with `Append` FALSE wrote no file (#55).


7. **Compare runs (E4; #86).** `tools\open-review.ps1 -RunFolder <A>
   -CompareRunFolder <B>` converts both runs and opens run A's review with
   run B beside it. The anchor follows [[ADR-0009]] decision 2:
   - `-AnchorRunClose <n>`: the `n`-th DETT run-close event (type 26) in
     time order, `n` = 1 by default; or
   - `-AnchorMarker <id or label>`: one row of `Markers`, a capture or a
     station marker, matched first by exact id, then by exact label.
   - Node finds both anchors before DIAdem is contacted. A run without the
     anchor (no DETT input, fewer than `n` run-close events, no such marker)
     or with two matching markers is refused with exit code 4 and its
     reason; it is never aligned anyway. Two anchors, `n` < 1, a run
     compared with itself (also through a junction or link), or two runs
     with the same folder name or one station copy (through a junction or
     link under the station root, including a link to a missing folder) is
     exit code 2. Both runs are checked before
     either is converted.
   - **Alignment.** `diadem/compare.vbs` loads run B's `Frames` group into
     the review as `DRS Compare run B` and adds to each run's `Frames` a new
     channel `AlignedTime_s` = `Time_s` − that run's anchor, with DIAdem's
     `ChnOffset` (free offset). `Time_s` is not changed. This is the manual
     offset of DIAdem's synchronization: its dialog (`ChnResample…`)
     resamples the channels onto one new time channel, which would replace
     the frame rows and cannot carry the text `Image` channel.
   - **View.** The cursor stays run A's `Time_s`; the aligned instant is
     `u` = cursor − run A's anchor. Each run shows the last written frame at
     or before it (decision 4). Run A's frame is the review's own lookup on
     `Time_s` at the cursor, so its text and picture agree. Run B's frames
     are moved onto run A's time in whole nanoseconds, `(ns(t) − ns(anchor
     B) + ns(anchor A)) / 1e9` with `ns(v) = floor(v·1e9 + 0.5)`, and then
     looked up the same way. Frames of both runs at the same offset from
     their anchors are then shown at the same cursors; floating-point
     subtraction would split such ties. Run B has its own picture and text
     areas, beside run A's. The text names the anchor, both anchor instants and the offset,
     and each run's state: its frame (index and aligned instant), `before its
     first frame` or `after its last frame`; run B's picture is empty in the
     last two. Run A's own areas keep the review's frame at the cursor.
   - Station markers are not edited while two runs are compared, and the E7
     agent drives a single review only.


## Consequences

- Correlation is computed in Node and tested without DIAdem.
- DIAdem only looks values up.
- E4 and E5 use DIAdem's own synchronization and REPORT ([[ADR-0009]]). E4
  takes the manual-offset part of the synchronization, `ChnOffset` into a
  new channel (decision 7).
- Each station marker edit costs one conversion and one reload.
- A change to decision 3 changes approval check A3's baseline in the same PR, and the PR names it.
- From FC-INDEX on, the `Time_s` of frames, resources, GPU and markers can move by up to about 0.5 ns. Approval baselines A1 and A3 record the new values, and the FC-INDEX PR names them.
- Approval check A7 records the E7 transcript on the synthetic run (#35).


## Alternatives

- **Compute everything in VBS at each cursor event.** Rejected: it scans the
  trace groups on every step, and it can only be tested on the laptop.
- **Keep LBA's webview and only link to DIAdem.** Rejected: the webview has no
  DETT, NI I/O Trace, DataFinder or REPORT, and its curves share one normalized
  axis ([[ADR-0006]]).

---

Generated from [docs/architecture/adr/ADR-0019-frame-correlator-in-diadem.md](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/docs/architecture/adr/ADR-0019-frame-correlator-in-diadem.md) on `develop`. Edit the source in the repository, not this page.

