# Spring Boot Employee CRUD API

A RESTful Web Service built with Spring Boot for managing an employee directory. This application provides full CRUD (Create, Read, Update, Delete) capabilities, including support for partial updates, using Spring Data JPA and a MySQL database.

## Tech Stack

*   **Java**
*   **Spring Boot** (Spring Web, Spring Data JPA)
*   **MySQL Database**
*   **Jackson** (Used for mapping PATCH requests)

## Database Setup

Before running the application, ensure you have a local MySQL server running and configured with the following credentials (as specified in `application.properties`):

*   **Database URL:** `jdbc:mysql://localhost:3306/employee_directory`
*   **Username:** `springstudent`
*   **Password:** `springstudent`

You will need an `employee` table in your `employee_directory` database. The application uses Spring Data JPA, which can automatically map to a table structured with `id` (Primary Key), `first_name`, `last_name`, and `email` columns.

## API Endpoints

The REST controller exposes the following endpoints under the `/api` base path:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/api/employees` | Retrieves a list of all employees |
| **GET** | `/api/employees/{id}` | Retrieves a single employee by their ID |
| **POST** | `/api/employees` | Creates a new employee |
| **PUT** | `/api/employees` | Updates an existing employee (full update) |
| **PATCH** | `/api/employees/{id}` | Partially updates an existing employee |
| **DELETE**| `/api/employees/{id}` | Deletes an employee by their ID |

## Key Features

*   **Service Layer Pattern:** Separates the REST controller (`EmployeeRestController`) from data access logic using an intermediate service layer (`EmployeeServiceImpl`).
*   **Spring Data JPA:** Uses `EmployeeRepository` to automatically handle standard database operations without requiring boilerplate DAO implementation code.
*   **Partial Updates (PATCH):** Implements `JsonMapper` to seamlessly apply partial JSON updates to existing employee records without overwriting omitted fields. It also includes safeguard logic to prevent clients from updating an employee's `id`.
*   **Error Handling:** Throws clear `RuntimeException` messages when an employee ID is not found during GET, PATCH, or DELETE operations.

## How to Run

1. Clone the repository to your local machine.
2. Verify your local MySQL server is running with the `springstudent` user.
3. Build and run the project using your IDE or via Maven/Gradle from the command line:
   *   **Maven:** `./mvnw spring-boot:run`
   *   **Gradle:** `./gradlew bootRun`
4. Access the API at `http://localhost:8080/api/employees`.

## Future Enhancements (Optional)

*   **Swagger/OpenAPI UI:** The `application.properties` file contains commented-out properties for SpringDoc. Uncommenting these and adding the dependency will generate interactive API documentation.
*   **Global Exception Handler:** Upgrade the current `RuntimeException` throws to use `@ControllerAdvice` for formatted JSON error responses.

```
