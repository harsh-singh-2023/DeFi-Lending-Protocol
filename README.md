# 💰 DeFi Lending Protocol

> **Decentralised Collateralised Lending Platform with Real-Time Risk Engine — Aave-Inspired**

[![Solidity](https://img.shields.io/badge/Solidity-0.8.19-363636?style=flat&logo=solidity)](https://soliditylang.org/)
[![Polygon](https://img.shields.io/badge/Network-Polygon_Amoy_Testnet-8247E5?style=flat&logo=polygon)](https://polygon.technology/)
[![Chainlink](https://img.shields.io/badge/Oracles-Chainlink-375BD2?style=flat&logo=chainlink)](https://chain.link/)
[![React](https://img.shields.io/badge/Frontend-React.js-61DAFB?style=flat&logo=react)](https://reactjs.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat)](LICENSE)
[![Status](https://img.shields.io/badge/Status-In_Development-orange?style=flat)]()

---

## 📌 What Is This?

A fully on-chain collateralised lending protocol where users can:

- **Deposit** crypto assets as collateral
- **Borrow** against that collateral (up to 75% LTV)
- **Earn yield** on deposited assets from borrower interest
- **Get liquidated** automatically if collateral ratio drops below threshold

The key differentiator from toy DeFi projects: a **real-time risk engine** powered by Chainlink price feed oracles that continuously monitors every position's health factor and triggers automated liquidations — the exact mechanism that keeps protocols like Aave and Compound solvent.

---

## 🏗️ Protocol Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER LAYER                               │
│                                                                 │
│   ┌─────────────┐    ┌──────────────┐    ┌──────────────────┐  │
│   │  Depositor  │    │   Borrower   │    │   Liquidator     │  │
│   │             │    │              │    │  (bot / anyone)  │  │
│   │ Deposits    │    │ Posts        │    │                  │  │
│   │ collateral  │    │ collateral   │    │ Monitors unhealthy│ │
│   │ Earns APY   │    │ Borrows      │    │ positions        │  │
│   └──────┬──────┘    └──────┬───────┘    └────────┬─────────┘  │
└──────────┼─────────────────┼────────────────────── ┼───────────┘
           │                 │                        │
           └─────────────────┼────────────────────────┘
                             │  ethers.js / MetaMask
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    SMART CONTRACT LAYER                          │
│                                                                 │
│  ┌──────────────────┐    ┌─────────────────────────────────┐   │
│  │  LendingPool.sol │    │       RiskEngine.sol            │   │
│  │                  │    │                                 │   │
│  │  deposit()       │    │  healthFactor(user) → uint256   │   │
│  │  borrow()        │◄───┤  isLiquidatable(user) → bool    │   │
│  │  repay()         │    │  maxBorrow(user) → uint256      │   │
│  │  withdraw()      │    │  collateralValue(user) → uint   │   │
│  │  liquidate()     │    └──────────────┬──────────────────┘   │
│  └──────────────────┘                   │                      │
│                                         │ price queries         │
│  ┌──────────────────┐                   ▼                      │
│  │   DefiToken.sol  │    ┌─────────────────────────────────┐   │
│  │  (dToken - yield │    │    Chainlink Price Feed         │   │
│  │   bearing token) │    │    AggregatorV3Interface        │   │
│  └──────────────────┘    │                                 │   │
│                          │  ETH/USD · MATIC/USD · BTC/USD  │   │
│                          └─────────────────────────────────┘   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   FRONTEND DASHBOARD (React.js)                  │
│                                                                 │
│  ┌───────────────────┐   ┌─────────────────┐  ┌─────────────┐  │
│  │  My Position      │   │  Market Overview │  │  Liquidation│  │
│  │                   │   │                 │  │  Watchlist  │  │
│  │  Collateral: 1 ETH│   │  Total TVL      │  │             │  │
│  │  Borrowed: 900 DAI│   │  Utilisation %  │  │  Unhealthy  │  │
│  │  Health: 1.42 ⚠️  │   │  APY (supply)   │  │  positions  │  │
│  │  LTV: 67%         │   │  APR (borrow)   │  │  live feed  │  │
│  └───────────────────┘   └─────────────────┘  └─────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📐 Core Protocol Math

### Health Factor
The single number that determines if a position is safe:

```
                  Collateral Value (USD) × Liquidation Threshold
Health Factor =  ─────────────────────────────────────────────────
                              Total Borrowed (USD)

Health Factor > 1.0  →  SAFE
Health Factor = 1.0  →  LIQUIDATION THRESHOLD
Health Factor < 1.0  →  LIQUIDATABLE (anyone can liquidate)
```

### Loan-to-Value (LTV)
```
Max Borrow = Collateral Value × LTV Ratio (75%)

Example:
  Deposit 1 ETH @ $3,000  →  Collateral Value = $3,000
  Max Borrow              =  $3,000 × 0.75 = $2,250
```

### Liquidation Bonus
```
Liquidator receives: Repaid Debt Value × (1 + Liquidation Bonus)
Default Bonus: 10%

Example:
  Liquidator repays $1,000 of borrower's debt
  Liquidator receives: $1,100 worth of collateral
  Protocol keeps: 0% (fully incentive-driven)
```

### Interest Rate Model
```
Utilisation Rate (U) = Total Borrowed / Total Deposited

If U < Optimal (80%):
    Borrow APR = Base Rate + (U / Optimal) × Slope1

If U ≥ Optimal:
    Borrow APR = Base Rate + Slope1 + ((U - Optimal) / (1 - Optimal)) × Slope2
```

---

## 🔄 Liquidation Flow

```
EVERY BLOCK (or triggered by keeper bot)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. Chainlink oracle updates ETH/USD price
        │
        ▼
2. RiskEngine recalculates all position health factors
        │
        ├── Health Factor > 1.0  →  SAFE, continue
        │
        └── Health Factor < 1.0  →  LIQUIDATABLE
                │
                ▼
3. Liquidation event emitted on-chain
        │
        ▼
4. Liquidator (bot or user) calls liquidate(borrower, amount)
        │
        ├── Liquidator sends repayment token
        ├── Protocol transfers collateral + 10% bonus to liquidator
        └── Borrower's debt reduced, health factor restored
```

---

## 📁 Repository Structure

```
defi-lending-protocol/
│
├── contracts/
│   ├── LendingPool.sol           # Core: deposit, borrow, repay, liquidate
│   ├── RiskEngine.sol            # Health factor + liquidation logic
│   ├── DefiToken.sol             # dToken (yield-bearing receipt token)
│   ├── InterestRateModel.sol     # Dynamic APR calculation
│   └── interfaces/
│       ├── ILendingPool.sol
│       └── AggregatorV3Interface.sol  # Chainlink interface
│
├── scripts/
│   ├── deploy.js                 # Deploy all contracts
│   └── mock-oracle.js            # Local price feed for testing
│
├── test/
│   ├── LendingPool.test.js       # Core function tests
│   ├── RiskEngine.test.js        # Health factor edge cases
│   ├── liquidation.test.js       # End-to-end liquidation scenarios
│   └── interest.test.js          # Interest accrual tests
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── components/
│   │   │   ├── PositionCard.jsx      # User's health factor display
│   │   │   ├── MarketTable.jsx       # All markets + APY/APR
│   │   │   ├── DepositModal.jsx
│   │   │   ├── BorrowModal.jsx
│   │   │   └── LiquidationFeed.jsx   # Live unhealthy positions
│   │   ├── hooks/
│   │   │   ├── useContract.js        # ethers.js contract hooks
│   │   │   ├── useHealthFactor.js    # Real-time HF polling
│   │   │   └── usePriceFeed.js       # Chainlink price display
│   │   └── lib/
│   │       └── contracts.js          # ABI + address config
│   └── package.json
│
├── hardhat.config.js
├── .env.example
└── README.md
```

---

## 🧪 Smart Contract Snippet

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "@chainlink/contracts/src/v0.8/interfaces/AggregatorV3Interface.sol";

contract RiskEngine {

    uint256 public constant LIQUIDATION_THRESHOLD = 75; // 75%
    uint256 public constant LIQUIDATION_BONUS = 10;     // 10%
    uint256 public constant PRECISION = 1e18;

    AggregatorV3Interface public priceFeed;

    constructor(address _priceFeed) {
        priceFeed = AggregatorV3Interface(_priceFeed);
    }

    function getLatestPrice() public view returns (uint256) {
        (, int256 price,,,) = priceFeed.latestRoundData();
        return uint256(price); // 8 decimals (Chainlink standard)
    }

    function healthFactor(
        uint256 collateralAmount,   // in wei
        uint256 borrowedAmount      // in USD (18 decimals)
    ) public view returns (uint256) {
        if (borrowedAmount == 0) return type(uint256).max;

        uint256 collateralUSD = (collateralAmount * getLatestPrice()) / 1e8;
        uint256 adjustedCollateral = (collateralUSD * LIQUIDATION_THRESHOLD) / 100;

        return (adjustedCollateral * PRECISION) / borrowedAmount;
    }

    function isLiquidatable(
        uint256 collateralAmount,
        uint256 borrowedAmount
    ) external view returns (bool) {
        return healthFactor(collateralAmount, borrowedAmount) < PRECISION;
    }
}
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/harsh-singh-2023/defi-lending-protocol.git
cd defi-lending-protocol
npm install
```

### Local Testing (with mock price feed)
```bash
npx hardhat node                          # Start local Hardhat node
npx hardhat run scripts/deploy.js --network localhost
npx hardhat test
```

### Deploy to Polygon Amoy Testnet
```bash
cp .env.example .env
# Add PRIVATE_KEY and POLYGON_AMOY_RPC
npx hardhat run scripts/deploy.js --network amoy
```

### Run Frontend
```bash
cd frontend && npm install && npm start
# Visit http://localhost:3000
# Connect MetaMask to Polygon Amoy
```

---

## 📊 Test Coverage

| Contract | Tests | Coverage |
|---|---|---|
| LendingPool.sol | 18 | — |
| RiskEngine.sol | 12 | — |
| Liquidation flows | 8 | — |
| Interest model | 6 | — |

---

## 🗺️ Roadmap

- [x] Protocol architecture + math design
- [x] RiskEngine + health factor logic
- [ ] LendingPool core functions
- [ ] Chainlink oracle integration
- [ ] Interest rate model
- [ ] Full test suite (Hardhat)
- [ ] React.js frontend dashboard
- [ ] Polygon Amoy testnet deployment
- [ ] Liquidation keeper bot

---

## 👤 Author

**Harsh Singh** — VIT Vellore, B.Tech CSE (Blockchain Technology)
[LinkedIn](https://linkedin.com/in/harsh-singh-unique/)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
