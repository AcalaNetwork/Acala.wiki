

# Module Overview

## accounts
[TODO]

## airdrop
[TODO]

## [auction_manager](https://github.com/AcalaNetwork/Acala/tree/master/modules/auction_manager)
`auction_manager` module starts and manages various types of auctions - `surplus auction` when accrued interests exceeds certain limit, `debt auction` when unpaid debt from liquidated positions exceeds certain limit, and `collateral auction` when a position is being liquidated. 

Generally all three types of auctions follow similar formats except `debt auction` has a preset auction end time while the other two are open ended:
- new bid price needs to be >= `old bid` + `target price` * `minimum increment` (`minimum increment` as percentage) e.g. old bid = $5, target price = $100, min. increment = 5%, then new bid price needs to be >= $10
- if bid price exceeds `target price`, a reverse auction starts
- if no more new bids, the auction will last till `the last bid time` + `AuctionTimeToClose` (in block number)
- if the auction goes on, and exceeds the `AuctionDurationSoftCap` (also in block number), then every new bid's `AuctionTimeToClose` will be halved, `minimum increment` doubled to speed up the auction

## cdp_engine

## cdp_treasury

## dex

## emergency_shutdown

## honzon

## loans

## primitives

