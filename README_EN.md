# Graduated Skills

[中文说明](README.md) · [Project website](https://yongxujin.github.io/graduated-skills/) · [GitHub repository](https://github.com/YongxuJin/graduated-skills)

Graduated Skills (repository: `graduated-skills`) is an open-source Codex skill for scientific writing, thesis literature reviews, and mechanism synthesis. It supports Chinese and English literature, academic editing, cross-chapter review of repeated claims, and reference-provenance records, with standalone offline audit tools.

Graduated Skills helps an assistant organize literature by mechanism, avoid repeating detailed claims across chapters, and connect each statement to what a source actually measured. The skill can be used on its own. Separately installed Nature Skills can provide optional writing, reading, retrieval, and reference-checking adapters.

## What it supports

- Drafting, extending, merging, and polishing review or mechanism sections in the author's requested language.
- Reviewing repeated **facts and explanations**, including substrates, organisms, methods, numerical results, and interpretations. Paraphrasing a sentence or changing its citation does not establish novelty.
- A default target of about **20 new references for chapter-scale expansion**, usually 18–22. Paragraph edits follow their actual scope and do not automatically trigger a 20-paper search.
- An explicit English-source profile: SCI/SCIE journals in major-category Zone 1 of the Chinese Academy of Sciences (CAS) journal ranking **or** the official [Nature Index source list](https://www.nature.com/nature-index/faq#journals), preferably both. Authors can specify a different policy or require both conditions. JCR Q1 is not a substitute for CAS major-category Zone 1, and a Nature-branded journal is not automatically in the Nature Index.
- Precise descriptions of organisms, techniques, measurements, units, time periods, and quantitative denominators, limited to the resolution supported by the source.
- Separate records for full-text reading, relevant-section reading, abstract reading, and metadata-only discovery.

The workflow supports Chinese and English literature together where relevant. Language, citation style, institution rules, and explicit author instructions take precedence over defaults.

## Installation

For the offline tools and installer, use **Python 3.11 or newer**. They use the Python standard library. In the commands below, replace `python` with `python3` or your platform's Python launcher when needed.

Check `python --version` first. On Windows, `python` may be a Microsoft Store alias rather than an installed interpreter. If it does not report a version, install Python 3.11+ or invoke an installed interpreter by its full path.

1. Download this repository as a ZIP and extract it, or open a local clone.
2. Open a terminal in the extracted repository directory.
3. Preview the installation, then install:

```sh
python scripts/install_skill.py --dry-run
python scripts/install_skill.py
```

The default destination is the `skills` directory under `CODEX_HOME`, or `~/.codex/skills` when that variable is unset. To select another skills directory:

```sh
python scripts/install_skill.py --skills-dir "/path/to/skills"
```

To update an existing installation:

```sh
python scripts/install_skill.py --upgrade
```

An upgrade backs up the existing installation outside the skills directory before replacing managed files. Unknown user files are preserved. Inspect the printed destination and backup paths when updating.

## Use with an assistant

In Codex, invoke `$graduated-skills`. Other assistants that support local instruction files can read [SKILL.md](SKILL.md) and follow the workflow using their available tools.

For a chapter-scale task:

```text
Use $graduated-skills to rewrite this thesis review section in English.
Read the preceding chapters, avoid repeating their detailed mechanisms or
examples, and support the new section with about 20 new references under
the stated journal policy. Organize the section by mechanism and report
the reading scope and any material evidence gaps.
```

For a local edit:

```text
Use $graduated-skills to polish these two paragraphs only. Preserve the
existing claims and citations. Do not add a literature search or new references.
```

Provide the preceding chapters, selected source material, and relevant author constraints. The skill can only assess repetition within material it can actually read. A file called “final” is not automatically an author-approved manuscript.

## Offline audit helpers

These helpers read local inputs and write a JSON report. They do not contact academic services or rewrite the manuscript.

```sh
python scripts/graduated_audit.py doctor
python scripts/graduated_audit.py inventory \
  --paths "previous-chapter.docx" "used-references.json" \
  --out ".graduated-skills/prior-inventory.json"
python scripts/graduated_audit.py check \
  --prior ".graduated-skills/prior-inventory.json" \
  --references "new-references.json" \
  --draft "new-section.txt" \
  --out ".graduated-skills/check.json" \
  --target 20 --tolerance 2
```

For PowerShell, place a command on one line or use PowerShell's continuation syntax instead of the shell backslashes above. Each command also supports `--help`.

`inventory` accepts explicit files or directories. Use `--exclude` when a directory also contains the current draft or a candidate pool. Inventory prior chapters and adopted references, rather than raw search responses and every paper appearing in their bibliographies. PDF, scanned pages, and other unsupported formats need an appropriate text-reading step first.

`check` can flag repeated DOI/title records, missing citation targets, incomplete reading or qualification fields, and long literal overlaps. Its reports retain:

```json
{
  "external_verification_performed": false,
  "semantic_review_required": true
}
```

**A clean report is not an external reference verification or a semantic originality certificate.** The author or assistant must read the sources and assess the argument. See the [record format and audit guide](references/project-context-and-audit.md) for fields and interpretation.

## Optional Nature Skills adapters

The core workflow and offline tools run without Nature Skills. If compatible modules are already installed and authorized for use, follow [the adapter guide](references/nature-integration.md). To require their presence explicitly:

```sh
python scripts/graduated_audit.py doctor --require-nature
```

This repository does not bundle or relicense those modules, supply publisher credentials, or grant access to subscription literature. Adapter names identify optional local integrations. This project is not affiliated with or endorsed by Nature, Springer Nature, or the Nature Index.

## Evidence and author responsibility

Full text, relevant sections, abstracts, and metadata have different evidential reach. When access is limited, report what was read and narrow the claim to what that material supports. Metadata alone cannot establish an experimental finding. If the requested number of suitable papers cannot be obtained, report the actual coverage and specific gap instead of inventing references or adding irrelevant ones.

Preserve distinctions between measured effects, correlations, model predictions, and hypotheses. Do not infer a species from a broad taxonomic marker or long-term persistence from a removal rate or short-term recovery measurement. Authors remain responsible for source interpretation, citation accuracy, originality, and the final manuscript.

## Example and release checks

The [synthetic offline example](examples/README.md) demonstrates the audit commands without using a real manuscript or reference library.

Release checks additionally use development-only dependencies:

```sh
python -m pip install -r requirements-dev.txt
python scripts/validate_release.py
python scripts/build_release.py --out dist
```

The archive contains only the reviewed public source files. Repository code and local archives are not a published GitHub release until the owner chooses to upload them.

## Development and contribution

Run the local checks with:

```sh
python scripts/self_test.py
python scripts/test_install.py
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for reproducible bug reports and proposed changes, and [CHANGELOG.md](CHANGELOG.md) for version notes. Cloud CI results are reported by the repository workflow when it runs; local checks do not establish a cloud result.

Software citation metadata is available in [CITATION.cff](CITATION.cff). No DOI is claimed for this project.

## License

The project's original code, documentation, and skill instructions are distributed under the [MIT License](LICENSE). Third-party skills and publications retain their own licenses. Publication full texts, personal manuscripts, reference libraries, account credentials, and project-specific writing records are not part of this distribution.
