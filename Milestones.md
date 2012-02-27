Developers should refer to the [Design Notes](https://github.com/timmolter/XChange/wiki/Design-Notes) page for implementation details.

## Terms of reference
* MH denotes a "must have" requirement without which the library is useless.
* CH denotes a "could have" requirement without which the library is limited, but still workable for the majority of clients.
* Milestone denotes a collection of requirements that make up a release candidate.
* Data Transfer Object (DTO) for carrying state through the system
* Data Access Object (DAO) wraps DTOs to communicate with remote data 

## Milestone 1 (v1.0.0)
* MH Support for Exchange against MtGox Bitcoin exchange (implies support for ExchangeSpecification)
* MH Support for MarketDataService (blocking) for MtGox market data

## Milestone 2 (v1.1.0)
* MH Support for TradingService (blocking) for managing trade orders securely with MtGox (buy, sell, cancel etc)
* CH Support for FundingService (blocking) for managing fund transfers securely with MtGox (limited deposit, full withdrawal)

## Milestone 3 (v1.2.0)
* MH Support for StreamingMarketDataService for MtGox market data (implies support for streaming infrastructure, Message etc)
* CH Support for managing multiple exchanges to arbitrage best buy/sell prices for merchants/traders
