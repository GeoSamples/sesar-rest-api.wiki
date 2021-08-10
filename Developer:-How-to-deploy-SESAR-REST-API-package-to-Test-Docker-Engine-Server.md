### Preparation
* Build the sesar-rest-api package. [See Here](https://github.com/earthchem/sesar-rest-api/wiki/Developer:-Build-SESAR-REST-API-package-using-Spring-Tool-Suite-4).
* Check newly built sesar-rest-api on local machine. [See Here](https://github.com/earthchem/sesar-rest-api/wiki/Developer:-How-to-run-SESAR-REST-API-app)
### Deploy as Docker container
* Upload the docker image Docker Hub
  ~~~ 
  docker login
  docker push  earthchemrepo/sesar-rest-api:version_num
  ~~~
* Deploy the docker image as container on test Docker server
  * Login to your Test Docker Engine Server and do the following
  ~~~
  ssh username@docker_engine_server_name
  docker login
  docker pull earthchemrepo/sesar-rest-api:version_num
  ~~~
  * Create a docker-compose file as following and name it as 'docker-compose.sesar-rest-api.yml'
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
  docker-compose -f docker-compose.sesar-rest-api.yml up &
  ~~~
### Check the swagger documentation for the REST API below.
  * http://yourdomain:8080/swagger-ui.html