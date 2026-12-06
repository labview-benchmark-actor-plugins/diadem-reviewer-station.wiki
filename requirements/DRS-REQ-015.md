# DRS-REQ-015: Frame at the cursor

## Status

Accepted

## Statement

The review layout shall show the latest written frame at or before the cursor, on the one cursor that every curve, trace and marker area follows.

## Rationale

The specialist reads frames, curves and trace events at one instant ([[ADR-0006]], [[ADR-0007]]).

## Acceptance Criteria

1. On the laptop, the layout script builds the layout from an authorized, converted real run; every axis system's X is `Time_s`, and one cursor step moves every area's cursor.
2. At a cursor before the first frame, on a frame, between frames, on an unwritten frame and after the last, the picture and its text box show what [[ADR-0007]] specifies.
3. The delay from a cursor step to the new picture is recorded as the median and maximum of 100 steps.
4. Record each position's verdict using only actual recorded data. A position absent from the authorized capture is not exercised, not passed; it remains outstanding for full acceptance. Only the verdicts and timings are recorded.

## Verification

Test ([[T-015]]).

## TestID

[[T-015]]

## CodeRef

diadem/review.vbs; diadem/launch.vbs; tools/open-review.ps1; tools/drs-entry.ps1; tools/prepare-review.mjs; test/review.test.mjs; test/open-review.test.mjs; test/review-cursor.wsf; test/review-open.wsf; docs/architecture/adr/ADR-0006-specialist-view-layout.md; docs/architecture/adr/ADR-0007-frames-as-pictures-at-the-cursor.md

## RTM Status

Partial
