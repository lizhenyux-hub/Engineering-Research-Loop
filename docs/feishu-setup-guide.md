# 飞书配置完整教程

## 概述

ERL 用到两种飞书通信模式：

- **push**（auto 模式绑定）：机器人往群里推消息，你不回复。配置简单，一个 webhook URL 即可。
- **interactive**（collaborative 模式绑定）：推送 + 接收你的回复，需要额外搭一个 bridge。配置稍复杂，但支持"飞书回复 > 控制流程"。

推荐先配 push，跑通了再升级到 interactive。

---

## 第一部分：push 模式配置（基础）

### 1.1 创建飞书群聊

飞书桌面端 → 左上角 `+` → "创建群组" → 随便起个名（如 "ERL 研究通知"）→ 创建。

### 1.2 添加自定义机器人

1. 进入群聊 → 点击右上角群设置（齿轮图标）
2. 左侧菜单 → "群机器人" → "添加机器人"
3. 选择 "自定义机器人"
4. 机器人名称填 `ERL Research Bot`（或任意你喜欢的名字）
5. 点击 "添加"

### 1.3 复制 Webhook 地址

添加成功后，页面会显示一个 webhook 地址：

```
https://open.feishu.cn/open-apis/bot/v2/hook/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

复制这个地址。

### 1.4 安全设置（可选）

在同一个页面可以配置：
- **IP 白名单**：留空即可（除非你知道自己的固定 IP）
- **签名校验**：不用开（开了需要额外配置密钥，先不用）

点击 "完成"。

### 1.5 填到配置文件

编辑 `~/.claude/research.json`：

```json
{
  "feishu": {
    "mode": "push",
    "webhook_url": "https://open.feishu.cn/open-apis/bot/v2/hook/你复制的地址"
  },
  "compute": {
    "gpus": [0],
    "default_gpu": 0,
    "max_parallel_runs": 2
  },
  "defaults": {
    "mode": "auto",
    "max_iterations": 8
  }
}
```

如果你还没有这个文件：

```bash
cat > ~/.claude/research.json << 'EOF'
{
  "feishu": {
    "mode": "push",
    "webhook_url": "你的webhook地址填这里"
  },
  "compute": {
    "gpus": [0],
    "default_gpu": 0,
    "max_parallel_runs": 2
  },
  "defaults": {
    "mode": "auto",
    "max_iterations": 8
  }
}
EOF
```

### 1.6 测试

在 Claude Code 中发一条测试消息：

```
/feishu-notify "push" "测试消息：如果你在飞书群里看到这条消息，说明 push 配置成功！"
```

飞书群里收到卡片消息 → 配置成功。

如果没收到：
1. 检查 webhook URL 是否完整复制（一个字符都不能少）
2. 确认机器人还在群里（群设置 → 群机器人 → 看列表）
3. 公司网络是否限制了对 `open.feishu.cn` 的访问

---

## 第二部分：feishu-claude-code 安装（进阶）

[feishu-claude-code](https://github.com/joewongjc/feishu-claude-code) 是一个独立的飞书机器人，通过 WebSocket 长连接让你在飞书里直接和本机 Claude Code 对话。配置后你可以在手机飞书上 code review、debug、问问题。

**注意：feishu-claude-code 是一个独立工具，不是 ERL 的组件。** 它让你能用飞书直接和 Claude Code 聊天，但 ERL 的 collaborative 模式目前仍需要终端回复（终端优先级设计）。下面把 feishu-claude-code 装好，后续可以考虑打通两者。

### 2.1 前置条件

- Python 3.11+
- Claude Code CLI 已安装（`claude --version` 能正常输出）
- Claude Max/Pro 订阅（`claude "hi"` 能正常回复）

### 2.2 安装

```bash
git clone https://github.com/joewongjc/feishu-claude-code.git ~/feishu-claude-code
cd ~/feishu-claude-code

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
# 编辑 .env，填入飞书应用凭证（见下方 2.3）
```

### 2.3 配置飞书应用

1. 打开 [飞书开放平台](https://open.feishu.cn/app)
2. 点击 "创建企业自建应用"
3. 应用名称填 `Claude Code`，选择你的飞书组织
4. 创建后进入应用详情页

**添加机器人能力：**

左侧菜单 → "添加应用能力" → 添加 "机器人"

**配置权限（左侧菜单 → 权限管理 → 搜索并开通）：**

| 权限 scope | 说明 |
|-----------|------|
| `im:message` | 获取与发送单聊、群组消息 |
| `im:message:send_as_bot` | 以应用的身份发送消息 |
| `im:resource` | 获取消息中的资源文件（图片等） |
| `im:chat:read` | 查看群信息 |
| `im:message.group_at_msg:readonly` | 获取群组中用户@机器人消息 |
| `im:message.p2p_msg:readonly` | 读取用户发给机器人的单聊消息 |


**启用长连接（WebSocket，不需要公网 IP）：**

左侧菜单 → "事件与回调" → "事件配置"：
1. 订阅方式选择 "使用长连接接收事件"（不是 Webhook）
2. 添加事件：`im.message.receive_v1`（接收消息）

**获取凭证：**

左侧菜单 → "凭证与基础信息" → 复制 `App ID` 和 `App Secret`

**填入 .env：**

编辑 `~/feishu-claude-code/.env`：

```bash
FEISHU_APP_ID=cli_xxxxxxxxxxxxxxxx
FEISHU_APP_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
DEFAULT_MODEL=claude-sonnet-4-6
DEFAULT_CWD=~
PERMISSION_MODE=bypassPermissions
```

**发布应用：**

左侧菜单 → "版本管理与发布" → "创建版本" → 填写版本号和说明 → "保存" → 提交审核。

企业自建应用不需要飞书官方审核。去飞书管理后台 → "工作台" → "应用审核" → 通过。

### 2.4 启动 bridge

```bash
cd ~/feishu-claude-code
source .venv/bin/activate
python3 main.py
```

预期输出：

```
🚀 飞书 Claude Bot 启动中...
   App ID      : cli_xxx...
✅ 连接飞书 WebSocket 长连接（自动重连）...
```

保持这个终端窗口开着。后台运行：

```bash
nohup python3 main.py > /tmp/feishu-claude.log 2>&1 &
```

### 2.5 测试

在飞书里搜索你创建的应用名称（如 "Claude Code"），发送一条消息 `hi`，看是否能收到回复。

### 2.6 ERL collaborative 模式的当前状态

push 模式（第一部分）已经可以工作 —— 你已验证收到了测试消息。

collaborative 模式的完整飞书交互（在飞书里回复 "继续"/"停" 控制 ERL 流程）需要在 feishu-claude-code 和 ERL 的 Claude Code 会话之间加一个 relay。目前 ERL collaborative 模式的推荐用法：

- **飞书接收通知**：ERL 推送阶段卡片到群里，你在手机上看到进度
- **终端回复控制**：打开终端，在 ERL 会话中直接输入指令（终端始终优先）
- **超时保护**：你没回复也不会挂，30 分钟超时自动推进

后续可以开发 relay 脚本（feishu-claude-code 收到 checkpoint 回复 → 写入文件 → ERL 轮询读取），打通纯飞书控制。这部分可以作为二期迭代。

---

## 第三部分：配置对照表

| 场景 | feishu.mode | defaults.mode | 需要 feishu-claude-code |
|------|------------|---------------|------------------------|
| 只用 auto，收通知即可 | `"push"` | `"auto"` | 不需要 |
| auto + 偶尔协同（终端回复） | `"push"` | `"collaborative"` | 不需要 |
| 完整飞书控制 ERL | `"interactive"` | `"collaborative"` | 需要 + relay（二期） |
| 飞书直接和 Claude Code 聊天 | - | - | 需要 |
| 不用飞书 | 不配 key 或 `"off"` | 任意 | 不需要 |

---

## 故障排查

### push 模式收不到消息

```bash
curl -X POST "你的webhook地址" \
  -H "Content-Type: application/json" \
  -d '{"msg_type":"text","content":{"text":"test"}}'
```
检查返回是否 `{"code":0,"msg":"success"}`

### feishu-claude-code: 飞书收不到回复

1. 确认 `.env` 中 App ID 和 App Secret 已正确填入（去飞书开放平台复制，不要有多余的空格/换行）
2. 确认应用已发布且管理员审核通过
3. 在飞书里搜应用名称，确认能找到并发送消息
4. 看日志 `tail -f /tmp/feishu-claude.log`

### feishu-claude-code: WebSocket 连接失败

1. 检查网络是否能访问飞书 API：`curl -I https://open.feishu.cn`
2. 确认 App ID / App Secret 有效：飞书开放平台 → 应用详情 → 凭证与基础信息 → 是否被禁用或过期
3. Python 依赖是否完整：`pip list | grep -E "requests|websocket"`
