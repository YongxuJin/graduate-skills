# Optional Nature Skill adapters

Graduated Skills works independently. These adapters are separately installed skills; their files,
licenses, services and credentials are not supplied by this repository. This project is not affiliated with
Nature, Springer Nature, Nature Index or the Chinese Academy of Sciences.

## Discover and load

Use the host's available-skill catalogue. In a conventional Codex installation an adapter can be a sibling
folder under the configured skills directory. Resolve the actual path rather than a fixed username.
Read the adapter's SKILL.md and only modules needed for the task. Missing adapters do not prevent
work that the core workflow can complete, and must not be reported as having been used.

| Task | Optional adapter |
|---|---|
| Review drafting/restructuring | nature-writing: review and related-work |
| Prose and terminology | nature-polishing |
| Discovery and metadata | nature-academic-search |
| Conflicting bibliographic fields | nature-ref-verifier |
| Lawful full-text retrieval | nature-downloader; retain the author's main-text/SI scope |
| Source figures and methods | nature-reader |
| Complex load-bearing paper | nature-paper-card or nature-paper-xray |
| Explicit Nature/CNS-family request | nature-citation; Nature Index does not mean Nature-publisher sources only |
| Word output | nature-paper2word |

Without an adapter, use the host's available scholarly connectors or public publisher/identifier services,
and the self-contained evidence and writing guides. Never invent tool results or a successful connection.
Do not guess an upstream repository or redistribute another person's local adapter files.

## Availability

Run from the repository/skill directory:

```sh
python scripts/graduated_audit.py doctor
```

This checks local paths, not plugin connectivity or account entitlements. Normal mode supports a
standalone installation. If a task specifically requires the three main Nature adapters, opt into strict mode:

```sh
python scripts/graduated_audit.py doctor --skills-root "/path/to/skills" --require-nature
```

The author's language and task scope override adapter defaults. Reuse an already answered SI/main-text
choice. A failed retrieval is not full-text reading. Do not turn a one-paragraph edit into a 20-paper search.
