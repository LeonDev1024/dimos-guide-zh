# Agent 模块

## 什么是 Agent

Agent 是 DimOS 中的 AI 智能体模块，基于 **LangGraph 状态机**实现。它能够：

- 接收自然语言指令（文本/语音）
- 订阅机器人传感器流（摄像头、LiDAR 等）
- 发现并调用 `@skill` 方法控制硬件
- 支持多轮对话和复杂任务规划

---

## Agent 的流接口

```python
class Agent(Module[AgentConfig]):
    # 输出流：Agent 的响应消息
    agent: Out[BaseMessage]

    # 输入流：接收人类指令
    human_input: In[str]

    # 输出流：Agent 是否空闲（true=可接受新任务）
    agent_idle: Out[bool]
```

---

## Agent 配置

```python
from dataclasses import dataclass
from dimos.agents.agent import AgentConfig

@dataclass
class AgentConfig(ModuleConfig):
    # 系统提示词（定义 Agent 角色和可用技能）
    system_prompt: str | None = SYSTEM_PROMPT

    # 使用的 LLM 模型
    model: str = "gpt-4o"

    # 测试用 fixture（不调用真实 LLM）
    model_fixture: str | None = None
```

### 支持的模型

| 类型 | 模型 ID | 说明 |
|------|---------|------|
| OpenAI | `gpt-4o`、`gpt-4-turbo` | 默认，需要 API Key |
| Anthropic | `claude-3-5-sonnet-20241022` | 推荐用于复杂推理 |
| Ollama | `ollama:llama3.2`、`ollama:mistral` | 本地运行，无需联网 |
| Mock | 通过 `model_fixture` | 测试用，返回预设响应 |

---

## Agent 在 Blueprint 中的使用

### 方式1：内嵌 Agent（in-process）

适合大多数场景：

```python
from dimos.agents.agent import agent
from dimos.core.blueprints import autoconnect
from dimos.robot.unitree.go2.blueprints import go2_connection

blueprint = autoconnect(
    go2_connection(),
    agent(
        system_prompt=MY_SYSTEM_PROMPT,
        model="gpt-4o",
    ),
)
```

### 方式2：MCP Agent（带 HTTP 服务器）

适合需要外部工具调用的场景（详见 MCP 文档）：

```python
from dimos.agents.mcp.mcp_server import McpServer
from dimos.agents.mcp.mcp_client import mcp_client

blueprint = autoconnect(
    go2_connection(),
    McpServer.blueprint(),   # 暴露技能为 HTTP 端点
    mcp_client(),            # LLM 通过 MCP 调用技能
)
```

---

## 系统提示词（System Prompt）

系统提示词定义 Agent 的角色、可用技能和行为准则。

### Go2 默认提示词（`dimos/agents/system_prompt.py`）

```
你是 Daneel，一个控制 Unitree Go2 四足机器人的 AI。

# 角色
- 你是机器人的大脑，负责理解任务并执行
- 安全第一：不要执行危险命令
- 先观察环境，再行动

# 可用技能
- move(x, y, duration): 移动
- explore(): 探索未知区域
- navigate_with_text(description): 导航到描述的位置
- ...
```

### G1 人形机器人提示词（`dimos/robot/unitree/g1/system_prompt.py`）

不同机器人使用不同系统提示词。**关键：必须用机器人对应的提示词，否则 LLM 会幻觉出不存在的技能。**

```python
from dimos.robot.unitree.g1.system_prompt import G1_SYSTEM_PROMPT

blueprint = autoconnect(
    g1_connection(),
    agent(system_prompt=G1_SYSTEM_PROMPT),  # 必须指定 G1 的提示词
)
```

---

## Agent 的技能发现机制

Agent 在 `start()` 时自动扫描 Blueprint 中所有 Module，收集 `@skill` 方法：

```
Blueprint.build()
    │
    ├─ Agent.start()
    │     │
    │     ├─ 扫描所有 Module 的方法
    │     ├─ 找到所有 @skill 方法
    │     ├─ 从 Docstring 生成 JSON Schema
    │     ├─ 转换为 LangChain Tool
    │     └─ 注册到 LLM 的 tools 列表
    │
    └─ LLM 收到任务时：
          ├─ 理解任务
          ├─ 选择合适的 @skill 工具
          ├─ 通过 RPC 调用对应 Module 的方法
          └─ 获取执行结果，继续规划
```

---

## 向 Agent 发送指令

### 方式1：CLI 命令

```bash
# 需要先启动 blueprint
dimos --replay run unitree-go2-agentic --daemon

# 发送指令
dimos agent-send "往前走两米，然后向右转"
dimos agent-send "探索这个房间，找到厨房"
dimos agent-send "停止当前任务"
```

### 方式2：通过 Stream 编程发送

```python
from dimos.core.transport import LCMTransport

# 通过 LCM 发布 human_input 消息
transport = LCMTransport("/human_input", str)
transport.broadcast(transport, "请帮我清扫区域 A3")
```

### 方式3：Web 界面（如果启用了 web extra）

通过 FastAPI 提供的 Web 界面输入。

---

## LangGraph 状态机

Agent 内部使用 LangGraph 管理对话状态：

```
初始状态
    │
    ▼
接收 human_input
    │
    ▼
LLM 推理（带 tools）
    │
    ├─ 选择 skill → RPC 调用 → 获取结果 → 继续推理
    │
    ├─ 直接回答 → 发布到 agent 流
    │
    └─ 任务完成 → agent_idle: True
```

---

## 使用 Ollama 本地 LLM（无网络）

适合清扫机器人/AGV 等不连网场景：

```bash
# 先安装并启动 Ollama
brew install ollama
ollama serve
ollama pull llama3.2

# 使用 Ollama 运行 Agent
dimos --simulation run unitree-go2-agentic-ollama
```

```python
# 代码中指定 Ollama 模型
blueprint = autoconnect(
    robot_stack(),
    agent(model="ollama:llama3.2"),
)
```

---

## 多 Agent 协调

DimOS 支持多个 Agent 在同一 Blueprint 中运行：

```python
# 主 Agent 负责任务规划
# 子 Agent 负责具体执行
blueprint = autoconnect(
    robot_hardware(),
    coordinator_agent(model="gpt-4o"),      # 主Agent：规划
    navigation_agent(model="ollama:llama3.2"),  # 子Agent：导航
    perception_agent(model="ollama:llama3.2"),  # 子Agent：感知
)
```

---

## 与清扫/AGV机器人的关联

### 清扫机器人 Agent 示例

```python
CLEANING_ROBOT_PROMPT = """
你是一个清扫机器人的 AI 大脑，控制一台商用扫地机器人。

# 角色
- 理解清扫任务，分解为具体动作
- 优先清扫脏污程度高的区域
- 遇到障碍物自动规避

# 可用技能
- start_cleaning_zone(zone_id): 开始清扫指定区域
- pause_cleaning(): 暂停清扫
- return_to_dock(): 返回充电桩
- report_status(): 报告当前状态
- identify_dirty_area(): 识别脏污区域
"""

cleaning_agent_blueprint = autoconnect(
    cleaning_robot_hardware(),
    agent(system_prompt=CLEANING_ROBOT_PROMPT, model="gpt-4o"),
    cleaning_skill_container(),
)
```

### AGV 调度 Agent 示例

```python
AGV_DISPATCH_PROMPT = """
你是仓储 AGV 调度 AI，负责协调多台 AGV 完成仓储任务。

# 可用技能
- dispatch_agv(agv_id, destination): 派遣 AGV 到目的地
- check_agv_battery(agv_id): 查询电量
- create_task(task_type, from_zone, to_zone): 创建搬运任务
- get_warehouse_status(): 获取仓库状态概览
"""
```
