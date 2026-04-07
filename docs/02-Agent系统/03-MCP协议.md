# MCP 协议（Model Context Protocol）

## 什么是 MCP

MCP（Model Context Protocol）是 Anthropic 定义的标准协议，允许 LLM 通过 HTTP 调用外部工具。DimOS 实现了 MCP 服务器，将机器人技能（@skill）暴露为 MCP 工具。

**优势：**
- 标准化接口：任何支持 MCP 的 LLM 客户端都能调用机器人技能
- 解耦：LLM 和机器人运行在不同进程，可独立重启
- 外部调用：Claude Desktop、Cursor 等工具可直接控制机器人

---

## MCP 架构

```
外部 LLM 客户端（Claude Desktop、Cursor）
    │
    │  HTTP JSON-RPC 2.0
    ▼
McpServer（HTTP 服务器，端口 9990）
    │
    │  内部 RPC
    ▼
技能容器 Module（@skill 方法）
    │
    │  硬件调用
    ▼
机器人硬件
```

---

## McpServer 模块

```python
from dimos.agents.mcp.mcp_server import McpServer
from dimos.agents.mcp.mcp_client import mcp_client

# 在 Blueprint 中启用 MCP
blueprint = autoconnect(
    robot_stack(),
    McpServer.blueprint(),  # 启动 HTTP MCP 服务器（端口 9990）
    mcp_client(),           # LLM 客户端，从 McpServer 获取工具列表
    skill_containers(),     # 技能容器
)
```

**注意：** `McpServer` 和 `mcp_client()` 必须**同时使用**，不要与 `agent()` 混用。

---

## 目前支持 MCP 的 Blueprint

**当前只有一个内置 blueprint 包含 McpServer：**

```bash
dimos --simulation run unitree-go2-agentic-mcp  # 仿真
dimos run unitree-go2-agentic-mcp               # 真实机器人
```

其他 agentic blueprint 使用内嵌 `agent()` 模块，不暴露 MCP HTTP 端点。

---

## MCP CLI 命令

### 启动后的交互命令

```bash
# 查看所有可用技能（JSON 格式）
dimos mcp list-tools

# 调用技能（key=value 格式）
dimos mcp call move --arg x=0.5 --arg duration=2.0
dimos mcp call navigate_with_text --arg description="厨房"
dimos mcp call explore

# 调用技能（JSON 格式）
dimos mcp call move --json-args '{"x": 0.5, "duration": 2.0}'

# 查看 MCP 服务器状态
dimos mcp status

# 查看模块和技能的映射关系
dimos mcp modules
```

---

## MCP 协议通信格式

DimOS MCP 使用 JSON-RPC 2.0 协议：

### 初始化请求

```json
POST http://localhost:9990/mcp
{
    "jsonrpc": "2.0",
    "method": "initialize",
    "params": {
        "protocolVersion": "2024-11-05",
        "clientInfo": {"name": "my-client", "version": "1.0"}
    },
    "id": 1
}
```

### 列出工具

```json
{
    "jsonrpc": "2.0",
    "method": "tools/list",
    "params": {},
    "id": 2
}
```

响应：
```json
{
    "result": {
        "tools": [
            {
                "name": "move",
                "description": "让机器人前进或后退...",
                "inputSchema": {
                    "type": "object",
                    "properties": {
                        "x": {"type": "number"},
                        "duration": {"type": "number"}
                    }
                }
            }
        ]
    }
}
```

### 调用工具

```json
{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
        "name": "move",
        "arguments": {"x": 0.5, "duration": 2.0}
    },
    "id": 3
}
```

---

## 向现有 Blueprint 添加 McpServer

```python
from dimos.agents.mcp.mcp_client import mcp_client
from dimos.agents.mcp.mcp_server import McpServer
from dimos.core.blueprints import autoconnect

# 将原有的 agentic blueprint 改造为带 MCP 的版本
my_robot_agentic_mcp = autoconnect(
    my_robot_spatial,      # 原有机器人栈（含 SLAM、感知等）
    McpServer.blueprint(), # 新增：HTTP MCP 服务器
    mcp_client(),          # 新增：LLM 从 McpServer 获取工具
    my_skill_containers,   # 技能容器（保持不变）
)
```

参考实现：`dimos/robot/unitree/go2/blueprints/agentic/unitree_go2_agentic_mcp.py`

---

## MCP 端口配置

默认端口：`9990`

```bash
# 自定义端口
dimos --mcp-port 8080 run unitree-go2-agentic-mcp

# 通过环境变量
export DIMOS_MCP_PORT=8080
dimos run unitree-go2-agentic-mcp
```

---

## 与外部工具集成

### 与 Claude Desktop 集成

在 Claude Desktop 的 MCP 配置中添加：

```json
{
    "mcpServers": {
        "robot": {
            "url": "http://localhost:9990/mcp"
        }
    }
}
```

之后 Claude Desktop 即可直接调用机器人技能。

### 通过 Python 直接调用

```python
import requests

MCP_URL = "http://localhost:9990/mcp"

def call_skill(name: str, args: dict):
    response = requests.post(MCP_URL, json={
        "jsonrpc": "2.0",
        "method": "tools/call",
        "params": {"name": name, "arguments": args},
        "id": 1,
    })
    return response.json()["result"]

# 调用移动技能
result = call_skill("move", {"x": 0.5, "duration": 2.0})
print(result)
```

---

## McpClient vs Agent

| 维度 | `agent()` | `mcp_client()` + `McpServer` |
|------|-----------|------------------------------|
| 部署方式 | in-process | McpServer 在独立 HTTP 端点 |
| 外部访问 | 不可以 | 可以（HTTP） |
| 工具发现 | 自动扫描 Module | 从 McpServer 获取 |
| 系统提示词 | `agent()` 参数传入 | `mcp_client()` 参数传入 |
| 使用场景 | 标准机器人 Agent | 需要外部工具、调试 |

---

## 与清扫/AGV机器人的关联

MCP 对于仓储和清扫场景特别有价值：

### 场景1：WMS 系统集成

仓库管理系统（WMS）直接通过 MCP HTTP 接口派发任务，无需了解 DimOS 内部：

```python
# WMS 代码（与 DimOS 完全解耦）
import requests

def dispatch_picking_task(shelf_id: str, sku: str):
    """WMS 派发拣货任务给 AGV"""
    result = requests.post("http://agv-robot:9990/mcp", json={
        "jsonrpc": "2.0",
        "method": "tools/call",
        "params": {
            "name": "pickup_from_shelf",
            "arguments": {"shelf_id": shelf_id, "sku": sku}
        },
        "id": 1,
    })
    return result.json()
```

### 场景2：云端调度 + 本地执行

```
云端调度系统
    │  HTTP MCP（通过 VPN/局域网）
    ▼
机器人本地 McpServer（9990）
    │
    ▼
本地硬件执行（断网也可运行）
```

### 场景3：多机器人统一控制面板

每台机器人运行独立的 McpServer，管理后台统一接入：

```
控制面板
    ├─ robot-001:9990/mcp → 清扫机器人1
    ├─ robot-002:9990/mcp → 清扫机器人2
    └─ agv-001:9990/mcp  → AGV机器人
```
