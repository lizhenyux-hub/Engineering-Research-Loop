---
name: research-init
description: Initialize a new engineering research project. Creates directory structure, gathers research direction/domain/data/metrics from user, writes research_project.json. Use when user says "新项目", "init research", "开始研究", or wants to start a new research direction.
argument-hint: [research-direction]
allowed-tools: Bash(*), Read, Write, Edit, AskUserQuestion
---

# Research Init

Initialize a new research project: **$ARGUMENTS**

## Overview

Entry point for ERL. Gathers research direction, domain, data, and metrics from the user, creates the project directory structure, and writes `research_project.json`.

## Constants

- **OUTPUT_DIR = `projects/`** — all project directories live here
- **AUTO_PROCEED = true** — auto-create after gathering info if user doesn't respond within 5 minutes

## Workflow

### Step 1: Gather Direction

If $ARGUMENTS is empty or vague, ask the user for the research direction. Extract:
- Problem domain (GNN / time_series / recommendation)
- Specific research focus within that domain

### Step 2: Determine Domain

Map the user's description to one of: `gnn`, `time_series`, `recommendation`.
If ambiguous, ask the user to choose.

### Step 3: Data Configuration

Ask the user about data:
- Public dataset name? (e.g., "ETDataset/ETTm2", "Cora", "MovieLens-1M")
- Or local data path?
- Target column/task?
- Train/val/test split preference?

If the user doesn't know yet, set `data.source: "to_be_determined"` and proceed — `/data-survey` will handle this later.

### Step 4: Metrics

Ask the user for primary metric(s):
- Time-series: mse, mae, mape
- Recommendation: ndcg, recall, precision
- GNN: accuracy, f1, auroc

Default to domain-appropriate metrics if user doesn't specify.

### Step 5: Mode and Iterations

Ask or determine from `~/.claude/research.json` defaults:
- `mode`: auto or collaborative (default: collaborative)
- `max_iterations`: max improvement rounds (default: 8)

### Step 6: Create Project Directory

```bash
PROJECT_NAME=$(echo "$DIRECTION" | head -c 40 | tr ' ' '_' | tr -cd '[:alnum:]_')
mkdir -p "projects/$PROJECT_NAME/baselines"
mkdir -p "projects/$PROJECT_NAME/method"
mkdir -p "projects/$PROJECT_NAME/checkpoints"
mkdir -p "projects/$PROJECT_NAME/metrics"
mkdir -p "projects/$PROJECT_NAME/outputs"
```

### Step 7: Write Config

Write `projects/$PROJECT_NAME/research_project.json`:

```json
{
  "direction": "user provided direction",
  "domain": "time_series | gnn | recommendation",
  "mode": "auto | collaborative",
  "created": "YYYY-MM-DD",
  "data": {
    "source": "public | local",
    "name": "dataset name",
    "path": "data/",
    "format": "csv | parquet | ...",
    "target_column": "...",
    "split": {"train": 0.6, "val": 0.2, "test": 0.2}
  },
  "metrics": {
    "primary": "metric_name",
    "secondary": ["metric2", "metric3"]
  },
  "max_iterations": 8,
  "iteration": 0,
  "status": "initialized"
}
```

### Step 8: Present Summary

Summarize the created project, its config, and suggest next steps (`/data-survey` then `/baseline-build`, or `/research-loop` for full pipeline).

## Key Rules

- Never create a project without confirming direction and domain
- Slug project names safely (alphanumeric + underscore only)
- If user provides incomplete info, use sensible defaults and note them
- Always write `research_project.json` before exiting — downstream skills depend on it
