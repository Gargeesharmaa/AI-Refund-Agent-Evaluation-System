# AI Refund Agent Evaluation System

## Introduction

This project evaluates an AI agent that handles customer refund and purchase-information requests. It uses a LangGraph agent, a small sample purchase dataset, and DeepEval to check whether the agent follows the refund policy, chooses the right tools, and gives an appropriate answer.

The repository is intended as a practical evaluation project: it demonstrates how to define test cases and assess an agent's behavior with several complementary metrics. The evaluation dataset currently contains **7 test cases**, covering eligible refunds, out-of-policy purchases, invalid users or items, and information-only requests.

## What the evaluation checks

The combined evaluation is defined in [`evaluations/eval_all.py`](evaluations/eval_all.py). The values below are the **configured pass thresholds**, not measured scores. This repository does not currently include a saved run report with observed metric scores; run the evaluation to generate current results.

| Metric | What it evaluates | Configured threshold |
| --- | --- | ---: |
| Task completion | Whether the agent fulfills the refund or information request according to the task policy | 0.80 |
| Step efficiency | Whether the agent completes the task without unnecessary steps | 0.80 |
| Plan quality | Whether the agent's plan is suitable for the task | 0.80 |
| Plan adherence | Whether the agent follows its plan | 0.80 |
| Tool correctness | Whether the agent selects the expected tools and inputs | 0.90 |
| Answer correctness | Whether the actual answer has the same logical conclusion as the expected answer | 0.80 |

The evaluation cases and their expected outputs/tool calls are in [`evaluations/dataset.py`](evaluations/dataset.py). Thresholds are acceptance criteria, **not results or a claim that the agent currently passes**.

## Run it on your computer

### Requirements

- Python 3.11 or newer
- A [Groq API key](https://console.groq.com/keys)
- [uv](https://docs.astral.sh/uv/) for dependency management

### Setup and run

```bash
git clone https://github.com/Gargeesharmaa/AI-Refund-Agent-Evaluation-System.git
cd AI-Refund-Agent-Evaluation-System
uv sync
```

Create a `.env` file in the project root (or copy `.env.example`) and add your API key:

```dotenv
GROQ_API_KEY=your_groq_api_key
```

Run the complete seven-metric evaluation against the included dataset:

```bash
uv run python -m evaluations.eval_all
```

DeepEval prints the evaluation results in the terminal. The agent uses Groq via `GROQ_API_KEY`; do not commit your `.env` file or share your API key.

## Project layout

- `agent/` — refund agent, tools, prompts, and sample purchase data
- `evaluations/dataset.py` — seven expected test cases
- `evaluations/eval_all.py` — combined runner for all seven metrics
- `evaluations/` — individual metric implementations and evaluator configuration
