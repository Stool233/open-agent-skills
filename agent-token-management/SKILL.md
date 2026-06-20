---
name: agent-token-management
description: Use when Codex needs to design, review, or plan token-efficient AI agent systems, agent runtimes, CLI agents, middleware, tool layers, prompt assembly, context compression, tool-output compression, prompt cache protection, output shaping, or overflow recovery. Triggers include reducing token cost, managing long context, handling huge tool outputs, compacting conversation history, preserving retrieval paths, avoiding prompt cache misses, or reviewing an Agent Harness for token efficiency. 中文触发包括：Agent token 节省、上下文管理、工具输出压缩、历史压缩、prompt cache、输出 token、溢出恢复、Agent 开发中的 token 设计审查。
---

# Agent Token Management

## Goal

Use this skill to review or design token management for an Agent Harness. Treat context as a finite task resource, not just a prompt string.

Default output should include:

- system position being reviewed
- recommended mechanisms
- risks and tradeoffs
- tests or scenarios to validate
- what not to do

For detailed mechanisms, read `references/token-management-stack.md`.

## Review Flow

Start by identifying where the system can intervene:

| Position | Best leverage |
| --- | --- |
| Agent runtime / harness | session projection, history compaction, overflow recovery |
| Tool execution layer | output caps, spill files, result previews, retrieval paths |
| Middleware / proxy | content routing, compression, cache safety, output shaping |
| Prompt assembly | stable prefixes, tool schema loading, cache breakpoints |
| CLI / client UX | user-facing verbosity, summaries, progress, retry behavior |

Then inspect the system across seven layers:

1. **Input control**: keep useless content out of context.
2. **Tool output compression**: compress by content type, not by one generic truncation rule.
3. **History compaction**: turn long history into task state, not chat recap.
4. **Reversible retrieval**: move large content out of context while preserving a way back.
5. **Prompt cache protection**: avoid saving small tokens by breaking a large cache.
6. **Output shaping**: manage generated tokens before the model emits them.
7. **Overflow recovery**: provide a deterministic fallback for prompt-too-long cases.

## Design Rules

- Prefer admission control before compression: the cheapest token is the one never admitted.
- Return previews with metadata: original size, shown range, storage path or retrieval handle, and how to continue reading.
- Preserve failed command output and small errors unless there is a strong reason to compress them.
- Make summaries actionable task state: goals, completed work, files read/modified, decisions, blockers, last conclusion, next step.
- Treat aggressive compression as unsafe unless original content can be retrieved.
- Protect cache-hot prefixes; do not rewrite stable system prompt, tool definitions, or cached history unless the net benefit is clear.
- Shape output by turn type: mechanical continuation can be terse; review, design, and teaching turns may need explanation.
- Do not rely on another LLM call as the only emergency path after context overflow.

## Recommended Answer Shape

When asked to review a design, answer in this form:

```markdown
## Position
What layer(s) the system controls.

## Findings
Token risks, ordered by impact.

## Recommended Mechanisms
Concrete mechanisms mapped to the seven-layer stack.

## Risks
Information loss, cache invalidation, extra tool calls, degraded UX, or recovery gaps.

## Validation
Targeted tests and scenarios.
```

When asked to implement, produce a plan first unless the user explicitly asks for code changes and the target repository is clear.

## What Not To Do

- Do not optimize only for current-turn input length.
- Do not silently truncate without telling the model how to recover the full content.
- Do not summarize history into vague natural language that loses task state.
- Do not compress or drop recent user instructions, system/developer messages, current code under analysis, or key errors.
- Do not inject retrieval tools on some turns and remove them on others if that breaks tool-list stability or prompt cache.
- Do not lower reasoning effort for new user requests or error recovery turns.

## Reference Loading

Read `references/token-management-stack.md` when:

- the user asks for a complete design checklist
- the task involves implementing token-saving mechanisms
- the system has multiple layers or tradeoffs
- you need concrete examples for caps, compaction, spill, cache, output shaping, or overflow recovery
