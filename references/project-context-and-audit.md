# Project context and offline audit

Use local project records for substantial writing or cross-chapter integration. Reuse them for local edits
instead of rescanning an entire thesis. Keep them in the author's project, not a global skill or public repository.

## Suggested private project records

- `.graduated-skills/context.json`: chapter locations, working/author-approved status, language and preferences.
- `.graduated-skills/prior-inventory.json`: selected earlier files and their reference identifiers/titles.
- `.graduated-skills/specific-claims.json`: passages, chapter roles and semantic-review notes.
- Task-specific references, evidence and audit reports that were actually used.

A filename such as “final” does not establish approval. Mark an unsynchronized file rather than claiming
the latest conversation changes are saved. Only claim review of materials actually read.

Reference history may include previously delivered drafts. Search caches, candidate pools and every
reference inside a raw database response must not all become previously cited literature.

## Commands

Run from the repository/skill directory, or use the script's actual absolute path. No fixed username or
operating-system-specific installation path is needed. One line per command works in common shells.

```sh
python scripts/graduated_audit.py doctor
python scripts/graduated_audit.py inventory --paths "previous-chapter.docx" "used-references.json" --out ".graduated-skills/prior-inventory.json"
python scripts/graduated_audit.py inventory --paths "chapters" --exclude "chapters/current-draft.docx" "chapters/candidates.json" --out ".graduated-skills/prior-inventory.json"
python scripts/graduated_audit.py check --prior ".graduated-skills/prior-inventory.json" --references "selected-references.json" --draft "current-draft.txt" --out ".graduated-skills/check.json" --target 20 --tolerance 2
```

The helper reads inputs and writes only the requested report. It does not fetch sources, rewrite drafts
or certify eligibility. An explicit source file cannot be overwritten as output. Directory scans omit the
state directory and their own output to prevent recursive inventory growth.

### doctor

Checks the core and optional adapter paths, not remote connectivity or entitlements. Standalone mode
is supported. `--require-nature` explicitly requires the three main Nature adapters.

### inventory

Collects DOI/title identifiers and readable body text from explicitly selected supported files. Basic
DOCX content is read using ZIP/XML. PDF/scanned or unsupported formats need appropriate extraction
first. Do not describe a partly unread scope as a complete thesis check.

Reference sections contribute DOI identifiers but do not participate in literal body-overlap comparisons.
Choose actual prior chapters and adopted references, not an undifferentiated research cache.

### check

Flags already used or repeated references, long literal overlap, numeric citation mismatches and
incomplete reading/eligibility records. `review_required` means there are issues to inspect, not that the
author must approve another workflow step or that supported writing should stop.

The report preserves `external_verification_performed=false` and `semantic_review_required=true`.
Present source fields do not prove that the source was read or that a journal qualifies. No literal overlap
does not establish semantic novelty. Those assessments require actual reading.

## Reference JSON

Use a list or an object containing `references`. Useful fields are `id`, `number`, `title`, `doi`, `journal`,
`authors`, `year`, `language`, `reading_level`, `reading_source` and `eligibility`. Keep a publisher/library
URL when a work has no DOI rather than inventing one.

Reading levels: `full_text`, `relevant_sections`, `abstract`, `metadata_only`. Metadata only supports
discovery, not an experimental finding.

CAS provenance shape (the example is not a verified journal record):

```json
{
  "status": "verified",
  "route": "cas_major_zone1",
  "year": 2025,
  "major_rank": 1,
  "source_url": "https://actual-ranking-source.example/journal-record"
}
```

Nature Index provenance shape:

```json
{
  "status": "verified",
  "route": "nature_index",
  "journal_present": true,
  "source_url": "https://www.nature.com/nature-index/faq#journals"
}
```

For `route="both"`, provide separate `cas` and `nature_index` objects with their provenance. Chinese
and other non-English sources retain the author-selected publication policy and source information;
do not assign unverified SCI status to a journal or thesis.

A permitted existing bridge uses `role="bridge_existing"` or `is_new=false` and does not count as new.
An explicit all-new requirement disallows bridges.

## Specific-claim records

Keep the actual source path, passage and chapter role. Add substrate, organism resolution, method,
quantity/denominator, supported interpretation and reference identifiers when material. A paragraph
snapshot helps locate earlier content, but is not itself a completed semantic analysis.

Update adopted references and claim records after delivery. Preserve working versus author-approved
status and keep this private project state out of public packages.
