# Copilot-LMAPI

一个 VS Code 扩展，将 GitHub Copilot 的语言模型 API 桥接到兼容 OpenAI 的 HTTP 接口，让你能够通过标准的 OpenAI 客户端库来使用 Copilot 模型。

## 🚀 主要功能

- **OpenAI 兼容 API**：完全兼容 OpenAI Chat Completions API
- **动态模型发现**：实时发现所有可用的 Copilot 模型，无硬编码限制
- **LMAPI 直出模型元数据**：`/v1/models` 仅基于 VS Code LM API 实时返回的模型对象与运行时观测构建
- **函数/工具调用**：完整支持 OpenAI 函数调用规范
- **显式模型直连**：严格使用请求中指定的模型，不做隐式自动切换
- **流式响应支持**：通过 Server-Sent Events 实现实时流式响应
- **请求取消联动**：客户端断开、服务超时或关闭时会联动取消进行中的 LM 请求
- **本地服务器**：在本地运行，保护隐私和安全
- **实时监控**：状态栏集成和详细日志记录



## 🛠️ 安装方法

### 方法一：从 VSIX 文件安装（推荐）
1. 从 Releases 页面下载最新的 `.vsix` 文件
2. 打开 VS Code
3. 进入扩展视图（`Ctrl+Shift+X`）
4. 点击 "..." → "从 VSIX 安装..."
5. 选择下载的文件

## 🔧 配置设置

通过 VS Code 设置来配置扩展：

```json
{
    "copilot-lmapi.port": 58001,
    "copilot-lmapi.host": "127.0.0.1",
    "copilot-lmapi.authToken": "",
    "copilot-lmapi.autoStart": false,
    "copilot-lmapi.enableLogging": true,
    "copilot-lmapi.maxConcurrentRequests": 10,
    "copilot-lmapi.requestTimeout": 120000,
    "copilot-lmapi.modelCacheRefreshInterval": 300000,
    "copilot-lmapi.modelHealthCheckInterval": 600000,
    "copilot-lmapi.maxMessagesPerRequest": 1000,
    "copilot-lmapi.disableTokenLimit": false
}
```

### 配置选项

| 设置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `port` | number | `58001` | HTTP 服务器端口 (1024-65535) |
| `host` | string | `"127.0.0.1"` | 服务器主机地址（仅本地访问）|
| `authToken` | string | `""` | 可选固定 Bearer Token；留空时关闭 HTTP 鉴权 |
| `autoStart` | boolean | `false` | VS Code 启动时自动启动服务器 |
| `enableLogging` | boolean | `true` | 启用详细日志记录 |
| `maxConcurrentRequests` | number | `10` | 最大并发请求数 |
| `requestTimeout` | number | `120000` | 请求超时时间（毫秒）|
| `modelCacheRefreshInterval` | number | `300000` | 模型缓存刷新间隔（毫秒，默认5分钟）|
| `modelHealthCheckInterval` | number | `600000` | 模型健康检查间隔（毫秒，默认10分钟）|
| `maxMessagesPerRequest` | number | `1000` | 单次 `/v1/chat/completions` 请求允许的最大 `messages` 数量（100-10000）。这是一个消息数量的安全上限，不是模型 token/上下文窗口限制。像 Codex 这类恢复较长、tool-heavy session 的 coding agent，单次请求可能携带超过 100 条消息（包含大量 assistant tool_call / tool 结果消息），可按需调大此值。若遇到 prompt/context token 相关报错，应检查所选模型的 maxInputTokens（见下方 disableTokenLimit），而不是继续调大本项。不建议设置过大的值。 |
| `disableTokenLimit` | boolean | `false` | 是否跳过基于 maxInputTokens 的 prompt token 上限校验。默认保持 false；与 maxMessagesPerRequest 是两个独立的限制维度——即使消息数量在上限内，token 总数超出模型上下文窗口时该校验仍会拒绝请求。 |

## 🎯 使用方法

### 启动服务器

1. **命令面板**：按 `Ctrl+Shift+P` → 输入 "Copilot-LMAPI: Start LM API Server"
2. **状态栏**：点击右下角的服务器状态
3. **自动启动**：在设置中启用自动启动功能

### API 端点

### 认证方式

默认情况下，`copilot-lmapi.authToken` 为空，HTTP 鉴权关闭：

- 所有接口（包括 `/v1/models`、`/status`、`/v1/capabilities`）都允许无 `Authorization` 请求
- 即使客户端传了任意 `Authorization: Bearer <anything>`，也不会被拦截

如果你在设置里把 `copilot-lmapi.authToken` 设成非空字符串，则除 `/health` 和 `OPTIONS` 预检请求外，其余接口都需要携带精确匹配的 Bearer Token：

```http
Authorization: Bearer <your-configured-auth-token>
```

服务启动时会在 VS Code 提示信息中显示当前认证模式（禁用或固定 Token）。

#### 聊天完成
```
POST /v1/chat/completions
```

完全兼容 OpenAI Chat Completions API，包括：
- 流式和非流式响应
- 函数/工具调用（含多轮 tool_calls 往返）
- Temperature、top_p、max_tokens 参数
- 停止序列
- 存在和频率惩罚

当前说明：
- `image_url` 请求体结构可被 bridge 接收；当 `LanguageModelDataPart` 在运行时可用（`@types/vscode@1.110.0`+ 稳定 API）时，base64 data URI 图片会通过 `LanguageModelDataPart.image()` 原生传输给模型；不可用时退化为文本描述上下文。
- 对于 HTTP/HTTPS 外部图片 URL，当前版本不做远程获取，仅记录域名信息作为文本上下文。
- bridge 会把一组保守的生成控制项（当前包括 `stop` / `temperature` / `max_tokens` / `presence_penalty` / `frequency_penalty`）整理为 VS Code LM API `modelOptions`；`x_lmapi.model_options` 仅能补充这一受限子集，未知键会被过滤，若 runtime 仍拒绝这些 `modelOptions`，bridge 会在响应头发送前自动去掉它们重试一次。

工具调用兼容细节：
- 支持现代 `tools` + `tool_choice`（`none` / `auto` / `required` / 指定函数）
- 支持 legacy `functions` + `function_call`
- 流式响应统一实时返回 `tool_calls` 增量（避免多工具调用丢失）
- 非流式响应下，legacy `functions` 模式且仅单工具调用时返回 `function_call`
- 支持继续轮次：可接收 `assistant.tool_calls` 与 `tool` 角色消息（`tool_call_id`）并继续推理
- 兼容 legacy 续轮：支持 `function` 角色函数结果消息（按函数名关联到前序调用）

#### 模型列表
```
GET /v1/models
```

动态返回当前 Copilot 环境中所有可用的模型列表。

说明：
- 标准字段保持 OpenAI `GET /v1/models` 兼容。
- 每个模型额外返回 `x_lmapi` 扩展对象，补充：
  - `display_name` / `family` / `vendor` / `version`
  - `request_access`：是否已获得当前扩展对该模型的发送权限
- `capabilities`：当前 bridge 已确认可用的能力布尔值
- `capability_states` / `capability_sources`：把 `supported / unsupported / unknown` 与来源拆开，避免把未知误报成不支持
- `limits` / `limit_sources`：只输出 LMAPI 真实暴露或运行时观测到的限制，并标明来源；拿不到的字段会明确标成 `not-exposed-by-lmapi`
- 模型能力来源为 **VS Code LM API `selectChatModels()` 直出字段 + 当前扩展的运行时观测**，不再使用内置官方网页模型 metadata registry。
- `tools` / `vision` 能力在当前 bridge 中仅作为提示信息，不作为请求前硬拦截条件；真实请求始终优先尝试，再由 runtime / provider 给出成功或失败。
- 对同一 `id` 的多 vendor 变体会先去重，再输出到 `/v1/models` 和内部模型池，避免重复项放大统计结果。
- 本仓库当前依赖的是 VS Code `^1.92.0` 稳定类型面（`@types/vscode@^1.110.0`）：稳定面包含 `tools` / `toolMode` / `modelOptions` / `LanguageModelDataPart`（图片/多模态输入）/ `LanguageModelChatProvider` / `LanguageModelChatCapabilities`（`imageInput` / `toolCalling`），但不包含 `LanguageModelThinkingPart`。
- 官方仓库中存在 proposed `LanguageModelThinkingPart`，它不属于本仓库当前稳定类型面；因此 `/v1/models` 中与 reasoning 相关的字段默认保持 `unknown`，除非未来接入了真实 runtime 观测。

常见模型包括：gpt-4o, gpt-4.1, gpt-5, gpt-5-mini, claude-3.5-sonnet, claude-sonnet-4, claude-sonnet-4.6, gemini-2.0-flash-001, gemini-2.5-pro, o3-mini, o4-mini

#### 健康检查
```
GET /health
```

返回服务器健康状态和指标。

#### 状态信息
```
GET /status
```

返回详细的服务器和 Copilot 状态信息。

## 🔍 监控功能

### 状态栏
扩展在 VS Code 状态栏中添加状态指示器，显示：
- 服务器运行状态
- 端口号
- 快速访问控制

### 日志记录
详细日志可在以下位置查看：
1. **输出面板**：视图 → 输出 → "Copilot-LMAPI"
2. **命令**："Copilot-LMAPI: Show Server Status"

### 服务器指标
访问实时指标：
```
GET http://127.0.0.1:58001/status
```

## 🛡️ 安全特性

- **仅本地访问**：服务器默认仅绑定到 127.0.0.1
- **无需 API 密钥**：使用 VS Code 内置的 Copilot 身份验证
- **请求限制**：四层限流（并发、分钟、小时、令牌桶）+ 未授权请求限流
- **请求验证**：全面的输入验证和清理
- **错误隔离**：单个请求错误不会影响服务器稳定性

## 🚨 故障排除

### 常见问题

#### "没有可用的 Copilot 模型"
- 确保你有有效的 GitHub Copilot 订阅
- 检查 Copilot 扩展已安装并在 VS Code 中正常工作
- 尝试重启 VS Code

#### "端口已被占用"
- 在设置中更改端口号
- 终止占用端口的进程：`lsof -ti:58001 | xargs kill`

#### "权限被拒绝"
- 确保 VS Code 有适当的权限
- 尝试以管理员身份运行 VS Code（Windows）或使用 sudo（macOS/Linux）

#### 响应缓慢
- 检查网络连接
- 监控扩展日志是否有错误
- 尝试在设置中减少并发请求数

### 调试模式
在设置中启用调试日志：
```json
{
    "copilot-lmapi.enableLogging": true
}
```

在 VS Code 的输出面板中查看日志。

# 核心参考文档 
- https://code.visualstudio.com/api/extension-guides/ai/language-model
- https://code.visualstudio.com/api/references/vscode-api#lm
- https://code.visualstudio.com/api/extension-guides/ai/tools
- https://code.visualstudio.com/api/extension-guides/ai/ai-extensibility-overview
- https://code.visualstudio.com/api/extension-guides/ai/chat
- https://code.visualstudio.com/api/extension-guides/ai/chat-tutorial
- https://code.visualstudio.com/api/extension-guides/ai/language-model-tutorial
- https://code.visualstudio.com/api/extension-guides/ai/language-model-chat-provider
- https://code.visualstudio.com/api/extension-guides/ai/prompt-tsx
