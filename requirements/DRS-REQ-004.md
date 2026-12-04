# DRS-REQ-004: Wiki standard conformance

## Status

Accepted

## Statement

The repository's published wiki shall conform to `rsr/ecosystem-wiki-standard@8`.

## Rationale

Ecosystem SYS-REQ-003 requires every member's wiki to conform to the standard, so that the members' wikis stay comparable and checkable.

## Acceptance Criteria

1. The reference checker `projectbuddy-wiki` (VITechnologies/projectbuddy `tools/wiki` at `946469e`) accepts the published wiki's head in `seed`.
2. `projectbuddy-wiki project --commit <wiki head>` reports 0 findings and exits 0.

## Verification

Test ([[T-004]]).

## TestID

[[T-004]]

## CodeRef

.wiki-generator.json; docs/

## RTM Status

Implemented
