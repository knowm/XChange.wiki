Developers should refer to the [Design Notes](https://github.com/timmolter/XChange/wiki/Design-Notes) page for implementation details.

## Terms of reference
* MH denotes a "must have" requirement without which the library is useless.
* CH denotes a "could have" requirement without which the library is limited, but still workable for the majority of clients.
* Milestone denotes a collection of requirements that make up a release candidate.

## Milestone 1 (v1.0.1) (released May 28, 2012)
* MH Core API
* MH Polling API
* MH Support for MtGox Bitcoin Exchange (public) polling market data (ticker, depth, trades, etc.)
* MH Support for MtGox Bitcoin Exchange (private) polling trade data (account info, market order, limit order, cancel order open orders, etc.)

## Milestone 2 (v1.1.0) (released August 26, 2012)
* MH Streaming API
* MH Support for MtGox Bitcoin Exchange (public) streaming market (ticker)

## Milestone 2 (v1.2.0)
* MH Support for MtGox Bitcoin Exchange (public) streaming market (depth, trades, etc.)
* MH Support for MtGox Bitcoin Exchange (private) streaming  trade data (account info, market order, limit order, cancel order open orders, etc.)
* CH Support for Intersango Bitcoin Exchange (public) polling/streaming market data (ticker, depth, trades, etc.)
* CH Support for Intersango Bitcoin Exchange (private) polling/streaming trade data (account info, market order, limit order, cancel order open orders, etc.)
* MH Support for Interactive Brokers Bitcoin Exchange (public/private) polling/streaming market 
* ???