# Student Management REST API (Spring Boot)

**GitHub Repo:** https://github.com/mohammadjahidulislam/StudentAPI-IT24018

## Student Information

| Field | Details |
|-------|---------|
| Name | Md Jahidul Islam |
| Student ID | IT24018 |
| Department | ICT |
| University | Mawlana Bhashani Science and Technology University |

---

## 1. Introduction

This project is a simple RESTful web application built with **Java**, **Spring Boot**, **Spring Web** and **Maven**. It manages student information and supports CRUD (Create, Read, Update, Delete) operations through REST API endpoints. Student data is stored in memory using a `LinkedHashMap`, so no database is needed. The APIs are tested with **Postman**.

**Technologies used**

| Technology | Purpose |
|------------|---------|
| Java 17 | Programming language |
| Spring Boot 3.3.5 | Application framework |
| Spring Web | REST controller support |
| Spring Validation | Input validation |
| Maven | Build and dependency management |
| Postman | API testing |
| IntelliJ IDEA | IDE |

---

## 2. Project Structure

```
student-api/
├── pom.xml
├── README.md
├── postman_collection.json
├── screenshots/
└── src/main/
    ├── java/com/example/studentapi/
    │   ├── StudentApiApplication.java
    │   ├── model/
    │   │   └── Student.java
    │   └── controller/
    │       └── StudentController.java
    └── resources/
        └── application.properties
```

| File | Description |
|------|-------------|
| `StudentApiApplication.java` | Main class that starts the Spring Boot application |
| `Student.java` | Model class with fields and validation rules |
| `StudentController.java` | REST controller with all CRUD endpoints |
| `application.properties` | Application configuration (port 8080) |
| `pom.xml` | Maven dependencies and build setup |

---

## 3. Class Diagram

```mermaid
classDiagram
    class StudentApiApplication {
        +main(String[] args) void
    }

    class Student {
        -Integer id
        -String name
        -String email
        -String department
        -String semester
        +Student()
        +Student(Integer id, String name, String email, String department, String semester)
        +getId() Integer
        +setId(Integer id) void
        +getName() String
        +setName(String name) void
        +getEmail() String
        +setEmail(String email) void
        +getDepartment() String
        +setDepartment(String department) void
        +getSemester() String
        +setSemester(String semester) void
    }

    class StudentController {
        -Map~Integer, Student~ students
        +addStudent(Student student) ResponseEntity
        +getAllStudents() ResponseEntity
        +getStudentById(Integer id) ResponseEntity
        +updateStudent(Integer id, Student updated) ResponseEntity
        +deleteStudent(Integer id) ResponseEntity
        +handleValidation(MethodArgumentNotValidException ex) ResponseEntity
    }

    StudentApiApplication ..> StudentController : component scan
    StudentController "1" o-- "*" Student : stores
```

**Text version (if the diagram does not render):**

```
+---------------------------+        +------------------------------------------+
| StudentApiApplication     |        | StudentController                        |
+---------------------------+        +------------------------------------------+
| + main(args): void        |------->| - students: Map<Integer, Student>        |
+---------------------------+        +------------------------------------------+
                                     | + addStudent(student)                    |
                                     | + getAllStudents()                       |
                                     | + getStudentById(id)                     |
                                     | + updateStudent(id, updated)             |
                                     | + deleteStudent(id)                      |
                                     | + handleValidation(ex)                   |
                                     +--------------------+---------------------+
                                                          | 1 .. *
                                                          v
                                     +------------------------------------------+
                                     | Student                                  |
                                     +------------------------------------------+
                                     | - id: Integer                            |
                                     | - name: String                           |
                                     | - email: String                          |
                                     | - department: String                     |
                                     | - semester: String                       |
                                     +------------------------------------------+
                                     | + getters / setters                      |
                                     +------------------------------------------+
```

---

## 4. API Endpoints

| HTTP Method | Endpoint | Description | Success Status | Error Status |
|-------------|----------|-------------|----------------|--------------|
| POST | `/api/students` | Add a student | 201 Created | 400 Bad Request, 409 Conflict |
| GET | `/api/students` | Get all students | 200 OK | - |
| GET | `/api/students/{id}` | Get student by ID | 200 OK | 404 Not Found |
| PUT | `/api/students/{id}` | Update student | 200 OK | 400 Bad Request, 404 Not Found |
| DELETE | `/api/students/{id}` | Delete student | 200 OK | 404 Not Found |

**Sample JSON (POST / PUT body and response)**

```json
{
  "id": 101,
  "name": "Rahim Ahmed",
  "email": "rahim@gmail.com",
  "department": "CSE",
  "semester": "5th"
}
```

---

## 5. Source Code

### 5.1 pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.5</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>student-api</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>student-api</name>
    <description>Student Management REST API</description>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

### 5.2 application.properties

```properties
spring.application.name=student-api
server.port=8080
```

### 5.3 StudentApiApplication.java

```java
package com.example.studentapi;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class StudentApiApplication {
    public static void main(String[] args) {
        SpringApplication.run(StudentApiApplication.class, args);
    }
}
```

### 5.4 Student.java (Model)

```java
package com.example.studentapi.model;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;

public class Student {

    @NotNull(message = "ID is required")
    private Integer id;

    @NotBlank(message = "Name is required")
    private String name;

    @NotBlank(message = "Email is required")
    @Email(message = "Email must be valid")
    private String email;

    @NotBlank(message = "Department is required")
    private String department;

    @NotBlank(message = "Semester is required")
    private String semester;

    public Student() {}

    public Student(Integer id, String name, String email, String department, String semester) {
        this.id = id;
        this.name = name;
        this.email = email;
        this.department = department;
        this.semester = semester;
    }

    public Integer getId() { return id; }
    public void setId(Integer id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    public String getDepartment() { return department; }
    public void setDepartment(String department) { this.department = department; }

    public String getSemester() { return semester; }
    public void setSemester(String semester) { this.semester = semester; }
}
```

### 5.5 StudentController.java (REST Controller)

```java
package com.example.studentapi.controller;

import com.example.studentapi.model.Student;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

@RestController
@RequestMapping("/api/students")
public class StudentController {

    // In-memory storage (no database needed)
    private final Map<Integer, Student> students = new LinkedHashMap<>();

    // POST /api/students : Add student
    @PostMapping
    public ResponseEntity<?> addStudent(@Valid @RequestBody Student student) {
        if (students.containsKey(student.getId())) {
            return ResponseEntity.status(HttpStatus.CONFLICT)
                    .body("Student with ID " + student.getId() + " already exists");
        }
        students.put(student.getId(), student);
        return ResponseEntity.status(HttpStatus.CREATED).body(student); // 201
    }

    // GET /api/students : Get all students
    @GetMapping
    public ResponseEntity<List<Student>> getAllStudents() {
        return ResponseEntity.ok(new ArrayList<>(students.values())); // 200
    }

    // GET /api/students/{id} : Get student by ID
    @GetMapping("/{id}")
    public ResponseEntity<?> getStudentById(@PathVariable Integer id) {
        Student student = students.get(id);
        if (student == null) {
            return ResponseEntity.status(HttpStatus.NOT_FOUND)
                    .body("Student not found with ID " + id); // 404
        }
        return ResponseEntity.ok(student);
    }

    // PUT /api/students/{id} : Update student
    @PutMapping("/{id}")
    public ResponseEntity<?> updateStudent(@PathVariable Integer id,
                                           @Valid @RequestBody Student updated) {
        Student existing = students.get(id);
        if (existing == null) {
            return ResponseEntity.status(HttpStatus.NOT_FOUND)
                    .body("Student not found with ID " + id);
        }
        existing.setName(updated.getName());
        existing.setEmail(updated.getEmail());
        existing.setDepartment(updated.getDepartment());
        existing.setSemester(updated.getSemester());
        return ResponseEntity.ok(existing);
    }

    // DELETE /api/students/{id} : Delete student
    @DeleteMapping("/{id}")
    public ResponseEntity<String> deleteStudent(@PathVariable Integer id) {
        if (students.remove(id) == null) {
            return ResponseEntity.status(HttpStatus.NOT_FOUND)
                    .body("Student not found with ID " + id);
        }
        return ResponseEntity.ok("Student deleted successfully");
    }

    // Validation errors -> 400 with JSON message
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors()
                .forEach(e -> errors.put(e.getField(), e.getDefaultMessage()));
        return ResponseEntity.badRequest().body(errors);
    }
}
```

---

## 6. How to Run in IntelliJ IDEA

1. Extract the project and open the `student-api` folder in IntelliJ IDEA (**File → Open**).
2. Click **Trust Project** and wait for Maven to finish loading.
3. Make sure JDK 17 or higher is selected (**File → Project Structure → SDK**).
4. Open `StudentApiApplication.java` and click the green **Run** button.
5. When the console shows `Tomcat started on port 8080`, the server is running at `http://localhost:8080`.

Or from the terminal:

```bash
mvn spring-boot:run
```

---

## 7. Output (Postman Testing Screenshots)

> Add your screenshots to the `screenshots/` folder and replace the file names below if needed.
> Each screenshot should show the method, URL, request body and status code.

### 7.1 POST: Add a student

<img width="792" height="768" alt="Screenshot 2026-12-11 151210" src="https://github.com/user-attachments/assets/4bed6781-f495-41b0-9fd1-6a28271652c5" />

### 7.2 GET: Get all students

`<img width="888" height="756" alt="Screenshot 2026-12-11 151844" src="https://github.com/user-attachments/assets/f043a690-f275-4615-897c-5b2cfbd4e297" />

### 7.3 GET: Get student by ID

`<img width="888" height="756" alt="Screenshot 2026-12-11 151844" src="https://github.com/user-attachments/assets/d1e15bd8-d78e-4ae7-8c31-a148e458a601" />


### 7.4 PUT: Update a student

<img width="890" height="742" alt="Screenshot 2026-12-11 151941" src="https://github.com/user-attachments/assets/b49ea43b-cfb0-4ee2-80e4-4c758f95a737" />


### 7.5 DELETE: Delete a student

<img width="902" height="627" alt="Screenshot 2026-12-11 152033" src="https://github.com/user-attachments/assets/243fcb05-b110-4676-a097-d44032494176" />



### 7.6 Bonus: Error cases (optional)

<img width="910" height="736" alt="Screenshot 2026-12-11 152115" src="https://github.com/user-attachments/assets/2cbb3abb-98e3-4f8f-a376-fec5ab514f73" />



## 8. Conclusion

In this assignment I created a Spring Boot REST API to manage students with full CRUD operations. I learned how to use `@RestController`, `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping` and `@DeleteMapping`, how to return proper HTTP status codes with `ResponseEntity`, how to validate input using Bean Validation, and how to test REST APIs with Postman.

**Limitation:** data is stored in memory, so it is lost when the application restarts. A database such as MySQL with Spring Data JPA can be added in the future.
