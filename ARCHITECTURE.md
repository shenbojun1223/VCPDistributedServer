# VCP Distributed Server — Architecture Document / 架构文档

> **Bilingual Edition · 双语版**
> English section first, Chinese section follows / 英文部分在前，中文部分在后

---

# PART I — ENGLISH

---

## 1. Project Purpose and Overview

### What is VCP Distributed Server?

**VCP Distributed Server** is a standalone satellite node for the VCP (Variable & Command Protocol) ecosystem. It connects to a central VCPToolBox instance over WebSocket, registers its locally installed plugins, and executes tool calls on behalf of the main server. The main server sees every remote plugin as a transparent "[云端] (Cloud)" tool — identical in interface to a local plugin.

### Relationship to VCPToolBox

```
┌─────────────────────────────────────────────────────┐
│           VCPToolBox (Main Server)                    │
│   /v1/chat/completions · Plugin.js · WebSocketServer │
│                                                       │
│  Sees all distributed plugins as: [云端]PluginName    │
└───────────┬────────────────────────┬─────────────────┘
            │ WebSocket              │ WebSocket
            │ (VCP_Key auth)         │ (VCP_Key auth)
            ▼                        ▼
┌───────────────────────┐  ┌───────────────────────┐
│ Distributed Node A     │  │ Distributed Node B     │
│ "GPU-Farm-01"          │  │ "FileServer-LAN"       │
│ - SciCalculator        │  │ - FileOperator          │
│ - ImageGen             │  │ - CodeSearcher          │
└───────────────────────┘  └───────────────────────┘
```

### Why Use It?

| Use Case | Example |
|---|---|
| **Heavy computation offload** | GPU-intensive image/video generation on a dedicated render farm |
| **Access to specific resources** | File operations on an internal LAN server, specialized hardware (IoT, lab instruments) |
| **Horizontal scalability** | Spread workload across multiple machines to increase capacity |
| **Geographic distribution** | Run plugins closer to data sources or end users |

### Technology Stack

| Component | Technology |
|---|---|
| Runtime | Node.js |
| Communication | WebSocket (ws library) |
| HTTP services | Express (for service-type plugins) |
| Process management | child_process (spawn) |
| Scheduling | node-schedule (cron) |
| Configuration | dotenv (config.env) |

---

## 2. How It Registers and Communicates with the Main Server

### 2.1 Connection Lifecycle

```
Node starts
    ↓
[1] Load config.env (Main_Server_URL, VCP_Key, ServerName)
    ↓
[2] Plugin.js scans /Plugin/*/plugin-manifest.json
    → Loads all plugin manifests
    → Initializes service/hybrid plugins
    → Initializes static plugins (cron-scheduled)
    ↓
[3] Start local HTTP server (Express, port from DIST_SERVER_PORT or random)
    ↓
[4] Open WebSocket to main server:
    ws://{Main_Server_URL}/vcp-distributed-server/VCP_Key={VCP_Key}
    ↓
[5] On successful connection:
    ├── Send "register_tools" message (all plugin manifests)
    ├── Send "report_ip" message (local IPs, public IP, HTTP port)
    └── Start static placeholder update timer (every 30s)
    ↓
[6] Listen for "execute_tool" messages from main server
    ↓
[7] On disconnect: exponential backoff reconnection (5s → 10s → 20s → ... → 60s max)
```

### 2.2 WebSocket Message Protocol

All messages are JSON over WebSocket. Four message types:

#### Node → Main Server

| Type | Purpose | Payload |
|---|---|---|
| `register_tools` | Announce available plugins | `{serverName, tools: [manifest, ...]}` |
| `report_ip` | Report network addresses | `{serverName, localIPs: [...], publicIP, httpPort}` |
| `update_static_placeholders` | Push static plugin values | `{serverName, placeholders: {key: value, ...}}` |
| `tool_result` | Return execution result | `{requestId, status: "success"\|"error", result\|error}` |

#### Main Server → Node

| Type | Purpose | Payload |
|---|---|---|
| `execute_tool` | Request plugin execution | `{requestId, toolName, toolArgs}` |

### 2.3 Tool Execution Flow

```
Main server receives tool call from LLM
    ↓
Plugin.js on main server checks: is this a distributed plugin?
    Yes → WebSocketServer sends "execute_tool" to the registered node
    ↓
DistributedServer.handleToolExecutionRequest()
    ↓
Is it "internal_request_file"?
    Yes → Read file from local disk, return as base64
    No  → pluginManager.processToolCall(toolName, toolArgs)
          ↓
          Is plugin type "hybridservice" + direct protocol?
              Yes → Call serviceModule.processToolCall() directly
              No  → Spawn child process (STDIO protocol)
                    Write toolArgs as JSON to stdin
                    Collect stdout output
                    Parse JSON result
    ↓
Send "tool_result" back to main server via WebSocket
    ↓
Main server injects result into LLM context
```

### 2.4 Authentication

- The node authenticates using the `VCP_Key` in the WebSocket URL path.
- This key **must match exactly** the `VCP_Key` configured on the main VCPToolBox server.
- There is no separate token exchange — the key is verified on initial connection.

### 2.5 Reconnection Strategy

- On WebSocket disconnect, the node waits and retries.
- **Exponential backoff**: starts at 5 seconds, doubles each attempt, caps at 60 seconds.
- On successful reconnect, the interval resets to 5 seconds.
- Re-registration of tools happens automatically on each new connection.

---

## 3. Directory Structure and Key Files

```
VCPDistributedServer/
│
├── VCPDistributedServer.js    # Main entry point — DistributedServer class
│                               #   - WebSocket connection to main server
│                               #   - Tool registration and IP reporting
│                               #   - Message routing (execute_tool → Plugin.js)
│                               #   - Static placeholder periodic push
│                               #   - Reconnection with exponential backoff
│                               #   - Local HTTP server for service plugins
│                               #   - Graceful shutdown (SIGINT/SIGTERM)
│
├── Plugin.js                   # Plugin manager (PluginManager class)
│                               #   - Scans /Plugin/*/plugin-manifest.json
│                               #   - Loads manifests, validates required fields
│                               #   - Loads plugin-specific config.env
│                               #   - Manages service modules (require + init)
│                               #   - Executes synchronous plugins via spawn
│                               #   - Executes hybrid plugins via direct call
│                               #   - Manages static plugins (cron + placeholder)
│                               #   - Config resolution (global env → plugin env)
│
├── Plugin/                     # Plugin directory (auto-discovered)
│   ├── SciCalculator/          # Example: Scientific calculator plugin
│   │   ├── plugin-manifest.json    # Manifest (synchronous, stdio, python)
│   │   └── calculator.py          # Python entry point
│   │
│   └── FileOperator/          # Example: File system operations plugin
│       ├── plugin-manifest.json    # Manifest (synchronous, stdio, node)
│       └── FileOperator.js        # Node.js entry point
│
├── config.env.example          # Configuration template
├── config.env                  # Active configuration (user-created)
├── package.json                # Node.js dependencies
├── package-lock.json           # Dependency lock file
├── start_server.bat            # Windows launch script
└── README.md                   # Setup guide (Chinese)
```

### Key File Responsibilities

| File | Role |
|---|---|
| `VCPDistributedServer.js` | Orchestrates everything: WebSocket lifecycle, message handling, HTTP server, plugin manager integration, graceful shutdown |
| `Plugin.js` | Plugin discovery, manifest loading, execution routing (STDIO spawn or direct module call), static placeholder management, cron scheduling |
| `config.env` | All runtime configuration: main server URL, auth key, node name, HTTP port, debug mode |
| `Plugin/*/plugin-manifest.json` | Declares each plugin's type, entry point, communication protocol, capabilities, config schema, and (for static plugins) refresh cron |

---

## 4. How Plugins Work on the Distributed Node

### 4.1 Supported Plugin Types

| Type | Execution Model | Communication |
|---|---|---|
| `synchronous` | Spawn child process per call, wait for result | STDIO (JSON in stdin → JSON from stdout) |
| `static` | Runs periodically on a cron schedule; pushes placeholder values to main server | STDIO (output → placeholder value) |
| `service` | Long-running module loaded via `require()`; registers Express routes | Direct (in-process function call) |
| `hybridservice` | Long-running module + tool call handler | Direct (`processToolCall()` method) |

### 4.2 Plugin Manifest Schema

Every plugin must have a `plugin-manifest.json` in its directory:

```json
{
  "manifestVersion": "1.0.0",
  "name": "UniquePluginName",
  "version": "1.0.0",
  "displayName": "Human-Readable Name",
  "description": "What this plugin does",
  "author": "Author Name",
  "pluginType": "synchronous",
  "entryPoint": {
    "type": "python|node|shell",
    "command": "python script.py"
  },
  "communication": {
    "protocol": "stdio",
    "timeout": 60000
  },
  "configSchema": {
    "MY_SETTING": {
      "type": "string|integer|boolean",
      "description": "What this setting controls",
      "default": "value"
    }
  },
  "capabilities": {
    "systemPromptPlaceholders": [
      {"placeholder": "{{MyPlaceholder}}"}
    ],
    "invocationCommands": [
      {
        "commandIdentifier": "MyCommand",
        "description": "How to invoke this tool (shown to LLM)",
        "example": "Example invocation"
      }
    ],
    "responseFormatToAI": "###Result: {result}###"
  },
  "refreshIntervalCron": "*/5 * * * *",
  "dependencies": {
    "python": ">=3.7",
    "libraries": ["numpy"]
  }
}
```

### 4.3 STDIO Communication Protocol

For `synchronous` plugins (the most common type):

**Input** (written to child process stdin):
```json
{
  "commandId": "CommandName",
  "expression": "parameter value",
  "otherParam": "value"
}
```

**Output** (read from child process stdout):
```json
{
  "status": "success",
  "result": "The computed answer or text output"
}
```

Or on error:
```json
{
  "status": "error",
  "error": "Description of what went wrong"
}
```

### 4.4 Plugin Configuration Resolution

Configuration values are resolved in this priority order:

1. **Plugin-specific `config.env`** — file inside the plugin directory.
2. **Global `config.env`** — file at the project root.
3. **System environment variables** — `process.env`.

The `configSchema` in the manifest declares expected keys and types. The PluginManager reads values, casts types (string → integer/boolean), and passes them as environment variables to the child process.

### 4.5 Static Plugins and Placeholders

Static plugins produce values that are injected into LLM system prompts on the main server. They work differently from tool-call plugins:

1. On startup, the node runs each static plugin once.
2. The output is stored as a placeholder value (e.g., `{{MyPlaceholder}}`).
3. If `refreshIntervalCron` is set, the plugin re-runs on that schedule.
4. Every 30 seconds, the node pushes all placeholder values to the main server via `update_static_placeholders`.
5. The main server's `messageProcessor.js` substitutes these placeholders into prompts.

### 4.6 Service and Hybrid Plugins

Service plugins are loaded as Node.js modules (`require()`) and can:
- Register Express routes on the node's HTTP server via `registerRoutes(app, config, basePath)`.
- Handle tool calls directly via `processToolCall(toolArgs)` (hybrid type).
- Maintain persistent state (database connections, WebSocket clients, etc.).

### 4.7 Internal File Request

The main server can request files from a distributed node using the special `internal_request_file` tool name:
```json
{
  "toolName": "internal_request_file",
  "toolArgs": { "fileUrl": "file:///path/to/local/file.png" }
}
```
The node reads the file, base64-encodes it, and returns it with the correct MIME type. This enables the main server to serve files that physically reside on remote nodes.

---

## 5. How to Deploy a New Node

### 5.1 Prerequisites

- **Node.js** v16 or higher
- A running VCPToolBox main server instance
- Network connectivity between the node and the main server (WebSocket)

### 5.2 Step-by-Step Deployment

```bash
# 1. Clone or copy the VCPDistributedServer directory
git clone <repo-url>
cd VCPDistributedServer

# 2. Install dependencies
npm install

# 3. Create configuration
cp config.env.example config.env
```

Edit `config.env`:
```env
# Main server WebSocket URL (use ws:// not http://)
Main_Server_URL="ws://192.168.1.100:6005"

# Must match the VCP_Key on the main server exactly
VCP_Key="your-secret-key"

# Descriptive name for this node (shown in main server logs)
ServerName="GPU-Farm-01"

# HTTP port for service plugins (0 = auto-assign)
DIST_SERVER_PORT=7974

# Verbose logging
DebugMode="True"
```

```bash
# 4. Add plugins to the Plugin/ directory
mkdir -p Plugin/MyPlugin
# Copy plugin files + plugin-manifest.json

# 5. Install plugin dependencies (if any)
# e.g., for Python plugins:
pip install numpy scipy sympy

# 6. Start the node
node VCPDistributedServer.js
# Or on Windows:
start_server.bat
```

### 5.3 Verifying the Connection

On successful startup you should see:

```
[GPU-Farm-01] Initializing...
[DistPluginManager] Starting plugin discovery...
[DistPluginManager] Loaded manifest: 科学计算器 (SciCalculator, Type: synchronous)
[DistPluginManager] Loaded manifest: 文件操作器 (FileOperator, Type: synchronous)
[DistPluginManager] Plugin discovery finished. Loaded 2 plugins.
[GPU-Farm-01] HTTP server listening on 0.0.0.0:7974
[GPU-Farm-01] Attempting to connect to main server at ws://192.168.1.100:6005/vcp-distributed-server/VCP_Key=...
[GPU-Farm-01] Successfully connected to main server.
[GPU-Farm-01] Sent registration for 2 tools to the main server.
[GPU-Farm-01] Reported IP addresses to main server: Local: 192.168.1.50, Public: 203.0.113.42, HTTP Port: 7974
```

On the **main server** console, you should see the node's connection and its registered tools appearing as `[云端]SciCalculator`, `[云端]FileOperator`.

### 5.4 Docker Deployment (Manual)

```dockerfile
FROM node:18-slim
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
CMD ["node", "VCPDistributedServer.js"]
```

```bash
docker build -t vcp-distributed-node .
docker run -d \
  --name vcp-node-gpu \
  -v ./Plugin:/app/Plugin \
  -v ./config.env:/app/config.env \
  vcp-distributed-node
```

---

## 6. Customization and Extension Points

### 6.1 Creating a Custom Synchronous Plugin

This is the simplest and most common plugin type.

**Step 1:** Create directory and manifest:
```
Plugin/
└── MyAwesomeTool/
    ├── plugin-manifest.json
    └── main.py          # or main.js, main.sh
```

**Step 2:** Write `plugin-manifest.json`:
```json
{
  "name": "MyAwesomeTool",
  "displayName": "My Awesome Tool",
  "pluginType": "synchronous",
  "entryPoint": {
    "type": "python",
    "command": "python main.py"
  },
  "communication": {
    "protocol": "stdio",
    "timeout": 30000
  },
  "capabilities": {
    "invocationCommands": [
      {
        "commandIdentifier": "MyAwesomeToolRequest",
        "description": "Description shown to the LLM explaining how to use this tool...",
        "example": "Example invocation format..."
      }
    ]
  }
}
```

**Step 3:** Implement the entry point (e.g., `main.py`):
```python
import sys
import json

input_data = json.loads(sys.stdin.read())
# Process the request...
result = {"status": "success", "result": "Your output here"}
print(json.dumps(result, ensure_ascii=False))
```

**Step 4:** Restart the node — the plugin is auto-discovered.

### 6.2 Creating a Static Placeholder Plugin

Static plugins push live data into LLM system prompts (e.g., system metrics, weather, sensor readings).

```json
{
  "name": "SystemStatus",
  "displayName": "System Status Monitor",
  "pluginType": "static",
  "entryPoint": {
    "command": "node status.js"
  },
  "communication": { "timeout": 10000 },
  "refreshIntervalCron": "*/5 * * * *",
  "capabilities": {
    "systemPromptPlaceholders": [
      { "placeholder": "{{SystemStatus}}" }
    ]
  }
}
```

The script outputs a string that becomes the placeholder value. On the main server, `{{SystemStatus}}` in any prompt is replaced with the latest output.

### 6.3 Creating a Hybrid Service Plugin

For plugins that need persistent state, HTTP routes, and tool-call handling:

```json
{
  "name": "MyService",
  "pluginType": "hybridservice",
  "entryPoint": { "script": "service.js" },
  "communication": { "protocol": "direct" },
  "capabilities": {
    "invocationCommands": [...]
  }
}
```

The module must export:
```javascript
module.exports = {
  registerRoutes(app, config, basePath) {
    app.get('/my-service/health', (req, res) => res.json({ ok: true }));
  },
  async processToolCall(toolArgs) {
    // Handle tool call, return result object
    return { status: "success", data: "..." };
  }
};
```

### 6.4 Plugin-Specific Configuration

Each plugin can have its own `config.env` file inside its directory:
```
Plugin/MyPlugin/config.env
```
Values here override global `config.env` for that plugin only. The plugin's `configSchema` declares expected keys with types and defaults.

### 6.5 Multi-Node Topology

Deploy multiple nodes for different purposes:

```
VCPToolBox (Main Server :6005)
    │
    ├── Node "GPU-Render" (:7974)
    │   └── FluxGen, ComfyUI, SunoGen
    │
    ├── Node "File-Server" (:7975)
    │   └── FileOperator, CodeSearcher
    │
    ├── Node "Calc-Cluster" (:7976)
    │   └── SciCalculator, DataAnalyzer
    │
    └── Node "IoT-Bridge" (:7977)
        └── TableLampRemote, SensorReader
```

Each node is independent — they can run different operating systems, have different plugins, and be in different networks (as long as they can reach the main server's WebSocket).

### 6.6 Modifying the Node Itself

| What to change | Where |
|---|---|
| Static placeholder push frequency | `setupStaticPlaceholderUpdates()` — change `30000` ms interval |
| Reconnection timing | `reconnectInterval` (initial 5s), `maxReconnectInterval` (max 60s) |
| Add custom message types | `handleMainServerMessage()` — add new `parsedMessage.type` handlers |
| Add middleware to HTTP server | `this.app.use(...)` in `initialize()` |
| Change plugin scan directory | `PLUGIN_DIR` constant in `Plugin.js` |

---

---

# 第二部分 — 中文

---

## 1. 项目目的与概述

### VCP 分布式服务器是什么？

**VCP 分布式服务器**是 VCP（变量与命令协议）生态系统的独立卫星节点。它通过 WebSocket 连接到中央 VCPToolBox 实例，注册其本地安装的插件，并代表主服务器执行工具调用。主服务器将每个远程插件视为透明的"[云端]"工具——接口与本地插件完全相同。

### 与 VCPToolBox 的关系

```
┌─────────────────────────────────────────────────────┐
│           VCPToolBox（主服务器）                       │
│   /v1/chat/completions · Plugin.js · WebSocketServer │
│                                                       │
│  将所有分布式插件显示为：[云端]PluginName              │
└───────────┬────────────────────────┬─────────────────┘
            │ WebSocket              │ WebSocket
            │（VCP_Key 认证）         │（VCP_Key 认证）
            ▼                        ▼
┌───────────────────────┐  ┌───────────────────────┐
│ 分布式节点 A           │  │ 分布式节点 B           │
│ "GPU算力农场-01"       │  │ "文件服务器-内网"       │
│ - SciCalculator        │  │ - FileOperator          │
│ - ImageGen             │  │ - CodeSearcher          │
└───────────────────────┘  └───────────────────────┘
```

### 使用场景

| 场景 | 示例 |
|---|---|
| **重型计算卸载** | 在专用渲染农场上进行 GPU 密集型图像/视频生成 |
| **访问特定资源** | 内网 LAN 服务器上的文件操作，专用硬件（IoT、实验仪器）|
| **水平扩展** | 将工作负载分散到多台机器以增加容量 |
| **地理分布** | 在靠近数据源或终端用户的位置运行插件 |

---

## 2. 注册与通信机制

### 2.1 连接生命周期

```
节点启动
    ↓
[1] 加载 config.env（Main_Server_URL、VCP_Key、ServerName）
    ↓
[2] Plugin.js 扫描 /Plugin/*/plugin-manifest.json
    → 加载所有插件 manifest
    → 初始化 service/hybrid 插件
    → 初始化 static 插件（定时任务）
    ↓
[3] 启动本地 HTTP 服务器（Express，端口来自 DIST_SERVER_PORT 或随机）
    ↓
[4] 打开 WebSocket 连接到主服务器：
    ws://{Main_Server_URL}/vcp-distributed-server/VCP_Key={VCP_Key}
    ↓
[5] 连接成功后：
    ├── 发送 "register_tools" 消息（所有插件 manifest）
    ├── 发送 "report_ip" 消息（本地 IP、公网 IP、HTTP 端口）
    └── 启动静态占位符更新定时器（每 30 秒）
    ↓
[6] 监听来自主服务器的 "execute_tool" 消息
    ↓
[7] 断开连接时：指数退避重连（5s → 10s → 20s → ... → 最大 60s）
```

### 2.2 WebSocket 消息协议

所有消息均为 WebSocket 上的 JSON。四种消息类型：

#### 节点 → 主服务器

| 类型 | 用途 | 负载 |
|---|---|---|
| `register_tools` | 声明可用插件 | `{serverName, tools: [manifest, ...]}` |
| `report_ip` | 报告网络地址 | `{serverName, localIPs: [...], publicIP, httpPort}` |
| `update_static_placeholders` | 推送静态插件值 | `{serverName, placeholders: {key: value, ...}}` |
| `tool_result` | 返回执行结果 | `{requestId, status: "success"\|"error", result\|error}` |

#### 主服务器 → 节点

| 类型 | 用途 | 负载 |
|---|---|---|
| `execute_tool` | 请求插件执行 | `{requestId, toolName, toolArgs}` |

### 2.3 工具执行流程

```
主服务器收到 LLM 的工具调用
    ↓
主服务器 Plugin.js 检查：这是分布式插件吗？
    是 → WebSocketServer 发送 "execute_tool" 到注册节点
    ↓
DistributedServer.handleToolExecutionRequest()
    ↓
是 "internal_request_file"？
    是 → 从本地磁盘读取文件，以 base64 返回
    否 → pluginManager.processToolCall(toolName, toolArgs)
          ↓
          插件类型是 "hybridservice" + direct 协议？
              是 → 直接调用 serviceModule.processToolCall()
              否 → 生成子进程（STDIO 协议）
                    将 toolArgs 作为 JSON 写入 stdin
                    收集 stdout 输出
                    解析 JSON 结果
    ↓
通过 WebSocket 发送 "tool_result" 回主服务器
    ↓
主服务器将结果注入 LLM 上下文
```

### 2.4 认证机制

- 节点使用 WebSocket URL 路径中的 `VCP_Key` 进行认证。
- 此密钥**必须与**主 VCPToolBox 服务器上配置的 `VCP_Key` **完全一致**。
- 没有单独的令牌交换——密钥在初始连接时验证。

### 2.5 重连策略

- WebSocket 断开时，节点等待后重试。
- **指数退避**：从 5 秒开始，每次翻倍，上限 60 秒。
- 成功重连后，间隔重置为 5 秒。
- 每次新连接时自动重新注册工具。

---

## 3. 目录结构与关键文件

```
VCPDistributedServer/
│
├── VCPDistributedServer.js    # 主入口 — DistributedServer 类
│                               #   - WebSocket 连接到主服务器
│                               #   - 工具注册与 IP 报告
│                               #   - 消息路由（execute_tool → Plugin.js）
│                               #   - 静态占位符定期推送
│                               #   - 指数退避重连
│                               #   - 本地 HTTP 服务器（服务类插件）
│                               #   - 优雅关闭（SIGINT/SIGTERM）
│
├── Plugin.js                   # 插件管理器（PluginManager 类）
│                               #   - 扫描 /Plugin/*/plugin-manifest.json
│                               #   - 加载 manifest，验证必填字段
│                               #   - 加载插件特定 config.env
│                               #   - 管理服务模块（require + 初始化）
│                               #   - 通过 spawn 执行同步插件
│                               #   - 通过直接调用执行混合插件
│                               #   - 管理静态插件（cron + 占位符）
│                               #   - 配置解析（全局 env → 插件 env）
│
├── Plugin/                     # 插件目录（自动发现）
│   ├── SciCalculator/          # 示例：科学计算器插件
│   │   ├── plugin-manifest.json
│   │   └── calculator.py
│   │
│   └── FileOperator/          # 示例：文件系统操作插件
│       ├── plugin-manifest.json
│       └── FileOperator.js
│
├── config.env.example          # 配置模板
├── config.env                  # 活跃配置（用户创建）
├── package.json                # Node.js 依赖
├── start_server.bat            # Windows 启动脚本
└── README.md                   # 安装指南（中文）
```

---

## 4. 插件在分布式节点上的工作方式

### 4.1 支持的插件类型

| 类型 | 执行模型 | 通信方式 |
|---|---|---|
| `synchronous` | 每次调用生成子进程，等待结果 | STDIO（JSON 写入 stdin → JSON 从 stdout 读取）|
| `static` | 按 cron 计划定期运行；将占位符值推送到主服务器 | STDIO（输出 → 占位符值）|
| `service` | 通过 `require()` 加载的长期运行模块；注册 Express 路由 | Direct（进程内函数调用）|
| `hybridservice` | 长期运行模块 + 工具调用处理器 | Direct（`processToolCall()` 方法）|

### 4.2 STDIO 通信协议

对于 `synchronous` 插件（最常见类型）：

**输入**（写入子进程 stdin）：
```json
{"commandId": "CommandName", "param1": "value1"}
```

**输出**（从子进程 stdout 读取）：
```json
{"status": "success", "result": "计算结果或文本输出"}
```

### 4.3 配置解析优先级

1. **插件特定 `config.env`** — 插件目录内的文件
2. **全局 `config.env`** — 项目根目录的文件
3. **系统环境变量** — `process.env`

### 4.4 静态插件与占位符

静态插件将实时数据注入主服务器 LLM 系统提示中：

1. 启动时，节点运行每个静态插件一次。
2. 输出存储为占位符值（如 `{{MyPlaceholder}}`）。
3. 如果设置了 `refreshIntervalCron`，插件按该计划重新运行。
4. 每 30 秒，节点通过 `update_static_placeholders` 将所有占位符值推送到主服务器。
5. 主服务器的 `messageProcessor.js` 将这些占位符替换到提示中。

### 4.5 内部文件请求

主服务器可以使用特殊的 `internal_request_file` 工具名从分布式节点请求文件：
```json
{"toolName": "internal_request_file", "toolArgs": {"fileUrl": "file:///path/to/file.png"}}
```
节点读取文件，base64 编码，并返回正确的 MIME 类型。这使主服务器能够提供物理驻留在远程节点上的文件。

---

## 5. 如何部署新节点

### 5.1 前提条件

- **Node.js** v16 或更高版本
- 正在运行的 VCPToolBox 主服务器实例
- 节点与主服务器之间的网络连通性（WebSocket）

### 5.2 逐步部署

```bash
# 1. 克隆或复制 VCPDistributedServer 目录
git clone <repo-url>
cd VCPDistributedServer

# 2. 安装依赖
npm install

# 3. 创建配置
cp config.env.example config.env
```

编辑 `config.env`：
```env
# 主服务器 WebSocket URL（使用 ws:// 不是 http://）
Main_Server_URL="ws://192.168.1.100:6005"

# 必须与主服务器上的 VCP_Key 完全匹配
VCP_Key="your-secret-key"

# 此节点的描述性名称（显示在主服务器日志中）
ServerName="GPU算力农场-01"

# 服务类插件的 HTTP 端口（0 = 自动分配）
DIST_SERVER_PORT=7974

# 详细日志
DebugMode="True"
```

```bash
# 4. 将插件添加到 Plugin/ 目录
mkdir -p Plugin/MyPlugin
# 复制插件文件 + plugin-manifest.json

# 5. 安装插件依赖（如有）
pip install numpy scipy sympy

# 6. 启动节点
node VCPDistributedServer.js
# 或 Windows：
start_server.bat
```

### 5.3 验证连接

成功启动后应看到：
```
[GPU算力农场-01] Initializing...
[DistPluginManager] Plugin discovery finished. Loaded 2 plugins.
[GPU算力农场-01] HTTP server listening on 0.0.0.0:7974
[GPU算力农场-01] Successfully connected to main server.
[GPU算力农场-01] Sent registration for 2 tools to the main server.
```

在**主服务器**控制台上，应看到节点的连接和工具注册为 `[云端]SciCalculator`、`[云端]FileOperator`。

---

## 6. 自定义与扩展点

### 6.1 创建自定义同步插件

**最简单也最常见的插件类型。**

1. 创建 `Plugin/MyPlugin/` 目录
2. 编写 `plugin-manifest.json`（声明 `synchronous` 类型、`stdio` 协议）
3. 实现入口脚本（Python/Node.js/Shell）
4. 重启节点——插件自动发现

**Python 入口示例：**
```python
import sys, json
input_data = json.loads(sys.stdin.read())
result = {"status": "success", "result": "输出结果"}
print(json.dumps(result, ensure_ascii=False))
```

### 6.2 创建静态占位符插件

静态插件将实时数据推送到 LLM 提示词中（如系统状态、天气、传感器读数）。

在 manifest 中设置 `"pluginType": "static"`，添加 `refreshIntervalCron` 和 `systemPromptPlaceholders`。

### 6.3 创建混合服务插件

需要持久状态、HTTP 路由和工具调用处理的插件。

模块必须导出：
```javascript
module.exports = {
  registerRoutes(app, config, basePath) { /* 注册路由 */ },
  async processToolCall(toolArgs) { /* 处理调用 */ }
};
```

### 6.4 插件特定配置

每个插件可以有自己的 `config.env`，放在插件目录内。此处的值仅对该插件覆盖全局 `config.env`。

### 6.5 多节点拓扑

```
VCPToolBox（主服务器 :6005）
    │
    ├── 节点 "GPU渲染" (:7974)   — FluxGen、ComfyUI、SunoGen
    ├── 节点 "文件服务" (:7975)   — FileOperator、CodeSearcher
    ├── 节点 "计算集群" (:7976)   — SciCalculator、DataAnalyzer
    └── 节点 "IoT网桥" (:7977)   — TableLampRemote、SensorReader
```

每个节点独立——可以运行不同操作系统、安装不同插件、位于不同网络（只要能到达主服务器的 WebSocket）。

### 6.6 修改节点本身

| 修改内容 | 位置 |
|---|---|
| 静态占位符推送频率 | `setupStaticPlaceholderUpdates()` — 修改 `30000` ms 间隔 |
| 重连时间配置 | `reconnectInterval`（初始 5s）、`maxReconnectInterval`（最大 60s）|
| 添加自定义消息类型 | `handleMainServerMessage()` — 添加新的 `parsedMessage.type` 处理器 |
| 为 HTTP 服务器添加中间件 | `this.app.use(...)` 在 `initialize()` 中 |
| 更改插件扫描目录 | `Plugin.js` 中的 `PLUGIN_DIR` 常量 |

---

*Document generated: 2026-03-31*
*文档生成日期：2026-03-31*
