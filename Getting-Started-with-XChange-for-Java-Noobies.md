In case anyone else has the same issue as I do here are the steps I did to get this working:

1.	Install Eclipse 
2.	Install Maven  through the Eclipse Marketplace under the Eclipse Help menu
3.	Open Eclipse
4.	File -> New -> Project… -> Maven/Maven Project
5.	Check create simple project. You could use default location or uncheck checkbox and select new location.
6.	Write something to groupId and artifactId. Also you could fill Name & Description fields. Click finish.
7.	Open pom.xml file Add next code below `<version/>` tag   and within `<dependencies>`:
```xml
	<dependency>
		<groupId>com.xeiam.xchange</groupId>
		<artifactId>xchange-core</artifactId>
		<version>2.0.0</version>
	</dependency>
	<dependency>
		<groupId>com.xeiam.xchange</groupId>
		<artifactId>xchange-examples</artifactId>
		<version>2.0.0</version>
	</dependency>
	<dependency>
		<groupId>com.xeiam.xchange</groupId>
		<artifactId>xchange-bitstamp</artifactId>
		<version>2.0.0</version>
	</dependency>
```
8.	Click save
9.  Select project - right click and choose Maven -> Update Project… and select Force Update before you hit OK.
10.	Now under the Maven dependencies folder you could open xchange-example-2.0.0.jar and find examples (for example, in  com.xeiam.xchange.examples.bitstamp.marketdata you could see TickerDemo.class. You could look it source or run it (right click on the TickerDemo.class, select Run As -> Java Application).
11.	You could create your classes inside src/main folder.  Copy TickerDemo.class and remove the package line and rename the class the filename of the class file created under src/main/java
