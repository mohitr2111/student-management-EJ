# Student Management System — Enterprise Java Lab

A REST API for managing students and their courses, built with **Spring Boot**, **Spring Data JPA**, **MySQL** and **Spring Security**. This repository covers the Enterprise Java Lab experiments 1–9.

---

## Tech Stack

| Component        | Technology                          |
|------------------|-------------------------------------|
| Language         | Java 21                             |
| Framework        | Spring Boot 4.1.1                   |
| Build Tool       | Maven (with Maven Wrapper)          |
| Database         | MySQL                               |
| ORM              | Spring Data JPA / Hibernate         |
| Validation       | Jakarta Bean Validation             |
| Security         | Spring Security (HTTP Basic Auth)   |
| Testing          | JUnit 5, Spring Boot Test, MockMvc  |

---

## Project Structure

```
student-management/
├── .mvn/wrapper/maven-wrapper.properties
├── src/
│   ├── main/
│   │   ├── java/com/example/ucs067/student_management/
│   │   │   ├── StudentManagementApplication.java   # Entry point
│   │   │   ├── Student.java                        # Student entity
│   │   │   ├── Course.java                         # Course entity
│   │   │   ├── config/
│   │   │   │   └── SecurityConfig.java             # Security rules
│   │   │   ├── controller/
│   │   │   │   └── HelloController.java            # REST endpoints
│   │   │   ├── exception/
│   │   │   │   └── GlobalExceptionHandler.java     # Validation error handling
│   │   │   └── repository/
│   │   │       ├── StudentRepository.java
│   │   │       └── CourseRepository.java
│   │   └── resources/
│   │       └── application.properties              # App & DB config
│   └── test/
│       └── java/com/example/ucs067/student_management/
│           └── StudentManagementApplicationTests.java
├── pom.xml
├── mvnw / mvnw.cmd
└── README.md
```

---

## Experiments Covered

| Exp | Topic | Where in the code |
|-----|-------|-------------------|
| 1 | Environment setup: JDK 21, Maven, IDE, MySQL | — |
| 2 | Creating a Spring Boot project with Spring Initializr | `pom.xml`, `StudentManagementApplication.java` |
| 3 | Building REST controllers (`@RestController`, `@GetMapping`) | `/hello`, `/student` in `HelloController` |
| 4 | Connecting to MySQL using Spring Data JPA and entities | `Student.java`, `application.properties` |
| 5 | CRUD operations (GET, POST, PUT, DELETE) | `/students` endpoints |
| 6 | Custom query methods, pagination and sorting | `StudentRepository`, `/students/page`, `/students/sort/name`, `/students/search/...` |
| 7 | Input validation and global exception handling | `@NotBlank`, `@Email`, `@Valid`, `GlobalExceptionHandler` |
| 8 | Entity relationships (One-to-Many / Many-to-One) | `Student` ↔ `Course`, `/students/{id}/courses` |
| 9 | Securing the API with Spring Security, plus unit testing with MockMvc | `SecurityConfig`, `StudentManagementApplicationTests` |

---

## Implementation Steps

1. **Project setup:** Generated the project with Spring Initializr (Web MVC, Data JPA, MySQL Driver, Validation, Security, DevTools).
2. **First endpoint:** Created `HelloController` with a `/hello` endpoint that returns a plain string.
3. **Entity and database:** Created the `Student` entity, mapped to the `students` table, and set up the MySQL connection in `application.properties`. `ddl-auto=update` lets Hibernate create and update the tables automatically.
4. **Repository layer:** Created `StudentRepository`, which extends `JpaRepository`, so the basic CRUD methods come built in.
5. **CRUD APIs:** Added endpoints to create, read, update and delete students, returning `ResponseEntity` with proper status codes such as 404 when a student is not found.
6. **Querying:** Added derived query methods (`findByName`, `findByNameContaining`, `findByEmail`) plus pagination (`Pageable`) and sorting (`Sort`).
7. **Validation:** Added validation annotations on `Student` fields and `@Valid` on request bodies. `GlobalExceptionHandler` (`@RestControllerAdvice`) returns field-wise error messages with HTTP 400.
8. **Relationships:** Created the `Course` entity with a `@ManyToOne` link to `Student` (and `@OneToMany` on the other side). `@JsonManagedReference` / `@JsonBackReference` prevent infinite JSON recursion.
9. **Security:** Configured `SecurityFilterChain`: `/hello` is public and every other endpoint needs HTTP Basic authentication. CSRF is disabled because this is a stateless REST API.
10. **Testing:** Wrote MockMvc tests for the hello endpoint and for validation errors.

---

## How to Run

### Prerequisites
- JDK 21
- MySQL Server running on `localhost:3306`

### 1. Create the database
```sql
CREATE DATABASE studentdb;
```

### 2. Configure credentials
Edit `src/main/resources/application.properties` if your MySQL username or password is different:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=1234
```

### 3. Run the application
```bash
# Linux / macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```
The app starts on **http://localhost:8081**.

### 4. Run tests
```bash
./mvnw test
```

---

## Authentication

Every endpoint except `GET /hello` needs HTTP Basic Auth:

- **Username:** `admin`
- **Password:** `admin123`

In Postman, open **Authorization → Basic Auth** and enter these credentials.

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/hello` | Test endpoint (public) |
| GET    | `/student` | Returns a sample student object |
| GET    | `/students` | List all students |
| GET    | `/students/{id}` | Get a student by ID |
| POST   | `/students` | Add a new student (validated) |
| PUT    | `/students/{id}` | Update a student |
| DELETE | `/students/{id}` | Delete a student |
| GET    | `/students/page?page=0&size=5` | Paginated list |
| GET    | `/students/sort/name` | Students sorted by name |
| GET    | `/students/search/name/{name}` | Exact name search |
| GET    | `/students/search/name/contains/{keyword}` | Partial name search |
| GET    | `/students/search/email/{email}` | Search by email |
| GET    | `/courses` | List all courses |
| POST   | `/students/{studentId}/courses` | Add a course to a student |

### Sample Requests

**Add a student**
```http
POST /students
Content-Type: application/json

{
  "name": "Rahul",
  "email": "rahul@example.com"
}
```

**Add a course to a student**
```http
POST /students/1/courses
Content-Type: application/json

{
  "courseName": "Enterprise Java",
  "credits": 4
}
```

**Validation error response (400)**
```json
{
  "name": "Student name is required",
  "email": "Please provide a valid email address"
}
```

---

## Key Concepts

- **Inversion of Control & Dependency Injection:** Spring creates the repositories and injects them into the controller through constructor injection.
- **Spring Boot auto-configuration:** Minimal setup is needed for the web server, data source and JPA.
- **REST architecture:** Resources are exposed through HTTP methods with meaningful status codes.
- **ORM with JPA/Hibernate:** Java objects map to database tables without writing SQL by hand.
- **Spring Data repositories:** Query methods are generated from method names.
- **Pagination & sorting:** Large datasets are handled efficiently.
- **Bean Validation:** Rules are declared on fields and enforced automatically.
- **Centralized exception handling:** `@RestControllerAdvice` gives consistent error responses.
- **Entity relationships:** One-to-Many / Many-to-One mapping, cascading, and orphan removal.
- **Spring Security:** Authentication, authorization rules, and the security filter chain.
- **Testing:** Integration tests with `@SpringBootTest` and MockMvc.

---

## Learning Outcomes

By the end of these experiments I was able to:

- Set up and structure a Spring Boot application with Maven.
- Design and build RESTful APIs with full CRUD functionality.
- Connect a Java application to a relational database using JPA and Hibernate.
- Write custom queries and implement pagination and sorting.
- Validate user input and handle errors cleanly.
- Model real-world relationships between entities.
- Secure APIs using Spring Security.
- Write automated tests for REST endpoints.
