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
- [ ] Required API exists.
- [ ] Required behavior exists.
- [ ] Required tests exist.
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
- [ ] Public documentation remains honest.

## Verification

- [ ] Focused tests pass.
- [ ] Full tests pass.
- [ ] Required branch coverage passes.
- [ ] Required lint gate passes.
- [ ] Smoke tests pass.
- [ ] Generated outputs were inspected when relevant.
- [ ] Repository status contains no generated artifacts.
- [ ] Local and CI gates remain aligned when relevant.

## Findings

### Blockers

- [ ] None.
- [ ] Listed below with evidence and governing requirement.

### Optional polish

- [ ] None.
- [ ] Listed separately and not included as mandatory correction work.

## Disposition

- [ ] Accept.
- [ ] Reject and issue bounded correction prompt.
- [ ] Return to architecture because the feature boundary is invalid.
