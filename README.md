# Super Duper Palm Tree 🌴

A Spring Boot learning project exploring core concepts and best practices for building robust Java applications.

## 📚 Overview

This repository contains practical examples and implementations of Spring Boot fundamentals, including:

- **Spring Core Framework** - Dependency Injection, Beans, and Application Context
- **Spring MVC** - RESTful API development and web controllers
- **Spring Data JPA** - Database operations and ORM patterns
- **Spring Security** - Authentication and authorization
- **Configuration & Properties** - Application configuration management
- **Exception Handling** - Global error handling strategies
- **Logging** - Structured logging with SLF4J and Logback

## 🚀 Getting Started

### Prerequisites

- Java 11+ (or your target version)
- Maven or Gradle
- Your favorite IDE (IntelliJ IDEA, VS Code, Eclipse)

### Installation

```bash
# Clone the repository
git clone https://github.com/Dipali-007/super-duper-palm-tree.git

# Navigate to the project
cd super-duper-palm-tree

# Build the project
mvn clean install
# or with Gradle
gradle build

# Run the application
mvn spring-boot:run
# or
gradle bootRun
```

## 📁 Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/example/
│   │       ├── controller/    # REST controllers and request handlers
│   │       ├── service/       # Business logic layer
│   │       ├── repository/    # Data access layer
│   │       ├── entity/        # JPA entities/models
│   │       ├── config/        # Spring configurations
│   │       └── Application.java  # Main entry point
│   └── resources/
│       ├── application.properties  # Configuration properties
│       └── application.yml        # Alternative YAML config
└── test/
    └── java/
        └── com/example/    # Unit and integration tests
```

## 🔑 Key Concepts

### 1. **Dependency Injection**
Spring automatically manages object creation and dependency wiring, reducing boilerplate code.

### 2. **Annotations**
- `@SpringBootApplication` - Main entry point
- `@RestController` / `@Controller` - Handle HTTP requests
- `@Service` - Business logic components
- `@Repository` - Data access components
- `@Autowired` - Inject dependencies
- `@Configuration` - Define Spring beans

### 3. **RESTful APIs**
Build REST endpoints using:
- `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`
- Request/Response mapping with `@RequestBody`, `@PathVariable`, `@RequestParam`

### 4. **Database Integration**
- JPA/Hibernate for ORM
- Spring Data JPA repositories with CRUD operations
- Custom queries with `@Query`

## 🛠️ Common Features

### Configuration Example
```properties
# application.properties
server.port=8080
server.servlet.context-path=/api

spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=password
spring.jpa.hibernate.ddl-auto=update
```

### Simple REST Controller
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping("/{id}")
    public ResponseEntity<User> getUser(@PathVariable Long id) {
        return ResponseEntity.ok(userService.getUserById(id));
    }
    
    @PostMapping
    public ResponseEntity<User> createUser(@RequestBody User user) {
        return ResponseEntity.status(201).body(userService.createUser(user));
    }
}
```

## 📖 Learning Resources

- [Official Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Framework Guide](https://spring.io/guides)
- [Baeldung Spring Tutorials](https://www.baeldung.com/spring-tutorial)
- [Spring Boot Starters](https://spring.io/projects/spring-boot#learn)

## 🧪 Testing

Run tests with Maven or Gradle:

```bash
# Maven
mvn test

# Gradle
gradle test
```

Use `@SpringBootTest` for integration tests and `@DataJpaTest` for repository tests.

## 🔒 Security

Implement authentication and authorization using Spring Security:
- User authentication with JWT or sessions
- Role-based access control (RBAC)
- Password encryption with BCrypt

## 📝 API Documentation

Consider adding API documentation tools:
- **Springdoc OpenAPI** for Swagger/OpenAPI 3.0
- **Springfox** for Swagger 2.0
- Document endpoints with `@Operation`, `@ApiResponse`

## 🤝 Contributing

Feel free to fork, modify, and learn from this project. Consider:
- Adding new features
- Improving existing implementations
- Writing additional tests
- Documenting your changes

## 📄 License

This project is open source and available under the MIT License.

## 💡 Tips for Learning

1. **Start Simple** - Begin with basic CRUD operations
2. **Understand IoC** - Grasp how Spring manages dependencies
3. **Practice MVC** - Build small REST APIs to master request/response flow
4. **Add Tests** - Write unit and integration tests early
5. **Explore Starters** - Use Spring Boot starters for quick setup
6. **Read Documentation** - Official docs are comprehensive and well-written

---

Happy learning! 🚀 Feel free to open issues with questions or improvements.
