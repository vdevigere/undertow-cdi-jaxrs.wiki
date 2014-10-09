Welcome to the undertow-cdi-jaxrs wiki!

To get started let us build a simple servlet and deploy it to the Undertow web server. You will need a couple of maven dependencies to get started.
* The core Undertow webserver

```
  	<dependency>
  		<groupId>io.undertow</groupId>
  		<artifactId>undertow-core</artifactId>
  		<version>1.1.0.CR3</version>
  	</dependency>

```

* The Undertow servlet container
```
  	<dependency>
  		<groupId>io.undertow</groupId>
  		<artifactId>undertow-servlet</artifactId>
  		<version>1.1.0.CR3</version>
  	</dependency>

```

Let us first build and start the Undertow server
```java        
Undertow server = Undertow.builder().addHttpListener(8080, "0.0.0.0").build();
``` 
builds the server, and start it using
```java
server.start()
```
