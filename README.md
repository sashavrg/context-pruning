# Context Pruning (Self-DCP)

> Self-pruning context management for AI agent sessions. Inspired by [DCP (Dynamic Context Pruning)](https://github.com/Opencode-DCP/opencode-dynamic-context-pruning), adapted as behavioral discipline for agents that lack mechanical context manipulation hooks.

## Why

AI agents in long sessions accumulate context bloat: verbose tool outputs, duplicate calls, failed exploration paths, and stale research. Built-in auto-compaction handles the emergency (context full → summarize everything), but it's coarse-grained and you lose control over what survives.

This project captures a **behavioral approach** to fine-grained context management -- the same philosophy as DCP's mechanical pruning, but expressed as agent discipline and workflow patterns rather than code that intercepts conversation objects.

## Core Philosophy

Compression is not cleanup -- it is **crystallization**. Raw exploration becomes refined understanding. The original context served its purpose; your summary now carries that understanding forward.

**The question before pruning:** _"Is this section closed enough to become summary-only right now?"_

## When to Prune

**Prune when a section is genuinely closed:**
- Research concluded and findings are clear
- Implementation finished and verified
- Exploration exhausted and patterns understood
- Dead-end noise can be discarded
- Duplicate tool calls (same tool, same args -- keep only the latest result)
- Errored tool outputs older than 4+ turns (keep the error message, discard the large inputs)

**Do NOT prune if:**
- Raw context is still relevant for edits or precise references
- The content is actively in progress
- You may need exact code, error messages, or file contents in the immediate next steps

## Strategies

### Strategy 1: Delegate Flood-Prone Work

The single most effective pruning technique. Delegate anything that produces large intermediate output:

- Code searches across many files
- Research tasks requiring multiple web searches
- Large file reads or diffs
- Exploratory debugging that may go several rounds

**Why it works:** Subagents return only a final summary. Their entire intermediate context is discarded automatically. This is the equivalent of DCP's mechanical pruning -- zero manual effort, guaranteed context savings.

**Pattern:**
```
Instead of: read 15 files, grep 10 times, reason about results
Do: delegate("Find all usages of X and summarize the patterns")
```

### Strategy 2: Process and Discard

When you must run tools in your own context, immediately extract what you need:

1. Run the tool (read, search, terminal)
2. In your very next action, extract only the key facts into a concise summary
3. Never quote verbatim from large outputs -- paraphrase the signal
4. Move on; don't re-reference the raw output

**Pattern:**
```
# BAD: Reading a 500-line file and keeping it all in context
read("config.yaml")  # 500 lines enter context

# GOOD: Read, extract, move on
read("config.yaml", lines=20)  # Only what you need
# Then immediately summarize: "Config has 3 database entries, port 5432, ssl=true"
```

### Strategy 3: Summarize Before Continuing

When a conversation segment is complete (research done, bug found, implementation verified), actively summarize it in your response before moving to the next topic. This "crystallizes" the knowledge so even when auto-compaction later processes that section, the essential facts survive in your summary.

**What to preserve in summaries:**
- File paths and function signatures referenced
- Decisions made and why
- Constraints discovered
- Key findings and their locations
- User intent (quote short user messages directly)
- Error messages that were pivotal

**What to strip:**
- Failed attempts that led nowhere
- Verbose tool outputs already processed
- Back-and-forth exploration that resolved to a clear answer
- Duplicate information

**Pattern:**
```
# After completing a research phase:
"Research complete. Key findings:
- Auth module is at src/auth/mod.rs, uses JWT with RS256
- Token refresh happens in src/middleware/auth.rs:45
- Current bug: refresh token not rotated on use (security issue)
- No existing tests for token rotation
Moving to implementation..."
```

### Strategy 4: Proactive Compression Nudges

At natural breakpoints in the conversation, evaluate whether older context is still needed. Apply these triggers:

**After task completion:** Before starting a new task, ask: "Is the previous task's raw context still needed?" If not, summarize it.

**After 15+ assistant turns since last user message:** The iteration is getting long. Check if early exploration can be compressed.

**When approaching context limits:** If you notice responses getting slower or the model seems to be losing track of earlier details, it's time to aggressively summarize completed work.

**When direction shifts:** User changed topic or approach? Compress the abandoned direction into a brief summary.

### Strategy 5: Avoid Context Bloat Proactively

Prevention is better than cure:

1. **Use pagination** when reading files -- don't read entire 1000-line files
2. **Use search** instead of reading when you need specific patterns
3. **Use script execution** for multi-step processing -- intermediate tool outputs stay in the script's scope, not the conversation
4. **Prefer targeted edits** over reading+writing entire files
5. **Use delegation** for any task requiring 5+ tool calls that don't need your direct reasoning

## Protected Content

Some content should NEVER be pruned from your mental model:

- User preferences and explicit constraints
- File paths and signatures you'll need for upcoming edits
- Active TODO items and their status
- Decisions the user explicitly made
- Error messages currently being debugged
- Key architectural understanding for the current task

## Practical Integration with Auto-Compaction

Built-in compaction handles the emergency case (context full → summarize everything). This approach handles the proactive case (keep context lean so compaction is rare and low-impact).

**Ideal flow:**
1. Proactively prune via delegation and summarization
2. Auto-compaction rarely triggers
3. When it does trigger, it only needs to handle a small amount of stale context
4. Summaries ensure no critical information is lost during compaction

## Quick Reference

| Situation | Action |
|-----------|--------|
| Need to search many files | Delegate with a researcher |
| Reading a large file | Use pagination, extract only what you need |
| Task complete, moving on | Summarize key findings in your response |
| Same tool called twice with same args | Don't re-reference the first result |
| Error occurred 4+ turns ago | Don't re-reference the error inputs |
| 15+ turns since user spoke | Check if early context can be summarized |
| Context feels heavy | Aggressively summarize completed segments |
| User changed direction | Summarize abandoned work briefly |

## Attribution

The compression philosophy, trigger logic, protected content rules, deduplication principle, and error purging principle are derived from [DCP (Dynamic Context Pruning)](https://github.com/Opencode-DCP/opencode-dynamic-context-pruning) by [Dan Smolsky](https://github.com/tarquinen), licensed under AGPL-3.0-or-later. The mechanical implementation (conversation object interception, block placeholders, tool hooks) could not be ported and remains in the original DCP project. This repository expresses DCP's insights as agent-behavioral patterns compatible with any AI agent framework.

## License

MIT
