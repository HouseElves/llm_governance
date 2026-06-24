# LLM Governance Log

**Status: working draft**

This log records cross-project decisions about the AI-assisted development
process.

Decision IDs are stable. New refinements receive new IDs. Existing decisions
are not silently rewritten to conceal how the process evolved.

## Decisions

### G1. Separate Product Design From LLM Metadesign

Product architecture and AI-development process governance are distinct
decision domains.

#### Rationale

A project design log should explain why the product has a particular contract,
dependency boundary, state model, or runtime behavior.

It should not accumulate decisions about ZIP handoffs, model assignment,
prompt slicing, or evaluator strategy. Those decisions apply across projects
and govern the process rather than the product.

#### Consequences

- Product decisions remain in project-local governance.
- Cross-project process decisions live here.
- A process rule may affect repository shape without becoming a product-design
  decision.
- Project profiles record how general governance is instantiated locally.

#### Revisit When

A process decision proves meaningful only for one project and cannot be stated
without project-specific product semantics.

---

### G2. Code Writers Receive Compiled Slice Contracts

The code-writing model receives a compiled assignment rather than the complete
metagovernance source.

#### Rationale

The writer needs relevant project facts, product constraints, scope, tests,
acceptance criteria, and artifact requirements.

It does not need the private evaluator heuristics or the rationale for model
role separation. Exposing those details creates incentives to anticipate
later slices, optimize presentation for the reviewer, or imitate the review
process rather than simply satisfy the assignment.

#### Consequences

A slice prompt is treated as a compiled artifact produced from:

```text
project state
+ project governance
+ LLM governance
+ current objective
+ human judgment
```

The prompt contains the contract, not the compiler internals.

#### Revisit When

A code-writing model cannot perform a task correctly without understanding a
governance rationale that has been withheld. In that case, expose the minimum
necessary rationale in the slice contract.

---

### G3. Code Generators Do Not Receive Private Evaluator Strategy

Private review heuristics, anticipated failure modes, and correction tactics
are withheld from the code-writing role unless they are themselves part of
the product contract.

#### Rationale

Role separation is weakened when the generator is taught how its output will
be adversarially evaluated.

The writer should know every requirement it must satisfy, but not every tactic
used to verify that satisfaction.

#### Consequences

- Acceptance criteria are visible.
- Hidden requirements are forbidden.
- Private detection tactics remain private.
- A failure caused by an unstated product requirement is a prompt defect, not
  a generator defect.

#### Revisit When

A review heuristic is repeatedly used as a de facto requirement. It should
then be promoted into an explicit visible acceptance criterion.

---

### G4. Implementation Deliveries Use Repository-Overlay ZIP Archives

Implementation slices are delivered as ZIP archives containing only new and
changed repository files at repository-relative paths, with no enclosing
wrapper directory.

#### Rationale

Overlay ZIPs provide a mechanical installation step and an explicit review
surface:

```bash
unzip -o slice_name.zip
```

They avoid incomplete patch application, reduce accidental rollback of
unchanged files, and make it obvious which files the code writer claims to
have changed.

#### Consequences

- The archive contains no unchanged files.
- Paths begin at the repository root.
- Generated artifacts, caches, editor state, and explanatory files are
  excluded.
- Deletions and renames are reported separately because overlay extraction
  cannot remove files.
- Executable-mode requirements are reported and verified separately when
  relevant.

#### Revisit When

A project requires reliable deletion, rename, symlink, binary-mode, or file
permission semantics that ZIP overlay cannot represent safely.

---

### G5. New Feature Contexts Use Future-Bound Top-Down Slicing

A new multi-slice feature normally begins by establishing the smallest
justified future API boundary before substantial implementation.

#### Rationale

In AI-assisted work, a narrow future boundary prevents the code writer from
wandering into adjacent feature areas or inventing speculative architecture.

The boundary provides a stable review target for later implementation slices.

#### Consequences

- The first slice may establish explicit `NotImplementedError` stubs.
- Companion tests assert that the stubs exist and remain unimplemented.
- Only APIs justified by the current feature are carved out.
- Future operations, registries, plugins, and generic backends are not
  predeclared.

#### Applicability

This policy is intended for new multi-slice feature seams. It is not required
for:

- documentation-only work;
- defect correction;
- a tiny internal helper;
- a local validation change;
- a small emitter change;
- mechanical refactoring of an already-established API.

#### Revisit When

Stub-first work repeatedly freezes incorrect APIs before implementation
pressure is understood.

---

### G6. Data Contracts Follow the Feature Boundary

After the feature API boundary is established, the next slice introduces only
the frozen data structures and validation required by that boundary.

#### Rationale

Separating data shape from behavior makes the review order explicit:

1. what the feature boundary is;
2. what data crosses it;
3. how behavior is implemented.

This is especially useful for intent records, action results, emitted facts,
configuration, and simulation state.

#### Consequences

- Dataclasses are not introduced merely because a "contract slice" exists.
- Project-standard validation mechanisms are used where applicable.
- No speculative fields are added for future operations.
- The API-boundary and data-contract slices may be combined when either would
  otherwise be trivial.

#### Revisit When

A project uses a different contract mechanism or the feature cannot be
understood without an executable implementation spike.

---

### G7. Review Reads Delivered Files Fresh

The reviewer treats the submitted archive as new evidence and reads the
delivered files rather than relying on the writer's summary or a previous
version held in memory.

#### Rationale

Model and human memory are both vulnerable to stale assumptions. Fresh file
inspection catches:

- omitted changes;
- accidental rollback;
- stale documentation;
- widened APIs;
- unsupported claims;
- hidden generated artifacts.

#### Consequences

The reviewer:

- inventories the archive;
- compares it with the slice contract;
- reads the changed files;
- runs the available quality gates;
- distinguishes blockers from optional polish.

#### Revisit When

Automated provenance and reproducible build infrastructure make archive-level
inspection redundant. File-level semantic review remains required.

---

### G8. Correction Prompts Preserve the Accepted Boundary

A correction prompt fixes identified defects without silently broadening or
redesigning the feature.

#### Rationale

A broad correction request encourages a code-writing model to replace working
parts, re-litigate accepted design, or introduce a second implementation
strategy.

#### Consequences

Correction prompts identify:

- observed defect;
- governing rule or failed acceptance criterion;
- required behavior;
- allowed file surface;
- required tests;
- explicit non-goals.

#### Revisit When

The defect proves that the accepted feature boundary itself is invalid. The
work then returns to architecture rather than being disguised as correction.

---

### G9. Generator Reports Are Advisory

A code writer's change summary and test report are useful navigation aids but
are not acceptance evidence.

#### Rationale

A generator may misunderstand what changed, omit files, report commands it did
not run, or evaluate the implementation according to its own intent rather
than the actual contract.

#### Consequences

Independent review verifies all load-bearing claims.

#### Revisit When

Cryptographically attested execution environments provide trustworthy command
and artifact provenance. Semantic correctness still requires independent
review.

---

### G10. Governance Begins as Documents and Templates

The initial governance implementation is prose, decision records, project
profiles, checklists, and prompt templates.

#### Rationale

The process is still being discovered. Automating it now would encode unstable
assumptions and turn a governance experiment into a tooling project.

#### Consequences

No prompt DSL, database, workflow engine, CLI, or model router is introduced
until repeated manual use exposes stable structure.

#### Revisit When

At least three governed projects repeat the same mechanical work and the
automation boundary can be described without project-specific exceptions.

---

### G11. Blocking Review Findings Require Existing Authority

A review finding blocks acceptance only when it demonstrates a violation of an
existing visible requirement or established repository convention.

#### Rationale

The reviewer is powerful enough to create scope creep. A hypothetical misuse,
possible future pressure, or newly preferred stricter rule can be mistaken for
a defect and converted into generator work.

That is especially costly when implementation-model capacity is scarce. The
reviewer must distinguish a defect in the submitted artifact from a desire to
strengthen the governing contract.

#### Consequences

Before classifying a finding as a blocker, the reviewer identifies:

- the slice criterion, project rule, design decision, quality gate, or
  established convention that governs it; and
- the supported path, incorrect output, failed invariant, false claim, or
  concrete repository state that demonstrates the violation.

If the finding depends on first changing or strengthening the convention, it is
not yet a blocker.

#### Revisit When

A class of defects repeatedly escapes review because the governing authority is
implicit or scattered. The response is to clarify that authority, not to permit
reviewers to invent requirements ad hoc.

---

### G12. Speculative Risks Escalate to the Human Owner First

A speculative defect scenario is presented to the human owner before it is
turned into a correction request for the code writer.

#### Rationale

Reviewer uncertainty belongs in the architecture conversation, not in the
implementation queue. Using the code-writing model to explore an unsettled
review theory wastes budget, contaminates context, and can create unnecessary
cross-cutting changes.

#### Consequences

The reviewer asks one short question containing:

- the speculated scenario;
- the difficulty it may present;
- one proposed response and its scope or cost; and
- the practical consequence of doing nothing.

The human owner then chooses whether to:

- strengthen the convention;
- retain case-by-case reviewer enforcement;
- accept the risk;
- defer the question.

The code writer is contacted only after the requirement is settled.

#### Revisit When

The escalation format becomes too terse to support informed decisions. Follow-up
questions remain available; the initial escalation should still be brief.

---

### G13. Slice Prompts Specify Contracts, Not Private Implementation Topology

The architect/reviewer acts as program and development manager for the slice,
not as the implementing engineer.

#### Rationale

Prompts that prescribe private classes, helper decomposition, validation order,
and exhaustive tests effectively write the implementation in prose. They reduce
the code writer to transcription, blur responsibility, and make prompt defects
look like implementation defects.

#### Consequences

Slice prompts normally specify:

- the objective and accepted starting state;
- observable behavior and invariants;
- accepted public APIs and records;
- dependency and scope boundaries;
- properties the tests must demonstrate;
- acceptance gates and artifact delivery.

Private topology is prescribed only when it is itself an accepted product or
architecture decision.

Prompt length should remain proportionate to the slice. Additional detail must
earn its place by defining an externally meaningful contract or preventing a
known, demonstrated source of drift.

#### Revisit When

A code writer repeatedly produces incompatible private structures despite a
clear observable contract. The human owner may then promote the required
topology into an explicit architectural decision.

---

### G14. Review Findings Identify Their Source

Review reports distinguish where a problem originated before assigning
correction work.

#### Rationale

Not every failed outcome is a code-writer defect. A bad prompt, reviewer
misunderstanding, unresolved design pressure, or stale public boundary can all
produce an unacceptable artifact.

Misclassification sends the wrong correction to the wrong role and obscures
what the governance process itself must improve.

#### Consequences

Findings are classified as one of:

- artifact defect;
- prompt defect;
- reviewer misunderstanding;
- unresolved design pressure;
- speculative risk;
- optional polish.

Only confirmed artifact defects normally enter a correction prompt. Prompt
defects are repaired in prompt compilation. Reviewer misunderstandings are
withdrawn. Design pressure returns to the human owner. Speculative risks follow
G12.

#### Revisit When

The categories prove too fine-grained to improve decisions. They may be merged,
but the distinction between implementation defect and process defect remains.
