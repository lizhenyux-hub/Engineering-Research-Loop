---
name: research-loop
description: Master orchestrator for the Engineering Research Loop. Creates an agent team and dispatches sub-agents per phase group (Scope, Implementation, Code Review, Analysis). Main agent handles feishu sync and loop decisions only — all research work is delegated. Supports auto and collaborative modes. Use when user says "开始研究", "research loop", "auto research".
argument-hint: [research-direction] — mode: auto|collaborative
allowed-tools: Bash(*), Read, Write, Edit, Grep, Glob, Skill(*), TeamCreate, Agent, SendMessage, TaskCreate, TaskUpdate
---

# Engineering Research Loop

Run the full research pipeline: **$ARGUMENTS**

## Overview

ERL master orchestrator. Creates an agent team and dispatches sub-agents for each phase group. The main agent only coordinates — it never executes research tasks directly.

**Sub-agent decomposition applies to BOTH auto and collaborative modes.** The mode only controls whether the main agent waits for user confirmation at checkpoints.

```
Main Agent (you)
  │
  ├─ Creates Team: "erl-<project>"
  │
  ├─ Dispatches Scope Agent → receives DATA_SURVEY.md + BASELINE_REPORT.md
  │     [data-survey + baseline-build]
  │
  ├─ Loop:
  │     ├─ Dispatches Implementation Agent → receives METHOD_DESIGN.md + trained model
  │     │     [method-design + run-experiment + monitor-training]
  │     │
  │     ├─ Dispatches Code Review Agent → receives CODE_REVIEW.md
  │     │     [code-review]
  │     │
  │     ├─ If FIX_REQUIRED → back to Implementation Agent (max 3 rounds)
  │     │
  │     └─ Dispatches Analysis Agent → receives ANALYSIS_REPORT.md + DECISION.md
  │           [result-analyze + iterate-decide]
  │
  ├─ DECISION == CONTINUE → next loop iteration
  ├─ DECISION == PIVOT → next loop iteration (new direction)
  └─ DECISION == STOP → Report Agent → outputs/
```

## Constants

- **MODE = auto | collaborative** — from CLI arg, project config, or global config
- **MAX_ITERATIONS = 8** — from config
- **CHECKPOINT_TIMEOUT = 1800** — seconds (30 min) to wait for user reply in collaborative mode
- **CODE_REVIEW_MAX_ROUNDS = 3** — max fix-review cycles per iteration

## Mode Resolution

1. CLI args: `— mode: auto` or `— mode: collaborative`
2. `research_project.json` `mode` field
3. `~/.claude/research.json` `defaults.mode`
4. Default: `collaborative`

**Mode only affects checkpoint behavior.** Sub-agent decomposition is identical in both modes.

## Main Agent Responsibilities

The main agent does NOT execute research tasks. It only:

1. **Creates and manages the agent team** via TeamCreate
2. **Dispatches sub-agents** at each phase with precise context
3. **Receives completion notifications** from sub-agents via SendMessage
4. **Syncs feishu** — sends notifications at phase boundaries, handles user replies
5. **Makes loop decisions** — reads DECISION.md, determines CONTINUE/PIVOT/STOP
6. **Handles checkpoints** — in collaborative mode, waits for user confirmation

## Agent Team Setup

### Step 0.1: Create Team

```
TeamCreate: erl-<project_name>
```

### Step 0.2: Init Check

If no `research_project.json` exists, invoke `/research-init` first.

The main agent reads `research_project.json` and all existing artifact files to build context for each sub-agent dispatch.

## Phase 1: Scope Agent

### Dispatch

Dispatch a sub-agent with full context. Use a model with strong reasoning for architecture decisions:

```
Agent(
  subagent_type: general-purpose,
  name: "scope-agent",
  team_name: "erl-<project>",
  description: "Data survey and baseline construction",
  prompt: |
    You are the Scope Agent for ERL project "<project_name>".
    Your job: survey the data and build baselines.

    ## Project Config
    [paste research_project.json]

    ## Your Tasks (in order):

    1. Execute /data-survey:
       - Load data per research_project.json data config
       - Compute statistics and display cleartext examples
       - Write DATA_SURVEY.md

    2. Execute /baseline-build:
       - Read DATA_SURVEY.md
       - Search for classic + SOTA methods in domain: [domain]
       - Present candidate baselines, then implement selected ones
       - ALL model code MUST use torch basic ops (nn.Linear, F.relu, torch.matmul, etc.)
       - NO wrapped modules (nn.Transformer, GCNConv, etc.)
       - Write BASELINE_REPORT.md and baseline code to baselines/

    ## Output Required
    - DATA_SURVEY.md
    - BASELINE_REPORT.md
    - baselines/ directory with runnable code

    ## Rules
    - Never proceed without user approval on baseline selection (ask which to implement)
    - All outputs must be valid files readable by downstream agents
    - Report your completion with a brief summary of findings
)
```

The main agent waits for the Scope Agent to complete. Verify both output files exist.

### Feishu

Send `phase_done` event with scope summary (push mode in auto, interactive in collaborative).

### Checkpoint (collaborative mode)

Present baseline summary. Wait for user to approve or request changes.
Auto mode: log summary, proceed.

## Phase 2-3: Implementation Agent

### Dispatch

```
Agent(
  subagent_type: general-purpose,
  name: "impl-agent-<iteration>",
  team_name: "erl-<project>",
  description: "Method design, experiment execution, and training monitoring",
  prompt: |
    You are the Implementation Agent for ERL project "<project_name>", iteration [N].

    ## Context Files (read these first)
    - research_project.json
    - DATA_SURVEY.md
    - BASELINE_REPORT.md
    [if iteration > 0:]
    - ANALYSIS_REPORT.md (round [N-1])
    - ITERATION_LOG.md
    - METHOD_DESIGN.md (round [N-1])

    ## Your Tasks (in order):

    1. Execute /method-design:
       - Analyze best baseline and prior results
       - Form an explicit hypothesis: "Doing X will improve Y metric by Z% because..."
       - Design architecture changes with code skeleton
       - ALL code MUST use torch basic ops only
       - Write METHOD_DESIGN.md

    2. Execute /run-experiment:
       - Read CODE_REVIEW.md — only proceed if PASS
       - Launch training on local GPUs per config
       - Support multi-seed parallel runs
       - Save checkpoints/ and metrics/

    3. Execute /monitor-training:
       - Periodically check training progress
       - Detect NaN, divergence, overfitting, plateau
       - Auto-stop bad runs, update TRAINING_LOG.md

    ## Output Required
    - METHOD_DESIGN.md
    - TRAINING_LOG.md
    - checkpoints/<run_id>/best.pt
    - metrics/<run_id>.jsonl

    ## Rules
    - Torch basic ops ONLY in all model code
    - Fixed random seeds, argparse for all hyperparams
    - Save all metrics as JSON for downstream analysis
    - Report completion with key metrics summary
)
```

### Wait for Completion

Verify: METHOD_DESIGN.md exists, TRAINING_LOG.md has results, checkpoints/ and metrics/ populated.

## Gate: Code Review Agent

### Dispatch

```
Agent(
  subagent_type: general-purpose,
  name: "review-agent-<iteration>",
  team_name: "erl-<project>",
  description: "Independent code review before experiment deployment",
  prompt: |
    You are the Code Review Agent for ERL project "<project_name>", iteration [N].
    Your job is rigorous code review — find real issues, don't rubber-stamp.

    ## Context Files (read these first)
    - METHOD_DESIGN.md
    - All code files in method/ and baselines/

    ## Your Task:
    Execute /code-review checklist:

    ### CRITICAL (all must PASS):
    1. Random seed fixed and controllable via argparse
    2. All hyperparameters configurable via argparse
    3. Results saved as JSON/CSV (machine-parseable)
    4. Eval uses dataset ground truth (NOT model output as ground truth)
    5. Torch basic ops ONLY — scan for nn.Transformer, GCNConv, nn.GRU, nn.LSTM, etc.

    ### MAJOR:
    6. Code matches METHOD_DESIGN.md
    7. Data loading consistent with DATA_SURVEY.md
    8. Loss function correct

    ## Output Required
    - CODE_REVIEW.md with verdict: PASS or FIX_REQUIRED
    - If FIX_REQUIRED: list each issue with file:line and exact fix

    ## Rules
    - Be adversarial — find real issues, don't rubber-stamp
    - Every CRITICAL issue MUST have a concrete fix suggestion
    - Report completion with verdict
)
```

### On FIX_REQUIRED

Send the issues back to the Implementation Agent (same agent name) with the fix list. Re-dispatch Code Review Agent after fixes. Max 3 rounds. After 3 rounds, escalate to user.

### On PASS

Proceed to Analysis Agent.

## Phase 4: Analysis Agent

### Dispatch

```
Agent(
  subagent_type: general-purpose,
  name: "analysis-agent-<iteration>",
  team_name: "erl-<project>",
  description: "Result analysis and iteration decision",
  prompt: |
    You are the Analysis Agent for ERL project "<project_name>", iteration [N].

    ## Context Files (read these first)
    - research_project.json
    - BASELINE_REPORT.md
    - TRAINING_LOG.md
    - metrics/ (all .jsonl files, current + historical)
    - ITERATION_LOG.md

    ## Your Tasks (in order):

    1. Execute /result-analyze:
       - Build comparison tables (current round + historical)
       - Compute deltas vs baselines and vs prior rounds
       - Ablation analysis if applicable
       - Flag anomalies (regression, instability, overfitting, failed runs)
       - Write ANALYSIS_REPORT.md

    2. Execute /iterate-decide:
       - Read ANALYSIS_REPORT.md and ITERATION_LOG.md
       - Evaluate improvement trend and iteration budget
       - Decide: CONTINUE / PIVOT / STOP
       - Write DECISION.md with rationale and next steps
       - Append to ITERATION_LOG.md
       - Update research_project.json status + iteration count

    ## Output Required
    - ANALYSIS_REPORT.md
    - DECISION.md
    - ITERATION_LOG.md (updated)
    - research_project.json (updated)

    ## Decision Guidelines
    - CONTINUE: metric improved, budget remains, direction exists
    - PIVOT: metric flat/regressed 2+ rounds, alternatives exist
    - STOP: target reached OR max_iterations exhausted

    ## Rules
    - Always report mean ± std across seeds
    - PIVOT must list concrete alternatives, not vague suggestions
    - Report completion with decision and key metrics
)
```

### Wait for Completion

Read DECISION.md for the verdict.

## Loop Control

```
if DECISION == STOP:
    Dispatch Report Agent (below)
elif DECISION == CONTINUE:
    iteration += 1
    → dispatch new Implementation Agent (round N+1)
elif DECISION == PIVOT:
    iteration += 1
    → dispatch new Implementation Agent with new direction context
```

### Feishu

After Analysis Agent completes, send `iteration_done` event with decision and metrics.

### Checkpoint (collaborative mode)

Present decision to user. Wait for confirmation or override.
Auto mode: log decision, proceed.

## Report Agent (on STOP)

```
Agent(
  subagent_type: general-purpose,
  name: "report-agent",
  team_name: "erl-<project>",
  prompt: |
    You are the Report Agent for ERL project "<project_name>".

    ## Context Files
    Read ALL files in the project directory.

    ## Your Task:
    Execute /report-generate:
    - Collect all artifacts
    - Find best model checkpoint by validation metrics
    - Merge all metrics history
    - Write comprehensive REPORT.md
    - Copy best model, metrics, and code to outputs/

    ## Output Required
    outputs/REPORT.md
    outputs/best_model.pt
    outputs/metrics_history.json
    outputs/ITERATION_LOG.md
    outputs/code/
)
```

### Feishu

Send `pipeline_done` event with final metrics and output paths.

## Feishu Integration Summary

Route `/feishu-notify` at:
- `phase_done` — after each sub-agent completes
- `iteration_done` — after Analysis Agent + decision
- `checkpoint` — collaborative mode decision gates
- `anomaly` — training anomalies (delegated from Implementation Agent)
- `pipeline_done` — after Report Agent

Mode binding:
- auto → feishu push (webhook cards, fire-and-forget, no reply expected)
- collaborative → feishu interactive (webhook card + polls `~/.claude/erl_reply.json` for reply)

If feishu config absent or disabled, all notifications silently skipped.

### ERL Reply Protocol (collaborative mode)

When the main agent sends a `checkpoint` event via feishu-notify in interactive mode:

1. A Feishu card is pushed with checkpoint info and instructions
2. The card tells the user to reply in Feishu with "ERL" prefix, e.g.:
   - `ERL 继续` — approve and proceed
   - `ERL 停` — pause and save state
   - `ERL 换方向：尝试GAT` — pivot direction
   - `ERL 建议：loss曲线过拟合` — inject feedback
3. feishu-claude-code (with ERL patch) receives the reply, strips the prefix, writes to `~/.claude/erl_reply.json`
4. feishu-notify polls the file, returns the reply to research-loop
5. Main agent parses the content and acts accordingly

## Checkpoint Behavior

**auto mode:**
- Terminal: print summary at each checkpoint
- 10-second interrupt window: press any key to intervene
- Feishu: push notification only (no reply expected)

**collaborative mode:**
- Terminal: prints checkpoint summary with decision options
- Feishu: sends checkpoint card via interactive mode → polls `erl_reply.json`
- Accepts input from BOTH terminal and Feishu simultaneously
- Terminal input takes priority over Feishu input
- Timeout (default 30 min) → auto-proceed with recommended decision
- Save state to `research_project.json` at each checkpoint
- User can say "停飞书" in terminal to switch to terminal-only for rest of session
- feishu-claude-code must be running for Feishu replies to work; if erl_reply.json not updated within timeout, auto-proceed

## Resume from Crash

`research_project.json` `status` field tracks progress:
`initialized` → `scoping` → `implementing` → `reviewing` → `experimenting` → `analyzing` → `done`

On restart, main agent reads status and resumes from the next incomplete phase.

## Key Rules

- **Main agent never does research work** — only coordination, feishu, and decisions
- **Sub-agents get fresh, self-contained contexts** — all context is injected via the dispatch prompt
- **All sub-agent outputs are files** — the main agent and downstream sub-agents only read files
- **Sub-agents inherit main agent's model** — no cross-model review unless explicitly configured
- **Phase 1 runs once** — even on PIVOT, don't re-survey data
- **Hard stop at max_iterations** — don't chase diminishing returns
- **Feishu is always optional** — unreachable = log warning, continue
- **Collaborative timeout = auto-proceed** — never hang forever

## Error Handling

### Team Creation Failure

If `TeamCreate` fails:
1. **Immediately alert the user** via terminal and feishu (if configured)
2. Report the error details (what failed, any error message)
3. **Do NOT fall back to inline execution** — the main agent must not silently take over research tasks
4. Present options: retry TeamCreate, proceed without team (user must explicitly approve), or abort

### Sub-Agent Failure

If a dispatched sub-agent returns BLOCKED, ERROR, or fails to produce required output files:

1. **Alert the user immediately** — terminal + feishu (push event type: `error`)
2. Report: which agent failed, what phase, what was expected, what was produced (if anything), error details
3. **Do NOT skip the phase or fill in missing work** — the main agent never does research
4. Present options:
   - **Retry**: re-dispatch the same sub-agent with additional context/debugging hints
   - **Skip gate** (Code Review only): user explicitly approves skipping code review for this iteration
   - **Abort**: stop the pipeline, save current state to research_project.json, report what's been completed

### Sub-Agent Timeout

If a sub-agent runs for an unexpectedly long time without producing output:

1. Execution Agent (training): this is expected — training takes time. Only alert if no metrics file update for > 2x estimated duration
2. Other agents: if no file output for > 30 minutes, send a ping via SendMessage. If no response within 10 more minutes, treat as failure

### Partial Output Recovery

If a sub-agent produced some but not all expected outputs:
- Mark what was completed in research_project.json
- On retry, provide the partial outputs as context so the agent doesn't redo work
- The user decides whether to retry or proceed with partial results
