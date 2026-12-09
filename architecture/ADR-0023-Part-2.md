# ADR-0023: Draft findings for LBA with explicit locators and deterministic fingerprints (part 2 of 2)

   Neither the converter nor the command excludes writers, and two
   sequential digest passes are not a locked snapshot. The guarantee holds
   for a finished, quiescent run whose inputs are regular files: one LBA has
   finished writing and nothing changes while it is converted or drafted:
   - (a) A change after the converter's last check, while the rename
     completes, is published under the earlier digest. A persistent change
     makes a later draft refuse it as stale; a conversion's success alone
     does not show that the producer had stopped.
   - (b) A change that is restored between two checks (A, then B while it is
     read, then A again), or between retries in a way that keeps the input's
     size, inode and times, is not detected. If the conversion consumed the
     intermediate bytes, a later draft need not refuse, as the restored
     inputs match the recorded digest.
   Convert and draft a run only once LBA has finished writing it; nothing
   stronger is promised without excluding writers.
2. The command emits one `drs-findings-draft@1` JSON object per finding:
   station markers are not preselected; timing gaps and trace-check findings
   are preselected. Trace-check findings come from the same
   `checkTraces()` inspection as `drs-trace-check@1`; `pass` creates none.
   Every draft is validated against the committed JSON Schema before exit 0;
   otherwise no draft is returned and the command refuses with code 4.
   The command neither detects nor contacts DIAdem, and makes no network call.
3. Every draft carries its locator:
   - marker: `station-marker:<zero-based index in markers.station.json markers[]>`;
   - timing gap:
     `group:<zero-based serialized TDMS group ordinal>|channel:<zero-based channel ordinal>|sample:<zero-based earlier-sample index>`;
   - trace check: `<rule id>|<subject>`, where the subject is the trace input
     concerned: `dett`, `iotrace` or `run`.


   TDMS ordinals follow serialized group and channel order, including the
   `Time_s` and `Time` channels in channel ordinals. Display names and paths
   are never identity. Timing uses the group's absolute TDMS timestamps. For
   each numeric channel, intervals connect successive non-NaN samples, even
   when missing rows lie between them; the locator retains the earlier
   sample's original row index. For even interval counts the median is
   represented exactly as the sum of the two middle intervals; a gap is
   included only when it is strictly greater than twice the channel's median.
   Channels with fewer than two sampled values and `Uniform` waveforms (which
   have no per-sample timestamp channels) are not gap sources.
4. The fingerprint is the first 16 lowercase hex characters of SHA-256 over
   UTF-8 `drs-finding/v1|<run_id>|<kind>|<locator>`. The exact vectors,
   including the two distinct sub-millisecond gaps from #104, live in
   `test/fixtures/finding-fingerprint-vectors.json` for DRS and LBA #205 tests
   to share.
5. Evidence is limited to decision-7 fields. Marker labels, channel names,
   source paths and trace text are not copied into drafts. Step and NI test IDs
   are attached only when a capture marker exactly matches the evidence
   instant, to the nanosecond, and its label has the recognized manual-step
   form; otherwise they are omitted. When several recognized step markers share
   an instant, the first in `capture.json` gives the IDs; the markers are
   indexed by instant once per command, not searched for each draft. A
   trace-check instant is exact only when its trace source keeps it to the
   nanosecond (the dated text and XML/CSV exports, or a `.det` time stamp that
   is a whole number of nanoseconds); otherwise the evidence omits the IDs.
   Each end of a trace is decided on its own, from the stamps in that end's
   microsecond: a stamp elsewhere that is not a whole number of nanoseconds
   leaves both ends exact. Environment fields use only safe
   capture metadata and are empty when unavailable or unrecognized: runs of
   white space in the LabVIEW version become one space, and a version outside
   the recognized forms or the schema's 120-character limit is omitted. The
   committed JSON Schema defines the required fields, kind-specific locator
   grammar and verdict rules. A trace-check body states the rule ID and level,
   then the constant reason and corrective-hint sentences for its rule ID and
   reason code from `TRACE_FINDING_TEXT` in `src/draft-findings.mjs`: a closed
   table of 36 rows with one entry for each pair in `TRACE_CHECK_RULES`, the
   closed enumeration exported by `src/trace-check.mjs`. The reason code is only
   a lookup key; nothing of the run or of the finding's message or fix text is
   interpolated, because both can carry run details. A pair without an entry
   gets one constant sentence pointing to the station's trace-check report. The
   table changes only the body text; fingerprints, locators, titles, evidence,
   source digests, `run.tdms` and finding identity are unchanged.
6. Proposed targets for markers/timing gaps follow the capture's subject:
   IE and AF select their plugins copies; every other or absent subject selects
   LBA. Trace-check drafts target LBA. All targets are fixed repository names,
   never paths.
7. `.github/ISSUE_TEMPLATE/drs-finding.yml` provides the manual finding form,
   including the explicit locator and fingerprint fields.
8. The station release archive includes the PowerShell entry, Node module and
   JSON Schema so an installed station can run the same contract as the source
   tree (`tools/package_release.py`). The packaging tests check the unpacked
   archive itself for the entry and every file it loads, not the manifest that
   built it. When the Node.js step gives no result, the findings entry prints
   a fixed, path-free line instead of Node.js's error text.


## Consequences

- LBA can validate the locator grammar and recompute each fingerprint without
  parsing title or Markdown.
- Repeated generation from unchanged converted artifacts is deterministic.
- The native laptop check remains separate from host-free tests and is not
  established by this decision or by synthetic fixtures.


## Traces-to

- DRS #79 and [[DRS-REQ-027]].
- DRS #104's locator and shared-vector contract.
- LBA #207's marker at each manual-test step result.
- LBA #205's consumer validation and preview flow.

---

Generated from [docs/architecture/adr/ADR-0023-findings-drafts-targets-and-fingerprints.md](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/docs/architecture/adr/ADR-0023-findings-drafts-targets-and-fingerprints.md) on `develop`. Edit the source in the repository, not this page.

