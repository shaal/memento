# Product Requirements Document: Context Session Manager

## Executive Summary

**Product Name:** Context Session Manager (CSM)
**Version:** 1.0
**Date:** January 2026
**Author:** Generated via Claude

### The Problem

Long-running Claude conversations suffer from linear context growth—each turn adds to the accumulated token count until hitting the 200K context window limit. This leads to:

1. **Session interruption** - Conversations terminate when context is exhausted
2. **Cost inefficiency** - Paying full price for repetitive context on every turn
3. **Focus degradation** - Claude must process increasingly large histories, reducing focus on the current task
4. **Lost continuity** - When sessions end, insights and decisions are scattered across conversation history

### The Solution

A tool that implements **"Session Distillation"**—automatically summarizing insights into persistent files, clearing context, and starting fresh sessions with distilled knowledge. This creates a cycle of:

```
Work → Summarize → Save → Clear → Resume with Summary → Work...
```

This keeps Claude laser-focused while preserving all accumulated knowledge.

---

## Operating Modes

### Mode 1: Continuous Memory (Recommended)

**Every prompt triggers an insight update.** Claude responds AND updates the insights file in a single turn.

```
┌─────────────────────────────────────────────────────────────────┐
│  CONTINUOUS MEMORY MODE                                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Each Turn:                                                     │
│  ┌─────────────┐    ┌──────────────────┐    ┌───────────────┐  │
│  │ User Prompt │ → │ Claude Responds  │ → │ Update        │  │
│  │             │    │ + Updates Memory │    │ insights.md   │  │
│  └─────────────┘    └──────────────────┘    └───────────────┘  │
│         │                                          │            │
│         └──────────── Clear Context ───────────────┘            │
│                            │                                    │
│                            ▼                                    │
│  Next Turn Context = System Prompt + insights.md + New Message  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Why this works:**

| Traditional Approach | Continuous Memory |
|---------------------|-------------------|
| Context = System + Turn1 + Turn2 + ... + TurnN | Context = System + insights.md + current_message |
| Grows linearly with every turn | Stays nearly constant |
| 50 turns = 50x accumulated tokens | 50 turns = ~same token count |
| Eventually hits 200K limit | Never hits limit |

**Key insight:** The insights file grows **slowly and structured** (replacing sections, not appending everything), while conversation history grows **fast and unstructured**.

**How Claude handles it:**
1. Respond to user's request normally
2. At end of response, update the insights file with any new:
   - Decisions made
   - Files modified
   - Learnings discovered
   - Next steps identified
3. Use **structured sections** that get *replaced*, not appended:

```markdown
# Working Memory: {project_name}

## Current Task
{Replaces with current focus}

## Decisions Made
- {Append new decisions, dedupe}

## Files Modified This Session
- {path}: {what changed}

## Key Learnings
- {Append new learnings}

## Blockers / Open Questions
- {Current blockers}

## Next Steps
- {Replaces with current next steps}
```

**Advantages of Continuous Mode:**
- Zero risk of context overflow
- No "distillation latency" - it's part of the response
- Insights file is always current (not stale)
- Simpler mental model for users
- Natural stopping points - insights.md is always saved

### Mode 2: Threshold-Based Distillation

For users who prefer multi-turn context within a session:
- Accumulate conversation normally
- At 70% context threshold, trigger full distillation
- Clear and resume with summary

See "Automatic Session Distillation" section below for details.

### Mode Comparison

| Factor | Continuous Memory | Threshold-Based |
|--------|-------------------|-----------------|
| Context growth | Zero | Linear until threshold |
| Multi-turn reasoning | Via insights file | Native (full history) |
| Complexity | Simpler | More complex |
| Best for | Most tasks | Complex debugging, exploration |
| Risk of context overflow | None | Possible if threshold misconfigured |

**Recommendation:** Start with Continuous Memory mode. Switch to Threshold-Based only for tasks requiring deep multi-turn reasoning.

---

## Technical Decision: Claude Agent SDK

### Why Agent SDK Over Claude Code CLI

| Factor | Claude Code CLI | Claude Agent SDK |
|--------|-----------------|------------------|
| **Programmatic control** | Limited - interactive tool | Full - API-driven |
| **Session management** | Manual session naming | Built-in session ID, resume, fork |
| **Token tracking** | No direct access | Token counting endpoint access |
| **Context manipulation** | None | Context editing, compaction APIs |
| **Automation potential** | Script wrapper only | Native programmatic control |
| **Production deployment** | Not designed for | Production-grade |
| **Hook integration** | Limited hooks | Full lifecycle hooks |

**Decision:** Build using **Claude Agent SDK (Python/TypeScript)** as the core engine, with optional CLI wrapper for interactive use.

---

## Memory Backend: RuVector

### Why RuVector

RuVector (https://github.com/ruvnet/ruvector) is a distributed vector database with self-learning capabilities—perfect for semantic memory that gets smarter over time.

| Capability | Benefit for CSM |
|------------|-----------------|
| **61µs search latency** | Real-time memory retrieval on every prompt |
| **Self-learning GNN** | Memory retrieval improves automatically with usage |
| **Graph + Vector** | Model relationships between insights, sessions, decisions |
| **Cypher queries** | Complex knowledge graph traversals |
| **Hyperbolic embeddings** | Better hierarchical knowledge representation |
| **200MB for 1M vectors** | Efficient storage for massive knowledge bases |

### Why Not Plain Files?

| Plain Markdown Files | RuVector |
|---------------------|----------|
| Keyword search only | Semantic similarity search |
| Manual organization | Auto-clustering by meaning |
| Static retrieval | Self-improving retrieval |
| Single file loaded | Smart multi-source synthesis |
| No relationships | Graph-based knowledge connections |

### Architecture with RuVector

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      Context Session Manager                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐               │
│  │   Monitor    │    │   Memory     │    │   Session    │               │
│  │   Layer      │    │   Layer      │    │   Layer      │               │
│  │              │    │              │    │              │               │
│  │ - Token      │    │ - Embed      │    │ - Create     │               │
│  │   counting   │    │ - Store      │    │ - Resume     │               │
│  │ - Threshold  │    │ - Retrieve   │    │ - Fork       │               │
│  │   alerts     │    │ - Learn      │    │ - Archive    │               │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘               │
│         │                   │                   │                        │
│         └───────────────────┼───────────────────┘                        │
│                             │                                            │
│                    ┌────────┴────────┐                                   │
│                    │  Claude Agent   │                                   │
│                    │      SDK        │                                   │
│                    └────────┬────────┘                                   │
│                             │                                            │
└─────────────────────────────┼────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          RuVector                                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐        │
│  │  Vector Store   │   │  Knowledge      │   │  Self-Learning  │        │
│  │                 │   │  Graph          │   │  GNN            │        │
│  │  - Insights     │   │                 │   │                 │        │
│  │  - Decisions    │   │  - Session →    │   │  - Query        │        │
│  │  - Learnings    │   │    Insight      │   │    patterns     │        │
│  │  - Code context │   │  - Insight →    │   │  - Reinforced   │        │
│  │                 │   │    Decision     │   │    paths        │        │
│  │  HNSW Index     │   │  - Topic →      │   │  - Improved     │        │
│  │  61µs search    │   │    Insights     │   │    recall       │        │
│  └─────────────────┘   └─────────────────┘   └─────────────────┘        │
│                                                                          │
│  Cypher Query: MATCH (s:Session)-[:CONTAINS]->(i:Insight)               │
│                WHERE i.topic = "auth" RETURN i ORDER BY i.relevance     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Memory Operations

**1. Store (after each response):**
```typescript
import { RuVector } from 'ruvector';

const rv = new RuVector({ path: './.csm/memory' });

// Store insight with embedding
await rv.upsert({
  id: `insight-${sessionId}-${turn}`,
  vector: await embed(insightText),
  metadata: {
    session_id: sessionId,
    turn: turn,
    type: 'decision' | 'learning' | 'file_change' | 'blocker',
    topic: extractedTopic,
    timestamp: Date.now(),
    project: projectName
  },
  text: insightText
});

// Create graph relationships
await rv.query(`
  MATCH (s:Session {id: $sessionId})
  CREATE (s)-[:CONTAINS]->(i:Insight {id: $insightId})
`, { sessionId, insightId });
```

**2. Retrieve (at start of each turn):**
```typescript
// Semantic search for relevant context
const relevant = await rv.search({
  vector: await embed(userMessage),
  topK: 10,
  filter: { project: projectName },
  includeMetadata: true
});

// Graph traversal for related insights
const related = await rv.query(`
  MATCH (current:Insight {id: $lastInsightId})
        -[:RELATED_TO*1..2]->(related:Insight)
  RETURN related
  ORDER BY related.relevance DESC
  LIMIT 5
`, { lastInsightId });

// Combine for context
const context = synthesize(relevant, related);
```

**3. Learn (automatic via GNN):**
```typescript
// RuVector automatically learns from usage patterns
// Frequently retrieved together → stronger relationship
// Common query patterns → optimized index paths

// Optional: explicit feedback
await rv.feedback({
  query: userMessage,
  useful: [insightId1, insightId2],
  notUseful: [insightId3]
});
```

### Knowledge Graph Schema

```cypher
// Node types
(:Session {id, project, created_at, summary})
(:Insight {id, text, type, topic, embedding, created_at})
(:Decision {id, what, rationale, created_at})
(:FileChange {id, path, change_type, description})
(:Blocker {id, description, resolved, resolution})

// Relationships
(Session)-[:CONTAINS]->(Insight)
(Insight)-[:LED_TO]->(Decision)
(Decision)-[:MODIFIED]->(FileChange)
(Insight)-[:RELATED_TO]->(Insight)  // Semantic similarity
(Insight)-[:RESOLVED]->(Blocker)
(Session)-[:CONTINUES]->(Session)   // Session chains
```

### Performance Expectations

| Operation | Latency | Notes |
|-----------|---------|-------|
| Store insight | ~1ms | Embedding + upsert |
| Semantic search (k=10) | 61µs | HNSW with SIMD |
| Graph traversal (2-hop) | ~500µs | Cypher query |
| Full context retrieval | <5ms | Search + graph + synthesis |

For context: loading a 10KB markdown file from disk takes ~1-2ms. RuVector is faster AND smarter.

---

## Core Features

### 1. Automatic Session Distillation

**Description:** After each significant work session (or at configurable thresholds), automatically extract and save insights to a persistent file.

**How it works:**
1. Monitor token usage in real-time
2. At threshold (default: 70% of context window = 140K tokens), trigger distillation
3. Ask Claude to summarize: key decisions, discoveries, next steps, unresolved questions
4. Write summary to `./insights/session-{timestamp}.md`
5. Optionally clear context and start fresh with summary as context

**Configuration:**
```yaml
distillation:
  trigger:
    type: "threshold"  # or "manual", "turn_count", "time_based"
    threshold_percent: 70
    min_tokens: 50000  # Don't distill if context too small
  output:
    directory: "./insights"
    format: "markdown"  # or "json", "yaml"
    naming: "session-{timestamp}"
  behavior:
    auto_clear: true  # Clear context after distillation
    auto_resume: true  # Start new session with summary
```

### 2. Insight File Structure

**Standard format for distilled insights:**

```markdown
# Session Insight: {session_id}
**Date:** {timestamp}
**Duration:** {session_duration}
**Tokens Used:** {total_tokens}
**Tokens Saved:** {tokens_cleared}

## Task Overview
{What was being accomplished}

## Key Decisions Made
- Decision 1: {rationale}
- Decision 2: {rationale}

## Discoveries & Learnings
- {Important finding 1}
- {Important finding 2}

## Work Completed
- [x] {Completed item 1}
- [x] {Completed item 2}

## Outstanding Items
- [ ] {Pending item 1}
- [ ] {Pending item 2}

## Technical Context
{Code snippets, file paths, configurations that must persist}

## Next Session Prompt
{Recommended starting prompt for continuation}
```

### 3. Session Continuation

**Description:** Start new sessions pre-loaded with relevant insight files.

**How it works:**
1. Scan `./insights/` for relevant session files
2. Build context from: latest summary + relevant historical insights
3. Inject as system context for new session
4. Claude starts with full knowledge but minimal token usage

**Smart Context Loading:**
```python
# Only load relevant insights, not all history
context_loader.load(
    most_recent=1,           # Always include last session
    related_by_topic=3,      # Include topically relevant sessions
    max_tokens=10000,        # Cap loaded context
    recency_weight=0.7       # Prefer recent over old
)
```

### 4. Real-Time Monitoring Dashboard

**Metrics tracked:**
- Current session token count
- Tokens remaining (with visual indicator)
- Estimated cost (current session, cumulative)
- Distillation countdown
- Session history summary

**CLI Output Example:**
```
┌─ Context Session Manager ──────────────────────────────────┐
│ Session: abc123                                            │
│ Tokens: 87,432 / 200,000 [████████░░░░░░░░░░░░] 44%       │
│ Distillation in: ~52,568 tokens                            │
│ Cost: $2.34 (saved $1.87 via caching)                     │
│ Sessions today: 4 | Total insights saved: 23              │
└────────────────────────────────────────────────────────────┘
```

### 5. Knowledge Base Synthesis

**Description:** Periodically synthesize multiple session insights into higher-level knowledge documents.

**How it works:**
1. Weekly (or configurable) batch job
2. Group related session insights by topic/project
3. Ask Claude to synthesize into comprehensive knowledge doc
4. Store in `./knowledge/` for long-term reference

**Example synthesis:**
```
./insights/
  session-2026-01-15-001.md (API refactoring)
  session-2026-01-15-002.md (API refactoring)
  session-2026-01-16-001.md (API refactoring)
         │
         ▼ Synthesis
./knowledge/
  api-refactoring-complete.md (Comprehensive summary)
```

---

## User Workflows

### Workflow 1: Continuous Development Session

```
1. Developer starts CSM: `csm start --project myapp`
2. CSM creates new session with Agent SDK
3. Developer works with Claude, making changes
4. At 70% context (automatic):
   - CSM triggers distillation
   - Claude summarizes insights
   - Summary saved to ./insights/session-001.md
   - Context cleared
   - New session starts with summary loaded
5. Developer continues seamlessly
6. Repeat as needed
```

### Workflow 2: Resume Previous Work

```
1. Developer returns next day: `csm resume --latest`
2. CSM loads most recent insight file
3. CSM loads related historical insights (smart retrieval)
4. New session starts with context like:
   "Previous session summary: [loaded insight]
    Related context: [historical insights]
    Continue from: [next steps from previous session]"
5. Claude immediately understands context and continues
```

### Workflow 3: Knowledge Query

```
1. Developer asks: `csm query "how did we handle auth?"`
2. CSM searches knowledge base and insights
3. Returns relevant summaries with source references
4. Can start new session pre-loaded with relevant context
```

---

## Technical Specifications

### SDK Integration: Continuous Memory Mode

```python
from anthropic import Anthropic
from csm import ContextSessionManager

client = Anthropic()
csm = ContextSessionManager(
    client=client,
    model="claude-sonnet-4-5-20250514",
    mode="continuous",  # Recommended mode
    memory_file="./insights/working-memory.md"
)

# The magic: each turn clears context, reloads from memory file
async def chat_loop():
    while True:
        user_input = input("> ")

        # CSM builds context as: system_prompt + memory_file + user_input
        # Claude responds AND updates memory_file in one turn
        # Context is then cleared for next turn
        response = await csm.send(user_input)
        print(response)
```

**System Prompt for Continuous Memory:**

```python
CONTINUOUS_MEMORY_SYSTEM_PROMPT = """
You are an AI assistant with persistent working memory.

CRITICAL BEHAVIOR - After EVERY response:
1. Complete the user's request normally
2. Then update the working memory file with any new information

MEMORY UPDATE RULES:
- Current Task: REPLACE with current focus
- Decisions Made: APPEND new decisions (deduplicate)
- Files Modified: APPEND new files with changes
- Key Learnings: APPEND new discoveries
- Blockers: REPLACE with current blockers
- Next Steps: REPLACE with current next steps

The memory file is your ONLY context between turns. If it's not in the
memory file, you won't remember it. Be thorough but concise.

Always use the write_memory tool at the end of your response.
"""
```

**Tool Definition for Memory Updates:**

```python
MEMORY_TOOL = {
    "name": "write_memory",
    "description": "Update the working memory file. Call this at the end of EVERY response.",
    "input_schema": {
        "type": "object",
        "properties": {
            "current_task": {
                "type": "string",
                "description": "What we're currently working on (replaces previous)"
            },
            "new_decisions": {
                "type": "array",
                "items": {"type": "string"},
                "description": "New decisions made this turn (appended)"
            },
            "files_modified": {
                "type": "array",
                "items": {"type": "string"},
                "description": "Files changed this turn: 'path: what changed' (appended)"
            },
            "new_learnings": {
                "type": "array",
                "items": {"type": "string"},
                "description": "New discoveries or insights (appended)"
            },
            "blockers": {
                "type": "array",
                "items": {"type": "string"},
                "description": "Current blockers or open questions (replaces previous)"
            },
            "next_steps": {
                "type": "array",
                "items": {"type": "string"},
                "description": "What needs to happen next (replaces previous)"
            }
        },
        "required": ["current_task", "next_steps"]
    }
}
```

### SDK Integration: Threshold Mode

```python
from anthropic import Anthropic
from csm import ContextSessionManager

client = Anthropic()
csm = ContextSessionManager(
    client=client,
    model="claude-sonnet-4-5-20250514",
    mode="threshold",
    distillation_threshold=0.7,
    insight_directory="./insights"
)

# Start managed session with full conversation history
async with csm.session() as session:
    response = await session.send("Help me refactor the auth module")
    # CSM tracks tokens, triggers distillation at 70%
```

### File Storage Structure

```
project/
├── .csm/
│   ├── config.yaml           # CSM configuration
│   ├── sessions/             # Raw session data
│   │   ├── abc123.json       # Session metadata
│   │   └── def456.json
│   └── cache/                # Token counting cache
├── insights/                 # Distilled session insights
│   ├── session-2026-01-15-001.md
│   ├── session-2026-01-15-002.md
│   └── session-2026-01-16-001.md
└── knowledge/               # Synthesized knowledge docs
    ├── auth-system.md
    └── api-design.md
```

### API Endpoints Used

| Endpoint | Purpose |
|----------|---------|
| `messages.create` | Core conversation |
| `messages.count_tokens` | Token tracking |
| Session management (SDK) | Session persistence |
| Context editing (SDK) | Server-side clearing |

---

## Configuration Options

```yaml
# .csm/config.yaml

# Operating mode
mode: "continuous"               # "continuous" (recommended) or "threshold"
backend: "ruvector"              # "ruvector" (recommended) or "file"

# RuVector settings (when backend: ruvector)
ruvector:
  path: "./.csm/memory"          # Local storage path
  distributed: false             # Enable for multi-node deployment

  # Embedding settings
  embedding:
    model: "local"               # "local" (built-in) or "openai" or "custom"
    dimensions: 384              # Embedding dimensions

  # Index settings
  index:
    type: "hnsw"                 # HNSW for fast approximate search
    ef_construction: 200         # Build-time accuracy (higher = slower build, better recall)
    ef_search: 50                # Query-time accuracy (higher = slower search, better recall)
    m: 16                        # Max connections per node

  # Self-learning settings
  learning:
    enabled: true                # Enable GNN self-improvement
    feedback_weight: 0.1         # How much explicit feedback affects ranking
    decay_days: 30               # Older patterns decay over time

  # Graph settings
  graph:
    max_hops: 2                  # Max relationship traversal depth
    similarity_threshold: 0.7   # Min similarity to create RELATED_TO edge

  # Retrieval settings
  retrieval:
    top_k: 10                    # Number of semantic matches to retrieve
    include_graph: true          # Also traverse graph relationships
    max_context_tokens: 8000     # Cap total retrieved context

  # Compression (for large knowledge bases)
  compression:
    enabled: true
    tiers:                       # Auto-tiering based on access frequency
      hot: "f16"                 # Recent/frequent: half precision
      warm: "pq8"                # Older: product quantization 8-bit
      cold: "pq4"                # Archived: product quantization 4-bit

# Fallback: File-based settings (when backend: file)
file:
  memory_file: "./insights/working-memory.md"
  max_memory_tokens: 15000

# Continuous Memory settings
continuous:
  sections:
    current_task: "replace"      # Replace on each update
    decisions: "append"          # Append new decisions
    files_modified: "append"     # Append new files
    learnings: "append"          # Append new learnings
    blockers: "replace"          # Replace current blockers
    next_steps: "replace"        # Replace next steps

# Threshold-based distillation settings (when mode: threshold)
distillation:
  enabled: true
  threshold_percent: 70          # Trigger at 70% of context
  min_session_tokens: 20000      # Don't distill tiny sessions
  model: "claude-haiku-4-5"      # Use cheaper model for summaries

# Session settings
session:
  auto_resume: true              # Auto-load previous session on start
  max_insight_age_days: 30       # Insights older than this are archived

# Knowledge synthesis
synthesis:
  enabled: true
  frequency: "weekly"            # or "daily", "manual"
  min_sessions: 3                # Need at least 3 sessions to synthesize

# Cost tracking
costs:
  enabled: true
  alert_threshold_usd: 10.00     # Alert when session exceeds this
  daily_budget_usd: 50.00        # Daily spending limit

# Output settings (for export/debug)
output:
  format: "markdown"             # or "json"
  include_code_snippets: true
  max_snippet_lines: 20
```

---

## Success Metrics

### Primary Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Session continuity | 100% | No sessions terminated due to context limit |
| Context efficiency | 60% reduction | Tokens used vs. naive accumulation |
| Cost savings | 40% reduction | Actual spend vs. estimated without CSM |
| Insight retention | 95%+ | Key decisions recoverable from insights |

### Secondary Metrics

| Metric | Target |
|--------|--------|
| Resume time | < 5 seconds to load context and start |
| Distillation time | < 30 seconds per distillation |
| Developer satisfaction | > 8/10 in surveys |
| Knowledge retrieval accuracy | > 90% relevant results |

---

## Implementation Phases

### Phase 1: Core Engine (MVP)
- [ ] Token monitoring and threshold detection
- [ ] Basic distillation (summary generation)
- [ ] Insight file writing
- [ ] Session resume with latest insight
- [ ] CLI interface

### Phase 2: Smart Features
- [ ] Related insight retrieval (semantic search)
- [ ] Knowledge synthesis
- [ ] Cost tracking and alerts
- [ ] Dashboard UI

### Phase 3: Advanced
- [ ] Multi-project support
- [ ] Team shared knowledge bases
- [ ] Custom distillation prompts per project type
- [ ] Integration with Claude Code web (via extension)

---

## Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Distillation loses critical context | High | Include "Technical Context" section; allow manual additions |
| Token counting inaccuracy | Medium | Use official API; add buffer to thresholds |
| Summary quality varies | Medium | Use structured prompts; allow human review |
| File storage grows large | Low | Implement archival and compression |
| API rate limits | Medium | Implement backoff; batch operations |

---

## Competitive Landscape

| Existing Solution | Limitation | CSM Advantage |
|-------------------|------------|---------------|
| Built-in compaction (SDK beta) | Reactive, SDK-only | Proactive, cross-platform |
| Context editing (API beta) | Configuration complexity | Simplified interface |
| Manual session management | Human overhead | Fully automated |
| Prompt caching | Cost only, not context | Context + cost optimization |

---

## Open Questions

1. **Distillation granularity:** Should we distill at topic boundaries vs. token thresholds?
2. **Multi-agent support:** How to handle distillation when using sub-agents?
3. **Conflict resolution:** When resuming, how to handle conflicting insights?
4. **Privacy:** How to handle sensitive information in insight files?

---

## Appendix: Example Distillation Prompt

```markdown
You are creating a session insight document. Analyze the conversation so far and extract:

1. **Task Overview**: What was the user trying to accomplish? (1-2 sentences)

2. **Key Decisions Made**: List each significant decision with brief rationale
   - Format: "Decision: {what} | Rationale: {why}"

3. **Discoveries & Learnings**: Technical insights, gotchas, or important findings

4. **Work Completed**: Bulleted list of completed items
   - Include file paths and line numbers for code changes

5. **Outstanding Items**: What remains to be done?
   - Be specific about next steps

6. **Technical Context**: Code snippets, configurations, or references that MUST persist
   - Only include if they're essential for continuation

7. **Next Session Prompt**: Write a 2-3 sentence prompt that would help Claude
   quickly understand the context and continue the work

Be concise but complete. The goal is to enable seamless continuation in a fresh
session with minimal context loss.
```

---

## Conclusion

The Context Session Manager addresses a fundamental limitation in long-running AI conversations. By leveraging the Claude Agent SDK's programmatic control, it implements a sustainable cycle of work, distillation, and focused continuation—enabling unlimited-duration development sessions while maintaining cost efficiency and context focus.

The key insight is that **context should be accumulated as knowledge, not tokens**. By distilling insights into persistent files, we transform ephemeral conversation history into durable knowledge assets that compound over time.
