---
name: method-design
description: Design improvement method for the current research iteration. Analyzes baseline results and prior iterations, proposes hypothesis-driven improvements, outputs design doc with code skeleton using torch basic ops. Use when starting a new iteration in research-loop.
argument-hint: [improvement-direction-or-analysis]
allowed-tools: Bash(*), Read, Write, Edit, Grep, Glob, WebSearch
---

# Method Design

Design improvement: **$ARGUMENTS**

## Overview

Phase 2 of ERL. Reads `BASELINE_REPORT.md`, `DATA_SURVEY.md`, and prior `ANALYSIS_REPORT.md` (if exists) to design the next improvement iteration. Outputs `METHOD_DESIGN.md` with explicit hypothesis, architecture description, and code skeleton.

## Constants

- **TORCH_OPS_ONLY = true** — hard constraint on all generated code
- **HYPOTHESIS_REQUIRED = true** — every design must state "Doing X should improve Y metric by Z%"

## Workflow

### Step 1: Load Context

Read in order: `research_project.json`, `DATA_SURVEY.md`, `BASELINE_REPORT.md`, `ANALYSIS_REPORT.md` (if exists), `ITERATION_LOG.md` (if exists), prior `METHOD_DESIGN.md` (if exists).

### Step 2: Analyze Improvement Opportunities

Based on best baseline and prior results, identify:
1. Current bottleneck — accuracy ceiling? training instability? overfitting? underfitting? speed?
2. What patterns from SOTA aren't captured by current baselines?
3. What structural properties of the data are underutilized?

### Step 3: Generate Hypothesis

State explicitly: "[specific change] will improve [specific metric] by [estimated delta] because [mechanism reasoning]"

### Step 4: Design Architecture

Describe proposed changes with enough detail for implementation. Include both current (baseline) and proposed architecture, with specific component changes.

### Step 5: Provide Code Skeleton

Write key code snippets using ONLY torch basic ops (nn.Linear, F.relu, torch.matmul, nn.Parameter, etc.). No wrapped modules (nn.Transformer, GCNConv, etc.).

### Step 6: Define Experiment Grid

Table of run IDs, configs, seeds, and estimated GPU-hours per run.

### Step 7: Write METHOD_DESIGN.md

Output: round number, explicit hypothesis statement, architecture description with code skeleton, expected impact on metrics, experiment grid, dependencies on baseline code, next step pointer to `/code-review`.

## Key Rules

- Every method design MUST have an explicit, testable hypothesis
- All code snippets MUST use torch basic ops
- Reference specific files from baseline implementations — don't design in a vacuum
- If prior iterations exist, explain how this round builds on or differs from them
