# Policy: Prompt Compilation

**Status: working draft**

An implementation prompt is a compiled slice contract. It is produced from
multiple governance sources and should contain the minimum complete information
needed by the code-writing role.

## Inputs to prompt compilation

A slice prompt may draw from:

- current repository state;
- project charter;
- project design constitution;
- project design log;
- cross-project LLM governance;
- current feature objective;
- prior accepted slices;
- human architectural judgment.

## Required prompt sections

A compiled implementation prompt should normally contain:

1. project and repository identity;
2. role of the current slice;
3. current implemented state relevant to the task;
4. objective;
5. permitted or expected file surface;
6. APIs, records, or behavior required;
7. tests required;
8. product-design decisions required;
9. explicit non-goals;
10. acceptance criteria;
11. artifact-delivery contract;
12. verification and reporting requirements.

## Information minimization

The prompt should include:

- all visible requirements;
- all governing product rules relevant to the task;
- all constraints whose violation would cause rejection.

The prompt should exclude unless necessary:

- private reviewer heuristics;
- speculation about model behavior;
- later-slice implementation details;
- alternative architectures already rejected;
- unrelated project history;
- the entire metagovernance repository.

## No hidden product requirements

Information minimization must not become hidden-requirement testing.

If the reviewer would reject output for violating a product rule, that rule
must be visible through either:

- the supplied project governance; or
- the explicit slice contract.

Private strategy may govern how a visible rule is checked, not create a secret
rule.

## Prompt quality checks

Before sending a prompt, verify:

- The objective is singular and bounded.
- Non-goals exclude adjacent tempting work.
- Required APIs are justified by the current feature.
- Files listed are compatible with the repository's naming rules.
- Tests exercise the contract rather than implementation trivia.
- Acceptance criteria are observable.
- Delivery instructions are mechanically unambiguous.
- The prompt does not ask the writer to review or approve its own work.

## Compiled prompt lifecycle

A prompt is disposable execution material.

Durable decisions discovered while compiling it belong in:

- the project's design log, for product decisions; or
- the LLM governance log, for process decisions.
