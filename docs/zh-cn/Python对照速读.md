# Python 源码速读

这份文档只服务一个目标：降低阅读 Hermes 源码时的语法摩擦。

## 1. 最常见语法对照

### 1.1 定义函数

```python
def handle_function_call(name: str, args: dict) -> str:
    return "ok"
```

可先理解为：定义了一个带参数和返回值说明的普通函数。

## 2. 类与实例方法

```python
class AIAgent:
    def chat(self, message: str) -> str:
        return "..."
```

理解方式：

- `self` 就是实例本身
- 实例方法调用时会自动把当前对象传进来

## 3. 字典与列表

```python
msg = {"role": "user", "content": "hi"}
items = [msg]
```

理解方式：

- dict 用来表示键值结构
- list 用来表示有序元素集合

## 4. `None`

Python 的 `None` 可以先理解为“没有值”或“空值”。

## 5. `with`

```python
with open(path, "r") as f:
    data = f.read()
```

读法：

- 进入一个自动管理资源的作用域
- 退出时自动执行清理逻辑

## 6. `try / except / finally`

```python
try:
    risky()
except Exception as e:
    handle(e)
finally:
    cleanup()
```

把它理解成标准异常处理结构即可。

## 7. 列表推导式

```python
names = [u["name"] for u in users if u.get("name")]
```

你可以先把它理解成“对集合做过滤和映射的一种紧凑写法”。

## 8. 模块导入

```python
from hermes_constants import get_hermes_home
```

先把它理解成：从另一个模块导入当前需要用到的名字。

## 9. 类型注解怎么看

```python
List[Dict[str, Any]]
Optional[str]
str | None
```

快速读法：

- `List[X]` = X 数组
- `Dict[str, Any]` = key 为字符串的对象
- `Optional[str]` / `str | None` = 字符串或空值

先把它们当“说明文”，不要过度纠结。

## 10. Hermes 里你最常见的 Python 习惯用法

### 10.1 宽参数初始化

Hermes 的很多对象初始化参数很多，阅读时更建议先按“参数分组”理解，而不是逐个记忆。

### 10.2 用 dict 表示消息结构

例如：

```python
{"role": "assistant", "content": "..."}
```

这就是 Hermes 运行时里最核心的数据形态之一。

### 10.3 大量依赖模块级函数

你会看到很多非 class 方法，这是 Python 常见风格，不代表设计松散；很多时候它只是把纯函数抽出来而已。

## 11. 阅读时最有用的心法

1. 先找函数入口
2. 看参数代表什么
3. 看局部状态如何变化
4. 看 return 给谁

你只要抓住这 4 步，Python 不会成为主要障碍。
