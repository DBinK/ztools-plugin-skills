# ZTools Plugin Skills

面向 AI 编程助手的渐进式披露 **ZTools 插件开发 Agent Skill**。将官方 2140 行的单页指南与后续新增的 3 篇独立文档拆解重组为「精简主指令 + 按需参考文档」，避免每次激活时一次性塞入全部 API 文档。

## 改前 vs 改后

| 维度 | 官方单页指南 | 本技能（渐进式披露） |
| --- | --- | --- |
| 首次激活上下文 | 一次性加载 ~68 KB（2140 行） | 仅加载精简 `SKILL.md`（约百余行） |
| 细节获取 | 全量通读 | 按决策与任务类型读取对应 `references/*.md` |
| 覆盖范围 | 截至 `04b2931`（2026-09-10） | 补充定时任务、赞赏支付、开发者服务端 API（截至 `15db76a`） |
| 上游噪音 | 含 `sed` 残留报错行、`platform` 字段冲突及 VitePress 语法 | 已清理，统一为标准 Markdown |

## 安装

使用 `skills` CLI 安装：

```bash
npx skills add DBinK/ztools-plugin-skills
```

或将 `skills/ztools-plugin-development` 复制/软链到对应 Agent 的 skills 目录。

## 技能结构

| 路径 | 职责 |
| --- | --- |
| `skills/ztools-plugin-development/SKILL.md` | 入口指令：架构定位、按需加载索引、选型决策表、四步开发流程、硬约束与 Gotchas |
| `skills/ztools-plugin-development/references/plugin-json.md` | `plugin.json` 基础字段、顶层 `platform`、`tools`/`providers`、`development`、5 类 `cmds` |
| `skills/ztools-plugin-development/references/preload-lifecycle.md` | `preload.js` CommonJS 规范、Node.js 依赖、生命周期与 `LaunchParam` |
| `skills/ztools-plugin-development/references/ui-theme.md` | 透明材质与 `prefers-color-scheme: dark` CSS 变量模板 |
| `skills/ztools-plugin-development/references/api-core.md` | 基础、事件、搜索框、`db`/`dbStorage`、动态 Feature、窗口、显示器、跳转/HTTP、MCP `registerTool` |
| `skills/ztools-plugin-development/references/api-interaction.md` | 模拟输入、剪贴板、文件/截图/取色/外部粘贴、Shell、`zbrowser`/`ubrowser`、FFmpeg |
| `skills/ztools-plugin-development/references/ai-provider.md` | `ztools.ai`、`ztools.aiChat`、`ztools.allAiModels`、类型定义与翻译/OCR Provider |
| `skills/ztools-plugin-development/references/scheduled-tasks-and-payment.md` | 定时任务、插件赞赏微信支付、开发者服务端 API 与支付回调验签 |
| `skills/ztools-plugin-development/references/examples-and-release.md` | 5 类任务模板、完整最小示例、20 项发布前检查清单、常见错误表、交付输出模板 |

## 上游来源与基线

事实源为 [ZToolsCenter/ZTools-doc](https://github.com/ZToolsCenter/ZTools-doc)：

- `docs/ai-plugin-guide.md`（基线 `04b2931`，2026-09-10）
- `docs/developer-server-api.md`（基线 `8d3068e`，2026-09-12）
- `docs/plugin-scheduled-tasks.md`（基线 `b019cd4`，2026-12-04）
- `docs/plugin-payment.md`（基线 `15db76a`，2026-12-11）

相对上游修正的两处问题：
1. 移除 `docs/ai-plugin-guide.md` 原文第 1870 行误提交的 `sed` 报错行。
2. 消除 `platform` 矛盾：仅保留顶层 `plugin.json.platform`，移除矛盾的 `feature.platform` 字段说明，并明确禁止将平台限制写入 `features[]`。

## 本地校验

```bash
skills-ref validate ./skills/ztools-plugin-development
```
