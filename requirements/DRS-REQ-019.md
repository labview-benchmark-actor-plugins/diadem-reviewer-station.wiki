# DRS-REQ-019: Supported DIAdem releases

## Status

Proposed

## Statement

The station shall name the 64-bit DIAdem releases it supports in `diadem-support.json`.

## Rationale

LBA offers the station only where a supported DIAdem is installed, and must not guess which releases work ([[ADR-0017]]).

## Acceptance Criteria

1. `diadem-support.json` lists each supported DIAdem release by product version and bitness `64`. It is valid against its schema, and every station release carries it.
2. Each listed release is one that section 1 of `docs/architecture/diadem-python-integration.md` names, and the file names only product names and version numbers, nothing taken from NI's software.
3. The live route refuses a DIAdem release that the file does not list, with a fix hint.

## Verification

Test ([[T-019]]).

## TestID

[[T-019]]

## CodeRef

diadem-support.json; diadem-support.schema.json; src/diadem-support.mjs; tools/diadem-registration.ps1; tools/drs-entry.mjs; tools/drs-entry.ps1; tools/package_release.py; test/diadem-support.test.mjs; test/open-review.test.mjs; tests/test_package_release.py; docs/architecture/adr/ADR-0017-license-holders-through-lba.md; docs/architecture/diadem-python-integration.md

## RTM Status

Implemented
