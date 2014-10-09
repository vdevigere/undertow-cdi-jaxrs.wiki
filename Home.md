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
This however does not do much as there is no handlers setup to handle the requests you send. Next step to fix this is to build a servlet container and configure it so that it can handle requests matching the path 
\myService

```java
ServletContainer container = io.undertow.servlet.Servlets.defaultContainer(); // Get an instance of the container.
```

We start off by building an instance of the DeploymentInfo. Think of the DeploymentInfo as a programmatic representation of a web.xml. In the code below I have set my contextPath as /myApp and added a simple Servlet (HelloServlet.class)

```java
        DeploymentInfo di = Servlets.deployment()
                .setClassLoader(MyServer.class.getClassLoader())
                .setContextPath("/myApp")
                .setDeploymentName("myApp")
                .addServlets(Servlets.servlet("helloServlet", org.viddu.poc.HelloServlet.class));

```

Once you have the configuration, it is time to deploy it into the container
```java
        DeploymentManager manager = container.addDeployment(di);
        manager.deploy(); // Initial Deployment by servlets not started yet.
        HttpHandler handler = manager.start(); // Start the servlet initialization.
```
Notice that at the end of the last step, you have a HttpHandler. It is not time to configure the Handler to handle requests coming to /myServices 
```java
         PathHandler pathHandler = Handlers.path().addPrefixPath("/myServices", manager.start());
         UndertowServer server = Undertow.builder().addHttpListener(8080, "0.0.0.0").setHandler(pathHandler).build()
```
And finally... 
Start your Undertow Server
```java
server.start()
```
