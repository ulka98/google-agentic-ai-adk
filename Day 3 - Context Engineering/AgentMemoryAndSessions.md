# Day 3 – Context Engineering: Sessions & Memory

This folder captures my learnings from Day 3 of the Google × Kaggle 5-Day AI Agents Intensive.
The focus of this day was **Context Engineering**, specifically how agents manage state, sessions, and long-term memory in production systems.

Rather than treating prompts as static text, this day reframed agent design as a **dynamic context assembly problem**.

## What I Learned

### Context Engineering (Beyond Prompt Engineering)
- Context engineering is the process of dynamically assembling the *entire* LLM input payload:
  system instructions, tools, conversation history, memories, and external knowledge.
- Unlike prompt engineering, it optimizes relevance, cost, latency, and reasoning quality at every turn.

### Sessions
- Sessions act as the **short-term working memory** of an agent.
- A session stores:
  - Chronological events (user inputs, agent outputs, tool calls)
  - Mutable state / scratchpad (structured working data)
- Sessions are user-scoped, isolated, and persisted externally since agent runtimes are stateless.
- Production systems must handle:
  - Strict isolation (ACLs per user)
  - Ordering guarantees
  - TTL and lifecycle management
  - History compaction to control token growth

### Managing Long Context
- Long conversations increase cost, latency, and reasoning degradation ("context rot").
- Practical compaction strategies:
  - Sliding window (last N turns)
  - Token-based truncation
  - Recursive summarization (background, asynchronous)
- Compaction decisions should balance fidelity vs performance.

### Memory (Long-Term Persistence)
- Memory is **extracted knowledge**, not raw conversation logs.
- Memory enables:
  - Personalization across sessions
  - Context window compression
  - Agent self-improvement
- Memory systems behave like LLM-driven ETL pipelines:
  - Extraction
  - Consolidation (deduplication, conflict resolution)
  - Storage
  - Retrieval

### Memory vs RAG
- RAG makes the agent an expert on *facts* (static, shared knowledge).
- Memory makes the agent an expert on the *user* (dynamic, personalized knowledge).
- Both are complementary and often used together.

### Retrieval & Inference
- Memory retrieval must balance relevance, recency, and importance.
- Memories can be injected:
  - Into system instructions (high authority, stable context)
  - Into conversation history
  - Via memory-as-a-tool (agent-controlled)
- Retrieval latency is on the hot path and must stay within strict budgets.

### Production & Security Considerations
- Memory generation should be asynchronous and non-blocking.
- Strict user isolation is mandatory.
- PII must be redacted before persistence.
- Memory provenance and confidence tracking are critical to prevent stale or poisoned memories.

## Key Takeaway

Sessions manage the **now**.
Memory manages the **across time**.

Context engineering is what turns stateless LLM calls into stateful, reliable, production-grade agents.
