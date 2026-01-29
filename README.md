
# Socratic LLM Prompt Pack

A compact set of prompts to run structured, Socratic problem-solving sessions with an LLM. Use these to drive clarity, expose assumptions, and make faster progress without premature solutioneering.

## Files

- `system/socratic-system.txt` — Opinionated **system prompt** that enforces structure, tone, and interaction rules. Use when you control the system/developer message.
- `user/user-template.txt` — A **user prompt template** to kick off a session with context placeholders.
- `single/single-prompt.txt` — A **single-message** version for tools that only accept one prompt.
- `json/schema.json` — A **JSON output contract** for programmatic consumption.
- `json/enforcement.txt` — A short **schema-enforcement** instruction to force JSON-only output.
- `examples/few-shot.txt` — A short **few-shot example** to anchor style and expectations.
- `options/variant-tunables.txt` — Optional **system tunables** to tighten behavior.
- `starters/sublime-deeplink-starter.txt` — A **domain starter** tailored to a Sublime session adapter + deep-link resolver.

## When to Use What

- **System Prompt (`system/socratic-system.txt`)**
  - **Use when**: You can set a system/developer prompt (agents, chat backends).
  - **Why**: Strongest control over tone, structure, and questioning discipline.
  - **How**: Paste into system/developer role. Optionally append items from `options/variant-tunables.txt`.

- **User Prompt Template (`user/user-template.txt`)**
  - **Use when**: You want a clean kickoff for a new problem with consistent sections.
  - **How**: Replace placeholders (Domain, Objective, Constraints, etc.). Keep the section list intact.

- **Single Prompt (`single/single-prompt.txt`)**
  - **Use when**: The tool only allows a single prompt (no system role) or you’re in ad-hoc chat.
  - **Tradeoff**: Slightly weaker guardrails than a system prompt.

- **JSON Schema (`json/schema.json`) + Enforcement**
  - **Use when**: You need structured output for automation or UI rendering.
  - **How**: Send `schema.json` as a tool description or instruction and prepend `enforcement.txt` to the user request.

- **Few-Shot Example (`examples/few-shot.txt`)**
  - **Use when**: The model needs a style anchor or you see drift.
  - **How**: Include as an additional example in your system or context window.

- **Variant Tunables (`options/variant-tunables.txt`)**
  - **Use when**: You want stricter behavior (e.g., more hypotheses, risk lens).
  - **How**: Append the desired lines to your system prompt.

- **Domain Starter (`starters/sublime-deeplink-starter.txt`)**
  - **Use when**: Kicking off the Sublime session adapter + deep-link resolver effort.
  - **How**: Paste into a new session, add your current state/evidence, and run.

## Integration Tips

- Keep responses short but complete; prefer bullets over prose.
- End each model reply with a directional question to maintain momentum.
- If context is thin, let the model make **clearly labeled assumptions**, then ask for the **smallest missing info** that changes the path.
- For engineering/analytics tasks, couple the framework with a **measurement plan** under *Criteria*.

## Versioning

- Pack version: 1.0.0
- Maintainer: (you)

