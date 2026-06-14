# Policy: Context Handoff

**Status: working draft**

A model context is temporary. Project and governance state must survive beyond
it.

A continuation prompt transfers the minimum complete state needed for the next
context to work correctly.

## Required contents

A continuation prompt should state:

- project identity and repository;
- role of the new context;
- current accepted implementation state;
- governing product artifacts;
- accepted recent decisions;
- active objective;
- completed slices;
- outstanding slices;
- known defects or unresolved questions;
- review posture;
- explicit scope constraints;
- required artifact-delivery policy.

## What not to transfer

Avoid carrying:

- unrelated side conversations;
- stale speculative ideas;
- superseded prompts;
- private information not needed by the new role;
- evaluator strategy into a code-writer context;
- unverified claims from a previous generator.

## Role-specific handoffs

### Architecture/review context

May receive:

- full project governance;
- relevant LLM governance;
- prior review findings;
- evaluator concerns;
- candidate future work.

### Code-writer context

Receives:

- compiled slice contract;
- relevant project files or repository access;
- visible acceptance criteria;
- delivery format.

It does not receive the full private metagovernance discussion.

## Handoff verification

Before using a continuation prompt, verify that:

- decision counts and identifiers are current;
- implemented and planned capabilities are distinguished;
- referenced files exist;
- completed work is actually committed or clearly labeled uncommitted;
- the next objective is singular;
- no prior rejected design is presented as accepted.

## Durable source rule

When continuation text conflicts with the repository or durable governance
records, the repository and durable records win.
