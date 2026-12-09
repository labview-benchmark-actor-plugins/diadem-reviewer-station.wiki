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

The exit codes of criterion 2 are those of `tools/open-review.ps1`, which shares them with [[DRS-REQ-022]] through
`tools/drs-entry.ps1`. On exit 0, stdout is exactly `DRS Review opened`; on any other code, stdout is empty and
stderr is one line, `<cause>. <fix hint>`.

| Code | Cause |
| --- | --- |
| 0 | Opened: DIAdem reported the layout built. |
| 1 | The station cannot run: Node.js 24 or later is not on `PATH`, a station file is missing (such as `diadem/launch.vbs`, `diadem/review.vbs` or `tools/diadem-registration.ps1`; refused before anything is written or DIAdem is contacted), `diadem-support.json` is invalid, or an unexpected error. |
| 2 | Bad arguments, including a run folder that is not on a local drive (a UNC or device path). Nothing is written and DIAdem is not contacted. |
| 3 | A refused station root: equal to or inside an LBA run folder or a `NITraces` folder ([[DRS-REQ-014]]), or not a folder. Nothing is written. |
| 4 | A failed conversion (for [[DRS-REQ-022]], a refused snapshot; for E4's `-CompareRunFolder`, a run without the anchor or with two markers matching it, [[ADR-0019]] decision 7). DIAdem is not contacted. |
| 5 | No supported 64-bit DIAdem: none is registered, or `diadem-support.json` does not list the registered release for 64-bit ([[DRS-REQ-019]]). Nothing is written and DIAdem is not contacted. |
| 6 | DIAdem automation not registered: the registration metadata cannot be read or is invalid, `DIAdem.ToCommand` has no class, or the PowerShell host is 32-bit. |
| 7 | The DIAdem session cannot take the review: a DRS Review sheet already open, a Data Portal that is not empty, DIAdem busy, more than one DIAdem or one in another Windows session, or another DRS launch in progress or one that stopped unexpectedly. The station's copy of the run held open by its loaded review (Windows will not replace it) is refused the same way, before DIAdem is contacted, and that copy is left as it was. Existing data is not cleared. |
| 8 | DIAdem did not confirm the layout: it refused or failed the review command, or did not report the layout built. |

When no DIAdem is open, the entry starts one through `DIAdem.ToCommand`. DIAdem starts it hidden and can load its
example data into the Data Portal at startup, so the entry shows that window (`wndshow('shell','normal')`) and
`diadem/launch.vbs` empties its Data Portal before the review opens. Only that DIAdem, started by this launch while
it holds the launch mutex and still the only DIAdem once started, is emptied; if another DIAdem appeared meanwhile,
nothing is emptied and a Data Portal that is not empty gives code 7. An open DIAdem is used only while its Data
Portal is already empty.
DIAdem reports an error raised in a registered user command after its own words, so a session refusal of
`diadem/review.vbs` is recognised by its marker anywhere in the error and still gives code 7.

## Verification

Test ([[T-018]]).

## TestID

[[T-018]]

## CodeRef

tools/open-review.ps1; tools/drs-entry.ps1; tools/drs-entry.mjs; test/open-review.test.mjs; test/helpers/open-review.mjs; test/helpers/diadem-stub.ps1; test/helpers/review-mutex.ps1; docs/architecture/adr/ADR-0017-license-holders-through-lba.md; docs/architecture/adr/ADR-0016-relation-to-lba-reviewer-station.md

## RTM Status

Partial
