# Example: Compiling the Billaroo Cancellation Round

**Status: illustrative working draft**

This example shows how product governance and LLM governance combine into a
slice sequence without exposing private evaluator strategy to the code writer.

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

Relevant Billaroo rules include:

- deterministic generation;
- centralized randomness;
- explicit semantic actions;
- ordered action chains;
- actions do not manufacture analytic metrics;
- emitted tables declare grain;
- no speculative frameworking;
- committed stubs require tests.

These rules are visible to the code writer because they constrain the product.

## Metagovernance inputs

Private process rules include:

- use an independent architecture/review role;
- compile one bounded slice contract at a time;
- begin a new feature seam with a justified future API boundary;
- use overlay ZIP delivery;
- read delivered files fresh;
- keep evaluator strategy private.

The code writer receives the consequences of these rules, not this internal
explanation.

## Example sequence

### Slice 0: Documentation alignment

Correct stale public facts before feature work begins.

This is documentation-only and does not require stub-first sequencing.

### Slice 1: Feature seam and records

Because the first cancellation API and its intent/event records are small,
combine:

- explicit `NotImplementedError` feature stubs;
- companion stub tests;
- minimum frozen intent and event dataclasses;
- project-standard validation.

Do not implement monthly behavior yet.

### Slice 2: Cancellation action chain

Implement the smallest concrete ordered chain.

Do not introduce a generic action registry, plugin system, or future billing
result container.

### Slice 3: Monthly driver and event emission

Choose cancellation intents deterministically, apply the chain, and emit the
new raw lifecycle artifact.

Do not add upgrade, downgrade, reactivation, invoices, hidden truth,
PostgreSQL, or dbt.

### Slice 4: Public finish

Update README and design records, strengthen smoke testing, run the canonical
gate, inspect the output, and prepare the round for commit.

## Example code-writer visibility

The writer should receive:

- exact slice objective;
- relevant Billaroo design rules;
- expected files;
- required APIs;
- tests;
- non-goals;
- acceptance criteria;
- ZIP delivery contract.

The writer should not receive:

- why the reviewer expects a particular model failure;
- hidden heuristics for detecting scope drift;
- later correction strategy;
- a request to judge whether its own output should be accepted.

## Review lesson

The same repository artifact may reflect two kinds of rules:

- Billaroo's rule that committed stubs have tests;
- LLM governance's rule that a feature sprint may deliberately begin with
  tested stubs.

The first constrains valid Billaroo repository state.

The second constrains how implementation prompts are sequenced.
