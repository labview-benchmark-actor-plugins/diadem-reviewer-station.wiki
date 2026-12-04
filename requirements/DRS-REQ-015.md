# DRS-REQ-015: Frame at the cursor

## Status

Accepted

## Statement

The review layout shall show the latest written frame at or before the cursor, on the one cursor that every curve, trace and marker area follows.

## Rationale

The specialist reads frames, curves and trace events at one instant ([[ADR-0006]], [[ADR-0007]]).

## Acceptance Criteria

1. On the laptop, the layout script builds the layout from a converted synthetic run; every axis system's X is `Time_s`, and one cursor step moves every area's cursor.
2. At a cursor before the first frame, on a frame, between frames, on an unwritten frame and after the last, the picture and its text box show what [[ADR-0007]] specifies.
3. The delay from a cursor step to the new picture is recorded as the median and maximum of 100 steps.
4. Criteria 1 and 2 also pass on one real run; only the verdict and timings are recorded.

## Verification

Test ([[T-015]]).

## TestID

[[T-015]]

## CodeRef

docs/architecture/adr/ADR-0006-specialist-view-layout.md; docs/architecture/adr/ADR-0007-frames-as-pictures-at-the-cursor.md

## RTM Status

Planned
