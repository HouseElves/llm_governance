# Policy: Slice Sequencing

**Status: working draft**

Feature work is divided into small, independently reviewable slices.

The default sequence is future-bound and top-down, but it is not a ritual that
overrides project needs.

## Default feature sequence

For a new multi-slice feature:

### Slice A: Feature boundary

Establish the smallest justified API surface.

This may use `NotImplementedError` stubs with companion tests that assert the
feature is explicitly unimplemented.

The purpose is to:

- reserve names and module ownership;
- establish import direction;
- expose signatures;
- prevent implementation from wandering into adjacent concerns.

Do not predeclare:

- unrelated future operations;
- generic plugin systems;
- backend registries;
- strategy hierarchies;
- extensibility hooks without a current consumer.

### Slice B: Data contracts

Introduce only the frozen structures required by the established boundary.

Use the governed project's validation conventions.

The purpose is to make exchanged state explicit before behavior is added.

Do not create a dataclass merely because this stage exists.

### Slice C: Core implementation

Implement the bounded behavior against the accepted API and contracts.

Prefer pure logic and explicit state transitions.

### Slice D: Integration and public finish

Wire the feature into its driver, CLI, emitter, or other end-to-end path.

Update documentation, smoke tests, quality gates, and public claims.

## Combining slices

Boundary and data-contract slices may be combined when either would otherwise
be trivial.

Examples:

- one stub and one small frozen intent record;
- a single internal feature seam with no meaningful independent contract
  review;
- a project whose standard contract mechanism makes separation artificial.

A process rule should not produce ceremonial commits.

## When stub-first does not apply

Do not force a stub slice for:

- documentation corrections;
- defect fixes;
- tiny pure helpers;
- localized validation changes;
- a small emitter extension;
- mechanical refactors behind an established API.

## Slice acceptance

Every accepted slice should:

- have one coherent purpose;
- preserve product-governance rules;
- preserve required tests and quality gates;
- leave public documentation honest;
- avoid committing generated artifacts;
- prepare rather than pre-implement later slices.

## Replanning

If implementation pressure proves the feature boundary wrong:

1. stop;
2. return to architecture;
3. record any required product decision;
4. revise the slice sequence;
5. do not disguise redesign as a correction patch.
