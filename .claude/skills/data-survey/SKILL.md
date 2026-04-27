---
name: data-survey
description: Survey and inspect dataset for ML research. Downloads public data or reads local files, computes statistics, displays cleartext examples for non-plaintext formats. Use when user says "分析数据", "survey data", "查看数据", or as Phase 1 of research-loop.
argument-hint: [data-path-or-config]
allowed-tools: Bash(*), Read, Write, Edit, WebSearch, WebFetch
---

# Data Survey

Survey dataset: **$ARGUMENTS**

## Overview

Phase 1 of ERL. Reads `research_project.json` data config, loads the dataset, computes statistics, and displays cleartext examples. Outputs `DATA_SURVEY.md`.

## Constants

- **SAMPLE_ROWS = 5** — number of cleartext examples to display for non-plaintext formats
- **MAX_PREVIEW_BYTES = 10 MB** — max data to read for preview

## Workflow

### Step 1: Load Config

Read `research_project.json` from the project directory. Extract `data` section.
If not found, ask user to run `/research-init` first.

### Step 2: Acquire Data

**Public dataset**: Search for download source, use `wget` or `curl` to fetch, or use Python to download via known APIs (torchvision, torchtext, huggingface datasets, etc.).

**Local data**: Read from user-provided path. Accept: `.csv`, `.tsv`, `.parquet`, `.hdf5`, `.npy`, `.npz`, `.pkl`, `.json`.

### Step 3: Parse and Compute Statistics

Use Python to compute and display basic statistics. For tabular data use pandas, for graph data use torch, etc. Report: sample count, feature dimensions, dtypes, missing values, target distribution.

### Step 4: Cleartext Display (CRITICAL)

For non-plaintext formats (Parquet, HDF5, .npy, .pkl, etc.), display the first SAMPLE_ROWS rows as a Markdown table or JSON block so the user can inspect the actual data values. For tensor/array data, use print() to show actual values.

### Step 5: Preprocessing Recommendations

Based on the data inspection, recommend normalization/standardization needs, missing value handling, feature encoding, split strategy, and any data quality issues.

### Step 6: Write DATA_SURVEY.md

Output structure: data source, overview (samples, features, target stats), cleartext data preview as Markdown table, descriptive statistics, preprocessing recommendations, next step pointer to `/baseline-build`.

## Key Rules

- ALWAYS display cleartext examples for non-plaintext formats
- Never load entire dataset into memory if >1GB — use streaming/chunking
- If download fails, suggest alternative sources or ask user to provide locally
- Report data quality issues (missing values, class imbalance, outliers) proactively
