# Governance: Prompt Process and Verification Economy

**Status:** Final draft, submitted for ratification.
**Scope:** The process around producing and executing a compiled slice prompt — verification economy, tool-budget telemetry, slice-size preflight ownership, lint-finding monitoring, and the separation between prompt policy and repository-gate economics.
**Relationship to existing artifacts:** Companion to `prompt_compilation.md`. That document governs *what goes in a prompt*; this one governs *the process around it*. The two are a living pair and the prompt-strategy work is expected to keep refining; a future refinement amends one or the other, and each names the boundary between them. Process decisions discovered under this policy are recorded in the LLM governance record (see `decision_record_process.md` for the analogous product-decision path).

---

## 1. Purpose

The billing feature round exposed two related but distinct costs: prompts sometimes consumed too much of the implementing model's decision surface, and the implementation loop sometimes consumed excessive tool budget through repeated repository-wide verification. `prompt_compilation.md` governs what belongs in a slice prompt. This companion governs verification economy, what tool-usage evidence means, when a slice should be split or phased, how repository-gate cost is distinguished from prompt quality, and what should be measured before adopting stronger controls.

---

## 2. Three control surfaces must not be conflated

### 2.1 Prompt policy (owned by `prompt_compilation.md`)

The bounded objective, accepted contracts, observable invariants, scope and non-goals, acceptance evidence, delivery requirements, and the permitted cadence of expensive full-gate execution.

### 2.2 Implementer execution

Implementation design, focused diagnostic strategy, test organization, private helpers and abstractions, response to concrete repository pressure, and how to reach the accepted result within the stated budget discipline.

### 2.3 Repository-gate design

What the canonical gate runs, whether checks are duplicated, whether expensive phases can be combined safely, local/CI parity, and the fixed cost of one complete acceptance run.

**Prompt discipline can prevent redundant invocations of an expensive gate. It cannot make an intrinsically inefficient gate cheap.** Gate economics are reviewed separately from prompt governance (§9).

---

## 3. Lessons from the billing round (preliminary, not proven causation)

The round produced useful preliminary evidence: early prompts sometimes prescribed too much implementation topology; overlapping requirements encouraged broad verification surfaces; a large cross-cutting integration slice (Slice 5) exhausted tool budget and required continuations; later prompts explicitly discouraged repeated full-gate runs; and later slices completed with lower observed verification overhead.

The evidence does **not** establish simple causation. Slice 5 was materially broader than Slices 6–8 — it changed central contracts, orchestration, compatibility call sites, validation mechanics, documentation, and preservation evidence; Slice 8 changed only public descriptions. Therefore:

> The verification-economy clause is a plausible, high-value intervention supported by preliminary evidence. It is not yet proven to be the sole or primary cause of lower tool usage.

It is adopted (it is cheap and the downside of omission is a repeat of Slice 5) but its causal weight is to be measured across further features (§8), not asserted.

---

## 4. Verification economy

Verification economy means obtaining sufficient acceptance evidence without redundant repository-wide execution. It does **not** mean minimizing committed test count, combining unrelated assertions into giant tests, weakening invariants, skipping the canonical gate, preferring lint suppression over correct design, or treating tool limits as more important than correctness. (These prohibited readings are consolidated as the over-correction guard in `prompt_compilation.md` §17.)

The standing operating discipline:

1. develop with focused tests and checks;
2. batch related edits before rerunning those focused checks;
3. run the complete canonical gate after implementation stabilizes;
4. when it fails, diagnose the demonstrated failure with targeted checks;
5. rerun the complete gate once for final confirmation.

The second full run is conditional on the first exposing a failure. It is not an automatic ceremony.

### 4.1 Committed tests vs. development execution

These are different optimization problems. **Committed tests** optimize behavioural confidence, clarity, stable public properties, useful failure localization, and repository conventions — several clear tests may be better than one that proves everything at once. **Development execution** avoids one command per prompt bullet, rerunning unchanged suites after unrelated edits, complete-gate runs after intermediate fixes, and re-proving repository-wide behaviour the final gate already covers. A single test or run may support several acceptance requirements; evidence is shared, not additive merely because the prompt uses multiple bullets.

---

## 5. Slice-size preflight

Tool-budget exhaustion may indicate redundant verification, an inefficient gate, an oversized slice, a genuinely difficult cross-cutting change, an unclear prompt, implementation thrash, or some combination. Before each substantial slice, a preflight assessment determines whether one implementation turn is appropriate.

### 5.1 Ownership and authority

Preflight is **mandatory for substantial slices** and is **owned by the prompt-compiler / review role**. It is **advisory**: the review role assesses and recommends a sequencing, but **splitting or phasing a slice changes the slice plan and is the human owner's decision to ratify.** The review role does not split a slice unilaterally.

### 5.2 Split-or-phase signals

Strong signals: widening a central result or state contract; migrating many existing call sites; combining core integration with public finish; broad preservation proofs across an existing feature; anticipated repository-wide lint pressure; a large new test matrix; several independent public boundaries changing together.

### 5.3 Possible responses

Split into smaller independently-green slices; use an implementation phase followed by a verification/compatibility phase; establish a checkpoint before public-documentation and smoke-gate work; or keep the slice whole when the behaviour cannot be accepted coherently in pieces. **Phasing must not become a way to commit broken or publicly false intermediate states** (coordinate with the public-honesty boundary in `prompt_compilation.md` §15).

---

## 6. Lint findings (monitored)

A lint finding is evidence about code shape, not an architectural command. The implementing model selects the smallest justified response consistent with accepted design — a local correction, a small refactor, removal of accidental duplication, a documented local suppression where intentional structures resemble one another, or architectural escalation when the warning exposes real design pressure.

The operative rule and its provisional status are defined in `prompt_compilation.md` §10.1: prefer the smallest correct fix; a justified documented suppression is legitimate when duplication/warning is intentional or structural elimination would contort accepted design; suppression-because-cheaper is not acceptable. **This rule is on probation; recurring lint thrash is its named revisit trigger**, at which point it reverts to a stricter "no default either way" form. This companion is the home for monitoring that trigger across feature rounds (§8).

The process must not establish either "always refactor until the warning disappears" or "prefer a suppression because it is cheaper" as a default.

---

## 7. Tool usage as ambiguous telemetry

Implementer usage is a useful but ambiguous signal and must be interpreted alongside the artifact.

**Low usage** may mean the prompt pre-solved too much and the writer mostly transcribed it; the slice was naturally small; the writer found an elegant design quickly; or verification was economical. **High usage** may mean productive design work; a legitimately complex cross-cutting slice; prompt-induced compliance ceremony; contradictory or overlapping requirements; repeated complete-gate runs; diagnostic thrash; or an oversized slice.

The review question is not "did usage go down" but:

> What was the reasoning and tool budget spent on, and did it produce material implementation value?

A writer's deviation from the anticipated approach may be an improvement, a design proposal requiring human ownership, an artifact defect, or unnecessary ceremony. Prompt divergence alone answers none of those; the artifact must be evaluated.

---

## 8. Measurement during the pilot

Do not impose a fixed budget yet (§10). Collect lightweight observations across several feature rounds, for diagnosis, not model scoring: prompt length; number of central boundaries changed; focused test-run count when reported; complete-gate-run count; tool-limit continuations; artifact correction count; scope deviations; material implementation decisions made by the writer and whether they improved on the anticipated approach; whether the slice was later judged too large; lint-thrash incidents (the §6 revisit trigger); and the fixed cost of one canonical gate when observable.

Metrics must not incentivize hiding verification, under-testing, combining unrelated tests, avoiding necessary exploration, or gaming tool-call counts.

---

## 9. Repository-gate economics (named future topic)

The fixed cost of one canonical gate is its own governance topic, **reviewed separately from prompt governance** and not authorized for change by this document. It becomes a live review topic when evidence warrants — and the billing round already surfaced one observation worth recording: **the canonical gate runs the full test suite more than once** (once plain, once under coverage). That is the named, deferred item.

When the gate review is opened, candidate questions include: does the gate run the full suite more than once, and is each pass required for distinct evidence; can coverage and normal test output be obtained in one run without losing useful diagnostics; are lint and smoke checks ordered economically; does local/CI parity remain exact (D36); and would any optimization weaken a committed guarantee. A speculative gate optimization must be presented to the human owner before implementation; no gate change is authorized here.

---

## 10. Numeric budgets (deferred, with triggers)

A numeric tool-call or token budget is deferred — a fixed number is currently too crude because slice complexity varies substantially; prompts use the qualitative cadence constraints of `prompt_compilation.md` §10 instead. A numeric budget becomes worth reconsidering only when repeated observation shows **all** of: a stable relationship between slice class and reasonable usage; recurring waste not corrected by the qualitative discipline; a practical way to distinguish exploration from redundant reruns; and no evidence that a budget causes under-verification. Until those triggers are met, no quota is imposed.

---

## 11. Model-role separation

The no-self-evaluation invariant applies to final review and acceptance. It does not *logically* require the prompt compiler and code writer to be different model families, but the current separation is valuable and retained:

```text
Human owner:                     objective, architecture, scope, acceptance
Prompt compiler / reviewer:      the review model (currently ChatGPT)
Programmer SME:                  the implementing model (currently Claude)
```

Benefits: distributed design authority; reduced risk that one model's preferred topology becomes both specification and implementation; independent evaluation of writer deviations; explicit human ownership of architectural forks. The programmer model may propose a better approach; it does not independently accept that approach.

---

## 12. Interaction with future parallel-agent work

In a future decisions-as-interface pipeline (reserved; see `decision_architecture_forward_work.md`): negotiated contract stubs define the pinned surface; per-agent prompts govern implementation below it; private topology stays local; verification-economy discipline still applies; structural conflicts are handled mechanically; and semantic contract conflicts escalate through reconciliation. This is a future integration point, not a reason to build a contract-skeleton system now.

---

## 13. Failure modes

This governance fails when: prompts remain long implementation recipes with a latitude paragraph appended; verification economy is read as fewer invariants; the writer is rewarded only for low usage; giant tests replace clear evidence; lint suppressions become the routine cheap answer; oversized slices are blamed entirely on tool discipline; the gate's fixed cost is ignored; prompt divergence is treated as a defect without evaluating the result; or numeric budgets are imposed before the process is understood.

---

## 14. Pilot recommendation

Ratify `prompt_compilation.md` as the operative prompt-authoring policy and pilot this companion across the next substantial feature rounds:

- include the compact verification clause from Slice 1 (in the prompt text, not by reference);
- conduct mandatory advisory slice-size preflight, human-ratified;
- preserve the writer's private design latitude;
- monitor the provisional lint rule for its revisit trigger;
- record lightweight usage observations;
- evaluate tool usage together with artifact quality;
- keep repository-gate economics a separate topic;
- avoid numeric quotas.

Review the pilot after several materially different slices. The desired result is not minimal model usage but a healthy distribution of work:

> **The prompt compiler defines the bounded problem and governing edges. The programmer SME spends its reasoning budget deciding how to solve it. The canonical gate is spent only when the solution is ready to be judged.**
