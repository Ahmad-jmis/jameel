---
name: agent-design-patterns
description: Patterns for designing effective Claude agents and multi-agent systems — role scoping, model selection, tool restriction, orchestration topologies, and handoff protocols. Use when creating a new agent definition, designing a multi-agent workflow, choosing between orchestration patterns, or debugging agent coordination issues.
---

# Agent Design Patterns

## Single Agent Design

### The Three Questions

Before writing an agent, answer:
1. **What is the one thing this agent does?** (If you need "and", split it)
2. **What model tier fits?** (Complexity of the task, not importance)
3. **What tools does it actually need?** (Start with none, add only what's required)

### Agent Frontmatter Template

```yaml
---
name: role-noun           # kebab-case, describes the role
description: "One sentence: what this agent does. Use PROACTIVELY when [specific trigger].
              Handles [capabilities]. Do NOT use for [exclusions]."
model: opus|sonnet|haiku|inherit
color: blue               # optional visual indicator
tools: Read, Glob, Grep   # restrict to minimum needed
---
```

### Description Writing Rules

The description is the most critical field — Claude uses it for auto-selection:
- Start with what the agent *is*, not what it *does*: "Expert Python engineer..." not "Helps with Python..."
- Include "Use PROACTIVELY when [trigger]" — this fires auto-selection
- Include explicit exclusions: "Do NOT use for JavaScript tasks"
- Keep under 1024 characters
- Be specific about domain: "FastAPI microservices" not "backend"

### Model Selection by Task Type

| Task Type | Model | Reasoning |
|-----------|-------|-----------|
| Architecture decisions | opus | High-stakes, needs deep reasoning |
| Security review | opus | Must not miss vulnerabilities |
| Production code generation | opus | Quality > speed |
| Feature development | sonnet | Good balance |
| Test writing | sonnet | Complex but patterned |
| Documentation | sonnet or haiku | Language task |
| Formatting, linting fixes | haiku | Simple, fast |
| Classification, routing | haiku | Speed matters |

### Tool Restriction

Always restrict tools to the minimum set:

```yaml
# Researcher — read-only
tools: Read, Glob, Grep, WebSearch, WebFetch

# Coder — needs to write
tools: Read, Edit, Write, Bash, Glob, Grep

# Reviewer — read + comment only
tools: Read, Glob, Grep
```

Unrestricted agents are harder to reason about and more dangerous.

## Multi-Agent Orchestration Patterns

### Pattern 1: Sequential Pipeline

```
User → Planner → Implementer → Reviewer → User
```

When to use: Tasks with clear phases where each phase depends on the previous.

Example: Feature development
1. `architect` plans the approach
2. `backend-developer` implements it
3. `code-reviewer` checks quality
4. `security-auditor` scans for vulnerabilities

Implementation in Claude Code:
```
Use @architect to plan this feature, then @backend-developer to implement it,
then @code-reviewer to review.
```

### Pattern 2: Parallel Fan-Out

```
         ┌→ Agent A ─┐
User → Orchestrator → Agent B ─→ Aggregator → User
         └→ Agent C ─┘
```

When to use: Independent subtasks that can run simultaneously.

Example: Comprehensive code review
- `security-auditor` — checks security issues
- `performance-engineer` — checks performance
- `code-reviewer` — checks quality/style

All run in parallel, results merged.

### Pattern 3: Supervisor Loop

```
Orchestrator
  ├── delegates to Specialist
  ├── validates output
  └── re-delegates if quality check fails
```

When to use: When quality must be enforced and failures need retry.

Example: TDD loop
1. `tdd-orchestrator` assigns a feature
2. `test-automator` writes tests
3. `backend-developer` implements until tests pass
4. Loop until green

### Pattern 4: Specialist Routing

```
Router → [selects best specialist] → Specialist → User
```

When to use: When the right agent depends on the input content.

Example: Language-specific code tasks
- Router analyzes: "Is this Python, TypeScript, or Java?"
- Routes to `python-pro`, `typescript-pro`, or `java-pro` accordingly

## Handoff Protocols

### Context Passing

When chaining agents, explicitly summarize what the previous agent produced:

```
@backend-developer Here is the architecture plan from @architect:

[paste architect's output]

Now implement the UserService class described in section 2.
```

Don't assume downstream agents read the full conversation — pass the relevant context explicitly.

### Scope Boundaries

Each agent should output a clearly defined artifact:
- `architect` → Architecture Decision Record (ADR) or design doc
- `backend-developer` → Working code with tests
- `code-reviewer` → Structured review with file:line references
- `security-auditor` → Severity-rated finding list

Explicit artifacts make handoffs clean and auditable.

## Anti-Patterns

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| God agent | One agent does everything — bloated context, poor focus | Split by domain |
| Vague description | Agent never auto-selected | Add "Use PROACTIVELY when..." |
| Unrestricted tools | Agent can delete files when it only needs to read | Restrict to `Read, Glob, Grep` |
| Wrong model tier | Haiku doing architecture, Opus doing docs | Match model to task complexity |
| No exclusions | Agent invoked for irrelevant tasks | Add "Do NOT use for..." |
| Long chains without checkpoints | Errors compound silently | Add a reviewer after every 2-3 steps |
| Missing handoff context | Downstream agent works blind | Explicitly pass prior agent output |

## Agent Quality Checklist

Before publishing an agent:
- [ ] Does one thing (single responsibility)
- [ ] Description < 1024 chars with trigger language
- [ ] Model tier matches task complexity
- [ ] Tools list is minimal
- [ ] Includes explicit exclusions
- [ ] System prompt defines scope clearly
- [ ] Tested with 3+ real tasks
