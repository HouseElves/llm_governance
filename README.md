# LLM Governance

**Working draft: cross-project governance for AI-assisted software development.**

This repository documents and constrains the process used to specify, generate,
review, correct, and accept software produced with large language models.

It governs the development process. It does not replace the architecture,
constitution, or design log of any project developed under it.

## Core distinction

Two systems are being designed:

1. the software product; and
2. the AI-assisted process that produces the software product.

Product governance answers questions such as:

- What is valid domain state?
- Which dependencies are permitted?
- What must be deterministic?
- Which architectural boundaries must the implementation preserve?

LLM governance answers different questions:

- Which model performs each role?
- What information does each role receive?
- How is a feature divided into reviewable slices?
- What artifact must the code writer deliver?
- How is generated work evaluated?
- What authority may the reviewer exercise?
- How are speculative risks escalated?
- How are corrections requested and verified?
- Which decisions are durable across projects?

The two systems interact, but their decisions belong in different records.

## Information layers

The process uses three information layers.

### 1. Product governance

Visible to implementation and review roles.

Examples:

- project charter;
- design constitution;
- design log;
- repository state;
- current feature decisions.

### 2. Compiled slice contract

Visible to the code-writing model.

A slice contract contains only the information needed to perform the current
assignment:

- objective;
- repository state relevant to the task;
- files permitted or expected to change;
- accepted public APIs, records, observable behavior, and invariants;
- evidence and tests required;
- explicit non-goals;
- acceptance criteria;
- delivery format.

The slice contract is an output of governance. It is not the governance source.

### 3. LLM metagovernance

Visible to the human owner and architecture/review roles.

Examples:

- model-role separation;
- prompt-construction rules;
- evaluator strategy;
- artifact-handoff policy;
- review heuristics and reviewer-authority limits;
- speculative-risk escalation;
- correction policy;
- context-handoff policy.

The code-writing model receives the compiled consequences of these policies,
not the private rationale or evaluator strategy behind them.

## Review authority

The reviewer enforces the accepted contract and established conventions. It
does not strengthen those conventions through correction prompts.

A blocker requires both an existing governing authority and a demonstrated
defect on a supported path, failed gate, governance violation, or false public
claim. Speculative risks go first to the human owner in a short decision
question.

Implementation prompts likewise specify outcomes and boundaries, not private
helper topology. The code writer owns reasonable internal design choices within
the visible contract.

## Repository layout

```text
llm_governance/
    README.md
    governance_constitution.md
    governance_log.md

    roles/
        human_owner.md
        architect_reviewer.md
        code_writer.md

    policies/
        prompt_compilation.md
        artifact_delivery.md
        slice_sequencing.md
        review_and_correction.md
        context_handoff.md

    templates/
        implementation_slice_prompt.md
        correction_prompt.md
        continuation_prompt.md
        slice_review_checklist.md

    projects/
        billaroo.md

    examples/
        billaroo/
            cancellation_round.md
```

## Status

This is a working draft built from practices already exercised on several
portfolio projects. It should evolve through numbered governance decisions,
not through silent rewrites of established policy.

The repository initially contains prose and templates only. It deliberately
does not contain a prompt generator, schema language, CLI, workflow engine, or
model-specific automation. Those abstractions may be introduced only after
repeated real use exposes stable requirements.

## Using this repository

For a new project:

1. Read `governance_constitution.md`.
2. Create a project profile under `projects/`.
3. Identify the project's own charter, constitution, design log, and quality
   gates.
4. Compile each implementation slice using
   `templates/implementation_slice_prompt.md`.
5. Require artifact delivery according to
   `policies/artifact_delivery.md`.
6. Review the delivered artifact using
   `templates/slice_review_checklist.md`.
7. Qualify blockers against existing authority and a demonstrated supported
   path.
8. Ask the human owner a short question before turning speculative risk into a
   generator constraint.
9. Produce a bounded correction prompt only for confirmed defects.
10. Record cross-project process changes in `governance_log.md`.
11. Record product-specific changes in the governed project's own design log.

## Naming

Governance decisions use stable IDs `G1`, `G2`, and so on.

Project design decisions retain their own project-local namespaces, such as
Billaroo's `D1`, `D2`, and so on.

This prevents process decisions from being mistaken for product architecture.
