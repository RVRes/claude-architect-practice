# CCA-F Exam Scenarios

Source: Official Exam Guide (v0.1, Feb 10 2025)

> The exam presents **4 scenarios randomly chosen from the 6 below**. Each scenario frames ~15 questions.
> Every 15 questions belong to one scenario — read the scenario carefully as it provides additional context for ALL questions in that block.

---

## Scenario 1: Customer Support Resolution Agent

**Description:**
You are building a customer support resolution agent using the Claude Agent SDK. The agent handles high-ambiguity requests like returns, billing disputes, and account issues. It has access to your backend systems through custom Model Context Protocol (MCP) tools:
- `get_customer`
- `lookup_order`
- `process_refund`
- `escalate_to_human`

Your target is **80%+ first-contact resolution** while knowing when to escalate.

**Primary Domains:**
- Agentic Architecture & Orchestration
- Tool Design & MCP Integration
- Context Management & Reliability

**Key Themes:**
- Agentic loop control (`stop_reason`)
- Tool selection reliability (tool descriptions, keyword-sensitive system prompts)
- Multi-concern request decomposition and parallel investigation
- Progressive summarization and persistent "case facts"
- Escalation calibration: explicit criteria with few-shot examples
- Programmatic prerequisites vs prompt-based enforcement
- PostToolUse hooks for data normalization
- Handling multiple customer matches (ask for additional identifiers)
- Policy gaps → escalate to human

---

## Scenario 2: Code Generation with Claude Code

**Description:**
You are using Claude Code to accelerate software development. Your team uses it for code generation, refactoring, debugging, and documentation. You need to integrate it into your development workflow with:
- Custom slash commands
- CLAUDE.md configurations
- Understanding when to use plan mode vs direct execution

**Primary Domains:**
- Claude Code Configuration & Workflows
- Context Management & Reliability

**Key Themes:**
- `context: fork` in SKILL.md to isolate verbose skill output
- Personal skill customization in `~/.claude/skills/` with different name
- CLAUDE.md hierarchy: project vs user scope
- `.claude/rules/` with YAML frontmatter glob patterns for path-specific conventions
- Plan mode: complex/architectural tasks (microservices restructuring, library migrations)
- Direct execution: well-scoped single-file tasks
- `Explore` subagent for verbose discovery phases
- Skills (on-demand) vs CLAUDE.md (always-loaded)
- `argument-hint`, `allowed-tools`, `context: fork` in skill frontmatter
- `.claude/commands/` (project-scoped, version-controlled) vs `~/.claude/commands/` (personal)
- Concrete input/output examples to fix transformation inconsistencies
- GitHub MCP server with `${GITHUB_TOKEN}` environment variable expansion

---

## Scenario 3: Multi-Agent Research System

**Description:**
You are building a multi-agent research system using the Claude Agent SDK. A coordinator agent delegates to specialized subagents:
- One searches the web
- One analyzes documents
- One synthesizes findings
- One generates reports

The system researches topics and produces comprehensive, cited reports.

**Primary Domains:**
- Agentic Architecture & Orchestration
- Tool Design & MCP Integration
- Context Management & Reliability

**Key Themes:**
- Hub-and-spoke: coordinator routes ALL inter-subagent communication
- Narrow task decomposition risk (coordinator assigning too few subtopics → missing coverage)
- Partitioning research scope across subagents to minimize duplication
- Tool distribution: principle of least privilege (synthesis agent with scoped `verify_fact` tool)
- Replacing generic tools with constrained alternatives (`fetch_url` → `load_document`)
- Structured error propagation: failure type + attempted query + partial results + alternatives
- Access failures vs valid empty results
- Coverage annotations in synthesis output (well-supported vs gaps due to unavailable sources)
- Information provenance: claim-source mappings preserved through synthesis
- Conflicting statistics: annotate both with source attribution (don't pick one)
- Temporal data: publication dates required in structured outputs

---

## Scenario 4: Developer Productivity with Claude

**Description:**
You are building developer productivity tools using the Claude Agent SDK. The agent helps engineers:
- Explore unfamiliar codebases
- Understand legacy systems
- Generate boilerplate code
- Automate repetitive tasks

It uses the built-in tools (Read, Write, Bash, Grep, Glob) and integrates with MCP servers.

**Primary Domains:**
- Tool Design & MCP Integration
- Claude Code Configuration & Workflows
- Agentic Architecture & Orchestration

**Key Themes (from exam taker journey):**
- Codebase exploration approaches (many questions)
- How to incrementally build understanding: Grep for entry points → Read to follow imports
- Tool selection: Grep vs Glob vs Read vs Edit
- When to spawn subagents vs direct exploration
- Session management: `--resume`, `fork_session` for parallel explorations
- Scratchpad files for persisting findings across context boundaries
- Context degradation in extended sessions

---

## Scenario 5: Claude Code for Continuous Integration

**Description:**
You are integrating Claude Code into your Continuous Integration/Continuous Deployment (CI/CD) pipeline. The system:
- Runs automated code reviews
- Generates test cases
- Provides feedback on pull requests

You need to design prompts that provide **actionable feedback** and **minimize false positives**.

**Primary Domains:**
- Claude Code Configuration & Workflows
- Prompt Engineering & Structured Output

**Key Themes:**
- `-p` / `--print` flag for non-interactive CI mode
- `--output-format json` + `--json-schema` for structured PR comments
- CLAUDE.md for providing project context to CI-invoked Claude Code
- Session context isolation: independent review instance > self-review
- Include prior review findings to avoid duplicate comments on re-runs
- Include existing test files to avoid duplicate test suggestions
- Message Batches API: 50% savings, 24h window → appropriate for overnight/weekly analysis, NOT for blocking pre-merge checks
- Multi-pass review: per-file local + cross-file integration passes
- Explicit severity criteria with concrete code examples for consistency
- Few-shot examples for actionable feedback format (location, issue, severity, fix)
- False positive management: temporarily disable high-FP categories, define explicit criteria

---

## Scenario 6: Structured Data Extraction

**Description:**
You are building a structured data extraction system using Claude. The system:
- Extracts information from unstructured documents
- Validates output using JSON schemas
- Maintains high accuracy
- Handles edge cases gracefully
- Integrates with downstream systems

**Primary Domains:**
- Prompt Engineering & Structured Output
- Context Management & Reliability

**Key Themes:**
- `tool_use` with JSON schemas: eliminates syntax errors, not semantic errors
- `tool_choice` options: auto / any / forced
- Nullable fields: prevent model from fabricating values for absent information
- Enum with `"other"` + detail string pattern
- Retry-with-error-feedback: append specific validation errors to retry prompt
- Retries ineffective when info simply absent from document
- Few-shot examples for varied document structures (inline citations vs bibliographies)
- `detected_pattern` field to track false positive patterns
- Batch processing with Message Batches API and `custom_id`
- Stratified random sampling for ongoing accuracy measurement
- Human review routing based on field-level confidence scores
- Aggregate accuracy metrics may mask poor performance on specific doc types/fields

---

## Real Exam Scenarios Reported by Passed Test Takers

From `Path and guides/journeys_and_materials.md` (exam taken 29.03.2025, passed with 823):

1. **Developer productivity with Claude** — many questions about codebase exploration approaches
2. **Agentic Tool Design** — many questions about error handling in tools/subagents
3. **Conversational AI patterns** — mostly about context management
4. **Customer Support Resolution Agent** — preserving conversation history, escalation scenarios, handoff strategies (textbook questions covered on mock exam)

**Tricky Questions Reported (answers not recalled):**
- MCP server annotations: 3 external MCP servers annotated with `readOnlyHint: true` and `destructiveUpdatesHint: true`. How to automatically bypass trusted annotations?
- Webhook event injection: agent mid-conversation with user tracking an order; webhook signals order delivered — how to surface new info in next turn without user asking?
- Reducing filler phrases: model starts turns with "You are right!" etc. — how to eliminate these? (test taker guessed reducing temperature)

**Concepts the Test Taker Found New/Unexpected:**
- **Rolling window strategy** for context management (FIFO — first in, first out) — multiple questions on this
- **MCP tool annotations** (`readOnlyHint`, `destructiveUpdatesHint`) — metadata hints about tool behavior

---

## Important Exam Tips

- Every 15 questions belong to one scenario — read the scenario carefully as it provides **additional context**
- Example: if scenario goal is 80% first-contact resolution → prefer answers that increase success rate
- Scenarios are randomly selected — you cannot predict which 4 you'll get
- Some questions may be poorly phrased with ambiguous answers (exam uses weighted scoring like AWS)
