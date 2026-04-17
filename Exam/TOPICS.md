# CCA-F Exam Knowledge Areas & Topics

Source: Official Exam Guide (v0.1, Feb 10 2025) + claudecertificationguide.com

---

## Exam Structure

- **Format**: Multiple choice, 4 scenarios × 15 questions each = ~60 questions
- **Scenarios**: 4 randomly chosen from 6 defined scenarios
- **Pass score**: 720/1,000 (scaled)
- **Practice exam target**: 900+ before attempting real exam
- **Time**: ~2 hours

---

## Domain 1: Agentic Architecture & Orchestration (27%)

### Task Statement 1.1 — Agentic Loop Design
- `stop_reason` values: `"tool_use"` (continue) vs `"end_turn"` (stop)
- How tool results are appended to conversation history between iterations
- Anti-patterns: parsing natural language signals, arbitrary iteration caps, checking assistant text content as completion indicator
- Model-driven decision-making vs pre-configured decision trees

### Task Statement 1.2 — Multi-Agent Coordinator-Subagent Patterns
- Hub-and-spoke architecture: coordinator manages all communication, error handling, routing
- Subagents have **isolated context** — do NOT automatically inherit coordinator's conversation history
- Coordinator responsibilities: task decomposition, delegation, result aggregation, dynamic subagent selection
- Risk of overly narrow task decomposition (missing coverage)
- Iterative refinement loops: coordinator evaluates gaps, re-delegates, re-invokes synthesis

### Task Statement 1.3 — Subagent Invocation & Context Passing
- `Task` tool is the mechanism for spawning subagents
- `allowedTools` must include `"Task"` for coordinator to spawn subagents
- Context must be **explicitly provided** in subagent prompt — no automatic inheritance
- `AgentDefinition`: descriptions, system prompts, tool restrictions
- `fork_session` for divergent exploration from a shared baseline
- Parallel subagents: emit multiple `Task` tool calls in a **single coordinator response**
- Pass structured data (content + metadata: source URLs, doc names, page numbers) between agents

### Task Statement 1.4 — Multi-step Workflow Enforcement
- Programmatic enforcement (hooks, prerequisite gates) > prompt-based guidance for ordering
- Prompt instructions have non-zero failure rate for deterministic compliance requirements
- Structured handoff protocols for escalation: customer details, root cause, recommended actions
- Blocking downstream tool calls until prerequisites complete (e.g., block `process_refund` until `get_customer` returns verified ID)
- Decompose multi-concern requests → investigate in parallel with shared context → synthesize unified resolution

### Task Statement 1.5 — Agent SDK Hooks
- `PostToolUse` hooks: intercept tool results for transformation before model processes them
- Tool call interception hooks: enforce compliance rules (e.g., block refunds > $500)
- Hooks = **deterministic guarantees**; prompts = **probabilistic compliance**
- Implementing `PostToolUse` to normalize heterogeneous data formats (Unix timestamps, ISO 8601, numeric codes)

### Task Statement 1.6 — Task Decomposition
- Fixed sequential pipelines (prompt chaining) vs dynamic adaptive decomposition
- Prompt chaining: break reviews into sequential steps (per-file analysis → cross-file integration pass)
- Adaptive investigation: generate subtasks based on what is discovered at each step
- Splitting code reviews: per-file local analysis + separate cross-file integration pass (avoids attention dilution)

### Task Statement 1.7 — Session State, Resumption, Forking
- `--resume <session-name>`: continue a specific prior conversation
- `fork_session`: create independent branches from a shared analysis baseline
- Inform agent about file changes when resuming after code modifications
- Starting fresh with structured summary is more reliable than resuming with stale tool results

---

## Domain 2: Tool Design & MCP Integration (18%)

### Task Statement 2.1 — Tool Interface Design
- Tool descriptions = **primary mechanism** LLMs use for tool selection
- Include: input formats, example queries, edge cases, boundary explanations, when to use vs alternatives
- Ambiguous/overlapping descriptions → misrouting
- System prompt keyword-sensitive instructions can create unintended tool associations
- Rename tools to eliminate functional overlap; split generic tools into purpose-specific ones

### Task Statement 2.2 — MCP Structured Error Responses
- `isError` flag for communicating tool failures back to the agent
- Error categories: transient (timeouts), validation (invalid input), business (policy violations), permission
- Structured metadata: `errorCategory`, `isRetryable` boolean, human-readable description
- Distinguishing access failures (needs retry) vs valid empty results (successful query with no matches)
- Local error recovery within subagents for transient failures; propagate only unresolvable errors to coordinator

### Task Statement 2.3 — Tool Distribution & tool_choice
- Too many tools (e.g., 18 vs 4-5) degrades tool selection reliability
- Give agents only tools relevant to their role (principle of least privilege)
- `tool_choice` options:
  - `"auto"`: model decides whether to call a tool
  - `"any"`: model **must** call a tool (but chooses which)
  - `{"type": "tool", "name": "..."}`: forced specific tool
- Use `tool_choice: "any"` to guarantee structured output
- Use forced selection to ensure a specific tool runs first

### Task Statement 2.4 — MCP Server Configuration
- **Project-level** `.mcp.json`: shared team tooling, version-controlled
- **User-level** `~/.claude.json`: personal/experimental servers
- Environment variable expansion: `${GITHUB_TOKEN}` in `.mcp.json` for credentials without committing secrets
- Tools from all configured MCP servers discovered at connection time, available simultaneously
- MCP **resources**: expose content catalogs (issue summaries, doc hierarchies, DB schemas) to reduce exploratory tool calls
- Choose existing community MCP servers over custom for standard integrations (e.g., Jira)
- **MCP tool annotations** (reported on real exam): `readOnlyHint`, `destructiveUpdatesHint` — metadata hints about tool behavior that clients can use for trust/safety decisions; understand how to bypass trusted annotations programmatically

### Task Statement 2.5 — Built-in Tools
- `Grep`: search **file contents** for patterns (function names, error messages, imports)
- `Glob`: find **files by name/extension patterns** (e.g., `**/*.test.tsx`)
- `Read`/`Write`: full file operations
- `Edit`: targeted modifications using unique text matching
- When `Edit` fails (non-unique match) → use `Read` + `Write` as fallback
- Build codebase understanding incrementally: Grep for entry points → Read to follow imports/trace flows

---

## Domain 3: Claude Code Configuration & Workflows (20%)

### Task Statement 3.1 — CLAUDE.md Hierarchy
- **User-level**: `~/.claude/CLAUDE.md` — only for that user, not version-controlled
- **Project-level**: `.claude/CLAUDE.md` or root `CLAUDE.md` — shared via version control
- **Directory-level**: subdirectory `CLAUDE.md` files
- `@import` syntax: reference external files to keep CLAUDE.md modular
- `.claude/rules/` directory: topic-specific rule files (alternative to monolithic CLAUDE.md)
- Use `/memory` command to verify which memory files are loaded

### Task Statement 3.2 — Custom Slash Commands & Skills
- **Project-scoped commands**: `.claude/commands/` — shared via version control
- **User-scoped commands**: `~/.claude/commands/` — personal only
- **Skills**: `.claude/skills/` with `SKILL.md` files
  - `context: fork`: run in isolated sub-agent, prevents context pollution
  - `allowed-tools`: restrict tool access during skill execution
  - `argument-hint`: prompt for required parameters
- Personal skill customization: create in `~/.claude/skills/` with **different name** to avoid affecting teammates
- Skills (on-demand, task-specific) vs CLAUDE.md (always-loaded, universal)

### Task Statement 3.3 — Path-Specific Rules
- `.claude/rules/` files with YAML frontmatter `paths` containing glob patterns
- Rules load **only when editing matching files** → reduces irrelevant context and token usage
- Glob patterns apply to files by type regardless of directory (e.g., `**/*.test.tsx` for all test files)
- Advantage over subdirectory CLAUDE.md: handles conventions spanning multiple directories

### Task Statement 3.4 — Plan Mode vs Direct Execution
- **Plan mode**: complex tasks, large-scale changes, multiple valid approaches, architectural decisions, multi-file modifications
- **Direct execution**: simple, well-scoped changes (single-file bug fix, adding one validation check)
- Plan mode: safe codebase exploration before committing to changes
- `Explore` subagent: isolate verbose discovery output, return summaries to preserve main context
- Combine: plan mode for investigation → direct execution for implementation

### Task Statement 3.5 — Iterative Refinement
- Concrete input/output examples = most effective for consistent transformation requirements
- Test-driven iteration: write test suites first, iterate by sharing test failures
- Interview pattern: have Claude ask questions before implementing (surfaces edge cases)
- All issues in one message (interacting problems) vs sequential (independent problems)

### Task Statement 3.6 — CI/CD Integration
- `-p` / `--print` flag: non-interactive mode for automated pipelines
- `--output-format json` + `--json-schema`: machine-parseable structured output
- CLAUDE.md: provides project context (testing standards, review criteria) to CI-invoked Claude Code
- Session context isolation: independent review instance is more effective than self-review
- Include prior review findings in context when re-running → report only new/still-unaddressed issues
- Include existing test files to avoid duplicate test suggestions

---

## Domain 4: Prompt Engineering & Structured Output (20%)

### Task Statement 4.1 — Explicit Criteria for Precision
- Explicit categorical criteria > vague instructions ("be conservative", "high-confidence only")
- False positive categories undermine trust in accurate categories
- Write specific criteria: what to report (bugs, security) vs skip (minor style, local patterns)
- Temporarily disable high-FP categories to restore trust while improving prompts
- Define explicit severity criteria with concrete code examples per level
- **Reducing filler phrases** (reported on real exam): model starts turns with "You are right!" etc. — address via system prompt prefill instructions or temperature reduction

### Task Statement 4.2 — Few-Shot Prompting
- Most effective technique for consistently formatted, actionable output
- Use 2-4 targeted examples for **ambiguous scenarios** with reasoning for choices
- Examples enable generalization to novel patterns (not just pre-specified cases)
- Effective for reducing hallucination in extraction tasks (varied document structures)
- Show specific desired output format (location, issue, severity, fix) for consistency

### Task Statement 4.3 — Structured Output via tool_use & JSON Schemas
- `tool_use` with JSON schemas = most reliable for guaranteed schema-compliant output
- Eliminates JSON **syntax errors** but NOT **semantic errors** (values in wrong fields, sums don't match)
- `tool_choice: "auto"` → model may return text
- `tool_choice: "any"` → model MUST call a tool (use when multiple extraction schemas exist)
- Forced tool selection → specific tool must run (use before enrichment steps)
- Schema design: required vs optional (nullable) fields — nullable prevents fabrication
- Enum fields with `"other"` + detail string pattern for extensible categories

### Task Statement 4.4 — Validation, Retry & Feedback Loops
- Retry-with-error-feedback: append specific validation errors to retry prompt
- Retries are ineffective when required information is simply absent from source document
- `detected_pattern` field: track which code constructs trigger findings (analyze false positive patterns)
- Self-correction: extract `calculated_total` alongside `stated_total`, flag discrepancies
- Semantic validation errors (values don't sum) vs schema syntax errors (eliminated by tool use)

### Task Statement 4.5 — Batch Processing
- **Message Batches API**: 50% cost savings, up to 24-hour processing, no guaranteed latency SLA
- Appropriate: non-blocking, latency-tolerant workloads (overnight reports, weekly audits, nightly test generation)
- Inappropriate: blocking workflows (pre-merge checks)
- Does NOT support multi-turn tool calling within a single request
- `custom_id` fields: correlate request/response pairs, identify failed documents for resubmission

### Task Statement 4.6 — Multi-Instance & Multi-Pass Review
- Self-review limitation: model retains reasoning context, less likely to question own decisions
- Independent review instances (no prior context) > self-review instructions or extended thinking
- Multi-pass review: per-file local passes + separate cross-file integration pass
- Prevents attention dilution and contradictory findings across many files

---

## Domain 5: Context Management & Reliability (15%)

### Task Statement 5.1 — Context Preservation
- Progressive summarization risk: numerical values, dates, percentages get condensed into vague summaries
- "Lost in the middle" effect: models reliably process info at beginning and end, may omit middle
- Tool results accumulate and consume tokens disproportionately (40+ fields when only 5 relevant)
- Pass **complete conversation history** in subsequent API requests
- Extract transactional facts into persistent "case facts" block (outside summarized history)
- Trim verbose tool outputs before they accumulate; keep only relevant fields
- **Rolling window strategy** (FIFO — first in, first out): oldest messages dropped as new ones arrive; used in chat interfaces to manage context within token limits (reported on real exam — multiple questions)

### Task Statement 5.2 — Escalation & Ambiguity Resolution
- Escalation triggers: customer requests human, policy exceptions/gaps, inability to progress
- Honor explicit human requests **immediately** without first attempting investigation
- Sentiment-based escalation = unreliable proxy for case complexity
- Multiple customer matches → ask for additional identifiers (not heuristic selection)
- Escalate when policy is ambiguous/silent on the customer's specific request
- **External event injection** (reported on real exam): how to surface new information (e.g., webhook delivery notification) mid-conversation without user asking — inject into next turn's context

### Task Statement 5.3 — Error Propagation in Multi-Agent Systems
- Structured error context: failure type, attempted query, partial results, alternative approaches
- Access failures (timeouts → retry decisions) vs valid empty results (no matches — successful)
- Generic "search unavailable" hides valuable context from coordinator
- Anti-patterns: silently suppressing errors (returning empty as success) OR terminating entire workflow on single failure
- Subagents: local recovery for transient failures; propagate only unresolvable errors with context

### Task Statement 5.4 — Large Codebase Context Management
- Context degradation in extended sessions: model references "typical patterns" instead of specific findings
- Scratchpad files: persist key findings across context boundaries
- Subagent delegation: isolate verbose exploration, preserve main agent's high-level coordination
- Structured state persistence for crash recovery: each agent exports state to manifest, coordinator loads on resume
- `/compact` to reduce context usage during extended exploration

### Task Statement 5.5 — Human Review Workflows & Confidence Calibration
- Aggregate accuracy metrics (97% overall) may mask poor performance on specific doc types/fields
- Stratified random sampling for measuring error rates in high-confidence extractions
- Field-level confidence scores calibrated with labeled validation sets
- Route extractions with low confidence or ambiguous sources to human review

### Task Statement 5.6 — Information Provenance & Uncertainty
- Source attribution lost during summarization (findings compressed without claim-source mappings)
- Structured claim-source mappings: source URLs, document names, relevant excerpts
- Conflicting statistics: annotate conflicts with source attribution (don't arbitrarily select one value)
- Temporal data: require publication/collection dates to prevent temporal differences misinterpreted as contradictions

---

## Technologies & Concepts (Full List from Exam Guide Appendix)

| Technology | Key Concepts |
|---|---|
| **Claude Agent SDK** | Agent definitions, agentic loops, `stop_reason`, hooks (`PostToolUse`, interception), `Task` tool, `allowedTools` |
| **MCP** | MCP servers, tools, resources, `isError` flag, `.mcp.json`, environment variable expansion |
| **Claude Code** | CLAUDE.md hierarchy, `.claude/rules/` YAML frontmatter, `.claude/commands/`, `.claude/skills/` (SKILL.md: `context: fork`, `allowed-tools`, `argument-hint`), plan mode, `/memory`, `/compact`, `--resume`, `fork_session`, Explore subagent |
| **Claude Code CLI** | `-p`/`--print`, `--output-format json`, `--json-schema` |
| **Claude API** | `tool_use`, `tool_choice` (auto/any/forced), `stop_reason` (tool_use/end_turn), `max_tokens`, system prompts |
| **Message Batches API** | 50% savings, 24h window, `custom_id`, polling, no multi-turn tool calling |
| **JSON Schema** | Required/optional fields, enum types, nullable fields, `"other"` + detail, strict mode |
| **Pydantic** | Schema validation, semantic validation errors, validation-retry loops |
| **Built-in Tools** | Read, Write, Edit, Bash, Grep, Glob |
| **Few-shot Prompting** | Ambiguous scenario targeting, format demonstration, generalization |
| **Prompt Chaining** | Sequential task decomposition into focused passes |
| **Context Window Management** | Token budgets, progressive summarization, lost-in-the-middle, scratchpad files |
| **Session Management** | `--resume`, `fork_session`, named sessions, isolation |
| **Confidence Scoring** | Field-level, calibration with labeled sets, stratified sampling |

---

## Out-of-Scope Topics (Will NOT Appear)

- Fine-tuning or training custom models
- Claude API authentication, billing, account management
- Detailed framework/language implementation (beyond tool/schema config)
- Deploying/hosting MCP servers (infrastructure, networking, containers)
- Claude's internal architecture, training process, model weights
- Constitutional AI, RLHF, safety training methodologies
- Embedding models or vector database details
- Computer use (browser automation, desktop interaction)
- Vision/image analysis
- Streaming API or server-sent events
- Rate limiting, quotas, API pricing calculations
- OAuth, API key rotation, authentication protocols
- Specific cloud provider configurations (AWS, GCP, Azure)
- Performance benchmarking or model comparison metrics
- Prompt caching implementation details
- Token counting algorithms or tokenization specifics
