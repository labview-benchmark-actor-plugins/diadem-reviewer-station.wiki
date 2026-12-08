# DRS-REQ-025: Native evidence release gate

## Status

Proposed

## Statement

A station release shall be built only from a commit on which the DIAdem laptop has posted passing verdicts of approval checks A5 and A6 as the commit statuses `drs/A5` and `drs/A6`.

## Rationale

A5 (the VIEW and REPORT state) and A6 (screenshots of VIEW and the E5 report page) need DIAdem and authorized real data, so they run only on the laptop, and their baselines and outputs stay there (#35, [[ADR-0020]]). CI can still require that they passed on the exact commit released, from their verdicts and aggregate numbers alone ([[ADR-0022]], #49).

## Acceptance Criteria

1. `tools/native-evidence.mjs` posts `drs/A5` and `drs/A6` only from a clean checkout whose HEAD is the commit claimed, with evidence directories outside every git working tree and received files written after that commit was checked out, and never from CI. A5 passes when each received state JSON equals its approved JSON by value. A6 passes when each received image has its approved image's size and at most the differing pixels that the operator's `a6-approval.json` allows for it. The tool never approves a baseline or writes that record.
2. A posted status holds only the verdict and aggregate numbers (no path, name, file name, run id or log), and its link is empty or the test plan's native evidence section. The tool refuses to post any other. `--dry-run` prints the statuses instead of posting them.
3. The `native-evidence` check fails unless both statuses are `success` on the commit under test: the head of a pull request into `main`, a push to `main`, or a `v*` tag. A status that is missing, `failure`, `error` or `pending`, posted by a bot, without a verdict, or posted only on another commit fails it, with one line per status that names the cause and the fix. A status API that cannot be read fails it too.
4. `tools/package_release.py` refuses to build the archive for a commit that fails criterion 3's gate, before writing anything. Only its tests replace the gate, through a documented keyword argument; the command line has no override.
5. The gate's end-to-end self-test uses the contexts `drs/self-test/A5` and `drs/self-test/A6`, which never satisfy criterion 3.
6. The `main` ruleset requires the `native-evidence` check.

## Verification

Test ([[T-025]]).

## TestID

[[T-025]]

## CodeRef

tools/native-evidence.mjs; tools/native-evidence-gate.mjs; tools/png.mjs; tools/package_release.py; .github/workflows/native-evidence.yml; .github/workflows/native-evidence-self-test.yml; test/native-evidence.test.mjs; test/native-evidence-gate.test.mjs; test/helpers/png.mjs; tests/test_package_release.py; tools/native-evidence-produce.ps1; tools/native-evidence-produce.mjs; diadem/evidence.vbs; test/native-evidence-produce.test.mjs; test/review-evidence.wsf; docs/architecture/adr/ADR-0022-native-evidence-as-same-commit-statuses.md

## RTM Status

Implemented
