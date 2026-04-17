# CCA-F Exam Prep with Claude Code

An AI-assisted study system for the **Claude Certified Architect – Foundations (CCA-F)** certification exam, built on top of [Claude Code](https://claude.ai/claude-code).

Instead of static flashcards, this repo gives you an interactive examiner that runs full practice sessions, evaluates your answers against official answer keys, explains your mistakes, and adapts each session to target the gaps you showed in previous ones.

---

## What Is the CCA-F Exam?

The Claude Certified Architect – Foundations certification is Anthropic's official exam for engineers and architects who design and build production systems with Claude. It covers:

- Agentic system design (orchestration, tool use, multi-agent patterns)
- Claude Code integration (CI/CD, hooks, non-interactive mode)
- Prompt engineering (few-shot, structured output, context management)
- API patterns (Message Batches, streaming, error handling)
- Safety and escalation design (human-in-the-loop, guardrails)
- MCP (Model Context Protocol) tool and server design

The exam consists of scenario-based questions. Each scenario describes a real engineering problem; questions test your ability to choose the correct architectural decision, API usage, or prompt strategy.

- **Format:** ~65 multiple-choice questions, scenario-based
- **Passing score:** 700 / 1000 (recommended: practice until 900+)
- **Registration:** https://anthropic.skilljar.com/claude-certified-architect-foundations-certification

---

## How This Repo Works

The core workflow is a Claude Code slash command — `/practice` — that runs a full exam practice session:

1. **Reads your history** — loads all previous iteration results to identify your weak areas.
2. **Selects a scenario** — picks a scenario from the question bank, avoiding repeats from the last two sessions.
3. **Asks 15 questions** — one at a time, in random order, from the official question set.
4. **Evaluates each answer** — tells you if you're right or wrong, explains the tradeoff, and names the anti-pattern.
5. **Creates 5 adaptive questions** — generates custom questions targeting the specific topics you struggled with in this session.
6. **Writes a RESULTS.md** — saves a structured summary of your performance to `Learning/Iter_N/`.
7. **Shows a progress summary** — compares this session to previous ones, showing what's improving and what still needs work.

Sessions are stateful across conversations: every time you run `/practice`, it reads your full history and builds on it.

---

## Prerequisites

- [Claude Code](https://claude.ai/claude-code) installed and authenticated
- A Claude account with API access

---

## Setup

### 1. Clone the repo

```bash
git clone <repo-url>
cd <repo-folder>
```

### 2. Add your personal materials (optional but recommended)

Create a `.personal/` folder in the project root — this folder is gitignored and never committed:

```
.personal/
  AntropicPracticeExam.md         # Official practice exam Q&A (from Anthropic Academy)
  Path and guides/
    instructor_..._Exam_Guide.pdf  # Official exam guide PDF
    instructor_..._FAQs.pdf        # Official FAQ PDF
```

The official exam guide PDF can be downloaded here:
> https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F8lsy243ftffjjy1cx9lm3o2bw%2Fpublic%2F1773274827%2FClaude+Certified+Architect+%E2%80%93+Foundations+Certification+Exam+Guide.pdf

Without these files the system still works — it falls back to the question bank in `Exam/QUESTIONS.md`.

### 3. Open the project

```bash
claude
```

> If you already have a Claude Code session open, start a fresh one after cloning so that the `/practice` command is picked up from `.claude/commands/`.

---

## Usage

### Start a practice session

```
/practice
```

Claude will greet you with the selected scenario and start asking questions. Reply with the letter of your answer (`A`, `B`, `C`, or `D`). After each answer, say **"next"** (or "continue" / "proceed") to move to the next question.

### Typical session flow

```
You:    /practice
Claude: [reads history, selects scenario, states it]
        Question 1 of 15 ...  (A / B / C / D)

You:    B
Claude: Correct. [explanation + tradeoff + anti-pattern]

You:    next
Claude: Question 2 of 15 ...

... (15 questions total) ...

Claude: [5 custom questions targeting your weak areas]

... (5 more questions) ...

Claude: [error analysis, decision trees, anti-pattern summary]
        [writes Learning/Iter_N/RESULTS.md]
        [shows progress delta vs. previous sessions]
```

### Reviewing your progress

Progress files are saved in `Learning/Iter_N/RESULTS.md` after each session. They are gitignored (personal to you). Each file contains:

- Score breakdown (scenario questions + custom questions)
- Which questions you got wrong
- Domain confidence levels (High / Medium / Low)
- Progress delta vs. previous iterations
- Summaries of all explanations given

---

## Project Structure

```
.
├── .claude/
│   └── commands/
│       └── practice.md        # The /practice slash command
│
├── Exam/                      # Exam content — committed, shared
│   ├── QUESTIONS.md           # 120 questions across 8 scenarios
│   ├── TOPICS.md              # Knowledge domains
│   ├── SCENARIOS.md           # Scenario descriptions
│   ├── RESULTS_TEMPLATE.md    # Template for iteration result files
│   └── LINKS.md               # Curated study links and resources
│
├── Learning/                  # Your progress — gitignored, personal
│   └── Iter_001/
│       └── RESULTS.md
│
├── .personal/                 # Your materials — gitignored, personal
│
├── CLAUDE.md                  # Project context loaded by Claude Code
├── .gitignore
└── README.md
```

---

## Question Bank

`Exam/QUESTIONS.md` contains **120 questions** across 8 scenarios:

| Scenario | Topic | Questions | Source |
|---|---|---|---|
| 1 | Customer Support Resolution Agent | 15 | Official practice exam |
| 2 | Code Generation with Claude Code | 15 | Official practice exam |
| 3 | Claude Code for Continuous Integration | 15 | Official practice exam |
| 4 | Multi-Agent Research System | 15 | Official practice exam + community |
| 5 | Developer Productivity with Claude | 15 | Community (claudecertificationguide.com) |
| 6 | Structured Data Extraction | 15 | Community (claudecertificationguide.com) |
| 7 | Agentic Tool Design | 15 | Community (claudecertificationguide.com) |
| 8 | Conversational AI Patterns | 15 | Community (claudecertificationguide.com) |

Scenarios 1–4 are based on the official Anthropic practice exam. Scenarios 5–8 are based on community resources and exam reports from people who have passed the exam.

---

## Study Resources

| Resource | URL |
|---|---|
| Exam registration | https://anthropic.skilljar.com/claude-certified-architect-foundations-certification |
| Official practice exam | https://anthropic.skilljar.com/anthropic-certification-practice-exam |
| Anthropic Docs | https://docs.anthropic.com |
| Community study guide | https://claudecertificationguide.com |
| MCP specification | https://github.com/modelcontextprotocol |
| Claude Code in Action course | https://anthropic.skilljar.com/claude-code-in-action |
| Building with the Claude API course | https://anthropic.skilljar.com/claude-with-the-anthropic-api |

---

## Contributing

Contributions to the question bank are welcome:

- **New questions** — add to `Exam/QUESTIONS.md` following the existing format (scenario → question → A/B/C/D → answer → explanation)
- **Corrections** — if an answer or explanation is wrong, open a PR with a reference to the official documentation
- **New scenarios** — if you sat the exam and encountered a scenario not covered here, add the scenario description to `Exam/SCENARIOS.md` and questions to `Exam/QUESTIONS.md`

Please do not commit anything from `.personal/` or `Learning/`.

---

## License

MIT
