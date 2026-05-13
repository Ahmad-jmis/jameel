---
name: prompt-engineering
description: Techniques for writing effective Claude prompts — role assignment, chain of thought, few-shot examples, XML structuring, and instruction clarity. Use when a Claude response is low quality, inconsistent, or off-target, when designing system prompts for an agent or application, or when optimizing prompts for reliability and cost.
---

# Prompt Engineering for Claude

## Fundamental Principles

1. **Be specific about format** — Claude matches the format of your request. Ask for bullet points, you get bullet points.
2. **Show before tell** — A single example beats three paragraphs of instructions.
3. **Separate concerns with XML** — Use tags to clearly delineate context, instructions, and input.
4. **Put instructions last** — Claude pays more attention to instructions near the end of the prompt.
5. **Tell Claude what TO do**, not just what not to do.

## System Prompt Structure

```
You are [role with relevant expertise].

Your task is to [primary objective].

Rules:
- [Constraint 1]
- [Constraint 2]

Output format: [Exact format description]
```

Keep system prompts focused. One role, one primary objective. Split complex tasks across multiple calls or agents.

## XML Structuring

Use XML tags to separate distinct content types — Claude is trained to recognize them:

```
<document>
  {{PASTE_DOCUMENT_HERE}}
</document>

<instructions>
Summarize the document above in 3 bullet points. Focus on action items.
</instructions>
```

Common tags: `<context>`, `<document>`, `<examples>`, `<instructions>`, `<constraints>`, `<output_format>`, `<user_input>`

## Chain of Thought

Ask Claude to reason before answering. Dramatically improves accuracy on logic, math, and multi-step tasks:

```
Think through this step by step before giving your final answer.
```

Or for more control:

```
Before answering, use <thinking> tags to work through the problem. 
Then provide your answer in <answer> tags.
```

With extended thinking enabled on Opus, this happens natively at the model level.

## Few-Shot Examples

One good example is worth more than detailed instructions. Format:

```
Convert the user's request to a structured JSON object.

Example:
User: "Schedule a meeting with John tomorrow at 3pm"
Output: {"action": "schedule", "attendee": "John", "time": "tomorrow 3pm", "type": "meeting"}

Now convert this:
User: "{{USER_INPUT}}"
```

Rules for good examples:
- Use realistic, representative inputs
- Cover edge cases if they're common
- Keep examples varied — don't repeat the same pattern
- 2–5 examples is usually optimal; more rarely helps

## Role Assignment

Assigning a role shifts Claude's defaults toward domain expertise:

```
You are a senior security engineer specializing in application security reviews.
```

Effective roles include the seniority level + specific domain. Avoid vague roles like "helpful assistant".

## Instruction Clarity Anti-Patterns

| Weak | Strong |
|------|--------|
| "Be concise" | "Answer in 2 sentences or fewer" |
| "Don't be verbose" | "Output only the code block, no explanation" |
| "Be professional" | "Use formal English, no contractions" |
| "Handle errors" | "If the input is invalid, return `{\"error\": \"<reason>\"}`" |
| "Think carefully" | "Before answering, list all assumptions you're making" |

## Output Format Control

For structured output, be explicit:

```
Return your answer as valid JSON matching this schema:
{
  "summary": "string",
  "sentiment": "positive" | "negative" | "neutral",
  "confidence": number between 0 and 1
}

Return ONLY the JSON. No explanation, no markdown fences.
```

For code:

```
Return only the Python function. No imports (I'll add them), no docstring, no main block.
```

## Prompt Debugging Checklist

When a prompt isn't working:
- [ ] Is the instruction specific enough? (Replace vague adjectives with measurable criteria)
- [ ] Is there an example? (Add one)
- [ ] Is context separated from instructions? (Use XML tags)
- [ ] Are instructions at the end? (Move them)
- [ ] Is Claude doing too much in one call? (Split into steps)
- [ ] Is the model right for the task? (Try Opus for complex reasoning)
- [ ] Is temperature default (1.0)? (Lower for factual tasks, raise for creative)

## Prompt Templates

### Extraction
```
<document>{{DOCUMENT}}</document>

Extract all [target items] from the document above.
Return as a JSON array: ["item1", "item2", ...]
If none found, return [].
```

### Classification
```
Classify the following text into one of these categories: [A, B, C, D].

Text: {{INPUT}}

Return only the category letter. No explanation.
```

### Transformation
```
<input>{{INPUT}}</input>

Rewrite the input above to [transformation goal].
Preserve [what to keep].
Change [what to change].
```

### Analysis
```
<content>{{CONTENT}}</content>

Analyze the content for [specific aspect].
Structure your response as:
1. Summary (1 sentence)
2. Key findings (bullet list)
3. Recommended actions (numbered list)
```
