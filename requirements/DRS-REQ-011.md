# DRS-REQ-011: Uniform hardware curves

## Status

Accepted

## Statement

The converter shall write a copy of each CPU, RAM, disk and GPU curve on a uniform 0.1 s grid to the `Uniform` group.

## Rationale

S&V analyses and DIAdem's FFT need uniform samples; LBA's samplers are irregular, at 10 Hz or less ([[ADR-0010]]).

## Acceptance Criteria

1. Each grid value is the linear interpolation of its two neighbouring samples, within 1e-9 of the curve's range.
2. A grid point inside a gap of more than 0.5 s between two samples is NaN.
3. The grid starts at a multiple of 0.1 s on `Time_s`, and `wf_increment` is 0.1.
4. `wf_start_offset` is the first grid point's `Time_s`, `wf_start_time` is `T0` plus it in UTC, and `wf_samples` is the channel's length.
5. The raw samples in `Resources` and `Gpu` are unchanged.

## Verification

Test ([[T-011]]).

## TestID

[[T-011]]

## CodeRef

docs/architecture/adr/ADR-0010-sv-analyses-that-fit.md

## RTM Status

Planned
