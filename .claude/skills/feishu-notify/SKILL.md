---
name: feishu-notify
description: Send notifications to Feishu/Lark. Internal utility used by other skills during phase transitions and checkpoints. Supports push-only (webhook) and interactive (file-based relay via feishu-claude-code). Use when user says "发飞书", "notify feishu", or other skills need status updates.
argument-hint: [event-type] [message-summary]
allowed-tools: Bash(curl *), Bash(cat *), Read, Write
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
      "reply_file": "~/.claude/erl_reply.json",
      "timeout_seconds": 1800
    }
  }
}
```

| Mode | Config Value | Behavior |
|------|-------------|---------|
| Off | `"off"` or key absent | No-op, return silently |
| Push | `"push"` | Send webhook card, fire-and-forget |
| Interactive | `"interactive"` | Send card + poll erl_reply.json for user reply |

**Interactive mode requires feishu-claude-code running with the ERL patch.** User replies in Feishu with messages starting with "ERL", which feishu-claude-code writes to `~/.claude/erl_reply.json`. This skill polls that file.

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

Parse $ARGUMENTS to determine event type and summary, then send a Feishu card via webhook:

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
| `iteration_done` | Round [N]: [result] | `green` (improved) / `orange` (no change) | Metric delta, decision recommendation |
| `checkpoint` | Waiting for Input | `yellow` | Decision options + instructions to reply "ERL ..." |
| `anomaly` | Training Anomaly | `red` | Anomaly details, auto-handling result |
| `pipeline_done` | Pipeline Complete | `purple` | Final metrics, report path |

For checkpoint cards, include instructions in the body:
```
回复格式：以 "ERL" 开头

例如：
ERL 继续
ERL 换方向：尝试图注意力机制
ERL 跑消融：dilation depth
```

Return immediately — never wait for response in push mode.

### Step 3: Interactive Notification (file-based relay)

**Step 3.1: Send checkpoint card**

Same as push — send the webhook card with checkpoint info and ERL reply instructions.

**Step 3.2: Clear stale reply file**

```bash
rm -f ~/.claude/erl_reply.json
```

**Step 3.3: Poll for reply**

```bash
POLL_INTERVAL=5  # seconds
ELAPSED=0
TIMEOUT=1800     # from config

while [ $ELAPSED -lt $TIMEOUT ]; do
  if [ -f ~/.claude/erl_reply.json ]; then
    cat ~/.claude/erl_reply.json
    break
  fi
  sleep $POLL_INTERVAL
  ELAPSED=$((ELAPSED + POLL_INTERVAL))
done

if [ $ELAPSED -ge $TIMEOUT ]; then
  echo '{"timeout": true}'
fi
```

**Step 3.4: Parse reply**

Read `~/.claude/erl_reply.json`:
```json
{"content": "继续", "raw": "ERL 继续", "user_id": "...", "timestamp": 1714257600.0}
```

The `content` field contains the user's message after stripping "ERL" prefix and separators.

**Step 3.5: On timeout**

Return `{"timeout": true}` — caller handles auto-proceed fallback.

### Step 4: Return Result

- **Push mode**: check curl exit code. Non-zero → log warning, do NOT block.
- **Interactive mode**: return the parsed reply JSON to caller, or `{"timeout": true}`.

## Commands (Interactive Mode)

User sends messages starting with "ERL" in Feishu. feishu-claude-code strips the prefix and writes to `erl_reply.json`.

| User sends | content field | Caller interprets as |
|-----------|--------------|---------------------|
| `ERL 继续` | `"继续"` | proceed |
| `ERL 停` | `"停"` | pause |
| `ERL 换方向：尝试GAT` | `"换方向：尝试GAT"` | pivot with direction |
| `ERL 跑消融 dilation` | `"跑消融 dilation"` | add ablation |
| `ERL 现在的loss曲线看起来过拟合了` | `"现在的loss曲线看起来过拟合了"` | feedback |

The caller (research-loop) is responsible for interpreting the content and mapping it to actions.

## Key Rules

- NEVER block a workflow because Feishu is unreachable
- NEVER require Feishu config — all skills work without it
- Push mode is fire-and-forget
- Interactive mode polls `~/.claude/erl_reply.json` — no HTTP bridge needed
- Interactive timeout = auto-proceed (caller handles this)
- No secrets in notifications (no API keys, tokens, passwords)
- Always clear `erl_reply.json` before polling to avoid reading stale replies
