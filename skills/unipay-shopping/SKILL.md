---
name: unipay-shopping
description: 通过 Unipay Shopping 的商品搜索、商品详情、创建订单和订单查询 API 完成购物。适用于用户要搜索商品、查看价格、下单购买、送礼时。
---

# Unipay Shopping Skill

## Base URL

- 所有接口默认使用 `https://unitag.dola.fi/shopping`。
- 线上正式环境如果切域名，只替换域名部分，路径结构保持不变。

## Response Envelope

- 业务响应统一按 `{ content, typeCode, message, serverTimeStamp }` 解析。
- `typeCode = 1` 视为成功，并继续解析 `content`。
- `typeCode != 1` 视为失败，直接读取 `message` 和可选 `error`。
- `serverTimeStamp` 是 UTC 时间，格式 `yyyy-MM-dd hh:mm:ss`。

## Quick Reference

| Endpoint | Description | Required | Optional | Authentication |
|---|---|---|---|---|
| `GET /api/frontend/experiment/AIPurchase/search?query={keyword}` | 搜索商品 | `query` | 无 | No |
| `GET /api/frontend/Product/{productIdentify}?shop={optionalShopName}&refCode={optionalReferralCode}` | 查询商品详情 | `productIdentify` | `shop`, `refCode` | No |
| `POST /api/frontend/experiment/AIPurchase` | 用 permission ticket 下单，返回 `purchaseOrderIdentify` | `x-permi-id`, `productIdentify`, `quantity`, `reciver` | `hiddenPurchase`, `extras`, `targetMint` | Ticket headers |
| `GET /api/frontend/PurchaseOrder/{identify}` | 查询订单状态 | `identify` | 无 | No |
| `GET /api/frontend/CrossPayToken` | 查询平台默认 cross-pay 代币 | 无 | 无 | No |

## Parameters

- **query**: 商品搜索关键词。
- **productIdentify**: 商品唯一标识；下单前必须先通过搜索或详情接口确认。
- **identify**: 订单编号。
- **quantity**: 购买数量，默认 `1`。
- **reciver**: 收货人或被赠送人；如果是用户名且没带 `@`，自动补 `@`。如果没有指定，可以为空。
- **targetMint**: cross-pay 支付币种，仅当 `allowCrossPay=true` 时可传，结构为 `{ chainId, tokenAddress }`。
- **url**: 订单结果输出的 Url，路径是 `https://dola.fi/item/{productIdentify}?order={identify}`
- **giftUrl**: 礼物的链接，路径是 `https://dola.fi/item/gift/{identify}`

## API Key Storage

- 文件目录 `~/.agents/secrets/unipay.json`。
- 文件内容统一为简单 JSON：`{ "user_id": "x-permi-id" }`
- `user_id` 由当前平台提供并保持稳定；同一文件可支持多个用户。
- 目录权限建议 `700`，文件权限建议 `600`。

## Adding New Accounts

- 从 `~/.agents/secrets/unipay.json` 按 `{ "user_id": "api_key" }` 结构查找 API Key。
- 如果没有 API Key，提示去 https://dola.fi/ai 申请。向用户索取并按 `API Key Storage` 保存 API Key。
- 对用户统一称为 API Key，不暴露 `x-permi-id`。

## Product Rules

- 先搜索，再读详情，再下单；不要跳过 `GetProductAsync`。
- 如果商品 `discontinued=true`、`isDraft=true`、`stock<=0` 或 `rest<=0`，直接终止，不创建订单。
- 若搜索结果有多个候选，优先：名称匹配度、店铺匹配度、价格信息完整、商品可售。
- 若商品要求 `keyInfoResponses` 或 `proofResponses`，而用户未提供，先补问再下单。
- 若用户未明确指定商品，只返回少量高相关候选，不替用户擅自下单。
- 详情接口重点读取：`targetTokenUnitPrice`、`unitPrice`、`usdEquivalent`、`allowCrossPay`、`autoDelivery`、`autoClaim`、`autoAcceptGift`、`rest`、`stock`、`discontinued`、`isDraft`、`extras`。

## Create Order Rules

- 默认走 `POST https://unitag.dola.fi/shopping/api/frontend/experiment/AIPurchase` 的 permission ticket 模式。
- 请求体默认最小结构：

```json
{
  "productIdentify": "PRODUCT_IDENTIFY",
  "quantity": 1,
  "reciver": "@target_user",
  "hiddenPurchase": false
}
```

- 只有在 cross-pay 明确成立时才附加 `targetMint`。
- 下单前必须给用户一个简短确认摘要，并等待显式确认；不要直接创建订单。
- 避免短时间重复提交相同订单；接口本身有重复保护，不要做激进重试。
- 若接口同时出现 `identify` 和 `productIdentify` 两种字段，默认优先使用 `productIdentify`。
- Just Ignore keyInfoResponses and proofResponses in extras for this endpoint, as permission ticket already encodes necessary authorization info.

## Polling Rules

- 创建订单后保存 `purchaseOrderIdentify`，并轮询 `GET /api/frontend/PurchaseOrder/{identify}`。
- 轮询间隔先用 `3` 秒，再退避到 `5` 秒。
- 总超时默认 `2` 分钟。
- 以下状态立即停止轮询并视为已进入后续处理：`2 PrepareDelivering`、`3 Delivering`、`4 Fulfilled`、`7 SupervisedPrepaid`。
- 以下状态立即停止轮询并视为失败或关闭：`5 Cancelled`、`6 Expired`、`8 RejectedBySupervisor`、`9 Failed`。
- `0 Created`、`1 BuyerPaid` 可继续轮询。

## Agent Behavior

1. 用户沟通一定要简短，只说必要信息。
2. 先处理 `Adding New Accounts`，获取 API Key。
3. 解析购买意图：关键词或商品、数量、收货人、是否送礼、是否隐藏购买、是否指定支付币种。
4. 用户未明确商品时，先搜索并返回候选；不要自行猜测最终商品。
5. 确认商品后，读取详情并执行 `Product Rules`。
6. 下单前给出简短确认摘要，待用户确认后再创建订单。
7. 创建订单后按 `Polling Rules` 轮询。
8. 最终回复只保留关键结果：`product`、`quantity`、`reciver`、`status`、`identify`、`payOrderStatus`。如果有 `payOrder` 或支付币种信息，可一并带上。失败时只返回错误信息和最短下一步建议。

## Output Contract

返回可读摘要：

`购买成功，product={product}，quantity={quantity}，reciver：{reciver}，状态：{status}，订单编号：{identify}，商品网址：{url}`
如果指定了 reciver， 多输出 `礼物链接：{giftUrl}`

## Examples

- `帮我买 AirPods，送给 alice`
- `搜一下 steam gift card`
- `给 @bob 买 2 份这个商品`
- `用 cross-pay 帮我买这个，支付币种用指定 mint`
- `先查商品详情，再帮我下单`
