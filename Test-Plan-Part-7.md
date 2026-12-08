# diadem-reviewer-station — Test Plan (part 7 of 7)

## Approval checks (regression)

These checks compare outputs with reviewed baselines under [[ADR-0020]]. A1 to A4
and A7 use host-free synthetic fixtures; native A5 and A6 use authorized real data.
They supplement, not replace, acceptance tests or change requirement status.
A1, A2 and A4 are the Node harness (#39); A3 is FC-INDEX (#38); A5 and A6
are written on the laptop by `tools/native-evidence-produce.ps1` (#49). The latter checks are not CI
tests; CI reads only their verdicts (see [Native evidence statuses](#native-evidence-statuses)).

| ID and baseline name | Output | Requirements guarded | Where it runs |
| --- | --- | --- | --- |
| A1 `convert-<case>.approved.json` | Each synthetic run in `test/convert.test.mjs`: `run.tdms` read back as canonical JSON, including file, group and channel properties, types, lengths and values. | [[DRS-REQ-005]], [[DRS-REQ-007]], [[DRS-REQ-010]], [[DRS-REQ-011]], [[DRS-REQ-012]], [[DRS-REQ-013]] | Node, CI (#39) |
| A2 `requirements-public.approved.json`, `requirements-local-private-unread.approved.json` | Both synthetic requirement fixtures' `requirements.tdms`, read back as canonical JSON with properties, types, lengths and values. | [[DRS-REQ-020]] | Node, CI (#39) |
| A3 `frames-correlation-<case>.approved.json` | Correlation channels and `interval_median_s` of each synthetic FC-INDEX case, read back from `run.tdms` as canonical JSON. | [[DRS-REQ-023]] | Node, CI (#38) |
| A4 `cli-drs-convert-*.approved.txt`, `cli-drs-requirements-*.approved.txt` | Each CLI's usage, one success summary and one line per refusal code reachable by the tests, with paths replaced by placeholders. | [[DRS-REQ-005]], [[DRS-REQ-008]], [[DRS-REQ-009]], [[DRS-REQ-014]], [[DRS-REQ-020]] | Node, CI (#39) |
| A5 `diadem-*.approved.json` on the laptop | Authorized real run's VIEW and REPORT state as JSON: sheets, areas, channels, cursor instant, `ShownRow`, E1 list and report fields. | [[DRS-REQ-015]], [[DRS-REQ-023]] | DIAdem laptop (`tools/native-evidence-produce.ps1`) |
| A6 screenshot baselines on the laptop | Screenshots of VIEW and the E5 report page for the authorized real run, compared with operator-approved screenshots. | [[DRS-REQ-015]], [[DRS-REQ-023]] | DIAdem laptop (`tools/native-evidence-produce.ps1`) |
| A7 `agent-stub-transcript.approved.json` | E7 command transcript from `test/agent-approvals.test.mjs`: every command/step kind, exit code, cause and redacted JSON. `test/agent.test.mjs` and `test/agent-stdio.test.mjs` add known-answer, HMAC/leak, I/O/boundary and shared CLI/MCP checks. Stub JSON reports are not rendered NI REPORTs; see `docs/agent-api.md` for the exact baseline addition. | [[DRS-REQ-023]] | Node, CI (FC-AGENT-API, #44); no laptop acceptance claim |

Host-free JSON and text baselines are under `test/approvals/`; both A5 and A6
stay on the laptop outside the repository. A5 may export only its verdict and
tested code commit; A6 may additionally report size and pixel difference.
No real-derived baseline is committed ([[DRS-REQ-016]], [[ADR-0015]]). Release CI
rejects missing, failing or wrong-commit native evidence through the statuses
below ([[DRS-REQ-025]], [[ADR-0022]], #49); a passing Node test is not a substitute.

### Native evidence statuses

The laptop reports A5 and A6 as commit statuses on the commit it tested. Each
holds a verdict and aggregate numbers, never a path, name, file name, run id or
log, and links here or nowhere.

| Context | Check | Description when it passes | Description when it fails |
| --- | --- | --- | --- |
| `drs/A5` | A5 | `pass: N of N state files equal` | `fail: E of T state files equal; X differ, Y missing, Z unapproved, W unreadable` |
| `drs/A6` | A6 | `pass: N of N images match; same size; P px differ, max R%` | `fail: E of T images match; a size mismatch, b over limit, c missing, d unapproved, e unreadable; P px differ, max R%` |

A failure lists only its non-zero causes. `P` is the sum of differing pixels
over the images of the same size, and `R` the largest share of differing
pixels in one image, to four decimals. `drs/self-test/A5` and
`drs/self-test/A6` test the gate only and never count as evidence.

**On the laptop.**

1. Check out the exact commit under test in a clean working tree (no changes,
   no untracked files). Close every DIAdem, make two empty received
   directories outside every git working tree and an empty station root, then
   write the received files from 64-bit Windows PowerShell:

   ```powershell
   .\tools\native-evidence-produce.ps1 -RunFolder <finished run folder> -StationRoot <empty station root> -A5Received <A5 received dir> -A6Received <A6 received dir>
   ```

   It refuses, writing nothing, when a received directory is inside a git
   working tree, does not exist or already holds received files, is the run
   folder or the station root or inside one (by real path, so a junction
   counts), when the checkout is dirty or when an output name breaks the name
   rule below. It
   opens the run through `tools/open-review.ps1` ([[DRS-REQ-018]]), starts
   `diadem/evidence.vbs` in that DIAdem, and closes DIAdem without saving.
   It closes only the one DIAdem that started after it launched the open; a
   DIAdem started earlier is never closed, and when two or more started it
   closes none and stops, naming them to be closed without saving. A
   refusal of `tools/open-review.ps1` is reported as its own line with exit
   code 8, and the DIAdem it started is still closed.
   It sets the review's cursor, with the review's own cursor move, at two
   fixed positions:

   | Position | Cursor instant | A5 file | A6 files |
   | --- | --- | --- | --- |
   | `open` | the smallest first `Time_s` of `Frames`, `Resources`, `Gpu`, `DettEvents`, `VisaCalls` and `Markers`, where the open leaves it | `diadem-open.received.json` | none |
   | `mid` | `Frames/Time_s` of the ⌈W/2⌉-th written frame (`Written` = 1) of W written frames | `diadem-mid.received.json` | `view.received.png`, `report-e5.received.png` |

   Each A5 file is canonical JSON (sorted keys, two-space indent, LF) of
   every VIEW sheet and area, the review's cursor, `ShownRow` and X range,
   the Data Portal's groups and channels, the E1 list of the frame at the
   cursor, and the E5 page's objects. It holds no absolute path, wall-clock
   time, duration, process or session id: a picture is named by its file name
   only, and a value holding a drive path (`C:\`, `C:/`, its letter not after
   a letter or digit) or two separators in a row in any mix of `\` and `/`
   (a UNC prefix such as `\\`, `//`, `\/` or `/\`) anywhere is refused (a
   library-qualified VI name such as `Lib.lvlib:Foo.vi` is not a path, and a
   web URL, `http`, `https`, `ftp`, `ftps`, `ws` or `wss` then exactly `://`,
   is accepted up to its first space or backslash; a `file:` URL is refused). Both PNGs are REPORT's `Sheet.ExportToImage` at a fixed 1684 x 1191
   pixels, 24 bits per pixel: `report-e5` is the E5 page at the cursor, and
   `view` is the review sheet drawn on a REPORT sheet, each area at its place
   with the same curves, X range and cursor, because DIAdem documents no image
   export of a VIEW sheet. Every text drawn for an area stays inside the
   area, counting a text as drawn right of and above its position: the area's
   name is one row at its top, cut with "..." when too long, and the area's
   text starts one row below it; a line wraps as an E5 page's lines wrap, in
   the rows the area holds, and is cut with "..." when it still does not fit;
   A5 records the texts whole. A folder whose name starts with `..` inside a
   working tree, the run folder or the station root counts as inside. Files
   written before the checkout, DIAdem's
   staging files as well as the received files, are refused as stale, so run
   it again after each checkout.
2. Keep four directories outside every git working tree: A5 approved,
   A5 received, A6 approved and A6 received. A5 files are
   `<name>.approved.json` and `<name>.received.json`; A6 files are
   `<name>.approved.png` and `<name>.received.png`. A name is letters, digits,
   `_` and `-`, starting with a letter or digit.
3. To approve an A5 state, review the received file and copy it to the
   approved directory as `<name>.approved.json`. To approve A6 images, review
   them, copy each to `<name>.approved.png`, and write `a6-approval.json` in
   the A6 approved directory yourself; the tool reads it and never writes it:

   ```json
   {
     "schema": "diadem-reviewer-station/a6-approval@1",
     "approvedBy": "<operator>",
     "approvedAt": "2026-12-07T09:00:00+01:00",
     "channelTolerance": 0,
     "images": {
       "view": { "sha256": "<64 hex>", "maxDifferentPixels": 0 },
       "report-e5": { "sha256": "<64 hex>", "maxDifferentPixels": 0 }
     }
   }
   ```

   `(Get-FileHash -Algorithm SHA256 view.approved.png).Hash` gives the
   SHA-256. A pixel differs when any of its red, green, blue or alpha values
   differs by more than `channelTolerance`; an image passes with its approved
   size and at most `maxDifferentPixels` differing pixels. Changing an
   approved image without recording it again is refused.
4. From the checkout, with `gh auth login` done or `GH_TOKEN` set to the
   operator's token, print the statuses first, then post them:

   ```powershell
   $sha = git rev-parse HEAD
   node tools/native-evidence.mjs --commit $sha --a5-approved <dir> --a5-received <dir> --a6-approved <dir> --a6-received <dir> --dry-run
   node tools/native-evidence.mjs --commit $sha --a5-approved <dir> --a5-received <dir> --a6-approved <dir> --a6-received <dir>
   ```

   Exit code 0 means every check passed and was posted, 3 that a check failed
   and its `failure` was posted, 1 that it refused and posted nothing (or a
   post failed), and 2 a usage error. Per-file results are printed as
   `local (stays on this laptop)` lines; keep them there. After posting, the
   tool re-runs the commit's failed gate runs. A gate run still in progress
   read the statuses before they existed: re-run it once it ends.

**In CI.** The `native-evidence` workflow runs
`node tools/native-evidence-gate.mjs --sha <commit>` on the head of each pull
request into `main`, on each push to `main` and on each `v*` tag. It fails
unless the newest `drs/A5` and `drs/A6` on that commit are `success` with a
verdict and were not posted by a bot, printing one line per context with the
cause and the fix. `tools/package_release.py` runs the same gate and builds no
archive for a commit that fails it. The `native-evidence-self-test` label on a
pull request runs the gate on its head with `--self-test`, to show it failing
and passing without the real contexts.

**For a release.** Post A5 and A6 on the release pull request's head, so that
its `native-evidence` check passes. Merge it, then run and post them again on
the merge commit on `main`, whose push re-runs the gate. Build the archive with
`tools/package_release.py` from that commit, and tag it `v*`; the tag's gate
reads the same commit's statuses.

---

Generated from [docs/testing/test-plan.md](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/docs/testing/test-plan.md) on `develop`. Edit the source in the repository, not this page.

