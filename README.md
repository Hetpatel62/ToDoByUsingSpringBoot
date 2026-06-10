# TodoList Application

A simple Spring Boot Todo List application built with **Spring Boot**, **Thymeleaf**, **Spring Data JPA**, and **MySQL**.

---

## Features

* View all tasks on a single page
* Add new tasks
* Toggle task completion status
* Delete tasks
* Server-side rendered UI with Thymeleaf
* Task persistence using Spring Data JPA and MySQL

---

## Prerequisites

Before running the application, ensure you have:

* Java 23 or later
* Maven
* MySQL Server

---

## Setup

### 1. Create the Database

```sql
CREATE DATABASE `todo-app`;
```

### 2. Configure Database Connection

Update `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/todo-app
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

Set the `DB_PASSWORD` environment variable, or replace `${DB_PASSWORD}` with your MySQL password.

---

## Build and Run

### Linux / macOS

```bash
./mvnw clean package
./mvnw spring-boot:run
```

### Windows (PowerShell / CMD)

```cmd
mvnw.cmd clean package
mvnw.cmd spring-boot:run
```

The application will start at:

```text
http://localhost:8080
```

---

## Usage

1. Open your browser and navigate to:

```text
http://localhost:8080
```

2. Add a new task using the form.
3. Click the Toggle button/link to mark a task as complete or incomplete.
4. Click the Delete button/link to remove a task.

---

## Project Structure

```text
todoapp/
│
├── controller/
│   └── TaskController.java
│
├── service/
│   └── TaskService.java
│
├── repository/
│   └── TaskRepository.java
│
├── model/
│   └── Task.java
│
├── templates/
│   └── tasks.html
│
└── resources/
    └── application.properties
```

### Main Components

| File                   | Description                |
| ---------------------- | -------------------------- |
| TaskController.java    | Handles HTTP requests      |
| TaskService.java       | Contains business logic    |
| TaskRepository.java    | Spring Data JPA repository |
| Task.java              | Task entity model          |
| tasks.html             | Thymeleaf UI template      |
| application.properties | Application configuration  |

---

## Testing

Run the automated tests before deployment to verify the application is functioning correctly.

### Linux / macOS

```bash
./mvnw test
```

### Windows (PowerShell / CMD)

```cmd
mvnw.cmd test
```

### Expected Output

A successful test run will display output similar to:

```text
[INFO] Tests run: X, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

---

## Technologies Used

* Java 23
* Spring Boot
* Spring Data JPA
* Thymeleaf
* MySQL
* Maven

---

## Notes

* `spring.jpa.hibernate.ddl-auto=update` automatically creates or updates database tables.
* Ensure MySQL is running before starting the application.
* If using another database, update the datasource URL and Hibernate dialect accordingly.
* Run tests using `./mvnw test` (Linux/macOS) or `mvnw.cmd test` (Windows) before deployment.

---

## License

This project is intended for learning and development purposes.
