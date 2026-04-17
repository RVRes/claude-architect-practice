# CCA-F Exam Questions

Sources: Official Practice Exam (AntropicPracticeExam.md) + Exam Guide Sample Questions (PDF)

Structure: Scenario → Question → Options A/B/C/D → Correct Answer → Explanation

> **Note on scenario numbering:** Scenarios 1-4 follow the official practice exam ordering (which differs from the exam guide ordering for S3-S5). Scenarios 5-8 are from community sources. See PREP_SCENARIOS.md for the official exam guide ordering. Cross-reference by scenario **name**, not number.

---

## SCENARIO 1: Customer Support Resolution Agent

You are building a customer support resolution agent using the Claude Agent SDK. The agent handles high-ambiguity requests like
returns, billing disputes, and account issues. It has access to your backend systems through custom MCP tools (get_customer,
lookup_order, process_refund, escalate_to_human). Your target is 80%+ first-contact resolution while knowing when to escalate.

---

### Q1. Agentic Loop Control

You're implementing the agentic loop. After each API call to Claude, what determines whether to continue (execute tools) or stop
(present final response)?

- A: Set a maximum iteration count (e.g., 10 calls) and stop when reached
- B: Check whether the response includes any assistant text content
- C: Parse Claude's response for phrases like "I've completed" or "Is there anything else?"
- D: Check the stop_reason field — continue when "tool_use", stop when "end_turn"

**Answer: D**
The `stop_reason` field is Claude's explicit, structured signal for loop control: `"tool_use"` means execute tools and continue;
`"end_turn"` means the loop should terminate.

---

### Q2. Keyword-Triggered Tool Selection

Production logs show: when customers say "account" the agent calls get_customer 78% of the time; without "account" it calls
lookup_order 93%. Tool descriptions are well-written and unambiguous. Most likely root cause?

- A: The model needs fine-tuning on multi-concept messages
- B: The system prompt contains keyword-sensitive instructions that steer behavior based on "account"
- C: The tool descriptions need negative examples specifying when NOT to use each tool
- D: The model's base training creates associations between "account" and customer-related operations

**Answer: B**
The systematic keyword-triggered pattern (78% vs 93%) strongly suggests explicit routing logic in the system prompt that reacts to
the word "account." Since descriptions are already well-written, the discrepancy points to prompt-level instructions creating
unintended behavioral steering.

---

### Q3. Tool Selection Debugging

The agent frequently calls get_customer when lookup_order would be more appropriate. What should you examine first?

- A: Review tool descriptions to ensure they clearly distinguish each tool's purpose
- B: Add few-shot examples covering every possible order-related query pattern
- C: Implement a pre-processing classifier that routes directly to lookup_order
- D: Reduce the number of tools available to simplify selection

**Answer: A**
Tool descriptions are the primary input the model uses for tool selection. When an agent consistently selects the wrong tool, the
first diagnostic step is examining whether descriptions clearly distinguish each tool's purpose.

---

### Q4. Self-Critique for Inconsistent Responses

Complex case resolutions have 15% lower satisfaction than simple ones, even when technically correct. Root cause: agent
inconsistently explains reasoning — omitting policy details, timeline info, or next steps (varies by case). Most effective fix
without human review overhead?

- A: Add a self-critique step where the agent evaluates its draft response for completeness
- B: Implement few-shot examples for five common complex case types
- C: Increase model tier from Haiku to Sonnet for complex cases
- D: Add a confirmation step asking "Does this fully address your concern?"

**Answer: A**
A self-critique step (evaluator-optimizer pattern) addresses the inconsistent explanation completeness by having the agent
evaluate its draft against specific criteria before presenting. This catches case-specific gaps that vary across complex scenarios
without requiring human review.

---

### Q5. Progressive Summarization Losing Precise Values

Agent uses progressive summarization (summarizes at 70% capacity). Customers reference specific amounts stated 20+ turns ago ("the
15% discount I mentioned") but agent responds with incorrect values — they were condensed to "discussed promotional pricing."
Most effective fix?

- A: Extract transactional facts (amounts, dates, order numbers) into a persistent "case facts" block outside summarized history
- B: Increase the summarization threshold from 70% to 85%
- C: Revise the summarization prompt to explicitly preserve all numerical values verbatim
- D: Store full conversation history externally with retrieval

**Answer: A**
Extracting transactional facts into a persistent "case facts" block addresses the root cause: summarization is inherently lossy
for precise details. This preserves critical information in every prompt regardless of how many turns are summarized.

---

### Q6. Complex Multi-Concern Request Handling

Simple requests (3-4 tool calls, 91% resolution). Complex multi-concern requests ("charged twice, discount didn't apply, want to
cancel") average 12+ tool calls, 54% resolution — sequential investigation, redundant data fetching. Most effective change?

- A: Add few-shot examples for multi-part billing scenarios
- B: Consolidate get_customer, lookup_order, billing lookups into a single investigate_issue tool
- C: Decompose into distinct concerns, investigate each in parallel with shared context, synthesize resolution
- D: Add verification gates requiring checkpoint after each concern

**Answer: C**
Decomposing and investigating in parallel with shared context eliminates redundant data fetching by reusing context and reduces
tool calls by parallelizing investigations before synthesizing a unified resolution.

---

### Q7. Multiple Customer Matches Disambiguation

get_customer returns all matches on name search. Claude picks the customer with the most recent order, but 15% of multi-match
cases proceed with wrong account. How to address?

- A: Modify get_customer to return only the single most likely match
- B: Instruct Claude to ask for an additional identifier (email, phone, order number) when multiple matches returned
- C: Implement confidence scoring — proceed above 85%, prompt for clarification below
- D: Add few-shot examples showing Claude how to use conversational context to infer correct customer

**Answer: B**
Asking for an additional identifier is the most reliable disambiguation — the user has definitive knowledge of their own identity.
One extra conversational turn eliminates the 15% error rate.

---

### Q8. Escalation Calibration

Agent achieves 55% first-contact resolution (target 80%). Escalates straightforward damage replacements; attempts to handle
complex policy exceptions. Most effective way to improve escalation calibration?

- A: Have agent self-report confidence score (1-10) and route to humans below threshold
- B: Implement sentiment analysis and escalate above frustration threshold
- C: Add explicit escalation criteria with few-shot examples demonstrating when to escalate vs resolve
- D: Deploy a separate classifier trained on historical tickets

**Answer: C**
Explicit escalation criteria with few-shot examples directly addresses the root cause — unclear decision boundaries. Self-reported
confidence (A) is poorly calibrated; sentiment (B) doesn't correlate with complexity; classifier (D) is over-engineered.

---

### Q9. Tool Description Quality (Identical to Exam Guide Q2)

Logs show agent calls get_customer when users ask about orders (e.g., "check my order #12345"). Both tools have minimal
descriptions ("Retrieves customer information" / "Retrieves order details") and accept similar identifiers. Most effective first
step?

- A: Add 5-8 few-shot examples showing order queries routing to lookup_order
- B: Expand each tool's description to include input formats, example queries, edge cases, and boundaries
- C: Implement a routing layer that pre-selects tools based on keyword detection
- D: Consolidate both tools into a single lookup_entity tool

**Answer: B**
Tool descriptions are the primary mechanism for tool selection. Minimal descriptions leave LLMs unable to differentiate similar
tools. B directly addresses root cause with low effort, high leverage.

---

### Q10. Data Format Normalization via Hooks

Agent misinterprets data: Unix timestamps (get_customer), ISO 8601 dates (lookup_order), numeric status codes (1=pending,
2=shipped). Some tools are third-party MCPs you cannot modify. Most maintainable normalization approach?

- A: Modify tools you control; create wrapper tools for third-party
- B: Use a PostToolUse hook to intercept results and apply formatting transformations before agent processing
- C: Create a normalize_data tool the agent calls after each data retrieval
- D: Add detailed format documentation to system prompt

**Answer: B**
PostToolUse hook provides a centralized, deterministic point to normalize all tool outputs — including third-party MCPs — before
the agent processes them. Applied via code rather than relying on LLM interpretation.

---

### Q11. Reducing API Round-Trips

Agent averages 4+ API round-trips. Claude frequently requests get_customer and lookup_order in separate sequential turns even when
both are needed upfront. Most effective fix?

- A: Create composite tools like get_customer_with_orders bundling common lookups
- B: Prompt Claude to batch tool requests per turn; return all tool results together before next API call
- C: Implement speculative execution that automatically calls likely-needed tools alongside requested ones
- D: Increase max_tokens so Claude can plan ahead and batch requests naturally

**Answer: B**
Prompting Claude to batch related tool requests in a single turn leverages Claude's native ability to request multiple tools
simultaneously. Directly addresses sequential calling with minimal architectural changes.

---

### Q12. Programmatic Prerequisite Enforcement

Production data: in 12% of cases, agent skips get_customer and calls lookup_order using only customer's name → misidentified
accounts and incorrect refunds. Most effective fix?

- A: Add few-shot examples showing agent always calling get_customer first
- B: Add a programmatic prerequisite that blocks lookup_order and process_refund until get_customer returns a verified customer ID
- C: Implement a routing classifier enabling only appropriate tools per request type
- D: Enhance system prompt stating customer verification is mandatory

**Answer: B**
Programmatic prerequisite provides a deterministic guarantee — removes the possibility of the agent skipping verification
regardless of LLM behavior. Prompt-based guidance (A, D) is probabilistic and already failing at 12%.

---

### Q13. Few-Shot Examples for Ambiguous Tool Selection

Agent sometimes selects get_customer when lookup_order is more appropriate, particularly for ambiguous requests like "I need help
with my recent purchase." Which few-shot approach is most effective?

- A: Add 10-15 examples of clear, unambiguous requests demonstrating correct selection for each tool
- B: Add explicit "use when" / "do not use when" guidelines for ambiguous cases
- C: Add examples grouped by tool — all get_customer scenarios together, then all lookup_order
- D: Add 4-6 examples targeting ambiguous scenarios, each showing reasoning for why one tool was chosen over plausible
alternatives

**Answer: D**
Targeting few-shot examples at specific ambiguous scenarios with explicit reasoning teaches the model the comparative
decision-making process for edge cases. Worked examples with reasoning > declarative rules for nuanced selection.

---

### Q14. Multi-Concern Parameter Mixing

Single-concern requests: 94% accuracy. Multi-concern requests ("refund order #1234 AND update shipping address for order #5678"):
58% accuracy — agent addresses only one concern or mixes up parameters. Most effective fix?

- A: Consolidate related tools into fewer, more general-purpose tools
- B: Add few-shot examples demonstrating correct reasoning and tool sequence for multi-concern requests
- C: Implement a preprocessing layer that decomposes multi-concern messages into individual requests, processes each
independently, combines results
- D: Implement response validation that detects incomplete responses and re-prompts

**Answer: B**
The agent already handles individual concerns at 94% — it just needs pattern guidance for multiple concerns in one message.
Few-shot examples are a low-cost, direct fix for the root cause.

---

### Q15. Escalation Trigger: Policy Gap

After calling get_customer and lookup_order, all available data is retrieved but the agent faces uncertainty. Which situation is
the most appropriate trigger for escalate_to_human?

- A: Customer wants to cancel order shipped yesterday — agent should escalate because they might change mind
- B: Customer requests price match against a competitor. Policy allows adjustments for own-site price drops within 14 days but is
silent on competitor pricing
- C: Customer claims non-delivery but tracking shows delivered and signed for — escalate to avoid contradicting them
- D: Customer's message mentions billing question AND product return — escalate for human to coordinate both

**Answer: B**
Genuine policy gap: company guidelines cover own-site price drops but are silent on competitor price matching. Agent cannot
fabricate policy and must escalate for human judgment.

---

## SCENARIO 2: Code Generation with Claude Code

You are using Claude Code to accelerate software development. Your team uses it for code generation, refactoring, debugging, and documentation. You need to integrate it into your development workflow with custom slash commands, CLAUDE.md configurations, and understand when to use plan mode vs direct execution.

---

### Q1. context:fork for Verbose Skill Output

Your team's `/analyze-codebase` skill performs comprehensive analysis (dependency scanning, test coverage, code quality). After running it, Claude becomes less responsive and loses track of the original task. Most effective fix?

- A: Add instructions to compress all outputs into a brief summary
- B: Add `model: haiku` to frontmatter to use a faster model
- C: Split the skill into three smaller skills
- D: Add `context: fork` to the skill's frontmatter to run in an isolated sub-agent context

**Answer: D**
`context: fork` runs the skill in an isolated sub-agent context, preventing verbose output from polluting the main conversation window and causing Claude to lose track of the original task.

---

### Q2. Personal Skill Customization

You have a `/commit` skill in `.claude/skills/commit/SKILL.md`. One developer wants to customize it (different format, additional checks) without affecting teammates. What to recommend?

- A: Add username-based conditional logic to the project skill's frontmatter
- B: Set `override: true` in the personal skill's frontmatter
- C: Create a personal version at `~/.claude/skills/commit/SKILL.md` with the same name
- D: Create a personal version in `~/.claude/skills/` with a different name like `/my-commit`

**Answer: D**
Project skills take precedence over personal skills with the same name. The developer must use a different skill name (like `/my-commit`) in `~/.claude/skills/` to ensure their custom version is accessible alongside the team's project skill.

---

### Q3. Isolating Exploratory Context

Your `/explore-alternatives` skill for brainstorming causes Claude's subsequent responses to be influenced by the exploration — referencing abandoned approaches. Most effective configuration?

- A: Add `context: fork` to the skill's frontmatter
- B: Create the skill in `~/.claude/skills/` instead of `.claude/skills/`
- C: Split into two skills — `/explore-start` and `/explore-end`
- D: Use the `!` prefix to execute the exploration logic as a bash subprocess

**Answer: A**
`context: fork` runs the skill in an isolated sub-agent context so the exploration discussion does not pollute the main conversation history.

---

### Q4. CLAUDE.md Restructuring: Always-Loaded vs On-Demand

Your CLAUDE.md has grown to 400+ lines mixing coding standards, testing conventions, PR review checklist, deployment workflow, and migration procedures. You want coding standards/testing always applied, but PR review/deployment/migration only when performing those tasks. Most effective approach?

- A: Keep universal standards in CLAUDE.md and create Skills for task-specific workflows (PR reviews, deployments, migrations) with trigger keywords
- B: Split into files in `.claude/rules/` with path-specific glob patterns so each rule loads only for matching file types
- C: Keep all content in CLAUDE.md but use `@import` syntax to organize into separately maintained files
- D: Move all guidance into separate Skills files, keeping only a brief project description in CLAUDE.md

**Answer: A**
CLAUDE.md content is loaded for every conversation (ensuring coding standards always apply), while Skills are invoked on-demand for task-specific workflows like PR reviews, deployments, and migrations.

---

### Q5. Plan Mode for Architectural Restructuring

You've been assigned to restructure a monolithic application into microservices — changes across dozens of files, decisions about service boundaries. Which approach?

- A: Begin in direct execution mode and only switch to plan mode if unexpected complexity arises
- B: Enter plan mode to explore the codebase, understand dependencies, and design an approach before making changes
- C: Use direct execution with comprehensive upfront instructions detailing how each service should be structured
- D: Start with direct execution and make changes incrementally, letting implementation reveal natural service boundaries

**Answer: B**
Plan mode is designed for complex tasks involving large-scale changes, multiple valid approaches, and architectural decisions. It enables safe codebase exploration before committing to potentially costly changes.

---

### Q6. Skill Configuration: argument-hint + context:fork + allowed-tools

Your `/migration` skill (accepts `$ARGUMENTS`) has three production issues: (1) developers invoke without arguments → poorly-named files, (2) incorporates schema details from unrelated earlier conversations, (3) developer accidentally triggered destructive test cleanup via broad tool access. Which configuration addresses all three?

- A: Use positional parameters `$1`/`$2`, include explicit schema file references via `@` syntax, add description warning about destructive operations
- B: Split into `/migration-create` and `/migration-apply`, add instructions to request name if not provided, use different `allowed-tools` scopes
- C: Include validation instructions in SKILL.md, add prompts to ignore prior context, list forbidden operations
- D: Add `argument-hint` frontmatter to prompt for required parameters, use `context: fork` to isolate execution, restrict `allowed-tools` to file write operations

**Answer: D**
`argument-hint` addresses missing arguments; `context: fork` isolates execution from conversation history (preventing context bleeding); `allowed-tools` restricts to file write operations (preventing destructive actions).

---

### Q7. Concrete Input/Output Examples for Transformation

You've asked Claude to implement a function transforming API responses to a normalized format. After two iterations, the output still doesn't match — some fields nested differently, timestamps wrong. You've been describing requirements in prose. Most effective next step?

- A: Ask Claude to explain its current interpretation so you can identify where understanding diverges
- B: Rewrite requirements with greater technical precision, specifying exact field mappings and timestamp format strings
- C: Write a JSON schema defining the expected output structure and validate after each iteration
- D: Provide 2-3 concrete input-output examples showing the expected transformation for representative API responses

**Answer: D**
Concrete input-output examples eliminate the ambiguity inherent in prose descriptions by showing Claude exactly what the expected transformation looks like — unambiguous targets for field nesting and timestamp formatting.

---

### Q8. Plan Mode for Ambiguous Integration Approaches

You need to add Slack as a new notification channel. Options: incoming webhooks (simple, one-way), bot tokens (delivery confirmation), or Slack Apps (bidirectional, requires workspace approval). Your ticket says "add Slack support" without specifying. How to approach?

- A: Start direct execution to scaffold the Slack channel class, deferring integration method decision
- B: Start direct execution using incoming webhooks to match the existing one-way pattern
- C: Enter plan mode to explore the integration options and their architectural implications, then present a recommendation
- D: Start direct execution using bot token approach to enable delivery confirmation

**Answer: C**
Slack integration involves multiple valid approaches with significantly different architectural implications, and requirements are ambiguous. Plan mode allows informed recommendation and team alignment before committing to an implementation path.

---

### Q9. Skills for On-Demand Context

You've found that including 2-3 full exemplar endpoint implementations significantly improves consistency when generating new API endpoints — but only for creating endpoints, not for bug fixes or code reviews. Most efficient configuration?

- A: Configure path-specific rules in `.claude/rules/api/` that include the exemplar code and activate when working in the API directory
- B: Reference the exemplar endpoints manually in each generation request
- C: Create a skill that references the exemplar endpoints and includes pattern-following instructions, invoked on-demand via slash command
- D: Add the exemplar endpoint code to the project CLAUDE.md file

**Answer: C**
A skill with the exemplar endpoints allows on-demand invocation, ensuring the context loads only when generating new endpoints and not during unrelated tasks like bug fixes.

---

### Q10. Project-Scoped Slash Commands

You want to create a custom `/review` slash command for your team's code review checklist. It should be available to every developer when they clone or pull the repository. Where to create it?

- A: In the `.claude/commands/` directory in the project repository
- B: In `~/.claude/commands/` in each developer's home directory
- C: In the CLAUDE.md file at the project root
- D: In a `.claude/config.json` file with a commands array

**Answer: A**
`.claude/commands/` within the repository are version-controlled and automatically available to every developer who clones or pulls. This is the designated location for project-scoped custom commands.

---

### Q11. .claude/rules/ for Modular Organization

Your CLAUDE.md has grown to 500+ lines mixing TypeScript conventions, testing guidelines, API patterns, and deployment procedures. Developers find it difficult to navigate. What approach does Claude Code support for organizing into focused, topic-specific modules?

- A: Create multiple CLAUDE.md files at different directory levels, each overriding the parent's instructions
- B: Split into README.md files in relevant subdirectories, which Claude automatically loads
- C: Create separate markdown files in `.claude/rules/`, each covering one topic (e.g., `testing.md`, `api-conventions.md`)
- D: Define a `.claude/config.yaml` file that maps file patterns to specific CLAUDE.md sections

**Answer: C**
Claude Code supports a `.claude/rules/` directory where you can create separate markdown files for topic-specific guidelines, allowing teams to organize large instruction sets into focused, maintainable modules.

---

### Q12. CLAUDE.md Configuration Hierarchy Issue

Three developers correctly follow your "always include comprehensive error handling" guideline; a new developer who just joined doesn't. All four are working in the same repo with the latest code. Most likely cause and fix?

- A: Claude Code builds per-user preference models over time; the new developer needs to repeatedly specify the requirement
- B: The new developer's `~/.claude/CLAUDE.md` contains conflicting instructions that override project settings
- C: Claude Code caches CLAUDE.md contents after first read; original developers have cached versions
- D: The guideline exists in original developers' `~/.claude/CLAUDE.md` (user-level) instead of the project's `.claude/CLAUDE.md`; move it to the project-level file

**Answer: D**
If the error handling guideline was added to each original developer's user-level `~/.claude/CLAUDE.md` rather than the project's `.claude/CLAUDE.md`, new team members would not receive it. Moving it to project-level ensures all current and future members automatically receive it.

---

### Q13. Path-Specific Rules for Cross-Cutting Conventions

Your codebase has distinct coding conventions: React components (functional + hooks), API handlers (async/await + error handling), database models (repository pattern). Test files are spread throughout alongside code they test. You want all tests to follow the same conventions regardless of location. Most maintainable approach?

- A: Create skills in `.claude/skills/` for each code type with relevant conventions in their SKILL.md files
- B: Place a separate CLAUDE.md file in each subdirectory containing that area's conventions
- C: Consolidate all conventions in the root CLAUDE.md under headers for each area, relying on Claude to infer which section applies
- D: Create rule files in `.claude/rules/` with YAML frontmatter specifying glob patterns to conditionally apply conventions based on file paths

**Answer: D**
`.claude/rules/` with glob patterns (e.g., `**/*.test.tsx`) allows conventions to be automatically and deterministically applied based on file paths regardless of directory location — essential for test files spread throughout the codebase.

---

### Q14. GitHub MCP Server with Per-Developer Tokens

Your team wants to add a GitHub MCP server. Each of six developers has their own GitHub personal access token. You want consistent tooling without committing credentials to version control. Most effective approach?

- A: Add the server to a project-scoped `.mcp.json` with environment variable expansion (`${GITHUB_TOKEN}`) for authentication, and document the required variable in the README
- B: Create an MCP server wrapper that reads tokens from a `.env` file and proxies requests
- C: Configure the server in project scope with a placeholder token value, instruct developers to override in local scope
- D: Have each developer configure the server in user scope with `claude mcp add --scope user`

**Answer: A**
Project-scoped `.mcp.json` with `${GITHUB_TOKEN}` expansion provides a single, version-controlled source of truth while allowing each developer to supply their own credentials through environment variables. No secrets committed.

---

### Q15. Explore Subagent for Multi-Phase Tasks

You're adding error handling wrappers to external API calls across 120 files. Phase 1 (discovery) generates verbose output listing hundreds of call sites. Your context window is filling rapidly before discovery is finished. Most effective approach to maintain implementation consistency?

- A: Use the Explore subagent for Phase 1 to isolate verbose output and return a summary, then continue Phases 2-3 in the main conversation
- B: Define your error handling pattern in CLAUDE.md, then process files in batches across multiple sessions using a shared memory file
- C: Continue all phases in the main conversation, using `/compact` periodically
- D: Switch to headless mode with `--continue`, passing explicit context summaries between batch invocations

**Answer: A**
The Explore subagent isolates verbose discovery output in a separate context, returning only a concise summary to the main conversation. This preserves the main context window for the collaborative design and consistent implementation phases.

---

## SCENARIO 3: Claude Code for Continuous Integration

You are integrating Claude Code into your CI/CD pipeline. The system runs automated code reviews, generates test cases, and provides feedback on pull requests. You need to design prompts that provide actionable feedback and minimize false positives.

---

### Q1. Message Batches API: Which Workflows Are Appropriate

Your manager proposes switching both workflows to Message Batches API for 50% cost savings: (1) a blocking pre-merge check that must complete before developers can merge, (2) a technical debt report generated overnight. How to evaluate?

- A: Keep real-time calls for both to avoid batch result ordering issues
- B: Use batch processing for the technical debt reports only; keep real-time calls for pre-merge checks
- C: Switch both to batch processing with status polling
- D: Switch both to batch processing with a timeout fallback to real-time if batches take too long

**Answer: B**
Message Batches API's up to 24-hour processing with no guaranteed latency SLA makes it unsuitable for blocking pre-merge checks but ideal for overnight technical debt reports.

---

### Q2. Independent Review Instance vs Self-Review

Your team notices subtle issues (performance optimizations that break edge cases, cleanups that change behavior) only surface when a different team member reviews. Claude's reasoning during generation shows it considered these cases but concluded its approach was correct. Root cause fix?

- A: Enable extended thinking mode for the generation pass
- B: Add explicit self-review instructions asking Claude to critique its own suggestions before finalizing
- C: Have a second, independent Claude Code instance review the changes without seeing the generator's reasoning
- D: Include comprehensive test files and documentation in the prompt context so Claude better understands expected behavior

**Answer: C**
A second independent Claude Code instance without the generator's reasoning directly eliminates confirmation bias, mirroring the benefit of human peer review.

---

### Q3. Batch Processing: Deep Analysis vs Pre-Merge

Your CI pipeline has: (1) a pre-merge-commit hook blocking PR merging until complete, (2) "deep analysis" running overnight. Which mode should use batch processing?

- A: Neither mode
- B: Deep analysis only
- C: Both modes
- D: Pre-merge-commit hook only

**Answer: B**
Deep analysis already runs overnight, tolerates latency, and uses a polling model — perfectly matching the Message Batches API's asynchronous design.

---

### Q4. Structured Output for Inline PR Comments

Claude Code produces narrative paragraphs for code review findings. Your team wants to automatically post each finding as a separate inline PR comment with file path, line number, severity, and suggested fix. Most effective approach?

- A: Add a "Review Output Format" section to CLAUDE.md with examples showing structured findings
- B: Keep narrative format but add a summarization step using Claude to generate a structured JSON summary
- C: Use CLI flags `--output-format json` and `--json-schema` to enforce structured findings, then parse output to post inline comments via GitHub API
- D: Include explicit formatting instructions requiring each finding to follow a parseable template like `[FILE:path][LINE:n][SEVERITY:level]`

**Answer: C**
`--output-format json` with `--json-schema` enforces structured output at the CLI level, guaranteeing well-formed JSON with required fields that can be reliably parsed and posted as inline PR comments.

---

### Q5. Explicit Criteria Over Vague Instructions

Your automated review analyzes comments and docstrings. The prompt says "check that comments are accurate and up-to-date." Findings frequently flag acceptable patterns (TODO markers, straightforward descriptions) while missing comments that describe behavior the code no longer implements. Root cause fix?

- A: Add few-shot examples of misleading comments to help the model recognize similar patterns
- B: Include git blame data so Claude can identify comments that predate recent code modifications
- C: Specify explicit criteria: flag comments only when their claimed behavior contradicts actual code behavior
- D: Filter out TODO, FIXME, and descriptive comment patterns before analysis

**Answer: C**
Explicit criteria — flag comments only when claimed behavior contradicts actual code behavior — directly addresses the root cause by replacing the vague instruction with a precise definition of what constitutes a problem.

---

### Q6. Non-Interactive CI Mode

Your pipeline script runs `claude "Analyze this pull request for security issues"` but the job hangs indefinitely. Logs indicate Claude Code is waiting for interactive input. Correct approach?

- A: Redirect stdin from `/dev/null`: `claude "Analyze this pull request..." < /dev/null`
- B: Add the `-p` flag: `claude -p "Analyze this pull request for security issues"`
- C: Add the `--batch` flag: `claude --batch "Analyze this pull request for security issues"`
- D: Set the environment variable `CLAUDE_HEADLESS=true` before running

**Answer: B**
The `-p` (or `--print`) flag is the documented way to run Claude Code in non-interactive mode. It processes the prompt, outputs to stdout, and exits without waiting for user input.

---

### Q7. Few-Shot Examples for Consistent Actionable Feedback

Your automated reviews identify valid issues but developers say feedback isn't actionable — things like "complex ticket allocation logic" without specifics. When you add "always include specific fix suggestions," output is still inconsistent. Most reliable technique?

- A: Expand the context window to include more of the surrounding codebase
- B: Further refine instructions with more explicit requirements for each part of the feedback format
- C: Implement a two-pass approach: one prompt identifies issues, a second generates fixes
- D: Add 3-4 few-shot examples showing the exact format: issue identified, code location, specific fix suggestion

**Answer: D**
Few-shot examples are the most effective technique for consistent output format when instructions alone produce variable results. Concrete examples showing the desired format (issue, location, specific fix) give the model a reliable pattern to follow.

---

### Q8. Consistent Severity Ratings

Similar issues like null pointer risks receive "critical" severity in some PRs but only "medium" in others. Developer trust is declining. Most effective fix?

- A: Modify the prompt to ask Claude to rate severity relative to other issues in the same PR
- B: Add a CLAUDE.md file that lists issue types and their default severities
- C: Request Claude to include reasoning for each severity assignment, then manually calibrate
- D: Include explicit severity criteria in your prompt with concrete code examples for each severity level

**Answer: D**
Explicit severity criteria with concrete code examples directly addresses inconsistency by removing ambiguity about what each severity level means — proven prompt engineering for reliable classification.

---

### Q9. Reducing Duplicate Test Suggestions

Your automated review suggests 10 test cases for a PR adding course completion tracking, but 6 duplicate scenarios already in the existing test suite. Most effective fix?

- A: Reduce requested suggestions from 10 to 5
- B: Add instructions directing Claude to focus exclusively on edge cases and error conditions
- C: Implement post-processing filtering by matching suggestion descriptions to existing test names
- D: Include the existing test file in the context so Claude can identify already-covered scenarios

**Answer: D**
Including the existing test file directly addresses the root cause: Claude can only avoid suggesting already-covered scenarios if it knows what tests already exist.

---

### Q10. Eliminating Redundant Feedback After New Commits

After initial review generates 12 findings, developer pushes commits to address them. Re-run produces 8 findings — but 5 duplicate earlier comments on code that was already fixed. Most effective fix while maintaining thorough analysis?

- A: Add a post-processing filter that removes findings matching previous file paths and issue descriptions
- B: Include prior review findings in context, instructing Claude to only report new or still-unaddressed issues
- C: Restrict review scope to only files modified in the most recent push
- D: Run reviews only on initial PR creation and final pre-merge state, skipping intermediate commits

**Answer: B**
Including prior review findings in context allows Claude to intelligently distinguish between new issues and those already addressed by recent commits — maintaining thorough analysis while avoiding redundant feedback.

---

### Q11. Batch API Incompatibility with Iterative Tool Calling

Your code review component works iteratively: Claude analyzes a changed file, then may request related files via tool calling before providing final feedback. Primary technical constraint when considering batch processing?

- A: Batch processing lacks request correlation identifiers for matching outputs to input requests
- B: The asynchronous model prevents executing tools mid-request and returning results for Claude to continue analysis
- C: The batch API doesn't support tool definitions in request parameters
- D: Batch processing latency of up to 24 hours is too slow, though the workflow could otherwise function

**Answer: B**
The batch API's asynchronous fire-and-forget model means there is no mechanism to intercept a tool call mid-request, execute the tool, and return results for Claude to continue its analysis — breaking iterative tool-calling workflows.

---

### Q12. Matching API Approach to Latency Requirements

Your CI/CD system has three Claude-powered analyses: (1) quick style checks blocking PR merging, (2) comprehensive security audits run weekly, (3) test case generation triggered nightly. Message Batches API offers 50% savings but up to 24-hour processing. Which combination is correct?

- A: Use Message Batches API for all three tasks
- B: Use synchronous calls for PR style checks and nightly test generation; use Message Batches API only for weekly security audits
- C: Use synchronous calls for all three, rely on prompt caching for cost reduction
- D: Use synchronous calls for PR style checks; use Message Batches API for weekly security audits and nightly test generation

**Answer: D**
PR style checks block developers and require immediate responses (synchronous). Weekly security audits and nightly test generation are scheduled tasks with flexible timelines that tolerate the 24-hour batch window.

---

### Q13. Restoring Developer Trust by Disabling High-FP Categories

Analysis shows: security findings 8% FP rate, correctness 8%, performance 18%, style/naming 52%, documentation 48%. Developers are dismissing all findings because "half are wrong." Best approach?

- A: Keep all categories enabled while adding few-shot examples to improve each over weeks
- B: Temporarily disable high false positive categories (style, naming, documentation) and run only high-precision categories while improving prompts
- C: Apply uniform strictness reduction across all categories to bring overall FP rate down
- D: Keep all categories but display a confidence score with each finding

**Answer: B**
Temporarily disabling high FP categories immediately stops trust erosion by removing noise that causes developers to dismiss all findings, while preserving value of high-precision categories like security and correctness.

---

### Q14. Inline Reasoning to Reduce Investigation Overhead

Your automated code review averages 15 findings per PR with 40% FP rate. The bottleneck is investigation time — developers must click into each finding to read Claude's reasoning. CLAUDE.md already has comprehensive rules. Stakeholders reject filtering findings before developer review. Best fix?

- A: Configure Claude to only surface findings it assesses as high confidence, filtering out uncertain flags
- B: Require Claude to include its reasoning and confidence assessment inline with each finding
- C: Categorize findings as "blocking issues" versus "suggestions" with tiered review requirements
- D: Add a post-processor that suppresses findings matching historical false positive signatures

**Answer: B**
Including reasoning and confidence assessments inline allows developers to quickly evaluate findings without clicking into each one separately — directly addresses investigation time without filtering.

---

### Q15. Multi-Pass Review for Large PRs

A PR modifies 14 files. Single-pass review produces inconsistent results: detailed feedback for some files, superficial for others, obvious bugs missed, contradictory feedback. How to restructure?

- A: Require developers to split large PRs into smaller submissions of 3-4 files
- B: Run three independent review passes on the full PR and only flag issues appearing in at least two of three
- C: Switch to a higher-tier model with a larger context window
- D: Split into focused passes: analyze each file individually for local issues, then run a separate integration-focused pass examining cross-file data flow

**Answer: D**
Splitting reviews into focused per-file passes directly addresses attention dilution, ensuring consistent depth. A separate integration pass handles cross-file concerns like data flow dependencies.

---

## SCENARIO 4: Multi-Agent Research System

You are building a multi-agent research system using the Claude Agent SDK. A coordinator agent delegates to specialized subagents: one searches the web, one analyzes documents, one synthesizes findings, and one generates reports. The system researches topics and produces comprehensive, cited reports.

---

### Q1. Hub-and-Spoke: Coordinator Routing to Synthesis

The web search and document analysis agents have completed and returned findings to the coordinator. Appropriate next step for integrated output?

- A: The coordinator concatenates the raw outputs and returns them as the final result
- B: Each agent directly sends its findings to the report generation agent, bypassing the coordinator
- C: The document analysis agent requests the web search results and merges them internally
- D: The coordinator passes both sets of findings to the synthesis agent for unified integration

**Answer: D**
The orchestrator-workers pattern requires the coordinator to maintain centralized control by collecting results from subagents and routing them to the appropriate next component — the synthesis agent for unified integration.

---

### Q2. Replacing Generic Tool with Constrained Alternative

You gave the document analysis agent access to a general-purpose `fetch_url` tool. Production logs reveal it now frequently fetches search engine result pages to conduct ad-hoc web searches — behavior that should route through the web search agent. Most effective fix?

- A: Add instructions to the document analysis agent's prompt clarifying it should only use `fetch_url` for document URLs, not searching
- B: Implement filtering that blocks `fetch_url` calls to known search engine domains
- C: Replace `fetch_url` with a `load_document` tool that validates URLs point to document formats
- D: Remove `fetch_url` from the document analysis agent and route all URL loading through the coordinator

**Answer: C**
Replacing the general-purpose tool with a document-specific tool that validates URLs constrains capability at the interface level — making the undesired search behavior impossible rather than merely discouraged (principle of least privilege).

---

### Q3. Coordinator Task Decomposition Too Narrow

After researching "impact of AI on creative industries," final reports cover only visual arts — missing music, writing, and film. Coordinator logs show it decomposed into: "AI in digital art creation," "AI in graphic design," "AI in photography." Most likely root cause?

- A: Document analysis agent is filtering out non-visual creative industry sources
- B: Web search agent queries are not comprehensive enough
- C: Synthesis agent lacks instructions for identifying coverage gaps
- D: Coordinator agent's task decomposition is too narrow, resulting in subagent assignments that don't cover all relevant domains

**Answer: D**
The coordinator's logs directly reveal it decomposed "creative industries" into only visual arts subtasks, completely omitting music, writing, and film. The subagents executed their assigned tasks correctly — the problem is what they were assigned.

---

### Q4. Partitioning Research Scope to Minimize Duplication

Web search agent and document analysis agent are both investigating the same subtopics — significant overlap, nearly doubled token usage without proportional coverage improvement. Most effective fix?

- A: Allow both agents to complete parallel work, then have the coordinator deduplicate overlapping findings before synthesis
- B: Convert to sequential execution where document analysis runs only after web search completes, using web search findings as context
- C: Have the coordinator explicitly partition the research space before delegation, assigning distinct subtopics or source types to each agent
- D: Implement a shared state mechanism where agents log their current focus area, allowing others to dynamically avoid duplication

**Answer: C**
Explicitly partitioning the research space before delegation addresses the root cause — unclear task boundaries — before any work begins, preserving parallel execution benefits while preventing duplicated effort.

---

### Q5. Advantages of Hub-and-Spoke Coordination

A colleague suggests having the document analysis agent send its output directly to the synthesis agent instead of routing through the coordinator. Main advantage of keeping the coordinator as central hub?

- A: The coordinator batches multiple subagent requests together, reducing total API calls and latency
- B: The coordinator can observe all interactions, handle errors consistently, and decide what information each subagent should receive
- C: Subagents operate with isolated memory, and direct communication would require complex serialization only the coordinator can perform
- D: Routing through the coordinator enables automatic retry logic that direct agent-to-agent calls cannot support

**Answer: B**
The coordinator pattern provides centralized visibility into all interactions, consistent error handling, and fine-grained control over what information each subagent receives.

---

### Q6. Local Error Recovery vs Coordinator Involvement

The document analysis subagent frequently encounters failures (corrupted PDFs, password-protected files, parsing timeouts). Currently any exception immediately terminates the subagent and returns an error to the coordinator. This causes excessive coordinator involvement. Most effective architectural improvement?

- A: Create a dedicated error-handling agent that monitors all subagent failures via a shared queue and dispatches retry commands
- B: Have the subagent implement local recovery for transient failures and only propagate errors it cannot resolve, including what was attempted and any partial results
- C: Configure the subagent to always return partial results with success status, embedding error details in metadata
- D: Have the coordinator validate all documents before dispatching to the subagent

**Answer: B**
Implementing local recovery for transient failures within the subagent follows the principle of handling errors at the lowest level capable of resolving them, reducing excessive coordinator involvement.

---

### Q7. Coverage Annotations for Incomplete Data

Web search subagent returns results for only 3 of 5 requested source categories (news archives and social media feeds timed out). Synthesis subagent must produce findings from this mixed-quality input. Most effective error propagation strategy?

- A: Have the synthesis subagent return an error to the coordinator indicating incomplete upstream data, triggering a full retry
- B: Proceed with synthesis using only the successful sources, generating output without indicating which data was unavailable
- C: Have the synthesis subagent request the coordinator retry the timed-out sources with extended timeouts before proceeding
- D: Structure the synthesis output with coverage annotations indicating which findings are well-supported versus which topic areas have gaps due to unavailable sources

**Answer: D**
Coverage annotations embody graceful degradation with transparency, allowing downstream consumers to understand which findings are well-supported and which have gaps — preserving the value of completed work.

---

### Q8. Scoped verify_fact Tool for Synthesis Agent

Synthesis agent frequently needs to verify claims while combining findings. Currently it returns control to the coordinator → web search agent → re-invoke synthesis — adding 2-3 round trips per task (+40% latency). 85% of verifications are simple fact-checks; 15% require deeper investigation. Most effective approach?

- A: Have the synthesis agent accumulate all verification needs and return them as a batch to the coordinator at the end of its pass
- B: Give the synthesis agent access to all web search tools so it can handle any verification need directly
- C: Give the synthesis agent a scoped `verify_fact` tool for simple lookups, while complex verifications continue delegating through the coordinator
- D: Have the web search agent proactively cache extra context around each source, anticipating synthesis agent needs

**Answer: C**
Providing a scoped fact-verification tool handles the 85% of simple lookups directly, eliminating most round-trips while preserving the coordinator-based delegation path for the 15% of complex verifications (principle of least privilege).

---

### Q9. Structured Error Context for Intelligent Recovery

The web search subagent times out while researching a complex topic. Which error propagation approach best enables intelligent recovery?

- A: Return structured error context to the coordinator including the failure type, the attempted query, any partial results, and potential alternative approaches
- B: Catch the timeout within the subagent and return an empty result set marked as successful
- C: Implement automatic retry logic with exponential backoff within the subagent, returning a generic "search unavailable" status only after all retries are exhausted
- D: Propagate the timeout exception directly to a top-level handler that terminates the entire research workflow

**Answer: A**
Returning structured error context — failure type, attempted query, partial results, alternatives — gives the coordinator all the information it needs to make intelligent recovery decisions.

---

### Q10. Eliminating Tool Description Overlap Between Agents

Production logs show requests to "analyze the quarterly report I uploaded" are routed to the web search agent 45% of the time instead of the document analysis agent. The web search agent has `analyze_content` ("analyzes content and extracts key information") and the document analysis agent has `analyze_document` ("analyzes documents and extracts key information"). How to address?

- A: Expand the document analysis tool's description to include example use cases like "Use for uploaded PDFs, Word documents, and spreadsheets"
- B: Add few-shot examples to the coordinator's prompt showing correct routing
- C: Rename the web search tool to `extract_web_results` and update its description to "processes and returns information retrieved from web searches and URLs"
- D: Add a pre-routing classifier that determines whether the user is referencing uploaded files or web content

**Answer: C**
Renaming the web search tool to `extract_web_results` with a web-specific description directly eliminates the semantic overlap between the two tools, making each tool's purpose unambiguous.

---

*Note: Scenario 4 in the practice exam file is truncated at Q10. The official practice exam source file ends here. Q11-Q15 below are drawn from the community resource claudecertificationguide.com (not the official Anthropic practice exam).*

### Q11. Subagent Memory Isolation Between Invocations

A coordinator invokes a web search subagent twice for two different subtopics. The second invocation returns results that contradict the first. What explains this?

- A: The web search tool has a caching bug that returns stale results
- B: Subagents do not share memory between invocations — each is independent
- C: The coordinator passed conflicting instructions to the two invocations
- D: The second subagent inherited stale context from the first invocation

**Answer: B**
Each subagent invocation is completely independent with no access to prior invocations' findings or context. This isolation is by design; the coordinator is responsible for passing relevant context explicitly to each invocation.

---

### Q12. Attribution Preservation During Synthesis

A synthesis agent combines findings from three research subagents. The final report states "renewable energy investment has grown significantly" without citing any specific source or figure. What went wrong?

- A: The research subagents did not find specific figures
- B: The synthesis agent paraphrased findings without preserving claim-source mappings
- C: The report is appropriately summarized for executive readability
- D: The synthesis agent correctly abstracted away unnecessary detail

**Answer: B**
During paraphrasing and summarization, source attribution is lost unless explicitly preserved. Structured output requirements should mandate that each claim carries its source mapping through the synthesis step.

---

### Q13. Conflicting Statistics: Preserve Both with Attribution

A multi-agent research system produces a report on market trends. Two credible sources report different growth rates: Source A reports 12% growth (2023 data) and Source B reports 8% growth (2024 data). The synthesis agent selects the more recent value. What is the correct approach?

- A: Always use the most recent source as it reflects the latest data
- B: Average the two values and report 10% growth with a note about source variance
- C: Annotate both values with source attribution and publication dates, letting the consumer decide how to interpret the difference
- D: Flag the conflict and escalate to a human researcher for resolution before including in the report

**Answer: C**
Preserving provenance and temporal context allows consumers to understand that different dates may explain different numbers — representing a trend rather than a contradiction. Selecting one value arbitrarily discards valid information and misleads downstream consumers.

---

### Q14. Silent Suppression Anti-Pattern

A subagent searches a database for customer orders and returns zero results. The subagent's code catches all exceptions and returns `{results: [], status: 'success'}`. The database was experiencing intermittent connectivity issues. What is this failure pattern called?

- A: Graceful degradation
- B: Silent suppression
- C: Workflow termination
- D: Defensive programming

**Answer: B**
Silent suppression returns failure as success, preventing the coordinator from knowing a recovery attempt is needed. This is the worst anti-pattern because the coordinator will proceed as if the search succeeded and found nothing — missing the opportunity to retry or route around the failure.

---

### Q15. Access Failure vs Valid Empty Result

A research pipeline subagent searches an academic database and returns zero results. Should the coordinator retry this search?

- A: Yes, always retry zero-result searches in case of intermittent connectivity
- B: It depends — if the search executed successfully and found no matches, no retry is needed; if the search failed to connect, retry is warranted
- C: No, zero results means data doesn't exist and retrying wastes time
- D: Yes, but only with modified search parameters to broaden the query

**Answer: B**
The critical distinction: an access failure (couldn't reach the source) warrants retry because the query was never actually executed; a valid empty result (reached the source, found no matches) IS the answer and retrying would be wasteful. Structured error responses that distinguish these cases are essential.

---

## SCENARIO 5: Developer Productivity with Claude

You are building developer productivity tools using the Claude Agent SDK. The agent helps engineers explore unfamiliar codebases, understand legacy systems, generate boilerplate code, and automate repetitive tasks. It uses built-in tools (Read, Write, Bash, Grep, Glob) and integrates with MCP servers.

*Source: Community resource claudecertificationguide.com — domain-based questions mapped to this scenario's key themes.*

---

### Q1. Scratchpad Files for Context Degradation

A developer productivity agent is exploring an unfamiliar codebase. After investigating several modules, it starts referencing "typical repository patterns" instead of the specific class names and dependency chains it discovered earlier. What is the most effective mitigation?

- A: Increase the model context window to accommodate more discovery output
- B: Have the agent maintain scratchpad files recording key findings and reference them for subsequent questions
- C: Restart the session and ask the agent to explore more efficiently
- D: Pre-load the entire codebase structure into the initial context before exploration begins

**Answer: B**
Scratchpad files persist knowledge outside the conversation context, preventing the attention shift that causes models to generalize rather than reference specific discoveries. Context degradation is an attention quality problem, not a token shortage — a larger window delays but doesn't solve the issue.

---

### Q2. Delegation for Context Isolation

A codebase exploration agent delegates investigation to three subagents. The main agent's context stays clean while subagents handle verbose file reading and search operations. What is the primary benefit of this delegation pattern?

- A: Parallelization — simultaneous investigation reduces wall-clock time
- B: Cost reduction — subagents use cheaper model tiers for routine tasks
- C: Context isolation — the main agent's context is not filled with verbose exploration output
- D: Error handling — subagent failures don't crash the main agent

**Answer: C**
Context isolation is the primary value. The main agent preserves coordination context while subagents handle verbose discovery in isolated contexts, preventing degradation of the coordinator's reasoning quality.

---

### Q3. Summary Injection Between Exploration Phases

An agent completes Phase 1 exploration (architecture overview) and is about to spawn Phase 2 subagents (detailed component investigation). What should happen between phases?

- A: Subagents should start fresh and re-discover the architecture to verify Phase 1 findings
- B: Phase 1 findings should be summarized and injected into Phase 2 subagent prompts
- C: Phase 1 verbose output should be passed directly to Phase 2 subagents for complete context
- D: Phase 2 subagents should read the Phase 1 conversation log from storage

**Answer: B**
Summary injection prevents the cold-start problem where Phase 2 agents duplicate earlier work. Summaries provide architectural context without verbose discovery noise filling up each subagent's context window.

---

### Q4. Proactive /compact Usage

During extended codebase exploration, the agent's context fills with verbose file contents and search results. When should the `/compact` command be used?

- A: Only when hitting context limits and unable to process new input
- B: Proactively during sessions to maintain context quality before limits are reached
- C: Only at session end to create clean summaries for the next session
- D: Only when the agent explicitly reports losing track of earlier findings

**Answer: B**
Use `/compact` proactively as a quality maintenance tool. Waiting until limits are hit means degradation has already occurred and output quality has already suffered. Regular use prevents attention quality deterioration throughout the session.

---

### Q5. Session Crash Recovery

A codebase exploration session crashes after 45 minutes of investigation. The agent discovered critical dependency chains and test coverage gaps. Without recovery mechanisms, what happens?

- A: The model retains findings from the session and can continue in a new session
- B: All exploration progress is lost and must be repeated from scratch
- C: Findings are preserved in the model's long-term memory for future sessions
- D: The conversation history is automatically saved and can be resumed

**Answer: B**
The API is stateless; no session memory persists across calls. Explicit state persistence via manifest or scratchpad files is required to enable crash recovery. Without this, all exploration progress is irretrievably lost.

---

### Q6. CLAUDE.md Scoping: User vs Project Level

Developer A's Claude Code follows the team's API naming conventions perfectly. Developer B, who joined last week, gets inconsistent naming from Claude Code. Both work on the same repo and branch. What is the most likely root cause?

- A: Developer B has not run `/memory` to load the configuration files
- B: The API naming conventions are stored in Developer A's user-level CLAUDE.md (`~/.claude/CLAUDE.md`) rather than the project-level configuration
- C: Developer B needs to install an MCP server to access the naming convention rules
- D: The conventions are in a `.claude/rules/` file that Developer B's system does not support

**Answer: B**
User-level CLAUDE.md is not version-controlled or shared via git. Developer A has local instructions; Developer B lacks them after cloning. The fix is moving shared conventions to project-level configuration (`.claude/CLAUDE.md` in the repository).

---

### Q7. /memory Diagnostic for Missing Rules

A developer runs `/memory` and discovers an expected rules file is not showing as loaded. What does this indicate?

- A: They need to run `/memory` again with a `--reload` flag
- B: The rules file either doesn't exist, has frontmatter syntax errors, or the developer isn't editing files matching its path-scoped glob pattern
- C: The `/memory` command only works in interactive mode
- D: Configuration only loads at startup; restart Claude Code

**Answer: B**
`/memory` is diagnostic only — it reveals what is currently loaded. A missing file indicates one of three causes: the file doesn't exist, has malformed YAML frontmatter, or the glob pattern doesn't match the currently edited file's path.

---

### Q8. @import for Modular CLAUDE.md

A project has `packages/api/` with API-specific conventions and `packages/frontend/` with component conventions. The team wants each package to follow its own standards without duplicating shared conventions. What is the correct approach?

- A: Create directory-level CLAUDE.md in each package with all conventions, including shared ones
- B: Use project-level CLAUDE.md with `@import` for shared standards, and directory-level CLAUDE.md in each package importing only package-specific standards
- C: Place all conventions in user-level config and instruct developers to copy relevant sections
- D: Create one skill per package that developers must invoke before working

**Answer: B**
`@import` enables modular organization — shared standards live centrally and are imported where needed. Package-specific conventions reside in directory-level files, eliminating duplication and reducing drift risk across packages.

---

### Q9. Tool Call Interception vs PostToolUse Hook

A customer support agent occasionally processes international transfers without required compliance checks. The compliance team requires 100% enforcement of AML checks before any international transfer executes. The current system prompt instruction works ~95% of the time. What is the correct approach?

- A: Add detailed AML check instructions to the system prompt with examples and explicit warnings
- B: Implement a tool call interception hook that blocks the `transfer_funds` tool from executing until `aml_check` returns a verified pass result
- C: Add a PostToolUse hook that flags completed transfers that skipped AML checks for manual review
- D: Train the agent with few-shot examples demonstrating the correct AML verification workflow

**Answer: B**
Tool call interception hooks intercept outgoing calls before execution, providing deterministic 100% enforcement that regulatory compliance demands. PostToolUse hooks run after the tool has already executed — the transfer is already processed. Prompts and examples remain probabilistic (95% ≠ 100%).

---

### Q10. PostToolUse for Data Normalization

A customer support agent uses three MCP tools that return dates in different formats: Unix timestamps, ISO 8601 strings, and DD/MM/YYYY. The model sometimes confuses day/month order. What is the best solution?

- A: Add instructions to the system prompt explaining the three date formats and how to interpret each one
- B: Implement a PostToolUse hook that normalizes all date formats to ISO 8601 before the model processes them
- C: Implement a tool call interception hook that converts dates before sending them to the tools
- D: Use only one MCP tool to avoid format inconsistency

**Answer: B**
PostToolUse hooks intercept tool results after execution but before the model processes them, ensuring the model always receives consistent data. Tool call interception (C) operates at the wrong lifecycle point — it modifies calls going out, not results coming back.

---

### Q11. Splitting Overloaded Tool Definitions

A tool named `analyse_document` has the description "Analyses a document and returns results." Users report the agent sometimes extracts data when they want a summary. What is the best approach?

- A: Add few-shot examples showing extraction vs. summarization
- B: Rename the tool to `extract_and_summarise_document`
- C: Split into purpose-specific tools with narrow descriptions (`extract_data_points`, `summarise_content`, `verify_claim`)
- D: Add a pre-processing step that determines user intent before calling the tool

**Answer: C**
Generic tools with broad responsibilities create ambiguity. Splitting into purpose-specific tools gives the model clear, narrow options. Few-shot examples treat symptoms rather than the root cause; renaming alone without description changes is insufficient.

---

### Q12. Keyword-Sensitive System Prompt Conflict

After improving tool descriptions, order-related queries still route to `get_customer`. The system prompt contains: "Always check customer details before proceeding." What is the likely cause?

- A: Tool descriptions need even more detail to override the system prompt
- B: Keyword-sensitive system prompt instructions override improved tool descriptions
- C: The model cached old tool descriptions requiring a context reset
- D: Tool names are too similar and both need renaming

**Answer: B**
System prompt keywords like "always check customer details" create unintended tool associations that override descriptions. This is a subtle failure mode where general system prompt instructions conflict with well-written tool interfaces.

---

### Q13. Five Elements of a Production Tool Description

A production-grade tool description should include which five elements?

- A: Name, version, author, license, dependencies
- B: What the tool does, inputs expected, example queries, edge cases, explicit boundaries against similar tools
- C: Endpoint URL, authentication, rate limits, response format, error codes
- D: Function signature, return type, unit tests, documentation link, changelog

**Answer: B**
These five elements enable reliable tool selection: purpose (what it does), inputs with formats/constraints, example queries that match real usage, edge cases/limitations, and explicit boundaries explaining when NOT to use it vs. similar tools.

---

### Q14. Consistent Classification with Code Examples

Which approach produces the most consistent severity classification across invocations for a code review system?

- A: "Critical: issues that could cause system failures or data loss. Minor: issues affecting readability"
- B: Concrete code examples for each severity level, such as an unsanitized SQL input for critical and inconsistent variable naming for minor
- C: A confidence threshold where findings above 0.9 are critical and below 0.5 are minor
- D: A decision tree that categorizes by file type first, then by issue type

**Answer: B**
Concrete code examples eliminate interpretation ambiguity. Prose descriptions (A) force subjective interpretation; confidence scores (C) are poorly calibrated; file type (D) doesn't reliably correlate with severity.

---

### Q15. Lost-in-the-Middle Effect in Synthesis

A research synthesis agent combines output from three subagents into a final report. Critical findings from the second subagent are consistently omitted. All three subagents produce high-quality outputs. Where should you look first?

- A: The second subagent's prompt formatting
- B: The synthesis agent's context window capacity
- C: The position of the second subagent's output in the aggregated input
- D: The synthesis agent's temperature setting

**Answer: C**
This illustrates the "lost-in-the-middle" effect — models process information at the beginning and end of input reliably, but findings placed in the middle of long inputs are underweighted. Repositioning critical findings to the beginning or end provides structural mitigation.

---

## SCENARIO 6: Structured Data Extraction

You are building a structured data extraction system using Claude. The system extracts information from unstructured documents, validates output using JSON schemas, maintains high accuracy, handles edge cases gracefully, and integrates with downstream systems.

*Source: Community resource claudecertificationguide.com — domain-based questions mapped to this scenario's key themes.*

---

### Q1. Nullable Fields to Prevent Fabrication

Your extraction system uses `tool_use` with a strict JSON schema where all fields are required. Testers report the model invents plausible-looking dates and monetary amounts when processing documents that lack this information. What is the best fix?

- A: Add an instruction telling the model not to hallucinate values
- B: Switch from `tool_use` to prompt-based JSON extraction for more flexibility
- C: Make fields optional or nullable when source documents may not contain the information
- D: Add a post-extraction validation step that checks all values against the source document

**Answer: C**
Optional/nullable fields allow the model to return `null` instead of fabricating values. Required fields structurally pressure the model to produce values regardless of instructions. Schema-level design is the root cause fix, not post-hoc validation or instructions.

---

### Q2. tool_choice for Guaranteed Structured Output

You need guaranteed structured output from Claude when processing documents of unknown type. You have three extraction tools: `extract_invoice`, `extract_receipt`, and `extract_contract`. Which `tool_choice` setting is correct?

- A: `tool_choice: { type: "auto" }`
- B: `tool_choice: { type: "any" }`
- C: `tool_choice: { type: "tool", name: "extract_invoice" }`
- D: Do not set `tool_choice` and let the API default handle it

**Answer: B**
`"any"` guarantees a tool call while letting the model choose which extraction tool suits the document type. `"auto"` allows text responses instead of tool calls, providing no structured output guarantee.

---

### Q3. What tool_use with JSON Schemas Prevents

Which of the following errors can `tool_use` with JSON schemas prevent?

- A: Line items that do not sum to the stated total
- B: Malformed JSON with missing brackets and trailing commas
- C: Values placed in the wrong fields (e.g., a date in an amount field)
- D: Fabricated data for information absent from the source document

**Answer: B**
`tool_use` eliminates JSON syntax errors entirely. Sum discrepancies (A), field placement errors (C), and fabrication (D) are semantic errors that schemas cannot prevent — they require separate validation logic.

---

### Q4. Enum with "other" + Detail String Pattern

Your document extraction schema has a "category" enum field with values: `["invoice", "receipt", "contract"]`. Processing reveals documents that don't fit these categories, and the model forces incorrect classifications. What schema design fix is most appropriate?

- A: Remove the enum constraint and use a freeform string field
- B: Add `"other"` paired with a freeform detail string field for edge cases
- C: Add a confidence score to each classification and filter low-confidence results
- D: Expand the enum to include every possible document type

**Answer: B**
Adding `"other"` with a detail string captures edge cases while preserving structured categorization for known types. This avoids constant schema updates and prevents forced misclassification.

---

### Q5. Retry-with-Error-Feedback: What It Can Fix

Document A has a £450 line item sum vs. £500 stated total. Document B lacks a department field entirely. Which retry strategy is correct?

- A: Retry both documents with validation errors
- B: Retry Document A only; flag Document B for human review
- C: Retry both non-deterministically with increased temperature
- D: Flag both for human review

**Answer: B**
Document A's discrepancy is fixable via retry (the model likely missed a line item that exists in the document). Document B's missing information cannot be created by retrying — the data simply isn't there, making human review the correct path.

---

### Q6. Retry Message Contents for Maximum Effectiveness

What three pieces of information should a retry message include for maximum effectiveness?

- A: Original prompt, confidence score, retry request
- B: Original document, failed extraction, specific validation error
- C: Failed extraction, corrected example, matching instructions
- D: Original document, all possible errors, higher temperature setting

**Answer: B**
The model needs the source document (to re-examine), its failed output (to understand what went wrong), and the specific error (to self-correct effectively). Without the original document, the model cannot locate missing information.

---

### Q7. Schema Syntax vs Semantic Errors

What distinguishes schema syntax errors from semantic validation errors?

- A: Compile-time vs. runtime detection
- B: `tool_use` eliminates syntax errors; semantic errors require separate validation logic
- C: `tool_use` eliminates both error categories
- D: Syntax errors are minor; semantic errors are critical

**Answer: B**
`tool_use` prevents malformed JSON entirely. But it cannot verify that extracted values are semantically correct — a correctly formatted date in the wrong field or a fabricated value passes schema validation while being semantically wrong.

---

### Q8. Few-Shot Examples for Varied Document Structures

Your extraction pipeline correctly identifies research data in structured tables but returns empty fields when the same information appears in narrative paragraphs. Detailed instructions already specify all required fields and formats. What should you try first?

- A: Increase the model context window to process more of each document
- B: Add few-shot examples showing correct extraction from both structured tables and narrative paragraphs
- C: Add a pre-processing step to convert all narrative text into structured tables before extraction
- D: Add a post-processing retry that re-extracts any fields returned as empty

**Answer: B**
Few-shot examples demonstrating correct extraction from varied document structures directly address the inconsistency. The model needs to see examples of correct narrative extraction — more instructions won't change the behavior pattern.

---

### Q9. Few-Shot for Consistent Severity Classification

Your code review tool flags variable shadowing as "critical" in one file and "minor" in another. The review instructions are detailed. What is the most effective fix?

- A: Add more detailed severity criteria with longer descriptions
- B: Add a confidence threshold and only report findings above 0.8
- C: Add 2-3 few-shot examples showing variable shadowing classified at different severity levels, with reasoning for each classification
- D: Increase the model temperature for more varied outputs and take the majority vote

**Answer: C**
Few-shot examples with reasoning teach consistent judgment for ambiguous cases. Additional instructions, confidence thresholds, and temperature adjustments don't address the root inconsistency. Reasoning in examples enables generalization beyond the specific cases shown.

---

### Q10. Batch Processing with Message Batches API

Manager proposes switching both pre-merge checks and overnight technical debt reports to the Message Batches API for 50% cost savings. How should you evaluate this proposal?

- A: Switch both workflows to batch processing with status polling
- B: Use batch processing for the technical debt reports only; keep real-time API calls for pre-merge checks
- C: Keep real-time calls for both workflows to avoid batch result ordering issues
- D: Switch both to batch processing with a timeout fallback to real-time if batches take too long

**Answer: B**
The Message Batches API has processing times up to 24 hours — unacceptable for blocking pre-merge workflows where developers wait for results. Technical debt reports are overnight jobs where latency tolerance is high. Match the API to its appropriate use case.

---

### Q11. Batch Failure Handling by custom_id

A batch of 500 documents completes: 450 succeed, 50 fail. What is the correct approach?

- A: Resubmit the entire batch for consistency
- B: Identify failures by `custom_id`, apply modifications to only those 50 documents, and resubmit just the failures
- C: Discard the failures and report only the successful extractions
- D: Reduce batch size and reprocess everything from scratch

**Answer: B**
`custom_id` enables per-request correlation between submission and results, allowing surgical resubmission of only failed items. Resubmitting all 500 wastes API costs on already-successful extractions.

---

### Q12. Message Batches API Incompatibility

Which workflow is NOT a valid Message Batches API use case?

- A: Nightly test generation from code documentation
- B: Weekly code review audit summaries
- C: Pre-merge checks requiring completion before a developer can merge
- D: Overnight financial data extraction from 2,000 invoices

**Answer: C**
Pre-merge checks are blocking workflows — developers wait for the result. The 24-hour processing window is unacceptable for this. The other three options are latency-tolerant batch jobs suited to the Batches API.

---

### Q13. Aggregate Accuracy Masking Field-Level Issues

A structured data extraction system achieves 97% overall accuracy. The team proposes automating all extractions where model confidence exceeds 95%. What is the critical risk?

- A: The 95% confidence threshold is too low and should be raised to 99% for automation
- B: Aggregate accuracy may mask poor performance on specific document types or fields; confidence scores need calibration against labeled validation sets before use as automation gates
- C: The model will become overconfident over time as it processes more documents, requiring regular retraining
- D: Automated extractions should always have human review regardless of confidence

**Answer: B**
97% overall accuracy can hide 40% error rates on specific document types. Raw model confidence scores are not calibrated — 0.95 on invoices may represent 99% accuracy while 0.95 on handwritten receipts may represent only 70% accuracy. Per-type measurement and confidence calibration are prerequisites.

---

### Q14. Stratified Random Sampling for Quality Monitoring

A team implements a review system that routes all extractions with model confidence below 0.80 to human reviewers. Extractions above 0.80 are fully automated. What is missing from this approach?

- A: The 0.80 threshold is too low and should be raised to 0.95
- B: Stratified random sampling of high-confidence automated extractions to detect novel error patterns
- C: A second model to verify the first model's extractions before automation
- D: Human review of all extractions regardless of confidence for the first month

**Answer: B**
High-confidence items are automated and represent a blind spot. If systematic errors emerge affecting these items, only stratified sampling — which includes high-confidence extractions — will detect them before they cause widespread downstream impact.

---

### Q15. Confidence Calibration by Document Type

A model reports 0.92 confidence on a date extraction from a standard invoice and 0.92 confidence on a date extraction from a handwritten receipt. Should these be treated the same way?

- A: Yes, the same confidence score indicates the same reliability regardless of document type
- B: No, raw confidence scores are not calibrated — 0.92 on invoices may correspond to 98% actual accuracy while 0.92 on receipts may correspond to only 70%
- C: Yes, but only if both document types were included in the training data
- D: No, handwritten receipts should always go to human review regardless of confidence

**Answer: B**
The same raw confidence score maps to different actual accuracy rates across field-document combinations. Confidence calibration against labeled validation sets is required before scores can be used as reliable automation gates.

---

## SCENARIO 7: Agentic Tool Design

You are designing and operating agentic systems where tools and subagents must handle errors gracefully, enforce business rules deterministically, and interact reliably with MCP servers. The system requires clear error categorization, structured failure propagation, and hook-based guardrails for high-stakes operations.

*Source: Reported as a real exam scenario by a test taker (passed 823, March 2025). Questions drawn from claudecertificationguide.com domain modules covering error handling in tools/subagents — the core theme reported for this scenario. Not an official named scenario in the v0.1 exam guide.*

---

### Q1. Access Failure vs Valid Empty Result

A tool returns an empty array after a customer lookup. The agent retries three times then escalates to human. Analysis shows the customer account simply doesn't exist. What is the root cause of this wasted effort?

- A: The retry limit is too low — increasing it to 5 would help
- B: The tool doesn't distinguish access failures from valid empty results
- C: The escalation threshold is too aggressive for this operation
- D: The system prompt should prohibit customer lookup retries

**Answer: B**
The tool succeeded — it queried and found no matches (valid empty result, not an access failure). Without structured metadata distinguishing these two cases, the agent incorrectly treats a successful-but-empty query as a retriable failure. Structured error responses must make this distinction explicit.

---

### Q2. Business Error: Non-Retryable by Nature

A refund tool returns the error: "Refund £750 exceeds £500 automatic limit." The agent retries three times. Why does each retry fail?

- A: The retry delay is too short — the business rule may update asynchronously
- B: This is a business error; policy violations never resolve by retrying
- C: The tool is not returning an `isError` flag correctly
- D: The agent should reduce the refund amount before retrying

**Answer: B**
Business errors (policy violations) are fundamentally non-retryable. The same policy applies on every attempt. The agent must escalate rather than retry — retrying only wastes API calls and delays resolution.

---

### Q3. Structured Error Metadata for Recovery Decisions

Which metadata combination enables agents to make appropriate recovery decisions after a tool failure?

- A: `errorCode`, `errorMessage`, `timestamp`
- B: `errorCategory`, `isRetryable`, `description`
- C: `httpStatus`, `retryAfter`, `errorBody`
- D: `severity`, `impact`, `resolution`

**Answer: B**
These three fields provide what agents need: `errorCategory` identifies the failure type (transient/validation/business/permission), `isRetryable` signals whether to retry, and `description` offers human-readable recovery guidance. Together they enable the agent to choose between retrying, reformatting input, or escalating.

---

### Q4. Partial Results with Timeout Context

A web search subagent times out on 2 of 5 sources but gets results from 3. What should the subagent return?

- A: Return only the 3 successful results as if all 5 were searched
- B: Report failure and discard all results
- C: Report partial results from 3 successful sources, noting which 2 timed out
- D: Retry all 5 sources from scratch before returning anything

**Answer: C**
Include partial results and context about what was attempted. This prevents silently suppressing errors (the worst anti-pattern) and enables the coordinator to make informed decisions — proceeding with partial coverage, retrying specific failed sources, or annotating the output with gaps.

---

### Q5. Validation Error: Retryable with Format Guidance

A tool receives `"order-abc"` when the expected format is `#NNNNN` (e.g., `#12345`). What should the tool return?

- A: `isError: true`, category: transient, `isRetryable: true`
- B: `isError: false`, empty result set
- C: `isError: true`, category: validation, `isRetryable: true`, with expected format guidance in description
- D: `isError: true`, category: business, `isRetryable: false`

**Answer: C**
This is a validation error (malformed input). It is retryable because the agent can fix the format and succeed on the next attempt. The description must specify the expected format so the agent can self-correct without guessing.

---

### Q6. Programmatic Gate for 8% Failure Rate

Production data reveals an 8% failure rate where agents process refunds without verifying account ownership, despite clear system prompt instructions. What is the most appropriate fix?

- A: Implement a programmatic prerequisite gate that blocks `process_refund` until `get_customer` returns a verified customer ID
- B: Add stronger instructions to the system prompt emphasizing verification importance
- C: Add few-shot examples demonstrating the correct verification-then-refund workflow
- D: Implement a routing classifier sending refund requests to a verification-first pipeline

**Answer: A**
Financial operations require deterministic enforcement. A prerequisite gate physically prevents incorrect execution order, eliminating the failure rate entirely — not probabilistically improving it. Options B and C remain probabilistic (improving but not eliminating failures at 8%). D addresses routing, not per-agent workflow enforcement.

---

### Q7. Handoff Summary Requirements for Human Agents

When escalating to human agents, handoff summaries must include specific fields. Why?

- A: Human agents prefer structured data over conversational summaries
- B: Human agents lack access to the conversation transcript and need self-contained summaries
- C: The Claude API specification requires specific handoff formats
- D: Monitoring systems require structured data for compliance tracking

**Answer: B**
The critical constraint is that human agents cannot scroll the chat history. The handoff summary is their only information source. It must be fully self-contained: customer identity, issue description, steps already taken, and any partial resolutions attempted.

---

### Q8. 100% Compliance: Hooks vs Prompts

Which approach guarantees a mandatory workflow step occurs 100% of the time before any financial operation?

- A: Enhanced system prompts with bold formatting and repeated emphasis
- B: Few-shot examples covering 10 different verification scenarios
- C: Hooks or prerequisite gates providing programmatic enforcement
- D: A separate validation agent checking compliance before forwarding

**Answer: C**
Only programmatic gates provide deterministic enforcement — the operation physically cannot execute until prerequisites complete. Options A and B remain probabilistic. Option D introduces yet another probabilistic layer without changing the fundamental guarantee.

---

### Q9. Multi-Concern Request Decomposition

A customer submits three concerns: return an order, dispute a charge, and update their address. How should the agent handle this?

- A: Address the most urgent concern and ask the customer to call back for the others
- B: Decompose into distinct items, investigate in parallel using shared context, synthesize a unified resolution
- C: Handle each concern in a separate conversation
- D: Forward all three to human agents as too complex for automation

**Answer: B**
Multi-concern requests should be decomposed, investigated in parallel with shared context, and addressed in a single response. Fragmentation (A, C) degrades customer experience. Unnecessary escalation (D) fails the 80% first-contact resolution target.

---

### Q10. When Prompt-Based Guidance Is Acceptable

For which scenario is prompt-based guidance (rather than programmatic enforcement) acceptable?

- A: Ensuring refunds are only processed after identity verification
- B: Requiring AML checks before international transfers
- C: Formatting agent responses in markdown with headers and bullet points
- D: Blocking account deletions without manager approval

**Answer: C**
Formatting inconsistencies are low-stakes and non-destructive — prompt-based guidance is sufficient for style preferences. Options A and B are financial/compliance operations requiring deterministic enforcement. Option D is high-stakes and irreversible.

---

### Q11. PostToolUse vs Tool Call Interception

Which statement correctly describes the difference between PostToolUse hooks and tool call interception hooks?

- A: PostToolUse hooks run before tool execution; tool call interception hooks run after
- B: PostToolUse hooks transform results after execution; tool call interception hooks block or modify calls before execution
- C: Both run at the same point but PostToolUse handles data while interception handles errors
- D: PostToolUse hooks only work with MCP tools; tool call interception works with all tool types

**Answer: B**
The fundamental distinction is timing: PostToolUse operates after execution (data normalization, audit logging), while tool call interception operates before execution (policy enforcement, blocking). All other options misrepresent this critical lifecycle distinction.

---

### Q12. PostToolUse Flaw for Blocking Operations

A developer implements a PostToolUse hook to block refunds above $500. Why is this approach flawed?

- A: PostToolUse hooks cannot access the refund amount parameter
- B: PostToolUse hooks run after the tool has already executed — the refund is already processed by the time the hook fires
- C: PostToolUse hooks are only available in the paid tier of the Agent SDK
- D: PostToolUse hooks can only transform data, not block operations

**Answer: B**
PostToolUse hooks execute after tool completion. By that point, the non-compliant refund has already been processed. For blocking actions before they execute, tool call interception hooks (pre-execution) are required.

---

### Q13. When Hooks Are Required Over Prompt Instructions

When should you use hooks instead of prompt instructions for enforcing a business rule?

- A: When the rule is complex and requires multiple steps to verify
- B: When the rule involves formatting preferences or output style guidelines
- C: When a single violation would cause financial loss, legal risk, or security breach
- D: When the agent has access to more than 5 tools

**Answer: C**
The decision hinges on consequences. Hooks provide deterministic guarantees (100% enforcement); prompts provide probabilistic guidance. Use hooks when failure carries financial, legal, or security consequences. Formatting preferences warrant only prompt guidance.

---

### Q14. Tool Overload Degrades Selection

An agent with 18 tools consistently selects the wrong tool for user queries. Better descriptions haven't helped. What is the most likely root cause?

- A: The tool descriptions need more detail and concrete examples
- B: Tool overload — too many tools degrade selection reliability; the optimal range is 4–5 tools per agent
- C: Add few-shot examples teaching correct tool selection patterns
- D: Set `tool_choice` to `"any"` to force tool usage

**Answer: B**
Decision complexity increases non-linearly with tool count. The 4–5 tool range per agent prevents selection errors caused by excessive options. With 18 tools, even good descriptions cannot compensate — the agent must be decomposed into specialized agents with narrower tool sets.

---

### Q15. allowedTools Gate for Subagent Spawning

A coordinator's `allowedTools` contains `["web_search", "read_file"]` but NOT `"Task"`. What happens when the coordinator tries to spawn a subagent?

- A: The subagent spawns but with reduced capabilities
- B: The coordinator cannot spawn any subagents — `"Task"` must be in `allowedTools`
- C: The coordinator automatically calls the subagent's tools directly
- D: The subagent spawns but inherits the coordinator's restricted tool set

**Answer: B**
`"Task"` is the hard gate for subagent spawning. Without it in `allowedTools`, the coordinator physically cannot invoke any subagent. This is a deliberate design: spawning subagents is an explicitly granted capability, not a default.

---

## SCENARIO 8: Conversational AI Patterns

You are building and operating conversational AI systems that maintain coherent multi-turn interactions. The system must preserve relevant context across conversation turns, manage session state across long interactions, apply appropriate context strategies (rolling window, progressive summarization, structured fact preservation), and degrade gracefully as sessions extend.

*Source: Reported as a real exam scenario by a test taker (passed 823, March 2025) — "mostly about context management." Questions drawn from claudecertificationguide.com domain modules. Not an official named scenario in the v0.1 exam guide. The official Anthropic docs note that context windows in chat interfaces can be set up on a rolling "first in, first out" system.*

---

### Q1. Fresh Session with Summary Injection After File Changes

A developer resumes a Claude Code session after modifying 3 files in a 50-file codebase. The agent gives contradictory advice — recommending changes already made and referencing code no longer present. What is the best approach?

- A: Start a completely new session and re-analyze the entire 50-file codebase
- B: Resume and ask the agent to re-read only the 3 modified files
- C: Start a fresh session with injected summary of prior findings; specify the 3 changed files for targeted re-analysis
- D: Use `fork_session` to create an independent branch from the current state

**Answer: C**
A fresh session with summary injection eliminates stale tool results entirely while preserving prior knowledge through the injected summary. Targeted re-analysis of only the changed files avoids wasteful full re-exploration. Option B leaves stale tool result data contaminating context even after re-reading.

---

### Q2. fork_session for Divergent Strategy Exploration

After initial codebase analysis, a developer wants to compare two refactoring strategies — one optimizing for performance, one for readability — without one contaminating the other. What is the correct approach?

- A: Start two completely new sessions from scratch
- B: Use `--resume` to continue the same session and explore strategies sequentially
- C: Use `fork_session` to create independent branches from the shared baseline understanding
- D: Start a fresh session with summary injection for each strategy separately

**Answer: C**
`fork_session` creates divergent exploration branches from a shared understanding, enabling true parallel comparison. Each branch sees the original analysis but develops independently. Starting from scratch (A) wastes the baseline analysis; sequential exploration (B) means the second strategy is contaminated by the first.

---

### Q3. --resume When Context Is Still Valid

A developer wants to continue work from yesterday. No files changed overnight and the prior context is fully valid. What is the correct approach?

- A: Start a fresh session with summary injection
- B: Use `--resume <session-name>` to restore the prior conversation
- C: Use `fork_session` from the last session
- D: Start a completely new session and re-analyze from scratch

**Answer: B**
When prior context remains valid and files are unchanged, `--resume` restores full conversation history efficiently. Fresh starts (A, D) waste valid context. `fork_session` (C) is for divergent exploration, not simple continuation.

---

### Q4. Stale Tool Results Contaminating Resumed Sessions

Why is resuming after file modifications more problematic than simply asking the agent to re-read the changed files?

- A: Agents cannot re-read files during resumed sessions
- B: Stale tool results remain in conversation history and the agent may reference outdated data for tangential decisions, not just direct file analysis
- C: Resumed sessions have reduced context windows
- D: Agents refuse further analysis upon detecting file modifications

**Answer: B**
Stale tool results remain in the conversation history even after re-reading updated files. The old file contents influence reasoning beyond direct file analysis — the agent may make secondary decisions based on outdated data it encountered earlier in the session.

---

### Q5. fork_session Inherits the Contamination Problem

A developer uses `fork_session` to handle stale context after file modifications. Why is this approach flawed?

- A: `fork_session` is unavailable after file modifications
- B: `fork_session` branches from the existing session including its stale results — the fork inherits the contaminated context
- C: `fork_session` deletes the original session
- D: `fork_session` only works for testing alternative strategies, not for context cleanup

**Answer: B**
`fork_session` creates a copy of the current state, including all stale data. The fork inherits the contaminated context. Fresh sessions with summary injection provide clean baselines for post-modification scenarios.

---

### Q6. Persistent Case Facts Block for Precise Values

A customer support agent uses progressive summarization. Customers reference specific amounts stated 20+ turns ago ("the $247.83 refund I mentioned") but the agent responds with incorrect values — they were condensed to "discussed promotional pricing." Most effective fix?

- A: Increase the summarization threshold from 70% to 85% capacity
- B: Extract transactional facts (amounts, dates, order numbers) into a persistent "case facts" block outside the summarized history
- C: Revise the summarization prompt to explicitly preserve all numerical values verbatim
- D: Store the full conversation externally with on-demand retrieval

**Answer: B**
Extracting transactional facts into a persistent block addresses the root cause: summarization is inherently lossy for precise details. The case facts block is included in every prompt regardless of how many turns are summarized, guaranteeing precise values are never lost.

---

### Q7. Untrimmed Tool Results Accumulating in Context

An order lookup tool returns 42 fields per result. The support agent only needs 5 fields for refunds. After 8 turns, responses become slower and less accurate. What is the root cause?

- A: The model is hitting its maximum output token limit
- B: Untrimmed tool results are accumulating in conversation history, consuming the context budget
- C: The order lookup tool is returning stale data
- D: The model needs higher temperature for long conversations

**Answer: B**
Untrimmed verbose tool outputs accumulate across turns and consume disproportionate context budget. Tool result trimming — extracting only the relevant fields before appending to conversation history — prevents this degradation.

---

### Q8. API Statelessness: Complete History Required

A developer builds a multi-turn support agent but only includes the last 3 messages per API request to save tokens. Users report the agent "forgets" earlier context. Why?

- A: The model's attention cannot handle conversations longer than 3 turns
- B: The Claude API is stateless — each request needs the complete conversation history to reason over it
- C: The system prompt needs explicit instructions to remember earlier turns
- D: A different model with better long-term memory is needed

**Answer: B**
The API has no server-side session state. Omitting earlier messages means the model literally cannot access them — they are not in its context window. Complete conversation history must be passed on every request for the model to reason over prior turns.

---

### Q9. Upstream Structured Output for Downstream Quality

A multi-agent pipeline's upstream research agents produce verbose, narrative outputs. The downstream synthesis agent produces vague summaries without figures or citations. What should change?

- A: Give the synthesis agent a larger context window
- B: Reduce the number of upstream agents
- C: Modify upstream agents to return structured data (claims, sources, figures) instead of verbose reasoning narratives
- D: Add a summarization step between research and synthesis

**Answer: C**
Upstream agent output format is the root cause. Verbose reasoning narratives waste downstream context budget and bury actionable data. Structured outputs with explicit claim-source-figure separation give the synthesis agent what it needs without context waste.

---

### Q10. Tool Results Must Be Appended to History

Why must tool results be appended to the conversation history before sending the next request to Claude?

- A: To reduce API costs by caching previous responses
- B: So Claude can reason about the new information from the tool on the next iteration and decide what to do next
- C: To enable streaming of partial results to the user interface
- D: Because the Messages API rejects requests that do not include complete conversation history

**Answer: B**
The agentic loop depends on the model seeing tool results to reason about next steps. Without appending results to history, the model has no visibility into what tools returned and cannot make informed decisions about whether to call more tools or produce a final response.

---

### Q11. Pipeline Termination Wastes Partial Results

A research pipeline has 5 subagents. Subagent 3 fails with a timeout. The system terminates the entire pipeline. What is the primary cost of this approach?

- A: The timeout will not be logged for debugging
- B: The user receives an unhelpful error message
- C: Partial results from the 4 subagents that completed successfully are thrown away
- D: The failed subagent cannot be restarted independently

**Answer: C**
Workflow termination on partial failure wastes all completed work. The correct pattern is graceful degradation: proceed with available results, annotate the output with coverage gaps, and let downstream consumers understand what was and wasn't successfully retrieved.

---

### Q12. Synthesis Without Source Metadata

A synthesis agent produces unsourced claims. The web search and document analysis subagents work correctly. What is the most likely root cause?

- A: The synthesis agent's prompt lacks citation instructions
- B: The coordinator passes content without structured metadata (source URLs, document names, publication dates)
- C: The web search agent needs a different output format
- D: The synthesis agent needs direct web search tool access

**Answer: B**
Context passing must include structured data separating content from metadata. Without source URLs and document names in the data passed to the synthesis agent, it has no attribution information to include — instructions alone cannot create citations for data that was never provided.

---

### Q13. Parallel Subagent Spawning

A coordinator needs web search and document analysis for independent research tasks. What is the most efficient spawning approach?

- A: Sequential invocation — web search first, then document analysis using its results
- B: Emit multiple `Task` tool calls in a single coordinator response for parallel execution
- C: Create a shared message queue that both subagents read from
- D: Invoke both with identical prompts for cross-verification

**Answer: B**
Parallel spawning via multiple `Task` calls in one response reduces wall-clock time versus sequential invocation across separate turns. Independent tasks with no data dependency between them should always run in parallel.

---

### Q14. Goal-Oriented vs Procedural Subagent Prompts

Which approach produces better subagent performance?

- A: Detailed step-by-step procedural instructions telling the subagent exactly what to do at each step
- B: Specify research goals and quality criteria, allowing the subagent to adapt its approach
- C: Include the coordinator's full conversation history in the subagent prompt
- D: Keep the prompt minimal to avoid overwhelming the subagent

**Answer: B**
Goal-oriented prompts enable subagent adaptability. Specifying what to achieve and quality criteria lets subagents adjust when encountering unexpected situations. Rigid procedural instructions break when the environment doesn't match the prescribed steps.

---

### Q15. Iteration Cap as Safety Net, Not Primary Stopping Mechanism

An agent completes simple tasks correctly but enters an infinite loop on complex queries. A developer's fix is to add an iteration cap of 10. What is wrong with this as a solution?

- A: The iteration cap is too low — it should be at least 50 for complex queries
- B: Iteration caps are acceptable as a safety net but should not be the primary stopping mechanism; investigate why `stop_reason` isn't being checked correctly
- C: The agent needs more tools to handle complex queries, not an iteration cap
- D: Iteration caps only work with synchronous APIs, not streaming responses

**Answer: B**
The correct primary termination mechanism is checking `stop_reason`: continue on `"tool_use"`, stop on `"end_turn"`. An iteration cap is a reasonable safety net against infinite loops but should not be the primary control. Relying on it means the agent will cut off valid long tasks at the cap limit.
