# RPC 系统与 Spec 协议模式

## 什么是 RPC

RPC（Remote Procedure Call，远程过程调用）允许一个 Module **跨进程调用另一个 Module 的方法**，就像调用本地函数一样。

DimOS 的 RPC 基于 pub/sub 系统（LCM/SHM/DDS）实现，不依赖任何额外的 RPC 框架。

---

## 基本 RPC 使用

### 定义 RPC 方法

```python
from dimos.core.core import rpc
from dimos.core.module import Module

class Calculator(Module):
    @rpc
    def add(self, a: int, b: int) -> int:
        return a + b

    @rpc
    def multiply(self, a: float, b: float) -> float:
        return a * b
```

### 调用 RPC 方法（通过 Spec 协议）

DimOS 推荐使用 **Spec 协议模式**进行类型安全的 RPC 调用。

```python
from typing import Protocol
from dimos.spec.utils import Spec
from dimos.core.core import rpc
from dimos.core.module import Module

# 1. 定义 Spec 接口（描述"需要什么能力"）
class ComputeSpec(Spec, Protocol):
    @rpc
    def add(self, a: int, b: int) -> int: ...

    @rpc
    def multiply(self, a: float, b: float) -> float: ...

# 2. 消费者声明依赖
class Client(Module):
    # 声明：我需要一个实现了 ComputeSpec 的模块
    calc: ComputeSpec

    @rpc
    def start(self) -> None:
        # Blueprint 在 build() 时自动注入匹配的模块
        result = self.calc.add(2, 3)        # 跨进程调用，透明
        print(f"2 + 3 = {result}")          # 输出: 5
```

---

## Spec 协议模式详解

Spec 是 DimOS 的**依赖注入机制**，解决模块间解耦问题。

```
┌─────────────────────────────────────────────────────┐
│  传统方式（耦合）                                      │
│    Client 直接引用 Calculator 实例 → 强依赖            │
│                                                      │
│  Spec 方式（解耦）                                    │
│    Client 声明 ComputeSpec 接口                      │
│    Blueprint 自动找到实现了该接口的模块注入              │
│    Client 不知道具体是哪个模块，只知道接口               │
└─────────────────────────────────────────────────────┘
```

**优势：**
- 编译时（build 时）检查，而非运行时崩溃
- 易于 mock 测试（换一个 MockCalculator 实现接口）
- 松耦合，可以随时替换实现

### 导航 Spec 示例（实际应用）

```python
# dimos/navigation/ 中定义的接口
class NavigatorSpec(Spec, Protocol):
    @rpc
    def set_goal(self, goal: PoseStamped) -> bool: ...

    @rpc
    def cancel_goal(self) -> bool: ...

    @rpc
    def get_state(self) -> str: ...

# 技能容器声明依赖
class NavigationSkillContainer(Module):
    _navigator: NavigatorSpec    # 由 Blueprint 自动注入

    @skill
    def go_to(self, x: float, y: float) -> str:
        """导航到指定位置。
        Args:
            x: X 坐标（米）
            y: Y 坐标（米）
        """
        pose = PoseStamped(position=(x, y, 0))
        self._navigator.set_goal(pose)
        return f"正在导航到 ({x}, {y})"
```

---

## RPC 调用方式

### 同步调用（最常用）

```python
# 直接调用，阻塞等待结果（默认超时 120 秒）
result = self.calc.add(2, 3)
```

### 底层 API（高级用法）

```python
# 同步，带超时控制
result, unsub = client.call_sync(
    "method_name",
    (args, kwargs),
    timeout=30.0
)
unsub()  # 清理订阅

# 异步
result = await client.call_async("method_name", (args, kwargs))

# 回调方式
unsub = client.call(
    "method_name",
    (args, kwargs),
    callback=lambda r: print(r)
)
```

---

## RPC 消息格式

```python
# 请求格式（自动序列化）
class RPCReq(TypedDict):
    id: float | None    # 唯一消息 ID（用于关联响应）
    name: str           # 方法名（"module_class.method_name"）
    args: (list, dict)  # 位置参数 + 关键字参数

# 响应格式（自动反序列化）
class RPCRes(TypedDict):
    id: float           # 对应请求的 ID
    res: Any            # 返回值
    exception: dict | None  # 异常信息（如果方法抛出了异常）
```

---

## RPC 与 Stream 的区别

| 维度 | Stream (In/Out) | RPC |
|------|----------------|-----|
| **通信模式** | 发布/订阅（广播） | 请求/响应（点对点） |
| **方向** | 单向推送 | 双向（请求+返回值） |
| **典型用途** | 传感器数据流 | 命令执行、查询状态 |
| **阻塞** | 非阻塞（异步） | 可同步阻塞 |
| **连接** | 一对多 | 一对一 |

**实践原则：**
- 传感器数据（图像、LiDAR、里程计）→ 用 Stream
- 命令执行（移动、抓取、停止）→ 用 RPC / @skill
- 状态查询（当前位置、电量）→ 用 RPC

---

## 旧式 RPC 调用（不推荐）

DimOS 也支持旧式 `rpc_calls` 方式，但有运行时失败的风险：

```python
# 旧式（不推荐，仅了解）
class MyModule(Module):
    rpc_calls: list[str] = ["Navigator.set_goal", "Navigator.cancel_goal"]

    @rpc
    def start(self):
        nav = self.get_rpc_calls("Navigator.set_goal")
        nav(some_goal)
```

**新项目一律使用 Spec 协议模式。**

---

## 实际 RPC 组合示例

完整的 RPC 调用链（取自 examples/rpc_calls.py）：

```python
from typing import Protocol
from dimos.core.blueprints import autoconnect
from dimos.core.core import rpc
from dimos.core.module import Module
from dimos.spec.utils import Spec


class Calculator(Module):
    """提供计算能力的模块"""

    @rpc
    def compute1(self, a: int, b: int) -> int:
        return a + b

    @rpc
    def compute2(self, a: float, b: float) -> float:
        return a + b


class ComputeSpec(Spec, Protocol):
    """计算能力接口定义"""

    @rpc
    def compute1(self, a: int, b: int) -> int: ...

    @rpc
    def compute2(self, a: float, b: float) -> float: ...


class Client(Module):
    """使用计算能力的模块"""
    calc: ComputeSpec  # 声明依赖，Blueprint 自动注入

    @rpc
    def start(self) -> None:
        print("compute1:", self.calc.compute1(2, 3))    # 5
        print("compute2:", self.calc.compute2(1.5, 2.5)) # 4.0


if __name__ == "__main__":
    autoconnect(
        Calculator.blueprint(),
        Client.blueprint(),
    ).build().loop()
```

运行：
```bash
cd /Users/liuyichun/Documents/code/dimos
python examples/rpc_calls.py
# 输出:
# compute1: 5
# compute2: 4.0
```

---

## 与清扫/AGV机器人的关联

RPC + Spec 模式非常适合机器人的任务分层控制：

```python
# AGV 调度系统示例

# 定义调度接口
class AGVSchedulerSpec(Spec, Protocol):
    @rpc
    def assign_task(self, agv_id: str, task: str) -> bool: ...

    @rpc
    def get_agv_status(self, agv_id: str) -> dict: ...

    @rpc
    def cancel_task(self, agv_id: str) -> bool: ...

# WMS（仓储管理系统）连接模块
class WMSConnector(Module):
    _scheduler: AGVSchedulerSpec  # 注入调度器

    @skill
    def dispatch_agv(self, zone: str, task_type: str) -> str:
        """派遣 AGV 到指定区域执行任务。
        Args:
            zone: 目标区域编号（如 A1、B3）
            task_type: 任务类型（pickup/delivery/charging）
        """
        agv_id = self._find_available_agv()
        self._scheduler.assign_task(agv_id, f"{task_type}:{zone}")
        return f"AGV {agv_id} 已派遣到 {zone} 执行 {task_type}"
```
