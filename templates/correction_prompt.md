# Template: Correction Prompt

Replace bracketed fields. Include only confirmed blocking defects and the
evidence needed to prove their correction.

Do not use this template to investigate reviewer uncertainty or strengthen a
convention that the human owner has not approved.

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

## Confirmed blocking defect on a supported path

[Precise description of the defect.]

## Evidence

[Observed behavior, code location, failed test, failed gate, or false claim.]

## Existing governing requirement

[Slice acceptance criterion, constitution rule, design decision, established
repository convention, or existing contract.]

This correction restores the accepted requirement. It does not introduce a new
or strengthened convention.

## Required correction

[Observable behavior required after correction. Avoid prescribing private
helper topology unless it is itself governed.]

## Files permitted or expected to change

```text
[path]
[path]
```

Preserve accepted behavior outside this correction.

## Evidence required

- [regression property or test]
- [quality gate]

## Explicit non-goals

- Do not implement the next slice.
- Do not strengthen the governing convention.
- Do not redesign the accepted API unless the confirmed defect requires it.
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

Do not broaden the correction beyond the confirmed defect described above.
