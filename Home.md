# Welcome to the spring-rest-basis wiki!

spring-rest-basis is a utility configuration of spring's RestTemplate when implementing a Restful infrastructure, it includes goodies for ssl, auto translation of variables from java to json, logging

spring-rest-basis is compatible with JDK 7 or higher

## Latest Release

Still in alpha version through github code, soon will be checked in continuous integration with Travis

To add dependency in maven, use the following:
```xml
<dependency>
  <groupId>net.zg2pro.utilities</groupId>
  <artifactId>spring-rest-basis</artifactId>
  <version>1.0</version>
</dependency>
```

## Table of contents

* [LoggingRequestInterceptor](#loggingrequestinterceptor)
* CamelCaseToKebabCaseNamingStrategy

## LoggingRequestInterceptor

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
```

integrate this utility by adding it as an interceptor to a spring RestTemplate, in the following manner:
```java
List<ClientHttpRequestInterceptor> lInterceptors = new ArrayList<>();
        //spring boot default log level is info
        lInterceptors.add(new LoggingRequestInterceptor());
        SimpleClientHttpRequestFactory chrf = new SimpleClientHttpRequestFactory();
        chrf.setOutputStreaming(false);
        restTemplate.setRequestFactory(new InterceptingClientHttpRequestFactory(
                new BufferingClientHttpRequestFactory(chrf),
                lInterceptors
));
```

##CamelCaseToKebabCase
