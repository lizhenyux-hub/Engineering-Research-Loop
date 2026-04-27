---
name: code-review
description: Review experiment code before deployment. Checks correctness, reproducibility, torch basic ops compliance, and eval integrity. Acts as quality gate before GPU experiments. Use when user says "review code", "代码审查", or as Phase 2 gate in research-loop.
argument-hint: [code-path-or-method-design]
allowed-tools: Bash(*), Read, Grep, Glob, Write, Edit, mcp__llm_chat__chat
---

# Code Review

Review experiment code: **$ARGUMENTS**

## Overview

Phase 2 gate of ERL. Reads `METHOD_DESIGN.md` and the actual code, runs a structured review checklist, and outputs `CODE_REVIEW.md` with verdict PASS or FIX_REQUIRED. Max 3 review rounds before escalating to user.

## Constants

- **MAX_REVIEW_ROUNDS = 3** — after 3 FIX_REQUIRED rounds, escalate to user
- **CROSS_MODEL_REVIEW = false** — set true to use a different model for independent review

## Review Checklist

### CRITICAL (must pass all)

1. **Random seed fixed and controllable** — seed must be an argparse argument, not hardcoded.
2. **All hyperparameters configurable via argparse** — every hyperparameter from METHOD_DESIGN.md must be an argparse argument with a default.
3. **Results saved as JSON/CSV** — must have json.dump or pd.DataFrame.to_csv in eval code.
4. **Evaluation uses dataset ground truth, NOT model output as ground truth** — verify ground truth comes from the dataset split, not from another model's predictions.
5. **Torch basic ops only** — scan all model files for disallowed imports (nn.Transformer, nn.MultiheadAttention, nn.GRU, nn.LSTM, nn.RNN, GCNConv, GATConv, SAGEConv, GINConv). If any found → CRITICAL, must rewrite.

### MAJOR (should pass)

6. **Method matches METHOD_DESIGN.md** — all proposed changes implemented? No extra unplanned changes?
7. **Data loading consistent with DATA_SURVEY.md** — same split ratios, preprocessing, target column.
8. **Loss function matches method design**

### MINOR (nice to have)

9. Progress logging during training
10. Gradient clipping or other stability measures
11. Checkpoint saving for best model

## Workflow

### Step 1: Collect Files to Review

Read METHOD_DESIGN.md to get expected file changes. Find all modified/new `.py` files in `method/` and `baselines/`.

### Step 2: Run Checklist

Go through each item in order (CRITICAL → MAJOR → MINOR). Document findings inline. Use grep to scan for specific patterns.

### Step 3: Optional Cross-Model Review

If CROSS_MODEL_REVIEW is true and mcp__llm_chat is available, send the code to a second model for independent logic review.

### Step 4: Write CODE_REVIEW.md

Output: round number, PASS/FIX_REQUIRED verdict, checklist results table (CRITICAL/MAJOR/MINOR with PASS/FAIL), specific issues with file:line references and fix suggestions, overall verdict with next steps.

## Key Rules

- CRITICAL failures always block deployment — never skip
- If torch ops violation found, show the exact line and suggest the basic-op rewrite
- Cross-model review is advisory — don't block on it if the second model is unavailable
- After 3 FIX_REQUIRED rounds, escalate to user with a clear summary
