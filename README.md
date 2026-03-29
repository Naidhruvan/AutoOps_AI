# AutoOps_AI
# 🤖 AutoOps AI: Multi-Agent Onboarding Orchestrator

AutoOps AI is an agentic workflow engine built with **LangGraph**, **FastAPI**, and **Streamlit**. It automates complex enterprise onboarding tasks (Email creation, Jira setup, Buddy assignment) with built-in error handling and a "Recovery Agent" that manages API failures autonomously.

## 🌟 Key Features

* **Orchestrator-Worker Pattern**: A central brain (Planner) generates a task list, and an Executor Agent carries them out.
* **Self-Healing Loops**: If a tool fails (e.g., Jira API timeout), a **Recovery Agent** takes over to retry or escalate to a human.
* **State Management**: Uses LangGraph's `TypedDict` and `Annotated` reducers to maintain a persistent audit trail and result set.
* **Real-time Dashboard**: A Streamlit UI to trigger workflows and watch the agents "think" through an audit log.

## 🏗️ Architecture

The system follows a cyclic graph structure:
1.  **Planner**: Receives user input and generates a sequence of JSON tasks.
2.  **Executor**: Attempts to call mock Enterprise APIs for each task.
3.  **Condition Logic**: Checks if the task succeeded.
    * *Success*: Moves to the next task in the plan.
    * *Failure*: Routes to the Recovery Agent.
4.  **Recovery**: Retries the task up to 2 times before marking the state as `escalated`.

## 🚀 Getting Started

### 1. Prerequisites
* Python 3.10+
* OpenAI API Key (for the LLM-backed Planner)

### 2. Installation
```bash
git clone [https://github.com/your-username/autoops-ai.git](https://github.com/your-username/autoops-ai.git)
cd autoops-ai
pip install -r requirements.txt
