---
name: skill-authoring
description: How to write high-quality Claude Code skills (SKILL.md files) — frontmatter conventions, instruction structure, progressive disclosure with references/assets, and PluginEval scoring. Use when creating a new skill, improving an existing skill's quality score, or learning the SKILL.md format.
---

# Skill Authoring

A skill is a reusable knowledge module that Claude loads into context when relevant. Good skills are focused, scannable, and load only what's needed.

## File Structure

```
skills/your-skill-name/
├── SKILL.md              # Required — frontmatter + core content
├── references/           # Optional — deep-dive documents loaded on demand
│   ├── advanced-topic.md
│   └── edge-cases.md
└── assets/               # Optional — reusable templates and code
    ├── template.py
    └── config-example.yaml
```

## SKILL.md Format

```markdown
---
name: skill-name-kebab-case
description: "One to three sentences. What this skill teaches. Use when [specific trigger conditions]. Do NOT use for [exclusions if needed]."
---

# Skill Title

[One paragraph intro — what this skill covers and why it matters]

## When to Use This Skill
- [Concrete trigger 1]
- [Concrete trigger 2]
- [Concrete trigger 3]

## Core Concepts

### Concept 1
[Explanation with code example]

### Concept 2
[Explanation with code example]

## Patterns

### Pattern 1: [Name]
[When to use + code]

### Pattern 2: [Name]
[When to use + code]

## Quick Reference
[Cheat sheet or decision table]

## Anti-Patterns
| Problem | Fix |
|---------|-----|
| [Issue] | [Solution] |
```

## Frontmatter Rules

### `name`
- Lowercase, hyphen-separated
- Should match the directory name
- Describes the topic, not the action: `api-design-principles` not `design-apis`

### `description`
- **Under 1024 characters** — hard limit
- Must include "Use when…" trigger language — this drives discoverability
- Specific beats general: `"Use when designing REST endpoints or reviewing GraphQL schemas"` not `"Use when doing API work"`
- Include exclusions if the scope is easily confused: `"Do NOT use for gRPC or message queue design"`

## Writing Good Instructions

### Principle: Actionable Over Conceptual

```markdown
# Weak
Use proper error handling in your Python code.

# Strong
Raise specific exceptions, never bare `except:`. Log at ERROR level with stack trace.
Use custom exception classes for domain errors. Example:

class UserNotFoundError(ValueError):
    def __init__(self, user_id: int):
        super().__init__(f"User {user_id} not found")
```

### Principle: Show, Don't Just Tell

Every instruction should be accompanied by a concrete example. Code examples are 10x more useful than prose descriptions.

### Principle: One Concept Per Section

If a section heading could be split into two headings, split it. Readers scan — dense mixed sections are skipped.

### Principle: Decision Tables Over Paragraphs

```markdown
# Weak (paragraph)
When you need to choose between a list and a set, consider whether you need
ordering, whether duplicates are possible, and whether you'll be doing membership
tests frequently...

# Strong (table)
| Need | Use |
|------|-----|
| Ordered, duplicates allowed | `list` |
| Unordered, unique items | `set` |
| Fast membership test | `set` |
| Key-value pairs | `dict` |
```

## Progressive Disclosure

Keep SKILL.md under 400 lines for fast loading. Move detailed content to `references/`:

```markdown
# In SKILL.md — core pattern only
See [advanced patterns](references/advanced-patterns.md) for distributed saga compensation.

# In references/advanced-patterns.md — full detail
```

Move reusable code to `assets/`:
```markdown
Use the [FastAPI template](assets/fastapi-template.py) as your starting point.
```

References and assets are loaded only when explicitly requested — they don't consume tokens by default.

## PluginEval Scoring

The 10 evaluation dimensions and how to score well on each:

| Dimension | Weight | How to Score Well |
|-----------|--------|-------------------|
| `triggering_accuracy` | 25% | Precise "Use when…" in description, not vague |
| `orchestration_fitness` | 20% | Content works naturally with relevant agents |
| `output_quality` | 15% | Instructions produce correct, complete outputs |
| `scope_calibration` | 12% | Not too broad ("everything Python") or narrow (one function) |
| `progressive_disclosure` | 10% | Core in SKILL.md, details in references/ |
| `token_efficiency` | 6% | No repetition, no filler prose |
| `robustness` | 5% | Covers edge cases and failure modes |
| `structural_completeness` | 3% | Has all required sections |
| `code_template_quality` | 2% | Code examples run correctly |
| `ecosystem_coherence` | 2% | Consistent with related skills in the plugin |

## Anti-Patterns (Automatic Score Deductions)

| Anti-Pattern | Definition | Fix |
|-------------|------------|-----|
| `OVER_CONSTRAINED` | More than 15 MUST/ALWAYS/NEVER | Use "prefer", "typically", "by default" |
| `EMPTY_DESCRIPTION` | Description < 20 characters | Write a real description |
| `MISSING_TRIGGER` | No "Use when…" in description | Add explicit trigger conditions |
| `BLOATED_SKILL` | > 800 lines with no references/ | Move deep content to references/ |
| `ORPHAN_REFERENCE` | Link points to nonexistent file | Fix the path or create the file |
| `DEAD_CROSS_REF` | References another skill that doesn't exist | Fix or remove the cross-reference |

## Evaluation Commands

```bash
# Quick static check (instant)
cd plugins/plugin-eval
uv run plugin-eval score ../claude-mastery/skills/your-skill --depth quick

# LLM judge (~30s)
uv run plugin-eval score ../claude-mastery/skills/your-skill --depth standard

# Full certification
uv run plugin-eval certify ../claude-mastery/skills/your-skill

# Compare two versions
uv run plugin-eval compare ../skills/v1 ../skills/v2
```

Target: Silver (70) minimum, Gold (80) before publishing, Platinum (90) for flagship skills.

## Authoring Checklist

- [ ] `name` is lowercase-hyphen-case matching directory name
- [ ] `description` is under 1024 characters
- [ ] `description` includes "Use when..." trigger language
- [ ] Core content under 400 lines
- [ ] Every instruction has a code example
- [ ] Decision tables used where choices exist
- [ ] References/ used for deep-dive content
- [ ] Assets/ used for reusable templates
- [ ] No OVER_CONSTRAINED anti-patterns (< 15 MUST/ALWAYS/NEVER)
- [ ] Evaluated with PluginEval at `--depth standard`
- [ ] Score is Silver (70) or above
