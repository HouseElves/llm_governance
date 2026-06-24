# Governance: Decision Record Process

**Status:** Ratified by the human owner on June 16, 2026, following independent review.
**Scope:** How project design decisions are captured, promoted, curated, preserved, and adjudicated across feature rounds; the local-ID and journal conventions that support this; the kickoff-prompt contract that triggers it; and its integration with the existing quality gate.
**Relationship to existing artifacts:** Governs how `design_log.md` is produced and maintained. Does not change the design constitution or any accepted product decision. Supersedes the recommendation of `decision_log_architecture.md`; that document and `decision_architecture_forward_work.md` are retained as archived design evidence in the decision path that produced this one.
**Companion:** `prompt_generator_governance.md` (governs code-generation slice-prompt authorship). This document governs the decision record; that one governs the implementation prompt. The kickoff-prompt contract (§9) is the seam between them.

---

## 1. Governing principle

> **Slices produce implementation evidence. Architectural forks produce decision records. The coincidence of the two is neither required nor presumed.**

Record decisions at the grain of architectural consequence, not at the grain of implementation delivery.

## 2. Problem this resolves

The prior process tended to append one numbered master-log entry per implementation slice. Over the billing round (D42–D48) this produced granularity inflation: a master-log number began to measure implementation cadence rather than architectural consequence, interleaving project-wide decisions with applications of existing rules, local wiring, test placement, lint-driven refactors, and documentation alignment. The cost is twofold — important decisions become harder to discover, and the repeatedly-read master log carries a permanent read cost for thin entries whose local value has expired.

The fix is not to discard local implementation reasoning. It is to stop forcing every useful observation to the same level of the durable record.

## 3. Two-tier record

### 3.1 Master design log (`design_log.md`)

The hot, repeatedly-read architectural record. It remains human-first prose, manually curated, append-oriented, globally numbered (`D<n>`), and authoritative for accepted project decisions. A master entry is concise enough to be useful on repeated reads but complete enough to preserve the decision, its rationale, meaningful rejected alternatives, material dependencies, and revisit conditions. It is not a chronological implementation diary.

### 3.2 Feature decision journals (`src/decisions/<feature>.md`)

A feature-local working record. Journals live under `src/decisions/` (flat; no per-package decision directories at this stage) because they govern source and belong with it. A journal is:

- a working document while the feature is active;
- append-oriented, freely corrected/clarified/reorganized during the round;
- frozen at feature close after human acceptance;
- retained afterward as cold provenance, not loaded by default in every future implementation context.

The journal is consulted when a reader needs lower-grain history or the origin of a promoted master decision.

### 3.3 Journal-creation trigger

A journal is created **only when at least one holds**:

- more than one live decision candidate is expected; **or**
- the feature crosses more than one architectural boundary.

A single-decision feature writes its decision straight to the master log and creates no journal. A journal must never be created merely because a slice sequence has more than one step. The journal-or-not determination is made at kickoff (§9) and stated in the kickoff prompt.

The kickoff determination may be revised when implementation reveals that a journal trigger is now satisfied. Create the journal at that point, assign and verify its feature short name, and capture the active candidates, applications, and design pressure already material to the round. Do not reconstruct routine prior slice history merely to make the journal appear contemporaneous.

## 4. Record types

Three categories are recognized during feature work.

### 4.1 Decision candidate

A live choice among materially different outcomes. It normally has a meaningful rejected alternative, consequences beyond one private helper or test, a rationale future work may need, and conditions under which it should be revisited. A candidate may later be promoted, merged, superseded, retained locally, or reclassified as an application.

### 4.2 Application of an existing decision

A record that an accepted decision governed a notable implementation choice (e.g. serializing a newly accepted record through the established raw-emission boundary; documenting already-accepted capability). An application is worth recording for provenance but does **not** earn a global decision number, must remain short, and requires **no** invented rejected alternatives or ceremonial revisit conditions.

### 4.3 Design pressure

A question exposed by implementation but not yet resolved (a conflict between existing decisions; a public contract that may need revision; an ownership ambiguity; a possible cross-feature dependency; a choice whose significance is not yet understood). Design pressure is **recorded**, not silently resolved or prematurely promoted.

## 5. Local identifiers

- A feature short name is assigned **only when a journal is created**. A no-journal feature has no local decision namespace and needs no short name.
- Journal filenames use lowercase snake_case: `src/decisions/<feature>.md`.
- Local identifier prefixes use the normalized uppercase form of that filename stem.
- Candidates use `<FEATURE>-C<nn>`. Applications use `<FEATURE>-A<nn>`. Design-pressure entries use `<FEATURE>-P<nn>`.
- Local IDs must **never** be slice-numbered; slice number has no formal relationship to decisions (§1).
- Local IDs are permanent once assigned. Reclassification changes status or disposition, never the identifier. A candidate later classified as an application therefore retains its `C` identifier.
- `<FEATURE>` short names must be unique **across the whole project history**, not merely among active features — a retired journal retains its namespace permanently so cross-references never rot.
- The **registry of used short names is the set of files in `src/decisions/`**. Uniqueness verification is therefore the mechanical check "does `src/decisions/<feature>.md` already exist," performed by the review model before the journal name is issued.

Example:

```text
src/decisions/recurring_billing.md
RECURRING_BILLING-C01
RECURRING_BILLING-A01
RECURRING_BILLING-P01
```

## 6. Promotion

### 6.1 Immediate promotion

Feature-close review is not the only promotion point. A decision is promoted to `design_log.md` **immediately** when later work must know it to avoid an incompatible implementation — especially when it establishes or changes a public contract; changes deterministic identity, ordering, or project-wide state semantics; changes dependency direction or ownership; establishes a shared validation/construction boundary or emitted record grain; affects several active slices or feature areas; must govern continuation work in another context; or resolves a conflict that would otherwise be reopened repeatedly. The journal records that the candidate was promoted and cites the assigned `D<n>`. Early promotion is an exception to delayed curation, not a failure of it.

### 6.2 Promotion test

A candidate normally earns a master entry when future work needs to know it to avoid an incompatible outcome. Strong signals: a new/changed public API or record contract; a decision governing multiple modules or features; resolution of a live architectural fork; deterministic identity, ordering, or state-transition semantics; shared record grain; dependency ownership; validation/construction boundaries; reconciliation responsibility; meaningful revisit conditions beyond one local implementation.

A candidate normally remains local when it is: a private helper or class decomposition; local control flow; an application of an existing boundary; routine CLI or emitter wiring; test placement with no broader consequence; a lint-driven refactor; documentation alignment with accepted capability; or a temporary choice no later work must know.

Borderline candidates are judged on consequence, not on the amount of work spent implementing them.

## 7. Feature-close curation

At feature close the journal and accepted repository state are reviewed together. Each candidate receives exactly one disposition: **Promoted** (new `D<n>`); **Merged** (combined with candidates sharing the same rationale and revisit conditions); **Application** (of an existing master decision); **Local choice** (retained only in the journal); **Superseded** (preserved as history, linked to its replacement); or **Unresolved pressure** (remains open). A feature may promote zero master decisions.

### 7.1 Merge rule

Candidates may be merged **only** when they share substantially the same rationale **and** substantially the same revisit conditions. A shared topic or theme is not enough. Decisions that answer different questions, rely on different reasons, or reopen under different conditions remain distinct even within one feature.

### 7.2 Preservation rule

Curation must preserve meaningful rejected alternatives, dependency order where sequence matters, supersession history, unresolved design pressure, and backlinks to the journal. Compaction reduces repeated-read detail; it must not erase the reasoning needed to understand or revisit a decision.

### 7.3 Closeout section

The journal records the curation result in a final disposition section — the pilot form of projection provenance, recording how the master view was produced without a separate compaction artifact. Example:

```markdown
## Feature-close disposition

- BILLING-C01 promoted as D52.
- BILLING-C02 retained as an application of D41.
- BILLING-C03 and BILLING-C04 merged into D53 (shared temporal rationale and revisit condition).
- BILLING-C05 retained locally as an implementation choice.
- Historical catalog pricing remains unresolved design pressure.
```

### 7.4 Freeze

After closeout and human acceptance, the journal is frozen. Later work may cite it, supersede a promoted master decision through a *new* decision, open a follow-up journal, or record an explicit amendment once a governance amendment process exists. Later work does not silently rewrite a frozen journal.

## 8. Roles, independence, and adjudication

### 8.1 Authority

The human owner retains final authority over promotion, merging, supersession, unresolved forks, governance amendments, and publication of the curated master log.

The implementing model (Claude) may identify candidates, record applications, surface design pressure, and *propose* promotion or grouping. It does **not** decide the final architectural significance of its own work, and it does not independently accept the architectural interpretation of its own implementation (no model evaluates its own output).

### 8.2 Curation independence

Feature-close curation is performed by a **different model** from the implementer. At ratification time the implementer is Claude and the curator is the review model (ChatGPT). Curation is the curator's proposal; acceptance is the human's.

### 8.3 Dual-persona adjudication

The curator runs two personas with opposing incentives — **"prefers expediency"** and **"prefers architectural purity"** — to surface, as explicit tension, the genuine fork (promote-for-safety vs. leave-local-for-economy) that requires human judgment, rather than letting a single context silently split the difference.

Two tiers, both human-led:

- **Default tier — advisory.** Each persona gives its reading of a disposition; the **human casts the deciding vote.** Runs on every curated decision; low cost.
- **Escalated tier — directed debate.** For high-impact ("tentpole") decisions only, at the human's per-decision discretion, the human selects the points the opposing persona must rebut and may allow a redirect to flesh out the issue. The escalation is **invoked by the human at adjudication time** when an advisory split looks consequential; it is never automatic or pre-declared. This tier is deliberately rare and time-consuming and is reserved for highly impactful forks.

The human-directed nature of the debate tier is not merely pacing: because both personas share one model (the curator), they separate on **incentive**, not **capability** — they will not catch each other's *capability* blind spots, only their *incentive*-driven ones. Human selection of rebuttal points steers the debate toward the genuine crux and guards against *performative* disagreement, where each persona argues its assigned side past the point of real signal. True dispositional independence would require a different model and is out of scope here (see §12).

## 9. Kickoff-prompt contract

The feature kickoff prompt (issued into a fresh implementer context) must specify:

1. **whether to create a journal**, per the trigger in §3.3;
2. when a journal is required, the **feature short name** (`<FEATURE>`), usually supplied by the human, with project-history uniqueness verified by the review model against `src/decisions/` (§5) before issuance;
3. when no journal is required, that the feature has **no local decision namespace** and the short name is not applicable;
4. when a journal is required, the instruction that the implementer **records candidates, applications, and design pressure as it goes** — capture is continuous during the round, not reconstructed at close.

If implementation later satisfies a journal trigger, the review model and human owner may revise the kickoff determination under §3.3, assign the journal short name, and issue the corresponding capture instruction.

This contract is the seam between this document and `prompt_generator_governance.md`: that document governs the slice prompt's design-and-verification economy; this clause governs its decision-capture obligations.

## 10. Legacy decisions

D1–D48 remain unchanged. No migration, renumbering, or retrospective compaction is required (the billing dry run in §13 is curation practice, not a migration). The master log may therefore contain the legacy hand-written sequence plus future selectively-promoted entries. **No whole-file purity claim is made** while legacy and manually-curated entries coexist; if generated rendering is ever introduced, the boundary between the frozen legacy prefix and any generated suffix must be explicit.

## 11. Gate integration

The pilot introduces **no** new schema, renderer, or canonical gate. `src/decisions/` contains documentation rather than executable source. Its Markdown journals are outside the configured coverage source packages, so no coverage exclusion is required. Decision journals remain subject to design-constitution rule 18 and the project-wide basename-uniqueness guard.

The canonical gate remains focused on software quality and executable invariants.

Review checks during the pilot are procedural, not mechanical: journal entries are readable Markdown; promoted entries carry rationale, meaningful alternatives, and revisit conditions; application entries name the governing decision; feature-close dispositions account for every candidate; the frozen journal and master log do not contradict repository state; public documentation remains independently truthful. A documentation-specific mechanical gate is added only after repeated failures demonstrate a stable check worth automating.

## 12. Explicit deferrals (reserved, with triggers)

Not authorized for construction now; each reserved with a stated adoption trigger:

- **Structured (YAML) journal records, JSON-Schema validation, a decision database** — triggered when the pilot demonstrates that prose journals can no longer carry mechanical dependency traversal, reliable cross-references, or detection of unaccounted candidates.
- **Separate machine-readable compaction/projection mapping** — triggered when rendering tooling needs it, multiple outputs are generated from one corpus, or manual closeout sections repeatedly drift from rendered output.
- **Generated `design_log.md` suffix** (`frozen legacy prefix + generated suffix`, the suffix a pure function of frozen journals and accepted mappings) — triggered when manual rendering becomes a demonstrated maintenance burden.
- **Derived `cited_by` / citation index** — never stored in a frozen source record; if needed, derived from forward references or a separate index. A frozen source does not mutate because later work depends on it.
- **Theme taxonomies, escalation-queue metadata, OLAP-style multi-level rendering** — triggered by demonstrated need, not anticipated.
- **Decisions-as-interface multi-agent pipeline** (no-code decision passes, adversarial semantic reconciliation, contract-vs-sketch stubs, structural reconciliation, backward-edge amendment handling, tiered reconciliation) — triggered only when several agents/programmers work concurrently against shared contracts **and** prose coordination has demonstrably failed. Parallelism alone is not the trigger. Detailed in `decision_architecture_forward_work.md`.
- **Cross-model persona confusion matrix** (each persona run in each model, the cross-model twin as a dispositional blind-spot safeguard) — reserved for when a third independent model or self-hosting becomes available; provides the capability-independence the §8.3 same-model personas cannot.
- **General governance amendment process** for living governance documents — triggered when several contributors edit the same governance corpus, generated projections depend on accepted mappings, shared contracts are frozen, or amendment authority becomes ambiguous. The minimal backward-edge rule of the parallel pipeline is its first trigger, not a substitute for it.

These are reserved ideas with adoption triggers, **not roadmap commitments**.

## 13. Dry run (first action item)

Before the first live pilot, perform a **retroactive curation of the billing round (D42–D48)** as a zero-risk rehearsal:

- it does **not** edit, renumber, or migrate D42–D48 and does not touch committed billing code;
- it produces a reconstructed `src/decisions/billing.md` journal and a feature-close disposition applying the §6 promotion test and §7.1 merge rule;
- its output is a verdict on whether the promotion test and merge rule produce sane groupings on real decisions.

Evidential limit, stated honestly: a *retroactive* curation validates the **promotion test and merge rule** (the decisions are already written and their significance is now known) but does **not** test live **capture** — recording candidates and pressure as significance emerges, before it is clear. The dry run de-risks curation, not capture; a clean dry run must not create false confidence about the live pilot's capture discipline.

## 14. Pilot and evaluation

Apply the lightweight process to the next substantial multi-slice feature after the dry run. At start: determine journal-or-not (§3.3); when a journal is required, assign and verify its short name (§5); state the result in the kickoff prompt (§9). During: promote immediately load-bearing decisions (§6.1), keep applications short, preserve unresolved pressure, let the journal evolve, and create a journal later if the trigger emerges (§3.3). At close: review against accepted repository state, assign a disposition to every candidate, promote only durable decisions, record the closeout section, freeze.

**Success** (qualitative, by design — premature metrics would be their own ceremony): master-log growth below slice count without losing rationale; tentpole decisions easier to identify; local history recoverable; bounded curation; future contexts need not load every local decision; applications not inflated into global decisions; immediate cross-cutting decisions remain discoverable; the process costs less ceremony than it removes.

**Failure:** every slice still produces a full journal record; feature-close curation becomes a large reconstruction exercise; journals duplicate the master log; important decisions stay hidden until close; readers routinely need all tiers to understand current architecture; or the process starts building schemas/tooling without demonstrated pressure.

The go/no-go on structured tooling is a deliberate human judgment after two substantial pilots, informed by these criteria — not a metric threshold.

## 15. Ratification

The review model assessed the process defined in §§1–14 and recommended ratification after five bounded corrections:

1. final ratification belongs to the human owner;
2. decision journals remain subject to design-constitution rule 18;
3. feature short names are assigned only when a journal exists;
4. a journal may be created later when implementation first satisfies the trigger;
5. local identifiers are permanent, and design pressure has its own `P` namespace.

The human owner approved all five corrections and ratified this process on June 16, 2026.

Future disagreement with a settled choice should be recorded as design pressure for a later revision unless it demonstrates an internal inconsistency, an unhandled case, a conflict with governing authority, or an unusable adoption trigger.
