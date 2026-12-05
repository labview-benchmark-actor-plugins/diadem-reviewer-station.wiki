# DRS-REQ-018: Entry from LBA

## Status

Proposed

## Statement

The station shall open an LBA run folder in the review layout from one command whose only inputs are the run folder and the station root.

## Rationale

LBA 3.0.0 starts the station for a DIAdem license holder, and reads back only an exit code and one line of cause ([[ADR-0016]], [[ADR-0017]]).

## Acceptance Criteria

1. `tools/open-review.ps1 -RunFolder <run> -StationRoot <root>` converts the run under `<root>` ([[DRS-REQ-014]]) and opens it in DIAdem VIEW through the live route ([[DRS-REQ-015]]).
2. It exits 0 only after DIAdem reports the layout built. Otherwise it exits with a documented non-zero code and prints one line that names the cause and a fix hint. The causes are: no supported 64-bit DIAdem, DIAdem automation not registered, a Data Portal that is not empty, a refused station root, and a failed conversion.
3. With DIAdem stubbed, each cause of criterion 2 gives its code and its line, and the run folder stays unchanged.

## Verification

Test ([[T-018]]).

## TestID

[[T-018]]

## CodeRef

docs/architecture/adr/ADR-0017-license-holders-through-lba.md; docs/architecture/adr/ADR-0016-relation-to-lba-reviewer-station.md

## RTM Status

Planned
