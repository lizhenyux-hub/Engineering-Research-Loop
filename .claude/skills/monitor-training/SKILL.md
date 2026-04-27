---
name: monitor-training
description: Monitor running training experiments. Periodically checks GPU utilization, metric curves, detects anomalies (NaN, divergence, overfitting, plateau), auto-stops bad runs. Use during Phase 3 of research-loop or standalone with /monitor-training.
argument-hint: [run-id-or-all]
allowed-tools: Bash(*), Read, Grep, Glob, Write
---

# Monitor Training

Monitor experiments: **$ARGUMENTS**

## Overview

Phase 3 companion to /run-experiment. Periodically checks running experiments and detects training issues. Auto-stops anomalous runs to save GPU time. Updates `TRAINING_LOG.md`.

## Constants

- **CHECK_INTERVAL = 60** — seconds between checks
- **DIVERGENCE_FACTOR = 5.0** — loss > DIVERGENCE_FACTOR × initial_loss → divergence
- **PLATEAU_PATIENCE = 20** — epochs without improvement → plateau
- **OVERFITTING_RATIO = 2.0** — val_loss / train_loss > OVERFITTING_RATIO → overfitting

## Workflow

### Step 1: Identify Running Experiments

Read `TRAINING_LOG.md` for runs with status RUNNING. Check PIDs are still alive via `kill -0 <pid>`.

### Step 2: Check GPU Status

```bash
nvidia-smi --query-gpu=index,memory.used,memory.total,utilization.gpu --format=csv,noheader,nounits
```
Flag if GPU utilization < 10% (stalled process) or memory usage anomalous.

### Step 3: Check Metrics

For each running experiment, tail the last 50 lines of `metrics/<run_id>.jsonl`. Parse training and validation losses.

### Step 4: Anomaly Detection

Check each run for:

- **NaN/Inf loss**: CRITICAL — kill process, mark FAILED in TRAINING_LOG.md
- **Divergence**: current_loss > DIVERGENCE_FACTOR × min_loss_so_far — kill process, mark FAILED, note possible cause (lr too high)
- **Plateau**: no improvement in val_loss for PLATEAU_PATIENCE epochs — mark WARNING, do NOT kill (scheduler may recover)
- **Overfitting**: val_loss / train_loss > OVERFITTING_RATIO — mark WARNING, suggest regularization or early stopping

### Step 5: Update TRAINING_LOG.md

For each check cycle, update run status, latest metrics, best metrics, GPU stats, and anomaly flags.

### Step 6: Feishu Anomaly Notification

If anomaly detected and feishu push mode configured, send `anomaly` event card with details (run ID, anomaly type, current metrics, auto-action taken). Never wait for reply.

### Step 7: Completion Detection

When all runs have status COMPLETED or FAILED, update TRAINING_LOG.md with final summary. Flag ready for /result-analyze.

## Key Rules

- Never check more frequently than CHECK_INTERVAL — avoid thrashing
- Kill NaN/divergence runs immediately — don't waste GPU time
- Only warn on plateau/overfitting — the scheduler may recover
- If a process is dead but status says RUNNING, mark CRASHED with last known metrics
