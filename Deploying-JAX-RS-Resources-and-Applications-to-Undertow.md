Add the following dependencies to your pom.xml
```
  	<dependency>
  		<groupId>io.undertow</groupId>
  		<artifactId>undertow-core</artifactId>
  		<version>1.1.0.CR3</version>
  	</dependency>
  	<dependency>
  		<groupId>io.undertow</groupId>
  		<artifactId>undertow-servlet</artifactId>
  		<version>1.1.0.CR3</version>
  	</dependency>  	
        <dependency>
  		<groupId>org.jboss.resteasy</groupId>
  		<artifactId>resteasy-undertow</artifactId>
  		<version>3.0.9.Final</version>
  	</dependency>
```
Resteasy provides a specialized jar to start Undertow with the Resteasy servlets preconfigured.

Create an instance of the UndertowJaxrsServer and start it with the right configuration.
```java
        UndertowJaxrsServer server = new UndertowJaxrsServer();
        Undertow.Builder serverBuilder = Undertow.builder().addHttpListener(8080, "0.0.0.0");
        server.start(serverBuilder);
```

Create a ResteasyDeployment and deploy to the above server
```java
        ResteasyDeployment deployment = new ResteasyDeployment();
        deployment.setApplicationClass(MyApplication.class.getName());
        DeploymentInfo di = server.undertowDeployment(deployment, "/api");
```
You can use the returned instance of DeploymentInfo in the last step to further configure other Servlets/Listeners/Filters etc. 
```java

                di.setClassLoader(MyServer.class.getClassLoader())
                .setContextPath("/myApp")
                .setDeploymentName("My Application")
                .addServlets(Servlets.servlet("helloServlet", org.viddu.poc.HelloServlet.class)
                        .addMapping("/hello"));
```

Deploy this to your server.
```java
server.deploy(di)
```

Aaaaand you are done.. the resource is accessible at: http://localhost:8080/myApp/rest/hello

The [source code is here](https://github.com/vdevigere/undertow-cdi-jaxrs/tree/af480727f8134824ba191a89079502ca0642e762)

The gist is [here](https://gist.github.com/c719514732a2b8deecc0.git)