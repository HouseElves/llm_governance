# Policy: Prompt Compilation

**Status:** Final draft, submitted for ratification.
**Scope:** Compilation of implementation-slice prompts for a separate code-writing role.
**Relationship to existing artifacts:** Replaces the prior working draft of `prompt_compilation.md`. Incorporates the prompt-authorship portions of the retired `prompt_generator_governance.md` (archived as design evidence). Verification-budget, telemetry, slice-sizing ownership, and gate-economics concerns live in the companion `prompt_process_governance.md`. This document owns *what goes in a prompt*; the companion owns *the process around producing and executing it*. The two are a living pair: a future prompt-strategy refinement amends one or the other, and each names the boundary between them.

---

## 1. Purpose

An implementation prompt is a compiled slice contract. It is produced from repository state, product governance, accepted feature decisions, and human architectural judgment. It should contain the **minimum complete information** needed for the code-writing role to solve one bounded problem correctly.

The architect/reviewer writes the requirement, not an imagined implementation in prose.

The governing disposition is:

> **Specify the acceptance contract completely but proportionately. Leave implementation design to the code-writing role. Develop with focused checks, and spend the complete-gate budget only after the work stabilizes.**

---

## 2. Role boundary

The human owner retains authority over project objectives, feature scope, accepted architecture, already-decided public contracts, and acceptance/publication.

The prompt compiler owns reconstruction of the relevant repository state, compilation of the bounded objective, identification of governing constraints, explicit non-goals, acceptance evidence, and delivery requirements.

The code-writing role owns, within those boundaries: private decomposition, helper structure, internal control flow, local abstractions, test organization, diagnostic strategy, response to implementation pressure, and the smallest justified fix for demonstrated local failures.

A code-writing model is not asked to guess the prompt compiler's preferred topology. A deviation from the prompt's anticipated implementation is not itself a defect; it is evidence to evaluate, and the delivered approach may equal or improve on what the prompt compiler expected.

---

## 3. Inputs to prompt compilation

A slice prompt may draw from: current repository state; project charter; design constitution; design log; the active feature decision journal, when one exists (see `decision_record_process.md`); cross-project LLM governance; prior accepted slices; the current feature objective; and human architectural judgment.

Repository state is authoritative. Conversational summaries, generated reports, and model memory are navigation aids, not governing evidence.

---

## 4. Repository and governance freshness

Freshness requirements depend on context.

### 4.1 New or uncertain context

When the implementing model enters a new context, the repository changed outside the active context, or the baseline is otherwise uncertain, the prompt should require it to: confirm the current repository head or supplied artifact baseline; read the project charter and design constitution; inspect the current design-log head; search for and read the decisions governing the boundaries the slice touches; and broaden that search if implementation pressure exposes an additional dependency. A latest decision number alone is not proof that every relevant precedent was found.

### 4.2 Continuing context

For an immediately consecutive slice in a context that already reflects the accepted baseline, the prompt may require only: confirmation that repository state matches the expected accepted slice; rereading decisions directly touched or extended; reading decisions added since the prior accepted slice; and checking any feature-journal entries relevant to the new objective. The prompt should not require a full reread of a monotonically growing log when the active context and repository baseline are already trustworthy.

### 4.3 Prompt responsibility

The prompt compiler must still identify known relevant decisions. "Read only what matters" must not become hidden-requirement testing (§14).

---

## 5. Slice preflight

Before compiling the prompt, the architect/reviewer should assess whether the objective is tractable as one slice and one implementation turn. Consider: how many central boundaries change; whether a public or shared result contract widens; how many existing call sites must migrate; whether run-level integration and public finish are combined; whether broad preservation evidence is required; whether a large compatibility surface must remain unchanged; whether the canonical gate is unusually expensive; and whether the slice is likely to require several rounds of repository-wide diagnostics.

A large answer does not automatically require splitting; it requires an explicit sequencing decision. Possible responses: keep the slice intact when the behaviour is one indivisible architectural unit; split into independently acceptable slices; divide into explicit implementation and verification phases; defer public finish to the next slice; or establish a checkpoint before broad compatibility migration. The prompt must not conceal an oversized assignment behind a long requirements list.

The ownership and signals of preflight are governed by the companion `prompt_process_governance.md`.

---

## 6. Normal prompt contents

A compiled prompt should normally contain:

1. project and repository identity;
2. the role of the current slice in the feature;
3. relevant accepted repository state;
4. one bounded objective;
5. accepted contracts and governing invariants;
6. one consolidated section describing what must be true and evidenced;
7. explicit non-goals and a hard stop;
8. public-honesty requirements;
9. the verification-economy clause (§10);
10. acceptance gates;
11. artifact-delivery and reporting requirements.

An expected file surface may be listed as guidance when useful. It is not binding unless file ownership or topology is itself governed.

---

## 7. Pin accepted contracts, not imagined implementations

### 7.1 What should be pinned

A prompt should constrain an implementation choice when it is already accepted and at least one holds: another module or workstream depends on the contract; it is an emitted schema or declared record grain; it governs deterministic identity or ordering; it establishes a public compatibility boundary; it resolves an architectural fork the implementer is not authorized to reopen; or violating it would create divergent state, nondeterminism, dependency inversion, or false public semantics.

Examples: an accepted public record shape; an established public function or protocol; a committed emitted schema; a documented ordering invariant; a shared construction or validation boundary.

### 7.2 What should remain open

A prompt should normally leave to the code-writing role: private class names; private helper signatures; helper decomposition; internal control flow; local data structures; test placement and count; the exact diagnostic sequence; the response to a local lint finding; and refactoring that does not alter accepted contracts.

### 7.3 New contracts that are part of the design problem

A new cross-module contract is not automatically something the prompt compiler should fully specify. When establishing the contract is part of the slice's programming-design problem, the prompt should specify the consumers, required semantics, compatibility constraints, governing invariants, evidence required, and boundaries the contract must preserve; the code-writing role may then propose the contract shape for independent review. The prompt should fully pin a new contract only when the human owner has already decided it, or parallel work requires a negotiated interface before implementation begins.

---

## 8. Specify outcomes, not private topology

Prompts should define externally meaningful behaviour; state transitions and invariants; deterministic identities and ordering; dependency direction; public API compatibility; declared grain; supported failure behaviour; public documentation obligations; and evidence required for acceptance.

Prompts should not normally prescribe private helper names; line-by-line validation order; exception-check ordering; internal loop structure; temporary collections; private class decomposition; or exhaustive test mechanics.

Private topology is included only when it is itself an accepted architectural decision. The test is not "could the prompt compiler imagine a good implementation?" but "would a materially different implementation violate accepted architecture or break another consumer?"

---

## 9. Consolidated acceptance evidence

Prompts should avoid several overlapping lists that restate the same requirements as observable behaviour, invariants, evidence, and test cases. Prefer one section:

```text
What must be true and evidenced
```

Group properties by behavioural boundary. One committed test may support several requirements, and several clear tests may jointly support one requirement. Test design should optimize confidence, readability, useful failure localization, and repository conventions — not the smallest possible number of test functions. Do not require a distinct test merely because the prompt presents a distinct bullet. Evidence should be described as properties to prove, not test code already written in English.

---

## 10. Verification-economy clause

Every implementation prompt must include this instruction or a concise equivalent, carried in the prompt itself (a fresh implementer context cannot follow a reference it cannot see):

> Use focused tests and checks while developing. Do not rerun `scripts/checkin.sh` after intermediate edits. Run it once when the implementation is stable. If it fails, diagnose and verify the demonstrated failure with targeted checks, then run the complete gate once more for final confirmation. Existing evidence may satisfy multiple acceptance requirements; do not create redundant tests merely to mirror prompt bullets.

The clause governs use of an expensive shared acceptance gate. It does not dictate the implementer's private diagnostic sequence beyond preventing redundant complete-gate runs.

### 10.1 Lint findings (provisional rule, under monitoring)

For lint findings the prompt should carry:

> Treat the finding as evidence, not an architectural command. Prefer the smallest correct fix consistent with accepted design. A justified, documented local suppression is legitimate — and is not a failure — when the duplication or warning is intentional or when structural elimination would contort accepted design (for example, when an accepted decision deliberately keeps two structures similar). Suppression chosen merely because it is cheaper is not acceptable.

**Status of this rule:** provisional. It is the synthesis of two positions — "prefer the smallest fix including a justified suppression" and "establish no default either way." It is adopted because the billing round showed that *absence* of lint guidance produced tool-thrash (repeated structural refactors chasing a duplicate-code finding), while a suppression-first default would invite laziness. **Revisit trigger:** if tool-thrash on lint findings recurs under this rule, revert to the stricter "no default either way" form, in which the implementer selects a per-case response with no stated preference. This rule is on probation; recurring lint thrash is its named revisit condition.

The prompt must never prescribe suppression as the default, nor force a structural refactor merely to appease a local warning.

---

## 11. Scope and hard stops

Every prompt must clearly state the one feature problem being solved, adjacent work explicitly deferred, and the point at which the implementer must stop.

Explicit non-goals are high-value but should remain proportional. Normally include: the immediate next-slice work most likely to leak in; adjacent domain behaviour that would widen the feature; and speculative infrastructure the current problem might tempt. Do not enumerate the entire project roadmap in every slice when a smaller boundary is equally clear.

A useful pattern:

> Implement this capability only. Do not add adjacent domain semantics, downstream operational systems, or generic infrastructure without a current accepted need. Stop after the slice is green and delivered.

---

## 12. Design latitude and generator pushback

The prompt should explicitly state that the code-writing role owns private implementation design. It should also permit the writer to report a concrete prompt/repository conflict; a governing decision that makes the requested contract invalid; implementation pressure supporting a materially better approach; or a slice boundary that cannot remain independently acceptable.

The writer may choose a better implementation within the accepted objective and constraints and should explain the material difference. The writer does not silently widen the feature, weaken a governing invariant, or decide an architectural fork reserved for the human owner. The reviewer evaluates the delivered approach on its merits rather than grading it against an imagined answer key.

---

## 13. Information minimization

The prompt should include all visible requirements; all governing product rules relevant to the task; all accepted constraints whose violation would justify rejection; and enough current state to locate the change correctly.

The prompt should exclude unless necessary: private reviewer heuristics; speculation about model failure modes; later-slice implementation details; private topology; unrelated history; rejected architectures whose rationale is already captured in governing artifacts; and the entire metagovernance corpus.

Minimum complete information is the goal. Prompt length is not evidence of rigor.

---

## 14. No hidden product requirements

Information minimization must not become hidden-requirement testing. If the reviewer would reject output for violating a product requirement, that requirement must be visible through supplied project governance, an accepted referenced decision, or the explicit slice contract. Private strategy may govern *how* a visible requirement is checked; it may not create a secret product rule. Well-documented repository conventions may be referenced rather than repeated verbatim.

---

## 15. Public-honesty boundary

Do not prohibit documentation changes when the slice would otherwise make the public repository false. When documentation is deliberately deferred to an immediate finish slice: state the deferral explicitly; place a publication hold on the intermediate state; and restore public truth before push or release. A prompt should not require a ceremonial design-log entry merely because a slice shipped (see `decision_record_process.md`).

---

## 16. Acceptance and delivery

Acceptance criteria must be observable. A prompt should normally require: targeted evidence for the changed behaviour; the canonical repository gate after stabilization; inspection of repository status and whitespace; no generated artifacts in the change set; accurate public documentation; a mechanically valid repository-overlay artifact; reporting of deletions, renames, and executable-mode requirements; and reporting of material design choices that differed from the obvious approach.

The writer's gate report is advisory and subject to independent review. The prompt must not ask the writer to accept or approve its own implementation.

---

## 17. Verification economy is not under-specification (over-correction guard)

The failure this policy corrects — redundant verification and over-prescribed topology — is cheap. The failure it must not introduce — under-specified correctness or scope drift — is expensive. The following are therefore **prohibited readings** of this policy, consolidated here because they are the highest-stakes misreadings:

- Verification economy never means **fewer invariants**. The "what must be true and evidenced" set is specified exhaustively; only its *proof* is made economical.
- It never means **weaker tests, combined unrelated tests, or under-testing**. Several clear tests may be better than one that proves everything at once (§9).
- It never means **skipping the canonical gate** or treating a tool limit as more important than correctness.
- It never justifies **dropping or softening a hard stop or non-goal** to save effort; scope drift costs far more than verification redundancy (§11).
- Outcomes-not-topology (§8) never means **omitting a governing contract** the implementer must honor; it means not prescribing *private* structure.

A prompt that has merely appended a latitude paragraph to a long implementation recipe has not applied this policy. The disposition to cultivate: **specify what must be true exhaustively; specify how to prove it economically; specify private structure not at all.**

---

## 18. Contract conflicts

The prompt should allow the code-writing role to report a concrete conflict between the prompt, repository state, an accepted design decision, or an enforced repository convention. That report is evidence that the compiled contract may be defective. The writer does not decide final architecture, but the reviewer must inspect the conflict rather than insisting on the requested change automatically.

---

## 19. Prompt quality checks

Before sending a prompt, verify:

- The objective is singular and bounded.
- The slice passed the complexity preflight (§5; companion-owned).
- Accepted contracts are distinguished from contracts the writer is being asked to design.
- Private topology has not been prescribed without architectural cause.
- The acceptance contract is complete but proportionate.
- Requirements are consolidated rather than restated in overlapping lists.
- Evidence is expressed as properties rather than exhaustive test recipes.
- Non-goals exclude adjacent tempting work without restating the entire roadmap.
- The verification-economy clause (§10) is present in the prompt text.
- Freshness instructions match the actual context (§4).
- Public documentation will remain true, or a publication hold is explicit.
- Delivery instructions are mechanically unambiguous.
- The prompt permits concrete generator pushback.
- The prompt does not ask the writer to evaluate or accept its own work.
- No prohibited under-specification reading (§17) has crept in.

---

## 20. Compiled prompt lifecycle

A compiled prompt is disposable execution material. Durable decisions discovered while compiling or implementing it belong in the project design log or feature decision journal (product decisions, per `decision_record_process.md`), or the LLM governance record (process decisions, per `prompt_process_governance.md`). Prompt text itself is not durable architecture merely because it was detailed.
