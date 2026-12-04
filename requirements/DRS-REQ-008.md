# DRS-REQ-008: UTC offset of text exports

## Status

Accepted

## Statement

The converter shall convert a local time of day from a text export only with the UTC offset derived from the DETT `.det` and `.txt` pair or given with `--utc-offset`.

## Rationale

LBA records no UTC offset, and the converting machine's time zone may not be the recording's ([[ADR-0005]]).

## Acceptance Criteria

1. A pair recorded at +02:00, converted in another time zone, gives `utc_offset_minutes` 120 and `utc_offset_source` `dett-pair`.
2. A pair whose offset changes between rows is refused, naming the first row where it changes.
3. A run needing an offset, with no pair and no `--utc-offset`, is refused; with `--utc-offset`, `utc_offset_source` is `operator`.
4. A `--utc-offset` that disagrees with the pair is refused.
5. A text export whose times span more than 12 hours, and a DETT export in relative time, are refused.

## Verification

Test ([[T-008]]).

## TestID

[[T-008]]

## CodeRef

docs/architecture/adr/ADR-0005-utc-offset-and-dates-for-text-exports.md

## RTM Status

Planned
