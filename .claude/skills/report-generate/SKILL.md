---
name: report-generate
description: Generate final research report with best model, metrics history, and complete experiment logs. Triggered on STOP decision. Use when research-loop completes or user says "生成报告", "generate report".
argument-hint: [project-path]
allowed-tools: Bash(*), Read, Write, Edit, Grep, Glob
---

# Report Generate

Generate final research report: **$ARGUMENTS**

## Overview

Terminal phase of ERL. Triggered when DECISION.md says STOP. Aggregates all project artifacts into final deliverables in `outputs/`.

## Output Structure

```
outputs/
├── REPORT.md              # Full research report
├── best_model.pt          # Best model checkpoint (copied)
├── metrics_history.json   # All-round metrics merged
├── ITERATION_LOG.md       # Iteration tracking (copied)
└── code/                  # Final experiment code (copied)
```

## Workflow

### Step 1: Collect All Artifacts

Read all project files: `research_project.json`, `DATA_SURVEY.md`, `BASELINE_REPORT.md`, `ITERATION_LOG.md`, all analysis reports, all decision files.

### Step 2: Find Best Model

Scan all `checkpoints/*/best.pt` files. Determine best by parsing all `metrics/*.jsonl` files and finding the run with best primary metric on validation set. Copy that checkpoint to `outputs/best_model.pt`.

### Step 3: Merge Metrics History

Parse all `metrics/*.jsonl` files into a merged `outputs/metrics_history.json` keyed by run_id.

### Step 4: Write REPORT.md

Structure:
1. Problem Definition — from research_project.json direction + any pivots
2. Data — from DATA_SURVEY.md summary + cleartext examples
3. Baselines — from BASELINE_REPORT.md methods + expected ranges
4. Iteration History — each round from ITERATION_LOG.md (hypothesis, changes, result, decision)
5. Best Results — metric comparison table (baseline vs our best with improvement percentages)
6. Key Findings — what worked and why, what didn't work and why, surprising results
7. Ablation Summary — if ablation studies were run
8. Limitations — known limitations
9. Future Directions — most promising unexplored paths

### Step 5: Copy Code and Logs

Copy `method/` to `outputs/code/` and `ITERATION_LOG.md` to `outputs/`.

### Step 6: Feishu Pipeline Done Notification

If feishu is configured, send `pipeline_done` event with final metrics summary, output paths, and best model location.

### Step 7: Final Summary

Display: rounds completed, best metric with improvement percentage, best model path, report path, total GPU time.

## Key Rules

- Best model selection must be based on validation metrics, never test
- REPORT.md must include the iteration journey — not just final numbers
- If multiple metrics conflict (e.g., MSE improved but MAE regressed), flag this
- Code copy must be the exact version that produced the best result
