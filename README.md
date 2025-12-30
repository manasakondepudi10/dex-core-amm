# DEX — AMM Exchange 

## Overview

ConstantFlow DEX is a simplified decentralized exchange built on the Automated Market Maker (AMM) model.  
Users can provide liquidity and swap between two ERC-20 tokens directly through a smart-contract liquidity pool, without order books or centralized intermediaries.

This project is designed to be **mathematically accurate, secure, gas-efficient, and thoroughly tested** for reliability.

---

## Core Functionalities

- Liquidity pool deployment and reserve management
- Initial liquidity deposit with LP share calculation
- Additional liquidity deposits with ratio enforcement
- Liquidity withdrawal proportional to LP ownership
- Token swaps using the constant product invariant
- 0.25% swap fee retained in the pool to compound LP value
- On-contract price and reserve tracking
- Mock ERC-20 tokens for testing environments
- Dockerized local blockchain and execution setup
- 30+ automated test cases with 85%+ code coverage
- Events emitted for all critical state-changing actions

---

## Project Structure

### Smart Contracts

| Contract | Description |
|---------|-------------|
| **ConstantFlowDEX.sol** | Implements liquidity deposits, swaps, pricing, and fee retention |
| **TestToken.sol** | ERC-20 mock token contract with minting support for test simulations |

### Design Principles

- LP positions are **tracked internally** to reduce deployment complexity
- Solidity `^0.8.x` ensures **native overflow and underflow safety**
- Reserves are **stored explicitly** to avoid expensive balance queries
- Fees remain in the pool to **increase LP token value over time**
- State updates happen before token transfers for reentrancy safety

---

## Mathematical Model

### AMM Pricing Invariant
```
reserveA * reserveB = k
```

- This invariant always holds before and after swaps
- `k` increases slightly over time due to fee retention

---

### Swap Output Calculation (Fee-Adjusted Pricing)

```
feeAdjustedInput = inputAmount * 998
swapNumerator = feeAdjustedInput * reserveOut
swapDenominator = reserveIn * 1000 + feeAdjustedInput
tokensReceived = swapNumerator / swapDenominator
```

- 99.8% of swap input used for pricing
- 0.2% retained in pool to compound LP value
- LPs earn fees passively through pool growth

---

### Liquidity Share Minting

**Initial Liquidity Provider**
```
lpMint = sqrt(amountA * amountB)
```
---

**Additional Liquidity Providers**
```
lpMint = (amountA * totalLP) / reserveA
```

- Must maintain the current pool token ratio

---

### Liquidity Withdrawal
```
amountAOut = (lpBurn * reserveA) / totalLP
amountBOut = (lpBurn * reserveB) / totalLP
```

- Withdrawn assets include fee-compounded LP value automatically

---

## Local Setup Guide

### Clone the Repository

```
git clone https://github.com/manasakondepudi10/dex-core-amm
cd dex-core-amm
```

---

### Start Local Chain & App (Docker)
```
docker compose up -d
```

---

### Compile Contracts
```
docker compose exec app npm run build:contracts
```

---

### Run Tests
```
docker compose exec app npm test
```

---

### Run Coverage
```
docker compose exec app npm run coverage
```
- Coverage target: 85% or higher

---

### Stop Local Environment
```
docker compose down
```

---

## Running Without Docker
```
npm install
npm run build:contracts
npm test
npm run coverage
```

---

### Deployment
Deployment script is available at:
```
scripts/launch.js
```
#### Deploy locally using:
```
npm run deploy:local
```

---

## System Constraints (Intentional)
- Supports only one token pair
- No slippage protection inputs
- No swap deadline enforcement
- No multi-hop routing
- No flash swaps or instant pool loans
These constraints keep the model minimal, auditable, and predictable.

---

## Security Measures
- Native arithmetic safety (Solidity 0.8+)
- Input validation with reverts
- AMM invariant strictly preserved
- State updated before transfers
- No admin-controlled withdrawal paths
- No balance polling dependency
- Internal liquidity accounting

---

## Verification Summary
The following commands were validated successfully:
```
docker compose exec app npm run build:contracts
docker compose exec app npm test
docker compose exec app npm run coverage
```

### Results
- Contracts compile successfully
- 30+ test cases pass
- Coverage ≥ 85%
- Docker build and local chain run smoothly
- AMM math model verified
- Pool invariants preserved reliably

---

## Summary
ConstantFlow DEX provides a clear and reliable implementation of an AMM-based token exchange model.
Liquidity providers benefit through fee compounding inside the pool, and swaps always preserve the `x * y = k` pricing invariant.
The design stays minimal to support learning, verification, and auditing with predictable state behavior.