# 案例2：RPC 调用与 Spec 协议（rpc_calls.py）

## 源文件位置

`/Users/liuyichun/Documents/code/dimos/examples/rpc_calls.py`

## 完整源码

```python
from typing import Protocol

from dimos.core.blueprints import autoconnect
from dimos.core.core import rpc
from dimos.core.module import Module
from dimos.spec.utils import Spec


# ---- 服务提供方（可以在独立库中定义）----
class Calculator(Module):
    @rpc
    def compute1(self, a: int, b: int) -> int:
        return a + b

    @rpc
    def compute2(self, a: float, b: float) -> float:
        return a + b


# ---- 接口定义（描述"需要什么能力"）----
class ComputeSpec(Spec, Protocol):
    @rpc
    def compute1(self, a: int, b: int) -> int: ...

    @rpc
    def compute2(self, a: float, b: float) -> float: ...


# ---- 服务消费方 ----
class Client(Module):
    # 声明：我需要一个实现了 ComputeSpec 的模块
    # Blueprint 在 build() 时自动注入 Calculator 实例
    calc: ComputeSpec

    @rpc
    def start(self) -> None:
        print("compute1:", self.calc.compute1(2, 3))    # 输出: 5
        print("compute2:", self.calc.compute2(1.5, 2.5)) # 输出: 4.0


if __name__ == "__main__":
    autoconnect(
        Calculator.blueprint(),
        Client.blueprint(),
    ).build().loop()
```

---

## 逐步解析

### 1. 定义服务提供方（Calculator）

```python
class Calculator(Module):
    @rpc
    def compute1(self, a: int, b: int) -> int:
        return a + b
```

- 用 `@rpc` 装饰方法，使其可被跨进程调用
- 方法签名（参数类型、返回类型）用于 RPC 序列化/反序列化
- Calculator 是独立的 Module，运行在自己的进程中

### 2. 定义接口（ComputeSpec）

```python
class ComputeSpec(Spec, Protocol):
    @rpc
    def compute1(self, a: int, b: int) -> int: ...
    @rpc
    def compute2(self, a: float, b: float) -> float: ...
```

**这里的 `...` 是关键：** Spec 只定义接口，不实现逻辑。

- 继承 `Spec` + `Protocol`：告诉 Blueprint 这是一个依赖声明
- 方法体用 `...`：表示"我不实现，只是描述接口"
- `@rpc` 装饰器：表明这些方法通过 RPC 调用

### 3. 声明依赖（Client 中的 calc: ComputeSpec）

```python
class Client(Module):
    calc: ComputeSpec   # 这是关键！
```

`calc: ComputeSpec` 是**类型注解形式的依赖声明**，Blueprint 在 `build()` 时会：
1. 扫描 Blueprint 中所有 Module
2. 找到实现了 `ComputeSpec` 接口的模块（即 Calculator）
3. 将 Calculator 的 RPC 代理注入为 `self.calc`

如果没有找到匹配的模块，`build()` 时直接报错（而不是运行时崩溃）。

### 4. 调用 RPC

```python
@rpc
def start(self) -> None:
    result = self.calc.compute1(2, 3)  # 就像调用本地方法
    print(result)                       # 5
```

`self.calc.compute1(2, 3)` 实际上：
1. 序列化参数 `(2, 3)`
2. 通过 LCM pub/sub 发送 RPC 请求到 Calculator 进程
3. 等待响应（同步阻塞）
4. 反序列化返回值 `5`
5. 返回给调用者

**整个过程对开发者完全透明，就像本地函数调用。**

---

## 运行与输出

```bash
cd /Users/liuyichun/Documents/code/dimos
python examples/rpc_calls.py
```

预期输出：
```
compute1: 5
compute2: 4.0
```

---

## 深入理解：为什么需要 Spec 模式

### 传统方式（强耦合）

```python
# 直接引用具体类 → 强耦合
class Client(Module):
    def __init__(self):
        self.calculator = Calculator()  # 直接创建 → 无法替换

    def start(self):
        self.calculator.compute1(2, 3)
```

**问题：**
- 换一个实现（TestCalculator）需要修改 Client 代码
- 不同进程中无法直接引用对象

### Spec 方式（松耦合）

```python
# 只依赖接口 → 松耦合
class Client(Module):
    calc: ComputeSpec  # 只知道接口，不知道实现

    def start(self):
        self.calc.compute1(2, 3)

# 测试时，换一个 MockCalculator 就行
class MockCalculator(Module):
    @rpc
    def compute1(self, a: int, b: int) -> int:
        return 99  # 固定返回 99，用于测试

autoconnect(
    MockCalculator.blueprint(),  # 替换实现
    Client.blueprint(),
).build().loop()
```

---

## 扩展：多 Spec 依赖

一个 Module 可以依赖多个 Spec：

```python
class RobotController(Module):
    _navigator: NavigatorSpec     # 导航模块
    _manipulator: ArmSpec         # 机械臂模块
    _perception: PerceptionSpec   # 感知模块

    @rpc
    def start(self):
        # 调用导航
        self._navigator.set_goal(PoseStamped(...))

        # 调用感知
        objects = self._perception.detect_objects()

        # 调用机械臂
        if objects:
            self._manipulator.grab(objects[0].name)
```

---

## 与清扫/AGV机器人的关联

### 清扫机器人的模块间调用

```python
# 接口定义
class CleaningHardwareSpec(Spec, Protocol):
    @rpc
    def start_brush(self, speed: int) -> bool: ...
    @rpc
    def stop_brush(self) -> bool: ...
    @rpc
    def set_suction_power(self, level: int) -> bool: ...
    @rpc
    def get_dust_bin_level(self) -> float: ...

class NavigatorSpec(Spec, Protocol):
    @rpc
    def set_goal(self, x: float, y: float) -> bool: ...
    @rpc
    def cancel_goal(self) -> bool: ...
    @rpc
    def is_goal_reached(self) -> bool: ...

# 技能容器（依赖两个 Spec）
class CleaningSkillContainer(Module):
    _hardware: CleaningHardwareSpec
    _navigator: NavigatorSpec

    @skill
    def clean_spot(self, x: float, y: float, radius: float) -> str:
        """在指定位置进行点清扫。
        Args:
            x: 清扫中心 X 坐标（米）
            y: 清扫中心 Y 坐标（米）
            radius: 清扫半径（米）
        """
        # 先导航到目标
        self._navigator.set_goal(x, y)
        # 等待到达（简化，实际需要等待状态）
        # 开启清扫
        self._hardware.start_brush(speed=80)
        self._hardware.set_suction_power(level=3)
        return f"开始在 ({x:.1f}, {y:.1f}) 半径 {radius:.1f}m 内清扫"
```

### AGV 的仓库任务分发

```python
class WarehouseMapSpec(Spec, Protocol):
    @rpc
    def get_shelf_position(self, shelf_id: str) -> tuple: ...
    @rpc
    def get_station_position(self, station_id: str) -> tuple: ...
    @rpc
    def is_path_clear(self, from_pos: tuple, to_pos: tuple) -> bool: ...

class AGVTaskExecutor(Module):
    _navigator: NavigatorSpec
    _warehouse: WarehouseMapSpec

    @skill
    def execute_pickup_task(self, shelf_id: str, station_id: str) -> str:
        """执行从货架到工作站的完整搬运任务。
        Args:
            shelf_id: 源货架编号（如 A-001）
            station_id: 目标工作站编号（如 WS-005）
        """
        shelf_pos = self._warehouse.get_shelf_position(shelf_id)
        station_pos = self._warehouse.get_station_position(station_id)

        # 检查路径是否通畅
        if not self._warehouse.is_path_clear(shelf_pos, station_pos):
            return f"路径不通畅，任务暂缓"

        # 先去货架
        self._navigator.set_goal(*shelf_pos)
        return f"前往货架 {shelf_id}，取货后送往工作站 {station_id}"
```
