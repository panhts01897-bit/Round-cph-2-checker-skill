# Construction Project Hunt 2026 - Round 2 Verify Skill

A Claude skill that checks a team's **Round 2 workbook (.xlsx)** and **Word report (.docx)** before submission. Companion to the `round-2-construction-project-hunt` research skill.

> Unofficial student-made tool. Not affiliated with the contest organizers or MCR Engineers.

## Three parts, in order

1. **Information:** cross-checks every key fact on at least two independent sources (government documents first, then news). Flags wrong, outdated, conflicting and single-source facts, and searches again for every "Not publicly identified" to find missed information.
2. **Rules:** honesty rules, statuses, ratings, no feasibility claims, source IDs and access dates, fully English text.
3. **Structure:** matches the organizers' workbook and report, no leftover placeholders, dropdown values, nothing extra.

## Folder

```
round-2-verify-construction-project-hunt/
├── SKILL.md
├── README.md
├── HOW_TO_USE.md              # Step-by-step guide for teammates
└── references/
    └── example-findings.md    # Worked example of what a verification finds
```

No code is needed. Teammates: read `HOW_TO_USE.md`. Give the skill to an AI with web search, upload your workbook and report, and let it run the steps.

## Limits

- Part 1 needs web search. Without it the AI can only check rules and structure.
- Some sources (blocked PDFs, login pages) cannot be opened. These are reported as unverifiable and need a person.
- A clean result is not a guarantee. This is preliminary research, not a feasibility study.
