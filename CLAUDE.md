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
