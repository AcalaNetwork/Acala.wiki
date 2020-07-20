<!-- TOC -->

- [Cross-chain DeFi with Acala](#cross-chain-defi-with-acala)
- [Laminar](#laminar)
- [Ren](#ren)
- [Mandala Test Network](#mandala-test-network)
  - [Use aUSD on Laminar chain](#use-ausd-on-laminar-chain)
  - [Mint renBTC](#mint-renbtc)

<!-- /TOC -->

# Cross-chain DeFi with Acala
Acala is the DeFi shard aka the finance hub on Polkadot's multi-chain universe. It provides a suite of financial primitives including multi-collateralized stablecoin, trustless staking derivative and a decentralized exchange. These primitives are offered via Acala's DApp directly to the end-users, and also as SDKs for more DApps to be built upon. We foresee a more interconnected, autonomous, more sophisticated, cross-blockchain finance ecosystem at the crust of being fostered. 

Here we will feature projects collaborating and experimenting with Acala.

# Laminar
Laminar Chain is a specialist high performance synthetic asset and margin trading chain based-on Substrate. It will use Acala Dollar (ticker: aUSD) as its base trading currency, to mint synthetic stablecoins such as EUR and JPY. It also introduces a variety of trading instruments including leveraged trading of forex pairs, gold, stocks, and synthetic crypto pairs BTCUSD and ETHUSD. Value transfer (at this stage aUSD) will implement [a token standard](https://github.com/w3f/PSPs/pull/3) accepted by the community.

# Ren
Ren is a reputable inter-blockchain asset bridge, currently bringing BTC, BCH and ZEC to fuel Ethereum DeFi use cases. Ren [builds with Acala](./U.-Build-with-Acala) by deploying its [RenVM bridge module](https://github.com/AcalaNetwork/Acala/tree/master/ecosystem-modules/ren/renvm-bridge) on the Acala network. The BTC gateway is provided by RenVM, while minting and burning of renBTC on Acala is provided by this gateway module. A couple of upfront benefits that Ren users would enjoy are as follows:
1. a brand new account with only freshly minted renBTC, can perform any transactions on Acala without needing a fee token. Thanks to Acala's FlexiFee feature, tokens like renBTC is integrated natively as one of the default fee tokens alongside with aUSD and DOT. 
2. to promote the usage of renBTC on Acala and wider Polkadot ecosystem, fees of minting renBTC can be waived without compromising security

Ren is a good example for DeFi projects considering gaining access to Polkadot's multi-chain ecosystem, and leveraging Acala's customized/optimized finance platform, without upfront economic and technical burdens for building a separate blockchain (or so called parachain).

# Mandala Test Network

## Use aUSD on Laminar chain

## Mint renBTC