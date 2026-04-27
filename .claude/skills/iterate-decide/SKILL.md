---
name: iterate-decide
description: Decide next iteration step based on experiment analysis. Outputs CONTINUE (improve current direction), PIVOT (change approach), or STOP (target reached / max iterations). Use as Phase 4 exit gate in research-loop.
argument-hint: [analysis-report]
allowed-tools: Bash(*), Read, Write, Edit, Grep
---

# Iterate Decide

Decide next step: **$ARGUMENTS**

## Overview

Phase 4 exit gate of ERL. Reads `ANALYSIS_REPORT.md`, `ITERATION_LOG.md`, and `research_project.json` to decide the next action. Outputs `DECISION.md` with one of three verdicts: CONTINUE, PIVOT, or STOP.

## Decision Logic

### CONTINUE
Conditions: primary metric improved vs baseline AND vs prior round (if exists), not at max_iterations, suggested improvement direction exists.

### PIVOT
Conditions: primary metric flat or regressed for 2+ consecutive rounds, OR anomaly suggests fundamental issue with approach, AND alternative approaches exist.

### STOP
Conditions: primary metric target reached (user-defined or inferred), OR max_iterations reached, OR all reasonable alternatives exhausted.

## Workflow

### Step 1: Load Context

Read `ANALYSIS_REPORT.md`, `ITERATION_LOG.md`, and `research_project.json` (max_iterations, current iteration).

### Step 2: Evaluate

Check improvement trend (IMPROVING / FLAT / REGRESSING) and iteration budget (remaining rounds).

### Step 3: Generate Decision

**CONTINUE**: rationale with specific metric improvement, suggested next direction (3 options), next round hypothesis.

**PIVOT**: rationale for why current approach isn't working, 3 concrete alternative approaches with expected impact and risk, recommendation.

**STOP**: rationale (target reached / budget exhausted / alternatives tried), final status (best metric, improvement percentage, rounds completed, best method).

### Step 4: Write DECISION.md

Write the decision using the template from Step 3.

### Step 5: Update ITERATION_LOG.md

Append the round's entry: rationale, changes made, results with delta, decision with one-line reason.

### Step 6: Update research_project.json

Set `status` to the decision value and increment `iteration` counter.

### Step 7: Feishu Checkpoint (collaborative mode)

If mode is collaborative and feishu interactive is configured, push checkpoint card with decision and options. Wait for user reply (or timeout → auto-proceed with recommendation). If user overrides, update DECISION.md accordingly.

## Key Rules

- Never decide CONTINUE if metrics regressed for 2+ rounds
- PIVOT must list concrete alternatives, not vague suggestions
- STOP at max_iterations even if not fully satisfied — don't chase diminishing returns
- Always append to ITERATION_LOG.md for full history
