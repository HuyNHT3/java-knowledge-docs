# Hướng dẫn Deploy Java Spring Boot lên Render

> Hướng dẫn này áp dụng cho ứng dụng Java/Spring Boot deploy lên Render bằng Docker. Render hiện không cung cấp native runtime cho Java/JVM, vì vậy cách triển khai Java trên Render là sử dụng Docker.

## 1. Yêu cầu

Chuẩn bị:

- Java 17 hoặc Java 21
- Spring Boot
- Maven
- Git
- GitHub account
- Render account
- Source code Spring Boot đã push lên GitHub

Ví dụ cấu trúc project:

```text
my-spring-app/
├── src/
├── pom.xml
├── Dockerfile
├── .gitignore
└── README.md
```

---

## 2. Kiểm tra ứng dụng Spring Boot

Trước khi deploy, chạy ứng dụng ở local:

```bash
./mvnw spring-boot:run
```

Hoặc:

```bash
mvn spring-boot:run
```

Kiểm tra API:

```text
http://localhost:8080
```

Nếu ứng dụng chạy bình thường thì tiếp tục.

---

## 3. Cấu hình PORT

Render cung cấp port thông qua biến môi trường `PORT`.

Trong:

```text
src/main/resources/application.properties
```

thêm:

```properties
server.port=${PORT:8080}
```

Nếu sử dụng `application.yml`:

```yaml
server:
  port: ${PORT:8080}
```

`8080` là giá trị mặc định khi chạy local.

---

## 4. Tạo Dockerfile

Tạo file `Dockerfile` ở thư mục root của project.

### Java 21 + Maven Wrapper

```dockerfile
FROM eclipse-temurin:21-jdk AS build

WORKDIR /app

COPY pom.xml .
COPY .mvn .mvn
COPY mvnw .

RUN chmod +x mvnw
RUN ./mvnw dependency:go-offline

COPY src ./src

RUN ./mvnw clean package -DskipTests


FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
```

### Nếu project sử dụng Java 17

Đổi:

```dockerfile
FROM eclipse-temurin:21-jdk AS build
```

thành:

```dockerfile
FROM eclipse-temurin:17-jdk AS build
```

và:

```dockerfile
FROM eclipse-temurin:21-jre
```

thành:

```dockerfile
FROM eclipse-temurin:17-jre
```

---

## 5. Nếu project không có Maven Wrapper

Nếu project không có:

```text
mvnw
.mvn/
```

có thể dùng Dockerfile sau:

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /app

COPY pom.xml .

RUN mvn dependency:go-offline

COPY src ./src

RUN mvn clean package -DskipTests


FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
```

Nếu sử dụng Java 17, thay `21` bằng `17`.

---

## 6. Test Docker ở local

Build image:

```bash
docker build -t my-spring-app .
```

Chạy container:

```bash
docker run -p 8080:8080 my-spring-app
```

Kiểm tra:

```text
http://localhost:8080
```

Nếu ứng dụng chạy bình thường thì có thể deploy lên Render.

---

## 7. Push code lên GitHub

Kiểm tra Git:

```bash
git status
```

Add files:

```bash
git add .
```

Commit:

```bash
git commit -m "Add Render deployment configuration"
```

Push:

```bash
git push origin main
```

Repository cần có ít nhất:

```text
my-spring-app/
├── src/
├── pom.xml
└── Dockerfile
```

---

# 8. Tạo Web Service trên Render

Truy cập Render Dashboard:

https://dashboard.render.com/

Sau đó:

1. Chọn **New**
2. Chọn **Web Service**
3. Kết nối GitHub account nếu chưa kết nối
4. Chọn repository Spring Boot
5. Chọn branch muốn deploy, thường là `main`

---

## 9. Cấu hình Web Service

Với project Java sử dụng Docker, chọn:

```text
Runtime: Docker
```

Ví dụ:

```text
Name: my-spring-app
Branch: main
Runtime: Docker
Region: Singapore
```

Render sẽ tự tìm:

```text
Dockerfile
```

trong repository và sử dụng file này để build application.

Không cần:

```text
Build Command: mvn clean package
```

và cũng không cần:

```text
Start Command: java -jar ...
```

vì các lệnh build/start đã được định nghĩa trong Dockerfile.

---

# 10. Environment Variables

Nếu ứng dụng chỉ dùng Spring Boot mà không có database hoặc secret thì có thể chưa cần thêm biến môi trường.

Nếu có database, JWT, API key, Auth0 hoặc các secret khác thì **không commit trực tiếp vào GitHub**.

Ví dụ `application.properties`:

```properties
spring.datasource.url=${DATABASE_URL}
spring.datasource.username=${DATABASE_USERNAME}
spring.datasource.password=${DATABASE_PASSWORD}

jwt.secret=${JWT_SECRET}
```

Trên Render:

**Web Service → Environment → Environment Variables**

Thêm:

```text
DATABASE_URL=...
DATABASE_USERNAME=...
DATABASE_PASSWORD=...
JWT_SECRET=...
```

---

# 11. PostgreSQL

Nếu ứng dụng sử dụng PostgreSQL, có thể tạo PostgreSQL database trên Render.

Trong Render:

```text
New
  ↓
PostgreSQL
```

Sau khi database được tạo, lấy thông tin connection và cấu hình vào Environment Variables.

Ví dụ:

```text
DATABASE_URL=jdbc:postgresql://...
DATABASE_USERNAME=...
DATABASE_PASSWORD=...
```

Trong Spring Boot:

```properties
spring.datasource.url=${DATABASE_URL}
spring.datasource.username=${DATABASE_USERNAME}
spring.datasource.password=${DATABASE_PASSWORD}
```

---

# 12. CORS cho Frontend

Nếu backend Spring Boot được gọi từ React/Vue/Angular frontend, cần cấu hình CORS.

Ví dụ:

```java
@Configuration
public class CorsConfig {

    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {

            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/**")
                        .allowedOrigins("https://your-frontend.example.com")
                        .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                        .allowedHeaders("*");
            }
        };
    }
}
```

Trong production nên thay:

```text
https://your-frontend.example.com
```

bằng domain frontend thực tế.

Không nên dùng:

```java
.allowedOrigins("*")
```

nếu application có authentication hoặc cần giới hạn origin.

---

# 13. Deploy

Sau khi cấu hình xong, chọn:

```text
Create Web Service
```

Render sẽ thực hiện:

```text
GitHub
   ↓
Clone source code
   ↓
Read Dockerfile
   ↓
Build Docker image
   ↓
Start container
   ↓
Start Spring Boot
   ↓
Generate public URL
```

Trong phần **Logs**, có thể kiểm tra quá trình build và startup.

---

# 14. Kiểm tra log

Nếu deploy thành công, log Spring Boot thường có thông tin tương tự:

```text
Started Application in ... seconds
```

Sau đó Render cung cấp URL:

```text
https://my-spring-app.onrender.com
```

Nếu có endpoint:

```text
GET /api/users
```

có thể kiểm tra:

```text
https://my-spring-app.onrender.com/api/users
```

---

# 15. Auto Deploy

Render có thể tự động deploy khi branch được kết nối có commit mới.

Ví dụ:

```bash
git add .
git commit -m "Fix user API"
git push origin main
```

Flow:

```text
Developer
    ↓
git push
    ↓
GitHub
    ↓
Render detects new commit
    ↓
Docker build
    ↓
Deploy
```

---

# 16. Các lỗi thường gặp

## 16.1. Application không start

Kiểm tra Render Logs.

Các lỗi thường gặp:

```text
Unable to access jarfile
```

hoặc:

```text
Unable to find a suitable main class
```

Kiểm tra:

```text
target/*.jar
```

và `pom.xml`.

---

## 16.2. Port không đúng

Đảm bảo có:

```properties
server.port=${PORT:8080}
```

và Dockerfile có:

```dockerfile
EXPOSE 8080
```

---

## 16.3. Database connection failed

Kiểm tra Environment Variables:

```text
DATABASE_URL
DATABASE_USERNAME
DATABASE_PASSWORD
```

Đảm bảo Spring Boot sử dụng đúng tên biến:

```properties
spring.datasource.url=${DATABASE_URL}
spring.datasource.username=${DATABASE_USERNAME}
spring.datasource.password=${DATABASE_PASSWORD}
```

---

## 16.4. CORS error

Nếu frontend gọi được backend ở local nhưng production bị:

```text
CORS policy error
```

hãy kiểm tra:

- Backend CORS configuration
- Frontend URL
- HTTPS/HTTP
- `allowedOrigins`
- HTTP methods
- Authorization headers

---

## 16.5. Không tìm thấy Dockerfile

Đảm bảo file có tên chính xác:

```text
Dockerfile
```

Không phải:

```text
Dockerfile.txt
```

và nằm ở root repository:

```text
my-spring-app/
├── Dockerfile
├── pom.xml
└── src/
```

---

# 17. `.gitignore` nên có

Ví dụ:

```gitignore
target/
.idea/
*.iml
.env
*.env
.classpath
.project
.settings/
```

Không commit:

```text
.env
```

hoặc password/database secret vào GitHub.

---

# 18. Cấu trúc project hoàn chỉnh

Sau khi chuẩn bị xong:

```text
my-spring-app/
│
├── src/
│   └── main/
│       ├── java/
│       └── resources/
│           └── application.properties
│
├── .mvn/
│
├── .gitignore
├── Dockerfile
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

---

# 19. Checklist deploy

- [ ] Spring Boot chạy được ở local
- [ ] `pom.xml` cấu hình đúng Java version
- [ ] `Dockerfile` nằm ở root project
- [ ] `server.port=${PORT:8080}`
- [ ] Docker build thành công ở local
- [ ] Docker container chạy thành công ở local
- [ ] Code đã push lên GitHub
- [ ] Render đã kết nối GitHub repository
- [ ] Runtime được chọn là Docker
- [ ] Environment Variables đã được cấu hình
- [ ] Database đã được cấu hình nếu cần
- [ ] CORS đã được cấu hình nếu có frontend
- [ ] Render deployment thành công
- [ ] API production hoạt động

---

# 20. Kiến trúc deployment

Với một hệ thống phổ biến:

```text
                    Internet
                       │
                       ▼
              ┌─────────────────┐
              │ React Frontend  │
              └────────┬────────┘
                       │ HTTPS
                       ▼
              ┌─────────────────┐
              │ Render Web      │
              │ Service         │
              │                 │
              │ Spring Boot     │
              │ Docker          │
              └────────┬────────┘
                       │
                       │ JDBC
                       ▼
              ┌─────────────────┐
              │ PostgreSQL      │
              │ Render          │
              └─────────────────┘
```

---

# 21. Tóm tắt

Quy trình deploy Spring Boot lên Render:

```text
1. Tạo Dockerfile
        ↓
2. Cấu hình server.port=${PORT:8080}
        ↓
3. Test Docker local
        ↓
4. Push source lên GitHub
        ↓
5. Render → New → Web Service
        ↓
6. Chọn GitHub repository
        ↓
7. Runtime = Docker
        ↓
8. Cấu hình Environment Variables
        ↓
9. Create Web Service
        ↓
10. Kiểm tra Logs
        ↓
11. Test API bằng URL của Render
```

## Tài liệu chính thức

- Render Docker: https://render.com/docs/docker
- Render Deploys: https://render.com/docs/deploys
- Render Native Runtimes: https://render.com/docs/native-runtimes
- Render Environment Variables: https://render.com/docs/configure-environment-variables
- Render PostgreSQL: https://render.com/docs/databases
