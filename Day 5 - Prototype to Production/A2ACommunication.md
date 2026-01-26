# Day 5A – Agent-to-Agent (A2A) Communication (ADK)

This folder contains my hands-on work for Day 5 of the Google × Kaggle 5-Day AI Agents Intensive, focused specifically on **Agent-to-Agent (A2A) communication**: how independent agents can collaborate across **networks, frameworks, languages, and organizational boundaries**.

## What This Notebook Demonstrates

The notebook (`daig5-day5a-agent-communication.html`) simulates a realistic “external vendor integration” pattern:

- **Product Catalog Agent (Vendor / Server)** exposed via **A2A**
- **Customer Support Agent (Consumer / Client)** that queries the vendor agent to answer customer questions

High-level architecture:

- Customer Support Agent (your system) -> calls Product Catalog Agent (external service) via A2A over HTTP
- The vendor agent publishes an **Agent Card** (contract) and accepts standardized A2A requests

## Key Learnings

- **When to use A2A vs local sub-agents**
  - A2A is best when the other agent is in a different codebase/team/org, different machine, or different language/framework.
  - Local sub-agents are best when you need low latency and everything lives in the same runtime.

- **Agent Cards as a “contract”**
  - An **Agent Card** is a JSON “business card” describing what the agent does, how to reach it, and what skills/tools it exposes.
  - A2A agents publish the agent card at a standard path like:
    - `/.well-known/agent-card.json`

- **Exposing an agent via A2A (server side)**
  - The notebook converts the Product Catalog agent into an A2A-compatible web app that:
    - serves A2A endpoints,
    - auto-generates the agent card,
    - handles protocol request/response formatting.

- **Consuming a remote agent (client side)**
  - The Customer Support agent integrates the remote agent using a client-side proxy (`RemoteA2aAgent` conceptually).
  - The remote agent becomes usable “like a tool,” but execution happens over the network.

- **End-to-end A2A flow**
  - Customer question -> Support agent decides it needs vendor data -> sends A2A task request -> vendor agent executes tool (`get_product_info`) -> returns structured response -> support agent composes final answer.

## Artifacts

- `daig5-day5a-agent-communication.html`
  - Rendered notebook walkthrough:
    - A2A vs local decision framing
    - Vendor agent creation + exposure
    - Consumer agent creation + remote invocation
    - A2A communication flow explanation
    - Example queries and outputs

## Why This Matters in Production

This pattern maps cleanly to real enterprise scenarios:

- integrating with a vendor-owned service you cannot modify,
- coordinating multi-team agent ecosystems,
- enabling cross-framework interoperability without sharing internal session/history formats.

## Reference Topics Covered

- A2A communication motivation: cross-framework, cross-language, cross-organization
- Agent Cards (capabilities + skills/tools + transport/protocol)
- Standardized JSON messaging over HTTP task endpoints
- Treating remote agents as composable dependencies (like tools, but with richer “agent” behavior)

## Documentation Links (for deeper reading)

- [A2A Protocol Specification](https://a2a-protocol.org/latest/spec/)
- [Introduction to A2A in ADK](https://google.github.io/adk-docs/a2a/intro/)
- [Deploy ADK Agents to Cloud Run](https://google.github.io/adk-docs/deploy/cloud-run/)
