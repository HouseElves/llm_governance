# Template: Implementation Slice Prompt

Replace bracketed fields. Remove sections that do not apply. Do not send the
instructional comments to the code writer.

Keep the prompt proportionate. Specify the slice contract, not a private
implementation written in prose.

---

You are implementing one bounded slice in:

```text
[repository URL or local identity]
```

## Role of this slice

[One paragraph explaining where this slice fits. Do not reveal private
evaluator strategy.]

## Current state

[Only repository facts relevant to the assignment.]

## Objective

[One singular objective.]

## Files

Expected new or changed files:

```text
[path]
[path]
```

Do not modify files outside this surface unless required to keep the project
green. Report any necessary additional file and the concrete reason.

## Required public API and observable behavior

[Accepted public functions, records, signatures, compatibility requirements,
state invariants, deterministic identity or ordering, and externally observable
behavior.]

Leave private helper structure, class decomposition, and internal control flow
to the code writer unless they are accepted architectural requirements.

## Evidence required

The tests and verification must demonstrate:

- [behavioral property]
- [invariant]
- [failure boundary]

Tests must follow the project's established layout and naming rules. Specify
properties to prove, not exhaustive implementation mechanics.

## Product-governance requirements

- [relevant constitution rule or design decision]
- [relevant established convention or invariant]

Do not silently revise existing project decisions.

When this contract conflicts with repository state or established governance,
report the concrete conflict rather than silently widening or weakening the
implementation.

## Explicit non-goals

- [adjacent feature]
- [speculative abstraction]
- [later slice]

## Public-documentation boundary

[State whether public documentation remains true in this slice. If an immediate
finish slice will restore it, state the publication hold explicitly.]

## Acceptance criteria

- [observable criterion]
- [quality gate]
- [documentation boundary]

## Artifact delivery

Deliver the slice as a ZIP archive containing only new and changed repository
files.

Archive requirements:

- repository-relative paths;
- no enclosing wrapper directory;
- complete replacement files;
- no unchanged files;
- no generated artifacts, caches, virtual environments, editor state, or
  explanatory files.

I must be able to apply it from the repository root with:

```bash
unzip -o [archive_name].zip
```

Report deletions or renames separately because ZIP overlay extraction cannot
remove files.

Report any required executable mode separately.

## Verification report

Return:

1. the ZIP archive;
2. a concise file-by-file change summary;
3. exact commands run and results;
4. separately required deletions, renames, or permission changes;
5. any acceptance criterion you could not verify.

Do not review or approve your own slice. Report facts and verification results.
