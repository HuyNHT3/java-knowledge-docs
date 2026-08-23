# Hướng Dẫn: Tạo PostgreSQL trên Supabase và Kết Nối từ Java

---

## Mục Lục
1. [Phần 1: Tạo PostgreSQL trên Supabase](#phần-1-tạo-postgresql-trên-supabase)
2. [Phần 2: Chuẩn Bị Môi Trường Java](#phần-2-chuẩn-bị-môi-trường-java)
3. [Phần 3: Kết Nối và CRUD Operations](#phần-3-kết-nối-và-crud-operations)
4. [Phần 4: Quản Lý Connection Pool](#phần-4-quản-lý-connection-pool)
5. [Troubleshooting](#troubleshooting)

---

## Phần 1: Tạo PostgreSQL trên Supabase

### Bước 1: Đăng Ký/Đăng Nhập Supabase

1. Truy cập website: [https://supabase.com](https://supabase.com)
2. Nhấn nút **"Sign Up"** để đăng ký tài khoản mới
3. Bạn có thể dùng:
   - GitHub account
   - Google account
   - Email + Password

### Bước 2: Tạo Project Mới

1. Sau khi đăng nhập, nhấn **"New Project"**
2. Điền thông tin project:

| Thông Tin | Mô Tả |
|-----------|-------|
| **Project Name** | Đặt tên dự án của bạn (vd: `MyJavaApp`) |
| **Database Password** | Đặt mật khẩu cho user `postgres` - **LƯU LẠI MẬT KHẨU NÀY** |
| **Region** | Chọn khu vực gần nhất - Khuyến nghị: `Singapore` hoặc `Tokyo` cho Việt Nam |
| **Pricing Plan** | Chọn `Free` để thử nghiệm |

3. Nhấn **"Create new project"**

### Bước 3: Chờ Database Khởi Tạo

- Quá trình này mất khoảng 1-2 phút
- Bạn sẽ thấy thanh tiến trình loading
- Khi hoàn tất, bạn sẽ được chuyển tới Dashboard

### Bước 4: Lấy Thông Tin Kết Nối

1. Vào tab **Settings → Database**
2. Tìm section **Connection String**
3. Chọn ngôn ngữ **URI** (hoặc **JDBC** nếu có)
4. Sao chép connection string

Thông tin bạn sẽ nhận được:
```
postgresql://postgres:[YOUR_PASSWORD]@[HOST].supabase.co:5432/postgres
```

Hoặc tách riêng:
- **Host**: `xxx.supabase.co`
- **Port**: `5432`
- **Database**: `postgres`
- **User**: `postgres`
- **Password**: `[mật khẩu bạn đặt ở bước 2]`

### Bước 5: Kiểm Tra Kết Nối

Trên Supabase Dashboard:
1. Vào **SQL Editor**
2. Chạy query kiểm tra:
   ```sql
   SELECT version();
   ```
3. Nếu thấy version PostgreSQL → Kết nối thành công ✅

---

## Phần 2: Chuẩn Bị Môi Trường Java

### Yêu Cầu Hệ Thống

- **Java**: Version 8 trở lên (khuyến nghị Java 11+)
- **IDE**: IntelliJ IDEA, Eclipse, VS Code + Extension
- **Build Tool**: Maven hoặc Gradle

### Bước 1: Cài Đặt PostgreSQL JDBC Driver

#### Nếu dùng Maven

1. Mở file `pom.xml` trong project
2. Thêm dependency vào section `<dependencies>`:

```xml
<dependencies>
    <!-- PostgreSQL JDBC Driver -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <version>42.7.1</version>
    </dependency>
</dependencies>
```

3. Maven sẽ tự động download driver

#### Nếu dùng Gradle

1. Mở file `build.gradle`
2. Thêm dependency:

```gradle
dependencies {
    implementation 'org.postgresql:postgresql:42.7.1'
}
```

### Bước 2: Cấu Hình Thông Tin Kết Nối

Tạo file `application.properties` hoặc `config.properties` trong project:

```properties
# File: src/main/resources/database.properties

db.url=jdbc:postgresql://[HOST].supabase.co:5432/postgres
db.user=postgres
db.password=[YOUR_PASSWORD]
db.driver=org.postgresql.Driver
```

**Ví dụ cụ thể:**
```properties
db.url=jdbc:postgresql://abcdef.supabase.co:5432/postgres
db.user=postgres
db.password=MySecurePassword123
db.driver=org.postgresql.Driver
```

---

## Phần 3: Kết Nối và CRUD Operations

### 3.1 Class Quản Lý Kết Nối

Tạo file `DatabaseHelper.java`:

```java
package com.example.database;

import java.sql.*;
import java.io.InputStream;
import java.util.Properties;

public class DatabaseHelper {
    
    private static String DB_URL;
    private static String DB_USER;
    private static String DB_PASSWORD;
    private static String DB_DRIVER;
    
    static {
        try {
            // Đọc file cấu hình
            Properties props = new Properties();
            InputStream input = DatabaseHelper.class.getClassLoader()
                .getResourceAsStream("database.properties");
            props.load(input);
            
            DB_URL = props.getProperty("db.url");
            DB_USER = props.getProperty("db.user");
            DB_PASSWORD = props.getProperty("db.password");
            DB_DRIVER = props.getProperty("db.driver");
            
            // Load driver
            Class.forName(DB_DRIVER);
            System.out.println("✓ PostgreSQL Driver loaded successfully");
            
        } catch (Exception e) {
            System.out.println("✗ Error loading database configuration: " 
                + e.getMessage());
            e.printStackTrace();
        }
    }
    
    // Lấy kết nối mới
    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(DB_URL, DB_USER, DB_PASSWORD);
    }
    
    // Đóng resources
    public static void close(ResultSet rs, Statement stmt, Connection conn) {
        try {
            if (rs != null) rs.close();
            if (stmt != null) stmt.close();
            if (conn != null) conn.close();
        } catch (SQLException e) {
            System.out.println("Error closing resources: " + e.getMessage());
        }
    }
    
    // Overload - đóng PreparedStatement
    public static void close(PreparedStatement pstmt, Connection conn) {
        try {
            if (pstmt != null) pstmt.close();
            if (conn != null) conn.close();
        } catch (SQLException e) {
            System.out.println("Error closing resources: " + e.getMessage());
        }
    }
    
    // Kiểm tra kết nối
    public static boolean testConnection() {
        try (Connection conn = getConnection()) {
            System.out.println("✓ Database connection successful!");
            return true;
        } catch (SQLException e) {
            System.out.println("✗ Database connection failed: " 
                + e.getMessage());
            return false;
        }
    }
}
```

### 3.2 Tạo Model Class

Tạo file `User.java`:

```java
package com.example.model;

import java.time.LocalDateTime;

public class User {
    private int id;
    private String email;
    private String name;
    private LocalDateTime createdAt;
    
    // Constructor
    public User() {}
    
    public User(String email, String name) {
        this.email = email;
        this.name = name;
    }
    
    public User(int id, String email, String name, LocalDateTime createdAt) {
        this.id = id;
        this.email = email;
        this.name = name;
        this.createdAt = createdAt;
    }
    
    // Getters & Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public LocalDateTime getCreatedAt() { return createdAt; }
    public void setCreatedAt(LocalDateTime createdAt) { 
        this.createdAt = createdAt; 
    }
    
    @Override
    public String toString() {
        return "User{" +
                "id=" + id +
                ", email='" + email + '\'' +
                ", name='" + name + '\'' +
                ", createdAt=" + createdAt +
                '}';
    }
}
```

### 3.3 CRUD Operations - UserDAO

Tạo file `UserDAO.java`:

```java
package com.example.dao;

import com.example.database.DatabaseHelper;
import com.example.model.User;
import java.sql.*;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

public class UserDAO {
    
    // CREATE - Tạo bảng
    public static void createTable() {
        Connection conn = null;
        Statement stmt = null;
        
        try {
            conn = DatabaseHelper.getConnection();
            stmt = conn.createStatement();
            
            String sql = "CREATE TABLE IF NOT EXISTS users (" +
                        "id SERIAL PRIMARY KEY," +
                        "email VARCHAR(100) UNIQUE NOT NULL," +
                        "name VARCHAR(100) NOT NULL," +
                        "created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP" +
                        ")";
            
            stmt.execute(sql);
            System.out.println("✓ Table 'users' created successfully!");
            
        } catch (SQLException e) {
            System.out.println("✗ Error creating table: " + e.getMessage());
        } finally {
            DatabaseHelper.close(null, stmt, conn);
        }
    }
    
    // INSERT - Thêm user mới
    public static boolean insertUser(String email, String name) {
        Connection conn = null;
        PreparedStatement pstmt = null;
        
        try {
            conn = DatabaseHelper.getConnection();
            String sql = "INSERT INTO users (email, name) VALUES (?, ?)";
            
            pstmt = conn.prepareStatement(sql);
            pstmt.setString(1, email);
            pstmt.setString(2, name);
            
            int rowsInserted = pstmt.executeUpdate();
            if (rowsInserted > 0) {
                System.out.println("✓ User added successfully!");
                return true;
            }
            
        } catch (SQLException e) {
            System.out.println("✗ Error inserting user: " + e.getMessage());
        } finally {
            DatabaseHelper.close(pstmt, conn);
        }
        
        return false;
    }
    
    // SELECT - Lấy tất cả user
    public static List<User> getAllUsers() {
        List<User> users = new ArrayList<>();
        Connection conn = null;
        Statement stmt = null;
        ResultSet rs = null;
        
        try {
            conn = DatabaseHelper.getConnection();
            stmt = conn.createStatement();
            rs = stmt.executeQuery("SELECT * FROM users ORDER BY id DESC");
            
            while (rs.next()) {
                User user = new User(
                    rs.getInt("id"),
                    rs.getString("email"),
                    rs.getString("name"),
                    rs.getTimestamp("created_at").toLocalDateTime()
                );
                users.add(user);
            }
            
            System.out.println("✓ Retrieved " + users.size() + " users");
            
        } catch (SQLException e) {
            System.out.println("✗ Error retrieving users: " + e.getMessage());
        } finally {
            DatabaseHelper.close(rs, stmt, conn);
        }
        
        return users;
    }
    
    // SELECT - Lấy user theo ID
    public static User getUserById(int id) {
        Connection conn = null;
        PreparedStatement pstmt = null;
        ResultSet rs = null;
        
        try {
            conn = DatabaseHelper.getConnection();
            String sql = "SELECT * FROM users WHERE id = ?";
            pstmt = conn.prepareStatement(sql);
            pstmt.setInt(1, id);
            
            rs = pstmt.executeQuery();
            
            if (rs.next()) {
                return new User(
                    rs.getInt("id"),
                    rs.getString("email"),
                    rs.getString("name"),
                    rs.getTimestamp("created_at").toLocalDateTime()
                );
            }
            
        } catch (SQLException e) {
            System.out.println("✗ Error retrieving user: " + e.getMessage());
        } finally {
            DatabaseHelper.close(rs, pstmt, conn);
        }
        
        return null;
    }
    
    // UPDATE - Cập nhật user
    public static boolean updateUser(int id, String name) {
        Connection conn = null;
        PreparedStatement pstmt = null;
        
        try {
            conn = DatabaseHelper.getConnection();
            String sql = "UPDATE users SET name = ? WHERE id = ?";
            pstmt = conn.prepareStatement(sql);
            pstmt.setString(1, name);
            pstmt.setInt(2, id);
            
            int rowsUpdated = pstmt.executeUpdate();
            if (rowsUpdated > 0) {
                System.out.println("✓ User updated successfully!");
                return true;
            }
            
        } catch (SQLException e) {
            System.out.println("✗ Error updating user: " + e.getMessage());
        } finally {
            DatabaseHelper.close(pstmt, conn);
        }
        
        return false;
    }
    
    // DELETE - Xóa user
    public static boolean deleteUser(int id) {
        Connection conn = null;
        PreparedStatement pstmt = null;
        
        try {
            conn = DatabaseHelper.getConnection();
            String sql = "DELETE FROM users WHERE id = ?";
            pstmt = conn.prepareStatement(sql);
            pstmt.setInt(1, id);
            
            int rowsDeleted = pstmt.executeUpdate();
            if (rowsDeleted > 0) {
                System.out.println("✓ User deleted successfully!");
                return true;
            }
            
        } catch (SQLException e) {
            System.out.println("✗ Error deleting user: " + e.getMessage());
        } finally {
            DatabaseHelper.close(pstmt, conn);
        }
        
        return false;
    }
}
```

### 3.4 Main - Ví Dụ Sử Dụng

Tạo file `Main.java`:

```java
package com.example;

import com.example.database.DatabaseHelper;
import com.example.dao.UserDAO;
import com.example.model.User;
import java.util.List;

public class Main {
    
    public static void main(String[] args) {
        
        System.out.println("=== PostgreSQL Supabase + Java ===\n");
        
        // 1. Kiểm tra kết nối
        System.out.println("1. Testing Database Connection...");
        if (!DatabaseHelper.testConnection()) {
            System.out.println("Cannot connect to database. Exiting...");
            return;
        }
        System.out.println();
        
        // 2. Tạo bảng
        System.out.println("2. Creating Table...");
        UserDAO.createTable();
        System.out.println();
        
        // 3. Thêm users
        System.out.println("3. Inserting Users...");
        UserDAO.insertUser("john@example.com", "John Doe");
        UserDAO.insertUser("jane@example.com", "Jane Smith");
        UserDAO.insertUser("bob@example.com", "Bob Johnson");
        System.out.println();
        
        // 4. Lấy tất cả users
        System.out.println("4. Getting All Users...");
        List<User> users = UserDAO.getAllUsers();
        for (User user : users) {
            System.out.println("   " + user);
        }
        System.out.println();
        
        // 5. Lấy user theo ID
        System.out.println("5. Getting User by ID (ID=1)...");
        User user = UserDAO.getUserById(1);
        if (user != null) {
            System.out.println("   " + user);
        } else {
            System.out.println("   User not found!");
        }
        System.out.println();
        
        // 6. Cập nhật user
        System.out.println("6. Updating User (ID=1)...");
        UserDAO.updateUser(1, "John Updated");
        System.out.println();
        
        // 7. Xóa user
        System.out.println("7. Deleting User (ID=3)...");
        UserDAO.deleteUser(3);
        System.out.println();
        
        // 8. Lấy danh sách cuối cùng
        System.out.println("8. Final User List...");
        users = UserDAO.getAllUsers();
        for (User u : users) {
            System.out.println("   " + u);
        }
        
        System.out.println("\n=== Done! ===");
    }
}
```

---

## Phần 4: Quản Lý Connection Pool

### Tại sao cần Connection Pool?

- **Tạo connection** tốn thời gian
- **Connection Pool** tái sử dụng connections
- **Cải thiện performance** đáng kể

### 4.1 Sử dụng HikariCP

Thêm dependency vào `pom.xml`:

```xml
<dependency>
    <groupId>com.zaxxer</groupId>
    <artifactId>HikariCP</artifactId>
    <version>5.1.0</version>
</dependency>
```

### 4.2 Class Connection Pool

Tạo file `ConnectionPool.java`:

```java
package com.example.database;

import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import java.sql.Connection;
import java.sql.SQLException;
import java.util.Properties;
import java.io.InputStream;

public class ConnectionPool {
    
    private static HikariDataSource dataSource;
    
    static {
        try {
            // Đọc cấu hình
            Properties props = new Properties();
            InputStream input = ConnectionPool.class.getClassLoader()
                .getResourceAsStream("database.properties");
            props.load(input);
            
            String url = props.getProperty("db.url");
            String user = props.getProperty("db.user");
            String password = props.getProperty("db.password");
            
            // Cấu hình HikariCP
            HikariConfig config = new HikariConfig();
            config.setJdbcUrl(url);
            config.setUsername(user);
            config.setPassword(password);
            config.setMaximumPoolSize(10);        // Max connections
            config.setMinimumIdle(5);             // Min connections
            config.setConnectionTimeout(30000);   // 30 seconds
            config.setIdleTimeout(600000);        // 10 minutes
            config.setMaxLifetime(1800000);       // 30 minutes
            
            dataSource = new HikariDataSource(config);
            System.out.println("✓ HikariCP Connection Pool initialized");
            
        } catch (Exception e) {
            System.out.println("✗ Error initializing connection pool: " 
                + e.getMessage());
            e.printStackTrace();
        }
    }
    
    // Lấy connection từ pool
    public static Connection getConnection() throws SQLException {
        if (dataSource == null) {
            throw new SQLException("Connection pool not initialized");
        }
        return dataSource.getConnection();
    }
    
    // Đóng pool
    public static void close() {
        if (dataSource != null) {
            dataSource.close();
            System.out.println("✓ Connection pool closed");
        }
    }
}
```

---

## Troubleshooting

### Lỗi: "Connection refused"

**Nguyên nhân**: Không thể kết nối tới database

**Giải pháp**:
1. Kiểm tra URL, User, Password trong `database.properties`
2. Kiểm tra Region Supabase có match với khu vực của bạn
3. Kiểm tra URL có chứa port 5432

```properties
# Ví dụ URL đúng
db.url=jdbc:postgresql://abcdef123456.supabase.co:5432/postgres
```

### Lỗi: "SSL Error"

**Nguyên nhân**: Supabase yêu cầu SSL connection

**Giải pháp**: Thêm `?sslmode=require` vào URL

```properties
db.url=jdbc:postgresql://host:5432/postgres?sslmode=require
```

### Lỗi: "Connection timeout"

**Nguyên nhân**: Quá lâu để kết nối

**Giải pháp**: Tăng timeout

```properties
db.url=jdbc:postgresql://host:5432/postgres?connectTimeout=30&socketTimeout=60
```

### Lỗi: "PostgreSQL JDBC Driver not found"

**Giải pháp**:
1. Chắc chắn dependency đã được thêm vào `pom.xml`
2. Chạy `mvn clean install`
3. Rebuild project

### Lỗi: "Table does not exist"

**Giải pháp**:
1. Chạy `UserDAO.createTable()` trước
2. Hoặc tạo bảng manual trên Supabase SQL Editor:

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(100) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Cấu Trúc Project

```
MyJavaApp/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/
│   │   │       ├── Main.java
│   │   │       ├── database/
│   │   │       │   └── DatabaseHelper.java
│   │   │       ├── model/
│   │   │       │   └── User.java
│   │   │       └── dao/
│   │   │           └── UserDAO.java
│   │   └── resources/
│   │       └── database.properties
│   └── test/
└── pom.xml
```

---

## Checklist Hoàn Thành

- [ ] Đăng ký/Đăng nhập Supabase
- [ ] Tạo Project PostgreSQL trên Supabase
- [ ] Lấy connection string từ Settings → Database
- [ ] Thêm PostgreSQL JDBC Driver vào `pom.xml`
- [ ] Tạo file `database.properties`
- [ ] Tạo class `DatabaseHelper.java`
- [ ] Tạo class `User.java` (model)
- [ ] Tạo class `UserDAO.java` (CRUD)
- [ ] Tạo class `Main.java` (test)
- [ ] Chạy `DatabaseHelper.testConnection()` để kiểm tra
- [ ] Chạy CRUD operations để test
- [ ] (Optional) Setup Connection Pool với HikariCP

---

## Tài Liệu Tham Khảo

- **Supabase Docs**: https://supabase.com/docs
- **PostgreSQL JDBC Driver**: https://jdbc.postgresql.org/
- **HikariCP**: https://github.com/brettwooldridge/HikariCP
- **Java SQL Tutorial**: https://docs.oracle.com/javase/tutorial/jdbc/

---

**Version**: 1.0  
**Last Updated**: 2026  
**Language**: Vietnamese
