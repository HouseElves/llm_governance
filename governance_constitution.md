# LLM Governance Constitution

**Status: working draft**

This constitution records durable rules for AI-assisted software development
across governed projects.

These rules constrain the process that produces software. They do not replace
a governed project's own design constitution or design log.

## 1. Human Ownership

A human owner retains final authority over:

- project objectives;
- architecture;
- design decisions;
- scope;
- acceptance;
- publication;
- release and deployment.

A model may propose, generate, review, or critique. It does not own the project.

## 2. No Model Evaluates Its Own Implementation

The model that generates implementation work does not provide the final
evaluation of that work.

Generator self-reports may be useful evidence about intent, but they are not
acceptance evidence.

An independent review role reads the delivered files and evaluates them
against repository state, project governance, and the slice contract.

## 3. Repository State Is Authoritative

The current repository and its durable governance artifacts outrank:

- model memory;
- conversational summaries;
- generated change reports;
- assumptions from earlier slices;
- intended but uncommitted design.

Review begins from the actual submitted files and current repository state.

## 4. Product Design and LLM Metadesign Are Separate

Product-design decisions belong in the governed project's own architecture and
decision records.

Prompt, role, handoff, review, and correction decisions belong in this
governance repository.

A process decision is not added to a project's design log merely because its
effects are visible in the repository.

## 5. Code Writers Receive Compiled Slice Contracts

A code-writing model receives the current assignment, relevant product
governance, required constraints, and delivery contract.

It does not require the full metagovernance source that selected or shaped the
assignment.

The prompt should expose enough information to perform the work correctly and
no more evaluator strategy than the task requires.

## 6. Scope and Non-Goals Are Explicit

Every implementation slice states:

- its objective;
- the intended code surface;
- explicit non-goals;
- acceptance criteria.

A clever implementation outside the slice boundary is still scope drift.

## 7. Work Is Divided Into Independently Reviewable Slices

A slice has one coherent purpose and leaves the project in an acceptable state.

Each accepted slice preserves the governed project's required quality gates
and public honesty.

Large unreviewable feature drops are rejected even when they appear complete.

## 8. Complete Replacement Artifacts Are Preferred

When a file changes, the code writer normally delivers the complete
replacement file rather than an incremental patch fragment.

The artifact handoff must make the submitted review surface explicit and
mechanically applicable.

## 9. Generated Claims Are Not Evidence

Statements such as "all tests pass," "coverage is 100%," or "no other files
changed" must be verified independently when the environment permits.

A model's narrative is not a substitute for:

- reading the files;
- inspecting the archive;
- running tests;
- running quality gates;
- checking repository status.

## 10. Corrections Are Bounded

When a slice fails review, the correction request identifies:

- blocking defects;
- the required correction;
- files permitted or expected to change;
- invariants that must remain untouched;
- verification required.

A correction prompt does not reopen the whole feature unless the feature
boundary itself has proved invalid.

## 11. Established Decisions Are Not Silently Rewritten

Cross-project governance decisions use stable numbered records.

A refinement or reversal is recorded as a new decision or as an explicit
status change that preserves the prior record.

Project-specific design decisions follow the governed project's own decision
policy.

## 12. Private Evaluator Strategy Is Need-to-Know

The code-writing model receives task constraints, not the private reasoning
used to detect model failure modes or choose review tactics.

This is information separation, not deception. The writer receives the full
contract it must satisfy.

## 13. Abstractions Must Earn Their Existence

Governance starts as prose, checklists, and templates.

A prompt compiler, schema, CLI, workflow engine, or automated evaluator is
introduced only after repeated use demonstrates a stable requirement.

The governance system must not become a framework project merely because it
governs frameworks.

## 14. Context Handoffs Are Explicit

When work moves to a new model context, the continuation material states:

- the current repository state;
- accepted decisions;
- current objective;
- outstanding work;
- role of the new context;
- boundaries that must not be reopened without cause.

A continuation prompt transfers state. It does not pretend conversational
memory is durable governance.

## 15. Public Claims Must Match Accepted Capability

Documentation and portfolio claims describe accepted, committed capability.

Planned architecture is labeled as planned.

A generated or reviewed-but-uncommitted feature is not public capability.
When public documentation is deliberately deferred to an immediate finish
slice, the intermediate state is held from publication until the public surface
is accurate again.

## 16. Reviewer Authority Is Bounded

A reviewer enforces existing slice requirements, project governance, and
established repository conventions.

A blocking finding requires:

- an identifiable governing authority; and
- a demonstrated defect on a supported path, a failed gate, an actual
  governance violation, or a false public claim.

A reviewer does not strengthen or reinterpret a convention through a correction
prompt. A speculative risk is presented briefly to the human owner before the
code writer is asked to act.

Until the human owner decides otherwise, speculative risk is not a blocker.

## 17. Slice Prompts Specify Contracts, Not Private Topology

A compiled slice prompt states observable behavior, accepted public APIs,
invariants, evidence required, non-goals, and delivery requirements.

Private helper structure, class decomposition, control-flow mechanics, and
exhaustive test implementation remain with the code writer unless that topology
is itself an accepted architectural decision.
