# Blueshift Pinocchio Escrow

This project implements a decentralized token escrow program using the Pinocchio framework.

## Overview

The escrow program enables secure peer-to-peer token swaps by acting as a trusted intermediary. Users can:

- **Make** an escrow offer by depositing Token A and specifying how much Token B they want in return
- **Take** an escrow offer by providing the requested Token B amount and receiving Token A
- **Refund** their escrow to cancel the offer and retrieve their deposited tokens

The escrow uses Program Derived Addresses (PDAs) for secure, trustless token custody.

## Program Structure

- **make**: Creates an escrow PDA, deposits Token A into a vault, and sets exchange terms
- **take**: Completes the token swap by transferring Token B to the maker and Token A to the taker
- **refund**: Cancels the escrow and returns Token A to the original maker

See `src/` for implementation details.

## Key Features

### Token Interface Support

- Compatible with both SPL Token and Token-2022 programs
- Uses Pinocchio's token interfaces for broad compatibility
- Supports all token extensions and features

### Secure Architecture

- PDA-based escrow accounts prevent unauthorized access
- Associated Token Accounts (ATAs) for standardized token storage
- Comprehensive account validation using Pinocchio helpers

### Rent Optimization

- Automatic account closure to reclaim rent
- Rent-exempt minimum validation
- Efficient space allocation

## Accounts

### Make Instruction

- `maker`: The user creating the escrow offer
- `escrow`: PDA storing escrow state (`seeds = [b"escrow", maker.key(), seed]`)
- `vault`: ATA holding the deposited Token A
- `mint_a`: Token being offered
- `mint_b`: Token being requested
- `maker_ata_a`: Maker's Token A account

### Take Instruction

- `taker`: The user accepting the escrow offer
- `maker`: The original escrow creator
- `escrow`: The escrow PDA (closed after execution)
- `vault`: Token A vault (closed after execution)
- `taker_ata_a`: Taker's Token A account
- `taker_ata_b`: Taker's Token B account
- `maker_ata_b`: Maker's Token B account

### Refund Instruction

- `maker`: The escrow creator requesting refund
- `escrow`: The escrow PDA (closed after refund)
- `vault`: Token A vault (closed after refund)
- `maker_ata_a`: Maker's Token A account

## Error Codes

- `InvalidAmount`: Deposit or exchange amount is zero
- `InvalidOwner`: Account owner mismatch
- `InvalidAddress`: Address mismatch (e.g., PDA derivation)
- `InvalidAccountData`: Account data is not as expected
- `NotSigner`: Required signer missing

## State Structure

```rust
pub struct Escrow {
    pub seed: u64,        // Random seed for PDA derivation
    pub maker: Pubkey,    // Escrow creator
    pub mint_a: Pubkey,   // Token being offered
    pub mint_b: Pubkey,   // Token being requested
    pub receive: u64,     // Amount of Token B required
    pub bump: [u8; 1],    // PDA bump seed
}
```

## Usage

### Build

```
cargo build-spf
```

### Test

```
cargo test-spf
```

### Deploy

Follow your deployment workflow for Pinocchio-based programs.

## Learn More

Visit the [Blueshift Pinocchio Escrow Challenge](https://learn.blueshift.gg/en/challenges/pinocchio-escrow) to learn how to build this program step by step, including:

- PDA derivation and security
- Token interface implementation
- Cross-program invocations (CPI)
- Account validation strategies
- Testing with the Pinocchio framework
