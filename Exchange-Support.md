Here is a table showing a list of exchanges and where we are in terms of supporting them. Where possible there is a listing to show when we expect to support them in terms of milestones.

## Key
Symbol | Description 
------------- | ------------- 
Y | Full support in the current release
P (N) | Planned for milestone N (see [milestones](https://github.com/timmolter/XChange/wiki/Milestones))
N | No support in place or planned (could be technical difficulty or workload)
X | No support due to exchange limitations

## Exchanges (Polling API)
Exchange | Type | Market Data | Trading  | Account | Notes
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Mt Gox](https://mtgox.com) | Bitcoin | Y  | Y | Y  
[Canadian Virtex](https://www.cavirtex.com/) | Bitcoin | Y | N | N  
[BTC-E](https://btc-e.com/) | Bitcoin, altcoins | Y | Y | Y 
[Bitstamp](https://www.bitstamp.net/) | Bitcoin | Y | Y | Y  
[CampBX](https://campbx.com/) | Bitcoin | Y | Y | Y  
[Bitcurex](https://eur.bitcurex.com/) | Bitcoin | Y | N | N  
[BTCChina](https://btcchina.com/) | Bitcoin | Y | Y | Y  
[Kraken](https://www.kraken.com/) | Bitcoin | Y | Y | Y  
[Bitfinex](https://bitfinex.com.com/) | BTC, LTC | P(10) | P(10) | P(10) | missing market data unit tests
[Justcoin](https://justcoin.com/en/) | BTC, LTC | P(10) | P(10) | P(10)   
[Cryptsy](https://www.cryptsy.com/) | Bitcoin, altcoins | P(10) | P(10) | P(10)   
[CryptoTrade](https://crypto-trade.com/) | Bitcoin, altcoins | P(10) | P(10) | P(10) | missing demos, unit tests
[Vircurex](https://vircurex.com/) | Bitcoin, altcoins | P(10) | P(10) | P(10) | missing demos, unit tests
[Bter](https://bter.com/) | Bitcoin, altcoins | P(10) | P(10) | P(10) | missing demos, unit tests   
[cex.io](https://cex.io/) | Bitcoin, altcoins | P(10) | P(10) | P(10) | missing demos, unit tests
[coinbase](https://coinbase.com) | Bitcoin | P(10) | P(10) | P(10) |

## Exchanges (Streaming API)
Exchange | Type | Market Data (Streaming) | Trading (Streaming) | Account (Streaming) 
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Mt Gox](https://mtgox.com) | Bitcoin | Y  | Y | Y  

## Data Providers
Provider | Type | Implemented?  
------------- | ------------- | ------------- 
[Open Exchange Rates](http://openexchangerates.org/) | Fiat Exchange Rates | Y 
[Bitcoin Charts](http://bitcoincharts.com/) | Bitcoin Exchange Rates | Y 
[Blockchain](http://blockchain.info/) | Bitcoin BlockChain Info | Y 
[Bitcoinium Web Service](http://bitcoinium.com/) | Bitcoin Exchange Marketdata | P(10) 
[Bitcoin Average](http://bitcoinaverage.com/) | Bitcoin Exchange Marketdata | P(10) 

## Brokers
Broker | Type | Polling market data | Trading | Fund transfer 
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Interactive Brokers](https://interactivebrokers.com) | Stocks • Options • Futures • Forex • Bonds | P(?) | P(?) | N  
[Bloomberg](http://www.openbloomberg.com/open-api/) | Stocks • Options • Futures • Forex • Bonds | P(?) | P(?) | N  

## Potential Candidates

### bitcoin.de
They don't seem to provide any kind of REST api. Since they don't hold traders' funds and fiat payments must be done via international bank transfers, they are probably a less interesting trading platform.

There is a forum discussion [here](https://forum.bitcoin.de/technik-entwicklung-sicherheit/447-api.html) (in German).

### VirWox  
API documentation: https://www.virwox.com/developers.php

### Intersango  
https://intersango.com/api.php -- REST + streaming  
Seems straightforward to implement at first glance.  

### Kapiton (SEK, Sweden)  
https://kapiton.se/api  
REST. Seems very straightforward to implement.  

### BitBox
http://inbitbox.github.io/rest/

### ICBIT
Streaming API available: https://icbit.se/api