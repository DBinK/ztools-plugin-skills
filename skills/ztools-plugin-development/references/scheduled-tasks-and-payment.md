# 定时任务、赞赏支付与开发者服务端 API

整合自 ZTools 官方独立文档：`plugin-scheduled-tasks.md`、`plugin-payment.md`、`developer-server-api.md`。

---

## 一、插件定时任务 API（`ztools.scheduledTasks`）

每个任务由插件自定义 `code` 标识，唯一性限定在当前插件内。

### 快速接入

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

### `ztools.scheduledTasks.on(callback)`

注册回调并同步返回注销函数；再次注册会替换之前的回调。宿主会等待回调完成（抛错/reject 记录失败，超过 30 秒记录超时）。

| 回调字段 | 类型 | 说明 |
| --- | --- | --- |
| `code` | `string` | 创建时指定的任务标识 |
| `title` | `string` | 执行时的任务标题 |
| `scheduledAt` | `number` | 原定触发时间毫秒时间戳；补执行仍传原定时间，设置页「立即运行」传请求时间 |

### `ztools.scheduledTasks.create(options)`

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

### `ztools.scheduledTasks.list()`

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

### `ztools.scheduledTasks.remove(code)`

删除指定任务。成功返回 `{ success: true }`；不存在返回 `{ success: false, error: '任务不存在' }`。已开始的回调继续执行。

---

## 二、插件赞赏支付 API

仅适用于在 **ZTools 开发者工具 → 赞赏服务** 完成个人/企业认证并已审核上架的闭源插件，支付渠道为微信扫码支付（不提供退款、订阅扣款或自动发货 API）。需先创建商品并获取 `PR` 开头的 `productId`。

> **重要**：`ztools.requestPayment()` 返回的 Promise 在订单**创建/复用**时就会 resolve（新订单通常为 `pending`），**绝不能将 Promise resolve 当成支付成功**。支付成功只能以成功回调或 `getPaymentRecords()` 返回的 `paid` 状态为准。

### 快速接入

```javascript
const PRODUCT_ID = "PRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx";

function createOrderNo() {
  const random = crypto.randomUUID().replace(/-/g, "").slice(0, 16);
  return `support-${Date.now().toString(36)}-${random}`;
}

async function openSponsorPayment() {
  try {
    const order = await window.ztools.requestPayment(
      {
        productId: PRODUCT_ID,
        orderNo: createOrderNo(),
        ext: { scene: "plugin-sponsorship" }
      },
      (paidOrder) => {
        // 仅在 ZTools Server 确认支付成功后触发，须按 orderId/orderNo 幂等发放权益
        showSponsorSuccess(paidOrder);
      }
    );
    console.log("订单已创建", order.orderId, order.status);
  } catch (error) {
    console.error("发起赞赏失败", error);
  }
}
```

### `ztools.requestPayment(options, callback)`

```typescript
ztools.requestPayment(
  options: {
    productId: string
    orderNo: string
    ext?: Record<string, unknown>
  },
  callback: (order: PaymentRecord) => void
): Promise<PaymentRecord>
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `productId` | `string` | 是 | 开发者工具生成的商品 ID（最长 64 字符） |
| `orderNo` | `string` | 是 | 当前插件内唯一的业务订单号（最长 64 字符） |
| `ext` | `object` | 否 | 业务扩展数据（最大 4KB），查询时原样返回；禁止放入 Token、密码、Cookie、银行卡等敏感信息 |

`PaymentRecord` 返回结构：

```typescript
interface PaymentRecord {
  orderId: string
  orderNo: string
  productId: string
  productName: string
  pluginName: string
  pluginTitle: string
  merchantName: string
  amountCents: number
  currency: 'CNY'
  status: 'pending' | 'paid' | 'expired' | 'abnormal'
  ext?: Record<string, unknown>
  createdAt: number
  expiresAt: number
  paidAt?: number
}
```

- `orderId`：平台订单号；`orderNo`：插件业务订单号。
- `productId` / `productName`：商品 ID 与服务端名称；`pluginName` / `pluginTitle`：真实发起插件身份；`merchantName`：收款开发者名称。
- `amountCents`：金额（人民币分，如 `500` 表示 ¥5.00）；`currency`：固定 `'CNY'`。
- `createdAt` / `expiresAt` / `paidAt`：毫秒时间戳（未支付订单 `paidAt` 可能不存在或为 `0`）。
- 订单状态：`pending`（待支付，不发放权益）、`paid`（已确认入账，幂等发放权益）、`expired`（已过期，需换新 `orderNo`）、`abnormal`（异常，需查询或重建订单）。

幂等与重试：同一 `orderNo` 重试必须保持登录用户、`productId`、`ext` 完全一致，否则服务端拒绝。宿主流程：校验真实插件身份与登录状态 → 从 Server 创建/复用订单 → 弹窗显示微信付款码 → 约每 3 秒轮询一次（最长约 30 分钟） → 确认支付后关窗并触发回调（复用已支付订单直接触发回调）。关闭付款码窗口后只要插件仍在运行且账号未切换，宿主会继续检查。

### `ztools.getPaymentRecords(query?)`

限定范围：**当前登录用户 + 当前插件**。

```typescript
ztools.getPaymentRecords(query?: {
  productId?: string
  orderNo?: string
  status?: 'pending' | 'paid' | 'expired' | 'abnormal'
  cursor?: string
  limit?: number
}): Promise<{
  items: PaymentRecord[]
  nextCursor: string
  hasMore: boolean
}>
```

- `limit`：每页数量，最大 `50`（省略或无效按 `20` 处理）。
- `cursor` / `nextCursor`：服务端不透明游标，原样回传，不要解析或修改。

分页加载全部已支付订单：

```javascript
async function loadAllPaidOrders(productId) {
  const orders = [];
  let cursor = "";
  do {
    const page = await window.ztools.getPaymentRecords({
      productId,
      status: "paid",
      cursor: cursor || undefined,
      limit: 50
    });
    orders.push(...page.items);
    cursor = page.hasMore ? page.nextCursor : "";
  } while (cursor);
  return orders;
}
```

### 恢复未送达的支付结果

插件退出、切换账号、断网或超时均可能导致回调未送达。推荐在 `onPluginEnter` 中用 `getPaymentRecords()` 与本地已处理订单集合对账：

```javascript
const PRODUCT_ID = "PRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx";
const STORAGE_KEY = "processed-sponsor-orders";

async function restorePaidOrders() {
  const processed = new Set(window.ztools.dbStorage.getItem(STORAGE_KEY) || []);
  const result = await window.ztools.getPaymentRecords({
    productId: PRODUCT_ID,
    status: "paid",
    limit: 50
  });

  for (const order of result.items) {
    if (processed.has(order.orderId)) continue;
    await enableFeature(order);
    processed.add(order.orderId);
  }
  window.ztools.dbStorage.setItem(STORAGE_KEY, [...processed]);
}

window.ztools.onPluginEnter(() => {
  restorePaidOrders().catch(console.error);
});
```

### 常见错误与安全要点

| 场景 | 处理建议 |
| --- | --- |
| 用户未登录 ZTools | 提示用户先登录 |
| 赞赏服务或商品未启用 | 检查开发者工具中的服务与商品状态 |
| 插件尚未审核上架 | 完成闭源插件审核后再开启 |
| 同一窗口正在创建订单 | 禁用按钮等待前一次调用完成 |
| 业务订单号与原载荷冲突 | 复用完全相同参数，或换新 `orderNo` |
| 订单过期或异常 | 查询记录并使用新 `orderNo` 重建 |
| 网络短暂中断 | 保留 `orderNo` 用相同参数重试或稍后查询 |
| 插件退出或切换账号 | 重新进入插件后调用记录接口恢复 |

安全建议：不在插件内保存微信支付密钥/临时 Token/用户凭据；不展示与服务端不一致的金额；不以“支付窗口关闭”判断付款成功；只信任成功回调或 `getPaymentRecords()` 的 `paid` 状态；按 `orderId`/`orderNo` 幂等发放权益；`ext` 不放敏感信息。

---

## 三、开发者服务端 API

在 **ZTools 开发者工具 → 赞赏服务 → 服务端 API** 创建长期 Token（仅限已通过赞赏认证的开发者，认证失效时 Token 立即失效）。

- 生产环境基址：`https://z.zosen.link`
- 认证头：`Authorization: Bearer zts_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`（只保存在开发者服务器环境变量中，禁止写入前端、插件包、日志或 Git）
- 权限：`user:read`（查询用户公开资料）、`payment:read`（查询当前开发者插件订单状态）

### 查询用户公开资料

```http
POST /api/developer/v1/user/profile
Authorization: Bearer <服务端 Token>
Content-Type: application/json

{ "temporaryUserToken": "eyJ..." }
```

`temporaryUserToken` 来自 `ztools.getUserTempToken()`（几分钟有效）。响应仅含 `uid`、`nickname`、`avatarUrl`（不含 `username` 等敏感字段）。

### 查询插件支付状态

```http
GET /api/developer/v1/plugins/{pluginName}/payments/{orderNo}
Authorization: Bearer <服务端 Token>
```

`pluginName` 和 `orderNo` 需 URL 编码。响应示例：

```json
{
  "orderId": "PLabc123",
  "pluginName": "video-downloader",
  "orderNo": "pro-m6x-001",
  "productId": "PRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "productName": "专业版",
  "buyerUid": "gh_buyer",
  "amountCents": 500,
  "currency": "CNY",
  "status": "paid",
  "ext": { "plan": "pro" },
  "createdAt": 1778500000000,
  "expiresAt": 1778586400000,
  "paidAt": 1778500123456
}
```

订单状态同客户端：`pending`、`paid`、`expired`、`abnormal`。

### 支付成功回调与验签

回调 URL 与签名密钥按开发者账号全局共享（正文 `pluginName` 区分插件）。启用时 Server 会为历史已支付订单补建通知事件。

投递与重试规则：
- Worker 每 **10 秒**扫描待投递队列。
- 最多自动尝试 **8 次**（`X-ZTools-Delivery-Attempt` 从 `1` 到 `8`）；指数退避：`30s、60s、2m、4m、8m、16m、32m`（总跨度约 63.5 分钟 + 扫描延迟）。
- 单次 HTTP 超时 **10 秒**；仅 **`200–299`** 视为成功，**不跟随重定向**（`3xx`/`4xx`/`5xx`/网络错误均算失败）。
- 第 8 次失败后进入终态 `failed`，需在开发者工具手动重试（重试会重置计数从第 1 次开始）。

回调请求头：

```http
POST https://example.com/api/ztools/payment-callback
Content-Type: application/json
X-ZTools-Event-Id: EVPLabc123
X-ZTools-Timestamp: 1778500123
X-ZTools-Signature: sha256=<HMAC-SHA256>
X-ZTools-Delivery-Attempt: 1
```

验签规则：
- 签名原文：`<timestamp>.<request-body-原始字节>`（每次重试都会生成新时间戳与新签名）。
- 使用回调签名密钥计算 HMAC-SHA256，并与 `X-ZTools-Signature` 中 `sha256=` 后的值做**常量时间比较**。
- 使用 `eventId` 或 `orderId` 幂等处理，并必要时调用订单查询接口补偿对账。

回调正文示例：

```json
{
  "eventId": "EVPLabc123",
  "eventType": "plugin.payment.succeeded",
  "createdAt": 1778500123456,
  "pluginName": "video-downloader",
  "orderId": "PLabc123",
  "orderNo": "pro-m6x-001",
  "status": "paid",
  "productId": "PRxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "productName": "专业版",
  "amountCents": 500,
  "currency": "CNY",
  "buyerUid": "gh_buyer",
  "ext": { "plan": "pro" },
  "paidAt": 1778500123456
}
```

### HTTP 错误状态

| HTTP 状态 | 含义 |
| --- | --- |
| `400` | 参数格式不正确 |
| `401` | 服务端 Token 或临时用户 Token 无效、过期或已撤销 |
| `403` | Token 权限不足，或目标插件不属于当前开发者 |
| `404` | 订单不存在 |

### Node.js 接入示例

```javascript
const API_BASE = process.env.ZTOOLS_SERVER_URL || "https://z.zosen.link";
const TOKEN = process.env.ZTOOLS_DEVELOPER_TOKEN;

async function getPayment(pluginName, orderNo) {
  const url = `${API_BASE}/api/developer/v1/plugins/${encodeURIComponent(pluginName)}/payments/${encodeURIComponent(orderNo)}`;
  const response = await fetch(url, {
    headers: { Authorization: `Bearer ${TOKEN}` }
  });
  if (!response.ok) throw new Error(`ZTools API ${response.status}`);
  return response.json();
}
```
