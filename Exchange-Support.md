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
[ANX](https://anxpro.com) | Bitcoin | P(10) | P(10) | P(10) 
[Bitcurex](https://eur.bitcurex.com/) | Bitcoin | Y | N | N  
[Bitfinex](https://bitfinex.com.com/) | BTC, LTC | P(10) | P(10) | P(10) | missing some demos, unit tests
[Bitstamp](https://www.bitstamp.net/) | Bitcoin | Y | Y | Y  
[BTCChina](https://btcchina.com/) | Bitcoin | Y | Y | Y  
[BTC-E](https://btc-e.com/) | Bitcoin, altcoins | Y | Y | Y 
[Bter](https://bter.com/) | Bitcoin, altcoins | P(10) | P(10) | P(10) |    
[CampBX](https://campbx.com/) | Bitcoin | Y | Y | Y  
[CaVirtex](https://www.cavirtex.com/) | Bitcoin | Y | N | N  
[cex.io](https://cex.io/) | Bitcoin, altcoins | P(10) | P(10) | P(10) | missing unit tests
[Coinbase](https://coinbase.com) | Bitcoin | P(10) | P(10) | P(10) |
[CryptoTrade](https://crypto-trade.com/) | Bitcoin, altcoins | P(10) | P(10) | P(10) | missing some demos
[Cryptsy](https://www.cryptsy.com/) | Bitcoin, altcoins | P(10) | P(10) | P(10)   
[Justcoin](https://justcoin.com/en/) | BTC, LTC | P(10) | P(10) | P(10)   
[Kraken](https://www.kraken.com/) | Bitcoin | Y | Y | Y  
[Vault of Satoshi](https://www.vaultofsatoshi.com/) | Bitcoin, altcoins | P(10) | N | N | missing demos
[Vircurex](https://vircurex.com/) | Bitcoin, altcoins | P(10) | P(10) | P(10) | missing demos, unit tests

## Exchanges (Streaming API)
Exchange | Type | Market Data (Streaming) | Trading (Streaming) | Account (Streaming) 
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Coinfloor](http://coinfloor.co.uk/) | Bitcoin, altcoins | P(10) | P(10) | P(10) |
[Bitstamp](https://www.bitstamp.net/) | Bitcoin | P(10) | N | N |

## Data Providers
Provider | Type | Implemented?  
------------- | ------------- | ------------- 
[Bitcoin Average](http://bitcoinaverage.com/) | Bitcoin Exchange Marketdata | P(10) 
[Bitcoin Charts](http://bitcoincharts.com/) | Bitcoin Exchange Rates | Y 
[Bitcoinium Web Service](http://bitcoinium.com/) | Bitcoin Exchange Marketdata | P(10) 
[Blockchain](http://blockchain.info/) | Bitcoin BlockChain Info | Y 
[Open Exchange Rates](http://openexchangerates.org/) | Fiat Exchange Rates | Y 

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