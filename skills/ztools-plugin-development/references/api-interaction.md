# 交互、剪贴板、文件、Shell、浏览器与 FFmpeg API 参考

> 官方出处：[公开 API 参考（剪贴板 / 文件 / Shell / 浏览器自动化 / FFmpeg）](https://docs.z-tools.top/ai-plugin-guide.html#%E5%89%AA%E8%B4%B4%E6%9D%BF-api)（独立页：[插件 API](https://docs.z-tools.top/plugin-api.html)）

## 模拟输入 API

### `ztools.sendInputEvent(event)`
发送模拟输入事件。
- **event**: `MouseInputEvent | MouseWheelInputEvent | KeyboardInputEvent`

`KeyboardInputEvent` 字段：
- `type`: `'keyDown' | 'keyUp' | 'char'`
- `keyCode`: `string`
- `modifiers`: `string[]`（例如 `['shift', 'control']`）

`MouseInputEvent` 字段：
- `type`: `'mouseDown' | 'mouseUp' | 'mouseEnter' | 'mouseLeave' | 'contextMenu' | 'mouseMove'`
- `x`: `number`、`y`: `number`
- `button`: `'left' | 'middle' | 'right'`
- `clickCount`: `number`

`MouseWheelInputEvent` 字段：
- `type`: `'mouseWheel'`
- `deltaX`: `number`、`deltaY`: `number`
- `wheelTicksX`: `number`、`wheelTicksY`: `number`
- `accelerationRatioX`: `number`、`accelerationRatioY`: `number`
- `hasPreciseScrollingDeltas`: `boolean`
- `canScroll`: `boolean`

### `ztools.simulateKeyboardTap(key, ...modifiers)`
模拟键盘按键。
- **key**: `string` - 要按下的键。
- **modifiers**: `string[]` - （可选）修饰键数组；macOS 用 `'command'`，其他系统用 `'control'`。
- **返回**: `boolean`

### `ztools.simulateMouseMove(x, y)`
模拟鼠标移动到屏幕坐标 `(x, y)`。
- **返回**: `boolean`

### `ztools.simulateMouseClick(x, y)` / `ztools.simulateMouseDoubleClick(x, y)` / `ztools.simulateMouseRightClick(x, y)`
分别模拟鼠标左键单击、左键双击和右键单击。
- **x**: `number`、`y`: `number` - 屏幕坐标。
- **返回**: `boolean`

## 剪贴板 API

### `ztools.clipboard.getHistory(page, pageSize, filter)`
获取剪贴板历史记录。
- **page**: `number` - 页码，从 1 开始。
- **pageSize**: `number` - 每页数量。
- **filter**: `string` - （可选）过滤条件。
- **返回**: `Promise<object>`

### `ztools.clipboard.search(keyword)`
搜索剪贴板历史。
- **keyword**: `string`
- **返回**: `Promise<object[]>`

### `ztools.clipboard.delete(id)`
删除剪贴板记录。
- **id**: `string`
- **返回**: `Promise<{ success: boolean }>`

### `ztools.clipboard.clear(type)`
清空剪贴板历史。
- **type**: `string` - （可选）类型过滤。
- **返回**: `Promise<{ success: boolean, count: number }>`

### `ztools.clipboard.getStatus()`
获取剪贴板状态。
- **返回**: `Promise<object>`

### `ztools.clipboard.write(id, shouldPaste)`
将指定记录写入剪贴板。
- **id**: `string`
- **shouldPaste**: `boolean` - （可选）是否同时模拟粘贴，默认 `true`。
- **返回**: `Promise<{ success: boolean }>`

### `ztools.clipboard.writeContent(data, shouldPaste)`
写入内容到剪贴板。
- **data**: `object`
  - `type`: `'text' | 'image' | 'file'`
  - `content`: `string | string[]` - 文本、图片内容，或单个/多个文件路径；`text` 和 `image` 要求为字符串。
- **shouldPaste**: `boolean` - （可选）是否同时模拟粘贴，默认 `true`。
- **返回**: `Promise<{ success: boolean }>`

### `ztools.clipboard.updateConfig(config)`
更新剪贴板配置。
- **config**: `object`
- **返回**: `Promise<{ success: boolean }>`

### `ztools.clipboard.onChange(callback)`
监听剪贴板变化事件。
- **callback**: `(item: object) => void`

### `ztools.copyText(text)`
复制文本到剪贴板。
- **text**: `string`
- **返回**: `boolean`

### `ztools.copyImage(image)`
复制图片到剪贴板。
- **image**: `string | Buffer | Uint8Array` - base64 Data URL、文件路径或图片二进制数据。
- **返回**: `boolean`

### `ztools.copyFile(filePath)`
复制文件到剪贴板。
- **filePath**: `string | string[]` - 单个文件路径或路径数组。
- **返回**: `boolean`

### `ztools.getCopyedFiles()`
获取当前系统剪贴板中的文件或文件夹列表（方法名中的 `Copyed` 为兼容现有 API 的拼写）。
- **返回**: `object[]` - 每项含 `path`、`name`、`isFile`、`isDirectory`。

## 文件操作、截图取色与外部粘贴 API

### `ztools.getPath(name)`
获取系统路径（如 `'home'`、`'desktop'`、`'documents'` 等）。
- **name**: `string`
- **返回**: `string`

### `ztools.showSaveDialog(options)`
弹出文件保存对话框（参数与 Electron `showSaveDialogSync` 一致）。
- **options**: `SaveDialogOptions`
- **返回**: `string | undefined` - 取消时返回 `undefined`。

### `ztools.showOpenDialog(options)`
弹出文件打开对话框（参数与 Electron `showOpenDialogSync` 一致）。
- **options**: `OpenDialogOptions`
- **返回**: `string[] | undefined` - 取消时返回 `undefined`。

### `ztools.screenCapture(callback)`
进入屏幕截图模式，截图完成后触发回调。
- **callback**: `(image: string, bounds: object) => void` - `image` 为 base64 Data URL；`bounds` 含 `x`、`y`、`width`、`height`。
- **返回**: `Promise<void>`

### `ztools.screenColorPick(callback)`
进入屏幕取色模式，取色成功后触发回调。
- **callback**: `(color: { hex: string, rgb: string }) => void`
- **返回**: `Promise<void>`

### `ztools.startDrag(filePath)`
开始将文件拖动到外部应用。
- **filePath**: `string | string[]`

### `ztools.hideMainWindowPasteText(text)` / `ztools.hideMainWindowPasteImage(image)`
隐藏主窗口并将文本或图片粘贴到之前获得焦点的外部应用。
- **text**: `string`
- **image**: `string | Uint8Array` - Data URL、路径或二进制数据。
- **返回**: `boolean`

### `ztools.hideMainWindowPasteFile(filePath)`
隐藏主窗口并将文件粘贴到之前获得焦点的外部应用。
- **filePath**: `string | string[]`
- **返回**: `boolean`

### `ztools.hideMainWindowTypeString(text)`
隐藏主窗口并向之前获得焦点的外部应用模拟键入字符串。
- **text**: `string`
- **返回**: `boolean`

## Shell API

### `ztools.shellOpenExternal(url)`
使用系统默认程序打开 URL。
- **url**: `string`
- **返回**: `{ success: boolean, error?: string }`

### `ztools.shellOpenPath(fullPath)`
使用系统默认方式打开文件或文件夹。
- **fullPath**: `string`
- **返回**: `{ success: boolean, error?: string }`

### `ztools.shellShowItemInFolder(fullPath)`
在文件管理器中显示文件。
- **fullPath**: `string`
- **返回**: `undefined` - 请求已发送，结果由系统文件管理器处理。

### `ztools.shellBeep()`
播放系统提示音。
- **返回**: `{ success: boolean, error?: string }`

### `ztools.shellTrashItem(fullPath)`
将文件或文件夹移动到系统回收站。
- **fullPath**: `string`
- **返回**: `Promise<{ success: boolean }>` - 失败时可能抛出 Error。

### `ztools.readCurrentFolderPath()`
读取当前活动文件管理器窗口的文件夹路径（macOS 支持 Finder，Windows 支持 Explorer）。
- **返回**: `Promise<string>`

### `ztools.readCurrentBrowserUrl()`
读取当前活动浏览器窗口的 URL（需为受支持的浏览器）。
- **返回**: `Promise<string>`

### `ztools.getFileIcon(filePath)`
获取文件系统图标。
- **filePath**: `string`
- **返回**: `string | null` - base64 Data URL；失败返回 `null`。

## 浏览器自动化 API

ZTools 兼容部分 uTools 插件 API；`ztools.zbrowser`（推荐）与 `ztools.ubrowser`（uTools 兼容别名）都返回新的链式 Builder 实例。调用 `run()` 时才创建或复用窗口并执行操作队列：

```javascript
const result = await ztools.zbrowser
  .goto("https://example.com")
  .wait("h1")
  .click("a")
  .evaluate(() => document.title)
  .run({ width: 900, height: 600 });
```

### Builder 方法

| 方法 | 说明 |
| --- | --- |
| `goto(url, headers?, timeout?)` | 打开 URL |
| `hide()` / `show()` | 隐藏或显示浏览器窗口 |
| `useragent(userAgent)` | 设置 User-Agent |
| `viewport(width, height)` | 设置视口大小 |
| `css(css)` | 注入 CSS |
| `press(key, ...modifiers)` | 模拟键盘按键 |
| `paste(text?)` | 执行粘贴，可选传入文本或图片 Base64 |
| `screenshot(arg?, savePath?)` | 截图，可按选择器或区域截图 |
| `pdf(options?, savePath?)` | 导出 PDF |
| `device(device)` | 模拟设备尺寸和 User-Agent |
| `cookies(nameOrFilter?)` | 获取 Cookie |
| `setCookies(name, value)` / `setCookies(cookies)` | 设置 Cookie |
| `removeCookies(name)` | 删除 Cookie |
| `clearCookies(url?)` | 清空 Cookie |
| `devTools(mode?)` | 打开开发者工具 |
| `evaluate(fn, ...args)` | 在目标页面执行 JS（支持异步函数） |
| `wait(msOrSelectorOrFn, options?, ...args)` | 等待时间、元素或判断函数 |
| `when(selectorOrFn, ...args)` / `end()` | 条件执行操作队列 |
| `mouse(eventName, selector)` | 对元素分发鼠标事件 |
| `click(target, mouseButton?)` | 点击元素或坐标 |
| `mousedown(target, mouseButton?)` / `mouseup(target, mouseButton?)` | 鼠标按下或抬起 |
| `dblclick(target, mouseButton?)` | 双击元素或坐标 |
| `hover(target)` | 悬停元素或移动到坐标 |
| `drop(target, payload)` | 拖放文件到元素或坐标 |
| `markdown(selector?)` | 将页面或元素转换为 Markdown |
| `input(text)` / `input(selector, text)` | 输入文本 |
| `file(selector, fileData)` | 设置文件 input（支持路径、Base64、`Uint8Array` 或路径数组） |
| `download(urlOrFunction, savePath?, ...args)` | 下载 URL 或函数返回的 URL |
| `value(selector, value)` | 设置表单元素的值 |
| `check(selector, checked?)` | 设置复选框状态 |
| `focus(selector)` | 聚焦元素 |
| `scroll(...)` | 滚动页面或滚动到元素 |
| `run(ubrowserIdOrOptions?, options?)` | 执行队列并返回 Promise |

`run()` 调用形式（窗口保持显示时可用 `getIdleUBrowsers()` 返回的 ID 复用）：

```javascript
await ztools.zbrowser.goto("https://example.com").run();
await ztools.zbrowser.goto("https://example.com").run({ show: true });
await ztools.zbrowser.goto("https://example.com").run(3, { show: true });
```

### `ztools.getIdleUBrowsers()`
获取当前插件的空闲浏览器窗口。
- **返回**: `object[]` - 每项含 `id`、`title`、`url`。

### `ztools.setUBrowserProxy(config)`
设置当前插件浏览器 Session 代理（返回 Promise，与 uTools 的同步 API 不同）。
- **config**: `object` - Electron Session 代理配置，如 `pacScript`、`proxyRules`、`proxyBypassRules`。
- **返回**: `Promise<boolean>`

### `ztools.clearUBrowserCache()`
清除当前插件浏览器 Session 缓存。
- **返回**: `Promise<boolean>`

### `ztools.ubrowserLogin()`
兼容 uTools 的登录接口。ZTools 当前不支持，固定返回 `Promise<null>`。

## FFmpeg API

### `ztools.runFFmpeg(args, options)`
在插件进程中执行 FFmpeg 命令，FFmpeg 路径由 ZTools 管理。
- **args**: `string[]` - FFmpeg 命令行参数。
- **options**: `Function | object` - （可选）直接传函数视为 `onProgress`；传对象可含 `onProgress` 与 `onLog`。
- **返回**: `Promise<void> & { kill: () => void, quit: () => void }`

说明：
- `onProgress` 接收解析后的进度对象（含 FFmpeg 输出键值，可能含 `percent`）；`onLog` 接收 stderr 文本。
- 覆盖已有文件时，ZTools 会自动回答 `N`，拒绝覆盖。
- `task.kill()` 强制终止，`task.quit()` 优雅退出。

```javascript
const task = ztools.runFFmpeg(
  ["-i", inputPath, "-y", outputPath],
  {
    onProgress: (progress) => console.log(progress.percent),
    onLog: (line) => console.log(line)
  }
);

await task;
```
