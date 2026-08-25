# Skills Library — OrderFlow

This directory is where you will build your Skill library during the Week 5 mini project.

## How to Use This Directory

```
skills/
├── README.md               ← This file (Skill index)
├── SKILL_TEMPLATE.md       ← Copy this to start a new Skill
├── REVIEW_TEMPLATE.md      ← Use this to peer-review a partner's Skill
├── [your-skill-1]/
│   ├── SKILL.md
│   └── examples/
└── [your-skill-2]/
    ├── SKILL.md
    └── examples/
```

## Skill Index

| Skill | Category | Version | Status | Owner |
|---|---|---|---|---|
| [`architect-review`](architect-review/SKILL.md) | documentation | v1.0.0 | draft | Week 5 Mini Project — Agent 1 (Architect) pipeline |
| [`security-audit`](security-audit/SKILL.md) | security | v1.0.0 | draft | Week 5 Mini Project — Agent 2 (Security) pipeline |

**`architect-review`**
- *Purpose:* Reusable architecture/documentation review of one source module, producing a structured architecture artifact.
- *Input:* `SCOPE` (the single module or file path, substituted as `{{SCOPE}}`) and `CONTEXT` (`CLAUDE.md` project instructions).
- *Output:* A structured Markdown document with exactly four sections — `## Module Boundary`, `## API Surface`, `## Data Flow`, `## Dependencies` — directly saveable as an architecture artifact (for example `design.md`). No security analysis, no severity, no remediation.

**`security-audit`**
- *Purpose:* Reusable evidence-bound security review of one source module using a validated architecture artifact, producing strict machine-readable JSON findings.
- *Input:* `SCOPE` (the single module or file path, substituted as `{{SCOPE}}`), `CONTEXT` (`CLAUDE.md` project instructions), and `ARCHITECTURE_ARTIFACT` (the upstream architecture document for the same scope, validated before use).
- *Output:* A strict JSON array of findings, each object carrying exactly the eight fields `id`, `title`, `severity`, `owasp_category`, `location`, `evidence`, `impact`, `recommendation`, ordered by descending severity — directly saveable as a findings artifact (for example `findings.json`). Analysis only; no remediation is implemented.

## Adding a New Skill

1. Copy `SKILL_TEMPLATE.md` into a new folder: `skills/[skill-name]/SKILL.md`
2. Fill in all 5 sections
3. Run 3 test cases and document results in the Tests table
4. Update the index table above
5. Ask a partner to review using `REVIEW_TEMPLATE.md`
