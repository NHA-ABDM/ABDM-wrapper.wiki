This is a lightweight SpringBoot application which mocks ABDM Gateway to provide responses and issue callback urls to Wrapper. This can be handy when actual ABDM Gateway sandbox is down.

### Steps to use this lightweight gateway:

* If you are running Wrapper then stop the application. Make the following changes to [application.properties](src/main/resources/application.properties):
    <br> Uncomment this line `gatewayBaseUrl=http://localhost:8090` and comment `gatewayBaseUrl=https://dev.abdm.gov.in/gateway`
* Bring wrapper up: `docker-compose up --build`
* Install maven if your system does not have that.
* Go to gateway directory: `cd gateway`
* Build the gateway application: `mvn clean install`
* Bring the application up: `mvn spring-boot:run`
* Test your worflows

## Note: This application does not persist any of the patient's contexts such as care contexts, etc. Although, it does store in memory so if you restart this application, all of those contexts will be lost.