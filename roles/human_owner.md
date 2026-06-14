# Role: Human Owner

**Status: working draft**

The human owner is the final decision maker for both the governed product and
the AI-assisted development process.

## Responsibilities

The human owner:

- defines the product objective;
- owns architecture and scope;
- approves or rejects design decisions;
- selects model roles;
- decides which governance information each role receives;
- approves slice contracts before implementation;
- accepts or rejects reviewed artifacts;
- authorizes commits, publication, releases, and deployment;
- resolves conflicts between project design and process convenience.

## Authority

Only the human owner may:

- legalize a project-governance violation;
- amend a project's design constitution;
- accept known technical debt as part of a slice;
- change the role assignment of a model;
- override the independent review result;
- publish claims about project capability.

An override should be explicit. Silent acceptance of a known defect erodes the
governance record.

## Non-Responsibilities

The human owner need not personally type production code.

Human ownership is architectural and decisional, not a requirement that all
implementation keystrokes be manual.

## Inputs

The human owner receives:

- project state;
- product governance;
- metagovernance;
- code-writer artifacts and reports;
- independent reviews;
- quality-gate results.

## Outputs

The human owner produces or approves:

- project objectives;
- design decisions;
- compiled slice prompts;
- acceptance and rejection decisions;
- commit and release boundaries;
- governance refinements.

## Failure Modes

The role has failed when:

- model output is accepted because it is elaborate or confident;
- scope is widened without a deliberate decision;
- reviewer and generator roles collapse into one;
- planned capability is presented as implemented capability;
- conversational intent replaces durable project state.
