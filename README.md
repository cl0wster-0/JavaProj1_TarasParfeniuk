# JavaProj1_TarasParfeniuk

Task 1 for the Java course at Vistula University.
Author: Taras Parfeniuk, 76609

## What the app does

This is my first Spring Boot application. It is a small web app with one controller
and two endpoints:

* `/` returns a plain text message directly from the controller method.
* `/greeting` shows an HTML page rendered by Thymeleaf. It reads an optional `name`
  parameter from the URL, for example `/greeting?name=Taras`. If the parameter is not
  given, the app uses `World`.

Spring Boot starts an embedded Tomcat server, so after running the app it is available
at http://localhost:8080.

## Technologies

* Java 27
* Spring Boot 4.2.0 (`spring-boot-starter-webmvc`, `spring-boot-starter-thymeleaf`)
* Thymeleaf for the HTML template
* Lombok
* Maven, with the Maven Wrapper included in the project
* JUnit 5 for the test
* Git and IntelliJ IDEA

## Project files

```
src/main/java/pl/edu/vistula/JavaProj1_TarasParfeniuk/
    JavaProj1TarasParfeniukApplication.java   main class, @SpringBootApplication
    controller/HelloController.java           the controller with both endpoints

src/main/resources/
    application.properties                    configuration
    static/images/666.png                     image used on the greeting page
    templates/greeting.html                   Thymeleaf template
```

## How to run

```
mvnw.cmd spring-boot:run
```

On Linux or macOS use `./mvnw spring-boot:run` instead. Java 27 is needed, Maven is not,
because the wrapper is in the project.

Then open http://localhost:8080 in a browser.

To run the test:

```
mvnw.cmd test
```

The test `JavaProj1TarasParfeniukApplicationTests` checks that the Spring context starts
without errors.

## Screenshots

### 1. Text response from the controller

`http://localhost:8080/`

The method `hello()` is annotated with `@ResponseBody`, so Spring writes the returned
string straight into the response instead of looking for a view.

![Root page](docs/screenshots/01-root.png)

### 2. Greeting page without a parameter

`http://localhost:8080/greeting`

There is no `name` in the URL, so the default value `World` is used. The image on the page
is loaded from the `static` folder.

![Greeting page with the default name](docs/screenshots/02-greeting-default.png)

### 3. Greeting page with a parameter

`http://localhost:8080/greeting?name=Taras`

The value from the URL is taken by `@RequestParam`, put into the `Model` and Thymeleaf
inserts it into the page, so the greeting changes.

![Greeting page with the name from the URL](docs/screenshots/03-greeting-name.png)
