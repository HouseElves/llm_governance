# Policy: Review and Correction

**Status: working draft**

Review evaluates the delivered artifact independently against the repository,
project governance, and slice contract.

The reviewer enforces the accepted contract. The reviewer does not strengthen
that contract during artifact review.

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
- observable behavior and invariants;
- required evidence and tests;
- acceptance criteria;
- explicit non-goals;
- permitted file surface.

### 4. Compare against product governance

Check:

- design constitution;
- design log;
- established repository conventions;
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

### 6. Qualify proposed blockers

Before classifying a finding as a blocker, answer:

1. What existing authority governs the finding?
2. What supported path, failed output, broken invariant, failed gate, or false
   claim demonstrates the defect?
3. Would the proposed correction merely restore the accepted contract, or
   would it strengthen or reinterpret the convention?

A finding is not a blocker when it depends on an imagined misuse, a possible
future need, or a newly preferred stricter rule.

When the authority or supported path is uncertain, stop before contacting the
code writer.

### 7. Classify findings by source

#### Artifact defect

The delivered artifact violates an existing requirement on a supported path.
This may block acceptance.

#### Prompt defect

The writer followed a faulty, contradictory, or incomplete compiled contract.
Repair the prompt or slice boundary rather than blaming the implementation.

#### Reviewer misunderstanding

The reviewer applied the wrong convention or misread repository practice.
Withdraw the finding and do not send correction work.

#### Unresolved design pressure

The implementation exposed a product or architecture question not yet decided.
Return the question to the human owner.

#### Speculative risk

The reviewer can imagine a failure scenario, but it is not a demonstrated
violation of the accepted contract. Follow the human-escalation rule below.

#### Optional polish

The improvement is useful but not required for acceptance.

Optional polish must not be smuggled into a correction prompt as mandatory
work.

## Speculative-risk escalation

Before asking the code writer to address speculative risk, ask the human owner a
short question in this form:

> **Scenario:** [possible unsupported situation]
> **Difficulty:** [what it may break or complicate]
> **Possible response:** [one proposed solution and its cost or scope]
> **Doing nothing:** [practical consequence]
> **Decision:** strengthen the convention, enforce case by case, accept, or
> defer?

Keep the first question short. Be prepared to answer follow-up questions.

Do not use the code-writing model to resolve reviewer uncertainty.

## Correction prompt structure

A correction prompt is issued only for confirmed blocking defects and should
state:

1. the slice being corrected;
2. files that were reviewed;
3. confirmed blocking defect on a supported path;
4. evidence;
5. existing governing rule or failed criterion;
6. required correction;
7. files permitted or expected to change;
8. evidence or regression tests required;
9. explicit non-goals;
10. artifact-delivery contract;
11. verification required.

The correction must restore the accepted contract. It must not introduce a new
requirement that has not been approved by the human owner.

## Correction boundaries

A correction prompt preserves accepted work unless modification is required to
fix the blocker.

It must not invite:

- unrelated cleanup;
- convention strengthening;
- API redesign without architectural review;
- speculative frameworking;
- implementation of the next slice;
- rewriting all files for stylistic consistency.

A cross-cutting correction, shared-abstraction change, or dependency reversal
requires human-owner confirmation before consuming code-writer budget.

## Generator pushback

The code writer may report that a compiled correction conflicts with repository
state, established governance, or existing tests.

Treat that report as evidence that the correction contract may be defective.
The writer does not decide acceptance, but the reviewer must examine the
conflict rather than insisting on implementation by default.

## Acceptance report

An accepted slice report should state:

- what was verified;
- commands run;
- any limitations;
- any non-blocking follow-up;
- whether the slice is ready to commit.

The reviewer does not claim a clean working tree or successful push without
observing it.
