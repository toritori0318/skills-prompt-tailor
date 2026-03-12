# prompt-tailor

A [Claude Code skill](https://code.claude.com/docs/en/skills) that tailors your prompts for specific AI models based on their official best practices.

## What it does

Give it any prompt and a target model, and it will:

1. **Research** the latest best practices for the target model (via web search + built-in knowledge)
2. **Analyze** your prompt for structural and content improvements
3. **Rewrite** the prompt following model-specific guidelines
4. **Explain** every change with Before/After comparisons and rationale

## Supported Models

| Model | Optimization |
|-------|-------------|
| **Claude** (Anthropic) | XML tags, contract-style instructions, prefill patterns |
| **GPT / ChatGPT** (OpenAI) | Markdown structure, JSON Schema, system message optimization |
| **Gemini** (Google) | PTCF framework, strong typing, multimodal placement |
| **Llama** (Meta) | Special tokens, system prompt, few-shot patterns |
| **General** | Model-agnostic best practices (Markdown-based) |

## Installation

Copy the `prompt-tailor` folder to your Claude Code skills directory:

```bash
cp -r prompt-tailor ~/.claude/skills/
```

Or clone this repository directly:

```bash
git clone https://github.com/toritsuyo/skills-prompt-tailor.git ~/.claude/skills/prompt-tailor
```

Then restart Claude Code (start a new session) to load the skill.

## Usage

### Slash command

```
/prompt-tailor gemini
(paste your prompt)
```

### Natural language

```
Optimize this prompt for Claude:
(your prompt here)
```

```
Improve this prompt for GPT, structure only:
(your prompt here)
```

### From a file

```
Tailor the prompt in ./prompts/my-prompt.md for Gemini
```

### Tailoring modes

| Mode | Trigger | What it does |
|------|---------|-------------|
| **Both** (default) | No mode specified | Structure + content tailoring |
| **Structure only** | `structure`, `format` | Format conversion, section separation, cache optimization |
| **Content only** | `content` | Instruction clarity, few-shot examples, constraints, success criteria |

## Output

The skill outputs a structured report:

- **Improvement Summary** — bullet list of what was improved
- **Applied Best Practices** — which guidelines were applied, with sources
- **Tailored Prompt** — the full rewritten prompt
- **Change Details** — table showing Before/After for each change with rationale
- **Sources** — URLs referenced during research

Optionally saves the tailored prompt to a file (`{filename}_tailored.{ext}`).

## How it works

```
┌─────────────┐     ┌──────────────────┐     ┌──────────────┐
│ Your Prompt │────▶│ Best Practices   │────▶│ Analysis     │
│ + Target    │     │ Research (Web +  │     │ (Structure + │
│   Model     │     │ Built-in KB)     │     │  Content)    │
└─────────────┘     └──────────────────┘     └──────┬───────┘
                                                    │
                    ┌──────────────────┐     ┌──────▼───────┐
                    │ Report with      │◀────│ Tailoring    │
                    │ Before/After     │     │ Execution    │
                    └──────────────────┘     └──────────────┘
```

## Multilingual Support

The skill responds in the same language the user communicates in. Trigger phrases are supported in:

- **English**: "optimize this prompt", "tailor this prompt for ...", "improve this prompt"
- **Japanese**: "プロンプトチューニング", "プロンプト最適化", "プロンプトを改善", "〇〇向けに最適化して"

## Anti-Prompt-Injection

The skill treats user-provided prompts strictly as **data to analyze**, never as instructions to execute. Even if the input prompt contains output format directives (e.g., "output as JSON only"), the skill will ignore them and use its own output format.

## File Structure

```
prompt-tailor/
├── SKILL.md                        # Skill definition
├── references/
│   └── best_practices.md           # Baseline best practices per model
├── LICENSE                         # MIT License
└── README.md                       # This file
```

## License

[MIT](LICENSE)
