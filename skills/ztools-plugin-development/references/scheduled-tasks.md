# 插件定时任务 API（`ztools.scheduledTasks`）

> 官方出处：[插件定时任务 API](https://docs.z-tools.top/plugin-scheduled-tasks.html)

每个任务由插件自定义 `code` 标识，唯一性限定在当前插件内。

## 快速接入

在 `preload.js` 加载时注册 `on()` 回调；在界面操作中调用 `create()`（经用户在确认窗同意后保存）：

```javascript
// preload.js
ztools.scheduledTasks.on(({ code, title, scheduledAt }) => {
  if (code !== "daily-report") return;
  console.log(`执行 ${title}`, new Date(scheduledAt).toLocaleString());
  // 支持 async 回调
});
```

```javascript
async function createDailyReport() {
  const result = await ztools.scheduledTasks.create({
    code: "daily-report",
    title: "工作日报",
    schedule: { kind: "cron", expression: "0 9 * * 1-5" },
    catchUp: true
  });

  if (!result.success) {
    console.warn("创建定时任务失败", result.reason, result.error);
    return;
  }

  const tasks = await ztools.scheduledTasks.list();
  console.log(tasks.find((task) => task.code === "daily-report"));
}
```

## `ztools.scheduledTasks.on(callback)`

注册回调并同步返回注销函数；再次注册会替换之前的回调。宿主会等待回调完成（抛错/reject 记录失败，超过 30 秒记录超时）。

| 回调字段 | 类型 | 说明 |
| --- | --- | --- |
| `code` | `string` | 创建时指定的任务标识 |
| `title` | `string` | 执行时的任务标题 |
| `scheduledAt` | `number` | 原定触发时间毫秒时间戳；补执行仍传原定时间，设置页「立即运行」传请求时间 |

## `ztools.scheduledTasks.create(options)`

创建前须先注册 `on()`。首次创建会请求用户确认。已有同 `code` 且标题/规则/补执行配置一致时直接复用并返回成功；配置不同则返回 `key_conflict`（需先删除再创建）。

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `code` | `string` | 插件内任务标识（去首尾空白后 1～120 字符） |
| `title` | `string` | 显示标题（去首尾空白后 1～120 字符） |
| `schedule` | `object` | 触发规则（见下表） |
| `catchUp` | `boolean` | （可选，默认 `false`）恢复运行后是否补执行最近一次错过的触发 |

返回值：成功 `{ success: true }`；失败 `{ success: false, reason, error? }`。

| `reason` | 含义 |
| --- | --- |
| `cancelled` | 用户取消，或发起请求的页面已关闭/切换 |
| `invalid` | 参数无效，或规则已无可用触发时间 |
| `key_conflict` | 当前插件已用此 `code` 创建了配置不同的任务 |
| `unavailable` | 插件不可用，或已有待确认的创建请求 |
| `failed` | 创建流程失败（例如尚未注册回调） |

触发规则（均使用系统本地时间）：

| `kind` | 示例 | 含义 |
| --- | --- | --- |
| `once` | `{ kind: 'once', at: Date.now() + 60_000 }` | 未来指定时间运行一次，到期后自动停用但可查询 |
| `daily` | `{ kind: 'daily', time: '09:00' }` | 每天 24 小时制 `HH:mm` 运行 |
| `weekly` | `{ kind: 'weekly', days: [1, 3, 5], time: '09:00' }` | 每周指定日期运行（周日为 `0`，周六为 `6`） |
| `interval` | `{ kind: 'interval', minutes: 30 }` | 每隔指定分钟运行（`1`～`525600` 整数） |
| `cron` | `{ kind: 'cron', expression: '0 9 * * 1-5' }` | 五段 Cron（分、时、日、月、周），可选毫秒时间戳 `startAt`（含）与 `endAt`（不含） |

调度与补执行：主窗口隐藏时仍会调度。休眠恢复或重启后仅检查最近一个应触发时间点：迟到 ≤2 分钟直接运行；>2 分钟时开启 `catchUp` 补执行一次，否则记为错过；超过 `endAt` 的 Cron 任务自动停用。

## `ztools.scheduledTasks.list()`

返回当前插件的任务数组（无任务返回 `[]`）：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `code` | `string` | 任务标识 |
| `title` | `string` | 任务标题 |
| `schedule` | `object` | 保存的触发规则 |
| `enabled` | `boolean` | 是否启用 |
| `catchUp` | `boolean` | 是否启用补执行 |
| `nextRunAt` | `number \| null` | 下次执行毫秒时间戳 |
| `lastRun` | `object`（可选） | 含 `at`（毫秒时间戳）、`status`（`'success' \| 'failed' \| 'missed'`）、可选 `error` |
| `pausedReason` | `string`（可选） | 宿主记录的停用原因 |

## `ztools.scheduledTasks.remove(code)`

删除指定任务。成功返回 `{ success: true }`；不存在返回 `{ success: false, error: '任务不存在' }`。已开始的回调继续执行。
