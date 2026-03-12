# Model-Specific Prompt Engineering Best Practices (Baseline Reference)

This file provides baseline knowledge for prompt tuning. Always supplement with WebSearch for the latest best practices, as models and recommendations evolve rapidly.

---

## Claude (Anthropic)

**Official Source**: https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview

### Structure
- Use **XML tags** (`<instructions>`, `<context>`, `<example>`, `<input>`, `<output>`) to separate sections — Claude is specifically trained to parse XML
- Wrap few-shot examples in `<example>` tags (3-5 examples for best results)
- Multiple documents: wrap each in `<document>` with `<source>` metadata subtags
- Place detailed instructions in user messages, not system messages
- Use system message only for high-level role/persona setting

### Content
- Be specific and direct; Claude follows explicit constraints well
- Use "contract-style" instructions: define success criteria, output format, constraints
- Chain-of-thought: ask Claude to think step by step inside `<thinking>` tags
- Prefill assistant response to steer output format
- Use role prompting in system prompt for tone and behavior focus

### Caching
- Static content (system instructions, few-shot examples, tool definitions) first
- Variable content (user messages, query-specific data) last

---

## GPT / ChatGPT (OpenAI)

**Official Source**: https://developers.openai.com/api/docs/guides/prompt-engineering/

### Structure
- Use **Markdown** formatting (headers, bullet points, numbered lists) for structure
- Use **JSON Schema** for structured output (Structured Outputs feature)
- Delimiters: triple quotes, XML tags, or section titles to separate sections
- System message is highly effective for role/behavior setting in GPT models

### Content
- Six core strategies: (1) clear instructions, (2) reference text, (3) task decomposition, (4) thinking time, (5) external tools, (6) systematic testing
- Be explicit about format, length, style, tone
- Few-shot examples are effective; 1-3 examples usually sufficient
- For reasoning models (o1/o3/o4): do NOT add "think step by step" — it's built in; focus on clear problem statement and desired output
- Specify persona in system message

### Caching
- Same principle: static content first, variable content last

---

## Gemini (Google)

**Official Source**: https://ai.google.dev/gemini-api/docs/prompting-strategies

### Structure
- Use **PTCF framework**: Persona → Task → Context → Format
- Markdown and tags both work; Markdown tends to be preferred
- JSON Schema for structured outputs (high retrieval accuracy ~99%)
- Strong typing: use specific types (integer, string, enum) in schemas
- Label inputs explicitly, especially for multimodal prompts

### Content
- Be precise and direct; state goal concisely
- Few-shot: ensure consistent structure/formatting across all examples (XML tags, whitespace, newlines, example splitters)
- Include explicit verification steps for accuracy-critical tasks
- For Gemini 3+: direct instruction works well; avoid over-prompting
- Multimodal: place media before text references to it

### Caching
- Context caching available for repeated content; static content first

---

## Llama (Meta)

**Official Source**: https://llama.meta.com/docs/

### Structure
- Use special tokens: `<|begin_of_text|>`, `<|start_header_id|>system<|end_header_id|>`, etc.
- System prompt is effective for persona/behavior
- Markdown formatting works well for readability
- JSON mode available with instruction

### Content
- Explicit, concise instructions work best
- Few-shot examples improve consistency significantly
- Chain-of-thought prompting is effective
- Smaller models benefit more from structured prompts and examples
- Temperature and top_p tuning often needed alongside prompt tuning

---

## General (Model-Agnostic)

**Key Sources**:
- https://www.promptingguide.ai/ (DAIR.ai)
- https://www.lakera.ai/blog/prompt-engineering-guide

### Universal Principles
1. **Clarity**: Be specific, unambiguous, and direct
2. **Structure**: Separate instruction, context, input, and output format
3. **Examples**: Provide 1-5 few-shot examples with consistent formatting
4. **Output specification**: Define format, length, tone, required sections
5. **Constraints**: State scope, assumptions, exclusions explicitly
6. **Verification**: Include success criteria or evaluation rubric
7. **Decomposition**: Break complex tasks into subtasks
8. **Iteration**: Test and refine systematically

### Structural Format Preference by Model
| Model   | Preferred Format       |
|---------|----------------------|
| Claude  | XML tags             |
| GPT     | Markdown / JSON      |
| Gemini  | PTCF / Markdown      |
| Llama   | Special tokens / Markdown |
| General | Markdown (safest)    |
