---
name: ztools-plugin-development
description: 开发、改造、调试、构建和发布 ZTools 桌面启动器插件（涵盖 UI 与无界面 Preload 插件、AI/翻译/OCR 能力、定时任务、赞赏支付及开发者服务端接入）。当用户要新建或修改 ZTools 插件、配置其 plugin.json 与触发指令、编写 preload.js、调用 window.ztools 或 zbrowser 等宿主 API、使用 ztools CLI 构建发布、排查插件问题，或在 ZTools 插件项目中开发（即使未明说“ZTools”）时使用。仅限 ZTools 生态，不适用于普通 Electron 应用、其他启动器插件或 .NET 的 zTools 库。
license: MIT
metadata:
  author: DBinK
  version: "0.1.0"
  upstream: "ZToolsCenter/ZTools-doc@15db76a"
---

# ZTools 插件开发

> 官方出处：[ZTools AI 插件开发指南](https://docs.z-tools.top/ai-plugin-guide.html)

ZTools（跨平台桌面启动器）插件由四部分组成：**Web 前端页面**（负责 UI 与交互）、**Node.js 16.x CommonJS `preload.js`**（负责本地文件与系统能力）、**`plugin.json`**（声明元信息、入口与触发指令）以及全局 **`window.ztools` API**（调用宿主能力）。本文件只保留每次任务都需要的决策、流程与硬约束，具体字段和 API 签名按下方表格按需读取。

## 按需参考索引

| 何时读取 | 文件 | 覆盖内容 |
| --- | --- | --- |
| 编写或修改 `plugin.json`、配置 `features`/`cmds`、声明 `tools`（MCP，Model Context Protocol）或 `providers` | [references/plugin-json.md](references/plugin-json.md) | 基础字段、顶层 `platform`、`tools`/`providers` 声明、`development`、5 类 `cmds` 详解 |
| 编写 `preload.js`、引入 Node.js 第三方依赖、处理插件生命周期与入口参数 | [references/preload-lifecycle.md](references/preload-lifecycle.md) | CommonJS 规范、最小暴露原则、独立依赖目录、`onPluginEnter`/`onPluginOut`/`onPluginDetach` 与 `LaunchParam` |
| 开发带界面的 UI 插件、适配透明材质与深浅色主题 | [references/ui-theme.md](references/ui-theme.md) | 透明背景原则、CSS 变量与 `prefers-color-scheme: dark` 模板 |
| 调用基础/环境/用户/主题/窗口控制、事件、搜索框、数据库、动态 Feature、窗口、显示器、跳转/HTTP、MCP 工具注册 API | [references/api-core.md](references/api-core.md) | `getAppName`/`getThemeInfo`/`showToast`/`findInPage`/`setSubInput`/`db`/`dbStorage`/`createBrowserWindow`/`registerTool` 等 |
| 调用模拟键鼠输入、剪贴板、文件对话框/截图/取色/外部粘贴、Shell/当前目录与浏览器 URL、浏览器自动化、FFmpeg API | [references/api-interaction.md](references/api-interaction.md) | `sendInputEvent`/`clipboard`/`showOpenDialog`/`screenCapture`/`shell*`/`zbrowser`/`runFFmpeg` 等 |
| 调用 AI 模型接口或开发、消费翻译与 OCR Provider（可插拔服务提供方） | [references/ai-provider.md](references/ai-provider.md) | `ztools.ai`、`ztools.aiChat`、`ztools.allAiModels`、类型定义、`registerProvider`/`translate`/`ocr` |
| 接入定时任务（`ztools.scheduledTasks`） | [references/scheduled-tasks.md](references/scheduled-tasks.md) | `on`/`create`/`list`/`remove`、5 种触发规则、超时与补执行机制 |
| 接入插件赞赏微信支付或开发者服务端 API 与回调验签 | [references/payment-and-server-api.md](references/payment-and-server-api.md) | `ztools.requestPayment`/`getPaymentRecords`、服务端 API 与 HMAC-SHA256 回调 |
| 需要参考常见场景模板、最小示例，或交付前做检查清单核对、排错与写交付说明 | [references/examples-and-release.md](references/examples-and-release.md) | 5 类任务模板、完整最小示例、20 项发布前检查清单、常见错误表、交付输出模板 |

## 技术选型决策表

### 插件形态（自上而下，命中即停）

| 需求特征 | 推荐形态 | 入口与模式 |
| --- | --- | --- |
| 仅后台处理、复制、通知或无界面命令 | `Preload Only (TypeScript)` | 无界面入口，可用 `window.exports` + `mode: "none"`（key 对应 `features[].code`） |
| 需要表单、列表、设置页或复杂状态 | `Vue + TypeScript + Vite` 或 `React + TypeScript + Vite` | 使用 `main` 入口 + `ztools.onPluginEnter` |
| 仅简单单页展示 | 原生 HTML/CSS/JS | 使用 `main` 入口 + `ztools.onPluginEnter` |

### 功能与 API 路由

| 需求 | 推荐方案 |
| --- | --- |
| 处理用户粘贴的图片 | `img` 指令 |
| 处理用户粘贴的文件或文件夹 | `files` 指令 |
| 匹配固定输入格式（如色值、编号） | `regex` 指令 |
| 处理任意搜索框输入（如翻译、搜索） | `over` 指令（务必设置 `minLength`/`maxLength`） |
| 在主搜索结果中直接展示候选项 | `ztools.onMainPush` |
| 读写本地文件、调用系统命令或本地程序 | 在 `preload.js` 使用 Node.js API 封装最小接口 |
| 保存简单键值数据 | `ztools.dbStorage` |
| 保存结构化文档或附件数据 | `ztools.db` / `ztools.db.promises` |
| 调用 AI 模型 | `ztools.ai`（托管工具循环）、`ztools.aiChat`（单轮流式）、`ztools.allAiModels` |
| 提供或调用翻译 / OCR 能力 | `plugin.json.providers`、`ztools.registerProvider`、`ztools.translate`、`ztools.ocr` |
| 定时调度任务 | `ztools.scheduledTasks` |
| 闭源插件赞赏微信支付 | `ztools.requestPayment` + `ztools.getPaymentRecords` |

## 标准开发流程

按 **`plugin.json` → `preload.js` → 前端页面** 顺序实现：

1. **创建项目**：
   ```bash
   npm install -g @ztools-center/plugin-cli
   ztools create my-plugin
   cd my-plugin
   npm install
   ```
2. **开发运行**：执行 `npm run dev`，在 `plugin.json` 用 `development.main`（例如 `http://localhost:5173`）覆盖生产 `main`（例如 `index.html`）。
3. **构建打包**：执行 `npm run build`。最终交给 ZTools 的目录是构建产物（通常为 `dist/`），而不是包含源码、缓存和开发依赖的项目根目录。
4. **发布插件**：确认项目根目录有 `plugin.json`、已 `git init` 且至少有一次 commit 后执行 `ztools publish`（完成 GitHub OAuth、Fork 插件中心仓库、创建 `plugin/{插件名称}` 分支、重放 commit 并提 PR）。

## 目录结构要点

- **最小产物必需文件**：`plugin.json`、`logo` 指向的 png 或 jpg 文件、`main` 或 `preload` 中的至少一个实际入口。
- **典型 `dist/` 产物**：`plugin.json`、`preload.js`、`index.html`、`index.js`、`index.css`、`logo.png`。
- **Vite / 框架源码项目**：确保构建会把 `public/` 下的 `plugin.json`、`logo.png`、`preload.js` 原样复制到 `dist/`。若项目根目录是 `"type": "module"`，同时在 `public/package.json` 写入 `{ "type": "commonjs" }`，保证构建后的 `dist/preload.js` 仍可调用 `require()`。

## 核心硬约束与易踩坑

- **UI 插件入口**：有 `main` 页面的 UI 插件不要使用 `window.exports` + `mode: "none"`；改用 `ztools.onPluginEnter` 接收入口参数，避免绕开页面入口导致窗口高度、生命周期和 `payload` 异常。
- **平台字段位置**：平台限制必须写在 `plugin.json` 顶层 `platform`，不要写到 `features[]` 内。
- **`preload.js` 规范**：只使用 CommonJS `require`，禁止 ESM `import`；禁止压缩、混淆或打包成不可读代码；第三方 Node.js 依赖置于 `preload.js` 同级独立目录并保持源码可读（Vite/ESM 项目的 `public/package.json` 配置见上节）。
- **安全与数据保护**：`preload.js` 只暴露经参数、路径、大小和扩展名校验的最小接口，不要将完整 `fs`、`child_process` 挂到 `window`；文件处理默认生成新文件或让用户选择输出目录，避免直接覆盖原文件。
- **主题与透明材质**：ZTools 主窗口可能为透明或半透明材质，不要写死大面积纯白、浅灰或深色背景（编写 UI 前先读 `references/ui-theme.md`）。
- **跨平台与异步**：默认兼容 Windows、macOS、Linux（快捷键 macOS 用 `command`，其他系统用 `control`）；调用前确认返回值是同步还是 Promise，Promise API 必须 `await`；只使用文档公开的 `window.ztools` API，不要推测或调用宿主内部接口。
- **校验与交付**：完成编码后先执行构建，对照 [references/examples-and-release.md](references/examples-and-release.md) 逐项核对发布前检查清单，并按「已实现 / 运行 / 验证」格式输出说明；若无法构建或验证，明确说明阻塞原因与所需信息。
