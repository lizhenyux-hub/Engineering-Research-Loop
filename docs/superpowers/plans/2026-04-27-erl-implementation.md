# ERL Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement 10 Claude Code SKILL.md files forming the Engineering Research Loop pipeline for autonomous DL research iteration.

**Architecture:** Each skill is a standalone SKILL.md with YAML frontmatter. Skills communicate through plain-text artifact files in `projects/<name>/`. The master skill `/research-loop` orchestrates Phase 1 → Phase 2 → Phase 3 → Phase 4 looping. Cross-cutting concerns (feishu, torch ops constraint, mode switching) are embedded in individual skill prompts.

**Tech Stack:** Claude Code Skills (Markdown + YAML frontmatter), no external dependencies beyond what skills invoke at runtime (curl for Feishu, Python/torch for experiments).

---

### Task 1: Project Scaffold and Config Templates

**Files:**
- Create: `.claude/skills/` (directory)
- Create: `projects/` (directory)
- Create: `.claude/CLAUDE.md`

- [ ] **Step 1: Create directory structure**

```bash
mkdir -p .claude/skills
mkdir -p projects
```

- [ ] **Step 2: Create root CLAUDE.md with project-level agent instructions**

```bash
cat > CLAUDE.md << 'CLAUDEEOF'
# ERL: Engineering Research Loop

## Research Configuration

- **mode**: auto | collaborative (see research_project.json per project)
- **gpu**: local — single machine multi-GPU, CUDA
- **torch_ops_only**: true — all model code must use torch basic ops (Linear, index_add, ReLU, matmul, etc.), no wrapped modules (nn.Transformer, GCNConv, etc.)

## Project Structure

- `projects/<name>/` — one directory per research direction
- Each project contains artifact files (DATA_SURVEY.md, BASELINE_REPORT.md, etc.) and subdirectories (baselines/, method/, checkpoints/, metrics/, outputs/)

## Config Files

- `~/.claude/research.json` — global config (feishu, GPU, defaults). Optional — if absent all features still work.
- `projects/<name>/research_project.json` — per-project config (direction, domain, data, metrics, iterations)
CLAUDEEOF
```

- [ ] **Step 3: Verify scaffold**

```bash
ls .claude/skills/ && ls projects/ && head -5 CLAUDE.md
```
Expected: skills/ and projects/ exist, CLAUDE.md contains the header block.

---

### Task 2: Feishu Notify Skill

**Files:**
- Create: `.claude/skills/feishu-notify/SKILL.md`

- [ ] **Step 1: Write feishu-notify SKILL.md**

```bash
mkdir -p .claude/skills/feishu-notify
cat > .claude/skills/feishu-notify/SKILL.md << 'SKILLEOF'
---
name: feishu-notify
description: Send notifications to Feishu/Lark. Internal utility used by other skills during phase transitions and checkpoints. Supports push-only (webhook) and interactive (bidirectional with bridge) modes. Use when user says "发飞书", "notify feishu", or other skills need status updates.
argument-hint: [event-type] [message-summary]
allowed-tools: Bash(curl *), Bash(cat *), Read
---

# Feishu/Lark Notification

Send a research pipeline notification: **$ARGUMENTS**

## Overview

Internal utility for ERL skills. Other skills call this at phase transitions, iteration completions, anomaly detections, and pipeline completion. Can also be invoked manually via `/feishu-notify`.

Zero-impact: if no `~/.claude/research.json` with feishu config exists, does nothing silently.

## Configuration

Reads `~/.claude/research.json`. If the file does not exist or has no `feishu` key, all Feishu functionality is disabled.

```json
{
  "feishu": {
    "mode": "push",
    "webhook_url": "https://open.feishu.cn/open-apis/bot/v2/hook/YOUR_ID",
    "interactive": {
      "bridge_url": "http://localhost:5000",
      "timeout_seconds": 1800
    }
  }
}
```

| Mode | Config Value | Behavior |
|------|-------------|---------|
| Off | `"off"` or key absent | No-op, return silently |
| Push | `"push"` | Send webhook card, fire-and-forget |
| Interactive | `"interactive"` | Send card + wait for user reply via bridge |

## Workflow

### Step 1: Read Config

```bash
cat ~/.claude/research.json 2>/dev/null
```

- File not found or no `feishu` key → return silently
- `"mode": "off"` → return silently
- `"mode": "push"` → Step 2
- `"mode": "interactive"` → Step 3

### Step 2: Push Notification (webhook)

Parse $ARGUMENTS to determine event type and summary, then send:

```bash
curl -s -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "msg_type": "interactive",
    "card": {
      "header": {
        "title": {"tag": "plain_text", "content": "TITLE"},
        "template": "COLOR"
      },
      "elements": [
        {"tag": "markdown", "content": "BODY"}
      ]
    }
  }'
```

Card templates by event type:

| Event | Title | Color | Body |
|-------|-------|-------|------|
| `phase_done` | Phase Complete: [name] | `blue` | Phase summary, output paths |
| `iteration_done` | Round [N]: [score] | `green` (improved) / `orange` (no change) | Metric delta, decision recommendation |
| `checkpoint` | Waiting for Input | `yellow` | Decision options, context |
| `anomaly` | Training Anomaly | `red` | Anomaly details, auto-handling result |
| `pipeline_done` | Pipeline Complete | `purple` | Final metrics, report path |

Return immediately in push mode — never wait for response.

### Step 3: Interactive Notification

1. Send message to bridge:
```bash
curl -s -X POST "$BRIDGE_URL/send" \
  -H "Content-Type: application/json" \
  -d '{"type": "EVENT_TYPE", "title": "TITLE", "body": "BODY", "options": ["继续", "停", "换方向"]}'
```

2. Wait for reply with timeout:
```bash
curl -s "$BRIDGE_URL/poll?timeout=$TIMEOUT_SECONDS"
```
Returns: `{"reply": "继续"}` or `{"reply": "停"}` or `{"reply": "free text"}` or `{"timeout": true}`

3. On timeout: return `{"timeout": true}` — caller handles auto-proceed fallback.

4. On bridge unreachable: fall back to push mode (if webhook configured) or skip silently.

### Step 4: Verify Delivery

- Push mode: check curl exit code. Non-zero → log warning, do NOT block.
- Interactive mode: return reply JSON to caller.

## Commands (Interactive Mode)

| Reply | Action returned to caller |
|-------|--------------------------|
| `继续` | `{"action": "continue"}` |
| `停` | `{"action": "stop"}` |
| `换方向 X` | `{"action": "pivot", "direction": "X"}` |
| `跑消融 Y` | `{"action": "ablation", "target": "Y"}` |
| Other text | `{"action": "feedback", "content": "..."}` |

## Key Rules

- NEVER block a workflow because Feishu is unreachable
- NEVER require Feishu config — all skills work without it
- Push mode is fire-and-forget
- Interactive timeout = auto-proceed (caller handles this)
- No secrets in notifications (no API keys, tokens, passwords)
SKILLEOF
```

- [ ] **Step 2: Verify skill file is valid**

```bash
head -6 .claude/skills/feishu-notify/SKILL.md
```
Expected: YAML frontmatter with name, description, argument-hint, allowed-tools.

---

### Task 3: Research Init Skill

**Files:**
- Create: `.claude/skills/research-init/SKILL.md`

- [ ] **Step 1: Write research-init SKILL.md**

```bash
mkdir -p .claude/skills/research-init
cat > .claude/skills/research-init/SKILL.md << 'SKILLEOF'
---
name: research-init
description: Initialize a new engineering research project. Creates directory structure, gathers research direction/domain/data/metrics from user, writes research_project.json. Use when user says "新项目", "init research", "开始研究", or wants to start a new research direction.
argument-hint: [research-direction]
allowed-tools: Bash(*), Read, Write, Edit, AskUserQuestion
---

# Research Init

Initialize a new research project: **$ARGUMENTS**

## Constants

- **OUTPUT_DIR = `projects/`** — all project directories live here
- **CONFIG_FILE = `research_project.json`** — project-level configuration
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

```
Project initialized: projects/<name>/

Direction: [direction]
Domain: [domain]
Data: [dataset name, source]
Metrics: [primary + secondary]
Mode: [auto | collaborative]
Max iterations: [N]

Next: /data-survey to inspect the data, then /baseline-build to establish baselines.
→ Or /research-loop to run the full pipeline.
```

## Key Rules

- Never create a project without confirming direction and domain
- Slug project names safely (alphanumeric + underscore only)
- If user provides incomplete info, use sensible defaults and note them
- Always write `research_project.json` before exiting — downstream skills depend on it
SKILLEOF
```

- [ ] **Step 2: Verify**

```bash
head -6 .claude/skills/research-init/SKILL.md
```
Expected: Valid YAML frontmatter.

---

### Task 4: Data Survey Skill

**Files:**
- Create: `.claude/skills/data-survey/SKILL.md`

- [ ] **Step 1: Write data-survey SKILL.md**

```bash
mkdir -p .claude/skills/data-survey
cat > .claude/skills/data-survey/SKILL.md << 'SKILLEOF'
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

Use Python to compute and display:
```
import pandas as pd
import numpy as np

# Load data
df = pd.read_csv("data/...")  # or appropriate loader

# Basic stats
print(f"Samples: {len(df)}")
print(f"Features: {list(df.columns)}")
print(f"Dtypes:\n{df.dtypes}")
print(f"Missing values:\n{df.isnull().sum()}")
print(f"Target distribution:\n{df[target_col].describe()}")
```

For graph data:
```
import torch
data = torch.load("data/graph.pt")
print(f"Nodes: {data.x.shape[0]}, Edges: {data.edge_index.shape[1]}")
print(f"Node features dim: {data.x.shape[1]}")
print(f"Classes: {data.y.unique().shape[0]}")
```

### Step 4: Cleartext Display (CRITICAL)

For non-plaintext formats (Parquet, HDF5, .npy, .pkl, etc.), display the first SAMPLE_ROWS rows as a Markdown table or JSON block:

```
## Data Preview (first 5 samples)

| col1 | col2 | col3 | target |
|------|------|------|--------|
| 0.12 | 3.4  | catA | 1.0    |
| 0.34 | 2.1  | catB | 0.0    |
...
```

For tensor/array data, use `print()` to show actual values.

### Step 5: Preprocessing Recommendations

Based on the data inspection, recommend:
- Normalization/standardization needs
- Missing value handling
- Feature encoding (categorical, temporal)
- Train/val/test split strategy
- Any data quality issues found

### Step 6: Write DATA_SURVEY.md

Output structure:
```markdown
# Data Survey: [dataset name]

## Source
- Origin: [public dataset URL / local path]
- Format: [csv / parquet / ...]
- Downloaded to: [path]

## Overview
- Samples: [N]
- Features: [list with types]
- Target: [column name], distribution: [stats]
- Missing values: [summary]

## Data Preview
[cleartext examples as Markdown table]

## Statistics
[descriptive stats for key columns]

## Preprocessing Recommendations
1. [recommendation 1]
2. [recommendation 2]
...

## Next Step
→ /baseline-build
```

## Key Rules

- ALWAYS display cleartext examples for non-plaintext formats — the user must be able to see what the data looks like
- Never load entire dataset into memory if >1GB — use streaming/chunking
- If download fails, suggest alternative sources or ask user to provide locally
- Report data quality issues (missing values, class imbalance, outliers) proactively
SKILLEOF
```

- [ ] **Step 2: Verify**

```bash
head -6 .claude/skills/data-survey/SKILL.md
```

---

### Task 5: Baseline Build Skill

**Files:**
- Create: `.claude/skills/baseline-build/SKILL.md`

- [ ] **Step 1: Write baseline-build SKILL.md**

```bash
mkdir -p .claude/skills/baseline-build
cat > .claude/skills/baseline-build/SKILL.md << 'SKILLEOF'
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
SOTA: GRU4Rec, SR-GNN, Bert4Rec, SASRec+

### Graph Neural Networks
Classic: GCN, GAT, GraphSAGE, GIN
SOTA: GATv2, PNA, GraphGPS, SGC

## Workflow

### Step 1: Load Context

Read `research_project.json` for domain and metrics.
Read `DATA_SURVEY.md` for data dimensions, task type, target format.

### Step 2: Search for Methods

For each domain, search for recent methods:
```
WebSearch: "[domain] state of the art methods 2025 2026 benchmark"
WebSearch: "[domain] [specific task] best performing architectures"
```

Build a list of candidate baselines (classic + SOTA), with brief descriptions and expected metric ranges.

### Step 3: Present Baseline Selection to User

Present the candidate list with brief rationale:
```
Available baselines for [domain]:

Classic:
1. [Method A] — [1-sentence description, expected performance range]
2. [Method B] — ...

SOTA:
3. [Method C] — ...
4. [Method D] — ...

Recommended: Methods 1, 2, 3, 4 (good coverage of classic → SOTA)
Which baselines should I implement? (Or "all" for all listed)
```

Also support config-driven selection: user can specify in `research_project.json`:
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
3. Include: model.py, train.py, config.yaml (or argparse in train.py)
4. Each script must: fix random seed, use argparse for all hyperparams, save results as JSON/CSV

Example GNN baseline structure:
```
baselines/gcn/
├── model.py       # GCN using Linear + matmul (not GCNConv)
├── train.py       # Training loop with argparse
└── README.md      # Reproduction command
```

### Step 5: Write BASELINE_REPORT.md

```markdown
# Baseline Report: [domain]

## Domain: [gnn | time_series | recommendation]
## Data: [dataset name from DATA_SURVEY.md]
## Date: [today]

## Selected Baselines

### Classic
| # | Method | Key Idea | Expected [metric] Range |
|---|--------|----------|------------------------|
| 1 | [name] | [1 line] | [range] |

### SOTA
| # | Method | Key Idea | Expected [metric] Range |
|---|--------|----------|------------------------|
| 3 | [name] | [1 line] | [range] |

## Implementation Notes
- All models use torch basic ops only
- Code in `baselines/<name>/`
- Reproduction: `cd baselines/<name> && python train.py --data ../../data/ --epochs 100`

## Custom Methods (if any)
[listed from research_project.json baselines.custom_methods]

## Next Step
→ /method-design (or /research-loop to continue automatically)
```

## Key Rules

- Implement at most MAX_BASELINES in full — more is counterproductive
- Reuse data loading code across baselines — write a shared `data_utils.py` in `baselines/`
- Each baseline must be independently runnable with a single command
- Report expected metric ranges from literature, not just guesses
SKILLEOF
```

- [ ] **Step 2: Verify**

```bash
head -6 .claude/skills/baseline-build/SKILL.md
```

---

### Task 6: Method Design Skill

**Files:**
- Create: `.claude/skills/method-design/SKILL.md`

- [ ] **Step 1: Write method-design SKILL.md**

```bash
mkdir -p .claude/skills/method-design
cat > .claude/skills/method-design/SKILL.md << 'SKILLEOF'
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

Read in order of priority:
1. `research_project.json` — domain, metrics, iteration count
2. `DATA_SURVEY.md` — data characteristics
3. `BASELINE_REPORT.md` — best baseline metrics, method details
4. `ANALYSIS_REPORT.md` (if exists) — prior round results
5. `ITERATION_LOG.md` (if exists) — what was tried before
6. `METHOD_DESIGN.md` from prior round (if exists) — prior design context

### Step 2: Analyze Improvement Opportunities

Based on best baseline and prior results, identify:
1. **What's the current bottleneck?** — accuracy ceiling? training instability? overfitting? underfitting? speed?
2. **What patterns from SOTA aren't captured by current baselines?**
3. **What structural properties of the data are underutilized?** — temporal dependencies, graph topology, user-item interactions

### Step 3: Generate Hypothesis

State explicitly:
```
Hypothesis: [specific change] will improve [specific metric] by [estimated delta] because [mechanism reasoning]

Example: "Adding dilated temporal convolutions after the attention block will improve MSE by 5-10%
because the current model's fixed attention window truncates long-range dependencies present in hourly load data"
```

### Step 4: Design Architecture

Describe the proposed changes with enough detail for implementation:

```markdown
## Architecture Changes

### Current (Baseline)
- Encoder: Multi-head self-attention with window=96
- Decoder: Linear projection
- Loss: MSE

### Proposed
- Encoder: Add DilatedConvBlock after attention
  - 3 stacked dilated conv1d layers (dilation=2,4,8, kernel=3)
  - Residual connection around the block
- Decoder: unchanged
- Loss: MSE + 0.1 * smoothness_regularization
```

### Step 5: Provide Code Skeleton

Write key code snippets using ONLY torch basic ops:

```python
class DilatedConvBlock(nn.Module):
    def __init__(self, d_model, kernel_size=3):
        super().__init__()
        self.conv1 = nn.Conv1d(d_model, d_model, kernel_size, dilation=2, padding=2)
        self.conv2 = nn.Conv1d(d_model, d_model, kernel_size, dilation=4, padding=4)
        self.conv3 = nn.Conv1d(d_model, d_model, kernel_size, dilation=8, padding=8)
        self.norm = nn.LayerNorm(d_model)

    def forward(self, x):
        # x: (B, L, D) → (B, D, L) for conv1d
        residual = x
        x = x.transpose(1, 2)
        x = F.relu(self.conv1(x))
        x = F.relu(self.conv2(x))
        x = F.relu(self.conv3(x))
        x = x.transpose(1, 2)  # (B, D, L) → (B, L, D)
        x = self.norm(x + residual)
        return x
```

### Step 6: Define Experiment Grid

```markdown
## Experiment Plan

| Run ID | Config | Seeds | Est. GPU-hrs |
|--------|--------|-------|-------------|
| R[iteration]_baseline | baseline best config | [42, 123, 456] | 2h |
| R[iteration]_method | proposed changes | [42, 123, 456] | 2.5h |
| R[iteration]_ablation_kernel | kernel_size=3,5,7 | [42] | 1.5h |
```

### Step 7: Write METHOD_DESIGN.md

```markdown
# Method Design: Round [N]

## Hypothesis
[explicit hypothesis statement]

## Architecture
[description + code skeleton]

## Expected Impact
- Primary metric ([name]): expected improvement [X]%
- Secondary metrics: [expected changes]
- Compute cost: ~[Y] GPU-hours

## Experiment Grid
[table from Step 6]

## Dependencies
- Requires: baselines/[best_baseline]/ for base code
- Modifies: [list files to change]

## Next Step
→ /code-review
```

## Key Rules

- Every method design MUST have an explicit, testable hypothesis
- All code snippets MUST use torch basic ops
- Reference specific files from baseline implementations — don't design in a vacuum
- If prior iterations exist, explain how this round builds on or differs from them
SKILLEOF
```

- [ ] **Step 2: Verify**

```bash
head -6 .claude/skills/method-design/SKILL.md
```

---

### Task 7: Code Review Skill

**Files:**
- Create: `.claude/skills/code-review/SKILL.md`

- [ ] **Step 1: Write code-review SKILL.md**

```bash
mkdir -p .claude/skills/code-review
cat > .claude/skills/code-review/SKILL.md << 'SKILLEOF'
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

1. **Random seed fixed and controllable**
   ```
   grep -n "seed\|random\|manual_seed" train.py model.py
   ```
   Seed must be an argparse argument, not hardcoded.

2. **All hyperparameters configurable via argparse**
   ```
   grep -n "add_argument" train.py
   ```
   Every hyperparameter from METHOD_DESIGN.md must be an argparse argument with a default.

3. **Results saved as JSON/CSV**
   Must have `json.dump` or `pd.DataFrame.to_csv` in eval code.
   Results MUST be machine-parseable.

4. **Evaluation uses dataset ground truth, NOT model output as ground truth**
   ```
   grep -n "ground_truth\|labels\|targets\|y_true" eval.py train.py
   ```
   Verify: ground truth comes from the dataset split, not from another model's predictions.

5. **Torch basic ops only**
   Scan all model files for disallowed imports:
   ```
   grep -rn "nn.Transformer\|nn.MultiheadAttention\|nn.GRU\|nn.LSTM\|nn.RNN\|GCNConv\|GATConv\|SAGEConv\|GINConv" method/ baselines/
   ```
   If any found → CRITICAL, must rewrite with basic ops.

### MAJOR (should pass)

6. **Method matches METHOD_DESIGN.md**
   Compare the implemented architecture against the design doc.
   Are all proposed changes implemented? Any extra unplanned changes?

7. **Data loading consistent with DATA_SURVEY.md**
   Same split ratios, same preprocessing, same target column.

8. **Loss function matches method design**

### MINOR (nice to have)

9. **Progress logging during training** (tqdm or periodic prints)
10. **Gradient clipping or other stability measures**
11. **Checkpoint saving for best model**

## Workflow

### Step 1: Collect Files to Review

Read METHOD_DESIGN.md to get expected file changes.
Find all modified/new `.py` files in `method/` and `baselines/`.

### Step 2: Run Checklist

Go through each item in order. Document findings inline.

### Step 3: Optional Cross-Model Review

If CROSS_MODEL_REVIEW is true and mcp__llm_chat is available, send the code to a second model for independent review:

```
mcp__llm_chat:
  prompt: |
    Review this experiment code for logic bugs and correctness.
    Method design: [paste METHOD_DESIGN.md]
    Code: [paste key files]
    Check specifically: correctness of loss, data flow, eval metrics.
```

### Step 4: Write CODE_REVIEW.md

```markdown
# Code Review: Round [N] — [PASS / FIX_REQUIRED]

## Review Iteration: [1/2/3]

## Checklist Results

### CRITICAL
- [PASS/FAIL] Random seed controllable
- [PASS/FAIL] Hyperparameters via argparse
- [PASS/FAIL] Results saved as JSON/CSV
- [PASS/FAIL] Eval uses ground truth
- [PASS/FAIL] Torch basic ops only

### MAJOR
- [PASS/FAIL] Matches METHOD_DESIGN.md
- [PASS/FAIL] Data loading consistent
- [PASS/FAIL] Loss function correct

### MINOR
- [PASS/FAIL] Progress logging
- [PASS/FAIL] Stability measures
- [PASS/FAIL] Checkpoint saving

## Issues Found

### [CRITICAL|MAJOR|MINOR] Issue [N]: [title]
- File: [path:line]
- Problem: [description]
- Fix: [specific code change needed]

## Verdict: [PASS / FIX_REQUIRED]

[If PASS]: All checks passed. Ready for /run-experiment.
[If FIX_REQUIRED (round 1-2)]: Fix the issues above and re-run /code-review.
[If FIX_REQUIRED (round 3)]: 3 rounds of fixes attempted. Escalating to user — review manually or override gate.
```

## Key Rules

- CRITICAL failures always block deployment — never skip
- If torch ops violation found, show the exact line and suggest the basic-op rewrite
- Cross-model review is advisory — don't block on it if the second model is unavailable
- After 3 FIX_REQUIRED rounds, escalate to user with a clear summary
SKILLEOF
```

- [ ] **Step 2: Verify**

```bash
head -6 .claude/skills/code-review/SKILL.md
```

---

### Task 8: Run Experiment Skill

**Files:**
- Create: `.claude/skills/run-experiment/SKILL.md`

- [ ] **Step 1: Write run-experiment SKILL.md**

```bash
mkdir -p .claude/skills/run-experiment
cat > .claude/skills/run-experiment/SKILL.md << 'SKILLEOF'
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
- **METRICS_FILE = `metrics.jsonl`** — per-run metrics log file
- **CHECKPOINT_DIR = `checkpoints/`** — model weight storage

## Workflow

### Step 1: Gate Check

Read `CODE_REVIEW.md`. If verdict is not PASS:
- Report: "Code review not passed. Fix issues and re-run /code-review first."
- Stop here.

### Step 2: Read Config

Load GPU configuration from:
1. `~/.claude/research.json` → `compute` section
2. Fallback: auto-detect available GPUs

```bash
nvidia-smi --query-gpu=index,memory.free --format=csv,noheader,nounits
```

### Step 3: Parse Experiment Grid

Read METHOD_DESIGN.md for the experiment grid table.
Extract: run IDs, configs, seeds, estimated GPU-hours.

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

For multi-seed parallel runs, launch all seeds simultaneously across different GPUs.

If running in background is needed:
```bash
nohup bash -c 'CUDA_VISIBLE_DEVICES=<gpu_id> python train.py ...' > checkpoints/<run_id>/train.log 2>&1 &
echo $! > checkpoints/<run_id>/pid.txt
```

### Step 5: Log Launch

Write to `TRAINING_LOG.md`:

```markdown
# Training Log

## Run: R1_baseline — [timestamp]
- Status: RUNNING
- GPU: 0
- Command: `python train.py --seed 42 ...`
- Log: checkpoints/R1_baseline/train.log
- PID: [pid]
- Est. duration: 2h

## Run: R1_method — [timestamp]
- Status: RUNNING
- GPU: 1
- ...
```

### Step 6: Feishu Notification

Check `~/.claude/research.json` for feishu config:
- If push mode configured: send experiment launch notification
- If interactive: not needed here (experiments run long, no user interaction)
- If absent/off: skip silently

### Step 7: Wait and Collect

After experiments complete:
1. Parse metrics from each `metrics/<run_id>.jsonl`
2. Copy best checkpoint to `checkpoints/<run_id>/best.pt`
3. Update TRAINING_LOG.md with final metrics and status

## Output Files

Per run:
- `checkpoints/<run_id>/best.pt` — best model weights
- `checkpoints/<run_id>/train.log` — full training output
- `metrics/<run_id>.jsonl` — per-epoch metrics (JSON Lines)

Format of `metrics.jsonl`:
```json
{"epoch": 1, "train_loss": 0.523, "val_loss": 0.487, "val_mse": 0.312}
{"epoch": 2, "train_loss": 0.412, "val_loss": 0.398, "val_mse": 0.287}
...
```

## Key Rules

- Always verify CODE_REVIEW.md PASS before launching
- Each run gets its own subdirectory under checkpoints/
- All metrics logged as JSON for machine parsing by /result-analyze
- If a run crashes, record the error in TRAINING_LOG.md and continue with remaining runs
- Never exceed available GPU memory — check nvidia-smi before assigning
SKILLEOF
```

- [ ] **Step 2: Verify**

```bash
head -6 .claude/skills/run-experiment/SKILL.md
```

---

### Task 9: Monitor Training Skill

**Files:**
- Create: `.claude/skills/monitor-training/SKILL.md`

- [ ] **Step 1: Write monitor-training SKILL.md**

```bash
mkdir -p .claude/skills/monitor-training
cat > .claude/skills/monitor-training/SKILL.md << 'SKILLEOF'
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

Read `TRAINING_LOG.md` for runs with status RUNNING.
Check PIDs are still alive:
```bash
kill -0 <pid> 2>/dev/null && echo "alive" || echo "dead"
```

### Step 2: Check GPU Status

```bash
nvidia-smi --query-gpu=index,memory.used,memory.total,utilization.gpu --format=csv,noheader,nounits
```

Flag if GPU utilization < 10% (stalled process) or memory usage anomalous.

### Step 3: Check Metrics

For each running experiment, tail the last 10 lines of `metrics/<run_id>.jsonl`:

```python
import json

with open(f"metrics/{run_id}.jsonl") as f:
    lines = f.readlines()

metrics = [json.loads(l) for l in lines[-50:]]
train_losses = [m['train_loss'] for m in metrics]
val_losses = [m.get('val_loss', 0) for m in metrics]
```

### Step 4: Anomaly Detection

Check each run for:

**NaN/Inf loss:**
```
If any loss is NaN or Inf → CRITICAL ANOMALY
Action: kill process, mark FAILED in TRAINING_LOG.md
```

**Divergence:**
```
If current_loss > DIVERGENCE_FACTOR * min_loss_so_far → DIVERGENCE
Action: kill process, mark FAILED, note possible cause (lr too high)
```

**Plateau:**
```
If no improvement in val_loss for PLATEAU_PATIENCE epochs → PLATEAU
Action: mark WARNING in TRAINING_LOG.md, do NOT kill (may recover with scheduler)
```

**Overfitting:**
```
If val_loss / train_loss > OVERFITTING_RATIO → OVERFITTING
Action: mark WARNING, suggest regularization or early stopping
```

### Step 5: Update TRAINING_LOG.md

For each check cycle, update the run status and latest metrics:

```markdown
## Run: R1_baseline — [timestamp updated]
- Status: RUNNING | COMPLETED | FAILED | WARNING
- Latest: epoch 45/100, train_loss: 0.234, val_loss: 0.312
- Best: epoch 32, val_loss: 0.287
- GPU: 0, mem: 8.2/24.0 GB, util: 95%
- Anomalies: [none | PLATEAU at epoch 40 | etc.]
```

### Step 6: Feishu Anomaly Notification

If anomaly detected and feishu push mode is configured:
- Send `anomaly` event card with details:
  - Run ID, anomaly type, current metrics, auto-action taken
- Never wait for reply in push mode

### Step 7: Completion Detection

When all runs have status COMPLETED or FAILED:
- Update TRAINING_LOG.md with final summary
- Flag: ready for /result-analyze

## Key Rules

- Never check more frequently than CHECK_INTERVAL — avoid thrashing
- Kill NaN/divergence runs immediately — don't waste GPU time
- Only warn on plateau/overfitting — the scheduler may recover
- If a process is dead but status says RUNNING, mark CRASHED with last known metrics
SKILLEOF
```

- [ ] **Step 2: Verify**

```bash
head -6 .claude/skills/monitor-training/SKILL.md
```

---

### Task 10: Result Analyze Skill

**Files:**
- Create: `.claude/skills/result-analyze/SKILL.md`

- [ ] **Step 1: Write result-analyze SKILL.md**

```bash
mkdir -p .claude/skills/result-analyze
cat > .claude/skills/result-analyze/SKILL.md << 'SKILLEOF'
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

Parse into structured data (Python dict with run_id → best metrics).

### Step 2: Build Comparison Table

For the current iteration:

```markdown
## Round [N] Results

| Run | [Primary Metric] | [Secondary 1] | [Secondary 2] | Best Epoch | Status |
|-----|:---------------:|:------------:|:------------:|:----------:|:------:|
| baseline | X.XXX | Y.YYY | Z.ZZZ | 32 | DONE |
| method (seed 42) | X.XXX | Y.YYY | Z.ZZZ | 45 | DONE |
| method (seed 123) | X.XXX | Y.YYY | Z.ZZZ | 38 | DONE |
| method (seed 456) | X.XXX | Y.YYY | Z.ZZZ | 41 | DONE |

**Method avg ± std**: X.XXX ± 0.0XX
```

### Step 3: Delta vs Baseline

```markdown
## Improvement vs Best Baseline

| Metric | Baseline | Our Method | Delta | % Change |
|--------|:-------:|:----------:|:-----:|:--------:|
| [primary] | X.XXX | X.XXX | -0.026 | -9.1% ↓ |
| [secondary 1] | Y.YYY | Y.YYY | -0.024 | -7.0% ↓ |

Verdict: [IMPROVED / FLAT / REGRESSED]
```

### Step 4: Historical Trend (if prior rounds exist)

```markdown
## Iteration History

| Round | Method | [Primary] | Δ from Baseline | Δ from Prev Round |
|-------|--------|:---------:|:---------------:|:-----------------:|
| 1 | Baseline only | 0.312 | — | — |
| 2 | +DilatedConv | 0.287 | -8.0% | -8.0% |
| 3 | +PosEncoding | 0.261 | -16.3% | -9.1% |
```

### Step 5: Ablation Analysis

If the current round has ablation runs:

```markdown
## Ablation: [Component Name]

| Variant | [Primary] | Δ from Full Method |
|---------|:---------:|:------------------:|
| Full method | X.XXX | — |
| — kernel_size=3 only | X.XXX | +0.0XX |
| — dilation | X.XXX | +0.0XX |
| — residual connection | X.XXX | +0.0XX |

Key finding: [component] contributes [X]% of total improvement.
```

### Step 6: Flag Anomalies

- **Regression**: metric worse than prior round
- **Instability**: high variance across seeds (std > 2× baseline std)
- **Overfitting**: large gap between train and val metrics
- **Failed runs**: any run with status FAILED/CRASHED

### Step 7: Write ANALYSIS_REPORT.md

```markdown
# Analysis Report: Round [N]

## Summary
[2-3 sentences: what was tried, what happened, key number]

## Results
[comparison table from Step 2]

## Delta vs Baseline
[table from Step 3]

## Historical Trend
[table from Step 4, if applicable]

## Ablation
[table from Step 5, if applicable]

## Anomalies
[list from Step 6, or "none"]

## Interpretation
[why the results turned out this way]

## Next Step
→ /iterate-decide
```

## Key Rules

- Always report mean ± std across seeds — single-seed results are unreliable
- Never cherry-pick best seed as "the result" — report all seeds
- Flag regression immediately — don't soften bad results
- If a run failed, note it but still analyze completed runs
SKILLEOF
```

- [ ] **Step 2: Verify**

```bash
head -6 .claude/skills/result-analyze/SKILL.md
```

---

### Task 11: Iterate Decide Skill

**Files:**
- Create: `.claude/skills/iterate-decide/SKILL.md`

- [ ] **Step 1: Write iterate-decide SKILL.md**

```bash
mkdir -p .claude/skills/iterate-decide
cat > .claude/skills/iterate-decide/SKILL.md << 'SKILLEOF'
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
Conditions:
- Primary metric improved vs baseline AND vs prior round (if exists)
- Not at max_iterations
- Suggested improvement direction exists

### PIVOT
Conditions:
- Primary metric flat or regressed for 2+ consecutive rounds
- OR anomaly suggests fundamental issue with approach
- AND alternative approaches exist

### STOP
Conditions:
- Primary metric target reached (user-defined or inferred)
- OR max_iterations reached
- OR all reasonable alternatives exhausted

## Workflow

### Step 1: Load Context

Read:
1. `ANALYSIS_REPORT.md` — current round results
2. `ITERATION_LOG.md` — full iteration history
3. `research_project.json` — max_iterations, current iteration, mode

### Step 2: Evaluate

Check improvement:
```
if current_best > historical_best + improvement_threshold:
    trend = "IMPROVING"
elif current_best ≈ historical_best:
    trend = "FLAT"
else:
    trend = "REGRESSING"
```

Check iteration budget:
```
if iteration >= max_iterations:
    budget = "EXHAUSTED"
else:
    budget = f"{max_iterations - iteration} remaining"
```

### Step 3: Generate Decision

For CONTINUE:
```markdown
## Decision: CONTINUE

### Rationale
[Primary metric] improved by [X]% over [baseline/prior round].
Trend is positive. [N] iterations remaining in budget.

### Suggested Next Direction
1. [Specific improvement to try]
2. [Alternative angle]
3. [Risk to watch for]

### Next Round Hypothesis
"Doing [X] should further improve [metric] by [Y]% because [reason]"
```

For PIVOT:
```markdown
## Decision: PIVOT

### Rationale
[Primary metric] has been [flat/regressing] for [N] rounds.
Current approach: [what's not working]

### Alternative Approaches
1. [Alt approach A] — expected impact, risk
2. [Alt approach B] — expected impact, risk
3. [Alt approach C] — expected impact, risk

### Recommended
[Which alternative and why]
```

For STOP:
```markdown
## Decision: STOP

### Rationale
[Target reached / max iterations exhausted / all alternatives tried]

### Final Status
- Best metric: [value] (baseline: [baseline_value], improvement: [X]%)
- Rounds completed: [N]
- Best method: [name, round]

### Next
→ /report-generate to produce final deliverables
```

### Step 4: Write DECISION.md

Write the decision document using the template from Step 3.

### Step 5: Update ITERATION_LOG.md

Append the round's entry:

```markdown
## Round [N] — [timestamp]

### Rationale
[Why this approach was tried]

### Changes
- [file changes made]

### Results
[Key metrics with delta]

### Decision
[CONTINUE / PIVOT / STOP] — [one-line reason]
```

### Step 6: Update research_project.json

Set `status` to the decision value and increment `iteration` counter.

### Step 7: Feishu Checkpoint (collaborative mode)

If mode is collaborative and feishu interactive is configured:
- Push checkpoint card with decision and options
- Wait for user reply (or timeout → auto-proceed with recommendation)
- If user overrides, update DECISION.md accordingly

## Key Rules

- Never decide CONTINUE if metrics regressed for 2+ rounds
- PIVOT must list concrete alternatives, not vague suggestions
- STOP at max_iterations even if happy with results — don't chase diminishing returns
- Always append to ITERATION_LOG.md for full history
SKILLEOF
```

- [ ] **Step 2: Verify**

```bash
head -6 .claude/skills/iterate-decide/SKILL.md
```

---

### Task 12: Report Generate Skill

**Files:**
- Create: `.claude/skills/report-generate/SKILL.md`

- [ ] **Step 1: Write report-generate SKILL.md**

```bash
mkdir -p .claude/skills/report-generate
cat > .claude/skills/report-generate/SKILL.md << 'SKILLEOF'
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

Read all project files:
- `research_project.json`
- `DATA_SURVEY.md`
- `BASELINE_REPORT.md`
- `ITERATION_LOG.md`
- All `ANALYSIS_REPORT.md`-style files (may be named per-round)
- All `DECISION.md` files

### Step 2: Find Best Model

Scan all `checkpoints/*/best.pt` files. Determine best by:
1. Parse all `metrics/*.jsonl` files
2. Find the run with best primary metric on validation set
3. Copy that checkpoint to `outputs/best_model.pt`

### Step 3: Merge Metrics History

```python
import json
import glob

all_metrics = {}
for f in sorted(glob.glob("metrics/*.jsonl")):
    run_id = f.split("/")[-1].replace(".jsonl", "")
    with open(f) as fh:
        all_metrics[run_id] = [json.loads(l) for l in fh if l.strip()]

with open("outputs/metrics_history.json", "w") as fh:
    json.dump(all_metrics, fh, indent=2)
```

### Step 4: Write REPORT.md

```markdown
# Research Report: [Direction]

**Date**: [start] → [end]
**Domain**: [gnn | time_series | recommendation]
**Mode**: [auto | collaborative]
**Rounds**: [N]

## 1. Problem Definition
[From research_project.json direction + any pivots]

## 2. Data
[From DATA_SURVEY.md — summary + cleartext examples]

## 3. Baselines
[From BASELINE_REPORT.md — methods + expected ranges]

## 4. Iteration History

[Each round from ITERATION_LOG.md, compacted:]

### Round 1 — [timestamp]
- **Hypothesis**: [what was tried]
- **Changes**: [key code changes]
- **Result**: [metric delta]
- **Decision**: [CONTINUE/PIVOT/STOP]

### Round 2 — ...
...

## 5. Best Results

| Metric | Best Baseline | Our Best | Improvement |
|--------|:------------:|:--------:|:-----------:|
| [primary] | X.XXX | X.XXX | -X.X% |
| [secondary] | Y.YYY | Y.YYY | -Y.Y% |

Best model: `outputs/best_model.pt` (from Round [N], Run [run_id], seed [S])

## 6. Key Findings
1. [Finding 1 — what worked and why]
2. [Finding 2 — what didn't work and why]
3. [Finding 3 — surprising result]

## 7. Ablation Summary
[If ablation studies were run — which components matter most]

## 8. Limitations
- [Known limitation 1]
- [Known limitation 2]

## 9. Future Directions
- [Direction 1 — most promising unexplored path]
- [Direction 2]
- [Direction 3]
```

### Step 5: Copy Code and Logs

```bash
cp -r method/ outputs/code/
cp ITERATION_LOG.md outputs/
```

### Step 6: Feishu Pipeline Done Notification

If feishu is configured, send `pipeline_done` event with:
- Final metrics summary
- Output paths
- Best model location

### Step 7: Final Summary

Display to user:
```
Research complete: projects/<name>/

Rounds: [N]
Best [primary_metric]: [value] (improvement: [X]% vs baseline)
Best model: outputs/best_model.pt
Report: outputs/REPORT.md

Total GPU time: ~[X] hours
```

## Key Rules

- Best model selection must be based on validation metrics, never test
- REPORT.md must include the iteration journey — not just final numbers
- If multiple metrics conflict (e.g., MSE improved but MAE regressed), flag this
- Code copy must be the exact version that produced the best result
SKILLEOF
```

- [ ] **Step 2: Verify**

```bash
head -6 .claude/skills/report-generate/SKILL.md
```

---

### Task 13: Research Loop (Master Skill)

**Files:**
- Create: `.claude/skills/research-loop/SKILL.md`

- [ ] **Step 1: Write research-loop SKILL.md**

```bash
mkdir -p .claude/skills/research-loop
cat > .claude/skills/research-loop/SKILL.md << 'SKILLEOF'
---
name: research-loop
description: Master orchestrator for the Engineering Research Loop. Chains Phase 1 (Scope) → Phase 2 (Implement) → Phase 3 (Experiment) → Phase 4 (Analyze) in a loop until STOP. Supports auto and collaborative modes. Use when user says "开始研究", "research loop", "auto research", or wants the full autonomous pipeline.
argument-hint: [research-direction] — mode: auto|collaborative
allowed-tools: Bash(*), Read, Write, Edit, Grep, Glob, Skill(*)
---

# Engineering Research Loop

Run the full research pipeline: **$ARGUMENTS**

## Overview

ERL master orchestrator. Chains all phases into an autonomous or collaborative loop:

```
Phase 1 (once): /data-survey → /baseline-build
     ↓
Phase 2 → Phase 3 → Phase 4 (loop)
     ↑                                  ↓
     └──── CONTINUE / PIVOT ←───────────┘
                                          STOP → /report-generate
```

## Constants

- **MODE = auto | collaborative** — from CLI arg, project config, or global config (priority order)
- **MAX_ITERATIONS = 8** — from config
- **TERMINAL_INTERRUPT_WINDOW = 10** — seconds to interrupt in auto mode
- **CHECKPOINT_TIMEOUT = 1800** — seconds (30 min) to wait for user reply in collaborative mode

## Mode Resolution

1. Check CLI args: `— mode: auto` or `— mode: collaborative`
2. Check `research_project.json` `mode` field
3. Check `~/.claude/research.json` `defaults.mode`
4. Default: `collaborative`

Similarly for `max_iterations` and other overridable params.

## Workflow

### Phase 0: Init Check

If no `research_project.json` exists in the project:
- Invoke `/research-init "$ARGUMENTS"` to create one
- Wait for completion

### Phase 1: Scope (run once)

**Step 1.1: Data Survey**
```
Invoke: /data-survey
Output: DATA_SURVEY.md
```

**Step 1.2: Baseline Build**
```
Invoke: /baseline-build
Output: BASELINE_REPORT.md, baselines/
```

**🚦 Checkpoint (collaborative only):**
Present baseline summary. Ask if user wants to adjust baseline selection before proceeding.
Auto mode: skip, proceed directly.

### Loop: Phases 2-4

```
iteration = 0
while iteration < max_iterations:
    # Phase 2: Implement
    Invoke: /method-design
    Output: METHOD_DESIGN.md

    Invoke: /code-review
    Output: CODE_REVIEW.md
    If FIX_REQUIRED after 3 rounds → escalate, break

    # Phase 3: Experiment
    Invoke: /run-experiment
    Invoke: /monitor-training
    Output: TRAINING_LOG.md, checkpoints/, metrics/

    # Phase 4: Analyze
    Invoke: /result-analyze
    Output: ANALYSIS_REPORT.md

    Invoke: /iterate-decide
    Output: DECISION.md, ITERATION_LOG.md (updated)

    # Loop control
    if DECISION == STOP:
        Invoke: /report-generate
        break
    elif DECISION == PIVOT:
        iteration += 1
        continue  # new direction, Phase 2 again
    elif DECISION == CONTINUE:
        iteration += 1
        continue  # improve current, Phase 2 again

    # Feishu notification
    Send iteration_done event

    # Checkpoint (collaborative only)
    If collaborative mode: present decision, wait for user input
```

### Checkpoint Behavior

**auto mode:**
- Print phase/iteration summary to terminal
- 10-second interrupt window: "Press any key to intervene..."
- If key pressed → pause, ask user for instruction
- If no key → auto-proceed
- Feishu: push notification only (fire-and-forget)

**collaborative mode:**
- Print checkpoint to terminal AND send Feishu interactive card
- Wait for user reply via terminal or Feishu
- Terminal input takes priority over Feishu input
- Timeout after CHECKPOINT_TIMEOUT seconds → auto-proceed with recommended decision
- Save state to `research_project.json` on each checkpoint
- User can say "停飞书" to switch to terminal-only interaction

### Resume from Crash

If the pipeline is interrupted (session crash, Ctrl+C, etc.):
- `research_project.json` `status` field records the last completed phase
- On next `/research-loop`, read status and resume from that point
- Status values: `initialized` → `scoping` → `implementing` → `experimenting` → `analyzing` → `done`

### Feishu Integration

Route to `/feishu-notify` at these events:
- `phase_done` — after each phase completes
- `iteration_done` — after each iteration's DECISION
- `checkpoint` — at collaborative mode decision gates
- `anomaly` — on training anomalies (delegated from /monitor-training)
- `pipeline_done` — after /report-generate completes

Mode binding:
- auto mode → feishu push mode (notifications, no waiting)
- collaborative mode → feishu interactive mode (notifications + await reply)

If feishu config is absent or disabled, all notifications are silently skipped.

## Key Rules

- **Phase 1 runs once.** Even on PIVOT, don't re-run data survey. Only re-run baseline-build if user requests new baselines.
- **Don't loop forever.** Hard stop at max_iterations regardless of results.
- **State after every checkpoint.** `research_project.json` status field enables crash recovery.
- **auto mode is truly autonomous** — only terminal interrupt window, no other blocking.
- **collaborative mode timeout = auto-proceed** — never hang forever waiting for user.
- **Feishu is always optional.** If unreachable, log warning, continue.
SKILLEOF
```

- [ ] **Step 2: Verify**

```bash
head -6 .claude/skills/research-loop/SKILL.md
```

---

### Task 14: Integration Verification

**Files:**
- Modify: None (verification only)

- [ ] **Step 1: Verify all skills are discoverable**

```bash
ls -la .claude/skills/*/SKILL.md | wc -l
```
Expected: 11 (research-loop, research-init, data-survey, baseline-build, method-design, code-review, run-experiment, monitor-training, result-analyze, iterate-decide, report-generate, feishu-notify)

Wait, that's 12 including feishu-notify. Let me recount: 1 loop + 1 init + 1 data-survey + 1 baseline-build + 1 method-design + 1 code-review + 1 run-experiment + 1 monitor-training + 1 result-analyze + 1 iterate-decide + 1 report-generate + 1 feishu-notify = 12.

Actually looking at the spec again, it lists: research-loop, research-init, data-survey, baseline-build, method-design, code-review, run-experiment, monitor-training, result-analyze, iterate-decide, report-generate, feishu-notify — that's 12 files.

- [ ] **Step 1 (corrected): Verify all 12 skills are discoverable**

```bash
ls .claude/skills/*/SKILL.md | wc -l
```
Expected: 12

- [ ] **Step 2: Verify artifact contracts are consistent**

Check that each producing skill writes to the correct path and each consuming skill reads from it:

| Skill | Writes | Read by |
|-------|--------|---------|
| data-survey | DATA_SURVEY.md | baseline-build, method-design |
| baseline-build | BASELINE_REPORT.md | method-design, result-analyze |
| method-design | METHOD_DESIGN.md | code-review, run-experiment |
| code-review | CODE_REVIEW.md | run-experiment |
| run-experiment | TRAINING_LOG.md, metrics/ | monitor-training, result-analyze |
| monitor-training | TRAINING_LOG.md (updates) | result-analyze |
| result-analyze | ANALYSIS_REPORT.md | iterate-decide, report-generate |
| iterate-decide | DECISION.md, ITERATION_LOG.md | research-loop, report-generate |
| report-generate | outputs/ | (terminal) |

```bash
for skill in data-survey baseline-build method-design code-review run-experiment monitor-training result-analyze iterate-decide report-generate; do
  echo "=== $skill ==="
  grep -c "DATA_SURVEY.md\|BASELINE_REPORT.md\|METHOD_DESIGN.md\|CODE_REVIEW.md\|TRAINING_LOG.md\|ANALYSIS_REPORT.md\|DECISION.md\|ITERATION_LOG.md" .claude/skills/$skill/SKILL.md
done
```

- [ ] **Step 3: Verify torch ops constraint is in method-design and baseline-build**

```bash
grep -l "TORCH_OPS_ONLY\|torch basic ops\|basic operations" .claude/skills/method-design/SKILL.md .claude/skills/baseline-build/SKILL.md .claude/skills/code-review/SKILL.md
```
Expected: All three files matched.

- [ ] **Step 4: Verify mode switch logic is in research-loop**

```bash
grep -c "auto\|collaborative\|MODE" .claude/skills/research-loop/SKILL.md
```
Expected: > 0 matches (mode resolution logic present).

- [ ] **Step 5: Verify feishu integration points**

```bash
grep -l "feishu\|Feishu" .claude/skills/*/SKILL.md
```
Expected: feishu-notify (main), research-loop (orchestrator), run-experiment (launch notification), monitor-training (anomaly notification), iterate-decide (checkpoint), report-generate (pipeline done).

- [ ] **Step 6: Final listing**

```bash
find .claude/skills -name "SKILL.md" | sort
```
Expected: 12 files, each in its own directory.
