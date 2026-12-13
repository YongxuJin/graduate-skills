---
name: graduated-skills
description: >-
  Draft, expand, integrate and polish thesis literature reviews and mechanism sections,
  with cross-chapter claim reuse checks, evidence-grounded technical language and source verification.
  Use for Graduated Skills, graduate-thesis reviews, mechanism synthesis or avoiding repetition of earlier chapters.
license: MIT
metadata:
  version: "1.1.0"
  short-description: "Evidence-grounded thesis reviews and mechanism writing"
---

# Graduated Skills

Produce thesis prose that an author can inspect, revise and trace to sources. Organize reviews by mechanisms
and questions, not by a sequence of papers. Follow the author's current scope, language and reference policy.
Finish the requested work without adding an outline-approval gate.

The core workflow and offline helper work without other skills, accounts or network services. Separately
installed Nature Skills are optional adapters, not bundled components or official journal services.

## Match the task

- Chapter drafting or substantial expansion defaults to approximately 20 new references, usually 18–22.
- Paragraph extension retrieves evidence needed for the new claims; do not inflate the bibliography.
- Language-only editing retains facts and citations unless the author asks for additional evidence.
- Merging sections consolidates duplicate claims and renumbers citations without changing their support.

Explicit user instructions override these defaults. Use the requested language; otherwise retain the project's
language or the supplied draft's language. A Chinese author's existing preference remains Chinese; do not
translate just because an adapter has an English or `zh-to-en` module name.

## Optional adapters

When an applicable adapter is installed, read its actual SKILL.md and relevant modules before using it.
Otherwise follow this self-contained workflow and its linked guides, and do not claim the adapter was used.

| Work | Optional adapter |
|---|---|
| New review or argument restructuring | `nature-writing`: review and related-work |
| Local/final prose and terminology | `nature-polishing` |
| Source discovery and metadata | `nature-academic-search`: multi-source-search and citation-verification |
| Conflicting or final reference fields | `nature-ref-verifier` |

See [integration](references/nature-integration.md) for retrieval, close reading and document-output adapters.
Do not guess their repositories, download them automatically or assume they share this project's license.

## Read previous work before adding content

State the section's job and its connection to adjacent chapters. Read supplied previous passages and relevant
working files. If `.graduated-skills/context.json` exists, use it to locate chapters, reference records and
preferences. A filename such as “final” does not establish author approval.

**Shared high-level conclusions may recur; specific descriptions should not.** Compare the substrate,
organism, treatment, method, quantitative result, denominator and interpretation, not only matching wording.
Changing a sentence or substituting a citation does not by itself create new content.

- Compress already developed definitions, experiments and detailed mechanisms into a necessary brief bridge.
- A new condition, comparison or direct result can add substance; state what it adds without replaying the old case.
- Keep necessary existing bridge citations separate from references counted as new.
- Assess only the previous material actually available. Do not claim to have checked inaccessible conversation history.

Keep a chapter-to-claim-to-source record. The helper flags literal overlap and reference reuse; it does not
certify semantic novelty. See [project context and audit](references/project-context-and-audit.md).

## Qualify sources and read evidence

The default high-selectivity profile accepts English papers in CAS major-category Zone 1 SCI/SCIE journals
or official Nature Index source journals, preferring both. An explicit requirement for both uses the
intersection. Authors in other disciplines may explicitly select a different field-appropriate peer-reviewed
source policy; never silently relax the chosen policy.

Record qualification routes separately. JCR Q1, a subcategory rank, a different ranking service or a Nature
publisher brand does not establish CAS major-category Zone 1 or Nature Index membership. Record the
edition, source and check date. Include relevant literature in the requested languages. Chinese papers and
authorized theses retain their actual publication type; do not assign them unverified SCI status.

1. Inventory previously delivered references by DOI, normalized title and version relationships. Search
   candidates and all references in a raw API response are not automatically previously cited literature.
2. Prefer original research. Read methods and relevant results for load-bearing claims. Cite a review for its
   own synthesis without presenting its cited experiments as originals personally read.
3. Record the tested substrate/matrix, treatment, organism resolution, measured endpoint, quantity/denominator,
   supported claim and important unmeasured outcomes.
4. Distinguish full text, relevant sections, original abstract and metadata only. A title is not empirical evidence.
5. An abstract supports what it reports, not unreported strains, doses, controls or causal steps.
6. New core references should differ from prior references. Existing bridges do not count toward the new target;
   obey an explicit all-new requirement if it disallows bridges.

If a directly relevant study fails the requested journal policy, retain it in the internal evidence-boundary
record. Its exclusion does not justify saying that no direct research exists. Continue authorized discovery
and deliver supported prose with exact remaining gaps; do not fabricate or pad the count.

Read [evidence and novelty](references/evidence-and-novelty.md) when building or auditing the evidence record.

## Synthesize mechanisms

Give each paragraph one mechanistic job. Connect the input/treatment to a specific process or location,
then to an organism/component response, a measured change and its bounded meaning. Leave unsupported
arrows as identified inference or remove them.

- Avoid author-by-author experimental catalogues and the replay of an author's own Results/Discussion.
- Keep examples that establish conditions, mechanisms or disagreements; stop adding interchangeable cases.
- Retain conditions that change interpretation: matrix, treatment, time, comparator, units and denominator.
- Name the actual molecule, fraction, organism, reaction or measurement instead of only “important role” or “potential”.
- Use only the taxonomic resolution supported by the paper; never manufacture species/strain names from a phylum or biomarker.
- Explain what a technique measures and how far interpretation reaches; an instrument name is not a mechanism.
- Match verbs to intervention, association, model inference, predicted function or hypothesis.

Use the soil-carbon examples in the evidence guide only for that domain. Apply the corresponding endpoint
distinctions in other disciplines rather than forcing soil-carbon vocabulary into them.

## Merge, verify and deliver

Consolidate repeated claims and endings before polishing sentences. Use `nature-polishing` when available,
or apply the same fact-preserving terminology and evidence-strength checks directly. Check numbering,
authors, title, formal volume year, online date, pages/article number and DOI. Do not use a DOI-title mismatch
as support while it remains unresolved.

Default delivery: a short account of changes and actual adapters/tools used, complete prose with nearby
citations, a consistent reference list, and only material reading/scope limitations. Respect requests for one
paragraph or another format. Metadata checking is not full-text reading; literal matching is not semantic review.

Keep project records in the author's project, not the global skill or a public repository. Skill Markdown is
not the default thesis-delivery format. Honor the requested file type; Word is useful when the author asks
for a thesis document without specifying another format.

Read authorized reference libraries without modifying or importing entries unless requested. Main text is
the default scope; preserve the author's SI preference and reuse a known batch choice. This skill provides
a writing workflow, not standing authorization for system changes, uploads or external account actions.
