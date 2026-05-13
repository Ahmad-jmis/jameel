# Claude AI Learning Path & Development Guide

A structured curriculum for mastering Claude Code, the Claude Agent SDK, and building production AI systems using the 81-plugin library in this repo.

---

## Phase 1 — Foundations (Week 1–2)

### 1.1 Claude Code CLI

**Goal:** Fluent with daily Claude Code usage.

| Topic | Resource |
|-------|----------|
| Installation & auth | `claude --help`, `claude doctor` |
| Interactive vs non-interactive modes | `claude -p "..."` vs `claude` REPL |
| Slash commands | `/help`, `/clear`, `/compact`, `/model` |
| Permissions & safety | `--allowedTools`, `--dangerouslySkipPermissions` |
| Project setup | `CLAUDE.md` — what goes in it and why |
| Git integration | Branch-per-task workflow, commit conventions |

**Exercise:** Set up Claude Code in a new project, write a `CLAUDE.md`, and complete a small coding task end-to-end with Claude.

### 1.2 Understanding Agents

**Goal:** Know when and how to use sub-agents.

Key concepts:
- An **agent** is a Claude instance with a focused system prompt, a specific model tier, and optionally restricted tools
- Agents are defined in `.claude/agents/*.md` (project) or `~/.claude/agents/*.md` (global)
- Claude auto-selects agents based on description matching, or you invoke them explicitly

**Starter agents in this repo to study:**
- `backend-architect.md` — Tier 1 (Opus), architecture decisions
- `code-reviewer.md` — code quality focus
- `bash-pro.md` — shell scripting specialist
- `ai-engineer.md` — LLM application development

**Exercise:** Read 5 agent `.md` files. Understand how `description:` triggers auto-selection. Invoke one explicitly with `@agent-name`.

### 1.3 Understanding Skills

**Goal:** Know how skills extend agent capabilities.

Key concepts:
- A **skill** is a reusable knowledge module loaded into a session
- Lives at `skills/<name>/SKILL.md` with optional `references/` and `assets/`
- Skills use progressive disclosure: frontmatter → instructions → resources (on demand)
- Descriptions must be under 1024 characters and include "Use when…" trigger language

**Starter skills to study:**
- `plugins/backend-development/skills/api-design-principles/SKILL.md`
- `plugins/python-development/skills/` (any)
- `plugins/security-scanning/skills/` (any)

**Exercise:** Read 3 SKILL.md files. Note the frontmatter pattern. Note how references are kept separate to save tokens.

---

## Phase 2 — Intermediate (Week 3–4)

### 2.1 Plugin Architecture

**Goal:** Understand the plugin system and install plugins selectively.

Each plugin in `plugins/` contains:
```
<plugin-name>/
├── .claude-plugin/plugin.json   # manifest
├── agents/                      # focused AI agents
├── commands/                    # slash commands
└── skills/<name>/SKILL.md       # reusable knowledge
```

**Plugin categories to explore first:**
1. `developer-essentials` — core dev workflow
2. `backend-development` — APIs, architecture, TDD
3. `python-development` — Python-specific expertise
4. `security-scanning` — security audits and threat modeling
5. `debugging-toolkit` — error diagnosis and debugging
6. `code-refactoring` — quality improvement

**Exercise:** Pick 3 plugins. Read their `plugin.json`, all agent files, and 2 skill files each. Map what each agent is for and when you'd invoke it.

### 2.2 Model Tier Strategy

**Goal:** Know which model to use for each task type.

| Tier | Model | Use For |
|------|-------|---------|
| 1 | Opus 4.7 | Architecture decisions, security review, production coding, complex reasoning |
| 2 | Sonnet 4.6 | Complex tasks, feature development, debugging |
| 3 | Haiku 4.5 | Fast operations, docs, SEO, simple scripts |
| inherit | (user's choice) | Let the human decide |

Agents in this repo are pre-assigned to tiers. Study the pattern:
- `backend-architect.md` → `model: opus`
- `code-reviewer.md` → `model: opus` or `sonnet`
- `api-documenter.md` → `model: sonnet`
- `bash-pro.md` → `model: haiku`

### 2.3 Multi-Agent Orchestration

**Goal:** Compose agents into pipelines.

Study these plugins:
- `agent-orchestration` — orchestrator patterns
- `agent-teams` — parallel multi-agent workflows
- `conductor` — context-driven development orchestration

Key patterns:
1. **Sequential** — Agent A → Agent B → Agent C
2. **Parallel** — Agent A and B run simultaneously, results merged
3. **Supervisor** — Orchestrator agent delegates to specialist agents
4. **Review loop** — Implementer → Reviewer → Implementer (until approved)

**Exercise:** Use the `conductor` plugin to run a multi-agent feature development flow on a sample project.

---

## Phase 3 — Advanced (Week 5–6)

### 3.1 Building Custom Agents

**Goal:** Author your own production-quality agents.

Agent frontmatter template:
```yaml
---
name: your-agent-name
description: "What this agent does. Use PROACTIVELY when [specific trigger]. Handles [capabilities]. Do NOT use for [exclusions]."
model: opus|sonnet|haiku|inherit
color: blue|green|red|yellow|cyan|magenta
tools: Read, Edit, Bash, Glob, Grep
---

# System Prompt

[Comprehensive instructions for the agent...]
```

Quality checklist:
- [ ] Description < 1024 chars, includes trigger language
- [ ] Model tier matches task complexity
- [ ] Tools list is minimal (principle of least privilege)
- [ ] System prompt defines scope clearly — what to do AND what NOT to do
- [ ] Tested with real tasks before publishing

### 3.2 Building Custom Skills

**Goal:** Author modular, reusable skills.

Skill structure:
```
skills/your-skill/
├── SKILL.md              # frontmatter + core instructions (< 800 lines ideally)
├── references/
│   └── advanced-topic.md # loaded only when needed
└── assets/
    └── template.py       # reusable code templates
```

Quality checklist (from PluginEval framework):
- [ ] `triggering_accuracy`: Clear "Use when…" in description (25% of score)
- [ ] `orchestration_fitness`: Works well with relevant agents (20%)
- [ ] `output_quality`: Concrete, actionable instructions (15%)
- [ ] `scope_calibration`: Not too broad, not too narrow (12%)
- [ ] `progressive_disclosure`: References separate from core (10%)
- [ ] `token_efficiency`: No bloat, no repetition (6%)
- [ ] No anti-patterns: OVER_CONSTRAINED, MISSING_TRIGGER, BLOATED_SKILL

Run the PluginEval scorer:
```bash
cd plugins/plugin-eval
uv run plugin-eval score path/to/your/skill --depth standard
```

### 3.3 Building Custom Plugins

**Goal:** Package agents + skills + commands into a publishable plugin.

Steps:
1. Create `plugins/your-plugin/`
2. Add `.claude-plugin/plugin.json` (`{"name": "your-plugin"}`)
3. Add `agents/*.md`, `commands/*.md`, `skills/<name>/SKILL.md`
4. Register in `.claude-plugin/marketplace.json`
5. Run PluginEval certification: `uv run plugin-eval certify path/to/your/skill`

Naming conventions:
- Plugin names: `lowercase-hyphen-separated`
- Agent names: `role-noun` (e.g., `backend-architect`, `ml-engineer`)
- Skill names: `topic-noun-phrase` (e.g., `api-design-principles`)
- Command names: `action-noun` (e.g., `feature-development`, `performance-optimization`)

---

## Phase 4 — Production & Specialization (Week 7–8)

### 4.1 Domain Deep Dives

Pick 2–3 domains and go deep:

**Backend & APIs**
- `backend-development` plugin — 8 agents, architecture patterns
- `api-scaffolding` plugin — REST/GraphQL generation
- `api-testing-observability` plugin — contract testing, observability
- `database-design` + `database-migrations` + `database-cloud-optimization`

**Security**
- `security-scanning` plugin — auditor + threat modeling agents
- `backend-api-security` plugin — API security hardening

**Machine Learning / AI**
- `machine-learning-ops` plugin — data scientist + MLOps + ML engineer
- `llm-application-dev` plugin — building LLM apps with Claude API
- `data-engineering` + `data-validation-suite`

**Frontend**
- `frontend-mobile-development` plugin
- `ui-design` plugin
- `accessibility-compliance` plugin

**DevOps**
- `cicd-automation` plugin
- `cloud-infrastructure` plugin
- `deployment-strategies` + `deployment-validation`
- `kubernetes` (if present)

**Specialized**
- `blockchain-web3` — smart contracts and DeFi
- `arm-cortex-microcontrollers` — embedded systems
- `quantitative-analysis` — trading and financial modeling

### 4.2 PluginEval Mastery

Run the full evaluation pipeline on your custom work:

```bash
# Layer 1: Static analysis (instant, free)
uv run plugin-eval score path/to/skill --depth quick

# Layer 2: LLM judge (Haiku + Sonnet, ~30s)
uv run plugin-eval score path/to/skill --depth standard

# Layer 3: Monte Carlo reliability (~2-5 min)
uv run plugin-eval certify path/to/skill

# Compare two implementations
uv run plugin-eval compare path/to/skill-v1 path/to/skill-v2

# Rank your full plugin library
uv run plugin-eval init plugins/
```

Target badge levels: Bronze (≥60) → Silver (≥70) → Gold (≥80) → Platinum (≥90)

### 4.3 Claude API & SDK Integration

For building applications that use Claude programmatically:

```python
import anthropic

client = anthropic.Anthropic()

# Always use prompt caching for repeated context
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=4096,
    system=[
        {
            "type": "text",
            "text": "Your long system prompt here...",
            "cache_control": {"type": "ephemeral"}  # cache it
        }
    ],
    messages=[{"role": "user", "content": "Your task"}]
)
```

Key API patterns to master:
- Prompt caching (`cache_control: ephemeral`) — reduces cost on repeated prompts
- Tool use — give Claude functions to call
- Extended thinking — Opus 4.7 reasoning
- Batch API — async processing of many requests
- Streaming — real-time response output

Study the `llm-application-dev` plugin for production LLM app patterns.

---

## Learning Resources

| Resource | Location |
|----------|----------|
| Plugin catalog | `docs/plugins.md` |
| Agent reference | `docs/agents.md` |
| Skills reference | `docs/agent-skills.md` |
| Usage guide | `docs/usage.md` |
| Architecture principles | `docs/architecture.md` |
| PluginEval docs | `docs/plugin-eval.md` |
| All agents (126) | `.claude/agents/` |
| All plugins (81) | `plugins/` |
| All skills (154) | scattered across `plugins/*/skills/` |

---

## Weekly Checkpoints

| Week | Milestone |
|------|-----------|
| 1 | Claude Code set up, 5 agents studied, first task completed end-to-end |
| 2 | Can explain agent vs skill vs command; invoked 3 agents explicitly |
| 3 | Explored 6+ plugins; understand model tier selection |
| 4 | Ran a multi-agent orchestration flow with 2+ agents |
| 5 | Published a custom agent with Gold badge (≥80 PluginEval score) |
| 6 | Published a custom skill with at least Silver badge (≥70) |
| 7 | Completed a domain deep dive — built a production workflow |
| 8 | Built a full plugin (agent + skill + command) with Platinum (≥90) |

---

## Quick-Start Commands

```bash
# See all available agents
ls .claude/agents/

# See all plugins
ls plugins/

# Find all skills
find plugins -name "SKILL.md" | sort

# Count everything
echo "Agents:  $(ls .claude/agents/ | wc -l)"
echo "Plugins: $(ls plugins/ | wc -l)"
echo "Skills:  $(find plugins -name 'SKILL.md' | wc -l)"

# Evaluate a skill
cd plugins/plugin-eval && uv run plugin-eval score ../backend-development/skills/api-design-principles --depth quick
```
