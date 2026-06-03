# Agentic AI Systems with LangGraph

## Overview

This repository demonstrates the implementation of advanced Agentic AI workflows using LangGraph and LangChain.

The project includes three important agent architectures used in modern Generative AI systems:

1. Multi-Agent Collaboration System
2. Human-in-the-Loop Agent
3. Reflection and Self-Critique Agent

These workflows showcase autonomous reasoning, agent collaboration, human oversight, and iterative self-improvement.

---

## Features

### Multi-Agent System

- Multiple specialized agents collaborate to solve tasks.
- Agent-to-agent communication using LangGraph.
- Structured workflow orchestration.
- Search-enabled information gathering.

### Human-in-the-Loop Agent

- Human approval before critical actions.
- Interactive workflow interruption and resumption.
- Safe decision-making pipelines.
- Real-world enterprise workflow simulation.

### Reflection & Self-Critique Agent

- Writer agent generates initial response.
- Critic agent evaluates the generated output.
- Feedback-driven response refinement.
- Multiple reasoning iterations for improved quality.

---

## Architecture

### Multi-Agent Workflow

User Query
↓
Research Agent
↓
Writer Agent
↓
Final Response

---

### Human-in-the-Loop Workflow

User Request
↓
Agent Action
↓
Human Approval
↓
Continue / Reject
↓
Final Response

---

### Reflection-Critic Workflow

User Query
↓
Writer Agent
↓
Critic Agent
↓
Feedback
↓
Revised Draft
↓
Final Response

---

## Technologies Used

- Python
- LangChain
- LangGraph
- Groq LLM
- DuckDuckGo Search
- ChromaDB
- HuggingFace Embeddings
- Jupyter Notebook

---

## Multi-Agent Workflow 

![Multi-Agent Workflow](assets/multiagent_workflow.png)

## Multi-Agent Output

![Multi-Agent Workflow](assets/multiagent_output.png)

## Human-in-the-Loop Workflow

![Human Loop](assets/human_loop_workflow.png)

## Human-in-the-Loop Output

![Human Loop](assets/human_loop_output.png)

## Reflection & Self-Critique Workflow

![Reflection Agent](assets/reflection_workflow.png)

## Reflection & Self-Critique Output

![Reflection Agent](assets/reflection_output.png)


## Repository Structure

agentic-ai-langgraph/

│

├── notebooks/

│ ├── MultiAgent.ipynb

│ ├── Huaman_in_the_Loop.ipynb

│ └── Reflection_and_Self_Critique_Agent.ipynb

│

├── assets/

│ ├── human_loop_workflow.png

│ ├── human_loop_output.png

│ ├── multiagent_workflow.png

│ ├── multiagent_output.png

│ └── reflection_workflow.png

│ └── reflection_output.png

│

├── requirements.txt

└── README.md

---

## Installation

### Clone Repository

```bash
git clone https://github.com/Devender-Mathela/Agentic-AI-Systems-with-LangGraph.git

cd Agentic-AI-Systems-with-LangGraph