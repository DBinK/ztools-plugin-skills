# ZTools Plugin Skills

ZTools 是一款跨平台桌面启动器。本仓库提供符合 [Agent Skills](https://agentskills.io) 规范的渐进式披露 **ZTools 插件开发技能**，整理自官方文档仓库 [ZToolsCenter/ZTools-doc](https://github.com/ZToolsCenter/ZTools-doc)，将 2000+ 行的单页指南与后续新增的 3 篇独立文档重组为「精简主指令 + 按需参考文档」，避免每次激活时一次性塞入全部 API 文档。

## 改前 vs 改后

| 维度 | 官方单页指南 | 本技能（渐进式披露） |
| --- | --- | --- |
| 首次激活上下文 | 一次性加载约 68 KB（2000+ 行） | 仅加载精简 `SKILL.md`（100 行以内） |
| 细节获取 | 全量通读 | 按决策与任务类型读取对应 `references/*.md` |
| 覆盖范围 | 截至 2026-09-10 的 AI 插件开发指南 | 额外整合 2026-09～2026-12 新增的定时任务、赞赏支付与开发者服务端 API |
| 文档规范 | 单页平铺，含平台字段冲突与 VitePress 专属语法 | 标准 Markdown，统一顶层 `platform` 规范与单一主述结构 |

## 安装与使用

使用 `skills` CLI 安装：

```bash
npx -y skills add DBinK/ztools-plugin-skills -g
```

或将 `skills/ztools-plugin-development` 复制/软链到对应 Agent 的 skills 目录。安装后直接向 Agent 提问即可触发，例如：「帮我开发一个支持粘贴图片压缩的 ZTools 插件」。

## 技能结构

| 路径 | 职责 |
| --- | --- |
| `skills/ztools-plugin-development/SKILL.md` | 入口指令：架构定位、按需加载索引、选型决策表、四步开发流程、硬约束与易踩坑 |
| `skills/ztools-plugin-development/references/plugin-json.md` | `plugin.json` 基础字段、顶层 `platform`、`tools`/`providers`、`development`、5 类 `cmds` |
| `skills/ztools-plugin-development/references/preload-lifecycle.md` | `preload.js` CommonJS 规范、Node.js 依赖、生命周期与 `LaunchParam` |
| `skills/ztools-plugin-development/references/ui-theme.md` | 透明材质与 `prefers-color-scheme: dark` CSS 变量模板 |
| `skills/ztools-plugin-development/references/api-core.md` | 基础、事件、搜索框、`db`/`dbStorage`、动态 Feature、窗口、显示器、跳转/HTTP、MCP `registerTool` |
| `skills/ztools-plugin-development/references/api-interaction.md` | 模拟输入、剪贴板、文件/截图/取色/外部粘贴、Shell、`zbrowser`/`ubrowser`、FFmpeg |
| `skills/ztools-plugin-development/references/ai-provider.md` | `ztools.ai`、`ztools.aiChat`、`ztools.allAiModels`、类型定义与翻译/OCR Provider |
| `skills/ztools-plugin-development/references/scheduled-tasks.md` | 定时任务（`ztools.scheduledTasks`） |
| `skills/ztools-plugin-development/references/payment-and-server-api.md` | 插件赞赏微信支付、开发者服务端 API 与支付回调验签 |
| `skills/ztools-plugin-development/references/examples-and-release.md` | 5 类任务模板、完整最小示例、20 项发布前检查清单、常见错误表、交付输出模板 |

## 上游来源与基线

事实源为 [ZToolsCenter/ZTools-doc](https://github.com/ZToolsCenter/ZTools-doc)（已整理为标准 Markdown，并统一平台限制仅写在顶层 `platform`）：

- `docs/ai-plugin-guide.md`（基线 `04b2931`，2026-09-10）
- `docs/developer-server-api.md`（基线 `8d3068e`，2026-09-12）
- `docs/plugin-scheduled-tasks.md`（基线 `b019cd4`，2026-12-04）
- `docs/plugin-payment.md`（基线 `15db76a`，2026-12-11）

## 本地校验

```bash
# 本机已安装 skills-ref
skills-ref validate ./skills/ztools-plugin-development

# 免安装方式
uvx --from skills-ref agentskills validate ./skills/ztools-plugin-development
```
