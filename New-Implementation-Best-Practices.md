If you'd like to add a new exchange, broker, or market data provider to XChange, you've come to the right page. Here we outline the steps for creating a new implementation from the ground up. It's actually not too hard and there are already lots of examples to copy and paste from as you go.

# Please fork and develop on the "develop" branch!

## Step 1
Familiarize yourself with the data provider's API. What data is provided? What API do they have? In which format is the data returned? Do you need a login or key? Are there limitations on how often you can query the data? Create a file called api-specification.txt and take some notes.

## Step 2
Create a new Maven module for the data provider. Update the `pom.xml` file using [existing `pom.xml` files](https://github.com/timmolter/XChange/search?utf8=%E2%9C%93&q=pom.xml&type=) as a template.

## Step 3
Get actual data and store it in a file in the project under test/resources. For example, see example-ticker-data.json. You can use [JSON Formatter](http://jsonformatter.curiousconcept.com/#jsonformatter) to format it nicely.

To get the raw JSON returned from an API endpoint through XChange you first need a `logback.xml` file on your classpath. You can find an example `logback.xml` file in the [`xchange-examples` module here](https://github.com/timmolter/XChange/blob/develop/xchange-examples/src/main/resources/logback.xml). Make sure the following line is UNCOMMENTED:

    <logger name="si.mazi.rescu" level="TRACE" />

You will then find the returned raw JSON logged to the console on the line beginning like this:

    si.mazi.rescu.HttpTemplate - Response body: 


## Step 4
For each data file, create a corresponding Java object (DTO) that will contain all the data in the file. You can use [JSON Schema 2 Pojo](http://www.jsonschema2pojo.org/) or [json2csharp](https://json2csharp.com/json-to-pojo) to speed up the process. Oh, and make it immutable (see [`BitstampTicker.java`](https://github.com/timmolter/XChange/blob/develop/xchange-bitstamp/src/main/java/org/knowm/xchange/bitstamp/dto/marketdata/BitstampTicker.java) example). There are examples of how to create DTOs that Jackson can unmarshall JSON into of varying complexity throughout the XChange project, so just look around for examples.

## Step 5
Create JUnit tests to verify that the raw JSON to unmarshalled DTO works. See [`TickerJSONTest.java`](https://github.com/timmolter/XChange/blob/develop/xchange-bitstamp/src/test/java/org/knowm/xchange/bitstamp/dto/marketdata/TickerJSONTest.java). The project uses [AssertJ](https://joel-costigliola.github.io/assertj/), so please use these as well. [Here is a link](https://github.com/joel-costigliola/assertj-examples/blob/master/assertions-examples/src/test/java/org/assertj/examples/BasicAssertionsExamples.java) which shows lots of AssertJ assertion examples.

Name all test classes with the following pattern: *"DTO class name"*Test.java, e.g. *CoinfloorOrderbook*Test.java.

## Step 6
Then you create an adapter class to take the provider-specific DTO (a raw DTO) and convert it into an XChange DTO. See [`BitstampAdapters.java`](https://github.com/timmolter/XChange/blob/develop/xchange-bitstamp/src/main/java/org/knowm/xchange/bitstamp/BitstampAdapters.java).

And unit test that too (see [`BitstampAdapterTest.java`](https://github.com/timmolter/XChange/blob/develop/xchange-bitstamp/src/test/java/org/knowm/xchange/bitstamp/BitstampAdapterTest.java))!

## Step 7
Put it all together in **two** exchange service classes, such as [`BinanceMarketDataService.java`](https://github.com/knowm/XChange/blob/develop/xchange-binance/src/main/java/org/knowm/xchange/binance/service/BinanceMarketDataService.java) and [`BinanceMarketDataServiceRaw.java`](https://github.com/knowm/XChange/blob/develop/xchange-binance/src/main/java/org/knowm/xchange/binance/service/BinanceMarketDataServiceRaw.java). The *Raw class should fetch the JSON and deserialize it into exchange-specific DTOs. The non-*Raw class should use the *Raw class to get the exchange-specific DTOs and convert them to XChange-specific DTOs using the `*Adapter` class created in an earlier step.

As for exception handling you should catch exchange-specific Exceptions in the non-*Raw class and re-throw them after adapting to an ExchangeException class or subclass using an `*ErrorAdapter` class. Exchange-specific Exceptions should *NOT* be leaked out of the generic interface methods. An example of creating exchange-specific exceptions can be found in the [`xchange-binance`](https://github.com/knowm/XChange/tree/develop/xchange-binance) module where you have:
* a [`BinanceException`](https://github.com/knowm/XChange/blob/develop/xchange-binance/src/main/java/org/knowm/xchange/binance/dto/BinanceException.java) that accepts JSON properties (you could also make it aware of the HTTP status using by `HttpStatusExceptionSupport`)
* [`Binance`](https://github.com/knowm/XChange/blob/develop/xchange-binance/src/main/java/org/knowm/xchange/binance/Binance.java) and [`BinanceAuthenticated`](https://github.com/knowm/XChange/blob/develop/xchange-binance/src/main/java/org/knowm/xchange/binance/BinanceAuthenticated.java) client interfaces that throw it
* a [`BinanceMarketDataServiceRaw`](https://github.com/knowm/XChange/blob/develop/xchange-binance/src/main/java/org/knowm/xchange/binance/service/BinanceMarketDataServiceRaw.java) raw service which does not and should not try to catch those `BinanceException` exceptions
* a [`BinanceMarketDataService`](https://github.com/knowm/XChange/blob/develop/xchange-binance/src/main/java/org/knowm/xchange/binance/service/BinanceMarketDataService.java) that implements generic methods of the `MarketDataService` interface and catches `BinanceException` exceptions to adapt them using a [`BinanceErrorAdapter`](https://github.com/knowm/XChange/blob/develop/xchange-binance/src/main/java/org/knowm/xchange/binance/BinanceErrorAdapter.java) to `ExchangeException` classes
A full explanation on how exception handling works in our HTTP client can be found on [Rescu's Wiki](https://github.com/mmazi/rescu/wiki/Exception-handling).

## Step 8

In the module [`xchange-examples`](https://github.com/timmolter/XChange/tree/develop/xchange-examples), add example classes to demo the new exchange API capabilities. See [TickerDemo.java](https://github.com/timmolter/XChange/blob/develop/xchange-examples/src/main/java/org/knowm/xchange/examples/bitstamp/marketdata/BitstampTickerDemo.java).

## Step 9

Create a single integration test class with a minimum of one test method that polls for a ticker at the exchange. This acts as an integration test for the exchange and catches any problems with the exchange itself. When creating the test class, put `Integration` at the end of the class name (i.e. [`AccountInfoFetchIntegration.java`](https://github.com/timmolter/XChange/blob/develop/xchange-bitmarket/src/test/java/org/knowm/xchange/bitmarket/service/account/AccountInfoFetchIntegration.java)). This is how to designate it as an integration test class. To run all unit tests WITHOUT running the integration test use `mvn clean test`. To run all unit tests WITH the integration test use `mvn clean verify -DskipIntegrationTests=false`.

Name all integration test classes with the following pattern: *"DTO class name"*Integration.java, e.g. *CoinfloorOrderbook*Integration.java.

## Step 10

[Format the Code](https://github.com/timmolter/XChange/wiki/Code-Style) with the provided XChange code style format profiles.

## Step 11
Submit a pull request against the **develop** branch.

## Step 12
Update the [Exchange Support](https://github.com/timmolter/XChange/wiki/Exchange-Support) page.

## Step 13
Now you have a completed and documented polling API implementation, if the exchange has a websocket or other similar "push" data API, you may wish to consider implementing some or more of the `StreamingExchange` API.

**It is strongly recommended that you do this _after_ creating the core polling implementation**. Streaming implementations are fully dependent on a functioning polling implementation and can usually share a great deal of code (particularly where exchanges use the same data structures on their polling and websocket APIs).

For this, follow a similar process, creating a new `xchange-stream-XYZ` module and referring to existing examples.  **Binance** and **Bitfinex** have particularly complete and well-tested implementations.

Some important things to note:

 - Standards may differ between the streaming code and polling code examples you may look at. This is because they are the results of two different merged projects. The streaming code is being slowly changed to match the polling code's standards. If in doubt, use the approach in the polling code.
 - The streaming API is intended to be highly concurrent. You should have a good understanding of concurrency; in particular the risks of using non-threadsafe objects such as `HashMap`s to maintain state that may be viewed by multiple threads.
 - Spend some time familiarizing yourself with the [ReactiveX](http://reactivex.io/documentation) documentation. It may also help to read up on non-blocking code in Java in general: `CompletableFuture` and the principle of [promise chaining](https://javascript.info/promise-chaining) it borrows from languages like Javascript.

# A Note About Error Handling

The REST client that XChange uses (ResCU) provides a nice mechanism for handling returned JSON that has a different format than the expected valid JSON. See [this Wiki page](https://github.com/mmazi/rescu/wiki/Exception-handling) for more information.

# Some "Rules" to Follow for Consistency

1. Never set a `Date` field in a DTO to `new Date()`. The timestamp fields represent "server" timestamps and not a client computer's system time.
1. Please include exchange name (or specific component name) in the commit message, if it is not common. Like this: `[btce] Removed unnecessary code`