# Task 2 — FirstRestAPI

A Spring Boot REST API for creating, retrieving, updating, and deleting products. The project was developed as part of Exercise 16. It progresses from an in-memory repository to a database-backed implementation using Spring Data JPA and an H2 in-memory database.

> **Platform:** Windows 10/11. The instructions, file paths, and terminal commands in this README are written for Windows PowerShell and IntelliJ IDEA on Windows.

## Project features

- REST endpoints that exchange JSON.
- Separate API, request, response, domain, service, repository, and support layers.
- Product request/response mapping.
- Product creation, lookup by ID, listing, update, and deletion.
- A custom `404 Not Found` response when a product ID does not exist.
- OpenAPI/Swagger UI documentation.
- H2 database integration through Spring Data JPA.

## Technologies

- Java 17 (as configured in the project POM)
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- H2 Database
- Maven
- Spring Boot DevTools
- Springdoc OpenAPI / Swagger UI
- IntelliJ IDEA on Windows

## Architecture

The code is organized by responsibility:

- **api** — `ProductController` receives HTTP requests and returns HTTP responses.
- **api.request** — request DTOs such as `ProductRequest` and `UpdateProductRequest`.
- **api.response** — response DTOs such as `ProductResponse`.
- **domain** — the `Product` JPA entity.
- **repository** — `ProductRepository`, which extends `JpaRepository<Product, Long>`.
- **service** — `ProductService`, which contains application/business logic.
- **support** — `ProductMapper` and exception-handling support classes.
- **shared.api.response** — shared error response DTO (`ErrorMessageResponse`).

## Project structure

The following tree uses Windows-style folder separators. It summarizes the application structure; retain the exact package and file names used in the source code when committing the project.

```text
FirstRestAPI\
├── pom.xml
├── mvnw.cmd
└── src\
    ├── main\
    │   ├── java\
    │   │   └── pl\edu\vistula\firstrestapispring\
    │   │       ├── FirstRestApiApplication.java
    │   │       ├── product\
    │   │       │   ├── api\
    │   │       │   │   ├── ProductController.java
    │   │       │   │   ├── request\
    │   │       │   │   │   ├── ProductRequest.java
    │   │       │   │   │   └── UpdateProductRequest.java
    │   │       │   │   └── response\
    │   │       │   │       └── ProductResponse.java
    │   │       │   ├── domain\
    │   │       │   │   └── Product.java
    │   │       │   ├── repository\
    │   │       │   │   └── ProductRepository.java
    │   │       │   ├── service\
    │   │       │   │   └── ProductService.java
    │   │       │   └── support\
    │   │       │       ├── ProductMapper.java
    │   │       │       ├── ProductExceptionAdvisor.java
    │   │       │       ├── ProductExceptionSupplier.java
    │   │       │       └── exception\
    │   │       │           └── ProductNotFoundException.java
    │   │       └── shared\
    │   │           └── api\
    │   │               └── response\
    │   │                   └── ErrorMessageResponse.java
    │   └── resources\
    │       └── application.properties
    └── test\
        └── java\
            └── ...
```

## Requirements for Windows

- Windows 10 or Windows 11.
- JDK 17 (or the JDK version required by the project's `pom.xml`).
- IntelliJ IDEA (recommended for this exercise).
- Git for Windows (only if you plan to publish the project on GitHub).

Check that Java is available by opening **Windows PowerShell** and running:

```powershell
java -version
```

## Run the application on Windows

### Option A — IntelliJ IDEA

1. Open the `FirstRestAPI` project folder in IntelliJ IDEA.
2. Allow IntelliJ IDEA to import the Maven project and download its dependencies.
3. If dependencies do not load, right-click `pom.xml` in the Project panel and select **Maven → Reload Project**.
4. Open `FirstRestApiApplication.java`.
5. Click the green Run icon next to the class or its `main` method.
6. Wait until the Run console reports that the application has started.

### Option B — Windows PowerShell

1. Open the `FirstRestAPI` folder in File Explorer.
2. Open that folder in Windows PowerShell.
3. Run the Maven Wrapper command from the project root:

```powershell
.\mvnw.cmd spring-boot:run
```

The API uses port `8080` by default. To stop the application, press `Ctrl + C` in PowerShell or use the Stop control in IntelliJ IDEA.

## REST API endpoints

Base URL:

```text
http://localhost:8080
```

| Method | Endpoint | Description | Successful response |
|---|---|---|---|
| `POST` | `/api/v1/products` | Create a product | `201 Created` |
| `GET` | `/api/v1/products/{id}` | Find a product by ID | `200 OK` |
| `GET` | `/api/v1/products` | List all products | `200 OK` |
| `PUT` | `/api/v1/products/{id}` | Update a product | `200 OK` |
| `DELETE` | `/api/v1/products/{id}` | Delete a product | `204 No Content` |

### Create a product

In Postman, choose `POST`, enter the URL below, and select **Body → raw → JSON**:

```text
http://localhost:8080/api/v1/products
```

Request body:

```json
{
  "name": "First Product"
}
```

Example response (`201 Created`):

```json
{
  "id": 1,
  "name": "First Product"
}
```

### Find a product by ID

```text
GET http://localhost:8080/api/v1/products/1
```

### List all products

```text
GET http://localhost:8080/api/v1/products
```

### Update a product

In Postman, choose `PUT`, use the URL below, and select **Body → raw → JSON**:

```text
http://localhost:8080/api/v1/products/1
```

Example request body:

```json
{
  "name": "Updated Product",
  "id": 1
}
```

The response contains the updated product (`200 OK`). The ID in the URL identifies the resource being updated.

### Delete a product

```text
DELETE http://localhost:8080/api/v1/products/1
```

A successful deletion returns `204 No Content` and an empty response body.

### Not-found behavior

When a requested product ID does not exist, the API returns `404 Not Found` with an error message similar to:

```json
{
  "message": "Product with id 999 not found"
}
```

## API documentation

When the application is running, open Swagger UI in a Windows browser:

```text
http://localhost:8080/swagger-ui/index.html
```

The generated OpenAPI document is available at:

```text
http://localhost:8080/v3/api-docs
```

Swagger UI can be used to inspect and send requests to the endpoints.

## H2 database

The project uses an H2 in-memory database. The configuration in `src\main\resources\application.properties` includes:

```properties
spring.h2.console.enabled=true
spring.h2.console.path=/console/
spring.datasource.url=jdbc:h2:mem:testdb
logging.level.org.hibernate.SQL=DEBUG
```

Open the H2 Console in a Windows browser while the application is running:

```text
http://localhost:8080/console
```

Use these connection details:

| Setting | Value |
|---|---|
| JDBC URL | `jdbc:h2:mem:testdb` |
| User name | `sa` |
| Password | Leave empty, unless changed locally |

To inspect the stored products, run this SQL statement in the H2 Console:

```sql
SELECT * FROM PRODUCTS;
```

**Important:** `jdbc:h2:mem:testdb` is an in-memory database. Its data is temporary and is cleared when the Spring Boot application stops. This is expected for this exercise and is not durable production storage.

## Testing workflow

The endpoints can be tested using Postman or Swagger UI on Windows. A useful verification sequence is:

1. Send `POST` to create a product.
2. Run `SELECT * FROM PRODUCTS;` in the H2 Console to confirm the row exists.
3. Send `GET` by ID and `GET` all to retrieve product data.
4. Send `PUT` to update the product, then run the SQL query again to confirm the changed name.
5. Send `DELETE` for the product, then run the SQL query again to confirm the row has been removed.
6. Request a non-existing ID to verify the `404 Not Found` handling.

## Exercise reference

Exercise 16, Tasks 2.A–2.H: build a product REST API, add Swagger/OpenAPI, implement create/read/update/delete operations, handle missing products, and migrate the repository from an in-memory `HashMap` to Spring Data JPA with H2.
