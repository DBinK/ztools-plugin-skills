# 插件赞赏支付与开发者服务端 API

> 官方出处：[插件赞赏支付 API](https://docs.z-tools.top/plugin-payment.html) · [开发者服务端 API](https://docs.z-tools.top/developer-server-api.html)

## 一、插件赞赏支付 API

仅适用于在 ZTools 客户端内的开发者管理入口（**ZTools 开发者工具 → 赞赏服务**）完成个人/企业认证并已审核上架的闭源插件，支付渠道为微信扫码支付（不提供退款、订阅扣款或自动发货 API）。需先创建商品并获取 `PR` 开头的 `productId`。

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

## 二、开发者服务端 API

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

关键字段说明：
- `eventId`：单次通知事件的唯一 ID，用于区分重试投递与去重（区别于平台订单号 `orderId`）。
- `eventType`：事件类型，当前固定为 `plugin.payment.succeeded`。
- `buyerUid`：付款用户的 ZTools UID。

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
