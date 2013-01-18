Here is a table showing a list of exchanges and where we are in terms of supporting them. Where possible there is a listing to show when we expect to support them in terms of milestones.

## Key
Symbol | Description 
------------- | ------------- 
Y | Full support in the current release
P (N) | Planned for milestone N (see [milestones](https://github.com/timmolter/XChange/wiki/Milestones))
N | No support in place or planned (could be technical difficulty or workload)
X | No support due to exchange limitations

## Exchanges
Exchange | Type | Polling Market Data | Streaming Market Data | Trading | Account 
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Mt Gox](https://mtgox.com) | Bitcoin | Y | Y | Y | Y  
[Canadian Virtex](https://www.cavirtex.com/) | Bitcoin | Y | N | N | N  
[BTC-E](https://btc-e.com/) | Bitcoin | Y | N | Y | Y  
[Bitstamp](https://www.bitstamp.net/) | Bitcoin | Y | N | Y | Y  
[CampBX](https://campbx.com/) | Bitcoin | Y | N | N | N  

## Data Providers
Provider | Type | Polling market data | Streaming market data | Trading | Fund transfer 
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Open Exchange Rates](http://openexchangerates.org/) | Fiat Exchange Rates | Y | N | N | N
[Bitcoin Charts](http://bitcoincharts.com/) | Bitcoin Exchange Rates | Y | N | N | N

## Brokers
Broker | Type | Polling market data | Streaming market data | Trading | Fund transfer 
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[Interactive Brokers](https://interactivebrokers.com) | Stocks • Options • Futures • Forex • Bonds | P(?) | P(?) | P(?) | N  

## Potential Candidates

### VirWox  
They have an API: https://www.virwox.com/developers.php  
The JAX-RS framework in XChange doesn't currently support JSON-serialized parameters that are required to access this API (but it can be hand-coded of course). It's not too much work to add this though.  

### btcde, btc24, btcchina  
these don't seem to provide any kind of REST api.  

### Bitcoin central  
https://bitcoin-central.net/s/api?locale=en -- looks like a nice and rich REST API. Requires HTTP Basic authentication which is now supported in our REST framework. Also requires json-encoded http post body for most api calls, which we don't support yet.

This seems like a good candidate for next exchange to be implemented. Account info (ballance, deposit address) is already implemented. 

### bitfloor  
https://bitfloor.com/docs/api (REST + streaming)  

### Intersango  
https://intersango.com/api.php -- REST + streaming  
Seems straightforward to implement at first glance.  

### Kapiton (SEK, Sweden)  
https://kapiton.se/api  
REST. Seems very straightforward to implement.  
