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

The first step is to build a servlet container

```java
ServletContainer container = io.undertow.servlet.Servlets.defaultContainer(); // Get an instance of the container.
```

Now configure it, and deploy your servlets/listeners and filters. This is achieved using an instance of the DeploymentInfo. Think of the DeploymentInfo as a programmatic representation of a web.xml. In the code below I have set my contextPath as /myApp and added a simple Servlet (HelloServlet.class) mapped to /hello

```java
        DeploymentInfo di = Servlets.deployment()
                .setClassLoader(MyServer.class.getClassLoader())
                .setContextPath("/myApp")
                .setDeploymentName("My Application")
                .addServlets(Servlets.servlet("helloServlet", org.viddu.poc.HelloServlet.class)
                             .addMapping("/hello"));

```

Once you have the configuration, it is time to deploy it into the container
```java
        DeploymentManager manager = container.addDeployment(di); //Add the deployment
        manager.deploy(); // Initial Deployment by servlets not started yet.
        HttpHandler handler = manager.start(); // Start the servlet initialization process.
```
Notice that at the end of the last step, you have a HttpHandler. It is now time to configure the Handler to handle requests coming to /myApp/* endpoint. In the steps below, you are wrapping your servlet handler in a "path handler" and then building an instance of the Undertow server.

```java
         PathHandler pathHandler = Handlers.path().addPrefixPath("/myApp", handler);
         UndertowServer server = Undertow.builder().addHttpListener(8080, "0.0.0.0").setHandler(pathHandler).build()
```

And finally... 
Start your Undertow Server
```java
server.start()
```
The resource is accessible at http://localhost:8080/myApp/hello

The [source code is here](https://github.com/vdevigere/undertow-cdi-jaxrs/tree/7eef512eee71e398c9e10d56ee326ef9859e3cca)
The gist is [here](https://gist.github.com/vdevigere/a8728b18e93053b92b8d#file-myserver)