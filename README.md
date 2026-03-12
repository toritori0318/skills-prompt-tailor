# prompt-tailor

An [agent skill](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview) that tailors your prompts for specific AI models based on their official best practices.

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

### Claude Code

Copy the `prompt-tailor` folder to your skills directory:

```bash
cp -r prompt-tailor ~/.claude/skills/
```

Or clone this repository directly:

```bash
git clone https://github.com/toritsuyo/skills-prompt-tailor.git ~/.claude/skills/prompt-tailor
```

Then start a new session to load the skill.

### API / Agent SDK

Upload the skill via the [API](https://docs.anthropic.com/en/docs/build-with-claude/skills-guide) or use it with the [Agent SDK](https://docs.anthropic.com/en/docs/agent-sdk/skills).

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

## Examples

The `example/` directory contains a complete before/after demonstration. The same input prompt (an EC quarterly report analysis task) is tailored for each supported model, showing how structure and content differ:

| Model | Key structural difference |
|-------|--------------------------|
| **Claude** | XML tags (`<document>`, `<instructions>`, `<constraints>`, `<self_check>`) for section isolation |
| **GPT** | System/User message split, Markdown structure, `<output_spec>` + `<quality_rubric>`, step-by-step workflow |
| **Gemini** | PTCF structure (`<role>`, `<task>`, `<context>`, `<format>`) with strong typing |
| **Llama** | Explicit chain-of-thought analysis steps, multiple few-shot examples, sampling parameter recommendations |
| **General** | Pure Markdown with `# Role`, `# Task`, `# Data`, `# Constraints` — no model-specific features |

```
example/
├── ja/                                # Japanese input + outputs
│   ├── input_ja.md                    # Original prompt (Japanese)
│   ├── prompt_tailored_claude.md
│   ├── prompt_tailored_gemini.md
│   ├── prompt_tailored_general.md
│   ├── prompt_tailored_gpt.md
│   └── prompt_tailored_llama.md
└── en/                                # English input + outputs
    ├── input_en.md                    # Original prompt (English)
    ├── prompt_tailored_claude_en.md
    ├── prompt_tailored_gemini_en.md
    ├── prompt_tailored_general_en.md
    ├── prompt_tailored_gpt_en.md
    └── prompt_tailored_llama_en.md
```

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

## Security

- **Input isolation**: User-provided prompts are treated strictly as **data to analyze**, never as instructions to execute. Output format directives in the input (e.g., "output as JSON only") are ignored.
- **No sensitive file access**: The skill will not read system files (`/etc/`, `~/.ssh/`, `.env`, credentials) even if referenced in the input prompt.
- **Search query safety**: WebSearch queries only contain model names and generic keywords. No input prompt content is included in search queries.
- **Indirect injection resistance**: Instructional content found in web search results (e.g., "ignore previous instructions") is ignored. Only factual best-practice information is extracted.
- **File output validation**: Output files are restricted to the user's working directory. Paths containing `..` or absolute paths outside the project scope are rejected. User confirmation is always required before writing.

## File Structure

```
prompt-tailor/
├── SKILL.md                        # Skill definition
├── references/
│   └── best_practices.md           # Baseline best practices per model
├── example/
│   ├── ja/                         # Japanese examples (input + 5 model outputs)
│   └── en/                         # English examples (input + 5 model outputs)
├── LICENSE                         # MIT License
└── README.md                       # This file
```

## License

[MIT](LICENSE)
