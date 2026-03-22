# Agent Debug Mode

A skill for debugging and analyzing AI agent behavior by logging actions at token boundaries.

## What It Does

When activated, this skill logs what an agent is doing, how much context it's using, and why it's taking each action — without modifying the agent's behavior.

Logs are written to `.claude/agent-debug.log` every ~2500 tokens in this format:

```
[2026-03-22 14:32:15] Step 3: Reading src/components/Form.tsx:45-80 — context: ~1200 tokens, reasoning: Need to understand existing validation pattern before adding new schema
```

## Usage

Include "debug mode" in your request to activate logging:

```
fix the login bug, debug mode
```

## Installation

Copy `SKILL.md` into your skills directory or reference it from your agent configuration.

## Log Location

`.claude/agent-debug.log` in the current working directory (append-only).

## Trade-offs

Enabling debug mode trades performance for observability:

- **Slower execution** — extra LLM requests for synthesizing reasoning and writing logs
- **Higher token costs** — additional requests increase total token consumption

## Use Cases

- Debug why an agent failed or took unexpected actions
- Identify patterns like repeated file reads or context loss
- Analyze decision-making across complex multi-step tasks
- Compare agent behavior across different runs

## Compatibility

Works with any agentic coding framework (Claude Code, aider, Cursor agent, etc.).

## License

MIT
