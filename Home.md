# Welcome to the spring-rest-basis wiki!

spring-rest-basis is a utility configuration of spring's RestTemplate when implementing a Restful infrastructure, it includes goodies for ssl, auto translation of variables from java to json, logging

spring-rest-basis is compatible with JDK 7 or higher

## Latest Release

Still in alpha version through github code, soon will be checked in continuous integration with Travis

To add dependency in maven, use the following:
<dependency>
  <groupId>net.zg2pro.utilities</groupId>
  <artifactId>spring-rest-basis</artifactId>
  <version>1.0</version>
</dependency>


## Table of contents

* [LoggingRequestInterceptor](#loggingrequestinterceptor)
* CamelCaseToKebabCaseNamingStrategy

## LoggingRequestInterceptor

Use this class as an interceptor to log every request and response used by your RestTemplate, by default logs will appear looking like:

