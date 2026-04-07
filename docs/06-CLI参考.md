# CLI 命令参考

DimOS 通过 `dimos` 命令管理机器人应用的完整生命周期。

## 安装验证

```bash
dimos --version
dimos --help
```

---

## 全局参数（所有命令通用）

| 参数 | 默认值 | 说明 |
|------|-------|------|
| `--robot-ip` | - | 机器人 IP 地址 |
| `--simulation` / `--no-simulation` | false | 使用 MuJoCo 仿真 |
| `--replay` / `--no-replay` | false | 使用录制数据回放 |
| `--replay-dir` | - | 指定回放数据目录 |
| `--viewer` | `rerun` | 可视化后端（rerun/rerun-web/foxglove/none） |
| `--mcp-port` | `9990` | MCP HTTP 服务器端口 |
| `--n-workers` | 自动 | Worker 进程数量 |
| `--daemon` | false | 后台运行 |

**参数优先级（低→高）：**
```
默认值 → .env 文件 → 环境变量（DIMOS_前缀）→ Blueprint 注入 → CLI 参数
```

---

## 核心运行命令

### `dimos run <blueprint>`

启动一个 blueprint。

```bash
# 回放模式（无需硬件）
dimos --replay run unitree-go2
dimos --replay run unitree-go2-agentic

# 仿真模式
dimos --simulation run unitree-go2
dimos --simulation run unitree-go2-agentic-mcp

# 真实机器人
export ROBOT_IP=192.168.123.161
dimos run unitree-go2-agentic

# 后台运行
dimos --replay run unitree-go2 --daemon
```

### `dimos list`

列出所有可用 blueprint。

```bash
dimos list
# 输出：
# unitree-go2
# unitree-go2-agentic
# unitree-go2-agentic-mcp
# unitree-g1
# ...
```

### `dimos status`

查看当前运行状态。

```bash
dimos status
# 输出示例：
# Run ID:    abc123
# PID:       12345
# Blueprint: unitree-go2-agentic
# Uptime:    00:05:23
# Log path:  ~/.local/state/dimos/logs/abc123/main.jsonl
```

---

## 日志命令

### `dimos log`

查看运行日志。

```bash
dimos log              # 查看最近 50 行
dimos log -f           # 实时跟踪（tail -f）
dimos log -n 100       # 查看最近 100 行
dimos log --json       # JSON 格式输出
dimos log -r <run-id>  # 查看指定运行的日志
```

日志文件位置：`~/.local/state/dimos/logs/<run-id>/main.jsonl`

---

## 控制命令

### `dimos stop`

优雅停止当前运行的 blueprint。

```bash
dimos stop          # SIGTERM，等待 5 秒后 SIGKILL
dimos stop --force  # 立即 SIGKILL
```

### `dimos restart`

重新启动（使用相同参数）。

```bash
dimos restart          # 停止 + 重新运行
dimos restart --force  # 强制停止 + 重新运行
```

### `dimos show-config`

打印当前生效的全局配置。

```bash
dimos show-config
# 输出当前 GlobalConfig 的所有字段和值
```

---

## Agent 交互命令

### `dimos agent-send "<指令>"`

向运行中的 Agent 发送自然语言指令。

```bash
dimos agent-send "往前走两米"
dimos agent-send "探索这个房间，找到厨房"
dimos agent-send "停止当前任务，返回出发点"
dimos agent-send "描述你看到的场景"
```

**注意：** 需要 blueprint 中包含 `agent()` 或 `mcp_client()`。

---

## MCP 工具命令

**前提：** blueprint 中包含 `McpServer`，即运行 `unitree-go2-agentic-mcp`。

### `dimos mcp list-tools`

列出所有可用技能（JSON 格式）。

```bash
dimos mcp list-tools
dimos mcp list-tools | python3 -m json.tool  # 格式化输出
```

### `dimos mcp call <skill> --arg key=value`

直接调用技能（不经过 LLM）。

```bash
# key=value 格式
dimos mcp call move --arg x=0.5 --arg duration=2.0
dimos mcp call navigate_with_text --arg description="厨房"
dimos mcp call explore
dimos mcp call sit
dimos mcp call jump

# JSON 格式
dimos mcp call move --json-args '{"x": 0.5, "duration": 2.0}'
```

### `dimos mcp status`

查看 MCP 服务器状态（PID、模块列表、技能列表）。

```bash
dimos mcp status
```

### `dimos mcp modules`

查看模块到技能的映射关系。

```bash
dimos mcp modules
# 输出：
# UnitreeSkillContainer:
#   - move
#   - jump
#   - sit
# NavigationSkillContainer:
#   - go_to
#   - explore
```

---

## 调试工具

### `dimos lcmspy`

监听所有 LCM 消息（类似 ROS 的 `rostopic list`）。

```bash
dimos lcmspy
```

### `dimos topic echo <topic>`

监听指定 LCM 话题。

```bash
dimos topic echo /odom        # 监听里程计
dimos topic echo /cmd_vel     # 监听速度命令
dimos topic echo /camera/color  # 监听摄像头
```

### `dimos topic send <topic> <expr>`

向 LCM 话题发送消息。

```bash
dimos topic send /cmd_vel "Twist(linear=(0.5, 0, 0))"
dimos topic send /human_input '"往前走"'  # 注意字符串需要双层引号
```

### `dimos agentspy`

监听 Agent 的输入/输出消息。

```bash
dimos agentspy
```

### `dimos top`

查看各模块的资源占用（类似 htop）。

```bash
dimos top
```

### `dimos rerun-bridge`

独立启动 Rerun 可视化服务（无需运行完整 blueprint）。

```bash
dimos rerun-bridge
```

---

## 常用 Blueprint 速查

| 命令 | 说明 |
|------|------|
| `dimos --replay run unitree-go2` | Go2 导航+建图回放 |
| `dimos --replay run unitree-go2-agentic` | Go2 + GPT-4o Agent 回放 |
| `dimos --simulation run unitree-go2-agentic-mcp` | Go2 + MCP 仿真 |
| `dimos --replay run unitree-go2-temporal-memory` | Go2 + 时空记忆回放 |
| `dimos --simulation run unitree-g1` | G1 人形仿真 |
| `dimos --simulation run unitree-g1-agentic-sim` | G1 + Agent 仿真 |
| `dimos --replay run drone-basic` | 无人机视频+遥测回放 |
| `dimos --replay run drone-agentic` | 无人机 + LLM Agent 回放 |
| `dimos run demo-camera` | 摄像头演示（仅需摄像头） |
| `dimos run keyboard-teleop-xarm7` | xArm7 键盘遥控 |
| `dimos --simulation run unitree-go2-agentic-ollama` | Go2 + 本地 Ollama LLM |

---

## 环境变量

| 变量 | 说明 |
|------|------|
| `DIMOS_ROBOT_IP` | 机器人 IP（等同于 `--robot-ip`） |
| `DIMOS_SIMULATION` | 仿真模式（true/false） |
| `DIMOS_REPLAY` | 回放模式（true/false） |
| `DIMOS_MCP_PORT` | MCP 端口 |
| `DIMOS_N_WORKERS` | Worker 数量 |
| `DIMOS_VIEWER` | 可视化后端 |
| `OPENAI_API_KEY` | OpenAI API Key |
| `ANTHROPIC_API_KEY` | Anthropic API Key |
| `GIT_LFS_SKIP_SMUDGE=1` | 开发时跳过 LFS 下载 |

---

## 日志系统

### 日志位置

```
~/.local/state/dimos/
├── logs/
│   ├── <run-id-1>/
│   │   └── main.jsonl   ← 结构化日志（每行一个 JSON）
│   └── <run-id-2>/
│       └── main.jsonl
└── runs/
    ├── <run-id-1>.json  ← 运行元数据（PID、blueprint、参数等）
    └── <run-id-2>.json
```

### 日志格式（JSONL）

```json
{"ts": 1735000000.123, "level": "info", "module": "SimpleRobot", "msg": "started"}
{"ts": 1735000001.456, "level": "debug", "module": "Navigator", "msg": "goal set", "x": 1.5, "y": 2.3}
```
