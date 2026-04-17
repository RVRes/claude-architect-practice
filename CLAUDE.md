# CCA-F Exam Prep — Project Context

This repo is an AI-assisted study system for the **Claude Certified Architect – Foundations (CCA-F)** certification exam. It uses Claude Code as an interactive examiner that runs adaptive practice sessions, tracks your progress across iterations, and targets your weak areas with custom questions.

## How to Start a Practice Session

```
/practice
```

This invokes `.claude/commands/practice.md` — the full exam session workflow.

**Fallback — if `/practice` is not available** (e.g. running outside the CLI): read and execute `.claude/commands/practice.md` directly from the project root.

## Project Structure

```
Exam/                    # All exam content (committed)
  QUESTIONS.md           # 120 questions across 8 scenarios — primary source of truth
  TOPICS.md              # Knowledge domains covered by the exam
  SCENARIOS.md           # All 8 scenario descriptions
  RESULTS_TEMPLATE.md    # Template used by /practice to write iteration results
  LINKS.md               # Curated study links and resources

Learning/                # Your personal progress — gitignored
  Iter_001/
    RESULTS.md           # Auto-generated after each /practice session
  Iter_002/
    RESULTS.md
  ...

.personal/               # Your personal materials — gitignored
  AntropicPracticeExam.md
  Path and guides/       # Official PDFs (exam guide, FAQ)
  ...

.claude/
  commands/
    practice.md          # The /practice slash command
  settings.local.json    # Local settings — gitignored
```

## Personal Materials

Place your personal files (official PDF guides, practice exam answers, notes) in `.personal/`. This folder is gitignored and never committed. It will not be present on a freshly cloned repo — create it locally and add your own materials.

## Content Standards

This is a documentation-only repository — no source code. No linting, formatting, or build steps apply. Do not create source files unless explicitly asked.

## Notes for Claude

| Rule | When it applies |
|---|---|
| Read all `Learning/Iter_*/RESULTS.md` | Start of every new session |
| Treat `Learning/` and `.personal/` as absent | Freshly cloned repo — these folders are gitignored |
| Do not contradict `Exam/QUESTIONS.md` without noting disagreement | Any Q&A evaluation |
