# DRS-REQ-002: Generated wiki

## Status

Accepted

## Statement

The repository's wiki shall be the output of the consumer kit's wiki generator for the `docs/` folder at the head of `develop`.

## Rationale

Generating the wiki from `docs/` keeps one source, makes the wiki reproducible byte for byte, and keeps it from drifting from `develop`.

## Acceptance Criteria

1. On every pull request and every push to `main` and `develop`, the `wiki-validate` job runs `python3 .repo-standards-review/wiki_generate.py`, which reports `problem_count` 0.
2. After every push to `develop`, the `wiki-publish` job writes the generator's output to the wiki and pushes it. Then `python3 .repo-standards-review/wiki_generate.py --check` on a fresh clone of the wiki exits 0.

## Verification

Test ([[T-002]]).

## TestID

[[T-002]]

## CodeRef

.wiki-generator.json; .repo-standards-review/wiki_generate.py; .github/workflows/wiki.yml

## RTM Status

Implemented
