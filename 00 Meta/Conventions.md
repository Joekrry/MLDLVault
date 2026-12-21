---
tags: [meta]
status: complete
---

# Conventions

## Note standard
Every concept note follows [[Concept Note Template]]. Sections that do not apply are omitted, never padded.

1. **Intuition**: one paragraph, no formulas.
2. **Definition and setup**: notation fixed before use ([[Notation and Symbols]]).
3. **Mathematics**: derivations shown step by step, not just results; assumptions stated.
4. **Variants and relations**: how it connects to neighboring concepts (wikilinks).
5. **Hyperparameters and complexity**: what to tune, time and memory cost.
6. **Failure modes and diagnostics**: symptoms, causes, checks, fixes. This section is mandatory for every method.
7. **Pitfalls and caveats**: where common claims are wrong or contested.
8. **Code sketch**: minimal and correct, where it clarifies.
9. **References**: primary sources only; no claim without a source when it is empirical or historical.

## Formatting
- Math in LaTeX: inline `$...$`, display `$$...$$`. Inside tables use `\lvert x\rvert` instead of `|x|`.
- File names equal note titles; links are wikilinks (title in double square brackets).
- Frontmatter: `tags` and `status` (`planned`, `draft`, `complete`).
- Section indexes are named `MOC - <Section>` and hold checklists of planned notes.

## Accuracy policy
Claims that are empirical, historical or contested name their source. Where evidence is mixed, the note says so.
