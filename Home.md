Welcome to the stock wiki!

## What tools do you need for contribution ?

* apache maven (installed and added to system PATH)
* git and a github account (with an ssh key created and added to github account)
* an IDE (e.g. intellij or eclipse) which will import the MAVEN project generated.
* a simple editor for simple tasks (e.g notepad++) and a good command prompt (e.g. cmder or console2)

## How to run the application ?
* in a console run the the following command:
    mvn spring-boot:run -DskipTests

* after application startup, 
    navigate in a browser to http://localhost:8080
  The default login/password is : user/stock. (this can be change in application.properties file)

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
