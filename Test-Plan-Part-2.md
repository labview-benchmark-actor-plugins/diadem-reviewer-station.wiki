# diadem-reviewer-station — Test Plan (part 2 of 2)

## Approval checks (regression)

These checks compare synthetic outputs with reviewed baselines under [[ADR-0020]].
They supplement, not replace, acceptance tests or change requirement status.
A1, A2 and A4 are the Node harness (#39); A3 is FC-INDEX (#38); A5 and A6
come from the laptop layout work. The latter checks are planned, not CI tests.

| ID and baseline name | Output | Requirements guarded | Where it runs |
| --- | --- | --- | --- |
| A1 `convert-<case>.approved.json` | Each synthetic run in `test/convert.test.mjs`: `run.tdms` read back as canonical JSON, including file, group and channel properties, types, lengths and values. | [[DRS-REQ-005]], [[DRS-REQ-007]], [[DRS-REQ-010]], [[DRS-REQ-011]], [[DRS-REQ-012]], [[DRS-REQ-013]] | Node, CI (#39) |
| A2 `requirements-public.approved.json`, `requirements-local-private-unread.approved.json` | Both synthetic requirement fixtures' `requirements.tdms`, read back as canonical JSON with properties, types, lengths and values. | [[DRS-REQ-020]] | Node, CI (#39) |
| A3 `frames-correlation-<case>.approved.json` | Correlation channels and `interval_median_s` of each synthetic FC-INDEX case, read back from `run.tdms` as canonical JSON. | [[DRS-REQ-023]] | Node, CI (#38) |
| A4 `cli-drs-convert-*.approved.txt`, `cli-drs-requirements-*.approved.txt` | Each CLI's usage, one success summary and one line per refusal code reachable by the tests, with paths replaced by placeholders. | [[DRS-REQ-005]], [[DRS-REQ-008]], [[DRS-REQ-009]], [[DRS-REQ-014]], [[DRS-REQ-020]] | Node, CI (#39) |
| A5 `diadem-*.approved.json` | Synthetic run's VIEW and REPORT state as JSON: sheets, areas, channels, cursor instant, `ShownRow`, E1 list and report fields. | [[DRS-REQ-015]], [[DRS-REQ-023]] | DIAdem laptop (layout work) |
| A6 screenshot baselines on the laptop | Screenshots of VIEW and the E5 report page for the synthetic run, compared with operator-approved screenshots. | [[DRS-REQ-015]], [[DRS-REQ-023]] | DIAdem laptop (layout and acceptance work) |
| A7 `agent-stub-transcript.approved.json` | E7 command transcript from `test/agent-approvals.test.mjs`: every command/step kind, exit code, cause and redacted JSON. `test/agent.test.mjs` and `test/agent-stdio.test.mjs` add known-answer, HMAC/leak, I/O/boundary and shared CLI/MCP checks. Stub JSON reports are not rendered NI REPORTs; see `docs/agent-api.md` for the exact baseline addition. | [[DRS-REQ-023]] | Node, CI (FC-AGENT-API, #44); no laptop acceptance claim |

JSON and text baselines are under `test/approvals/`; A6 stays on the laptop.
Only the A6 verdict, size and pixel difference may be recorded in a PR. No
baseline is taken from an operator's run ([[DRS-REQ-016]], [[ADR-0015]]).

---

Generated from [docs/testing/test-plan.md](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/docs/testing/test-plan.md) on `develop`. Edit the source in the repository, not this page.

