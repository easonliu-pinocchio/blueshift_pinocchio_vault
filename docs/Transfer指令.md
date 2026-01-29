这个项目中的 `Transfer` 来自 `pinocchio_system` 库，用于在 Solana 账户之间转移 SOL（lamports）。

## Transfer 的两种调用方式

### 1. 普通调用 - `invoke()`

在 `deposit.rs` 中使用：

```rust
Transfer {
    from: owner,    // 发送方（必须是签名者）
    to: vault,      // 接收方
    lamports: amount,
}
.invoke()?;
```

这是标准的 CPI 调用，要求 `from` 账户必须是交易的签名者。

### 2. PDA 签名调用 - `invoke_signed()`

在 `withdraw.rs` 中使用：

```rust
// 构建 PDA 签名种子
let bump_binding = [bump];
let seeds = [
    Seed::from(b"vault"),
    Seed::from(owner.address().as_ref()),
    Seed::from(&bump_binding),
];
let signers = [Signer::from(&seeds)];

Transfer {
    from: vault,    // PDA 账户
    to: owner,
    lamports: vault.lamports(),
}
.invoke_signed(&signers)?;
```

当 `from` 是 PDA 时，程序无法直接签名，需要通过 `invoke_signed` 提供派生种子，让 Solana 运行时验证 PDA 的合法性并"代签"。

## 核心区别

| 场景 | 方法 | 签名来源 |
|------|------|----------|
| 用户转账给 Vault | `invoke()` | 用户钱包签名 |
| Vault 转账给用户 | `invoke_signed()` | 程序通过种子证明 PDA 所有权 |

这就是 Solana 程序中常见的"存款用 invoke，取款用 invoke_signed"模式。

