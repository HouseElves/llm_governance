# Worked Example: Billaroo Subscriber Cancellation Round

**Status: completed process case study**

This example shows how product governance and LLM governance combined to deliver
Billaroo's first monthly lifecycle behavior without exposing private evaluator
strategy to the code writer.

It is not itself a Billaroo design decision.

## Product objective

Advance Billaroo from a deterministic starter population to its first bounded
monthly lifecycle behavior:

```text
subscriber cancellation
    -> explicit semantic action chain
    -> updated final state
    -> lifecycle event emission
```

## Product constraints

Relevant Billaroo rules included:

- deterministic generation;
- centralized randomness;
- explicit semantic actions;
- ordered action chains;
- actions do not manufacture analytic metrics;
- emitted tables declare grain;
- no speculative frameworking;
- committed stubs require tests.

These rules were visible to the code writer because they constrained the
product.

## Metagovernance inputs

Private process rules included:

- use an independent architecture/review role;
- compile one bounded slice contract at a time;
- begin a new feature seam with a justified future API boundary;
- use overlay ZIP delivery;
- read delivered files fresh;
- keep evaluator strategy private.

The code writer received the consequences of these rules, not this internal
explanation.

## Completed sequence

### Slice 0: Documentation alignment

Stale public facts were corrected before feature work began.

This was documentation-only and did not require stub-first sequencing.

### Slice 1: Feature seam and records

The first cancellation boundary introduced:

- explicit `NotImplementedError` feature stubs;
- companion stub tests;
- minimum frozen intent and event dataclasses;
- project-standard validation.

Monthly behavior remained unimplemented.

### Slice 2: Cancellation action chain

The smallest concrete ordered chain was implemented:

1. atomically deactivate the subscriber and end active subscriptions;
2. emit one deterministic `subscriber_cancelled` event.

No generic action registry, plugin system, transaction framework, or future
billing result container was added.

### Slice 3: Monthly driver and event emission

The driver selected cancellation intents deterministically, applied the chains,
and emitted the lifecycle-event CSV and manifest entry.

Unsupported monthly transitions failed loudly.

Because the prompt deliberately deferred public documentation, this slice was
held from publication until Slice 4 restored the public surface.

### Slice 4: Public finish

The README and demo workflow were aligned with actual capability, smoke testing
was strengthened, and the canonical local/CI gate remained unified.

The completed baseline deterministically emitted four cancellation events.

## Prompt lesson: specify the contract, not the implementation

The first Slice 2 prompt was too large. It prescribed private action class
names, validation sequence, object-replacement mechanics, and an exhaustive test
list.

The replacement prompt retained:

- effective-date semantics;
- atomic state and event invariants;
- deterministic identity;
- action ordering;
- fail-loud boundaries;
- non-goals and quality gates.

It returned private helper and class topology to the code writer. The resulting
implementation was simpler and better owned by the generating role.

## Review lesson: speculative defects are not blockers

Two review findings incorrectly promoted unsupported scenarios into required
corrections:

- wrongly typed direct construction was treated as a supported production path;
- valid direct construction in validation tests was treated as contrary to the
  convention.

Neither was a demonstrated defect under the accepted project rules.

The corrected governance rule is:

1. identify the existing governing authority;
2. demonstrate the defect on a supported path or as an actual false claim;
3. confirm that the proposed correction restores rather than strengthens the
   convention.

If those conditions are not met, the reviewer asks the human owner a short
speculative-risk question before contacting the code writer.

## Defect-source lesson

The round exposed several distinct sources of problems:

- an artifact defect when the event builder accepted a remaining active
  feature subscription;
- a prompt defect when Slice 3 was told not to update documentation that it
  made stale;
- a reviewer misunderstanding around `_Validated` construction;
- a correction-induced architecture defect when that misunderstanding produced
  a reverse model/actions dependency.

Classifying the source prevented later corrections from blaming the wrong role.

## Code-writer pushback

The code writer correctly rejected a correction that would have weakened
isolated validation tests to satisfy an over-narrow reviewer interpretation.

That pushback was treated as evidence that the correction contract was faulty,
not as self-approval of the artifact.

## Example code-writer visibility

The writer should receive:

- exact slice objective;
- relevant Billaroo design rules;
- expected file surface;
- accepted public APIs and observable behavior;
- properties the tests must demonstrate;
- non-goals;
- acceptance criteria;
- ZIP delivery contract.

The writer should not receive:

- why the reviewer expects a particular model failure;
- hidden heuristics for detecting scope drift;
- later correction strategy;
- speculative scenarios not yet accepted as requirements;
- a request to judge whether its own output should be accepted.

## Final result

The round produced a deterministic, cancellation-only monthly simulation path
with an explicit semantic action chain, final-state extracts, lifecycle events,
manifest integration, CLI demonstration, and public documentation.

It did not introduce upgrades, billing, hidden truth, PostgreSQL, dbt,
distributed execution, or generic frameworking.
