Here is a table showing a list of exchanges and where we are in terms of supporting them. Where possible there is a listing to show when we expect to support them in terms of milestones.

## Key
Symbol | Description 
------------- | ------------- 
Y | Full support in the current release
P (N) | Planned for milestone N (see [milestones](https://github.com/timmolter/XChange/wiki/Milestones))
N | No support in place or planned (could be technical difficulty or workload)
X | No support due to exchange limitations

## Exchanges (Polling API)
Exchange | Type | Market Data | Trading  | Account
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Mt Gox](https://mtgox.com) | Bitcoin | Y  | Y | Y  
[Canadian Virtex](https://www.cavirtex.com/) | Bitcoin | Y | N | N  
[BTC-E](https://btc-e.com/) | Bitcoin | Y | P(9) | N 
[Bitstamp](https://www.bitstamp.net/) | Bitcoin | Y | Y | Y  
[CampBX](https://campbx.com/) | Bitcoin | Y | Y | Y  
[Bitcurex](https://eur.bitcurex.com/) | Bitcoin | P(9) | N | N  
[BTCChina](https://btcchina.com/) | Bitcoin | P(9) | P(9) | P(9)  


## Exchanges (Streaming API)
Exchange | Type | Market Data (Streaming) | Trading (Streaming) | Account (Streaming) 
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Mt Gox](https://mtgox.com) | Bitcoin | Y  | Y | Y  
[Canadian Virtex](https://www.cavirtex.com/) | Bitcoin | X | X | X  
[BTC-E](https://btc-e.com/) | Bitcoin | X | X | X  
[Bitstamp](https://www.bitstamp.net/) | Bitcoin | X | X | X 
[CampBX](https://campbx.com/) | Bitcoin | X | X | X  
[Bitcurex](https://eur.bitcurex.com/) | Bitcoin | X | X | X  
[BTCChina](https://btcchina.com/) | Bitcoin | X | X | X  

## Data Providers
Provider | Type | Market Data (Streaming) | Trading (Streaming)  | Fund transfer (Streaming)  
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Open Exchange Rates](http://openexchangerates.org/) | Fiat Exchange Rates | Y(N) | N/A | N/A
[Bitcoin Charts](http://bitcoincharts.com/) | Bitcoin Exchange Rates | Y(N) | N/A | N/A
[Blockchain](http://blockchain.info/) | Bitcoin BlockChain Info | N/A | N/A | N/A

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