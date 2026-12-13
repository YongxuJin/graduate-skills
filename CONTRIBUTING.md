# Contributing

Thank you for helping improve Graduated Skills. Small changes backed by a reproducible case are especially useful.

## Report a problem

Use the repository issue tracker when available. Include:

- The relevant command or writing request.
- Your Python version and operating system for helper/installer problems.
- A minimal synthetic input and the observed result.
- What the expected behavior should be, with its rationale.

For a writing-rule problem, show the smallest claim, source note, or cross-chapter overlap that demonstrates the issue. Identify whether the evidence was a full text, a relevant section, an abstract, or metadata.

Please remove personal paths, credentials, unpublished manuscripts, private reference-library records, and copyrighted full texts. A short self-authored example is usually enough. A public issue is not a private document-reading channel.

## Propose a change

1. Keep the change focused on a demonstrated problem or a useful workflow.
2. Update the corresponding documentation and add a meaningful test for changed executable behavior.
3. Preserve explicit author instructions, language choices, and existing authorization boundaries.
4. Distinguish machine checks from external verification and semantic review.
5. Do not add journal-ranking claims without a version and inspectable source.

Do not bundle third-party skills or publication files unless their licenses permit redistribution and the required notices are included. Optional integrations should remain optional unless a narrowly scoped feature genuinely requires them.

## Run checks

From the repository root, using Python 3.11 or newer:

```sh
python scripts/self_test.py
python scripts/test_install.py
```

Review any additional validation command supplied by the repository's CI workflow. A test should establish observable behavior, such as source-file preservation or correct DOI normalization, rather than merely match a preferred sentence.

## Contribution license

By submitting a contribution, you confirm that you have the right to contribute it under this repository's MIT License. Existing third-party rights remain with their respective owners.
