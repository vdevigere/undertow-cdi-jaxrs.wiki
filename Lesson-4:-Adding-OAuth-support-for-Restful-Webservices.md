In this lesson we will learn how to secure your restful web services developed in the previous steps using OAuth. The OAuth provider we shall use will be Facebook. Lesson 4 follows where the [previous lesson]() left off.

Add the required maven dependencies to your pom.xml:-
```java
  	<dependency>
  		<groupId>com.typesafe</groupId>
  		<artifactId>config</artifactId>
  		<version>1.2.1</version>
  	</dependency>
  	<dependency>
  		<groupId>org.scribe</groupId>
  		<artifactId>scribe</artifactId>
  		<version>1.3.5</version>
  	</dependency>
  	<dependency>
  		<groupId>com.fasterxml.jackson.core</groupId>
  		<artifactId>jackson-databind</artifactId>
  		<version>2.4.3</version>
  	</dependency>
```

[com.typesafe.config](https://github.com/typesafehub/config) is an excellent lightweight configuration utility, developed by typesafe. I like typesafe.config for a number of reasons, an important being that one can setup a hierarchical strategy to resolve configuration values. For example, the utility scans for configurations in the following order:-
* system properties
* application.conf (all resources on classpath with this name)
* application.json (all resources on classpath with this name)
* application.properties (all resources on classpath with this name)
* reference.conf (all resources on classpath with this name)
 
This means that you can configure your production appIds and secret keys as environment variables (system properties) and use your test appIds and secret keys within application.conf file. This file is checked in as part of code and hence even if shared it is alright and users can run the application.

[scribe-java](https://github.com/fernandezpablo85/scribe-java) is a library that makes OAuth development easy when integrating with a number of popular providers such as Facebook, Google, Linkedin etc..

[Jackson](https://github.com/FasterXML/jackson-databind) of course is one of the more popular JSON serialization/de-serialization.

