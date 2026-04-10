# Review Gate V2 多窗口隔离方案

## 问题描述

当用户同时打开多个 Cursor 窗口时，每个窗口会启动一个独立的 MCP 服务器进程（`review_gate_v2_mcp.py`）和一个独立的 Extension 实例（`extension.js`）。它们通过 `/tmp/` 目录中的 JSON 文件进行通信，但所有进程都使用**相同的固定文件名**，导致竞争问题。

### 竞争点

1. **Trigger 文件争抢**：所有 MCP 进程写入同一个 `/tmp/review_gate_trigger.json`（+3 个 backup），所有 Extension 实例轮询同一组文件。先读到的窗口会消费掉文件（`unlinkSync`），导致正确的窗口收不到 trigger。

2. **Response 错乱**：Extension 写入 `review_gate_response_{trigger_id}.json` 和通用的 `review_gate_response.json` / `mcp_response.json`。MCP 服务器会 fallback 读取通用文件，可能读到其他窗口的响应。

3. **Log 文件共享**：所有 MCP 进程写入同一个 `/tmp/review_gate_v2.log`，Extension 通过检查这个文件的修改时间判断 MCP 是否活跃，但无法区分是哪个窗口的 MCP。

## 方案设计

### 核心思路

使用 **MCP 进程 PID** 作为隔离标识符。

选择 PID 而非 `vscode.env.sessionId` 的原因：
- MCP 已经在 trigger 文件中包含了 `pid` 字段（`review_gate_v2_mcp.py` 第 801 行）
- PID 天然唯一，无需额外生成
- 两端都可以直接获取

### 配对机制

**MCP → Extension 的绑定流程：**

1. MCP 服务器启动时，写入一个注册文件：`/tmp/review_gate_mcp_{pid}.register.json`
   - 内容包含 PID、启动时间戳
   
2. MCP 写 trigger 时，文件名改为：`/tmp/review_gate_trigger_{pid}.json`

3. Extension 启动时，通过 Cursor 的 MCP 管理 API 获知自己关联的 MCP PID（或者通过读取最新的 register 文件来发现）

4. Extension 只轮询属于自己 MCP PID 的 trigger 文件

**但 Extension 如何知道自己对应哪个 MCP 的 PID？**

最简单的方案：让 Extension 通过 workspace 路径建立关联。

1. MCP 服务器启动时，将自己的 PID + workspace 路径写入注册文件
2. Extension 用自己的 workspace 路径去匹配注册文件

更简单的替代方案：**让 Extension 持有自己的 session ID，并通过 trigger 文件内容的 `editor` 字段中传递 window 信息进行匹配。**

### 推荐方案（最小改动）

**用 MCP PID 作为文件名命名空间：**

#### MCP 服务器端修改 (`review_gate_v2_mcp.py`)

1. 在 `__init__` 中保存 `self.pid = os.getpid()`

2. `_trigger_cursor_popup_immediately()` 中：
   - 主 trigger 文件名：`review_gate_trigger_{self.pid}.json`
   - backup 文件名：`review_gate_trigger_{self.pid}_{i}.json`

3. `_wait_for_user_input()` 中：
   - 只读取带自身 PID 的 response 文件
   - 移除通用 fallback 文件的读取

4. 日志文件：`review_gate_v2_{self.pid}.log`（或保持共享但不用于状态判断）

5. 注册文件：启动时写入 `/tmp/review_gate_mcp_{self.pid}.register`

#### Extension 端修改 (`extension.js`)

1. `activate()` 中：
   - 生成或获取 `vscode.env.sessionId` 作为窗口唯一 ID
   - 写入本窗口标识文件：`/tmp/review_gate_ext_{sessionId}.json`

2. `startReviewGateIntegration()` 中：
   - 不再轮询固定的 trigger 文件名
   - 改为扫描 `/tmp/review_gate_trigger_*.json` pattern
   - 读取每个 trigger 文件的内容，检查 `data.trigger_id` 是否已被其他 Extension 处理
   - 使用**文件锁**或**原子重命名**来避免多个 Extension 同时消费同一个 trigger

3. `checkTriggerFile()` 中：
   - 读取 trigger 后，先检查其中的 PID 是否属于自己窗口的 MCP
   - 通过匹配 `register` 文件中的 workspace 路径来判断

4. Response 写入：
   - 文件名改为 `review_gate_response_{trigger_id}.json`（已经如此，无需改）
   - 移除通用的 `review_gate_response.json` 和 `mcp_response.json` 写入

### 最简方案（推荐优先实施）

**实际上，最简单且不易出错的方式是通过 Cursor 本身的 MCP 架构来保证隔离。**

Cursor 的 MCP 架构中，每个窗口的 Agent 通过 stdio 与对应的 MCP 进程通信。**MCP 到 Agent 的回传是通过 stdio 完成的，不存在竞争。** 竞争只发生在 MCP ↔ Extension 的文件通信阶段。

**因此只需要保证：每个 Extension 实例只处理属于自己窗口的 MCP 发出的 trigger。**

最简改法：

1. **MCP 端**：trigger 文件名加上 PID → `review_gate_trigger_{pid}.json`
2. **MCP 端**：启动时写注册文件 `/tmp/review_gate_mcp_registry.json`（一个共享文件，存所有活跃 MCP 的 PID 列表 + workspace 路径）
3. **Extension 端**：启动时查注册文件，找到与自己 workspace 匹配的 MCP PID
4. **Extension 端**：只轮询 `review_gate_trigger_{matched_pid}.json`

## 涉及文件

| 文件 | 修改内容 |
|------|---------|
| `review_gate_v2_mcp.py` | trigger/response 文件名加 PID，写注册文件，移除通用 fallback |
| `extension.js` | 查注册文件获取匹配 PID，只轮询特定 PID 的 trigger，移除通用 response 写入 |

## 实施步骤

1. ~~先修改 MCP 端，加上 PID 命名空间~~ ✅ 已完成
2. ~~修改 Extension 端，实现 PID 匹配和针对性轮询~~ ✅ 已完成
3. ~~保持向后兼容（如果找不到匹配，回退到旧的通用文件模式）~~ ✅ 已完成
4. 在第二个 Cursor 窗口中手动测试

## 已完成的修改

### MCP 服务器端 (`review_gate_v2_mcp.py`)
- `__init__` 中保存 `self.pid`，启动时写注册文件
- 新增 `_write_registry()` 方法写入 `/tmp/review_gate_mcp_registry.json`
- 新增 `_is_pid_alive()` 清理已失效 PID
- trigger 文件名变为 `review_gate_trigger_{pid}.json`（主+备份）
- `_wait_for_user_input()` 移除通用 fallback，只读 trigger_id 精确匹配的文件
- `_cleanup_stale_responses()` 改为仅清理 PID 作用域内文件
- shutdown 时移除 PID 特定 trigger 文件 + 从注册表移除自身

### Extension 端 (`extension.js`)
- 新增全局变量 `matchedMcpPid`
- 新增 `discoverMatchedMcpPid()` 函数，读注册文件，按 workspace 路径匹配 MCP PID
- `startReviewGateIntegration()` 改为只轮询匹配 PID 的 trigger 文件
- `checkTriggerFile()` 中从 trigger 内容提取 PID 用于动态绑定
- `logUserInput()` 移除通用 fallback response 文件写入
- 保留 fallback 模式：若未找到匹配 PID，则扫描所有 trigger 文件（兼容旧版本）
