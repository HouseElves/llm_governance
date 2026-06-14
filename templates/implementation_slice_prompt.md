# Template: Implementation Slice Prompt

Replace bracketed fields. Remove sections that do not apply. Do not send the
instructional comments to the code writer.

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
green. Report any necessary additional file before treating it as part of the
solution.

## Required API or behavior

[Exact functions, classes, records, signatures, and externally observable
behavior.]

## Tests required

- [test]
- [test]

Tests must follow the project's established layout and naming rules.

## Product-governance requirements

- [relevant constitution rule or design decision]
- [relevant invariant]

Do not silently revise existing project decisions.

## Explicit non-goals

- [adjacent feature]
- [speculative abstraction]
- [later slice]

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
