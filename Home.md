Welcome to the stock wiki!

## What tools do you need for contribution ?

* apache maven
* git and a github account 
* an IDE (e.g. intellij or eclipse)
* a simple editor for simple tasks (e.g notepad++) and a good command prompt (e.g. cmder or console2)

## How to run the application ?
in a console run the the following command:
    mvn spring-boot:run -DskipTests
after application startup, 
    navigate in a browser to http://localhost:8080
Default login/password is : user/stock. (this can be change in application.properties file)

## Spring Components of the Architecture ?
Spring initializer was used to build the components of this application:
* Security
* Web
* JPA with Hsql DB
* Integration
* Social with Facebook
* Cache
* Websocket
* Thymyleaf views (alternative to jsp)
* Rest repositories
