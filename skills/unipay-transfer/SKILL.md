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
- **mint**: 代币地址。举例 Solana devnet 的 USDT mint `FEyXBoeESv4KAERKj5oDFxjgfj37jbsYeTuBibBLqQXs`。
- **permissionTicket tokenAddress**: `GET /permissionTicket/{x-permi-id}` 返回的 `allowedTokens[].tokenAddress` 就是转账时要传的 `mint`。
- **payees**: 收款列表，元素结构：`{ reciveAccount, amount }`。
- **amount**: `string` 最小单位整数（例如 6 位小数代币中，`100000` = `0.1`）。

## API Key Storage

- 文件目录 `~/.agents/secrets/unipay.json`。
- 文件内容统一为简单 JSON：`{ "user_id": "x-permi-id" }`
- `user_id` 由当前平台提供并保持稳定；同一文件可支持多个用户。
- 目录权限建议 `700`，文件权限建议 `600`。

## Adding New Accounts

- 从 `~/.agents/secrets/unipay.json` 按 `{ "user_id": "api_key" }` 结构查找 API Key。
- 如果没有 API Key，提示去 https://dola.fi/ai 申请。向用户索取并按 `API Key Storage` 保存 API Key。
- 对用户统一称为 API Key，不暴露 `x-permi-id`。

## Validation Rules

- 调用 `GET /permissionTicket/{x-permi-id}` 做额度和余额校验。
- 额度校验统一按美元口径处理：先把本次转账金额换算成 USD，再计算 `remainingAllowance = allowance - currentPeriod.consumed`，并校验 `requestedUsd <= remainingAllowance`。
- 若 ticket 返回 `MaxConsumedPerTransaction`，还要校验 `requestedUsd <= MaxConsumedPerTransaction`。
- 从 `allowedTokens` 里按 `chainId + mint` 查目标币种余额 `amount`。
- 如果每日剩余额度不足、超过 `MaxConsumedPerTransaction`、目标币种不存在或单币种余额不足，直接终止，只返回简短提示，不调用 `PermissionDirectPay`。

## Signing Requests

- 调用 `PermissionDirectPay` 前必须先完成额度和余额校验。
- 校验通过后，必须先给用户一个简短确认摘要，并等待显式确认；不要跳过确认。
- 支付密码或签名相关敏感信息只在私聊中收集。
- 转账发起后读取 `identify`，再查询 `GET /PermissionDirectPay/{identify}`，直到 `metaTransactions` 非空或超时。

## Agent Behavior

1. 用户沟通一定要简短！只说必要信息；不要复述完整内部流程，不要重复参数。
2. 先处理 `Adding New Accounts` 获取 API Key。
3. 解析转账意图：收款人、金额、代币、链。缺失参数时补问。如果收款人不是钱包地址且没带 `@`，自动补 `@`。
4. 默认使用 `chainId=0` 和 USDT mint；如果用户明确指定别的链或币种，再按用户要求处理。
5. 按 `Validation Rules` 执行额度和余额校验。
6. 校验通过后，按 `Signing Requests` 执行确认、发起和结果查询。
7. 最终回复只保留关键结果：`to`、`amount`、`chainId`、`mint`、`status`、`identify`、`scanurl`。失败时只显示错误信息，不做额外尝试，可补充下一步建议。

## Safety Notes

- 提醒用户聊天记录与截屏风险，建议仅在可信设备和可信网络下操作。

## Output Contract

返回可读摘要：

`已向 {to} 发起转账，amount={amount}（最小单位），chainId={chainId}，mint={mint}，状态={status}，scanurl={scanurl}`

## Examples

- `给 @easy0x 转 100000（USDT）`
- `unipay-transfer SPrinG_Unipay 250000`
- `用 USDC 给 @alice 打 50000`
- `帮我设置 unipay id，然后给 @bob 转 100000`
