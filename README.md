# LangGraph Workflow Examples

A collection of Jupyter Notebook examples demonstrating core LangGraph workflow patterns with LangChain and Google Gemini.

## Workflow Examples

| Pattern | Examples | What it demonstrates |
| --- | --- | --- |
| [Sequential](./Sequential-Workflows-in-LangGraph/) | [LLM workflow](./Sequential-Workflows-in-LangGraph/llm_workflow.ipynb), [prompt chaining](./Sequential-Workflows-in-LangGraph/prompt_chaining_workflow.ipynb), [temperature conversion](./Sequential-Workflows-in-LangGraph/temperature_conversion_workflow.ipynb) | Nodes execute in a defined order to transform state step by step |
| [Parallel](./Parallel-Workflows-in-LangGraph/) | [Employee analytics](./Parallel-Workflows-in-LangGraph/employee_analytics_workflow.ipynb), [LLM essay evaluation](./Parallel-Workflows-in-LangGraph/llm_based_essay_workflow.ipynb) | Independent tasks run concurrently and combine their results |
| [Conditional](./Conditional-Workflows-in-LangGraph/) | [Content moderation](./Conditional-Workflows-in-LangGraph/content_moderation_workflow.ipynb), [LLM review](./Conditional-Workflows-in-LangGraph/llm_based_review_workflow.ipynb) | Routing logic sends state to different nodes based on evaluated conditions |
| [Iterative](./Iterative-Workflows-in-LangGraph/) | [Iterative workflow](./Iterative-Workflows-in-LangGraph/iterative_workflow.ipynb) | Generate, evaluate, and optimize content through repeated workflow cycles |

## Prerequisites

- Python 3.11
- Conda
- Jupyter Notebook or JupyterLab
- A Google AI API key

## Setup

From the repository root, create and activate a Conda environment:

```bash
conda create -n langgraph python=3.11 -y
conda activate langgraph
```

Install the dependencies for the workflow folder you want to run. For example:

```bash
cd Sequential-Workflows-in-LangGraph
pip install -r requirements.txt
```

Create a `.env` file in the selected workflow folder:

```env
GOOGLE_API_KEY=your_google_ai_api_key
```

Start Jupyter and open one of the notebooks:

```bash
jupyter notebook
```

## Project Structure

```text
.
├── Sequential-Workflows-in-LangGraph/
├── Parallel-Workflows-in-LangGraph/
├── Conditional-Workflows-in-LangGraph/
└── Iterative-Workflows-in-LangGraph/
```

Each folder contains a `README.md`, a `requirements.txt` file, and one or more workflow notebooks.
