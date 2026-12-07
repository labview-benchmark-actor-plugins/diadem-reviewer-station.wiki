# Local correlator agent API (E7) (part 2 of 3)

## Station persistence and privacy

The input run is read-only. The existing station-root checks run before input access/writes;
agent/report outputs additionally reject escaping links, final symlinks and hard-linked files.
Special files, including POSIX FIFOs at log, salt, reveal, converted TDMS, station-marker and
marker-lock paths, are refused before opening them so a refused path cannot stall subsequent
CLI or MCP requests. Marker-lock contention still returns `busy` after the bounded wait;
non-regular lock files are never read, and foreign or unreadable locks are left in place.
A missing station-marker sidecar still means there are no station markers.
As with the converter, directory checks are path-based: the residual directory-swap race
of [[ADR-0008]] / DRS#22 is not claimed fixed by this increment. Restrict station-root write access
to the operator. No permission/ACL changes to other folders or station policies are made.

The operator owns these files:

| Path under station root | Purpose |
| --- | --- |
| `.drs-agent-salt` | 32 random bytes, exclusively created once (mode 0600 where supported); never returned or logged |
| `.drs-agent-salt.lock` | Temporary owned lock serializing salt creation across sessions; a waiter that finds the complete 32-byte salt reads it without the lock; the same 2-second wait and ownership rules as marker edits |
| `run-<uuid>\agent\reveal.json` | Optional operator file, exactly `{"revealNames":true}` or `{"revealNames":false}` |
| `run-<uuid>\agent\commands.jsonl` | Append-only local command arguments, exit code, cause, evidence kind, redaction flag and elapsed milliseconds |
| `run-<uuid>\markers.station.json` | Existing station marker sidecar; add/remove share its existing lock and staged-write helpers |
| `run-<uuid>\reports\stub-<name>.json` | Explicit stub evidence, not rendered NI REPORT output; `<name>` is the name `diadem/report.vbs` gives its PDF |
| `run-<uuid>\reports\<name>.pdf` | DIAdem driver: the REPORT PDF that `diadem/report.vbs` published |

Default redaction replaces VI names, VISA call/resource strings, labels, ids, paths,
free-text event/details fields and unknown string/key content with
`h:` plus the first 12 lowercase hex digits of HMAC-SHA-256, keyed by that station's salt.
Known protocol fields, curve names/units, counts, rows, relative instants, durations and values stay
clear. Issued selector hashes remain usable without another layer of hashing.
MCP request ids are protocol correlation identifiers, echoed unchanged; do not put private data in them.

Only a **local operator**, outside either command surface, creates/edits the reveal file.
It is checked before every valid command, defaults off, and invalid/unreadable content refuses
the command. Reveal is per run, not inherited by another open. Remove the file or set false
to revoke it; earlier explicitly revealed logs/reports are not retroactively scrubbed.
Validation and execution failures remain redacted even when reveal is enabled.
Never delete/replace a salt merely to make an error disappear: it changes all selectors.

Logs are opened before driver execution. A write/close failure returns nonzero
`log-failed` with `outcomeUnknown: true`: a side effect might already have completed.
Before any safe station/run context exists, logging is impossible; the result explicitly
says `logged: false` and why. A failed open with a usable destination is logged in that
candidate run's agent directory, not in the previous run's revealed context. Later refusals
can keep using that safe audit destination without claiming a driver is open. Malformed requests
are logged as an opaque hash, not as untrusted property names or parser error text.
Latency is command processing time up to the append, not E6 picture/display latency.

State and marker-dependent commands re-read the sidecar, so another session's additions,
removals or sidecar deletion are visible without reopening. Changed content re-correlates
the merged markers at the preserved cursor and invalidates the cached marker step index
and tied-marker selection. Unchanged content does not rerun whole-trace correlation.
The stub **does not rewrite** the converted fixture or pretend to have reloaded DIAdem.
The real driver must reconvert/reload as [[ADR-0019]] decision 4 requires, and add station markers
through `addStationMarker`, so it refuses a label DIAdem 2026 cannot read with the same `label-unreadable`.
Clip evidence contains one page record per written frame (including earlier written ties);
each page's causal state still identifies the last written tie. Neither report type changes
the cursor. Every document carries `evidence: "stub"`, `rendered: false`, `acceptance: false`.

### Stub report storage format

New cursor and clip documents use `schema: "diadem-reviewer-station/stub-report@2"`.
Unlike `@1`, the run-wide `markers` list occurs **once at document level**, not in every
`pages[].state`. Each page retains its full causal state otherwise, including all actual
`E1.dett`, `E1.visa` and `E1.markers` entries, counts, curves and frame information.
To reconstruct the ordinary state shape, combine a page's state with the document's
`markers`. Clip `fromS`/`untilS`, page ordering, inclusive endpoints and written ties are
unchanged. Cursor pages still contain `{state}`; clip pages contain `{frame,state}`.
Existing `@1` files are not rewritten. CLI/MCP schemas and returned report metadata are unchanged;
neither storage version is native NI REPORT evidence.

The producer creates clip pages lazily. The store redacts and serializes each shared marker
and each page separately, awaiting each write before requesting the next record. It never
builds a whole-report object/string or repeats run-wide marker metadata per frame. Additional
report buffering is linear in shared markers plus the largest page, not frames × run-wide
markers. The loaded TDMS and existing issued-hash registry still consume memory; a large
actual E1 window still costs memory, and tied pages retain their full E1.
A clip has at most 200 pages (`clip-too-long`), as in `diadem/report.vbs`. Metadata is returned only after writes,
ownership rechecks and close succeed. A failure removes the incomplete file only while its
identity and station boundary can still be verified; otherwise it may remain for operator
inspection. Secondary close or cleanup failures are retained with the original cause in an
aggregate error, preserving the primary error code and the normal redacted failure/logging
contract. The command still fails explicitly, without success-shaped report metadata: a failed write is
`report-failed`, an unsafe or changed reports folder or file `report-target`, as in `diadem/report.vbs`.


## FC-LAYOUT driver handoff

Implement the interface in [src/agent-driver.mjs](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/src/agent-driver.mjs):

```js
new Agent({ driverFactory: () => new DiademDriver() })
```

The factory creates a fresh driver for each attempted open. `evidence` must be `"diadem"`.
Implement async `open(args, context)`, `cursorSet(args)`, `cursorStep(args)`, `state()`,
`markerAdd(args)`, `markerRemove(args)`, `reportCursor()` and `reportClip(args)` with the
data shapes above. `context` provides checked absolute `runDir`, `stationRoot`,
`stationRunDir`, `matches(raw, selector)` and `writeStubReport(kind, payload)`.
The latter takes `{base, markers, pages, fromS?, untilS?}` with the report name's base and iterable marker/page records;
page states omit their run-wide marker list as specified by `stub-report@2` above.
It is for stub JSON only; a DIAdem driver must perform and verify native report export,
not use it as an acceptance substitute. Throw on failures (an `AgentError` code or I/O error);
never print, return a success-shaped fallback, reveal names itself, or write to the input.

Use `main(argv, {agent})` in [src/agent-stdio.mjs](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/src/agent-stdio.mjs) for **both**
transports. The shared agent owns schema validation, redaction, per-run reveal and auditing.
A real driver must preserve the causal/tie, station-marker and cursor-preserving report
semantics and use the approved DIAdem automation route. Laptop acceptance remains separate.

---

Generated from [docs/agent-api.md](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/docs/agent-api.md) on `develop`. Edit the source in the repository, not this page.

