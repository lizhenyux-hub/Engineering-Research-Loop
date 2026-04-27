# ERL: Engineering Research Loop

深度学习工程研究循环 —— 以效果与效率迭代为目标的自动化研究工作流。支持 GNN、时序预测、推荐系统三个领域。

## 快速开始

### 1. 全局配置（可选，一次性）

创建 `~/.claude/research.json`：

```json
{
  "feishu": {
    "mode": "push",
    "webhook_url": "https://open.feishu.cn/open-apis/bot/v2/hook/YOUR_ID"
  },
  "compute": {
    "gpus": [0, 1, 2, 3],
    "default_gpu": 0,
    "max_parallel_runs": 2
  },
  "defaults": {
    "mode": "collaborative",
    "max_iterations": 8
  }
}
```

不配飞书也不影响使用，所有功能照常工作。

### 2. 初始化项目

```
/research-init "我想改进时序预测中的长周期依赖建模"
```

Claude Code 会依次问你：领域、数据、指标等，然后自动创建项目结构。

### 3. 启动研究循环

```
/research-loop "长周期依赖建模" — mode: collaborative
```

两种模式：
- **collaborative**：每个阶段结束时飞书通知你，你确认/调整后继续
- **auto**：全自动跑，终端有 10 秒打断窗口，飞书只推送不等待

## 工作流程

```
Phase 1: Scope（调研 + 基线）
   ├─ Scope Agent: 数据调研 → 基线构建
   └─ 产出: DATA_SURVEY.md, BASELINE_REPORT.md

Phase 2-3: Implement + Experiment（方案 + 实验）  ← 循环
   ├─ Implementation Agent: 方案设计 → 跑实验 → 监控
   ├─ Code Review Agent: 独立代码审查
   └─ 产出: METHOD_DESIGN.md, checkpoints/, metrics/

Phase 4: Analyze（分析 + 决策）
   ├─ Analysis Agent: 结果分析 → 迭代决策
   └─ 产出: ANALYSIS_REPORT.md, DECISION.md

循环直到 STOP → Report Agent 产出最终报告
```

## 模式详解

### collaborative 模式（推荐入门）

```
/research-loop "方向" — mode: collaborative
```

- 每个阶段完成后推飞书卡片，等待你的回复
- 你可以在终端或飞书回复：`继续` / `停` / `换方向 X` / 自由建议
- 30 分钟无回复 → 自动按推荐方向继续（不会挂）
- 说 `停飞书` 切到纯终端交互
- 终端回复优先于飞书回复

### auto 模式

```
/research-loop "方向" — mode: auto
```

- 全自动推进，飞书只推通知不等人
- 每个阶段出口终端打印摘要，10 秒内按键可打断
- 适合睡前启动、醒来收结果

## 飞书指令

| 输入 | 效果 |
|------|------|
| `继续` | 按推荐决策推进 |
| `停` | 暂停，保存状态，等待后续指令 |
| `换方向 X` | 更换研究方向，重新设计方案 |
| `跑消融 Y` | 追加一个消融实验到本轮 |
| 自由文本 | 作为建议注入到下一轮方案设计 |

## 中途介入

无论是 auto 还是 collaborative 模式，你都可以在终端按键介入：
- auto 模式：每个阶段出口有 10 秒窗口
- collaborative 模式：每个检查点都等你

介入后可以说任意指令，包括但不限于换方向、追加实验、调整参数。

## 断点恢复

如果会话意外断开（崩溃、Ctrl+C 等），下次：

```
/research-loop
```

会自动读取 `research_project.json` 的 `status` 字段，从上次中断的阶段继续。已经完成的工作不会丢失。

## 产出物

```
projects/<project_name>/outputs/
├── REPORT.md              # 完整研究报告
├── best_model.pt          # 最佳模型 checkpoint
├── metrics_history.json   # 所有轮次指标历史
├── ITERATION_LOG.md       # 完整迭代追踪
└── code/                  # 最终实验代码
```

## 项目结构

```
projects/<project_name>/
├── research_project.json   # 项目配置
├── DATA_SURVEY.md          # 数据调研报告
├── BASELINE_REPORT.md      # 基线报告
├── METHOD_DESIGN.md        # 当前轮方案设计
├── CODE_REVIEW.md          # 代码审查结果
├── TRAINING_LOG.md         # 训练日志
├── ANALYSIS_REPORT.md      # 结果分析
├── DECISION.md             # 迭代决策
├── ITERATION_LOG.md        # 迭代追踪（全历史）
├── baselines/              # 基线代码
├── method/                 # 方法代码
├── checkpoints/            # 模型权重
├── metrics/                # 指标数据
└── outputs/                # 最终交付物
```

## 代码约束

所有模型代码使用 PyTorch 基础算子实现：
- 允许：`nn.Linear`, `F.relu`, `torch.matmul`, `torch.index_add`, `nn.Parameter` 等
- 禁止：`nn.Transformer`, `nn.MultiheadAttention`, `nn.GRU`, `nn.LSTM`, `GCNConv`, `GATConv` 等封装模块

`/code-review` 阶段会自动检查并拒绝使用封装模块的代码。

## 单独使用某个 Skill

除了全流程，也可以单独调用各个 Skill：

| Skill | 用途 |
|-------|------|
| `/research-init "方向"` | 初始化新项目 |
| `/data-survey` | 单独分析数据 |
| `/baseline-build` | 单独构建基线 |
| `/method-design` | 单独设计方案 |
| `/code-review` | 单独审查代码 |
| `/run-experiment` | 单独跑实验 |
| `/monitor-training` | 单独监控训练 |
| `/result-analyze` | 单独分析结果 |
| `/iterate-decide` | 单独做决策 |
| `/report-generate` | 单独生成报告 |
