This article continues from where the previous article ended. Make sure you have the dependencies from the previous project. Add the following new maven dependencies
```java
  	<dependency>
  		<groupId>org.jboss.resteasy</groupId>
  		<artifactId>resteasy-cdi</artifactId>
  		<version>3.0.9.Final</version>
  	</dependency>
  	<dependency>
  		<groupId>org.jboss.weld.servlet</groupId>
  		<artifactId>weld-servlet</artifactId>
  		<version>3.0.0.Alpha1</version>
  	</dependency>
  	<dependency>
  		<groupId>javax</groupId>
  		<artifactId>javaee-api</artifactId>
  		<version>7.0</version>
  		<scope>provided</scope>
  	</dependency>

```

Set the InjectorFactory to org.jboss.resteasy.cdi.CdiInjectorFactory. This class is available within the resteasy-cdi jar.
```java
        ResteasyDeployment deployment = new ResteasyDeployment();
        deployment.setInjectorFactoryClass("org.jboss.resteasy.cdi.CdiInjectorFactory");
```
Add the Weld Listener "org.jboss.weld.environment.servlet.Listener.class". This bootstraps Weld
```java
        MyServer myServer = new MyServer(8080, "0.0.0.0");
        DeploymentInfo di = myServer.deployApplication("/rest", MyApplication.class)
                .setClassLoader(MyServer.class.getClassLoader())
                .setContextPath("/myApp")
                .setDeploymentName("My Application")
                .addServlets(Servlets.servlet("helloServlet", org.viddu.poc.HelloServlet.class).addMapping("/hello"))
                .addListeners(Servlets.listener(org.jboss.weld.environment.servlet.Listener.class));
```
Add a beans.xml to your META-INF folder (if using maven src/main/resources/META-INF)

That's it folks you should now be able to inject dependencies into your Application and Resource classes.

The [source code is here](https://github.com/vdevigere/undertow-cdi-jaxrs/tree/b3e54ccf9ef35813a8250ee4e2c1f903665660ef)
