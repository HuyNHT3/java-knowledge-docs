# Tổng quan về HTTP, REST API và các thành phần nền tảng

## 1. HTTP/HTTPS
Giao thức giao tiếp giữa Client và Server.
*   **HTTP**: Truyền tải dữ liệu không mã hóa.
*   **HTTPS**: Phiên bản bảo mật (dùng TLS/SSL để mã hóa dữ liệu).

### HTTP Request
Cấu trúc: `Request Line` (Method + URL + Version) | `Header` | `Blank Line` | `Body`.
*   **Method**: `GET` (lấy), `POST` (tạo), `PUT` (cập nhật toàn bộ), `PATCH` (cập nhật một phần), `DELETE` (xóa).

### HTTP Response
Cấu trúc: `Status Line` (Version + Status Code + Message) | `Header` | `Blank Line` | `Body`.

### HTTP Status Code
*   **2xx (Success)**: `200 OK`, `201 Created`, `204 No Content`.
*   **3xx (Redirection)**: `301`, `302`, `304`.
*   **4xx (Client Error)**: `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `405 Method Not Allowed`.
*   **5xx (Server Error)**: `500 Internal Server Error`, `503 Service Unavailable`.

### Các thành phần khác
*   **Header**: Chứa metadata (vd: `Content-Type`, `Authorization`, `Accept`).
*   **Body**: Chứa dữ liệu chính.
*   **Cookie**: Lưu trữ nhỏ tại Client, gửi kèm các request tiếp theo. Thuộc tính quan trọng: `HttpOnly`, `Secure`, `SameSite`.
*   **Session**: Lưu trạng thái tại Server, kết nối với Client thông qua Session ID (thường lưu trong Cookie).

---

## 2. REST API
Phong cách thiết kế API tập trung vào **Resource** (tài nguyên) kết hợp với HTTP Method.

### Các thành phần chính
*   **Resource URL**: Vd: `/api/users`, `/api/users/1`.
*   **Path Parameter**: Tham số trên URL (vd: `.../users/123`).
*   **Query Parameter**: Tham số lọc/phân trang (vd: `.../users?page=1`).
*   **Request/Response**: Thường trao đổi dữ liệu dưới định dạng **JSON**.

### CRUD Flow
Thiết kế chuẩn:
*   `GET /api/users`: Lấy danh sách.
*   `GET /api/users/{id}`: Lấy một chi tiết.
*   `POST /api/users`: Tạo mới.
*   `PUT /api/users/{id}`: Cập nhật.
*   `DELETE /api/users/{id}`: Xóa.

---

## 3. Các thành phần nền tảng khác
*   **Servlet/Filter/Listener**:
    *   **Servlet**: Servlet là một Java API/component dùng để xử lý HTTP request và tạo HTTP response. Nó là nền tảng mà Spring MVC sử dụng để xây dựng web application truyền thống.
    *   **Filter**: Chặn/xử lý request/response trước hoặc sau khi đến Servlet.
    *   **Listener**: Lắng nghe sự kiện trong ứng dụng web.
*   **Maven/Gradle**: Công cụ quản lý phụ thuộc (dependency) và xây dựng dự án.
*   **Application Server (vd: Tomcat)**: Môi trường chạy các ứng dụng Java Web (Servlet Container).

## 5. RESFul Service đơn giản
* Link: https://spring-io.translate.goog/guides/gs/rest-service?_x_tr_sl=en&_x_tr_tl=vi&_x_tr_hl=vi&_x_tr_pto=tc&_x_tr_hist=true