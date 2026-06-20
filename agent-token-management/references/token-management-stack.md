# Agent Token Management Stack

Use this reference when designing token-saving behavior for an Agent Harness. The stack is not a sequence that every system must fully implement; it is a checklist of intervention points.

## 1. Input Control

Goal: prevent low-value data from entering context.

Useful mechanisms:

- file read `offset` / `limit`
- default max lines and max bytes
- bounded command output buffers
- search result count and length caps
- large output preview plus storage path
- on-demand tool schema loading
- programmatic tool calling where intermediate tool results stay in code, not model context

Return format should make truncation recoverable:

- original size
- visible slice or range
- where the full content is stored
- how to keep reading

Avoid:

- dumping whole files by default
- returning only "truncated" without a continuation path
- hiding that full content still exists

## 2. Tool Output Compression

Goal: reduce low-value tool result tokens while preserving task signals.

Compress by content type:

| Content | Prefer preserving |
| --- | --- |
| JSON arrays | schema, representative samples, outliers, counts |
| logs | errors, warnings, failed test names, stack traces, nearby context |
| search results | file path, line number, grouping, relevance |
| git diffs | file, hunk, added/deleted lines, semantic location |
| HTML | main content, title, headings, links; drop nav/style/script |
| tabular data | columns, key rows, aggregates, outliers |

Protect:

- latest user input
- system/developer messages
- recent code edits
- currently analyzed code blocks
- small error outputs
- failed command results

Avoid:

- one-size-fits-all head/tail truncation
- compressing failure output so aggressively that recovery is impossible

## 3. History Compaction

Goal: turn long session history into task state.

A useful summary should preserve:

- user goal
- completed requests
- files read
- files modified
- key decisions
- environment discoveries
- blockers
- last assistant conclusion
- next step
- previous summary if compaction is cumulative

Architecture pattern:

```text
append-only transcript
  -> context projection
  -> compact record / task-state summary
  -> retained recent tail
```

Keep the original transcript or another source of truth when possible. Optimize the next context view, not the audit record.

Avoid vague chat summaries such as "the assistant looked at some files and made changes."

## 4. Reversible Retrieval

Goal: remove large content from context without deleting it.

Common patterns:

- spill large tool output to disk and return path + preview
- store original content in a compression store and return retrieval markers
- expose a retrieval tool or reuse existing file read tools
- allow query-based retrieval within stored original content

Basic shape:

```text
large content
  -> move out of context
  -> keep summary / preview / marker
  -> store original externally
  -> retrieve on demand
```

Tradeoffs:

- external storage lifecycle
- retrieval path clarity
- extra tool calls
- tool-list stability
- marker pollution

Prefer using an existing read/search tool when the runtime owns file semantics. Middleware may need its own retrieval store and tool.

## 5. Prompt Cache Protection

Goal: avoid losing a large cache to save a small number of tokens.

Watch for:

- dynamic dates, timestamps, UUIDs, JWT-like tokens, random hashes
- rewritten system prompts
- changing tool order or tool definitions
- retrieval tools toggling on/off between turns
- compressed content changing bytes across turns

Useful mechanisms:

- stable static system prompt prefix
- explicit dynamic boundary
- cache breakpoints where provider supports them
- sticky tool sets after a retrieval mechanism is introduced
- compressed-content pinning
- detector-only warnings for volatile prefix content
- net-cost gate comparing compression savings against cache invalidation cost

Avoid:

- mutating cache-hot prefixes by default
- assuming shorter input is always cheaper
- changing tool definitions every turn without need

## 6. Output Shaping

Goal: reduce generated tokens before the model emits them.

Common waste:

- repeating tool results after every call
- echoing code or diffs already in context
- preambles and postambles
- high reasoning effort for mechanical continuation
- replaying old thinking blocks in history

Useful mechanisms:

- stable brevity instruction near a non-cache-breaking boundary
- "do not repeat code/diff/tool output already shown" guidance
- strip prior thinking blocks unless provider requires passback
- effort routing for clean mechanical tool-result continuation
- loop guards for thinking-only or no-progress turns

Safety boundaries:

- do not lower effort for new user asks
- do not lower effort for error recovery
- do not inject unsupported output config fields
- do not degrade UX for review, design, or teaching tasks that require reasoning

## 7. Overflow Recovery

Goal: avoid task failure or infinite retry when context is already too large.

Useful mechanisms:

- proactive compaction near thresholds
- compact-and-retry when provider reports overflow
- deterministic emergency summary when an LLM summary call cannot fit
- breaker after repeated compact failures
- clear runtime error instead of unbounded retries

Emergency summary should be conservative:

- current user goal
- latest request
- recent tool/action trail
- modified files
- known blockers
- recovery instructions

Avoid relying entirely on another successful LLM call after prompt-too-long, because the current context may already be unsendable.

## Design Output Checklist

When proposing a design, include:

- controlled layer(s): runtime, tool execution, middleware, prompt assembly, CLI/client
- selected mechanisms by stack layer
- metadata returned to the model for truncated/spilled content
- protected content classes
- cache safety strategy
- output shaping policy by turn type
- overflow fallback path
- tests for large files, huge logs, failed commands, long sessions, cache stability, and prompt-too-long
