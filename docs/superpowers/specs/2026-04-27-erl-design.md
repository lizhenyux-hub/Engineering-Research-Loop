# ERL: Engineering Research Loop — Design Spec

**Date**: 2026-04-27
**Status**: draft
**Summary**: A lightweight, engineering-practice-oriented deep learning research workflow built as Claude Code Skills. Focuses on effectiveness and efficiency iteration for GNN, time-series forecasting, and recommendation systems. No paper writing, no novelty checking — just model improvement loops.

---

## 1. Overview

ERL is a 4-phase iterative research pipeline orchestrated by a single master skill `/research-loop`. It supports two modes:

- **auto**: Fully autonomous. Push notifications via Feishu, no user interaction required.
- **collaborative**: Phase-gated. Interactive Feishu messages at each checkpoint, user can approve/stop/redirect.

Key differences from ARIS:

| ARIS | ERL |
|------|-----|
| Academic paper production | Engineering model iteration |
| Novelty checking, citation auditing | Baseline reproduction, metric improvement |
| 40+ skills | 10 skills (9 + 1 master) |
| Remote GPU clusters (vast.ai, modal) | Local multi-GPU |
| LaTeX/PDF output | Markdown report + checkpoint + metrics |

## 2. Architecture

```
/research-loop "direction" — mode: auto | collaborative
     │
     ├─ Phase 1: Scope
     │     ├─ /data-survey      → DATA_SURVEY.md
     │     └─ /baseline-build   → BASELINE_REPORT.md
     │
     ├─ Phase 2: Implement
     │     ├─ /method-design    → METHOD_DESIGN.md
     │     └─ /code-review      → CODE_REVIEW.md
     │
     ├─ Phase 3: Experiment
     │     ├─ /run-experiment   → checkpoints/ + metrics.jsonl
     │     └─ /monitor-training → TRAINING_LOG.md
     │
     ├─ Phase 4: Analyze
     │     ├─ /result-analyze   → ANALYSIS_REPORT.md
     │     └─ /iterate-decide   → DECISION.md
     │
     └─ [loop Phase 2–4 or exit to /report-generate]
```

### Artifact Contracts

| Artifact | Produced by | Consumed by |
|----------|------------|-------------|
| `DATA_SURVEY.md` | data-survey | baseline-build, method-design |
| `BASELINE_REPORT.md` | baseline-build | method-design, result-analyze |
| `METHOD_DESIGN.md` | method-design | code-review, run-experiment |
| `CODE_REVIEW.md` | code-review | run-experiment (gate: PASS required) |
| `TRAINING_LOG.md` | monitor-training | result-analyze |
| `metrics.jsonl` | run-experiment | result-analyze |
| `ANALYSIS_REPORT.md` | result-analyze | iterate-decide, report-generate |
| `DECISION.md` | iterate-decide | research-loop (loop control) |
| `ITERATION_LOG.md` | research-loop (append) | iterate-decide, report-generate |

## 3. Configuration System

Three layers, from broad to specific:

### 3.1 Global Config: `~/.claude/research.json`

```json
{
  "feishu": {
    "mode": "push",
    "webhook_url": "https://open.feishu.cn/open-apis/bot/v2/hook/xxx"
  },
  "compute": {
    "gpus": [0, 1, 2, 3],
    "default_gpu": 0,
    "max_parallel_runs": 2
  },
  "defaults": {
    "mode": "collaborative",
    "max_iterations": 10,
    "torch_ops_only": true
  }
}
```

- Created once by user or via conversation
- If feishu config absent or mode is `"off"`, all Feishu functionality is silently disabled

### 3.2 Project Config: `projects/<name>/research_project.json`

```json
{
  "direction": "Transformer variants for power load forecasting",
  "domain": "time_series",
  "mode": "auto",
  "created": "2026-04-27",
  "data": {
    "source": "public",
    "name": "ETDataset/ETTm2",
    "path": "data/",
    "format": "csv",
    "target_column": "OT",
    "split": {"train": 0.6, "val": 0.2, "test": 0.2}
  },
  "metrics": {
    "primary": "mse",
    "secondary": ["mae", "mape"]
  },
  "max_iterations": 8,
  "iteration": 0,
  "status": "scoping"
}
```

- Created by `/research-init` during conversation
- User provides direction; agent asks about data, metrics, compute details

### 3.3 Command-Line Override

```
/research-loop "direction" — mode: auto, max_iterations: 5
```

CLI arguments override both config files. Resolution order: CLI > project config > global config.

## 4. Core Skills

### 4.1 Phase 1: Scope

**`/research-init`**
- Initialize a new research project
- Create directory structure under `projects/<name>/`
- Gather data source, metrics, domain info from user
- Write `research_project.json`

**`/data-survey`**
- Input: `research_project.json` data config
- Download public datasets or accept user-provided local paths
- Parse and report: sample count, feature dimensions, distributions, missing values
- **Cleartext display rule**: For non-plaintext formats (HDF5, Parquet, .npy, .pkl, etc.), read and print the first 5 rows/samples as a Markdown table or JSON block so the user can inspect the data
- Output: `DATA_SURVEY.md` — data overview, cleartext examples, preprocessing recommendations

**`/baseline-build`**
- Input: `DATA_SURVEY.md`, domain from config
- Search for both classic and SOTA methods in the domain:
  - Time-series: Informer, Autoformer, DLinear, PatchTST, TimesNet, etc.
  - Recommendation: NCF, LightGCN, SASRec, GRU4Rec, etc.
  - GNN: GCN, GAT, GraphSAGE, GIN, etc.
- **Support config-driven baseline selection**: user can specify which methods to run as baselines vs. which to implement as new methods in `research_project.json`
- Implement with torch basic ops only
- Output: `BASELINE_REPORT.md` — baseline list, concise implementations, expected metric ranges, `baselines/` directory

### 4.2 Phase 2: Implement

**`/method-design`**
- Input: `BASELINE_REPORT.md`, `DATA_SURVEY.md`, prior round `ANALYSIS_REPORT.md` (if exists)
- Design improvements based on best-performing baseline
- Must state explicit hypothesis: "Doing X should improve Y metric by Z%"
- Output: `METHOD_DESIGN.md` — hypothesis, architecture description, key code skeleton

**`/code-review`**
- Input: `METHOD_DESIGN.md` + actual code files
- Self-check checklist: random seed fixed? Argparse configurable? Results saved as JSON? Eval uses ground truth (not model output as ground truth)?
- Optional: cross-model code review (different model family reviews implementation for logic bugs)
- Gate: `PASS` → proceed to experiment; `FIX_REQUIRED` → revise, max 3 rounds
- Output: `CODE_REVIEW.md`

### 4.3 Phase 3: Experiment

**`/run-experiment`**
- Input: reviewed code + hyperparameter config
- Launch training on local GPUs per `research.json` settings
- Support multi-seed parallel runs
- Output: `checkpoints/<run_id>/best.pt`, `checkpoints/<run_id>/metrics.jsonl`

**`/monitor-training`**
- Input: running experiments
- Periodically check GPU utilization and metric curves
- Detect: NaN/inf loss, divergence, overfitting, plateau
- Auto-stop anomalous runs to save GPU time
- Output: `TRAINING_LOG.md` — per-run training summary with anomaly flags

### 4.4 Phase 4: Analyze

**`/result-analyze`**
- Input: `TRAINING_LOG.md`, `metrics.jsonl` (current + all historical rounds)
- Build comparison tables across all runs and iterations
- Ablation analysis for multi-component improvements
- Delta computation against baselines from `BASELINE_REPORT.md`
- Flag anomalies: regression, instability, overfitting
- Output: `ANALYSIS_REPORT.md` — metric tables, trend data, ablation results, anomaly flags

**`/iterate-decide`**
- Input: `ANALYSIS_REPORT.md`, `ITERATION_LOG.md`
- Three possible decisions:
  - **CONTINUE**: metrics improving, suggest next improvement direction
  - **PIVOT**: metrics stalled/regressed, list alternative approaches
  - **STOP**: target reached or max iterations exhausted
- Output: `DECISION.md` — decision, rationale, suggested next step

**`/report-generate`**
- Triggered on STOP decision
- Aggregates all artifacts into final deliverables:
  - `REPORT.md` — full research report (problem, data, baselines, iteration history, best results, conclusions)
  - `best_model.pt` — best checkpoint
  - `metrics_history.json` — all-round metrics
  - `ITERATION_LOG.md` — iteration tracking (copy)
  - `code/` — final experiment code (copy)
- Output directory: `projects/<name>/outputs/`

### 4.5 Master: `/research-loop`

Orchestrates the full pipeline. Loop control logic:

```
iteration = 0
Phase 1: Scope (run once)
Phase 2 → Phase 3 → Phase 4 (loop)

while iteration < max_iterations:
    if DECISION == STOP:    → /report-generate, break
    if DECISION == PIVOT:   → iteration++, continue (new direction)
    if DECISION == CONTINUE: → iteration++, continue (improve current)
```

## 5. Iteration Tracking

`ITERATION_LOG.md` is append-only, recording every iteration's thought process and changes:

```markdown
## Round 3 — 2026-04-27 15:30

### Rationale
Long-range dependencies in time series are truncated by local attention windows.
Attempt dilated convolutions for longer receptive field.

### Changes
- `models/encoder.py`: Attention → DilatedConvEncoder (kernel=3, dilation=2/4/8 stack)
- `train.py`: added `--dilation_depth` argument
- Parameter count: 1.2M → 0.9M

### Results
MSE: 0.287 → 0.261 (↓9.1%), MAE: 0.342 → 0.318 (↓7.0%)

### Decision
CONTINUE — effective. Next: dilation depth ablation + position encoding interaction.
```

## 6. Mode Control

### 6.1 auto Mode

- No phase-gate waiting. Pipeline advances automatically.
- Terminal: prints phase summary at each exit, 10-second interrupt window (keypress to pause)
- Feishu: **push mode** — sends notification cards at each phase_done, iteration_done, anomaly, pipeline_done
- Does not wait for Feishu replies
- If Feishu is unreachable: log warning, continue (never block)

### 6.2 collaborative Mode

- Phase-gated: each checkpoint stops for user confirmation.
- Feishu: **interactive mode** — sends card with decision options, waits for reply.
- Terminal: simultaneously prints the same checkpoint content, can also accept input.
- **Terminal priority**: if both terminal and Feishu have input, terminal takes precedence.
- Timeout: 30 minutes (configurable). On timeout:
  - Log "no reply, auto-proceeding with recommended direction"
  - Auto-continue with the recommended decision (temporary auto behavior)
  - State saved to `research_project.json` for crash recovery
- Feishu can be disabled mid-session: user says "停飞书" → switch to terminal-only interaction

## 7. Feishu Integration

### 7.1 Config

```json
{
  "feishu": {
    "mode": "push" | "interactive" | "off",
    "webhook_url": "https://open.feishu.cn/open-apis/bot/v2/hook/xxx",
    "interactive": {
      "bridge_url": "http://localhost:5000",
      "timeout_seconds": 1800
    }
  }
}
```

- Config absent or mode `"off"` → no Feishu behavior, no errors, no logs
- Push mode is fire-and-forget (curl → check exit code → continue)
- Interactive mode uses a bridge service for bidirectional communication

### 7.2 Events

| Event | Trigger | Card Content |
|-------|---------|-------------|
| `phase_done` | Each phase completes | Phase summary + key output paths |
| `iteration_done` | Each iteration ends | Round number + metric delta + decision recommendation |
| `checkpoint` | collaborative mode decision gate | Decision options + wait for reply |
| `anomaly` | Training anomaly (NaN/divergence) | Anomaly details + auto-handling result |
| `pipeline_done` | Full pipeline complete | Final metrics + report path |

### 7.3 Commands (collaborative mode)

| User Input | Behavior |
|-----------|---------|
| `继续` | Proceed with recommended decision |
| `停` | Pause, save state, wait for further instructions |
| `换方向 X` | Update direction, re-run Scope |
| `跑消融 Y` | Append ablation experiment to current round queue |
| Free text | Inject as suggestion/constraint into next METHOD_DESIGN.md |

### 7.4 Safety Rules

- **Never block on Feishu unreachable** — fail open, log warning, continue
- **Never require Feishu config** — all skills work without it
- **No secrets in notifications** — never include API keys, tokens, or passwords
- **Interactive timeout = auto-proceed** — don't hang forever

## 8. Torch Basic Ops Constraint

All model code must use only PyTorch basic operations. This is a hard constraint embedded in `/method-design` and `/baseline-build` generation prompts, not an external checker.

**Allowed operations**: `torch.nn.Linear`, `torch.nn.Parameter`, `torch.index_add`, `torch.scatter`, `F.relu`, `torch.matmul`, `torch.bmm`, `torch.einsum`, `F.softmax`, `F.layer_norm`, `F.dropout`, `torch.cat`, `torch.stack`, `torch.split`, etc.

**Disallowed**: `nn.Transformer`, `nn.MultiheadAttention`, `nn.GRU`, `nn.LSTM`, PyG modules (`GCNConv`, `GATConv`), `nn.MultiHeadAttention` wrapper, or any third-party model zoo modules.

**Enforcement**: `/code-review` scans imports and model definitions, flags any wrapped modules, requires rewrite.

Example for GNN message passing — generate:

```python
self.weight = nn.Parameter(torch.randn(in_dim, out_dim))
# forward:
support = torch.matmul(x, self.weight)
output = torch.matmul(adj_norm, support)
```

Not: `self.conv = GCNConv(in_dim, out_dim)`.

## 9. Directory Structure

```
auto-research-zyli/
├── .claude/
│   └── skills/
│       ├── research-loop/SKILL.md
│       ├── research-init/SKILL.md
│       ├── data-survey/SKILL.md
│       ├── baseline-build/SKILL.md
│       ├── method-design/SKILL.md
│       ├── code-review/SKILL.md
│       ├── run-experiment/SKILL.md
│       ├── monitor-training/SKILL.md
│       ├── result-analyze/SKILL.md
│       ├── iterate-decide/SKILL.md
│       ├── report-generate/SKILL.md
│       └── feishu-notify/SKILL.md
│
└── projects/<project_name>/
    ├── research_project.json
    ├── DATA_SURVEY.md
    ├── BASELINE_REPORT.md
    ├── METHOD_DESIGN.md
    ├── CODE_REVIEW.md
    ├── ITERATION_LOG.md
    ├── ANALYSIS_REPORT.md
    ├── DECISION.md
    ├── TRAINING_LOG.md
    ├── baselines/
    ├── method/
    ├── checkpoints/
    ├── metrics/
    └── outputs/
```

## 10. Error Handling

- **Feishu unreachable**: log warning, continue. Never block.
- **GPU unavailable**: retry 3 times with 60s backoff, then report and pause.
- **Training NaN/divergence**: auto-stop by `/monitor-training`, mark in TRAINING_LOG.md, continue to next iteration.
- **Data download failure**: retry with alternative mirror, then ask user to provide locally.
- **Code review FIX_REQUIRED × 3**: report issue, let user decide to fix manually or skip gate.
- **Session crash**: `research_project.json` status field enables resume from last phase on next `/research-loop`.

## 11. Out of Scope

- Paper writing, LaTeX compilation, venue formatting
- Novelty checking, literature review against publication databases
- Remote GPU orchestration (vast.ai, Modal)
- Automatic hyperparameter search (can be added later as a Phase 2.5)
- Multi-project co-scheduling
