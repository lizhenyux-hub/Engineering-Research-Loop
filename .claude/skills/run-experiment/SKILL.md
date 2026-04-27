---
name: run-experiment
description: Launch ML training experiments on local GPU. Handles GPU selection, multi-seed parallel runs, and metrics logging. Use when user says "跑实验", "run experiment", "train", or as Phase 3 of research-loop.
argument-hint: [experiment-script-or-method-design]
allowed-tools: Bash(*), Read, Grep, Glob, Write, Edit
---

# Run Experiment

Launch training experiment: **$ARGUMENTS**

## Overview

Phase 3 of ERL. Reads `METHOD_DESIGN.md` and `CODE_REVIEW.md` (gate check), launches training on local GPUs, saves checkpoints and metrics. Supports multi-seed parallel runs.

## Constants

- **MAX_PARALLEL_RUNS = 2** — default max concurrent experiments (from `~/.claude/research.json` compute config)
- **METRICS_FILE = `metrics.jsonl`** — per-run metrics log file (JSON Lines format)
- **CHECKPOINT_DIR = `checkpoints/`** — model weight storage

## Workflow

### Step 1: Gate Check

Read `CODE_REVIEW.md`. If verdict is not PASS, report the issue and stop. Never deploy unreviewed code.

### Step 2: Read Config

Load GPU configuration from `~/.claude/research.json` → `compute` section. Fallback: auto-detect available GPUs via `nvidia-smi`.

### Step 3: Parse Experiment Grid

Read METHOD_DESIGN.md for the experiment grid table. Extract: run IDs, configs, seeds, estimated GPU-hours.

### Step 4: Launch Experiments

For each run in the grid, launch on the least-loaded GPU:

```bash
CUDA_VISIBLE_DEVICES=<gpu_id> python train.py \
  --seed <seed> \
  --output_dir checkpoints/<run_id>/ \
  --metrics_file metrics/<run_id>.jsonl \
  <other args from config> \
  2>&1 | tee checkpoints/<run_id>/train.log &
```

For multi-seed parallel runs, launch simultaneously across different GPUs. For long-running jobs, use nohup to survive terminal disconnection.

### Step 5: Log Launch

Write initial entries to `TRAINING_LOG.md`: run ID, status RUNNING, GPU ID, command, log path, PID, estimated duration.

### Step 6: Feishu Notification

Check `~/.claude/research.json` for feishu config. If push mode configured, send experiment launch notification. If absent/off, skip silently.

## Output Files

Per run:
- `checkpoints/<run_id>/best.pt` — best model weights
- `checkpoints/<run_id>/train.log` — full training output
- `metrics/<run_id>.jsonl` — per-epoch metrics (JSON Lines)

## Key Rules

- Always verify CODE_REVIEW.md PASS before launching
- Each run gets its own subdirectory under checkpoints/
- All metrics logged as JSON for machine parsing by /result-analyze
- If a run crashes, record the error in TRAINING_LOG.md and continue with remaining runs
- Never exceed available GPU memory — check nvidia-smi before assigning
