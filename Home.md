# Welcome to the spring-rest-basis wiki!

spring-rest-basis is a utility configuration of spring's RestTemplate when implementing a Restful infrastructure, it includes goodies for ssl, auto translation of variables from java to json, logging

spring-rest-basis is compatible with JDK 8 or higher

## Latest Release

To add dependency in maven, use the following:
```xml
<dependency>
  <groupId>com.github.zg2pro</groupId>
  <artifactId>spring-rest-basis</artifactId>
  <version>v.x</version>
</dependency>
```
Replace v.x by the lastest version number, check central maven


## Table of contents

* [LoggingRequestInterceptor / LoggingRequestFactoryFactory](#loggingrequestinterceptor-and-loggingrequestfactoryfactory)
* [CamelCaseToKebabCaseNamingStrategy](#camelcasetokebabcasenamingstrategy)
* [RestTemplateErrorHandler](#resttemplateerrorhandler)
* [Zg2proRestTemplate streaming features](#zg2proresttemplate-files-streaming-features)
* [PreAuthorizeAllRemoteStrategy](#preAuthorizeAllRemoteStrategy)

## LoggingRequestInterceptor and LoggingRequestFactoryFactory

Use this class as an interceptor to log every request and response used by your RestTemplate, by default logs will appear looking like:
```logs
2017-08-10 13:48:15.645  INFO 11696 --- [           main] n.z.u.s.r.i.LoggingRequestInterceptor    : ===========================request begin================================================
2017-08-10 13:48:15.645  INFO 11696 --- [           main] n.z.u.s.r.i.LoggingRequestInterceptor    : URI : http://localhost:55647/testLogger
2017-08-10 13:48:15.645  INFO 11696 --- [           main] n.z.u.s.r.i.LoggingRequestInterceptor    : Method : GET
2017-08-10 13:48:15.645  INFO 11696 --- [           main] n.z.u.s.r.i.LoggingRequestInterceptor    : Request Body : 
2017-08-10 13:48:15.645  INFO 11696 --- [           main] n.z.u.s.r.i.LoggingRequestInterceptor    : ==========================request end================================================
2017-08-10 13:48:15.660  INFO 11696 --- [           main] n.z.u.s.r.i.LoggingRequestInterceptor    : ============================response begin==========================================
2017-08-10 13:48:15.660  INFO 11696 --- [           main] n.z.u.s.r.i.LoggingRequestInterceptor    : status code: 200
2017-08-10 13:48:15.660  INFO 11696 --- [           main] n.z.u.s.r.i.LoggingRequestInterceptor    : status text: null
2017-08-10 13:48:15.660  INFO 11696 --- [           main] n.z.u.s.r.i.LoggingRequestInterceptor    : Response Body : hello zg2pro!
2017-08-10 13:48:15.660  INFO 11696 --- [           main] n.z.u.s.r.i.LoggingRequestInterceptor    : =======================response end=================================================
```

integrate this utility by adding it as an interceptor to a spring RestTemplate, in the following manner:
```java
List<ClientHttpRequestInterceptor> lInterceptors = new ArrayList<>();
lInterceptors.add(new LoggingRequestInterceptor());
SimpleClientHttpRequestFactory chrf = new SimpleClientHttpRequestFactory();
chrf.setOutputStreaming(false);
restTemplate.setRequestFactory(new InterceptingClientHttpRequestFactory(
       new BufferingClientHttpRequestFactory(chrf),
       lInterceptors
));
```
**OR**

quicker: LoggingRequestFactoryFactory helps you skip the above code if you need, then, to produce a LoggingRequestFactory, just do 
```java
restTemplate.setRequestFactory(LoggingRequestFactoryFactory.build());
```

and add an slf4j implementation to your framework like log4j.

## CamelCaseToKebabCaseNamingStrategy

naming strategy in your spring-web RestTemplate configuration, and it will help you turning camelCase to kebab automatically without using any JsonProperty annotation. 
It works fine if you want to do REST-XML too.

Integrate the utility by adding it to the Jackson ObjectMapper you use for all your serializations:
```java
ObjectMapper jsonMapper = new ObjectMapper();
jsonMapper.setPropertyNamingStrategy(new CamelCaseToKebabCaseNamingStrategy());
List<HttpMessageConverter<?>> messageConverters = new ArrayList<>();
MappingJackson2HttpMessageConverter jackson2Http = new MappingJackson2HttpMessageConverter(jsonMapper);
messageConverters.add(0, jackson2Http);
restTemplate.setMessageConverters(messageConverters);
```

## RestTemplateErrorHandler

This handler implementing org.springframework.web.client.ResponseErrorHandler enables java exceptions transmission from server side
 to client side. You will have the complete stack trace + Depending on whether the exception raised server side is available in the classpath of your client virtual machine,
 an actual instance of the exception class.<br/>
id est: <br/>
let's throw "new LambdaException(msg)" anywhere server side, now:<br/>
__case 1__ : LambdaException.class is NOT available in your client classpath. Then calling your spring RestTemplate (or Zg2proRestTemplate) will therefore throw a "RestTemplateException" having a "StackTracedException" as a cause. This StackTracedException contains in its stacktrace all the elements (description and line numbers) of the original LambdaException.<br/>
__case 2__ : LambdaException.class is available in your client classpath, everything from case 1 still happens + the StackTracedException cause is a LambaException.

example using it client side: 
```java
try {
  restTemplate.getForObject("your-service-url", ReturnedStructure.class);
} catch (RestTemplateException rte) {
  StackTracedException ste = (StackTracedException) rte.getCause();
  LambdaException le = (LambdaException) ste.getCause();
  throw le;
}
```

Declaring the RestTemplateErrorHandler is pretty straight forward, just
```java
restTemplate.setErrorHandler(new RestTemplateErrorHandler());
```
and on your server-side, create this kind of class decorated with org.springframework.web.bind.annotation.ControllerAdvice, inside a package read by your spring component scan:
```java
@ControllerAdvice
class ServiceAdvisor extends Zg2proRestServerExceptionsHandler {
}
```


## Zg2proRestTemplate files streaming features

2 exchange methods series have been added to a classic spring RestTemplate :

1- The **Path getForObject(...)** methods, streaming downloads of files on jvm's host disk<br/>
2- The **<T> T postForPath(...)** methods, streaming uploads of files located on a disk toward the rest server

These two methods help dealing with big files (up to several GB as long as there is no session timeout from the server), which
was not well managed in spring's RestTemplate. Using these two methods, you'll avoid overwhelming your java memory or host's RAM memory, 
using your disk, and will also manage better great traffic of files on your system.

Using it should not be too hard, just use a Path object as an argument of the method when you want to upload a file, and call the right
method, retrieving a Path object when you want to download.

## PreAuthorizeAllRemoteStrategy

This class will help you to check upon each build (if you use it jointly with
a maven plugin) or upon each app start (if you want to declare a bean in spring configuration)
whether all your remote methods have been secured with a set of permissions

Conditions to make it work: your remote signatures must be placed in a
dedicated interface suffixed with "Remote" your local signatures must be
placed in an interface suffixed with "Local" however you can always extend
Remote or Local to have intermediary interfaces before declaring your
implementing class (for instance HelloWorldServiceImpl implements
HelloWorldServiceWebService, HelloWorldServiceLocal and
HelloWorldServiceWebService extends HelloWorldServiceRemote).

You should also implement org.springframework.security.access.expression.method.MethodSecurityExpressionOperations
as well as org.springframework.security.access.expression.method.MethodSecurityExpressionHandler, this will help
you binding your annotations using a permissions enumeration, to the usage of PreAuthorize.

After the class is built, just run processVerification().