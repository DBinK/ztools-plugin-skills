# 核心公开 API 参考

> 官方出处：[公开 API 参考](https://docs.z-tools.top/ai-plugin-guide.html#%E5%85%AC%E5%BC%80-api-%E5%8F%82%E8%80%83)（独立页：[插件 API](https://docs.z-tools.top/plugin-api.html)）

只收录普通插件可调用的公开 `window.ztools` 接口；不要推测或调用未列出的宿主内部接口。

## 基础 API

### `ztools.getAppName()`
获取应用名称。
- **返回**: `string` - 固定返回 `'ZTools'`。

### `ztools.getPathForFile(file)`
获取拖放文件的真实路径（基于 Electron `webUtils.getPathForFile`）。
- **file**: `File` - 拖放事件中的 File 对象。
- **返回**: `string` - 文件本地路径。

### `ztools.isMacOs()` / `ztools.isMacOS()`
检测当前是否为 macOS 系统。
- **返回**: `boolean`

### `ztools.isWindows()`
检测当前是否为 Windows 系统。
- **返回**: `boolean`

### `ztools.isLinux()`
检测当前是否为 Linux 系统。
- **返回**: `boolean`

### `ztools.getNativeId()`
获取设备唯一标识符（32 位字符串）。
- **返回**: `string`

### `ztools.getAppVersion()`
获取应用版本号。
- **返回**: `string`

### `ztools.getWindowType()`
获取当前窗口类型。
- **返回**: `string`

### `ztools.isDarkColors()`
检测当前是否为深色主题。
- **返回**: `boolean`

### `ztools.getUser()`
获取当前登录用户的公开资料。未登录时返回 `null`。
- **返回**: `object | null` - 通常包含 `avatar`、`nickname`、`uid`。

### `ztools.getUserTempToken()`
获取当前插件访问 ZTools 服务端的短期鉴权令牌。
- **返回**: `Promise<object>` - `{ token: string, expiredAt: number }`（`expiredAt` 为毫秒级时间戳）。

### `ztools.getThemeInfo()`
获取当前主题信息。
- **返回**: `object` - 包含 `isDark`、`primaryColor`、`customColor`、`windowMaterial` 等字段。

### `ztools.onThemeChange(callback)`
监听主题变化。再次注册会替换之前的回调。
- **callback**: `(themeInfo: object) => void` - 参数结构与 `getThemeInfo()` 返回值一致。

### `ztools.isDev()`
检查当前插件是否处于开发模式。
- **返回**: `boolean`

### `ztools.getWebContentsId()`
获取当前 WebContents ID。
- **返回**: `number`

### `ztools.setExpendHeight(height)`
设置插件视图的高度。
- **height**: `number` - 期望的高度（像素）。

### `ztools.showNotification(body)`
显示系统通知。
- **body**: `string` - 通知内容。

### `ztools.showToast(message, options)`
在 ZTools 界面中显示 Toast 提示。
- **message**: `string` - 提示内容。
- **options**: `object` - （可选）Toast 配置，会与 `message` 合并后传给宿主。
- **返回**: `Promise<object>` - 宿主返回的 Toast 操作结果。

### `ztools.findInPage(text, options)`
在当前插件页面中查找文本。
- **text**: `string` - 要查找的文本。
- **options**: `object` - （可选）可包含 `forward`、`findNext`、`matchCase`、`wordStart`、`medialCapitalAsWordStart`。
- **返回**: `Promise<{ success: boolean, requestId?: number, error?: string }>`

### `ztools.stopFindInPage(action)`
停止页面查找。
- **action**: `'clearSelection' | 'keepSelection' | 'activateSelection'` - （可选）默认 `'clearSelection'`。
- **返回**: `Promise<{ success: boolean, error?: string }>`

### `ztools.onFindInPageResult(callback)` / `ztools.offFindInPageResult(callback)`
监听或取消监听页面查找结果。
- **callback**: `(result: object) => void` - 来自 Electron `found-in-page` 事件，包含 `requestId`、`activeMatchOrdinal`、`matches`、`selectionArea`、`finalUpdate` 等字段。

### `ztools.showMainWindow()`
显示主窗口。
- **返回**: `Promise<boolean>`

### `ztools.hideMainWindow(isRestorePreWindow)`
隐藏主窗口（含正在主窗口运行的插件应用）。
- **isRestorePreWindow**: `boolean` - （可选）是否将焦点归还给之前的活动窗口，默认 `true`。
- **返回**: `Promise<boolean>`

### `ztools.outPlugin(isKill)`
退出插件应用，默认隐藏到后台。
- **isKill**: `boolean` - （可选）为 `true` 时结束运行插件进程。
- **返回**: `Promise<boolean>`

## 事件 API

### `ztools.onPluginEnter(callback)`
监听插件进入事件。`LaunchParam` 结构与入口规范详见本技能的 `references/preload-lifecycle.md`。

### `ztools.onPluginOut(callback)`
监听插件退出事件（参数 `isKill: boolean` 表示是否强制结束进程）。用法详见本技能的 `references/preload-lifecycle.md`。

### `ztools.onPluginDetach(callback)`
监听插件被分离为独立窗口的事件。用法详见本技能的 `references/preload-lifecycle.md`。

### `ztools.onMainPush(callback, selectCallback)`
注册主搜索推送功能，无需进入插件即可在主搜索框展示候选结果。
- **callback**: `(queryData: any) => object[]` - 接收搜索数据，返回搜索结果数组。
- **selectCallback**: `(selectData: any) => boolean` - （可选）用户选择结果时触发，返回 `true` 表示需要进入插件。

### `ztools.onPluginReady(callback)`
兼容旧 API，功能与 `onPluginEnter` 相同。
- **callback**: `(param: LaunchParam) => void`

## 搜索框 API

### `ztools.setSubInput(onChange, placeholder, isFocus)`
设置主窗口搜索框（子输入框）行为。
- **onChange**: `(details: { text: string }) => void` - 输入变化回调。
- **placeholder**: `string` - 占位符文本。
- **isFocus**: `boolean` - （可选）是否自动聚焦，默认 `true`。

### `ztools.setSubInputValue(text)`
设置子输入框的值。
- **text**: `string`

### `ztools.subInputFocus()`
聚焦子输入框。
- **返回**: `boolean`

### `ztools.subInputBlur()`
子输入框失焦，插件应用获得焦点。
- **返回**: `boolean`

### `ztools.subInputSelect()`
子输入框获得焦点并全选内容。
- **返回**: `boolean`

### `ztools.removeSubInput()`
移除（隐藏）子输入框。
- **返回**: `Promise<boolean>`

## 数据库 API

插件拥有独立的数据库存储空间（Bucket），以插件名称隔离。

### `ztools.db.put(doc)`
保存文档。
- **doc**: `object` - 必须包含 `_id` 字段。
- **返回**: `object` - 保存后的文档对象（含 `_id` 和 `_rev`）。

### `ztools.db.get(id)`
获取文档。
- **id**: `string` - 文档 ID。
- **返回**: `object | null` - 不存在时返回 `null`。

### `ztools.db.remove(docOrId)`
删除文档。
- **docOrId**: `object | string` - 文档对象（通常含 `_id` 和 `_rev`）或文档 ID。
- **返回**: `object` - 删除结果。

### `ztools.db.bulkDocs(docs)`
批量操作文档。
- **docs**: `object[]`
- **返回**: `object[]`

### `ztools.db.allDocs(key)`
获取所有文档或按 key 前缀过滤。
- **key**: `string` - （可选）文档 ID 前缀。
- **返回**: `object[]`

### `ztools.db.postAttachment(id, attachment, type)`
为文档添加附件。
- **id**: `string` - 文档 ID。
- **attachment**: `string | Buffer` - base64 字符串或 Buffer。
- **type**: `string` - MIME 类型。
- **返回**: `object`

### `ztools.db.getAttachment(id)`
获取文档附件。
- **id**: `string`
- **返回**: `Buffer`

### `ztools.db.getAttachmentType(id)`
获取文档附件的 MIME 类型。
- **id**: `string`
- **返回**: `string`

### Promise API

`window.ztools.db.promises` 提供全部 8 个方法的异步版本，参数签名相同但返回 `Promise`：

- `window.ztools.db.promises.put(doc)`
- `window.ztools.db.promises.get(id)`
- `window.ztools.db.promises.remove(docOrId)`
- `window.ztools.db.promises.bulkDocs(docs)`
- `window.ztools.db.promises.allDocs(key)`
- `window.ztools.db.promises.postAttachment(id, attachment, type)`
- `window.ztools.db.promises.getAttachment(id)`
- `window.ztools.db.promises.getAttachmentType(id)`

## dbStorage API

类似 `localStorage` 的简化键值存储接口：

### `ztools.dbStorage.setItem(key, value)`
保存数据（自动序列化为 JSON）。
- **key**: `string`
- **value**: `any`

### `ztools.dbStorage.getItem(key)`
获取数据。不存在时返回 `null`。
- **key**: `string`
- **返回**: `any`

### `ztools.dbStorage.removeItem(key)`
删除数据。
- **key**: `string`

## 动态 Feature API

### `ztools.getFeatures(codes)`
获取动态添加的 features。
- **codes**: `string[]` - （可选）指定 codes，省略则返回全部。
- **返回**: `object[]`

### `ztools.setFeature(feature)`
设置动态 feature（已存在则更新）。
- **feature**: `object`
- **返回**: `boolean`

### `ztools.removeFeature(code)`
删除指定动态 feature。
- **code**: `string`
- **返回**: `boolean`

## 窗口 API

### `ztools.createBrowserWindow(url, options, callback)`
创建独立窗口。
- **url**: `string` - 窗口加载的 URL。
- **options**: `object` - 与 Electron `BrowserWindow` 构造函数选项一致。
- **callback**: `() => void` - （可选）加载完成回调。
- **返回**: `object` - 带 `id`、`webContents` 和宿主白名单方法的窗口对象（主窗口与 `webContents` 方法可能是同步或返回 Promise 的异步方法，以当前宿主版本为准）。

### `ztools.sendToParent(channel, ...args)`
发送消息到父窗口。
- **channel**: `string`
- **args**: `any[]`

## 显示器 API

### `ztools.getPrimaryDisplay()`
获取主显示器信息。
- **返回**: `object`

### `ztools.getAllDisplays()`
获取所有显示器信息。
- **返回**: `object[]`

### `ztools.getCursorScreenPoint()`
获取鼠标光标屏幕坐标。
- **返回**: `{ x: number, y: number }`

### `ztools.getDisplayNearestPoint(point)`
获取最接近指定点的显示器。
- **point**: `{ x: number, y: number }`
- **返回**: `object`

### `ztools.desktopCaptureSources(options)`
获取桌面捕获源。
- **options**: `object`
- **返回**: `Promise<object[]>`

### `ztools.dipToScreenPoint(point)`
DIP（Device Independent Pixels，设备无关像素/逻辑像素）坐标转屏幕物理坐标。
- **point**: `{ x: number, y: number }`
- **返回**: `{ x: number, y: number }`

### `ztools.screenToDipPoint(point)`
屏幕物理坐标转 DIP 坐标。
- **point**: `{ x: number, y: number }`
- **返回**: `{ x: number, y: number }`

### `ztools.dipToScreenRect(rect)`
DIP 区域转屏幕物理区域。
- **rect**: `{ x: number, y: number, width: number, height: number }`
- **返回**: `{ x: number, y: number, width: number, height: number }`

## 其他与 HTTP API

### `ztools.redirect(label, payload)`
插件跳转。
- **label**: `string | [string, string]` - 指令名称，或 `[插件标题, 指令名称]`。
- **payload**: `string` - （可选）传递给目标指令的文本（当前实现仅按字符串处理非空 payload）。
- **返回**: `boolean`

### `ztools.redirectHotKeySetting(cmdLabel)`
跳转到快捷键设置并定位到指定指令。
- **cmdLabel**: `string`
- **返回**: `boolean`

### `ztools.redirectAiModelsSetting()`
跳转到 AI 模型设置页面（当前设置页已将 AI 模型入口并入 Provider 页面）。
- **返回**: `boolean`

### `ztools.http.setHeaders(headers)`
设置 HTTP 请求头。
- **headers**: `object`
- **返回**: `boolean`

### `ztools.http.getHeaders()`
获取当前请求头配置。
- **返回**: `object`

### `ztools.http.clearHeaders()`
清除请求头配置。
- **返回**: `boolean`

## 工具注册 API（MCP，Model Context Protocol）

### `ztools.registerTool(name, handler)`
注册供 ZTools MCP 服务调用的插件工具。工具必须先在 `plugin.json.tools` 中声明（见本技能的 `references/plugin-json.md`）。
- **name**: `string` - 必须与 `plugin.json.tools` 中的 key 一致。
- **handler**: `(input: object) => any | Promise<any>`
- **返回**: `void`
- **异常**: 工具未声明、名称为空或 `handler` 不是函数时抛出 Error。

```javascript
ztools.registerTool("list_files", async ({ path }) => {
  return { path, entries: [] };
});
```
