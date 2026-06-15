# LangGraph Workflows Lab
**Student:** HYNDI ELMEHDI

## Overview
This project demonstrates various workflow patterns using **LangGraph**, a library for building stateful, multi-actor applications with LLMs. LangGraph allows for the creation of cyclic and acyclic graphs to manage complex logic, state transitions, and tool usage.

## How to Run the Project
This project uses `uv` for dependency management and environment isolation.

1. **Prerequisites:** Ensure `uv` is installed on your system.
2. **Setup:** Run `uv sync` to install dependencies.
3. **Execution:** Use `uv run python <filename>.py` to execute any of the parts.

### Commands:
- **Part 1:** `uv run python hello_graph.py`
- **Part 2:** `uv run python workflows/two_step_workflow.py`
- **Part 3:** `uv run python reducers_demo.py`
- **Part 4:** `uv run python message_state.py`
- **Part 5:** `uv run python conditional_workflow.py`
- **Part 6:** `uv run python workflow_loop.py`

---

## Lab Results

### Part 1: Hello Graph
A basic single-node graph that returns a standard greeting.
![Output Part 1](output-snapshots/output-part-1.png)

### Part 2: Two-Step Workflow
A sequential workflow that refines a topic and then generates a joke.
![Output Part 2](output-snapshots/output-part-2.png)

### Part 3: State Reducers
Demonstrates how to use reducers (`operator.add`) to merge state updates from multiple nodes without overwriting data.
![Output Part 3](output-snapshots/output-part-3.png)

### Part 4: Message State
Utilizes LangChain's `BaseMessage` objects (`HumanMessage`, `AIMessage`) to manage conversation history.
![Output Part 4](output-snapshots/output-part-4.png)

### Part 5: Conditional Workflow
Uses dynamic routing to decide whether a joke needs improvement based on its content.
![Output Part 5](output-snapshots/output-part-5.png)

### Part 6: Workflow Loop
Implements a cyclic graph that continues execution until a specific condition (n < 5) is met.
![Output Part 6](output-snapshots/output-part-6.png)
*Visual Graph Representation:*
![Graph Visualization](graph2.png)
