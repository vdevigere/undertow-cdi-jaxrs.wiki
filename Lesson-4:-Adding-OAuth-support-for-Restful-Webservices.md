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

Once you have these dependencies added, it is time to implement our OAuth logic. We implement it as a JAX-RS filter, by implementing the ContainerRequestFilter interface. The implementation is available at this [gist](https://gist.github.com/vdevigere/21d42bf5f21cbd0fa239). 
### Explanation
You will notice the @Priority annotation at the top of the class this is set to Priorities.AUTHENTICATION. This will ensure that this filter is executed ahead of any other filter that has priorities of Priorities.AUTHORIZATION. This becomes important when using the built in authorization filters, (RoleBasedSecurityFeature & RoleBasedSecurityFilter) provided by RestEasy
* First check for a session cookie containing user information is present
* If cookie is not present then the user is not authenticated yet, so initiate the auth flow. You do this by building an OAuthService instance with your current url configured as the callback URL. Use the service to get Facebook's auth url.
```java
        UriInfo uriInfo = requestContext.getUriInfo();
        String currentUrl = uriInfo.getRequestUri().toString();
        if (userCookie == null) {
            // No user cookie, begin auth process.
            String apiKey = config.getString("facebook-app-id"); //Read api key from application.conf or env variable.
            //Read api secret from application.conf or env variable. Never put prod secret keys in application.conf
            String apiSecret = config.getString("facebook-app-secret");
            OAuthService service = new ServiceBuilder().provider(FacebookApi.class).apiKey(apiKey).apiSecret(apiSecret)
                    .callback(currentUrl).build();
private static final Token EMPTY_TOKEN = null;
String fbAuthUrl = service.getAuthorizationUrl(EMPTY_TOKEN);
```
Redirect the user to Facebook's auth url and have the user log in if she has not done so already. 

```java
requestContext.abortWith(Response.seeOther(new URI(fbAuthUrl)).build());
```

Once logged in, Facebook will redirect back to the currentUrl configured above, with a query parameter "code". 

Verify the code and exchange the code for an access token.
```java
// User logged in, exchange code for access token.
Verifier verifier = new Verifier(code);
Token accessToken = service.getAccessToken(EMPTY_TOKEN, verifier);
```

Use the access token to get information about the user such as email, username etc..
```java
private static final String PROTECTED_RESOURCE_URL = "https://graph.facebook.com/me";
.
.
OAuthRequest fbRequest = new OAuthRequest(Verb.GET, PROTECTED_RESOURCE_URL);
service.signRequest(accessToken, fbRequest);
org.scribe.model.Response fbResponse = fbRequest.send();
String jsonUserInfo = fbResponse.getBody();
UserInfo userInfo = mapper.readValue(jsonUserInfo, UserInfo.class);
```
Save this user information,(ideally encrypted in a session cookie) so you do not have to lookup the user each time. The user information returned by Facebook is in JSON format, I use Jackson to de-serialize this into a UserInfo class. Also at this point I create a custom SecurityContext with information about the User and her role.
An instance of this is pushed into the request.
```java
// Set SecurityContext.
OAuthSecurityContext fbSecurityContext = new OAuthSecurityContext(userInfo);
requestContext.setSecurityContext(fbSecurityContext);
```
The custom SecurityContext looks like this
```java
import java.security.Principal;
import javax.ws.rs.core.SecurityContext;

public class OAuthSecurityContext implements SecurityContext {
    private final UserInfo userDetails;

    public Principal getUserPrincipal() {
        return new Principal() {

            public String getName() {
                return userDetails.getFirstName() + ", " + userDetails.getLastName();
            }
        };
    }

    public boolean isUserInRole(String role) {
        return userDetails.getRole().equalsIgnoreCase(role);
    }

    public boolean isSecure() {
        // TODO Auto-generated method stub
        return false;
    }

    public String getAuthenticationScheme() {
        // TODO Auto-generated method stub
        return null;
    }

    public OAuthSecurityContext(UserInfo userDetails) {
        this.userDetails = userDetails;
    }

}
```

I add the json into a cookie and redirect back to the same url.
```java
NewCookie newUserCookie = new NewCookie(USER_COOKIE, URLEncoder.encode(jsonUserInfo,"UTF-8"));
requestContext.abortWith(Response.seeOther(uriInfo.getRequestUri()).cookie(newUserCookie).build());
```

At this point you have the user and her role in the SecurityContext of the request, it is time to use this role to authorize the user. I use the standard Security annotations from the javax.annotation.security packages to markup my resource.
```java
import javax.annotation.security.PermitAll;
import javax.annotation.security.RolesAllowed;
import javax.ws.rs.GET;
import javax.ws.rs.Path;
import javax.ws.rs.Produces;
import javax.ws.rs.core.MediaType;

@Path("/hello")
@PermitAll
public class HelloResource {

    @GET
    @Produces(MediaType.TEXT_PLAIN)
    @RolesAllowed("LOGGED_IN")
    public String sayHello(){
        return "Hello World";
    }
}

```

Resteasy provides a DynamicFeature which enables role based authentication. This is implemented using 
org.jboss.resteasy.plugins.interceptors.RoleBasedSecurityFeature which is part of the resteasy-core jar. Take a look at the code for this class and org.jboss.resteasy.plugins.interceptors.RoleBasedSecurityFilter it is very straight forward and easy to understand. Also you will notice the @Priority(Priorities.AUTHORIZATION) annotation at the top of the Filter class, this will ensure that the authorization filter executes after the authentication filter.
You can register the dynamic feature within your Application class easily as below:-
```java
public class MyApplication extends Application {

    @Override
    public Set<Class<?>> getClasses() {
        Set<Class<?>> resources = new LinkedHashSet<Class<?>>();
        resources.add(OAuthContainerRequestFilter.class);
        resources.add(HelloResource.class);
        resources.add(RoleBasedSecurityFeature.class);
        return resources;
    }
}
```
The full code is available [here](https://github.com/vdevigere/undertow-cdi-jaxrs/tree/Lesson4)