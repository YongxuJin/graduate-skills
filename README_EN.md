# Graduate Skills

[中文说明](README.md) · [Project website](https://yongxujin.github.io/graduate-skills/) · [GitHub repository](https://github.com/YongxuJin/graduate-skills) · Version 2.0.0

Graduate Skills is an open-source Codex skill for undergraduate, master's and doctoral thesis reviews, mechanism writing and academic editing. It supports cross-chapter review of repeated claims and reference records, addresses concrete argument and continuity problems, and replaces generic wording with specific statements whose objects, relationships, conditions and evidence are clear.

## Contents

- [1. Founder](#founder)
- [2. Purpose and main uses](#purpose)
- [3. Quick start](#quick-start)
- [4. Installation and upgrades](#installation)
  - [4.1 Install](#install)
  - [4.2 Upgrade and migrate the former name](#upgrade)
- [5. Workflow index](#workflows)
- [6. Offline review tools](#offline-tools)
  - [6.1 Environment, prior work and references](#reference-tools)
  - [6.2 Chapter relationships, precise expression and feedback](#thesis-tools)
- [7. Optional coordination and design references](#coordination)
- [8. Project lessons and evidence boundaries](#project-learning)
- [9. Contributing, releases and citation](#contributing)
- [10. Website and search](#discovery)
- [11. License](#license)

<a id="founder"></a>
## 1. Founder

Hello, I am Jin Yongxu (金永旭), founder of Graduate Skills. I wish you a smooth path to graduation.

<a id="purpose"></a>
## 2. Purpose and main uses

A coherent thesis connects its questions, claims, evidence and conclusions, with a clear job for each chapter. Graduate Skills checks those relationships before adjusting paragraphs and sentences, helping authors produce prose that can be explained, traced and reviewed.

- **Find concrete argument problems:** missing definitions or premises, unsupported inferential steps, evidence–claim mismatches and unanswered research questions.
- **Connect chapters:** establish what the previous chapter supplies, what the current chapter must resolve and what the next chapter requires.
- **Review detailed claim reuse:** compare claims, cases, conditions, findings and interpretations; preserve necessary bridges and compress repeated exposition. Paraphrasing or changing a citation does not establish new content.
- **Replace generic wording with specific expression:** identify the object, relationship, relevant conditions, evidence and inferential boundary, while removing empty claims and repeated explanation. Specificity follows the material available; it does not mean adding jargon or invented detail.
- **Synthesize reviews by questions and mechanisms:** organize support, disagreement and applicable conditions rather than listing one paper after another.
- **Keep traceable reference records:** distinguish source identity, actual reading scope, claim support and source eligibility. Correct bibliographic metadata does not by itself establish evidential support.
- **Maintain consistency across outputs:** check the names, quantities and claims affected by an edit in the main text, abstract, tables, conclusions and related presentation materials.

The workflow applies to natural sciences, engineering, social sciences and humanities. Empirical work can specify observations, comparisons and uncertainty; engineering work can specify systems, constraints and evaluation; humanities work can specify concepts, primary material and interpretation. Concrete expression does not require every discipline to use experiments or numerical metrics.

Undergraduate, master's and doctoral work are different writing contexts, not fixed word counts or reference quotas. Institution rules, disciplinary practice, author goals and the current task determine the applicable requirements. The author's explicit choices control language, citation style and delivery format.

Source policies are project-specific too. Relevant evidence may include peer-reviewed research, scholarly books, conference papers, standards, archives, datasets and other appropriate sources. CAS major-category Zone 1 or Nature Index membership can be an author-selected filter; neither is a universal requirement for all disciplines or interchangeable with JCR Q1, another ranking or a publisher brand. Retrieval targets follow the task and evidence need; a local edit does not automatically become a new literature search.

<a id="quick-start"></a>
## 3. Quick start

Invoke `$graduate-skills` in Codex on the next turn after installation. If the skill list has not refreshed, open a new conversation. Other assistants that support local instruction files can read [SKILL.md](SKILL.md) and follow the workflow with their available tools.

For a chapter integration task:

~~~text
Use $graduate-skills to integrate this review section for a master's thesis.
Read the supplied preceding and following chapters, establish the section's
question and check detailed claim reuse. Organize the prose by evidence and
mechanism, replacing generic statements with clear objects and relationships.
Keep the real sources and reading scope; identify specific evidence gaps.
~~~

For a local edit:

~~~text
Use $graduate-skills to revise only the logic and wording of these two paragraphs.
Keep the existing language, facts and citations. Identify any missing premise
or connection between the paragraphs.
~~~

For a non-experimental discipline:

~~~text
Use $graduate-skills to review this undergraduate thesis chapter on textual analysis.
Distinguish primary material, prior scholarship and my interpretation. Find concept
drift and inferential gaps, then revise from the supplied material while preserving
the connections to the preceding question and the following conclusion.
~~~

Supply the chapters, materials and constraints needed for this task. Review coverage is limited to what was actually read; a filename containing “final” does not establish author approval.

<a id="installation"></a>
## 4. Installation and upgrades

<a id="install"></a>
### 4.1 Install

Download and extract the repository ZIP or open a local clone. The installer and offline tools require **Python 3.11 or newer** and use the Python standard library.

~~~sh
python --version
python scripts/install_skill.py --dry-run
python scripts/install_skill.py
~~~

Replace `python` with `python3` or an installed interpreter's full path when needed. On Windows, `python` may be a Microsoft Store alias; confirm that it reports an actual version.

The default destination is `skills/graduate-skills` under `CODEX_HOME`, or `~/.codex/skills/graduate-skills` when that variable is unset. Select another skills directory with:

~~~sh
python scripts/install_skill.py --skills-dir "/path/to/skills"
~~~

<a id="upgrade"></a>
### 4.2 Upgrade and migrate the former name

The formal project name is **Graduate Skills**, invoked as `$graduate-skills`; its former name was Graduated Skills. Preview before upgrading an existing installation or migrating the former name:

~~~sh
python scripts/install_skill.py --upgrade --dry-run
python scripts/install_skill.py --upgrade
~~~

Ordinary upgrades of an existing `graduate-skills` installation back it up before overwriting managed files and preserve unknown user files. A former-name migration installs the canonical directory first, then moves the complete `graduated-skills` directory to a backup outside the skills directory and creates an explicit-invocation-only compatibility entry. Unknown legacy files remain in that intact backup. The installer prints the destination and backup paths.

<a id="workflows"></a>
## 5. Workflow index

| Task | Main work | Delivery focus |
|---|---|---|
| Thesis or chapter logic review | Relate questions, chapter roles, premises, evidence and conclusions | Located issues, their consequences and actionable edits |
| Chapter continuity | Check preceding outputs, current purpose and later dependencies | Substantive structural links and transitions |
| Review and mechanism synthesis | Integrate questions, processes, disagreements and conditions | Usable prose with nearby citations |
| Precise expression and editing | Diagnose unclear objects, relationships, conditions and empty explanation | Specific wording supported by the supplied material |
| Cross-chapter reuse review | Compare concrete claims, cases, findings and interpretations | Necessary bridges, compression or cross-references |
| Reference and evidence review | Separate identity, reading scope, support and eligibility | Explicit verification states and remaining gaps |
| Revision and output alignment | Recheck only dependencies affected by the change | Consistent text, abstracts, displays and presentations |

The core writing workflow operates independently. When a task needs retrieval, computation, a reader or a Word/PPT artifact, select the appropriate specialist skill and check its actual tool and data requirements.

<a id="offline-tools"></a>
## 6. Offline review tools

These programs read local inputs and write JSON reports. They do not contact academic services or rewrite the thesis for the author.

<a id="reference-tools"></a>
### 6.1 Environment, prior work and references

~~~sh
python scripts/graduate_audit.py doctor
python scripts/graduate_audit.py inventory --paths examples/prior-chapter.txt examples/prior-references.json --out .graduate-skills/prior-inventory.json
python scripts/graduate_audit.py check --prior .graduate-skills/prior-inventory.json --references examples/candidate-references.json --draft examples/draft.txt --out .graduate-skills/check.json
~~~

`inventory` should cover chapters and references the author actually adopted. Raw search results and all sources in their bibliographies are not automatically prior use. Use `--exclude` when a directory also includes a candidate pool or current draft. PDF, scanned pages and other unsupported formats need an appropriate text-reading step first.

`check` examines repeated DOI/title records, citation targets, record fields and longer literal overlaps. It uses a general source policy by default; use `--source-policy cas1-or-ni` when the project requires CAS major-category Zone 1 or Nature Index sources, or `--source-policy cas1-and-ni` when both are required. A count target is optional and should reflect the author's request, for example `--target 20 --tolerance 2`.

Reports retain these boundaries:

~~~json
{
  "external_verification_performed": false,
  "semantic_review_required": true
}
~~~

Complete fields or an absence of flags do not establish external source verification, semantic originality or a sound thesis argument. See the [project record and audit guide](references/project-context-and-audit.md).

<a id="thesis-tools"></a>
### 6.2 Chapter relationships, precise expression and feedback

~~~sh
python scripts/thesis_review.py outline --map examples/chapter-map.json --out .graduate-skills/chapter-report.json
python scripts/thesis_review.py precision --draft examples/precision-draft.txt --out .graduate-skills/precision-report.json
python scripts/thesis_review.py learn --feedback examples/feedback.json --out .graduate-skills/lessons/batch-01.json
~~~

- `outline` checks declared chapter relationships and dependencies, surfacing structural issues that need further reading.
- `precision` flags potentially generic wording or missing relationships for review; a flag does not establish that a sentence is wrong.
- `learn` organizes feedback and its applicable scope as project lessons; a candidate lesson does not automatically become a rule for every thesis.

`learn` records one feedback batch without merging history or replacing an existing output. Use a fresh path such as `batch-02.json` for later batches and read applicable earlier batches when continuing the project.

Use `--help` for each command's actual arguments. The [synthetic examples](examples/README.md) contain no real manuscripts or personal reference libraries. Chapter relationships and wording candidates still need semantic review in context; program reports do not replace scholarly judgment.

<a id="coordination"></a>
## 7. Optional coordination and design references

Graduate Skills keeps a primary workflow for thesis logic and expression, coordinating already installed specialist skills when useful:

| Optional collection | Appropriate responsibilities |
|---|---|
| Academic Research Skills | Research questions, staged research-to-paper planning, review and manuscript-review workflows |
| Scientific Agent Skills | Specialist databases, experimental design, statistical computation, data processing and scientific visualization |
| Nature Skills | Literature access and close reading, section writing, editing, reference review, Word/PPT and reviewer responses |

Read the actual module before use, check its inputs, outputs and available tools, and preserve the author's language, scope and evidence requirements. Installed skill files do not establish that runtime packages, database entitlements or external services are configured.

See the [coordination guide](references/skill-coordination.md) for assignments. The [design review and improvement record](references/design-review.md) documents the instructions read, gaps relative to thesis tasks and the reasons for additions. These comparisons distinguish design gaps from intentional responsibilities and do not rank measured performance.

This project does not bundle or relicense those three collections, supply publisher credentials or grant subscription access. It is not officially affiliated with or endorsed by those maintainers, Nature, Springer Nature or the Nature Index.

<a id="project-learning"></a>
## 8. Project lessons and evidence boundaries

“Learning” here means traceable file records: capturing the problem, accepted edit, rationale, evidence and scope from explicit author feedback for later use in the same project. It is not model-parameter training and does not make one edit a universal disciplinary rule.

Separate observations, candidate lessons and adopted rules. Reuse choices the author has already accepted without repeatedly requesting confirmation. Clarify material decisions that would change the argument, evidential meaning or authorized scope. Personal manuscripts, raw feedback and reference libraries remain in the author's project.

Source identity, correct metadata, full-text availability, actual reading and support for a specific claim are separate states. Distinguish observations, associations, model outputs, interpretations and hypotheses. Record the actual reading scope when access is limited; name the missing premise or evidence and continue parts that do not depend on it. Authors remain responsible for interpretation, references, originality and the final manuscript.

<a id="contributing"></a>
## 9. Contributing, releases and citation

Run local checks with:

~~~sh
python scripts/self_test.py
python scripts/test_install.py
~~~

Release checks additionally use development dependencies; the installer and offline tools themselves still use only the standard library:

~~~sh
python -m pip install -r requirements-dev.txt
python scripts/validate_release.py
python scripts/build_release.py --out dist
~~~

See [CONTRIBUTING.md](CONTRIBUTING.md) for reproducible reports and changes, and [CHANGELOG.md](CHANGELOG.md) for version notes. Prefer de-identified or synthetic examples when reporting an issue.

Software citation metadata is in [CITATION.cff](CITATION.cff). No DOI is claimed. Local checks, archive creation and cloud CI runs are verified separately; publication status follows the repository and website actually deployed.

<a id="discovery"></a>
## 10. Website and search

- Project name: **Graduate Skills**.
- Repository and installation identifier: `graduate-skills`.
- Founder: Jin Yongxu (金永旭).
- The [project website](https://yongxujin.github.io/graduate-skills/) and [GitHub repository](https://github.com/YongxuJin/graduate-skills) provide the introduction, instructions and source.

Search with `"Graduate Skills" "Jin Yongxu"` or `Graduate Skills 金永旭`. Accurate descriptions, consistent naming and crawlable pages help search engines discover the project. Acceptance of an indexing notification does not establish indexing, and indexing does not establish first-page placement. Search engines determine results; the project does not promise first-page rankings.

<a id="license"></a>
## 11. License

The project's original code, documentation and skill instructions use the [MIT License](LICENSE). Third-party skills and publications retain their own licenses. Public distributions exclude publication full texts, personal manuscripts, reference libraries, credentials and project-specific writing records.
