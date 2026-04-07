# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目目标

本仓库是对 [DimensionalOS/dimos](https://github.com/dimensionalOS/dimos) 的中文学习知识库，面向从事**清扫机器人**和**仓储AGV机器人**的工程师，目标是：

1. 解析 dimos 的核心架构与实现模式
2. 整理可直接运行的中文注释示例
3. 结合清扫/AGV场景提出创新应用方案

## dimos 核心架构速览

dimos 是一个面向通用机器人的现代操作系统 SDK（无需 ROS），基于 Python 3.10+。

### 四个核心概念

| 概念 | 含义 |
|------|------|
| **Module** | 最小部署单元，以 Python 类形式并发运行 |
| **Blueprint** | 将多个 Module 组合并定义连接关系的配置 |
| **Stream** | Module 间的发布/订阅通信，用 `In[]`/`Out[]` 类型注解 |
| **Agent** | 具备目标的 AI 实体，可调用 Skills，支持 Claude/GPT/Ollama |

### 控制循环

100Hz 确定性控制环：`Read → Compute → Arbitrate → Route → Write`

### 关键能力模块

- **导航与建图**：SLAM、A* 路径规划、动态避障、前沿探索
- **感知与视觉**：YOLO 目标检测、VLM 语义理解、RealSense 深度
- **空间记忆**：时空 RAG、物体持久化追踪、语义检索
- **Agent 控制**：MCP 协议、自然语言指令、多 Agent 协调
- **操控**：逆运动学（Pinocchio）、xArm 集成

### 技术栈

- 通信：LCM / SHM / DDS / ROS2 兼容
- 仿真：MuJoCo、Isaac Sim、Genesis
- AI：LangChain、Anthropic SDK、Ollama
- 感知：YOLOv8、Transformers、Moondream VLM
- 响应式：ReactiveX (RxPy)

## 与清扫/AGV机器人的对应关系

| dimos 能力 | 清扫机器人应用 | 仓储AGV应用 |
|-----------|-------------|-----------|
| SLAM + 前沿探索 | 自主建图清扫区域 | 仓库地图构建 |
| 动态避障 | 实时绕过障碍物 | 货架/人员避让 |
| 多 Agent 协调 | 多机协同覆盖清扫 | 多 AGV 调度防碰 |
| VLM 语义感知 | 识别脏污区域/障碍类型 | 货物识别/货位检测 |
| 自然语言控制 | 语音/文字下发任务 | 调度系统自然语言接口 |
| 空间记忆 RAG | 记忆清扫历史和污染点 | 货物位置持久化记忆 |

## 知识库内容结构（建议）

```
docs/
  01-architecture/     # dimos 架构解析（中文）
  02-examples/         # 带注释的示例代码
  03-cleaning-robot/   # 清扫机器人创新方案
  04-agv-warehouse/    # 仓储AGV创新方案
  05-experiments/      # 实验记录
examples/              # 可运行的示例代码
```

## dimos 快速上手命令

```bash
# 安装（基础 + Unitree 支持）
uv pip install 'dimos[base,unitree]'

# 无硬件仿真运行
dimos --replay run unitree-go2

# 发送自然语言指令
dimos agent-send "explore the room"

# 列出所有可用 MCP 技能
dimos mcp list-tools

# 调用具体技能
dimos mcp call relative_move --arg forward=0.5
```

## 知识库文档（docs/）

| 文件 | 内容 |
|------|------|
| [docs/00-总览.md](docs/00-总览.md) | 项目定位、四大能力、架构全图、安装方式 |
| [docs/01-核心架构/01-模块系统.md](docs/01-核心架构/01-模块系统.md) | Module 类、@rpc、@skill、生命周期、多进程架构 |
| [docs/01-核心架构/02-数据流与传输层.md](docs/01-核心架构/02-数据流与传输层.md) | In/Out Stream、7种传输层、ReactiveX操作符 |
| [docs/01-核心架构/03-蓝图系统.md](docs/01-核心架构/03-蓝图系统.md) | autoconnect、Blueprint API、内置blueprint列表 |
| [docs/01-核心架构/04-RPC与协议.md](docs/01-核心架构/04-RPC与协议.md) | RPC原理、Spec协议模式、Stream vs RPC对比 |
| [docs/02-Agent系统/01-Agent模块.md](docs/02-Agent系统/01-Agent模块.md) | Agent配置、LLM支持、技能发现、Ollama本地推理 |
| [docs/02-Agent系统/02-技能系统.md](docs/02-Agent系统/02-技能系统.md) | @skill规则、内置技能列表、SkillContainer模板 |
| [docs/02-Agent系统/03-MCP协议.md](docs/02-Agent系统/03-MCP协议.md) | McpServer/Client、JSON-RPC格式、外部集成 |
| [docs/03-消息类型/消息类型参考.md](docs/03-消息类型/消息类型参考.md) | Twist、Pose、Image、PointCloud2等所有消息类型 |
| [docs/04-案例解析/01-相机灰度化.md](docs/04-案例解析/01-相机灰度化.md) | Stream管道模式、图像处理流水线 |
| [docs/04-案例解析/02-RPC调用.md](docs/04-案例解析/02-RPC调用.md) | Spec协议注入、跨进程RPC完整示例 |
| [docs/04-案例解析/03-简单虚拟机器人.md](docs/04-案例解析/03-简单虚拟机器人.md) | 差速轮模型、配置系统、命令超时、多语言互操作 |
| [docs/05-导航感知/导航与感知.md](docs/05-导航感知/导航与感知.md) | A*规划、SLAM、YOLOv8、VLM、空间记忆RAG |
| [docs/06-CLI参考.md](docs/06-CLI参考.md) | 所有CLI命令、MCP工具命令、调试工具、环境变量 |

## 参考资源

- dimos 源码（本地）：`/Users/liuyichun/Documents/code/dimos`
- dimos GitHub：https://github.com/dimensionalOS/dimos
- 支持的硬件：Unitree Go2/B1/G1、xArm、AgileX Piper、MAVLink 无人机
