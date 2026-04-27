---
name: baseline-build
description: Build classic and SOTA baselines for a research domain. Searches for relevant methods, implements them with torch basic ops, supports config-driven baseline selection. Use when user says "构建基线", "build baselines", "baseline", or as Phase 1 of research-loop.
argument-hint: [domain-or-config]
allowed-tools: Bash(*), Read, Write, Edit, WebSearch, WebFetch, Grep, Glob
---

# Baseline Build

Build baselines for: **$ARGUMENTS**

## Overview

Phase 1 of ERL. Reads `DATA_SURVEY.md` and `research_project.json` to determine the domain, searches for classic and SOTA methods, implements them using torch basic ops, and outputs `BASELINE_REPORT.md`.

## Constants

- **MAX_BASELINES = 5** — maximum number of baselines to implement in full
- **TORCH_OPS_ONLY = true** — all model code uses torch basic operations
- **BASELINE_DIR = `baselines/`** — output directory for baseline code

## Domain Method Catalogs

### Time-Series Forecasting
Classic: Informer, Autoformer, FEDformer, DLinear
SOTA: PatchTST, TimesNet, iTransformer, TiDE, Mamba-based variants

### Recommendation Systems
Classic: NCF (NeuMF), LightGCN, SASRec
SOTA: GRU4Rec, SR-GNN, Bert4Rec

### Graph Neural Networks
Classic: GCN, GAT, GraphSAGE, GIN
SOTA: GATv2, PNA, GraphGPS, SGC

## Workflow

### Step 1: Load Context

Read `research_project.json` for domain and metrics. Read `DATA_SURVEY.md` for data dimensions, task type, target format.

### Step 2: Search for Methods

WebSearch for recent methods in the domain ("[domain] state of the art methods 2025 2026 benchmark"). Build a candidate list of classic + SOTA baselines with brief descriptions and expected metric ranges.

### Step 3: Present Baseline Selection to User

Present the candidate list with brief rationale. Support config-driven selection: user can specify in `research_project.json`:
```json
{
  "baselines": {
    "classic": ["Informer", "DLinear"],
    "sota": ["PatchTST", "iTransformer"],
    "custom_methods": ["my_attention_variant"]
  }
}
```

### Step 4: Implement Each Baseline

For each selected method:
1. Write a clean, minimal implementation in `baselines/<method_name>/`
2. Every model MUST use torch basic ops only:
   - `nn.Linear`, `nn.Parameter`, `nn.Embedding`
   - `F.relu`, `F.softmax`, `F.layer_norm`, `F.dropout`
   - `torch.matmul`, `torch.einsum`, `torch.index_add`, `torch.scatter`
   - `torch.cat`, `torch.stack`, `torch.split`
   - NO: `nn.Transformer`, `nn.MultiheadAttention`, `nn.GRU`, `nn.LSTM`, `GCNConv`, `GATConv`, etc.
3. Include: model.py, train.py with argparse for all hyperparams
4. Each script must: fix random seed, use argparse, save results as JSON/CSV

### Step 5: Write BASELINE_REPORT.md

Output: domain/data/date header, selected baselines table (name, key idea, expected metric range), implementation notes (all torch basic ops, code locations), custom methods list, next step pointer to `/method-design`.

## Key Rules

- Implement at most MAX_BASELINES in full — more is counterproductive
- Reuse data loading code across baselines — write a shared `data_utils.py` in `baselines/`
- Each baseline must be independently runnable with a single command
- Report expected metric ranges from literature, not just guesses
