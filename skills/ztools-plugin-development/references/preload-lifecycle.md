# preload.js 开发规范与生命周期

> 官方出处：[preload.js 开发规范](https://docs.z-tools.top/ai-plugin-guide.html#preload-js-%E5%BC%80%E5%8F%91%E8%A7%84%E8%8C%83) · [生命周期和入口参数](https://docs.z-tools.top/ai-plugin-guide.html#%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E5%92%8C%E5%85%A5%E5%8F%A3%E5%8F%82%E6%95%B0)（独立页：[preload.js](https://docs.z-tools.top/preload-js.html)）

## preload.js 开发规范

`preload.js` 负责访问本地能力（Node.js 16.x 原生模块、Electron 渲染进程 API、可读的第三方 CommonJS 模块），必须遵循 CommonJS 规范：

```javascript
const fs = require("node:fs");
const path = require("node:path");
const { clipboard, nativeImage } = require("electron");

window.services = {
  readFile(filename) {
    return fs.readFileSync(filename, { encoding: "utf-8" });
  },
  getFolder(filepath) {
    return path.dirname(filepath);
  },
  copyImage(imageFilePath) {
    clipboard.writeImage(nativeImage.createFromPath(imageFilePath));
    return true;
  }
};
```

前端可直接调用：

```javascript
const text = window.services.readFile("/path/to/file.txt");
```

编写约束：

- 使用 `require`，禁止使用 ESM `import`。
- 只暴露业务需要的最小接口，不要把 `fs`、`child_process` 等完整模块直接挂到 `window`。
- 对路径、参数、文件大小和扩展名做校验。
- 对可能失败的本地操作返回明确错误信息。
- 不要在 `preload.js` 中写 UI 逻辑。
- 不要压缩、混淆或打包 preload 代码。

## Node.js 第三方依赖

若 `preload.js` 需要第三方 npm 模块，在 `preload.js` 同级目录准备独立的 CommonJS `package.json`：

```json
{
  "type": "commonjs",
  "dependencies": {
    "colord": "^2.9.3"
  }
}
```

在同级目录执行 `npm install` 后使用：

```javascript
const { colord, getFormat } = require("colord");
```

提交插件时，第三方模块源码也必须保持清晰可读。

## 生命周期和入口参数

有 `main` 页面入口的 UI 插件应使用 `ztools.onPluginEnter` 接收启动参数：

```javascript
ztools.onPluginEnter(({ payload, type, code }) => {
  if (code === "translate" && payload) {
    runTranslate(payload);
  }
});
```

不要在有 `main` 页面的 UI 插件中使用 `window.exports` + `mode: "none"`：

```javascript
// UI 插件不要这样写
window.exports = {
  "some-code": {
    mode: "none",
    args: {
      enter() {}
    }
  }
};
```

`window.exports` + `mode: "none"` 仅适合无界面插件或纯 preload 命令插件：以 `features[].code` 作为对象 key，通过 `mode: "none"` 与 `args.enter(action)` 接收入口触发逻辑。在有 Vue/React/HTML 页面的 UI 插件中使用该模式会绕开正常页面入口，可能导致窗口高度、生命周期和 `payload` 传递异常。

### `LaunchParam` 字段

| 字段 | 说明 |
| --- | --- |
| `payload` | 传递数据，例如搜索框文本、粘贴图片或文件信息 |
| `type` | 命令类型，常见值为 `text`、`regex`、`over`，也可对应 `img`、`files` 等触发类型 |
| `code` | 触发的 Feature Code |

### 其他生命周期钩子

```javascript
ztools.onPluginOut((isKill) => {
  // 插件退出，isKill 表示是否强制结束
});

ztools.onPluginDetach(() => {
  // 插件被分离为独立窗口
});
```
