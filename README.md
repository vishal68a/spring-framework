# spring-framework# Spring Framework

Welcome to **Spring Framework** 🚀

This repository contains my **Spring Framework learning notes, concepts, examples, and practice programs**.

## 📚 Topics Covered

* Spring Framework Introduction
* Spring Core
* IoC (Inversion of Control)
* Dependency Injection (DI)
* Spring Beans
* Bean Configuration
* XML Configuration
* Java-based Configuration
* Annotation-based Configuration
* `@Component`
* `@Service`
* `@Repository`
* `@Controller`
* `@Autowired`
* `@Bean`
* `@Configuration`
* Bean Lifecycle
* Bean Scope
* Constructor Injection
* Setter Injection
* Spring JDBC
* Spring MVC
* Spring Boot
* REST API
* Spring Data JPA
* Hibernate
* MySQL Database Connectivity

## 🌱 Spring Framework

Spring is a Java-based framework used to develop **enterprise and web applications**.

The main goal of Spring is to make Java applications:

* Easy to develop
* Loosely coupled
* Easy to test
* Easy to maintain
* Modular and scalable

## 🔄 Inversion of Control (IoC)

IoC means that the responsibility of creating and managing objects is given to the **Spring Container** instead of creating objects manually.

Without Spring:

```java
Student student = new Student();
```

With Spring:

```java
ApplicationContext context =
        new ClassPathXmlApplicationContext("config.xml");

Student student = context.getBean(Student.class);
```

## 💉 Dependency Injection

Dependency Injection means providing an object's required dependencies from outside instead of creating them inside the class.

### Constructor Injection

```java
public class Student {

    private Address address;

    public Student(Address address) {
        this.address = address;
    }
}
```

### Setter Injection

```java
public class Student {

    private Address address;

    public void setAddress(Address address) {
        this.address = address;
    }
}
```

## 🫘 Spring Bean

An object managed by the Spring IoC container is called a **Spring Bean**.

Example:

```java
@Component
public class Student {

    public void display() {
        System.out.println("Student object");
    }
}
```

## 🏷️ Common Spring Annotations

| Annotation        | Purpose                            |
| ----------------- | ---------------------------------- |
| `@Component`      | Creates a Spring-managed component |
| `@Service`        | Used for service/business logic    |
| `@Repository`     | Used for database/repository layer |
| `@Controller`     | Used for MVC controllers           |
| `@Autowired`      | Performs dependency injection      |
| `@Configuration`  | Defines configuration class        |
| `@Bean`           | Creates a Spring Bean              |
| `@RestController` | Creates REST API controller        |

## ⚙️ Spring Configuration

Spring applications can be configured using:

### XML Configuration

```xml
<bean id="student" class="com.example.Student"/>
```

### Java Configuration

```java
@Configuration
public class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }
}
```

### Annotation Configuration

```java
@Component
public class Student {
}
```

## 🗄️ Spring JDBC

Spring JDBC provides support for connecting Java applications with relational databases.

Typical flow:

```text
Java Application
       ↓
Spring JDBC
       ↓
JDBC Driver
       ↓
MySQL
```

Example:

```java
@Autowired
JdbcTemplate jdbcTemplate;
```

## 🌐 Spring MVC

Spring MVC is used to build web applications using the Model-View-Controller architecture.

```text
Client
  ↓
Controller
  ↓
Service
  ↓
Repository
  ↓
Database
```

## 🚀 Spring Boot

Spring Boot makes it easier to create and configure Spring applications.

Example:

```java
@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

## 🔗 REST API

Spring Boot can be used to create REST APIs.

Example:

```java
@RestController
@RequestMapping("/student")
public class StudentController {

    @GetMapping
    public String getStudent() {
        return "Student Details";
    }
}
```

API:

```text
GET http://localhost:8080/student
```

## 🏗️ Typical Spring Boot Project Structure

```text
spring-project/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/project/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── model/
│   │   │       └── Application.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
└── README.md
```

## 🛠️ Technologies

* Java
* Spring Framework
* Spring Core
* Spring JDBC
* Spring MVC
* Spring Boot
* Spring Data JPA
* Hibernate
* MySQL
* Maven
* Git
* GitHub
* IntelliJ IDEA

## 🎯 Learning Objectives

This repository helps me learn how to:

* Understand Spring IoC and Dependency Injection
* Create and manage Spring Beans
* Use Spring annotations
* Connect Spring applications with MySQL
* Build REST APIs
* Implement CRUD operations
* Understand layered architecture
* Develop applications using Spring Boot
* Use Git and GitHub for version control

## 📌 Git Commands

Clone the repository:

```bash
git clone <repository-url>
```

Check status:

```bash
git status
```

Add changes:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Updated Spring Framework notes"
```

Push changes:

```bash
git push
```

## 👨‍💻 Author

**Vishal Pal**

Java & Full Stack Development Learner

### Skills

`Java` `Spring` `Spring Boot` `Spring JDBC` `REST API` `MySQL` `Hibernate` `Maven` `Git` `GitHub`

---

⭐ This repository is created for learning and practicing **Spring Framework and Java Full Stack Development**.
