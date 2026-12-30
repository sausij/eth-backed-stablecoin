# ETH-backed stablecoin

An ERC-20 token designed to hold a value of £1, backed by Ether. I built it for my final year university project in 2021, including the smart contracts, a price oracle and a React frontend.

The full write-up is in [Dissertation.pdf](Dissertation.pdf).

## How the peg works

The system uses two tokens:

- **ST (StableToken)** targets £1. Users mint it by depositing ETH and burn it to redeem ETH at the oracle price, minus fees.
- **BT (BackingToken)** absorbs ETH price movements. Its holders supply the extra collateral, and its price follows the vault's surplus, with a £0.50 floor.

| Mechanism | Rule |
|---|---|
| BT withdrawals | Blocked if they would take collateral to 120% or below |
| ST redemptions | Blocked if they would take collateral below 100% |
| Fees below 120% collateral | Minting costs more (0.6%, up from 0.2%) and burning costs less (0.5%, down from 1.5%) |
| ST to BT swaps | Free below 120%, to encourage recapitalisation |

**Price oracle:** three feeds (CoinGecko, Coinbase and CoinAPI) each submit an ETH/GBP price, and the contract uses the median.

## Repository

| Folder | Contents |
|---|---|
| `Smart-Contracts` | Solidity contracts: `ST`, `BT`, `Oracle`, and `SIMP`, an earlier owner-minted token |
| `Oracle-Server` | Node.js service that submits prices |
| `Demo-Final` | React frontend for the final system |
| `Demo-Base` | Demo of the earlier `SIMP` token |

## Status

This is an unaudited academic prototype, so don't use it with real funds. It ran on the Ropsten testnet, which has since shut down. Running it again means deploying the contracts to another network and updating the addresses and keys in the apps.
