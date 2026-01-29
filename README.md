# Blueshift Vault

一个基于 Solana 区块链的轻量级 Vault（金库）程序，使用 [Pinocchio](https://github.com/febo/pinocchio) 框架构建。

## 功能概述

该程序实现了简单的存取款功能：

- **Deposit（存款）**：用户可以将 SOL 存入由 PDA（程序派生地址）控制的 Vault 账户
- **Withdraw（取款）**：用户可以从自己的 Vault 账户中取出全部 SOL

## 技术特点

- 使用 `#![no_std]` 构建，无标准库依赖，程序体积更小
- 基于 Pinocchio 框架，提供高效的 Solana 程序开发体验
- Vault 账户使用 PDA 机制，种子为 `["vault", owner_pubkey]`

## 指令说明

| 指令 | 标识符 | 数据格式 | 说明 |
|------|--------|----------|------|
| Deposit | 0 | u64 (lamports) | 存入指定数量的 lamports |
| Withdraw | 1 | 无 | 取出 Vault 中的全部余额 |

## 账户结构

两个指令都需要以下账户：

1. `owner` - 用户账户（签名者）
2. `vault` - Vault PDA 账户
3. `system_program` - System Program

## 构建

```bash
cargo build-sbf
```

## 依赖

- `pinocchio` - Solana 程序开发框架
- `pinocchio-system` - System Program CPI 支持

## License

MIT

