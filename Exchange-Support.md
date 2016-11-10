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
[ANXv2](https://anxpro.com) | BTC, altcoins | Y | Y | Y 
[ANXv3](https://anxpro.com) | BTC, altcoins | N | N | N 
[Atlas ATS](https://atlasats.com) | BTC, altcoins | N | N | N | partial implementation only
[Bitbay](https://bitbay.pl/) | Bitcoin, LTC | Y | N | N | no unit tests
[bitcoin.de](https://bitcoin.de) | Bitcoin, LTC | Y | N | N | no unit tests
[Bitcurex](https://bitcurex.com/) | Bitcoin | Y | N | N  
[Bitfinex](https://bitfinex.com/) | BTC, LTC | Y | Y | Y | missing some demos, unit tests
[BitKonan](https://bitkonan.com/) | Bitcoin | Y | N | N | 
[BitMarket](https://bitmarket.pl) | Bitcoin | Y | Y | Y | missing some demos, unit tests
[Bitso](https://bitso.com) | Bitcoin | Y | N | N | 
[Bitstamp](https://www.bitstamp.net/) | Bitcoin | Y | Y | Y  
[Bittrex](https://www.bittrex.com/) | Altcoins | Y | Y | Y  
[BitVC](https://www.bitvc.com/) | Bitcoin | Y | Y | Y  | missing demos, unit tests
[Bleutrade](https://bleutrade.com/) | Bitcoin, altcoins | Y | Y | Y  | missing some demos, unit tests
[BTC38](https://btc38.com/) | Bitcoin, altcoins | Y | N | N | Public market data only
[BTCCentral](https://paymium.com/) | Bitcoin | Y | N | N  
[BTCChina](https://btcchina.com/) | BTCCNY, LTCCNY, LTCBTC | Y | Y | Y  
[BTC-E](https://btc-e.com/) | Bitcoin, altcoins | Y | Y | Y 
[BTCTrade](https://www.btctrade.com/) | Bitcoin, altcoins | Y | Y | Y 
[Bter](https://bter.com/) | Bitcoin, altcoins | Y | Y | Y |    
[CampBX](https://campbx.com/) | Bitcoin | Y | Y | Y  
[CaVirtex](https://www.cavirtex.com/) | Bitcoin | Y | N | N  
[C-CEX](https://c-cex.com/) | Bitcoin, altcoins | Y | Y | Y | missing unit tests 
[cex.io](https://cex.io/) | Bitcoin, altcoins | Y | Y | Y | missing unit tests
[Clevercoin](https://clevercoin.com/) | Bitcoin, altcoins | Y | Y | Y | missing unit tests
[Coinbase](https://coinbase.com) | Bitcoin | Y | Y | Y |
[Coinbase Exchange](https://coinbase.com) | Bitcoin | Y | Y | Y |
[Coinfloor](https://coinfloor.co.uk/) | Bitcoin | Y | Y | Y |
[Coinmate](https://coinmate.io) | Bitcoin | Y | Y | Y |
[Coinsetter](https://www.coinsetter.com/) | Bitcoin | Y | Y | Y |
[Cointrader](https://www.cointrader.net/) | Bitcoin | Y | Y | Y |
[Crypto Facilities](https://www.cryptofacilities.com) | Bitcoin, derivatives | Y | Y | Y |
[Cryptonit](https://cryptonit.net) | Bitcoin | Y | N | N |
[Cryptsy](https://www.cryptsy.com/) | Bitcoin, altcoins | Y | Y | Y | Exchange is offline.
[EmpoEX](https://empoex.com/) | Bitcoin, LTC | Y | Y | Y | 
[GateCoin](https://gatecoin.com/) | Bitcoin | Y | Y | Y | 
[HitBTC](https://hitbtc.com/) | Bitcoin, altcoins | Y | Y | Y | 
[Huobi](https://www.huobi.com/) | Bitcoin | Y | Y | Y | 
[Independent Reserve](https://www.independentreserve.com/) | Bitcoin | Y | Y | Y | 
[itBit](https://www.itbit.com/) | Bitcoin, altcoins | Y | Y | Y | 
[Jubi](http://www.jubi.com/) | Bitcoin, altcoins | Y | N | N | 
[Kraken](https://www.kraken.com/) | Bitcoin | Y | Y | Y |
[LakeBTC](https://lakebtc.com/) | Bitcoin, altcoins | Y | N | N | 
[LoyalBit](https://www.loyalbit.com/) | Bitcoin | Y | Y | Y | 
[Mercado Bitcoin](https://www.mercadobitcoin.net) | BTC, LTC | Y | Y | Y |
[meXBT](https://mexbt.com) | Bitcoin | Y | Y | Y |
[OKCoin](https://www.okcoin.com/) | Bitcoin, altcoins | Y | Y | Y | missing demos, unit tests
[Poloniex](https://poloniex.com/) | Altcoins | Y | Y | Y  
[Quoine](https://www.quoine.com/) | Bitcoin | Y | Y | Y  
[Ripple](https://ripple.com/) | Bitcoin, altcoins | Y | Y | Y  
[Taurus](https://www.taurusexchange.com/) | Bitcoin | Y | Y | Y  
[The Rock](https://www.therocktrading.com/) | Bitcoin, altcoins | Y | Y | Y  
[Vircurex](https://vircurex.com/) | Bitcoin, altcoins | Y | Y | Y | missing demos, unit tests
[Yacuna](https://yacuna.com/) | Bitcoin, altcoins | Y | N | N | Public market data only

## Exchanges (Streaming API)
Exchange | Type | Market Data (Streaming) | Trading (Streaming) | Account (Streaming) 
------------- | ------------- | ------------- | ------------- | ------------- | -------------   
[ANXv3](https://anxpro.com) | BTC, altcoins | N | N | N
[Bitfinex](https://bitfinex.com/) | BTC, LTC | N | N | X |
[Bitstamp](https://www.bitstamp.net/) | Bitcoin | Y | X | X |
[BTCChina](https://btcchina.com/) | BTCCNY, LTCCNY, LTCBTC | Y(Ticker, Trade, Depth) | Y(Order Status Only) | Y(Account Balance)  
[Coinfloor](http://coinfloor.co.uk/) | Bitcoin, altcoins | Y | Y | Y |
[Cryptsy](https://www.cryptsy.com/) | Bitcoin, altcoins | N | X | X | 
[HitBTC](https://hitbtc.com/) | Bitcoin, altcoins | N(partial) | N | X
[LakeBTC](https://lakebtc.com/) | Bitcoin, altcoins | N | X | X | 
[meXBT](https://mexbt.com/) | Bitcoin | Y | X | X | 

## Data Providers
Provider | Type | Implemented?  
------------- | ------------- | ------------- 
[Bitcoin Average](http://bitcoinaverage.com/) | Bitcoin Exchange Marketdata | Y 
[Bitcoin Charts](http://bitcoincharts.com/) | Bitcoin Exchange Rates | Y 
[Bitcoinium Web Service](http://bitcoinium.com/) | Bitcoin Exchange Marketdata | Y 
[Blockchain](http://blockchain.info/) | Bitcoin BlockChain Info | Y 
[Open Exchange Rates](http://openexchangerates.org/) | Fiat Exchange Rates | Y 

## Non-production Exchanges

Exchanges in beta or next versions of existing APIs.

Exchange | demo | docs | notes
----- | ---- | ----- | ------
ANX v2 | [ANX v2](http://anxv2.apiary.io) | [docs](http://docs.anxv2.apiary.io/)  | not really a demo but a server mockup. Traffic inspector available after signing up to apiary.io
ANX v3 | [ANX v3](http://anxv3.apiary.io/) | [docs](http://docs.anxv3.apiary.io/) | Server mockup for future release
HitBTC | [Demo](http://demo-api.hitbtc.com/) |[docs](http://hitbtc-com.github.io/hitbtc-api/) | 
Cryptsy | | [v2](https://www.cryptsy.com/pages/apiv2) | Beta

## Potential Candidates

### cointrader.net
a promising new exchange from the folks who launched the world's first bitcoin ATM in Vancouver
API Documentation at http://docs.cointrader.apiary.io/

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

### Crypto Facilities
https://www.cryptofacilities.com/derivatives/HelpAPI

### FoxBit
https://foxbit.exchange/

### c-cex.com 
https://c-cex.com/t/api_pub.html?a=getmarkets

### bit-x.com
https://bit-x.com/guide/api