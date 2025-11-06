# What is OpenAPI
OpenAPI Specification (formerly Swagger Specification) is an API description format for REST APIs. An OpenAPI file allows you to describe your entire API. [link](https://swagger.io/docs/specification/v3_0/about/)

We are going to use [springdoc-openapi v2.8.14](https://springdoc.org/) for Maven

<br>

## Where to find the docs
Documentation for each endpoint can be accessed ***after the backend is running**: 
 * [swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html#/) 
 * https://localhost:8080/swagger-ui/index.html 

_Should this be hosted somewhere other than localhost, please provide specific ip address._

<br>

## Download the docs
Should you want to have the documentation on your own system, one can download it from:
 * [v3/api-docs.yaml](http://localhost:8080/v3/api-docs.yaml)
 * http://localhost:8080/v3/api-docs.yaml

_Should this be hosted somewhere other than localhost, please provide specific ip address._

<br>

### Implementation ( Maven specific )
in pom.xml add:
```
<dependency>
  <groupId>org.springdoc</groupId>
  <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
  <version>2.8.14</version>
</dependency>
```

_Implementation done by following the [official docs](https://springdoc.org/)._