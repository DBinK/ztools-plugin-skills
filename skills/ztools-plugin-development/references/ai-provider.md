# AI API 与 Provider 开发参考

> 官方出处：[AI API](https://docs.z-tools.top/ai-plugin-guide.html#ai-api) · [Provider API 与开发](https://docs.z-tools.top/ai-plugin-guide.html#provider-api-%E4%B8%8E%E5%BC%80%E5%8F%91)（独立页：[AI API](https://docs.z-tools.top/ai-api.html) · [Provider 开发指南](https://docs.z-tools.top/provider-development-guide.html)）

AI 模型能力与 Provider（翻译、OCR）相互独立；AI 模型不属于 Provider。

## AI API

公开接口分工：
- `ztools.ai`：调用模型，由 ZTools 自动执行 `window.exports` 已注册工具的调用循环（最多 25 轮）。
- `ztools.aiChat`：发起单轮流式请求，由插件自行确认、执行并回填工具调用循环。
- `ztools.allAiModels`：获取当前可用模型列表（不含 API Key 与 API URL）。

### `ztools.ai(option, streamCallback)`

省略 `streamCallback` 为非流式调用；传入回调为流式调用。

- **option**: `object`（必须包含非空 `messages` 数组）
  - `model`: `string` - （可选）`allAiModels()` 返回的 `value` 或兼容旧版的 `id`；省略时使用首个可用模型。
  - `messages`: `AiMessage[]` - 消息数组。
  - `tools`: `AiTool[]` - （可选）OpenAI Function Calling 格式的工具定义。
- **streamCallback**: `(chunk: AiStreamChunk) => void` - （可选）流式回调。
- **返回**: `PromiseLike & { abort: () => void }`
  - 非流式：resolve 为完整的助手消息。
  - 流式：每次回调收到一个助手消息片段，Promise 完成表示流结束。
- **异常**: 请求失败时 reject 并携带错误信息。

```javascript
// 非流式调用
const result = await ztools.ai({
  messages: [{ role: "user", content: "你好" }]
});
console.log(result.content);

// 流式调用与中断
const request = ztools.ai(
  { messages: [{ role: "user", content: "写一段说明文字" }] },
  (chunk) => {
    if (chunk.content) appendText(chunk.content);
    if (chunk.reasoning_content) appendReasoning(chunk.reasoning_content);
  }
);
await request;
request.abort();
```

### `ztools.aiChat(option, eventCallback)`

发起单轮流式 Chat Completions 请求。ZTools 负责解析模型、保护供应商凭据、适配供应商协议并传输流，但不会确认、执行或回填工具调用。

- **option**: `AiChatOption`
  - `model`: `string` - （可选）优先传 `allAiModels()` 的 `value`（兼容 `id`）；省略用首个可用模型。
  - `messages`: `AiMessage[]` - 必填且非空，支持 `system`、`user`、`assistant`、`tool` 角色。
  - `tools`: `AiTool[]` - （可选）Function Calling 工具定义。
  - `toolChoice`: `'auto' | 'none' | 'required'` - （可选）工具选择策略。
  - `reasoningEffort`: `'off' | 'minimal' | 'low' | 'medium' | 'high' | 'xhigh' | 'max'` - （可选）推理档位。
  - `reasoning`: `{ effort?: string }` - （可选、兼容字段）推荐用 `reasoningEffort`。
  - `temperature`: `number` - （可选）采样温度。
  - `maxTokens`: `number` - （可选）最大输出 token 数。
  - `timeout`: `number` - （可选）超时毫秒数，默认约 120 秒，限制在 `5000`～`300000` 毫秒之间。
  - `streamBatchIntervalMs`: `number` - （可选）连续流事件合并窗口（`0`～`1000` 毫秒），省略或传 `0` 时逐事件回调；不会跨越推理结束、工具调用边界或请求结束边界。
- **eventCallback**: `(event: AiChatEvent) => void`
- **返回**: `Promise<AiChatResult> & { abort: () => void }`
- **异常**: reject 的错误对象含稳定 `code`，并可能含 `status`、`providerCode`、`requestId`、`retryAfterMs`。

流式事件（`event.type`）：

| `event.type` | 字段 | 说明 |
| --- | --- | --- |
| `request` | `requestId` | 请求已创建 |
| `reasoning` | `delta` | 增量推理内容 |
| `reasoning_end` | 无 | 推理结束，正文或工具事件即将开始 |
| `content` | `delta` | 增量正文 |
| `tool_call` | `index`、`id`、`name`、`argumentsDelta` | 增量工具调用信息 |
| `usage` | `usage` | Token 用量信息 |

完整响应结构（续写工具调用轮次时建议原样保留 `replay_state` 在对应的 assistant message 中）：

```javascript
{
  role: "assistant",
  content: "最终回答",
  reasoning_content: "模型推理内容或 null",
  tool_calls: [],
  finish_reason: "stop",
  usage: {
    prompt_tokens: 10,
    completion_tokens: 20,
    total_tokens: 30
  },
  replay_state: {}
}
```

工具调用循环示例（`tool_calls` 每项 `function.arguments` 为 JSON 字符串）：

```javascript
const messages = [{ role: "user", content: "查询天气" }];
const tools = [
  {
    type: "function",
    function: {
      name: "get_weather",
      description: "查询城市天气",
      parameters: {
        type: "object",
        properties: { city: { type: "string" } },
        required: ["city"]
      }
    }
  }
];

const request = ztools.aiChat({ messages, tools }, (event) => {
  if (event.type === "content") appendText(event.delta);
});

const assistant = await request;
if (assistant.tool_calls.length > 0) {
  const call = assistant.tool_calls[0];
  const input = JSON.parse(call.function.arguments);
  const output = await getWeather(input.city);

  messages.push({ ...assistant });
  messages.push({
    role: "tool",
    tool_call_id: call.id,
    content: JSON.stringify(output)
  });
  // 将 messages 作为下一次 aiChat 的输入继续请求
}
```

### `ztools.allAiModels()`

获取当前用户可用的 AI 模型列表。
- **返回**: `Promise<AiModel[]>`
- **异常**: 获取失败时 reject。

模型字段：

| 字段 | 说明 |
| --- | --- |
| `id` | 兼容旧插件的可读模型 ID |
| `value` | 新插件优先回传的稳定模型选择 ID |
| `label` | 展示名称 |
| `providerId` | Provider ID |
| `providerLabel` | Provider 展示名称 |
| `modelId` | 供应商远端模型 ID |
| `description` | 模型描述 |
| `icon` | 模型图标 |
| `cost` | 成本标识 |
| `contextWindow` | 上下文窗口大小 |
| `inputModalities` | 支持的输入模态（如 `text`、`image`） |
| `reasoning` | 支持的推理档位与默认档位 |

```javascript
try {
  const models = await ztools.allAiModels();
  for (const model of models) {
    console.log(model.label, model.value || model.id);
  }
} catch (error) {
  console.error("获取 AI 模型失败", error);
}
```

### AI 类型说明

```typescript
type AiMessage = {
  role: "system" | "user" | "assistant" | "tool";
  content?: string | Array<TextContentPart | ImageContentPart>;
  reasoning_content?: string;
  tool_calls?: AiToolCall[];
  tool_call_id?: string;
  name?: string;
  replay_state?: AiChatReplayState;
};

type AiTool = {
  type: "function";
  function?: {
    name: string;
    description: string;
    parameters: {
      type: "object";
      properties: Record<string, unknown>;
      required?: string[];
    };
  };
};

type AiToolCall = {
  id: string;
  type: "function";
  function: {
    name: string;
    arguments: string;
  };
};
```

多模态消息示例：

```javascript
{
  role: "user",
  content: [
    { type: "text", text: "描述这张图片" },
    {
      type: "image_url",
      image_url: { url: "data:image/png;base64,...", detail: "auto" }
    }
  ]
}
```

`usage` 通常包含 `prompt_tokens`、`completion_tokens`、`total_tokens`，部分供应商还返回 `cache_read_tokens`、`cache_write_tokens`、`reasoning_tokens`。

## Provider API 与开发（翻译 / OCR）

ZTools 将翻译和 OCR 抽象为 Provider。插件可注册自己的 Provider，也可消费已启用的其他 Provider。

### 支持的类型契约

| `type` | 用途 | 输入 | 输出 |
| --- | --- | --- | --- |
| `translation` | 文本翻译 | `{ text, from?, to? }` | `{ text, detectedFrom? }` |
| `ocr` | 图片文字识别 | `{ image, lang? }` | `{ text, blocks?, confidence? }` |

`ocr.image` 可为本地路径、Data URI 或 URL，具体支持范围取决于 Provider 实现。

### 声明与注册

先在 `plugin.json.providers` 中声明（声明格式见本技能的 `references/plugin-json.md`），再在 `preload.js` 用相同的声明 `key` 调用 `ztools.registerProvider(key, handler)`：

- **key**: `string` - 必须与 `plugin.json.providers` 中的 key 一致（每个 key 只能注册一个处理器）。
- **handler**: `(input: object) => Promise<object>` - 返回符合对应 `type` 的结果。
- **返回**: `void`
- **异常**: key 未声明、为空或 handler 不是函数时抛出 Error。

```javascript
ztools.registerProvider("baidu", async ({ text, from, to }) => {
  const response = await fetch("https://example.com/translate", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ text, from, to })
  });
  const data = await response.json();
  return { text: data.translated, detectedFrom: data.detectedSource };
});

ztools.registerProvider("cloud_ocr", async ({ image, lang }) => {
  const response = await fetch("https://example.com/ocr", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ image, lang })
  });
  const data = await response.json();
  return { text: data.text, blocks: data.blocks, confidence: data.confidence };
});
```

### 消费 Provider

任何插件都可消费已启用的 Provider，无需自身声明。

#### `ztools.providers.getProviders(type)`
查询 Provider 列表。`type`（可选）：`'translation' | 'ocr'`；省略返回全部。
- **返回**: `Promise<object[]>` - 每项含 `id`、`type`、`label`、`description`、`source`、`isDefault` 等字段。

#### `ztools.providers.getDefaultProvider(type)`
查询指定类型的默认 Provider。
- **返回**: `Promise<object | null>` - 无可用 Provider 时返回 `null`。

#### `ztools.providers.invokeProvider(type, input, providerId)`
调用 Provider；省略 `providerId` 时使用该类型默认 Provider。失败抛 Error，需 `try/catch`。
- **返回**: `Promise<object>`

```javascript
const result = await ztools.providers.invokeProvider(
  "translation",
  { text: "hello", to: "zh" },
  "plugin:cloud-services:baidu"
);
```

#### `ztools.translate(text, options)`
翻译便捷封装。
- **options**: `{ from?: string, to?: string, providerId?: string }`（可选）
- **返回**: `Promise<{ text: string, detectedFrom?: string }>`

#### `ztools.ocr(image, options)`
OCR 便捷封装。
- **options**: `{ lang?: string, providerId?: string }`（可选）
- **返回**: `Promise<{ text: string, blocks?: string[], confidence?: number }>`

```javascript
const translation = await ztools.translate("hello", { from: "en", to: "zh" });
const ocr = await ztools.ocr("/path/to/image.png", { lang: "eng" });
const custom = await ztools.translate("hello", {
  providerId: "plugin:cloud-services:baidu",
  to: "zh"
});
```

### 默认 Provider 选择规则

未指定 `providerId` 时按以下顺序选择：
1. 用户在设置页指定的默认 Provider。
2. 该类型下第一个启用的 Provider。
3. 该类型下第一个可用的 Provider。

无可用 Provider 时抛出 Error。Provider 的启用状态、默认项和参数由用户在设置页管理，插件不应直接修改。
