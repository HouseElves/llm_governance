# Template: Correction Prompt

Replace bracketed fields. Include only blocking corrections and tests needed to
prove them.

---

You are correcting the previously delivered slice:

```text
[slice name]
```

in:

```text
[repository]
```

## Reviewed artifact

The following delivered files were read fresh:

```text
[path]
[path]
```

## Blocking defect

[Precise description of the defect.]

## Evidence

[Observed behavior, code location, failed test, or violated claim.]

## Governing requirement

[Slice acceptance criterion, constitution rule, design decision, or existing
contract.]

## Required correction

[Exact behavior required.]

## Files permitted or expected to change

```text
[path]
[path]
```

Preserve accepted behavior outside this correction.

## Tests required

- [regression test]
- [quality gate]

## Explicit non-goals

- Do not implement the next slice.
- Do not redesign the accepted API unless the correction explicitly requires
  it.
- Do not perform unrelated cleanup.
- [specific non-goal]

## Artifact delivery

Return a repository-overlay ZIP containing only new and changed files at
repository-relative paths, with no wrapper directory.

It must apply from the repository root using:

```bash
unzip -o [archive_name].zip
```

Report deletions, renames, and executable-mode changes separately.

## Verification report

Return:

1. the corrected ZIP;
2. a concise summary of the correction;
3. exact commands run and results;
4. any remaining unverified criterion.

Do not broaden the correction beyond the defect described above.
