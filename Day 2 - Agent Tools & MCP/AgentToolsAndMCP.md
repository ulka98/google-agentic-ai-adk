

# Day 2 – Agent Tools & Interoperability (MCP)

This folder contains my hands-on work for **Day 2** of the Google × Kaggle 5-Day AI Agents Intensive.
The focus today was on **how agents take action** using tools and how interoperability is achieved using the **Model Context Protocol (MCP)**.

---

## What I Learned

* How tools extend agents beyond reasoning into real-world action.
* How to design clear, safe, and unambiguous tool descriptions.
* Why MCP decouples execution from reasoning (tool servers vs. agent runtime).
* How the communication layer of MCP works: discovery → invocation → response → logging.
* Security practices for tool invocation: least privilege, validation, observability, and credential isolation.

---

## Notebooks Included

| Notebook                             | Description                                                                           |
| ------------------------------------ | ------------------------------------------------------------------------------------- |
| `daig5-day2-multi-tool-agents.ipynb` | Building and orchestrating multi-tool agents using ADK.                               |
| `daig5-mcp-best-practices.ipynb`     | Implementing tools with MCP, designing schemas, and applying security best practices. |

---

## How to Use

Open the notebooks in this folder and follow the step-by-step codelabs.
These examples demonstrate:

* Registering tools
* Invoking tools through MCP
* Inspecting tool traces
* Understanding tool governance and observability

---
