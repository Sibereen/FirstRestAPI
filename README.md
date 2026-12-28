Task 2 — FirstRestAPI
A Spring Boot REST API for creating, retrieving, updating, and deleting products. This project was developed for Exercise 16, Tasks 2.A–2.H. It starts with a layered REST API and progresses from an in-memory repository to Spring Data JPA with an H2 in-memory database.
> **Platform:** Windows 10/11. The setup, file paths, and commands below are for Windows PowerShell and IntelliJ IDEA on Windows.
Application description
The application exposes product endpoints that accept and return JSON. A `ProductController` receives HTTP requests, delegates business logic to `ProductService`, and uses `ProductMapper` to convert between request DTOs, the `Product` entity, and response DTOs.
The final version uses Spring Data JPA and Hibernate to persist `Product` entities in an H2 in-memory database. Missing product IDs are handled by a custom exception handler and returned as `404 Not Found` JSON responses.
Technologies used
Java 17 (configured in the Maven project)
Spring Boot
Spring Web / Spring MVC
Spring Data JPA
Hibernate ORM
H2 Database
Maven and the Maven Wrapper
Spring Boot DevTools
Springdoc OpenAPI / Swagger UI
IntelliJ IDEA and Postman (Windows)
Main features
Create a product from a JSON request.
Retrieve one product by ID.
Retrieve all products.
Update an existing product.
Delete an existing product.
Return a structured `404 Not Found` response for an unknown product ID.
Generate API documentation with Swagger UI / OpenAPI.
Store products through Spring Data JPA in the H2 in-memory database.
Screenshots — application in action
These screenshots illustrate the REST API use cases and the database changes produced by the API. All image files are included in this repository under `screenshots\`.
1. Spring Data JPA repository and Hibernate table creation
The repository extends `JpaRepository<Product, Long>`. The IntelliJ Run window shows Hibernate creating the `products` table at application startup.
![ProductRepository extending JpaRepository and Hibernate creating the products table](screenshots/01-jpa-repository-and-hibernate-table-creation.jpg)
2. Create a product — POST (`201 Created`)
![Postman creating a product and receiving 201 Created](screenshots/02-postman-create-product-201.jpg)
3. Retrieve a product by ID — GET (`200 OK`)
![Postman retrieving a product by ID](screenshots/03-postman-get-product-by-id-200.jpg)
4. Retrieve all products — GET (`200 OK`)
![Postman retrieving the product collection](screenshots/04-postman-get-all-products-200.jpg)
5. Unknown product ID — JSON not-found response
The application returns a JSON error message when a requested product ID does not exist. The response body shown below contains the custom not-found message.
![Browser showing the JSON not-found response for a nonexistent product](screenshots/05-unknown-product-error-response.jpg)
6. H2 database after product creation
The `SELECT * FROM PRODUCTS;` result shows the inserted product row.
![H2 PRODUCTS table after product insertion](screenshots/06-h2-after-product-insert.jpg)
7. H2 database after product update
The same row now contains the updated product name, confirming the update in the database.
![H2 PRODUCTS table after product update](screenshots/07-h2-after-product-update.jpg)
8. H2 database after product deletion
The `PRODUCTS` table remains, but the query returns no rows after deletion.
![H2 PRODUCTS table after product deletion showing no rows](screenshots/08-h2-after-product-delete.jpg)
Architecture
The source code is divided by responsibility:
`product.api` — `ProductController`, which handles HTTP requests and responses.
`product.api.request` — request DTOs such as `ProductRequest` and `UpdateProductRequest`.
`product.api.response` — response DTO such as `ProductResponse`.
`product.domain` — the `Product` JPA entity.
`product.repository` — `ProductRepository`, extending `JpaRepository<Product, Long>`.
`product.service` — `ProductService`, containing application logic.
`product.support` — `ProductMapper`, exception supplier, exception advisor, and custom exception.
`shared.api.response` — shared error response DTO (`ErrorMessageResponse`).
Project structure
```text
FirstRestAPI\
├── README.md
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
Requirements — Windows
Windows 10 or Windows 11
JDK 17
IntelliJ IDEA
Git for Windows (to publish the project on GitHub)
Postman (optional; Swagger UI can also be used to send requests)
Check Java from Windows PowerShell:
```powershell
java -version
```
Run the application on Windows
Option A — IntelliJ IDEA
Open the `FirstRestAPI` project folder in IntelliJ IDEA.
Allow IntelliJ IDEA to import Maven dependencies.
If dependencies do not load, right-click `pom.xml` in the Project panel and select Maven → Reload Project.
Open `FirstRestApiApplication.java`.
Click the green Run icon next to the class or its `main` method.
Wait until the Run console reports that the application has started.
Option B — Windows PowerShell
Open the `FirstRestAPI` folder in File Explorer.
Open Windows PowerShell in that folder.
Run:
```powershell
.\mvnw.cmd spring-boot:run
```
The API uses port `8080` by default. To stop it, press `Ctrl + C` in PowerShell or click Stop in IntelliJ IDEA.
REST API endpoints
Base URL:
```text
http://localhost:8080
```
Method	Endpoint	Purpose	Successful status
`POST`	`/api/v1/products`	Create a product	`201 Created`
`GET`	`/api/v1/products/{id}`	Find one product by ID	`200 OK`
`GET`	`/api/v1/products`	List all products	`200 OK`
`PUT`	`/api/v1/products/{id}`	Update a product	`200 OK`
`DELETE`	`/api/v1/products/{id}`	Delete a product	`204 No Content`
Example: create a product
In Postman, choose `POST`, enter the URL, then select Body → raw → JSON:
```text
http://localhost:8080/api/v1/products
```
```json
{
  "name": "First Product"
}
```
Example response:
```json
{
  "id": 1,
  "name": "First Product"
}
```
Example: find a product by ID
```text
GET http://localhost:8080/api/v1/products/1
```
Example: list all products
```text
GET http://localhost:8080/api/v1/products
```
Example: update a product
Choose `PUT` and use:
```text
http://localhost:8080/api/v1/products/1
```
Example JSON body:
```json
{
  "name": "Updated Product",
  "id": 1
}
```
Example: delete a product
```text
DELETE http://localhost:8080/api/v1/products/1
```
A successful deletion returns `204 No Content` with an empty response body.
Not-found behavior
A request for a product ID that does not exist returns `404 Not Found` with a JSON error message, for example:
```json
{
  "message": "Product with id 999 not found"
}
```
Swagger UI / OpenAPI
With the application running, open Swagger UI in a Windows browser:
```text
http://localhost:8080/swagger-ui/index.html
```
The generated OpenAPI JSON is available at:
```text
http://localhost:8080/v3/api-docs
```
H2 database
The H2 in-memory database configuration in `src\main\resources\application.properties` is:
```properties
spring.h2.console.enabled=true
spring.h2.console.path=/console/
spring.datasource.url=jdbc:h2:mem:testdb
logging.level.org.hibernate.SQL=DEBUG
```
Open the H2 Console while Spring Boot is running:
```text
http://localhost:8080/console
```
Use these connection details:
Setting	Value
JDBC URL	`jdbc:h2:mem:testdb`
User name	`sa`
Password	Leave empty, unless changed locally
To inspect products, execute:
```sql
SELECT * FROM PRODUCTS;
```
Note: `jdbc:h2:mem:testdb` is an in-memory database. Its data is temporary and is cleared when the Spring Boot application stops. This is expected for this exercise.
Verification workflow
Send `POST` to create a product.
Run `SELECT * FROM PRODUCTS;` in H2 Console and confirm the row exists.
Use `GET` by ID and `GET` all to retrieve product data.
Send `PUT` to update the product and run the SQL query again to confirm the changed name.
Send `DELETE` to remove the product and run the SQL query again to confirm the row is gone.
Request an unknown ID to verify the `404 Not Found` handling.
Exercise reference
Exercise 16, Tasks 2.A–2.H: build a product REST API, add Swagger/OpenAPI, implement create/read/update/delete operations, handle missing products, and migrate the repository from an in-memory `HashMap` to Spring Data JPA with H2.
