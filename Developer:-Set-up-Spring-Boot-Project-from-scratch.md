### Create Java JPA model classes
* Spring Boot Suite Tool does not include JPA tool. Eclipse Neon is used to create the Java model classes from database.

1. Create a new JPA project.
![Create a new JPA project](https://github.com/earthchem/sesar-rest-api/blob/gh-pages/images/CreateJPAProject.png)
1. Enter the project name.
![Enter the project name](https://github.com/earthchem/sesar-rest-api/blob/gh-pages/images/CreateJPAProject2.png)
1. JPA Tools to Generate Entities from Tables.
![JPA Tools to Generate Entities from Tables](https://github.com/earthchem/sesar-rest-api/blob/gh-pages/images/CreateJPAProject3.png)
1. Set Up Database Connection (The window will pop up when the handshake symbol is clicked.
![Set Up Database Connection](https://github.com/earthchem/sesar-rest-api/blob/gh-pages/images/CreateJPAProject6.png)
1. Enter Database Credentials
![Enter Database Credentials](https://github.com/earthchem/sesar-rest-api/blob/gh-pages/images/CreateJPAProject7.png)
1. Select table names for which java model codes will be created
![Select table names](https://github.com/earthchem/sesar-rest-api/blob/gh-pages/images/CreateJPAProject8.png)
1. At this point, all model files should be created.

### Use Spring Boot Initializr to create a maven project
   * https://start.spring.io/
     DevTools, Jersey, Security, JPA, PostgresSQL packages are selected.
![Convert the project to maven project](https://github.com/earthchem/sesar-rest-api/blob/gh-pages/images/ConvertToMavenProject1.png)

![Create Spring Booot maven project](https://github.com/earthchem/sesar-rest-api/blob/gh-pages/images/SpringBootInitializr1.png)

![Create Spring Booot maven project](https://github.com/earthchem/sesar-rest-api/blob/gh-pages/images/SpringBootInitializr2.png)

![Create Spring Booot maven project](https://github.com/earthchem/sesar-rest-api/blob/gh-pages/images/SpringBootInitializr3.png)


### Set up development on Spring Tool Suite
1. Import the above maven project into STS
1. Move all model classes from JPA project into Spring Boot Maven project src/main/java directory.
1. Refactor model into org.earthchem.sesarrestapi package.

