## Starting Server
 Server server = new Server(serverConfiguration, requestResolvers, requestFilters);

## Configuration
#defaults to empty string  
contextPath=  
#defaults to 8080  
port=
#whether to add cors specific headers in response and handle JavaScript OPTIONS request  
addCorsHeaders=true  
#All defaults to * and are used only if addCorsHeaders is set to true.  
allowedOrigin=*  
allowedMethods=*  
allowedHeaders=*  

Above is needed as properties file:  
 ServerConfiguration serverConfiguration = new ServerConfiguration(properties);
 
 ## Request Resolver
 
 ```java
List<RequestResolver> requestResolvers = new ArrayList<>();
RequestResolver helloResolver = new RequestResolver("hello/{id:int}", RequestMethod.GET, urlPatternParser, new HelloHandler());
requestResolvers.add(helloResolver);
 ```
 First argument is urlPattern which, together with request method will be used to resolve request by UrlPatternParser interface. If it will be successfully resolved RequestHandler, in example HelloHandler, will handle request. Bright Server provide TypedUrlPatternParser, which works as follows. For pathVariables {key:value} in any part of the url where you expect variable of certain types. Valid types are defined by UrlPatternType and are basically java primitives. It works similarly for query parameters. 
 ```java
 RequestResolver helloResolver = new RequestResolver("hello?message=string", RequestMethod.GET, urlPatternParser, new HelloHandler());
 ```
 Above will require message parameter. TypedUrlPatterParser guarantee that you will have all required by urlPattern pathVariables and parameters at the moment of handling request.
 ```java
 public class HelloHandler implements RequestHandler {

    @Override
    public Response handle(ResolvedRequest request) {
        int id = request.getPathVariable("id", Integer.class);
        String message = request.getParameter("message", String.class);
        message = "Received " + message + " from " + id;
        return new PlainTextResponse(ResponseCode.OK, message);
    }

}
```
## Request Filter
```java
List<RequestFilter> requestFilters = new ArrayList<>();
RequestFilter authorizationFilter = new RequestFilter("*", new AnyRequestMethodRule(), filterUrlPatternParser, 
    new AuthorizationHandler());
RequestFilter authorizationSecondFilter = new RequestFilter("hello/*",
    new ListOfRequestMethodRule(RequestMethod.GET, RequestMethod.POST), filterUrlPatternParser,
    new AuthorizationSecondFreePassHandler());
requestFilters.add(authorizationFilter);
requestFilters.add(authorizationSecondFilter);
```
Filters work similarly to resolvers, but their purpose is as its name describes to filter. First argument is again url pattern, second is RequestMethodRule interface for which I provide a few handful implementations, third is FilterUrlPatternParser interface for which there is StarSymbolFilterUrlPatternParser and the last of is very similiar to RequestHandler, ToFilterRequestHandler interface. Let's focus first on FilterUrlPatternParser:
```java
public interface FilterUrlPatternParser {
    
    boolean isPrimary(String urlPattern);

    boolean match(String url, String urlPattern);
}
```
When request come to the Server firstly it goes to the primary filters. Primary means, that EVERY url will be matched. Request method is checked separately. In case of StarSymobolFilterUrlPatternParser it understands url patterns as follows:
* "*" primary, so match all 
* "a/b/*" will need two first segments to be equal to a and b, third can be anything
* "a/*/b" similarly, first and third need to be equal, second can be anything
* "a/" url must starts with a then can go anything
* "a/b/" as above, must just need to start with a, then b now
After request is matched it goes through ToFilterRequestHandler of which implementation you must provide:
```java
public interface ToFilterRequestHandler {
    Response handle(Request request);
}
```
