# Local correlator agent API (E7) (part 2 of 2)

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
The latter takes `{markers, pages, fromS?, untilS?}` with iterable marker/page records;
page states omit their run-wide marker list as specified by `stub-report@2` above.
It is for stub JSON only; a DIAdem driver must perform and verify native report export,
not use it as an acceptance substitute. Throw on failures (an `AgentError` code or I/O error);
never print, return a success-shaped fallback, reveal names itself, or write to the input.

Use `main(argv, {agent})` in [src/agent-stdio.mjs](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/src/agent-stdio.mjs) for **both**
transports. The shared agent owns schema validation, redaction, per-run reveal and auditing.
A real driver must preserve the causal/tie, station-marker and cursor-preserving report
semantics and use the approved DIAdem automation route. Laptop acceptance remains separate.


## Host-free validation and baseline addition

`test/agent.test.mjs` checks known answers, RFC 4231 HMAC output, privacy including errors,
operator reveal/revoke, marker boundaries, station I/O failures and unchanged input bytes.
Its synthetic 2,048-page/2,048-marker regression runs the real producer and store in a
64 MiB-heap Node child, with an allocation-sensitive marker-copy guard that stops the old
amplification before heap exhaustion; it checks every output page, trace and marker.
Regressions also check lazy page protection, awaited writes, write/close failures and
ownership-safe cleanup when a report path has been replaced.
`test/agent-stdio.test.mjs` checks real Node CLI/MCP subprocesses, protocol-only stdout,
same-command parity, malformed/oversized input and transport failures.
Only the existing synthetic generator is used; no operator/customer captures are read.

**Exact A7 addition:** `test/approvals/agent-stub-transcript.approved.json`, produced by
`test/agent-approvals.test.mjs`: all eight commands and all step kinds, known FC-INDEX ties,
redacted state/arguments, station edits, non-rendered report metadata and one invalid command.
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

