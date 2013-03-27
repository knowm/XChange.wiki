Here is a table showing a list of exchanges and where we are in terms of supporting them. Where possible there is a listing to show when we expect to support them in terms of milestones.

## Key
Symbol | Description 
------------- | ------------- 
Y | Full support in the current release
P (N) | Planned for milestone N (see [milestones](https://github.com/timmolter/XChange/wiki/Milestones))
N | No support in place or planned (could be technical difficulty or workload)
X | No support due to exchange limitations

## Exchanges Polling API
Exchange | Type | Market Data | Trading  | Account
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Mt Gox](https://mtgox.com) | Bitcoin | Y  | Y | Y  
[Canadian Virtex](https://www.cavirtex.com/) | Bitcoin | Y | N | N  
[BTC-E](https://btc-e.com/) | Bitcoin | Y | Y | Y 
[Bitstamp](https://www.bitstamp.net/) | Bitcoin | Y | Y | Y  
[CampBX](https://campbx.com/) | Bitcoin | Y | Y | Y  
[Bitcoin Central](https://bitcoin-central.net/) | Bitcoin | Y | Y | Y   
[Bitfloor](https://bitfloor.com/) | Bitcoin | Y | Y | Y   
[Bitcoin-24](https://bitcoin-24.com/) | Bitcoin | Y | N | N   

## Exchanges Streaming API
Exchange | Type | Market Data (Streaming) | Trading (Streaming) | Account (Streaming) 
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Mt Gox](https://mtgox.com) | Bitcoin | Y  | N | N  
[Canadian Virtex](https://www.cavirtex.com/) | Bitcoin | N | N | N  
[BTC-E](https://btc-e.com/) | Bitcoin | N | N | N  
[Bitstamp](https://www.bitstamp.net/) | Bitcoin | N | N | N 
[CampBX](https://campbx.com/) | Bitcoin | Y | N | N  
[Bitcoin Central](https://bitcoin-central.net/) | Bitcoin | N | N | N   
[Bitfloor](https://bitfloor.com/) | Bitcoin | N | N | N   
[Bitcoin-24](https://bitcoin-24.com/) | Bitcoin | N | N | N   

## Data Providers
Provider | Type | Market Data (Streaming) | Trading (Streaming)  | Fund transfer (Streaming)  
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Open Exchange Rates](http://openexchangerates.org/) | Fiat Exchange Rates | Y(N) | N | N
[Bitcoin Charts](http://bitcoincharts.com/) | Bitcoin Exchange Rates | Y(N) | N | N

## Brokers
Broker | Type | Polling market data | Trading | Fund transfer 
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Interactive Brokers](https://interactivebrokers.com) | Stocks • Options • Futures • Forex • Bonds | P(?) | P(?) | N  
[Bloomberg](http://www.openbloomberg.com/open-api/) | Stocks • Options • Futures • Forex • Bonds | P(?) | P(?) | N  


## Potential Candidates

### Bitcoin-24

Public data (ticker, order book, trades) is already implemented. Use API seems to exist too:
https://github.com/paule76/btc24-php/blob/master/Btc24.php
There seems to be no documentation though.

### ICBIT
Streaming API available: https://icbit.se/api

### VirWox  
API documentation: https://www.virwox.com/developers.php

### btcde, btcchina  
these don't seem to provide any kind of REST api.  

### Bitcoin central  
https://bitcoin-central.net/s/api?locale=en -- looks like a nice and rich REST API. Requires HTTP Basic authentication and json-encoded http request bodies which are both now supported in our REST framework. 

This is partially implemented (balance, deposit address, place order, list orders (partially), cancel order). Finishing it should be straightforward.

### bitfloor  
https://bitfloor.com/docs/api (REST + streaming)  

### Intersango  
https://intersango.com/api.php -- REST + streaming  
Seems straightforward to implement at first glance.  

### Kapiton (SEK, Sweden)  
https://kapiton.se/api  
REST. Seems very straightforward to implement.  

### Bitcurex
https://bitcurex.com/reading-room/API

### Bitme
http://bitme.github.com/rest/