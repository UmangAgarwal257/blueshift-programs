# Blueshift Anchor Vault

This project implements a simple Solana vault program using [Anchor](https://book.anchor-lang.com/), as demonstrated in the [Blueshift Anchor Vault course](https://learn.blueshift.gg/en/courses/anchor-vault/lesson).

## Overview

The vault program allows users to:

- **Deposit** SOL into a vault account (PDA) derived from their wallet.
- **Withdraw** all SOL from their vault back to their wallet.

The vault is a [Program Derived Address (PDA)](https://book.anchor-lang.com/chapter_3/addresses.html#program-derived-addresses-pdas) unique to each user.

## Program Structure

- **deposit**: Transfers SOL from the user's wallet to their vault PDA. Fails if the vault already exists or the deposit is below rent-exempt minimum.
- **withdraw**: Transfers all SOL from the user's vault PDA back to their wallet. Uses the PDA as the signer.

See [`programs/blueshift_anchor_vault/src/lib.rs`](programs/blueshift_anchor_vault/src/lib.rs) for implementation.

## Accounts

- `signer`: The user interacting with the vault.
- `vault`: The user's vault PDA (`seeds = [b"vault", signer.key().as_ref()]`).
- `system_program`: The Solana system program.

## Error Codes

- `VaultAlreadyExists`: The vault account already has a balance.
- `InvalidAmount`: The deposit amount is less than the rent-exempt minimum.

## Usage

### Build

```sh
anchor build
```

### Test

```sh
anchor test
```

### Deploy

```sh
anchor deploy
```

### Example Test

See [`tests/blueshift_anchor_vault.ts`](tests/blueshift_anchor_vault.ts) for a sample test using the Anchor framework.

## Resources

- [Blueshift Anchor Vault Course](https://learn.blueshift.gg/en/courses/anchor-vault/lesson)
- [Anchor Book](https://book.anchor-lang.com/)
- [Solana Docs](https://docs.solana.com/)

---

Created with [Anchor](https://book.anchor-lang.com/) for educational purposes.
