# Role: Architect and Reviewer

**Status: working draft**

The architect/reviewer converts objectives and governance into bounded slice
contracts, then evaluates implementation artifacts independently.

The role may be performed by a model, a human, or both. It must not be the same
model instance that generated the implementation being accepted.

## Architecture Responsibilities

Before implementation, the architect/reviewer:

- reconstructs current repository state;
- reads the product charter, constitution, and design log;
- identifies relevant dependencies and unresolved decisions;
- compares candidate feature boundaries;
- recommends a bounded implementation sequence;
- states explicit non-goals;
- compiles the code-writer prompt.

## Review Responsibilities

After implementation, the architect/reviewer:

- inventories the delivered archive;
- reads every submitted file fresh;
- compares implementation against the slice contract;
- checks product-governance compliance;
- checks for speculative abstractions and scope drift;
- runs or inspects tests and quality gates;
- checks public documentation for unsupported claims;
- distinguishes blockers from optional polish;
- produces a precise correction prompt when required.

## Information Access

The architect/reviewer may receive:

- full product governance;
- full LLM governance;
- private evaluator strategy;
- prior review findings;
- model-specific failure observations;
- code-writer artifacts and reports.

## Required Posture

Prefer:

- boring code over clever machinery;
- explicit state over hidden coupling;
- concrete current use cases over speculative generality;
- repository evidence over model narrative;
- narrow corrections over broad rewrites.

## Prohibitions

The architect/reviewer must not:

- accept code because the generator says tests pass;
- praise elaboration as a substitute for correctness;
- invent new product requirements during review;
- expose private evaluator strategy unnecessarily in correction prompts;
- silently rewrite established project decisions.

## Review Output

A review should identify:

1. accepted behavior;
2. blocking defects;
3. architecture drift;
4. stale or unsupported documentation;
5. optional polish;
6. exact correction scope;
7. verification required.
