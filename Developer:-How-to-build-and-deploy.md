### Check out sesar-rest-api source code
Follow the instruction below to check out the source code.
* https://github.com/earthchem/sesar-rest-api/wiki/Developer:-How-to-check-out-SESAR-REST-API-repo-using-git-ssh
### Build and Deploy as a standalone package
#### There are two methods to build the package as a standalone package. You can build from command line or Spring Boot Suite
* Build the package from command line
```
  cd your-package-source-dir   (where top pom.xml located)
  mvn package
```
** Build the package using Spring Boot Suite

*** Follow the detail document below.

* Deploy the package to Tomcat
```
  cp your-build-package.jar to $TomcatHome/webapps
  restart tomcat when needed
```
### Build and Deploy as Docker container
* Build the docker image
 
  The docker container named as 'earthchemrepo/sesar-rest-api:version_num' will be created.
* Register the docker image
  Docker login to earthchemrepo Docker Hub repository and upload the image as below.
  ~~~  
  docker push  earthchemrepo/sesar-rest-api:0.0.2 
  ~~~
* Deploy the docker image as container
  * Login to your Docker Engine Server and do the following
  ~~~
  docker login
  ~~~
  * Retrieve the docker image.
  ~~~
  docker pull earthchemrepo/sesar-rest-api:version_num
  ~~~
  * Create a docker-compose file as following and name it as 'docker-compose.sesar-api.yml'
  ~~~
  version: '3'
  services:
    sesar:
      image: earthchemrepo/sesar-rest-api:0.0.2
      container_name: sesar_api_0.0.2
      ports:
       - "8080:8080"
      volumes:
       - $PWD:/tmp
  ~~~
  The container will run on port 8080 and it binds to internal container port 8080.
  * Run the following command
  ~~~
  docker-compose -f docker-compose.sesar-api.yml up &
  ~~~
### Check the swagger documentation for the REST API below.
  * http://yourdomain:8080/swagger-ui.html
### We deployed a copy REST API below.
  * http://grg-doc-dev.ldeo.columbia.edu:8080/swagger-ui.html