XChange Java is built with Maven 3.0.3+ (although earlier versions may work) as a reactor project.
To build everything you need, simply enter

    mvn clean package

at the command line.

## Maven dependency management
If you want to include XChange in your projects, you will need to reference one of the
Maven repositories. These are listed in the parent pom.xml. Typically you would reference the
XChange artifacts as follows:

    <dependency>
      <groupId>com.xeiam.xchange</groupId>
      <artifactId>xchange-core</artifactId>
      <version>1.2.0</version>
    </dependency>
    <dependency>
      <groupId>com.xeiam.xchange</groupId>
      <artifactId>xchange-mtgox</artifactId>
      <version>1.2.0</version>
    </dependency>
    <dependency>
      <groupId>com.xeiam.xchange</groupId>
      <artifactId>xchange-cavirtex</artifactId>
      <version>1.0.0</version>
    </dependency>
    <dependency>
      <groupId>com.xeiam.xchange</groupId>
      <artifactId>xchange-examples</artifactId>
      <version>1.2.0</version>
    </dependency>

The XChange Java artifacts are currently hosted in the Xeiam Nexus repository here:

    <repositories>
      <repository>
        <id>xchange-release</id>
        <releases/>
        <url>http://nexus.xeiam.com/content/repositories/releases</url>
      </repository>
      <repository>
        <id>xchange-snapshot</id>
        <snapshots/>
        <url>http://nexus.xeiam.com/content/repositories/snapshots</url>
      </repository>
    </repositories>

## Taking it for a test drive

Once you've cloned XChange, the first step to getting it to do something useful is to visit the xchange-mtgox module. Look for src/test/java/com.xeiam.xchange.examples.mtgox.v1.polling.TickerDemo.java and run up main(). You'll see how XChange connects to the public MtGox market data API and obtains the latest prices. The key points to notice are how the Exchange is referenced and how each Exchange offers a collection of ExchangeServices. These services are the key to getting your data into and out of the exchange.

## How does it all fit together?
Why not take a look at the [design notes](https://github.com/timmolter/XChange/wiki/Design-Notes). 