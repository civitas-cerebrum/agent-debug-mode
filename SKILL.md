---
name: agent-debug-mode
description: "Logs agentic actions for analysis purposes. Use this skill when you want to debug or understand agent behavior. Logs are written to .claude/agent-debug.log in the current working directory every ~2500 tokens. Trigger by including 'debug mode' in your request. Logs include: timestamp, step number, action taken, context used, and brief reasoning. This is a separate analysis tool - it doesn't modify behavior."
---

# Agent Debug Mode Skill

This skill logs agentic actions at token boundaries for analysis purposes. It helps identify patterns in agent behavior, understanding, and decision-making by recording actions, context usage, and brief reasoning at periodic checkpoints.

---

## Core Purpose

- **Debugging:** Understand what an agent is doing and why
- **Analysis:** Analyze agent struggles, misunderstanding, or inefficient approaches
- **Observation:** Record agent behavior without modifying it

⚠️ Trade-offs: Speed and Token Consumption

Enabling Debug Mode trades performance for observability. When triggered, warn the user about it upon tringgeringwarn the user about:
Slower Execution: The extra LLM requests required to synthesize reasoning, calculate tokens, and write to the log file add latency.
Higher Token Costs: These additional LLM requests increase total token consumption, leading to higher compute costs on paid APIs.
---

## How It Works

### Trigger

Activate by including "debug mode" in your request. The skill scans for this keyword and enables logging for the current session.

### Token-Based Logging

The skill tracks context usage and writes logs every ~2500 tokens:

**Token increments:**
- ~250 tokens per file read
- ~50 tokens per edit/action

**Log trigger:** Before executing the next major action after context exceeds 2500 tokens

### Log Format

```
[YYYY-MM-DD HH:MM:SS] Step X: [action] — context: ~Y tokens, reasoning: [brief explanation]
```

**Example:**
```
[2026-03-22 14:32:15] Step 3: Reading src/components/Form.tsx:45-80 — context: ~1200 tokens, reasoning: Need to understand existing validation pattern before adding new schema
[2026-03-22 14:32:20] Step 4: Editing Form.tsx to add zod validation — context: ~1350 tokens, reasoning: Adding zod validation matching the pattern from LoginForm.tsx
```

### Log Location

`.claude/agent-debug.log` in the current working directory (append mode, never overwritten)

---

## What Gets Logged

Every log entry includes:
- **Timestamp:** When the action occurred
- **Step number:** Sequence in the current task
- **Action:** What was done (read file, edit code, run test, etc.)
- **Context:** Approximate token usage at that point
- **Reasoning:** Brief explanation of why the action was taken (1-2 sentences)

**Reasoning importance:**
- Reveals agent's understanding and goals
- Helps identify misunderstandings or inefficient approaches
- Shows what the agent thought it was doing vs. what it should be doing

---

## When to Use

Use this skill when you want to:
- Debug agent behavior and understand its decision-making
- Analyze why an agent took certain actions or failed to complete a task
- Identify patterns in agent struggles (e.g., forgetting context, hallucinating)
- Train or improve future agent runs by understanding failure modes

---

## Key Principles

**Non-intrusive:** The skill only observes and logs — it doesn't modify agent behavior or decision-making.

**Token-conscious:** Logs are sparse enough to be manageable but frequent enough to capture important transitions.

**Append-only:** Never overwrites existing logs, preserving full history for analysis.

**Brief reasoning:** 1-2 sentences capture the "why" without overwhelming the log with verbose thought traces.

---

## Integration Notes

This skill works with any agentic coding framework (Claude Code, aider, cursor agent, etc.). It doesn't depend on specific framework features — it simply observes actions and logs at token boundaries.

For analysis, the log file can be:
- Read directly as a text file
- Searched with grep for patterns (e.g., repeated file reads)
- Used as a reference for understanding agent behavior

---

## Future Extensions

Potential enhancements if needed:
- Log level filtering (only critical actions vs. all actions)
- Token budget warnings (near context limits)
- Export logs to JSON for programmatic analysis
- Summary statistics at end of task