# Hermes Agent 中文学习入口

这组文档面向希望系统理解 Hermes Agent 源码设计与实现的读者，目标不是翻译源码，而是帮你更快建立整体设计心智模型。

建议按下面顺序阅读：

1. [学习路线](./学习路线.md)
2. [架构设计总览](./架构设计总览.md)
3. [核心源码解析](./核心源码解析.md)
4. [源码阅读地图](./源码阅读地图.md)
5. [Python 源码速读](./Python对照速读.md)

配合源码食用的主文件：

- `run_agent.py`：主会话循环，最重要
- `model_tools.py`：工具发现、过滤、调度
- `tools/registry.py`：工具注册中心
- `cli.py`：CLI 交互壳层
- `toolsets.py`：工具能力包配置
- `hermes_state.py`：SQLite 会话存储
- `hermes_constants.py`：路径与 profile 约定
- `hermes_logging.py`：统一日志初始化

如果你准备边读边跑，建议优先：

1. 跑一遍 CLI
2. 跟一次完整用户请求在 `run_agent.py` 里的流转
3. 再看工具注册与 session 存储

如果你希望我继续往下做，我下一轮可以继续补：

- `agent/prompt_builder.py`、`agent/context_compressor.py`、`agent/memory_manager.py` 的第二批中文注释
- `gateway/run.py` 与 `ui-tui/` 的中文架构解析
- 一份“按函数级别展开”的源码精读笔记
