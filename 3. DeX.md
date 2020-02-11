<!-- TOC -->

- [1. Overview](#1-overview)
- [2. Guide](#2-guide)
  - [2.1. Via Polkadot UI](#21-via-polkadot-ui)
    - [2.1.1. Check Exchange Rate](#211-check-exchange-rate)
    - [2.1.2. Swap](#212-swap)

<!-- /TOC -->

# 1. Overview
The Acala DeX protocol is inspired by Uniswap, but built as a runtime module as part of the Acala Substrate chain to serve the aUSD community. Each liquidity pool contains a balance of two tokens, and the exchange rate is simply the amount of one token divides that of the other. Users enjoys instant token swap without the need for an order book, whereas liquidity provider could supply liquidity of the two tokens in a pool to earn a fee.

# 2. Guide
1. Check Exchange Rate
2. Swap Tokens
3. Become a Liquidity Provider (coming soon)

## 2.1. Via Polkadot UI

### 2.1.1. Check Exchange Rate
![exchange rate](./image/dex_liquiditypool.png)
Use `Chain state` -> `dex` -> `liquidityPool` to check the amount of aUSD and the amount of selected token in the pool
Convert the hex value to number. 
* number of DOT tokens `0x00000000000000003d055121747a4273` as `4397009815327097459`
* number of aUSD tokens `0x000000000000003babfb8f48dfeed58e` as `1100750556691660985742`
* exchange rate (DOT to aUSD) = number of aUSD tokens / number of DOT tokens = 250

### 2.1.2. Swap
![swap](./image/dex_swap.png)
Use `Extrinsics` -> `dex` -> `swapCurrency` to swap tokens.
* `Supply` is the token you pay
* `Target` is the token you want to buy, target price also covers for slippage 