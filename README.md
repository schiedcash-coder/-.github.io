# Houdini MCP Integration

这个用于将 Claude 与 Houdini 集成的示例项目，使用 Anthropic 官方的 Model Context Protocol (MCP)。

## 特性

- Houdini 插件：监听本地端口并处理来自 Claude 的 JSON 命令。
- 渲染支持：通过 `HoudiniMCPRender.py` 提供单视图、四视图和指定相机渲染功能。
- OPUS 导入：下载 ZIP 包并将 USD/GLTF 文件导入 Houdini 场景。
- 兼容性增强：支持 Windows 和 Linux 虚拟环境 site-packages 查找路径。

## 安装

```bash
pip install .
```

如果你在 Houdini 内部运行脚本，则应使用 Houdini 内置 Python 解释器，并确保 `requests`、`python-dotenv` 和 `numpy` 可用。

## 使用

1. 配置 `urls.env` 中的 RapidAPI 参数。
2. 启动本地 MCP 桥接器：
   ```bash
   uv run houdini_mcp_server.py
   ```
3. 在 Houdini 中加载并启动 `HoudiniMCPServer`，监听默认端口 `9876`。

## 文件说明

- `houdini_mcp_server.py`：Claude 侧桥接脚本，通过 MCP 与 Houdini 交互。
- `server.py`：Houdini 侧服务，接收命令并执行节点/渲染/导入操作。
- `HoudiniMCPRender.py`：渲染工具集，创建摄像机并执行 OpenGL/Karma/Mantra 渲染。
- `pyproject.toml`：项目元数据和依赖声明。

## 注意

- Houdini 的 `hou` 模块只能在 Houdini 环境中导入，因此某些功能仅在 Houdini 内部可用。
- `PySide2` 和 Houdini 专用模块不应作为常规 Python 安装依赖项。