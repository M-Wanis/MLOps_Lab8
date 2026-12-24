Agent Collaboration Workflow | Lab 08
An example of a stateful specialist-agent system built around locally hosted language models.

Objective
Implement a multi-agent application that receives a Python programming request, prepares a solution, reviews it and decides whether another revision is necessary.

Getting started
Install Python and Ollama.

Open the repository in a terminal.

Prepare the environment:

python -m venv env
.\env\Scripts\activate
pip install -r requirements.txt
Download the models:

ollama pull qwen2.5-coder:1.5b
ollama pull llama3.2:3b
Start Ollama if needed and launch the application:

python main.py
System design
stateDiagram-v2
    [*] --> Supervisor
    Supervisor --> Developer: Generate or repair
    Developer --> Supervisor: Code ready
    Supervisor --> Reviewer: Review required
    Reviewer --> Supervisor: Feedback and decision
    Supervisor --> [*]: Approved or attempt limit
Assignment requirements
Specialized agents: a developer and a reviewer with separate model roles.
Coordination: a supervisor determines which agent runs next.
Memory: a SQLite-backed LangGraph checkpointer saves state.
Decision logic: conditional edges enable revision loops.
SQLite support requires the langgraph-checkpoint-sqlite dependency. The application generates memory.db locally.

Example task
Ask the agents to write a Python function that reverses a string. The developer proposes a solution and the reviewer provides feedback. The supervisor either requests another revision or finishes the workflow after approval or three attempts.

Record the actual run using:

python main.py | Tee-Object -FilePath execution_log.txt
Validation
Check that both agents appear in the log, the supervisor makes routing decisions, and the checkpoint database is created. Confirm the generated Python function with appropriate tests before using it.

Resources
LangGraph documentation
Ollama integration