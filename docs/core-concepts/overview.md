---
title: Protocol Overview
sidebar_position: 1
---

# Protocol Architecture

This section describes the technical architecture and underlying workflow of the AI Hedge protocol.

---

## Core Smart Contracts

The AI Hedge protocol is implemented as a set of EVM-compatible smart contracts built upon the ERC-4626 tokenized vault standard:

* **Protocol Registry**: Tracks all active yield vaults, asset registries, curators, and historical performance metrics.
* **Yield Vault Layer (ERC-4626)**: Standardized multi-strategy vault templates managing user deposits, share accounting, limits, and strategy queues.
* **Strategy Execution Layer & Adaptors**: Standardized execution adapters that deploy and withdraw capital directly across:
  * **In-House Strategies & Risk Management**: Proprietary algorithmic market making, quantitative capital routing, dynamic hedging, and in-house automated risk management guardrails.
  * **Integrated DeFi Protocols**: Standardized adapters connecting to leading verified money markets and liquidity pools (e.g., Aave, Morpho, Uniswap V3, Fluid, Yearn).

---

## Rebalancing Workflow

The automated yield routing works in a continuous three-step cycle:

```mermaid
graph LR
    A[State Observation] --> B[Strategy Generation]
    B --> C[On-Chain Execution]
    C --> A
```

1. **State Observation**: Off-chain agents query blockchain parameters including liquidity pool APYs, lending demand rates, historical yields, and gas cost structures.
2. **Strategy Generation**: The AI engine processes the observed state to compute optimal weight allocations across in-house and external strategies under strict risk guardrails.
3. **On-Chain Execution**: The calculated allocation is submitted to the vault manager or execution contract to adjust strategy deposits, rebalance liquidity, and auto-compound rewards.

---

## Fee Architecture

AI Hedge implements a transparent, performance-aligned fee structure:

- **Management Fee (0%)**: 0% recurring AUM fee. 100% of deposited assets remain actively deployed earning returns.
- **Vault Performance Fee (10%)**: A 10% performance fee is deducted strictly from net realized yield upon strategy harvest executions (`report()`). Zero fees are charged at the strategy level; zero yield generated results in zero fees charged.

:::info[Fee Parameters Note]
Fee parameters described above represent standard baseline configurations and are **subject to change**. Always check the live vault interface for the active fee rate of each individual vault.
:::
