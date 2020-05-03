# GraphQL with Spring Boot
%TOC%
***

## Introduction
Traditional REST APIs are difficult to maintain when you have frequently changing requirements. Web APIs may end up serving too much or too less data. 

Another limitation with REST API is, if client needs to fetch multiple resources, it has to make multiple calls OR server has to introduce new API which combines multiple resources and sends to client which client may not always require.

GraphQL provides the flexibility to client to choose what it needs. It also provides the ability to fetch multiple resources in a single API call.

***

## Pre-requisites
* JDK
* IDE(IntelliJ/Eclipse/Any)

***

## Project setup instructions
* Use spring initializr to quickly setup sample project with all necessary dependencies(https://start.spring.io/).
  
* For GraphQL, add below dependency:

**_Maven:_**
````
<dependency>
    <groupId>com.graphql-java</groupId>
    <artifactId>graphql-spring-boot-starter</artifactId>
    <version>7.0.1</version>
</dependency>
````
**_Gradle_**
````
implementation 'com.graphql-java-kickstart:graphql-spring-boot-starter:7.0.1'
````

***
## Defining the schema
GraphQL works with schema definitions to serve client requests. Theses schemas have to be defined in files with extenstions `.graphqls` and can be present anywhere on the classpath. Spring boot automatically locates these schema files.

### Type Schema
GraphQL queries work on schemas for an API. For example, below schema represents [Employee](https://github.com/amberpan/graphql/blob/master/src/main/java/com/sample/graphql/model/Employee.java) model.
````
type Employee {
    employeeId: Int!
    firstName: String
    address: Address
}
````
Here, employeeId, firstName and address represents fields defined in Employee model. Address is a composite field which represents another type.
````
type Address{
    city: String
    state: String
    country: String
    zip: Int!
}
````
**"!"** means the field is **required**. 

### Query
Queries are like the REST endpoints which cater user requests. However, GraphQL typically exposes only one endpoint `http://<host>:<port>/graphql`. Client has to send more data(query) in body/query parameters for what it needs.
Sample query configurations:

````
type Query{
    employee(employeeId: Int): Employee
    city(city: String): Address
}
````
Here, employee is query name which accepts integer employeeId and returns Employee object. Same can be tested with below input in API call
````
query{
    employee(employeeId: 1){
        employeeId
        address{
            city
            
        }
    }
}
````
Above query returns employee with ID=1 with **only selected elements** to client i.e. employeeId and city from address. 
Sample response:
````
{
    "data": {
        "employee": {
            "employeeId": 1,
            "address": {
                "city": "ABC"
            }
        }
    }
}
````