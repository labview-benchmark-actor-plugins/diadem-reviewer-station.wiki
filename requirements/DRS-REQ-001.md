# DRS-REQ-001: Consumer kit pin

## Status

Accepted

## Statement

The repository shall pass the repo-standards-review consumer check of its pinned consumer kit on every pull request and on every push to `main` and `develop`.

## Rationale

The consumer kit pins the repo-standards-review release that every ecosystem member follows. Its check keeps the pin, the managed files and the script line endings intact.

## Acceptance Criteria

1. `.cruft.json` records the consumer kit template at tag `v0.15.0`, and `.repo-standards-review.json` (`rsr/consumer-pin@1`) records RSR `v0.15.0` at commit `3d4a10f1e974ad5a3cb09840c452159465154f6d`.
2. `python3 .repo-standards-review/check_consumer.py` exits 0.
3. The `consumer-check` job runs on every pull request and on every push to `main` and `develop`, and both branch rulesets require it.

## Verification

Test ([[T-001]]).

## TestID

[[T-001]]

## CodeRef

.cruft.json; .repo-standards-review.json; .repo-standards-review/check_consumer.py; .github/workflows/repo-standards-review.yml

## RTM Status

Implemented
