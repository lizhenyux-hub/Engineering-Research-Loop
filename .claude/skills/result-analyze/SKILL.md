---
name: result-analyze
description: Analyze experiment results. Builds comparison tables across all runs and historical iterations, performs ablation analysis, computes deltas against baselines, flags anomalies. Use when user says "分析结果", "analyze results", "compare", or as Phase 4 of research-loop.
argument-hint: [results-path-or-run-ids]
allowed-tools: Bash(*), Read, Grep, Glob, Write, Edit
---

# Result Analyze

Analyze experiment results: **$ARGUMENTS**

## Overview

Phase 4 of ERL. Reads all metrics files (current round + historical), builds comparison tables, performs ablation analysis, computes deltas against baselines, and flags anomalies. Outputs `ANALYSIS_REPORT.md`.

## Workflow

### Step 1: Collect Metrics

Read all available metrics files:
1. Current round: `metrics/R<iteration>_*.jsonl`
2. Historical: `metrics/R*.jsonl` from prior rounds
3. Baseline reference: `BASELINE_REPORT.md` for expected ranges

Parse into structured data (run_id → best metrics).

### Step 2: Build Comparison Table

For the current iteration, produce a table with runs, primary metric, secondary metrics, best epoch, and status. Report method avg ± std across seeds.

### Step 3: Delta vs Baseline

Compute delta and percentage change for each metric. Verdict: IMPROVED / FLAT / REGRESSED.

### Step 4: Historical Trend

If prior rounds exist, show round-by-round progression with deltas from baseline and from previous round.

### Step 5: Ablation Analysis

If the current round has ablation runs, report each variant's metric and its delta from the full method. Identify which component contributes most.

### Step 6: Flag Anomalies

- **Regression**: metric worse than prior round
- **Instability**: high variance across seeds (std > 2× baseline std)
- **Overfitting**: large gap between train and val metrics
- **Failed runs**: any run with status FAILED/CRASHED

### Step 7: Write ANALYSIS_REPORT.md

Output: round summary, results comparison table, delta vs baseline table, historical trend (if applicable), ablation results (if applicable), anomaly list, interpretation of results, next step pointer to `/iterate-decide`.

## Key Rules

- Always report mean ± std across seeds — single-seed results are unreliable
- Never cherry-pick best seed as "the result" — report all seeds
- Flag regression immediately — don't soften bad results
- If a run failed, note it but still analyze completed runs
