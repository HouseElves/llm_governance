# Template: Slice Review Checklist

## Artifact integrity

- [ ] ZIP lists successfully.
- [ ] No enclosing wrapper directory.
- [ ] Paths are repository-relative.
- [ ] Only new and changed files are included.
- [ ] No caches, build products, coverage files, editor state, or virtual
      environments.
- [ ] Deletions and renames are listed separately.
- [ ] Executable-mode requirements are listed separately.

## Fresh-read review

- [ ] Every delivered file was read from this artifact.
- [ ] Writer summary was treated as advisory only.
- [ ] No submitted file silently rolls back accepted behavior.
- [ ] No expected changed file is missing.

## Slice contract

- [ ] Objective is satisfied.
- [ ] Required public API exists.
- [ ] Required observable behavior and invariants exist.
- [ ] Required evidence and tests exist.
- [ ] Explicit non-goals remain unimplemented.
- [ ] File-change surface is justified.
- [ ] Later slices were not pre-implemented.

## Product governance

- [ ] Design constitution is preserved.
- [ ] Design log is preserved or explicitly extended.
- [ ] No established decision was silently rewritten.
- [ ] Naming and repository-layout rules are preserved.
- [ ] Dependency direction is preserved.
- [ ] Validation boundaries are preserved.
- [ ] Determinism requirements are preserved.
- [ ] Public documentation remains honest, or an explicit publication hold is
      in force.

## Verification

- [ ] Focused tests pass.
- [ ] Full tests pass.
- [ ] Required branch coverage passes.
- [ ] Required lint gate passes.
- [ ] Smoke tests pass.
- [ ] Generated outputs were inspected when relevant.
- [ ] Repository status contains no generated artifacts.
- [ ] Local and CI gates remain aligned when relevant.

## Blocker qualification

For every proposed blocker:

- [ ] An existing governing requirement or convention is identified.
- [ ] The defect occurs on a supported path, fails a gate, violates governance,
      or creates an actual false claim.
- [ ] The proposed correction restores the accepted contract rather than
      strengthening it.
- [ ] The finding is not merely an imagined misuse or future extensibility idea.

If any item is uncertain:

- [ ] A short speculative-risk question was sent to the human owner.
- [ ] No correction request was sent to the code writer yet.

## Finding source

- [ ] Artifact defect.
- [ ] Prompt defect.
- [ ] Reviewer misunderstanding.
- [ ] Unresolved design pressure.
- [ ] Speculative risk.
- [ ] Optional polish.

Material findings are classified individually; one review may contain more than
one source.

## Findings

### Confirmed blockers

- [ ] None.
- [ ] Listed below with evidence and governing requirement.

### Optional polish

- [ ] None.
- [ ] Listed separately and not included as mandatory correction work.

## Disposition

- [ ] Accept.
- [ ] Reject and issue bounded correction prompt for confirmed defects.
- [ ] Ask the human owner a speculative-risk question.
- [ ] Return to architecture because the feature boundary is invalid.
