# Day 1 – Agentic Engineering (Google's 5-Day Vibe Coding & Agentic Engineering Course)

## Agentic Engineering

Agentic Engineering is about building **AI systems**, not just using an LLM. The LLM is only one component of the entire system. The complete agent consists of:

> **Agent = Model + Harness System**

The model is just the raw engine. The harness provides the steering wheel, brakes, gears, middleware, tools, memory, guardrails, and everything required for the system to function correctly.

---

# Context Engineering

Context Engineering is the process of giving an AI agent the **right context at the right time**, instead of dumping everything into the prompt.

### Six Types of Context

## 1. Instructions

Instructions define the agent's core boundaries and persona.

They answer questions like:

* What is the agent allowed to do?
* What should it never do?
* How should it behave?
* What coding style should it follow?

This acts as the operating manual for the agent.

---

## 2. Knowledge

Knowledge is all the reference material the agent can use.

Examples:

* APIs
* Software architecture diagrams
* Database schemas
* Documentation
* Coding standards
* Style guides
* Internal project documentation

Knowledge tells the agent **how the system is built**.

---

## 3. Memory

Memory prevents endless trial-and-error loops during vibe coding.

Instead of forgetting everything after each prompt, memory gives the agent access to:

### Short-term Memory

* Previous session logs
* Recent conversations
* Temporary decisions

### Long-term Memory

* Project state
* Previous implementations
* Design decisions
* Learned project patterns

Without memory, the agent repeatedly solves the same problems.

---

## 4. Examples

Examples teach the agent **patterns instead of instructions**.

Rather than starting from scratch every time, examples provide:

* Good code from the repository
* Reference implementations
* Existing project patterns
* Preferred architecture

The agent learns how good code looks inside the project.

---

## 5. Tools

Tools are the actual things the agent is physically allowed to use.

Examples:

* APIs
* CLI commands
* File system
* Database access
* Git
* Deployment systems

The agent cannot perform actions outside the tools it has access to.

---

## 6. Guardrails

Guardrails act as intelligent interceptors.

Example:

If an agent decides to delete an entire database to solve a storage issue, a well-designed guardrail recognizes the dangerous intent and blocks the action.

Guardrails protect the project from unsafe decisions.

---

# Static Context vs Dynamic Context

One important responsibility of the developer is separating **Static Context** from **Dynamic Context**.

## Static Context

Static context is information already loaded into the agent for the project.

Examples:

* Architecture documents
* Style guides
* Coding conventions
* Project documentation

---

### Context Rot

If I simply copy the entire repository, every diagram, and every document into the prompt, a new problem appears:

**Context Rot**

LLMs already process millions of tokens internally. If I also provide the entire project, the important user request becomes tiny compared to the huge amount of context.

As a result:

* Important instructions become noise.
* The model starts making irrelevant decisions.
* Errors become unrelated to the actual project.

This is why writing **good Dynamic Context** is extremely important.

Dynamic context should only include the information needed for the current task.

---

# Factory Model

As developers, we should think like factory engineers.

A factory engineer doesn't directly build every car.

Instead, they improve:

* Machines
* Quality Assurance
* Production systems
* Manufacturing process

When the machines are excellent, great cars are produced automatically.

Similarly:

The code is only a **byproduct**.

Our real job is designing the AI system that consistently produces high-quality code.

We should understand the anatomy of the system rather than believing the LLM itself is the whole system.

---

# Agent Drift

Agent Drift happens when the agent loses its original objective and starts following incorrect logic.

Instead of fixing the model itself, improvements often come from optimizing:

* Context
* Middleware
* Tool definitions
* Memory
* Guardrails

A team mentioned that simply improving the harness around the model moved their ranking from **Position 30 to Position 5**, without changing the underlying model.

This shows that developers should care as much about the surrounding system as they do about the LLM itself.

---

# Harness vs Model

The model is simply the engine.

The harness adds:

* Steering wheel
* Brakes
* Gearbox
* Navigation
* Safety systems

Without the harness, the engine alone cannot drive the car.

Likewise, a powerful LLM without proper context engineering is still unreliable.

---

# Two Working Modes

Depending on the operation, developers work in two different modes.

## Conductor Mode

Conductor mode is interactive.

The developer works with the agent step by step.

Typical workflow:

* Write code
* Review
* Debug
* Modify
* Continue

The developer stays involved throughout the process.

---

## Orchestrator Mode

Orchestrator mode is more autonomous.

The developer gives high-level instructions.

The agent:

* Calls tools
* Executes long workflows
* Performs multiple operations
* Returns after completing the task

The developer reviews the final output instead of supervising every step.

This mode is better suited for large systems.

---

# The 80% Problem

AI agents usually generate around **80%** of a project.

That includes:

* Boilerplate
* Repetitive code
* Common architecture
* Standard implementations

The remaining **20%** is where developers still add the most value.

That 20% includes:

* Edge cases
* Business logic
* System integration
* Architecture decisions
* Engineering judgment

This is where deep understanding of the system is still required.

AI doesn't eliminate software engineering—it automates much of the repetitive work so developers can focus on the difficult engineering decisions.

---

# Vibe Coding vs Agentic Engineering

The transition from Vibe Coding to Agentic Engineering is becoming increasingly important.

A major concept here is the **Token Economy**.

There are two costs:

## CapEx (Capital Expenditure)

The upfront investment required to build the system.

## OpEx (Operational Expenditure)

The ongoing cost required to run, maintain, and improve the system.

---

## Vibe Coding

* Low CapEx
* High OpEx

You can build an application quickly.

However, over time it becomes:

* Difficult to maintain
* Expensive in token usage
* Hard to debug
* Difficult to validate

You continue burning tokens trying to understand and fix the system.

---

## Agentic Engineering

* High CapEx
* Low OpEx

You invest significant effort upfront by building:

* Context
* Memory
* `.md` files
* Documentation
* Tool definitions
* Guardrails
* Architecture

Once the system is engineered properly, shipping new features becomes much faster.

Later, operational costs can be further reduced through **Intelligent Model Routing**, efficient context management, and optimized token usage.

---

# Final Takeaway

Vibe Coding is great for quickly building something.

Agentic Engineering is about building a system that continues producing high-quality software efficiently over time.

Instead of only writing prompts, developers should engineer:

* Context
* Memory
* Tools
* Guardrails
* Middleware
* Harnesses

The future isn't just prompting an LLM—it's designing the entire system around it.
