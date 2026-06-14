# Policy: Review and Correction

**Status: working draft**

Review evaluates the delivered artifact independently against the repository,
project governance, and slice contract.

## Review order

### 1. Inventory

Inspect the ZIP before extraction.

Confirm:

- expected paths;
- no wrapper directory;
- changed/new files only;
- no generated artifacts;
- separately reported deletions and executable modes.

### 2. Read fresh

Read every submitted file from the delivered artifact.

Do not rely on:

- a prior archive;
- conversational memory;
- the writer's summary;
- the writer's explanation of intended behavior.

### 3. Compare against the slice contract

Check:

- objective;
- required APIs;
- tests;
- acceptance criteria;
- explicit non-goals;
- permitted file surface.

### 4. Compare against product governance

Check:

- design constitution;
- design log;
- dependency direction;
- naming rules;
- validation rules;
- determinism requirements;
- documentation honesty.

### 5. Run verification

When possible:

- compile;
- run focused tests;
- run the full test suite;
- run branch coverage;
- run lint;
- run smoke tests;
- inspect generated artifacts;
- inspect repository status.

### 6. Classify findings

#### Blocker

Must be corrected before acceptance.

Examples:

- wrong behavior;
- governance violation;
- missing required test;
- scope drift;
- stale public claim;
- failed quality gate;
- archive contamination.

#### Optional polish

Does not block the current slice.

Examples:

- wording improvement;
- harmless refactor;
- additional test beyond the contract;
- future extensibility idea.

Optional polish should not be smuggled into a correction prompt as mandatory
work.

## Correction prompt structure

A correction prompt should state:

1. the slice being corrected;
2. files that were reviewed;
3. blocking defect;
4. evidence;
5. governing rule or failed criterion;
6. required correction;
7. files permitted or expected to change;
8. tests required;
9. explicit non-goals;
10. artifact-delivery contract;
11. verification required.

## Correction boundaries

A correction prompt preserves accepted work unless modification is required to
fix the blocker.

It must not invite:

- unrelated cleanup;
- API redesign without architectural review;
- speculative frameworking;
- implementation of the next slice;
- rewriting all files for stylistic consistency.

## Acceptance report

An accepted slice report should state:

- what was verified;
- commands run;
- any limitations;
- any non-blocking follow-up;
- whether the slice is ready to commit.

The reviewer does not claim a clean working tree or successful push without
observing it.
