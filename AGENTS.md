# Dexter - Autonomous Financial Research Agent

## Overview
Dexter is an autonomous agent designed for deep financial research. It operates by decomposing complex user queries into structured tasks, executing them using specialized financial tools, validating its own progress, and synthesizing data-backed answers.

## Architecture
Dexter employs a multi-agent cognitive architecture orchestrated by the main `Agent` class (`src/dexter/agent.py`). The workflow consists of the following stages:

1.  **Planning (Planner)**:
    -   **Role**: Breaks down the user query into a sequence of atomic, tool-aligned tasks.
    -   **Implementation**: `plan_tasks` method using `PLANNING_SYSTEM_PROMPT`.
    -   **Output**: A list of `Task` objects.

2.  **Execution (Action Agent)**:
    -   **Role**: Selects the appropriate tool for the current task.
    -   **Implementation**: `ask_for_actions` method using `ACTION_SYSTEM_PROMPT`.
    -   **Optimization**: Arguments are optimized via `optimize_tool_args` to ensure precise API calls.
    -   **Safety**: Includes loop detection to prevent repetitive tool calls.

3.  **Validation (Introspection)**:
    -   **Task-Level**: `ask_if_done` checks if the current task is complete based on tool outputs (`VALIDATION_SYSTEM_PROMPT`).
    -   **Goal-Level**: `is_goal_achieved` checks if the overall user query has been satisfied (`META_VALIDATION_SYSTEM_PROMPT`).

4.  **Answer Generation**:
    -   **Role**: Synthesizes collected data into a final response.
    -   **Implementation**: `_generate_answer` uses `ContextManager` to select relevant tool outputs and streams the response using `ANSWER_SYSTEM_PROMPT`.

## Codebase Map

### Core Logic (`src/dexter/`)
-   `agent.py`: Main entry point. Manages the agent loop, state, and coordination between components.
-   `model.py`: Handles LLM interactions (OpenAI), including structured outputs and streaming.
-   `prompts.py`: Contains all system prompts that define the behavior of the sub-agents (Planning, Action, Validation, Answer).
-   `tools.py` (and `tools/` directory): Registry of available tools.
-   `schemas.py`: Pydantic models for structured data (Tasks, ToolArgs, etc.).
-   `cli.py`: Command-line interface entry point.

### Tools (`src/dexter/tools/`)
Dexter has access to a suite of financial data tools:
-   **Financials**: `get_income_statements`, `get_balance_sheets`, `get_cash_flow_statements`.
-   **Filings**: `get_10K_filing_items`, `get_filings`.
-   **Market Data**: `get_prices`, `get_price_snapshot`.
-   **Analysis**: `get_financial_metrics`, `get_analyst_estimates`.
-   **News**: `get_news`, `search_google_news`.

## Key Concepts & patterns

### Context Management
Tool outputs are offloaded to files to manage context window limits. The `ContextManager` (`src/dexter/utils/context.py`) stores full results and keeps lightweight summaries in memory for the agent's decision-making process.

### Tool Argument Optimization
Before executing a tool, Dexter uses a dedicated LLM call (`optimize_tool_args`) to refine the arguments. This ensures that parameters like date ranges and filing types are correctly formatted and context-aware (e.g., converting "last 5 years" to specific dates).

### Loop Detection
The agent tracks a history of `last_actions` (tool name + args). If a sequence repeats, it aborts to prevent infinite loops and waste of resources.

## Setup & Usage

### Dependencies
-   Python 3.10+
-   `uv` package manager (recommended)
-   OpenAI API Key
-   Financial Datasets API Key

### Running
```bash
# Install dependencies
uv sync

# Run the agent
uv run dexter-agent
```

## Observations for Agents
-   **State Management**: The `Agent` class holds the state. If extending functionality, ensure `tasks` and `context_manager` are updated correctly.
-   **Prompt Engineering**: Behavior is heavily driven by `prompts.py`. Modifications to agent reasoning should likely start there.
-   **Tool Expansion**: To add new tools, define the function in `src/dexter/tools/`, add it to the `TOOLS` list in `src/dexter/tools/__init__.py`, and ensure it has a clear docstring and type hints for the LLM to understand.
