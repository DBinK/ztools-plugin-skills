# plugin.json 配置规范

> 官方出处：[plugin.json 配置](https://docs.z-tools.top/ai-plugin-guide.html#plugin-json-%E9%85%8D%E7%BD%AE)（独立页：[plugin.json](https://docs.z-tools.top/plugin-json.html)）

`plugin.json` 定义插件如何与 ZTools 集成，是创建插件时首先编写的文件，必须为合法 JSON（无注释、无尾逗号）。

## 配置文件格式

```json
{
  "name": "example",
  "title": "示例插件",
  "description": "这是一个示例插件",
  "version": "1.0.0",
  "platform": ["darwin"],
  "main": "index.html",
  "logo": "logo.png",
  "preload": "preload.js",
  "features": [
    {
      "code": "hello",
      "explain": "hello world",
      "cmds": ["hello", "你好"]
    }
  ]
}
```

## 基础字段说明

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `name` | `string` | 是 | 插件唯一标识（ID），建议使用稳定英文标识 |
| `title` | `string` | 是 | 在 ZTools 中展示给用户的显示名称 |
| `description` | `string` | 否 | 插件描述 |
| `version` | `string` | 否 | 插件版本号 |
| `platform` | `Array<'win32' \| 'darwin' \| 'linux'>` | 否 | 限制整个插件支持的平台；不填默认全平台支持。**仅写在顶层 `platform`，不要写进 `features[]`** |
| `main` | `string` | 条件必填 | 与 `preload` 至少提供一个；有界面插件必填 `main`（相对 `plugin.json` 的 `.html` 路径或在线地址），纯后台插件可仅填 `preload` |
| `logo` | `string` | 是 | 插件 Logo，必须为 `png` 或 `jpg` 文件 |
| `preload` | `string` | 条件必填 | 与 `main` 至少提供一个；纯后台插件必填 `preload`，可在其中调用 Node.js 与 Electron API |

## `tools` 工具声明（MCP）

- 类型：`Record<string, ToolDeclaration>`，必填：否。
- 声明插件通过 `ztools.registerTool` 暴露给 ZTools MCP 服务的工具。对象 key 必须与 preload 中 `ztools.registerTool(name, handler)` 的 `name` 一致。

```json
{
  "tools": {
    "list_files": {
      "description": "列出指定目录中的文件",
      "inputSchema": {
        "type": "object",
        "properties": {
          "path": { "type": "string" }
        },
        "required": ["path"]
      },
      "outputSchema": {
        "type": "object"
      }
    }
  }
}
```

`ToolDeclaration` 字段：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `description` | `string` | 是 | 工具说明 |
| `inputSchema` | `object` | 是 | 符合 JSON Schema 的输入结构 |
| `outputSchema` | `object` | 否 | 工具输出结构 |

工具声明只描述名称和数据结构，实际处理器仍需在 preload 中注册（详见本技能的 `references/api-core.md` 的 `ztools.registerTool`）。

## `providers` Provider 声明

- 类型：`Record<string, ProviderDeclaration>`，必填：否。
- 声明插件提供的翻译或 OCR Provider。对象 key 是插件内唯一标识，不必等于 `type`；同一插件可为同一 `type` 声明多个不同 key。后续 `ztools.registerProvider(key, handler)` 必须使用相同的 key。

```json
{
  "providers": {
    "baidu": {
      "type": "translation",
      "label": "百度翻译",
      "description": "百度翻译服务"
    },
    "cloud_ocr": {
      "type": "ocr",
      "label": "云 OCR"
    }
  }
}
```

`ProviderDeclaration` 字段：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `type` | `'translation' \| 'ocr'` | 是 | `translation` 输入为 `{ text, from?, to? }`；`ocr` 输入为 `{ image, lang? }` |
| `label` | `string` | 否 | 设置页展示的名称；省略时使用插件名称 |
| `description` | `string` | 否 | 设置页展示的说明 |

完整注册、消费与选择规则见本技能的 `references/ai-provider.md`。

## 开发模式字段说明

- `development`（`object`，可选）：开发模式下的配置，同名字段会覆盖基础配置字段。
- `development.main`（`string`，可选）：开发模式下的插件入口地址（如 `"http://localhost:5173"`），格式与 `main` 相同。

## 插件应用功能字段（`features`）

`features`（`Array<Feature>`，可选）定义插件支持的功能及其触发方式（平台限制见顶层 `platform`，不写入 `features[]`）。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `code` | `string` | 功能唯一标识，用于区分不同功能，不得重复 |
| `explain` | `string` | 功能说明，显示在搜索结果中 |
| `cmds` | `Array<string \| RegexCmd \| OverCmd \| ImgCmd \| FilesCmd>` | 触发指令列表 |

## 指令类型详解

### 文本指令（String）

用户输入完全匹配该文本时触发：

```json
{
  "features": [
    {
      "code": "hello",
      "explain": "打招呼",
      "cmds": ["hello", "你好"]
    }
  ]
}
```

### 正则表达式指令（RegexCmd）

使用正则表达式匹配用户输入：

```json
{
  "features": [
    {
      "code": "color",
      "explain": "颜色预览",
      "cmds": [
        {
          "type": "regex",
          "label": "颜色预览",
          "match": "/^#([0-9a-fA-F]{6}|[0-9a-fA-F]{3})$/i",
          "minLength": 4
        }
      ]
    }
  ]
}
```

- `type`: 固定为 `"regex"`
- `label`: 匹配成功后显示的名称
- `match`: 正则表达式字符串（例如 `"/^abc/i"`）
- `minLength`: 触发匹配的最小字符长度

### 全局匹配指令（OverCmd）

匹配任意文本，适用于需要处理所有输入的场景（如翻译、搜索插件）：

```json
{
  "features": [
    {
      "code": "translate",
      "explain": "翻译",
      "cmds": [
        {
          "type": "over",
          "label": "翻译",
          "exclude": "/^exclude/i",
          "minLength": 1,
          "maxLength": 1000
        }
      ]
    }
  ]
}
```

- `type`: 固定为 `"over"`
- `label`: 显示的名称
- `exclude`: （可选）排除匹配的正则表达式字符串
- `minLength`: （可选）最小字符数
- `maxLength`: （可选）最大字符数（默认 `10000`）

### 图片匹配指令（ImgCmd）

用户粘贴图片到 ZTools 时触发，适用于图片压缩、格式转换、OCR 识别、图片编辑、图片上传等场景：

```json
{
  "features": [
    {
      "code": "image-process",
      "explain": "图片处理",
      "cmds": [
        {
          "type": "img",
          "label": "图片处理"
        }
      ]
    }
  ]
}
```

- `type`: 固定为 `"img"`
- `label`: 显示的名称

### 文件匹配指令（FilesCmd）

用户粘贴文件或文件夹到 ZTools 时触发，适用于批量重命名、格式转换、压缩打包、批量上传、代码文件批量处理等场景：

```json
{
  "features": [
    {
      "code": "file-process",
      "explain": "文件处理",
      "cmds": [
        {
          "type": "files",
          "label": "批量重命名",
          "fileType": "file",
          "extensions": ["txt", "md", "json"],
          "match": "/^test/i",
          "minLength": 1,
          "maxLength": 100
        }
      ]
    }
  ]
}
```

- `type`: 固定为 `"files"`
- `label`: 显示的名称
- `fileType`: （可选）`"file"` 仅匹配文件，`"directory"` 仅匹配文件夹；省略时两者都匹配
- `extensions`: （可选）文件扩展名数组，仅对文件有效（不检查文件夹），如 `["jpg", "png", "gif"]`
- `match`: （可选）匹配文件（夹）名称的正则表达式字符串，如 `"/^test/i"`
- `minLength`: （可选）最少文件数，默认 `1`
- `maxLength`: （可选）最多文件数，默认 `10000`

匹配规则：
1. 先检查文件数量是否在 `minLength` 和 `maxLength` 范围内。
2. 再检查每个文件是否满足已指定的 `fileType`、`extensions` 与 `match` 条件。
