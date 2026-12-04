# DRS-REQ-003: Gitflow base branches

## Status

Accepted

## Statement

The repository shall refuse to merge a pull request into `main` unless its head branch is a `release/*` or `hotfix/*` branch.

## Rationale

Gitflow (repo-standards-review `ADR-0001`) makes `develop` the integration branch. `main` holds only released states.

## Acceptance Criteria

1. The `enforce non-release PRs target develop` check fails for a pull request into `main` whose head branch is neither `release/*` nor `hotfix/*`, and passes for one that is.
2. The `main` ruleset requires that check.

## Verification

Test ([[T-003]]).

## TestID

[[T-003]]

## CodeRef

.github/workflows/pr-base-branch-guard.yml

## RTM Status

Implemented
