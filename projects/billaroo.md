# Governed Project Profile: Billaroo

**Status: working draft**

## Project

Billaroo is the public synthetic subscriber billing data generator at:

```text
https://github.com/HouseElves/billaroo
```

Local working location:

```text
~/portfolio/billaroo
```

## Product-governance sources

```text
docs/project_charter.rst
docs/design_constitution.rst
design_log.md
```

These files govern Billaroo's product architecture.

This profile does not duplicate their decisions.

## Quality gates

Canonical local gate:

```text
scripts/checkin.sh
```

The gate currently includes:

- compileall;
- pytest;
- 100% branch coverage;
- pylint 10/10;
- CLI smoke testing.

The GitHub Actions workflow calls the same script rather than duplicating the
gate.

## Repository-specific constraints

- Python 3.11 or later.
- Unique project file basenames, except wrapped-dunder Python files.
- Tests live in local `test` subpackages beside the code they exercise.
- Committed `NotImplementedError` stubs require companion tests.
- Generator core remains free of prohibited external operational
  dependencies.
- Public documentation must distinguish implemented capability from planned
  architecture.

## Model roles

Typical current assignment:

```text
Human owner:
    architecture ownership, scope, acceptance, commit and publication

Architecture/review model:
    ChatGPT

Code-writing model:
    Claude
```

Role assignments are process configuration, not Billaroo product decisions.

## Artifact policy

Claude deliveries use repository-overlay ZIP archives:

- changed/new files only;
- repository-relative paths;
- no wrapper directory;
- no generated artifacts;
- deletions and renames reported separately.

## Slice policy

New multi-slice feature work normally uses future-bound top-down sequencing:

1. smallest justified API boundary, optionally with tested stubs;
2. required frozen validated records;
3. core implementation;
4. integration, public documentation, and quality-gate finish.

Stages may be combined when separation would be ceremonial.

## Review concerns

Billaroo reviews pay particular attention to:

- semantic action boundaries;
- deterministic state transitions;
- duplicated state representations drifting apart;
- declared grain of every emitted table;
- separation of raw operational facts from hidden truth;
- scope creep into PostgreSQL, dbt, distributed processing, or speculative
  frameworks;
- stale README claims;
- alignment between `scripts/checkin.sh` and GitHub Actions.

## Current governance note

The overlay-ZIP policy and feature-slicing policy belong to this LLM governance
repository.

They should not be added to Billaroo's product design log merely because they
affect how Billaroo slices are delivered.
