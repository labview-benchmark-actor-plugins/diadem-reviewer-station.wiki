# DRS-REQ-022: Snapshot entry from LBA

## Status

Proposed

## Statement

The station shall open an `ecosystem-requirements@1` snapshot in the Ecosystem Review layout from one command whose only inputs are the snapshot file and the station root.

## Rationale

LBA 3.0.0's "Review Ecosystem Requirements in DIAdem" starts the station and reads back only an exit code and one line of cause, as it does for a run ([[ADR-0016]], [[ADR-0017]], [[ADR-0018]]).

## Acceptance Criteria

1. `tools/open-requirements.ps1 -Snapshot <file> -StationRoot <root>` converts the snapshot under `<root>` ([[DRS-REQ-020]]) and opens it in the "DRS Ecosystem Review" sheet ([[DRS-REQ-021]]).
2. It exits 0 only after DIAdem reports the sheet built. Otherwise it exits with a documented non-zero code and prints one line that names the cause and a fix hint. The causes are those of [[DRS-REQ-018]], criterion 2, with a refused snapshot in place of a failed conversion of a run.
3. With DIAdem stubbed, each cause of criterion 2 gives its code and its line, and the snapshot file stays unchanged.

## Verification

Test ([[T-022]]).

## TestID

[[T-022]]

## CodeRef

tools/open-requirements.ps1; tools/drs-entry.ps1; tools/drs-entry.mjs; diadem/launch.vbs; test/open-requirements.test.mjs; docs/architecture/adr/ADR-0018-ecosystem-requirements-review.md; docs/architecture/adr/ADR-0017-license-holders-through-lba.md

## RTM Status

Partial
