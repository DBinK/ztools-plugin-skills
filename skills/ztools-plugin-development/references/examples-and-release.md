# 任务模板、最小示例、发布清单与常见错误

> 官方出处：[任务模板](https://docs.z-tools.top/ai-plugin-guide.html#%E4%BB%BB%E5%8A%A1%E6%A8%A1%E6%9D%BF) · [完整最小示例](https://docs.z-tools.top/ai-plugin-guide.html#%E5%AE%8C%E6%95%B4%E6%9C%80%E5%B0%8F%E7%A4%BA%E4%BE%8B) · [发布前检查清单](https://docs.z-tools.top/ai-plugin-guide.html#%E5%8F%91%E5%B8%83%E5%89%8D%E6%A3%80%E6%9F%A5%E6%B8%85%E5%8D%95) · [常见错误](https://docs.z-tools.top/ai-plugin-guide.html#%E5%B8%B8%E8%A7%81%E9%94%99%E8%AF%AF) · [给 AI 的输出格式建议](https://docs.z-tools.top/ai-plugin-guide.html#%E7%BB%99-ai-%E7%9A%84%E8%BE%93%E5%87%BA%E6%A0%BC%E5%BC%8F%E5%BB%BA%E8%AE%AE)

## 任务模板

### 文本处理插件

适用场景：翻译、格式化、正则提取、编码解码、AI 总结。

```json
{
  "features": [
    {
      "code": "text-process",
      "explain": "处理文本",
      "cmds": [
        {
          "type": "over",
          "label": "处理文本",
          "minLength": 1,
          "maxLength": 5000
        }
      ]
    }
  ]
}
```

实现要点：
- 在 `onPluginEnter` 中读取 `payload`。
- 使用 `setSubInput` 支持二次输入。
- 结果支持复制到剪贴板。
- 长文本处理显示加载状态和错误状态。

### 文件处理插件

适用场景：批量重命名、转换格式、压缩、提取元数据。

```json
{
  "features": [
    {
      "code": "file-process",
      "explain": "处理文件",
      "cmds": [
        {
          "type": "files",
          "label": "处理文件",
          "fileType": "file",
          "extensions": ["txt", "md"],
          "minLength": 1,
          "maxLength": 100
        }
      ]
    }
  ]
}
```

实现要点：
- 文件读写放在 `preload.js`，前端只传路径和用户选项。
- 修改文件前建议让用户选择输出目录或生成新文件。
- 对批量任务显示进度和失败列表。

### 图片处理插件

适用场景：压缩、格式转换、OCR、上传。

```json
{
  "features": [
    {
      "code": "image-process",
      "explain": "处理图片",
      "cmds": [
        {
          "type": "img",
          "label": "处理图片"
        }
      ]
    }
  ]
}
```

实现要点：
- 图片数据通常从 `payload` 或剪贴板能力进入。
- 图片本地处理可在 `preload.js` 中调用 Node.js 模块。
- 输出支持保存文件、复制图片、打开所在文件夹。

### 主搜索增强插件

适用场景：字典、书签、命令面板、快速搜索。

实现要点：
- 使用 `ztools.onMainPush` 返回候选结果。
- 候选结果轻量快速，避免阻塞主搜索。
- 选择结果后如需打开完整 UI，`selectCallback` 返回 `true`。
- 搜索索引或缓存用 `dbStorage` 或 `db` 保存。

### AI 插件

适用场景：问答、总结、翻译、改写、代码解释。

实现要点：
- 使用 `ztools.ai`（宿主托管工具调用循环），流式输出时提供停止按钮并调用 `abort()`；需要自定义工具调用循环或细粒度流式事件时使用 `ztools.aiChat`。
- 使用 `allAiModels()` 展示可选模型时处理获取失败。
- 长内容输入限制长度或分段处理。
- 提供复制结果、重新生成、清空历史等基础操作。

## 完整最小示例

### `plugin.json`

```json
{
  "name": "quick-text-tools",
  "title": "快速文本工具",
  "description": "对输入文本进行大小写转换并复制结果",
  "version": "1.0.0",
  "main": "index.html",
  "logo": "logo.png",
  "preload": "preload.js",
  "development": {
    "main": "http://localhost:5173"
  },
  "features": [
    {
      "code": "text-tools",
      "explain": "快速文本处理",
      "cmds": [
        "文本工具",
        {
          "type": "over",
          "label": "转换文本",
          "minLength": 1,
          "maxLength": 2000
        }
      ]
    }
  ]
}
```

### `preload.js`

```javascript
window.textTools = {
  upper(text) {
    if (typeof text !== "string") {
      return { ok: false, error: "text must be a string" };
    }
    return { ok: true, value: text.toUpperCase() };
  },
  lower(text) {
    if (typeof text !== "string") {
      return { ok: false, error: "text must be a string" };
    }
    return { ok: true, value: text.toLowerCase() };
  }
};
```

### 前端逻辑

```javascript
let currentText = "";

function render(text) {
  document.querySelector("#input").value = text;
  document.querySelector("#output").textContent = text;
}

function convert(mode) {
  const service = window.textTools[mode];
  const result = service(currentText);
  if (!result.ok) {
    ztools.showNotification(result.error);
    return;
  }
  render(result.value);
  ztools.copyText(result.value);
}

ztools.onPluginEnter(({ payload }) => {
  currentText = typeof payload === "string" ? payload : "";
  render(currentText);
});

ztools.setSubInput(({ text }) => {
  currentText = text;
  render(text);
}, "输入要处理的文本");
```

## 发布前检查清单

- [ ] `plugin.json` 是合法 JSON，没有注释或尾逗号。
- [ ] `name` 唯一且使用稳定英文标识。
- [ ] `title`、`description` 能准确说明插件用途。
- [ ] 平台限制写在顶层 `platform`，没有误写到 `features[]` 内。
- [ ] `main` 指向存在的 HTML 文件或可访问的在线地址。
- [ ] `logo` 指向 `png` 或 `jpg` 文件。
- [ ] `preload` 指向存在的 JS 文件。
- [ ] `features[].code` 不重复。
- [ ] `cmds` 与需求匹配，没有过宽的 `over` 或正则误触发。
- [ ] 框架项目已配置构建复制 `plugin.json`、`logo`、`preload.js`。
- [ ] Vite/ESM 项目的 `dist/preload.js` 可使用 CommonJS；必要时已提供 `public/package.json` 声明 `{ "type": "commonjs" }`。
- [ ] `preload.js` 可读，没有压缩、混淆、隐藏危险操作。
- [ ] Node.js 第三方依赖与 `preload.js` 同级，并且可被 `require` 解析。
- [ ] UI 插件没有使用 `window.exports` + `mode: "none"` 绕开页面入口。
- [ ] UI 主背景适配透明材质和暗色模式，没有写死大面积浅色或深色背景。
- [ ] 文件处理、命令执行、网络请求有错误处理。
- [ ] Windows、macOS、Linux 路径和快捷键差异已处理。
- [ ] 插件进入、退出、重复打开时状态不会错乱。
- [ ] 构建命令能成功执行。
- [ ] 最终插件目录中不包含无关源码缓存、`.git`、构建临时文件。

## 常见错误

| 错误 | 修正 |
| --- | --- |
| 把整个源码项目作为插件包 | 只使用构建后的插件应用目录，通常是 `dist/` |
| `plugin.json` 中写了注释 | JSON 不支持注释，必须删除 |
| 平台限制写在 `features[].platform` | 移到 `plugin.json` 顶层 `platform` |
| `preload.js` 使用 `import` | 改为 CommonJS `require` |
| Vite 项目根目录是 ESM，构建后 `preload.js` 不能 `require` | 在 `public/package.json` 写 `{ "type": "commonjs" }` 并随构建复制到 `dist/` |
| UI 插件使用 `window.exports` + `mode: "none"` | 删除 `window.exports`，改用 `ztools.onPluginEnter` 接收入口参数 |
| UI 背景写死为纯白、浅灰或深色 | 使用透明背景、CSS 变量和 `prefers-color-scheme` 适配 ZTools 材质与暗色模式 |
| Node.js 依赖被打包压缩 | 保持依赖源码可读并放在 `preload.js` 同级 |
| `main` 指向开发服务器但生产包中不可用 | 生产 `main` 指向本地 HTML，开发地址放 `development.main` |
| 使用 `over` 但没有长度限制 | 设置合理的 `minLength` 和 `maxLength` |
| 文件处理直接覆盖原文件 | 默认生成新文件或询问保存位置 |
| 异步 API 当同步 API 使用 | 查看返回值，Promise API 必须 `await` |
| 跨平台快捷键固定为 `control` | macOS 使用 `command`，其他系统使用 `control` |

## 交付输出格式建议

交付 ZTools 插件代码时，按以下结构说明（若无法完成构建或验证，明确说明阻塞原因和下一步所需信息）：

```text
已实现：
- 插件配置：plugin.json
- 本地能力：preload.js
- 前端页面：index.html / src/*
- 触发方式：说明 feature 和 cmds

运行：
- npm install
- npm run dev
- npm run build

验证：
- 检查 dist/ 是否包含 plugin.json、index.html、preload.js、logo.png
- 在 ZTools 中用指定关键词触发插件
```
