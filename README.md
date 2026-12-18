# @dong-victor/dsh-mcphub

DSH 插件：把本地 [MCPHub](https://github.com/samanhappy/mcphub)（`@samanhappy/mcphub`，Dashboard 默认 `http://localhost:3000`）一站式聚合暴露的**全部 MCP server 工具**桥接进 DSH，让 Agent 在会话里直接调用。

MCPHub 自身就是一个 MCP server：它把所有已启用的 server 聚合在一个 Streamable HTTP 端点 `/mcp`（全局路由，工具名投影为 `<server名>-<工具名>`；也可用 `/mcp/<group>` 分组路由）。本插件用官方 MCP SDK 作为客户端连接该端点，把发现到的每个工具注册为 DSH 原生 Agent 工具：

```
mcp__mcphub__<server名>-<工具名>
# 例：mcp__mcphub__myserver-query
```

调用时参数 schema 与 MCPHub 发布的一致；`tools/call` 原样转发原始工具名（不做名字解析），调用结果按 MCP 文本块投影回模型上下文。

## 能力

- **工具桥接**：连接 MCPHub 聚合端点（或分组端点），注册全部工具为 Agent 原生工具（命名规范与 `@deepseek-ai/dsh-mcp-client` 一致：64 字符限制、非法字符替换、必要时追加确定性 hash）。
- **Agent 工具**：
  - `mcphub_status` —— 连接状态、端点、server / 工具清单（含 DSH 可调用名）、MCPHub `/health`；
  - `mcphub_resync` —— 强制重新同步工具集（MCPHub 侧增删改 server / 工具后使用）。
- **插件详情页「MCPHub 桥接」区块**：注册到 DSH 插件管理页的 `plugins.detail.section` 槽位，仅在本插件（`@dong-victor/dsh-mcphub`）自己的详情页渲染（入口：**设置 → 插件 → `@dong-victor/dsh-mcphub` → 详情**）。支持可编辑的 MCPHub 地址表单、连接状态徽章、按 server 分组的工具清单与手动刷新。
- **地址可编辑 + 动态重连**：默认连本地 `http://localhost:3000`，地址与分组可在详情页直接修改。保存后写入 `~/.dsh/dsh-mcphub/config.json` 并立即重连，无需重启宿主；「恢复默认」清除保存值回到本地默认。
- **健壮性**：断线自动指数退避重连；监听 `notifications/tools/list_changed` 热同步工具集；MCPHub 不可达时插件照常激活，详情页如实显示错误；换地址后旧 hub 工具立即注销。
- **宿主路由**：与 DSH `/api` 网关使用同一套认证与来源信任检查（`connection.admit`，降级回环/同源检查）：
  - `GET /api/dsh-mcphub/status`
  - `GET / POST / DELETE /api/dsh-mcphub/connection`

## 安装

环境要求：DSH `>=0.3.0-rc.1 <0.4.0`，且本机已运行 MCPHub（默认 `http://localhost:3000`）并启用至少一个 server。

```bash
dsh plugin --profile <name> add @dong-victor/dsh-mcphub
```

安装后重启 DSH 宿主进程以加载新插件。

## 配置（可选）

**默认即可用**：不配置也能连本机 `http://localhost:3000`。要换地址有两种方式：

1. **界面修改（推荐）**：在插件详情页「MCPHub 地址」表单填入地址并点击 **保存并连接**，立即重连并持久化到 `~/.dsh/dsh-mcphub/config.json`。
2. **Profile 配置**：在 profile 的 `cordis.patch.yml` 中覆盖部署级默认值：

```yaml
- id: mcphub
  name: '@dong-victor/dsh-mcphub'
  config:
    baseUrl: http://localhost:3000   # 部署默认 MCPHub 地址（界面保存的地址优先于它）
    group: ''                        # 留空=全局聚合 /mcp；填分组名= /mcp/<group>
    serverName: mcphub               # 工具命名空间（mcp__<serverName>__…）
    headers: {}                      # 附加 HTTP 头，如 { Authorization: 'Bearer xxx' }
    announceToAgent: true            # 是否向 Agent 公告本插件
    toolCallTimeoutMs: 60000         # 单次 tools/call 超时
    reconnect:
      enabled: true
      initialDelayMs: 500
      maxDelayMs: 30000
      maxAttempts: 10
```

地址优先级：**界面保存的地址 > profile 的 `baseUrl` > 默认 `http://localhost:3000`**。

## 开发与测试

```bash
npm install
npm test
```

## 兼容性

面向 **DSH `0.3.x`（`>=0.3.0-rc.1 <0.4.0`）**：
- Host 路由显式声明 `auth: 'anonymous'` 并通过 `connection.authentication` 服务的 `connection.admit(req)` 完成与 `/api` 网关一致的认证与来源校验。
- Client 端通过 `ctx.slots`（`plugins.detail.section`）与 `ctx.locale` 注册详情页区块。

## 已知限制

- 仅桥接 MCP **工具**能力（resources / prompts 暂不暴露）。
- 地址按 origin 保存：`http(s)://host[:port]`，路径部分会自动归一化（端点固定为 `${origin}/mcp[/<group>]`）。
- 仅在插件详情页展示状态区块；随时查看状态可让 Agent 调用 `mcphub_status`。

## License

MIT
