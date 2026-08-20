# Hướng dẫn thiết kế RESTful API bằng Spring Boot

## 1. Kiến trúc tổng thể

Một Spring Boot REST API nên được tổ chức theo flow:

```text
Client
   │
   │ HTTP Request
   ▼
Controller
   │
   │ Request DTO
   ▼
Service
   │
   │ Entity / Business Logic
   ▼
Repository
   │
   ▼
Database
   │
   ▼
Repository
   │
   ▼
Service
   │
   │ Response DTO
   ▼
Controller
   │
   │ HTTP Response
   ▼
Client
```

Project có thể tổ chức:

```text
src/main/java/com/example/demo
│
├── controller/
│   └── UserController.java
│
├── service/
│   ├── UserService.java
│   └── UserServiceImpl.java
│
├── repository/
│   └── UserRepository.java
│
├── entity/
│   └── User.java
│
├── dto/
│   ├── request/
│   │   ├── CreateUserRequest.java
│   │   └── UpdateUserRequest.java
│   │
│   └── response/
│       └── UserResponse.java
│
├── exception/
│   ├── UserNotFoundException.java
│   └── GlobalExceptionHandler.java
│
└── DemoApplication.java
```

---

# 2. Dependencies

Nếu sử dụng Maven:

```xml
<dependencies>

    <!-- REST API -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Database -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- Validation -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

    <!-- Database example -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- Lombok - optional -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>

</dependencies>
```

`spring-boot-starter-web` cung cấp những thành phần cần thiết để xây dựng REST API, bao gồm Spring MVC và embedded Servlet container.

---

# 3. Tạo Entity

Ví dụ xây dựng User API.

```java
package com.example.demo.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String email;

    private Integer age;

    // getter / setter
}
```

Database:

```text
users
--------------------------------
id       BIGINT
name     VARCHAR
email    VARCHAR
age      INT
```

---

# 4. Repository

Spring Data JPA:

```java
package com.example.demo.repository;

import com.example.demo.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;

public interface UserRepository
        extends JpaRepository<User, Long> {

}
```

Bạn không cần tự viết:

```sql
SELECT *
FROM users
WHERE id = ?
```

Spring Data JPA sẽ cung cấp sẵn:

```java
findById()
findAll()
save()
delete()
deleteById()
existsById()
```

---

# 5. Request DTO

Không nên nhận Entity trực tiếp từ client.

Không nên:

```java
@PostMapping("/users")
public User create(@RequestBody User user) {
    ...
}
```

Nên tạo DTO riêng.

```java
package com.example.demo.dto.request;

public class CreateUserRequest {

    private String name;

    private String email;

    private Integer age;

    // getter / setter
}
```

Client gửi:

```json
{
    "name": "Huy",
    "email": "huy@example.com",
    "age": 25
}
```

Spring Boot tự convert JSON thành:

```java
CreateUserRequest
```

---

# 6. Response DTO

Tương tự, không nên trả Entity trực tiếp.

```java
package com.example.demo.dto.response;

public class UserResponse {

    private Long id;

    private String name;

    private String email;

    private Integer age;

    public UserResponse(
            Long id,
            String name,
            String email,
            Integer age) {

        this.id = id;
        this.name = name;
        this.email = email;
        this.age = age;
    }

    // getter
}
```

Response:

```json
{
    "id": 1,
    "name": "Huy",
    "email": "huy@example.com",
    "age": 25
}
```

---

# 7. Service

Service chứa business logic.

```java
package com.example.demo.service;

import com.example.demo.dto.request.CreateUserRequest;
import com.example.demo.dto.response.UserResponse;

public interface UserService {

    UserResponse createUser(CreateUserRequest request);

    UserResponse getUser(Long id);

}
```

Implementation:

```java
@Service
public class UserServiceImpl implements UserService {

    private final UserRepository userRepository;

    public UserServiceImpl(
            UserRepository userRepository) {

        this.userRepository = userRepository;
    }

    @Override
    public UserResponse createUser(
            CreateUserRequest request) {

        User user = new User();

        user.setName(request.getName());
        user.setEmail(request.getEmail());
        user.setAge(request.getAge());

        User savedUser =
                userRepository.save(user);

        return new UserResponse(
                savedUser.getId(),
                savedUser.getName(),
                savedUser.getEmail(),
                savedUser.getAge()
        );
    }

    @Override
    public UserResponse getUser(Long id) {

        User user = userRepository
                .findById(id)
                .orElseThrow(
                    () -> new UserNotFoundException(id)
                );

        return new UserResponse(
                user.getId(),
                user.getName(),
                user.getEmail(),
                user.getAge()
        );
    }
}
```

---

# 8. Controller

Controller là nơi nhận HTTP request.

```java
@RestController
@RequestMapping("/api/v1/users")
public class UserController {

    private final UserService userService;

    public UserController(
            UserService userService) {

        this.userService = userService;
    }

    @PostMapping
    public ResponseEntity<UserResponse> createUser(
            @RequestBody CreateUserRequest request) {

        UserResponse response =
                userService.createUser(request);

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(response);
    }

    @GetMapping("/{id}")
    public ResponseEntity<UserResponse> getUser(
            @PathVariable Long id) {

        UserResponse response =
                userService.getUser(id);

        return ResponseEntity.ok(response);
    }
}
```

---

# 9. Payload đi qua hệ thống như thế nào?

Đây là phần quan trọng nhất.

Client gửi:

```http
POST /api/v1/users
Content-Type: application/json
```

Payload:

```json
{
    "name": "Huy",
    "email": "huy@example.com",
    "age": 25
}
```

Flow:

```text
JSON
 │
 ▼
@RequestBody
 │
 ▼
CreateUserRequest
 │
 ▼
UserController
 │
 ▼
UserService
 │
 ▼
User Entity
 │
 ▼
UserRepository
 │
 ▼
Database
```

Cụ thể:

```java
@RequestBody CreateUserRequest request
```

Spring sử dụng Jackson để convert:

```text
JSON
 ↓
CreateUserRequest
```

---

# 10. POST Request

Endpoint:

```text
POST /api/v1/users
```

Request:

```http
POST /api/v1/users HTTP/1.1
Content-Type: application/json
```

Payload:

```json
{
    "name": "Huy",
    "email": "huy@example.com",
    "age": 25
}
```

Controller:

```java
@PostMapping
public ResponseEntity<UserResponse> createUser(
        @RequestBody CreateUserRequest request) {

    return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(userService.createUser(request));
}
```

Response:

```http
HTTP/1.1 201 Created
Content-Type: application/json
```

```json
{
    "id": 1,
    "name": "Huy",
    "email": "huy@example.com",
    "age": 25
}
```

---

# 11. GET Request

## Get một User

Request:

```http
GET /api/v1/users/1
```

Controller:

```java
@GetMapping("/{id}")
public ResponseEntity<UserResponse> getUser(
        @PathVariable Long id) {

    return ResponseEntity.ok(
        userService.getUser(id)
    );
}
```

`@PathVariable` lấy giá trị:

```text
/users/1
       ↑
       id = 1
```

---

# 12. Query Parameter

Ví dụ:

```text
GET /api/v1/users?page=0&size=20
```

Controller:

```java
@GetMapping
public ResponseEntity<?> getUsers(
        @RequestParam int page,
        @RequestParam int size) {

    return ResponseEntity.ok(
        userService.getUsers(page, size)
    );
}
```

Request:

```text
?page=0&size=20
```

được map thành:

```java
page = 0
size = 20
```

---

# 13. Optional Query Parameter

Không bắt buộc:

```java
@GetMapping
public ResponseEntity<?> getUsers(
        @RequestParam(required = false)
        String name) {

    ...
}
```

Có thể gọi:

```text
GET /users
```

hoặc:

```text
GET /users?name=Huy
```

---

# 14. PUT Request

PUT thường dùng để update toàn bộ resource.

Request:

```http
PUT /api/v1/users/1
Content-Type: application/json
```

Payload:

```json
{
    "name": "Huy Nguyen",
    "email": "huy.nguyen@example.com",
    "age": 26
}
```

DTO:

```java
public class UpdateUserRequest {

    private String name;

    private String email;

    private Integer age;

    // getter / setter
}
```

Controller:

```java
@PutMapping("/{id}")
public ResponseEntity<UserResponse> updateUser(
        @PathVariable Long id,
        @RequestBody UpdateUserRequest request) {

    return ResponseEntity.ok(
        userService.updateUser(id, request)
    );
}
```

---

# 15. PATCH Request

PATCH dùng để update một phần.

Request:

```http
PATCH /api/v1/users/1
Content-Type: application/json
```

Payload:

```json
{
    "name": "Huy Nguyen"
}
```

Không cần gửi:

```json
{
    "email": "...",
    "age": "..."
}
```

Controller:

```java
@PatchMapping("/{id}")
public ResponseEntity<UserResponse> patchUser(
        @PathVariable Long id,
        @RequestBody UpdateUserRequest request) {

    return ResponseEntity.ok(
        userService.patchUser(id, request)
    );
}
```

---

# 16. DELETE Request

Request:

```http
DELETE /api/v1/users/1
```

Controller:

```java
@DeleteMapping("/{id}")
public ResponseEntity<Void> deleteUser(
        @PathVariable Long id) {

    userService.deleteUser(id);

    return ResponseEntity.noContent().build();
}
```

Response:

```http
HTTP/1.1 204 No Content
```

---

# 17. Validation Payload

Thêm dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

DTO:

```java
public class CreateUserRequest {

    @NotBlank
    private String name;

    @NotBlank
    @Email
    private String email;

    @NotNull
    @Min(18)
    private Integer age;
}
```

Controller:

```java
@PostMapping
public ResponseEntity<UserResponse> createUser(
        @Valid
        @RequestBody CreateUserRequest request) {

    return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(userService.createUser(request));
}
```

Client gửi:

```json
{
    "name": "",
    "email": "abc",
    "age": 15
}
```

Spring sẽ reject request trước khi đi vào business logic.

---

# 18. Global Exception Handling

Tạo exception:

```java
public class UserNotFoundException
        extends RuntimeException {

    public UserNotFoundException(Long id) {
        super("User not found: " + id);
    }
}
```

Global handler:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<?> handleUserNotFound(
            UserNotFoundException ex) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(
                    Map.of(
                        "code", "USER_NOT_FOUND",
                        "message", ex.getMessage()
                    )
                );
    }
}
```

Request:

```text
GET /api/v1/users/999
```

Response:

```http
404 Not Found
```

```json
{
    "code": "USER_NOT_FOUND",
    "message": "User not found: 999"
}
```

---

# 19. Authentication

Client thường gửi JWT:

```http
Authorization: Bearer eyJhbGciOi...
```

Spring Security sẽ xử lý authentication trước Controller.

Flow:

```text
HTTP Request
     │
     ▼
Spring Security
     │
     ├── Validate JWT
     │
     ├── Extract user
     │
     └── Check authority
             │
             ▼
        Controller
```

---

# 20. Custom Header

Nếu cần đọc header:

```java
@GetMapping("/{id}")
public UserResponse getUser(
        @PathVariable Long id,
        @RequestHeader("X-Request-ID")
        String requestId) {

    ...
}
```

Client:

```http
GET /api/v1/users/1
X-Request-ID: abc-123
```

Spring nhận:

```java
requestId = "abc-123";
```

---

# 21. ResponseEntity

Spring Boot cho phép kiểm soát status code:

```java
return ResponseEntity.ok(response);
```

Tương đương:

```http
200 OK
```

Created:

```java
return ResponseEntity
        .status(HttpStatus.CREATED)
        .body(response);
```

No Content:

```java
return ResponseEntity
        .noContent()
        .build();
```

Not Found:

```java
return ResponseEntity
        .notFound()
        .build();
```

---

# 22. Nên dùng DTO thay vì Entity

Đây là nguyên tắc rất quan trọng.

Không nên:

```text
Controller
    ↓
Entity
    ↓
Database
```

Nên:

```text
Controller
    ↓
Request DTO
    ↓
Service
    ↓
Entity
    ↓
Repository
    ↓
Database

Database
    ↓
Entity
    ↓
Service
    ↓
Response DTO
    ↓
Controller
```

Ví dụ:

```text
CreateUserRequest
        ↓
     Service
        ↓
      User
        ↓
   UserRepository
```

Response:

```text
      User
        ↓
     Service
        ↓
 UserResponse
        ↓
    Controller
```

---

# 23. Complete Flow

Một request hoàn chỉnh:

```text
POST /api/v1/users
```

Payload:

```json
{
    "name": "Huy",
    "email": "huy@example.com",
    "age": 25
}
```

Spring Boot xử lý:

```text
                    HTTP
                     │
                     ▼
             ┌───────────────┐
             │   Controller  │
             └───────┬───────┘
                     │
              @RequestBody
                     │
                     ▼
          CreateUserRequest
                     │
                  @Valid
                     │
                     ▼
             ┌───────────────┐
             │    Service    │
             └───────┬───────┘
                     │
              Business Logic
                     │
                     ▼
                  User
                     │
                     ▼
             ┌───────────────┐
             │   Repository  │
             └───────┬───────┘
                     │
                     ▼
                  MySQL
                     │
                     ▼
                  User
                     │
                     ▼
             UserResponse
                     │
                     ▼
                  JSON
                     │
                     ▼
                HTTP 201
```

---

# 24. Một API hoàn chỉnh

User API có thể thiết kế:

```text
POST   /api/v1/users
GET    /api/v1/users
GET    /api/v1/users/{id}
PUT    /api/v1/users/{id}
PATCH  /api/v1/users/{id}
DELETE /api/v1/users/{id}
```

| Method | Endpoint | Payload | Mục đích |
|---|---|---|---|
| POST | `/users` | JSON | Create |
| GET | `/users` | Query Params | List |
| GET | `/users/{id}` | Không | Detail |
| PUT | `/users/{id}` | JSON | Full update |
| PATCH | `/users/{id}` | JSON | Partial update |
| DELETE | `/users/{id}` | Không | Delete |

---

# 25. Quy tắc thiết kế Spring Boot REST API

Nên áp dụng:

```text
Controller
    ↓
Service
    ↓
Repository
```

Controller:

- Nhận HTTP request
- Validate request
- Gọi Service
- Trả HTTP response

Service:

- Business logic
- Transaction
- Mapping DTO ↔ Entity

Repository:

- Database access

DTO:

- API contract

Entity:

- Database model

Không nên để Controller trực tiếp truy cập Repository.

Không nên để Entity trở thành API contract.

---

# 26. Công thức nhớ nhanh

Khi thiết kế một API Spring Boot, hãy xác định:

```text
1. URL
2. HTTP Method
3. Path Variable
4. Query Parameter
5. Request Header
6. Request Body
7. Validation
8. Controller
9. Service
10. Repository
11. Entity
12. Response DTO
13. HTTP Status
14. Error Response
15. Authentication / Authorization
```

Ví dụ:

```text
POST /api/v1/users/{id}?notify=true

Headers:
Authorization: Bearer xxx
Content-Type: application/json

Path:
id = 100

Query:
notify = true

Body:
{
    "name": "Huy",
    "email": "huy@example.com"
}

        ↓

Controller
        ↓
Request DTO
        ↓
Validation
        ↓
Service
        ↓
Entity
        ↓
Repository
        ↓
Database

        ↓

Response DTO

        ↓

201 Created

{
    "id": 100,
    "name": "Huy",
    "email": "huy@example.com"
}
```

Đây là mô hình cốt lõi bạn cần nắm để xây dựng **RESTful API bằng Spring Boot**. Sau khi hiểu flow này, các phần như Spring Security, JPA, Swagger/OpenAPI, Redis, Kafka và Spring Cloud Gateway đều có thể được gắn thêm vào mà không làm thay đổi kiến trúc cơ bản.