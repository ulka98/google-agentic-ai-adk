# Day 4 – Agent Quality: Evaluation, Observability & Reliability

This folder captures my learnings from Day 4 of the Google × Kaggle 5-Day AI Agents Intensive.
The focus of this day was **Agent Quality**—how to evaluate, monitor, debug, and continuously improve agentic systems once they move beyond prototypes.

This day reframed quality as a **systems discipline**, not a post-hoc testing step.

## What I Learned

### Why Agent Quality Is Different
- Agents are probabilistic, stateful, and autonomous systems.
- Failures often manifest as:
  - Incorrect reasoning paths
  - Poor tool selection
  - Silent hallucinations
  - Drift over time
- Traditional pass/fail testing is insufficient for diagnosing these failures.

### Outside-In Evaluation Framework
- Agent evaluation should start from the **outside** and move inward:
  - **Black-box evaluation**: Did the agent complete the task successfully?
  - **Glass-box evaluation**: How did the agent reason, plan, and use tools?
- This layered approach helps isolate where failures originate.

### Observability as a First-Class Requirement
Agent quality depends on three pillars of observability:

- **Logs**  
  Capture discrete events such as prompts, tool calls, and responses.

- **Traces**  
  Capture the full execution path across model calls, tools, and retries.
  Traces answer *why* something happened.

- **Metrics**  
  Quantify behavior over time:
  success rates, latency, cost, retry counts, tool error rates.

Without observability, agent debugging becomes guesswork.

### Evaluation Techniques
- **Rule-based checks** for deterministic constraints.
- **LLM-as-a-Judge** for scalable qualitative evaluation.
- **Agent-as-a-Judge** for self-reflection and internal scoring.
- **Human-in-the-loop** for high-risk or ambiguous outcomes.

Each method trades off cost, scalability, and reliability.

### Trajectory-Based Quality
- Quality is measured over the **entire decision trajectory**, not just the final answer.
- Important signals include:
  - Planning coherence
  - Tool invocation correctness
  - Recovery from errors
  - Guardrail compliance

### The Quality Flywheel
- Production failures are converted into test cases.
- Test cases become evaluation gates.
- Evaluation gates block regressions.
- Over time, the agent improves through controlled iteration.

### Safety and Reliability
- Guardrails should be enforced both:
  - **Before actions** (input validation, policy checks)
  - **After actions** (output validation, escalation)
- High-impact actions require explicit approval or fallback paths.

## Key Takeaway

Agents cannot be trusted without visibility.

Evaluation, observability, and reliability engineering are what transform an agent from a demo into a production system.
