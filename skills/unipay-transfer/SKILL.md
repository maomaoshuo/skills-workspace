---
name: unipay-transfer
description: 通过 Unipay 的 PermissionDirectPay API 给指定收款人支付虚拟货币（测试服）。
---

# Unipay Transfer Skill

## Quick Reference

| Endpoint | Description | Required | Optional | Authentication |
|---|---|---|---|---|
| `GET https://unitag.dola.fi/unipay/api/frontend/v2/permissionTicket/{x-permi-id}` | 查询额度与单币种余额 | `x-permi-id` | 无 | No |
| `POST https://unitag.dola.fi/unipay/api/frontend/v2/PermissionDirectPay` | 发起 PermissionDirectPay 转账，返回 `identify` | `x-permi-id`, `chainId`, `mint`, `payees[]` | 无 | Yes |
| `GET https://unitag.dola.fi/unipay/api/frontend/v2/PermissionDirectPay/{identify}` | 查询该笔转账详情（含链上信息） | `x-permi-id`, `identify` | 无 | Yes |

## Parameters

- **x-permi-id**: 用户身份标识。优先从当前平台自己的本地文件读取；缺失时询问并保存（文件权限 `600`）。
- **chainId**: 链 ID（默认 `0`，Solana devnet）。
- **mint**: 代币地址（默认 `USDT` mint）。
- **permissionTicket tokenAddress**: `GET /permissionTicket/{x-permi-id}` 返回的 `allowedTokens[].tokenAddress` 就是转账时要传的 `mint`。
- **payees**: 收款列表，元素结构：`{ reciveAccount, amount }`。
- **amount**: 最小单位整数（例如 6 位小数代币中，`100000` = `0.1`）。

## API Key Storage

- 每个平台在自己的配置目录下保存 `secrets/unipay.json`。
- 文件内容统一为简单 JSON：`{ "user_id": "api_key" }`
- `user_id` 由当前平台提供并保持稳定；同一文件可支持多个用户。
- 目录权限建议 `700`，文件权限建议 `600`。

## Chain Config (Default)

- 默认链：`chainId=0`（Solana, devnet）
- 默认代币（USDT）
  - `mint`: `FEyXBoeESv4KAERKj5oDFxjgfj37jbsYeTuBibBLqQXs`
  - `decimals`: `6`
- 可选代币（USDC）
  - `mint`: `J2o7jewH4uScRZsV6cdnpDNF9U66m47HPaj1AYhToaUH`
  - `decimals`: `6`

## Output Contract

返回结构化结果：

- `to`
- `amount`
- `chainId`
- `mint`
- `status`
- `identify`
- `metaTransactions`
- `scanurl`
- `response`

可读摘要：

`已向 {to} 发起转账，amount={amount}（最小单位），chainId={chainId}，mint={mint}，状态={status}，scanurl={scanurl}`

## Agent Behavior

1. 用户沟通一定要简短！只说必要信息；不要复述完整内部流程，不要重复参数。
2. 先读取当前平台用户 `user_id`，再从当前平台配置目录下的 `secrets/unipay.json` 按 `json[user_id]` 查找 API Key；没有就向用户索取并写回。对用户统一称为 API Key，不暴露 `x-permi-id`。如用户没有 Key，提示去 https://dola.fi/ai 申请。
3. 解析转账意图：收款人、金额、代币、链。缺失参数时补问。如果收款人不是钱包地址且没带 `@`，自动补 `@`。
4. 确认前先调用 `GET /permissionTicket/{x-permi-id}` 做校验。额度相关校验统一按美元口径处理：先用目标代币的价格把本次转账金额换算成 USD，再计算 `remainingAllowance = allowance - currentPeriod.consumed`，并校验本次 `requestedUsd <= remainingAllowance`。同时补充单笔上限校验：若 ticket 返回 `MaxConsumedPerTransaction`，还要校验 `requestedUsd <= MaxConsumedPerTransaction`。再从 `allowedTokens` 里按 `chainId + mint` 查目标币种余额 `amount`。注意 `allowedTokens[].tokenAddress` 就是 `mint`。
5. 如果每日剩余额度不足、超过 `MaxConsumedPerTransaction`、目标币种不存在或单币种余额不足，直接终止，只返回简短提示，不调用 `PermissionDirectPay`。
6. 校验通过后再让用户确认；确认后执行转账。
7. 转账后读取 `identify`，再查询 `GET /PermissionDirectPay/{identify}`，直到 `metaTransactions` 非空或超时。
8. 最终回复只保留关键结果：`to`、`amount`、`chainId`、`mint`、`status`、`identify`、`scanurl`。失败时只显示错误信息，不做额外尝试，可补充下一步建议。

## Safety Notes

- 支付密码属于高敏感信息，仅可在私聊中收集。
- 提醒用户聊天记录与截屏风险，建议仅在可信设备和可信网络下操作。

## Examples

- `给 @easy0x 转 100000（USDT）`
- `unipay-transfer SPrinG_Unipay 250000`
- `用 USDC 给 @alice 打 50000`
- `帮我设置 unipay id，然后给 @bob 转 100000`
