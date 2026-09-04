# Web Fundamentals: Browser, DOM & HTTP

> Tài liệu nền tảng dành cho người học JavaScript và Web Development.
> Mục tiêu là hiểu được **Browser → DOM → JavaScript → HTTP → Backend → JSON → UI**, trước khi học sâu về jQuery, Fetch hoặc React.

---

# 1. Tổng quan về Web

Khi người dùng truy cập một website, có thể hình dung quá trình cơ bản như sau:

```text
User
  ↓
Browser
  ↓
JavaScript
  ↓
HTTP Request
  ↓
Backend / Server
  ↓
HTTP Response
  ↓
JSON / HTML
  ↓
JavaScript
  ↓
DOM
  ↓
UI
```

Ví dụ:

Người dùng bấm nút:

```text
"Load Customers"
```

JavaScript gửi request:

```http
GET http://localhost:8080/customers
```

Spring Boot xử lý request:

```java
@GetMapping("/customers")
public List<Customer> getCustomers() {
    return customerService.getAllCustomers();
}
```

Backend trả về JSON:

```json
[
    {
        "id": 1,
        "name": "Huy Nguyen",
        "phone": "0393763427"
    },
    {
        "id": 2,
        "name": "John",
        "phone": "0123456789"
    }
]
```

JavaScript nhận JSON và cập nhật DOM:

```javascript
customers.forEach(customer => {
    $("#customerTableBody").append(`
        <tr>
            <td>${customer.name}</td>
            <td>${customer.phone}</td>
        </tr>
    `);
});
```

---

# 2. Browser

## 2.1 Browser là gì?

Browser là môi trường cho phép người dùng truy cập và chạy Web Application.

Một số browser phổ biến:

* Google Chrome
* Microsoft Edge
* Firefox
* Safari

Browser không chỉ dùng để hiển thị HTML.

Nó còn chịu trách nhiệm:

* Parse HTML
* Parse CSS
* Xây dựng DOM
* Chạy JavaScript
* Gửi HTTP request
* Nhận HTTP response
* Render giao diện
* Quản lý Cookie
* Quản lý Local Storage
* Thực thi Same-Origin Policy
* Xử lý CORS
* Cache tài nguyên

---

# 3. Browser hoạt động như thế nào?

Giả sử người dùng nhập:

```text
http://localhost:8080/customers
```

Browser sẽ thực hiện một chuỗi hoạt động.

```text
1. User nhập URL
        ↓
2. Browser phân tích URL
        ↓
3. Browser tạo HTTP Request
        ↓
4. Request gửi đến Server
        ↓
5. Server xử lý
        ↓
6. Server trả HTTP Response
        ↓
7. Browser nhận Response
        ↓
8. Browser xử lý dữ liệu
        ↓
9. Browser render UI
```

---

# 4. URL

URL là địa chỉ dùng để xác định một resource trên Internet hoặc trong hệ thống local.

Ví dụ:

```text
http://localhost:8080/customers
```

Có thể phân tích:

```text
http://localhost:8080/customers
│      │         │    │
│      │         │    └── Path
│      │         └─────── Port
│      └───────────────── Host
└──────────────────────── Protocol
```

## 4.1 Protocol

```text
http
```

hoặc:

```text
https
```

HTTP:

```text
http://example.com
```

HTTPS:

```text
https://example.com
```

HTTPS cung cấp kết nối được mã hóa bằng TLS.

---

# 5. Host

Ví dụ:

```text
localhost
```

`localhost` đại diện cho máy tính hiện tại.

Ví dụ:

```text
http://localhost:8080
```

có nghĩa là:

```text
Máy hiện tại
    ↓
Port 8080
```

Một hostname khác:

```text
example.com
```

---

# 6. Port

Port xác định ứng dụng/service đang lắng nghe request.

Ví dụ:

```text
http://localhost:8080
```

Port:

```text
8080
```

Spring Boot thường chạy trên:

```text
8080
```

Frontend dùng VS Code Live Server có thể chạy trên:

```text
5500
```

Do đó:

```text
Frontend
http://127.0.0.1:5500

Backend
http://localhost:8080
```

Hai origin này khác nhau.

Đây chính là một trong những nguyên nhân dẫn đến vấn đề **CORS**.

---

# 7. Browser DevTools

DevTools là một công cụ cực kỳ quan trọng đối với Web Developer.

Trong Chrome có thể mở bằng:

```text
F12
```

hoặc:

```text
Ctrl + Shift + I
```

Các tab quan trọng:

```text
Elements
Console
Network
Application
Sources
```

---

# 8. Elements

Tab **Elements** cho phép xem DOM hiện tại.

Ví dụ HTML:

```html
<table>
    <tbody id="customerTableBody">
        <tr>
            <td>Huy</td>
            <td>0393763427</td>
        </tr>
    </tbody>
</table>
```

Browser biến HTML thành DOM.

DevTools có thể hiển thị:

```text
table
 └── tbody
      └── tr
           ├── td
           └── td
```

---

# 9. Console

Console dùng để:

* Debug JavaScript
* In dữ liệu
* Kiểm tra lỗi
* Thử JavaScript

Ví dụ:

```javascript
console.log("Hello World");
```

Kết quả:

```text
Hello World
```

Có thể kiểm tra biến:

```javascript
const name = "Huy";

console.log(name);
```

Kết quả:

```text
Huy
```

---

# 10. Network

Network là một trong những tab quan trọng nhất khi làm Web.

Nó cho phép kiểm tra:

* HTTP Request
* HTTP Response
* URL
* HTTP Method
* Status Code
* Request Headers
* Response Headers
* Request Payload
* Response Body
* Timing

Ví dụ JavaScript:

```javascript
$.ajax({
    url: "http://localhost:8080/customers",
    type: "GET",
    success: function(data) {
        console.log(data);
    }
});
```

Trong Network có thể thấy:

```text
Request URL:
http://localhost:8080/customers

Request Method:
GET

Status Code:
200 OK
```

---

# 11. Application

Application thường được sử dụng để kiểm tra:

* Cookies
* Local Storage
* Session Storage
* Cache
* IndexedDB

Ví dụ Local Storage:

```javascript
localStorage.setItem("username", "Huy");
```

Lấy dữ liệu:

```javascript
const username = localStorage.getItem("username");

console.log(username);
```

Kết quả:

```text
Huy
```

Xóa:

```javascript
localStorage.removeItem("username");
```

---

# 12. DOM

## 12.1 DOM là gì?

DOM là viết tắt của:

```text
Document Object Model
```

Browser chuyển HTML thành một cấu trúc object/tree để JavaScript có thể thao tác.

Ví dụ HTML:

```html
<html>
    <body>
        <h1>Hello</h1>
        <p>Welcome</p>
    </body>
</html>
```

DOM có thể hình dung:

```text
html
└── body
    ├── h1
    │   └── "Hello"
    │
    └── p
        └── "Welcome"
```

JavaScript có thể:

* Tìm element
* Thay đổi nội dung
* Thay đổi attribute
* Thay đổi CSS
* Thêm element
* Xóa element
* Xử lý event

---

# 13. DOM và HTML khác nhau như thế nào?

HTML là source code:

```html
<h1 id="title">Hello</h1>
```

DOM là representation mà Browser tạo ra từ HTML.

JavaScript có thể truy cập DOM:

```javascript
const title = document.getElementById("title");
```

Sau đó thay đổi:

```javascript
title.textContent = "Hello Huy";
```

Browser sẽ hiển thị:

```text
Hello Huy
```

---

# 14. DOM Selector

## 14.1 getElementById

HTML:

```html
<h1 id="title">Hello</h1>
```

JavaScript:

```javascript
const element = document.getElementById("title");
```

---

## 14.2 querySelector

```javascript
const element = document.querySelector("#title");
```

Class:

```javascript
const element = document.querySelector(".title");
```

Tag:

```javascript
const element = document.querySelector("h1");
```

---

## 14.3 querySelectorAll

HTML:

```html
<p class="item">A</p>
<p class="item">B</p>
<p class="item">C</p>
```

JavaScript:

```javascript
const items = document.querySelectorAll(".item");
```

Có thể loop:

```javascript
items.forEach(item => {
    console.log(item.textContent);
});
```

Output:

```text
A
B
C
```

---

# 15. Thay đổi nội dung DOM

HTML:

```html
<h1 id="title">Hello</h1>
```

JavaScript:

```javascript
const title = document.getElementById("title");

title.textContent = "Hello Huy";
```

Kết quả:

```html
<h1 id="title">Hello Huy</h1>
```

---

# 16. textContent vs innerHTML

## textContent

```javascript
element.textContent = "Hello";
```

Dùng khi muốn set text.

Ví dụ:

```javascript
element.textContent = "<b>Hello</b>";
```

Browser sẽ hiển thị:

```text
<b>Hello</b>
```

Nó coi nội dung là text.

---

## innerHTML

```javascript
element.innerHTML = "<b>Hello</b>";
```

Browser sẽ render:

**Hello**

`innerHTML` cho phép chèn HTML.

Tuy nhiên cần cẩn thận khi dữ liệu đến từ user hoặc nguồn không tin cậy vì có thể dẫn tới XSS.

---

# 17. Thay đổi Attribute

HTML:

```html
<input id="email" type="text">
```

JavaScript:

```javascript
const email = document.getElementById("email");

email.setAttribute("placeholder", "Enter email");
```

Lấy attribute:

```javascript
const type = email.getAttribute("type");

console.log(type);
```

Output:

```text
text
```

---

# 18. Thay đổi CSS

HTML:

```html
<p id="message">Hello</p>
```

JavaScript:

```javascript
const message = document.getElementById("message");

message.style.fontSize = "30px";
message.style.fontWeight = "bold";
```

---

# 19. Thay đổi class

HTML:

```html
<div id="box"></div>
```

JavaScript:

```javascript
const box = document.getElementById("box");

box.classList.add("active");
```

Xóa:

```javascript
box.classList.remove("active");
```

Toggle:

```javascript
box.classList.toggle("active");
```

Kiểm tra:

```javascript
box.classList.contains("active");
```

---

# 20. Tạo DOM Element

JavaScript:

```javascript
const p = document.createElement("p");

p.textContent = "Hello Huy";

document.body.appendChild(p);
```

Browser sẽ tạo:

```html
<p>Hello Huy</p>
```

---

# 21. Xóa DOM Element

HTML:

```html
<p id="message">Hello</p>
```

JavaScript:

```javascript
const message = document.getElementById("message");

message.remove();
```

---

# 22. Event

Event là một hành động xảy ra trong browser.

Ví dụ:

* click
* submit
* change
* input
* keydown
* mouseover
* load

---

# 23. Click Event

HTML:

```html
<button id="btn">Click me</button>
```

JavaScript:

```javascript
const button = document.getElementById("btn");

button.addEventListener("click", function() {
    console.log("Button clicked");
});
```

Khi user click:

```text
Button clicked
```

---

# 24. Input Event

HTML:

```html
<input id="name">
```

JavaScript:

```javascript
const input = document.getElementById("name");

input.addEventListener("input", function() {
    console.log(input.value);
});
```

Nếu user nhập:

```text
Huy
```

Console sẽ nhận:

```text
H
Hu
Huy
```

---

# 25. Form Submit

HTML:

```html
<form id="customerForm">

    <input id="name">

    <button type="submit">
        Save
    </button>

</form>
```

JavaScript:

```javascript
const form = document.getElementById("customerForm");

form.addEventListener("submit", function(event) {

    event.preventDefault();

    console.log("Form submitted");

});
```

## Tại sao cần preventDefault()?

Browser mặc định có thể submit form và reload page.

```javascript
event.preventDefault();
```

ngăn hành vi mặc định đó.

Điều này rất quan trọng khi sử dụng AJAX/Fetch để submit form mà không reload trang.

---

# 26. Event Bubbling

HTML:

```html
<div id="parent">
    <button id="child">
        Click
    </button>
</div>
```

JavaScript:

```javascript
document.getElementById("parent")
    .addEventListener("click", function() {
        console.log("Parent");
    });

document.getElementById("child")
    .addEventListener("click", function() {
        console.log("Child");
    });
```

Click button:

```text
Child
Parent
```

Event được bubble từ child lên parent.

---

# 27. HTTP

## 27.1 HTTP là gì?

HTTP là protocol dùng để giao tiếp giữa client và server.

Ví dụ:

```text
Browser
    ↓
HTTP Request
    ↓
Spring Boot
    ↓
HTTP Response
    ↓
Browser
```

---

# 28. HTTP Request

Một HTTP request có thể gồm:

```text
Method
URL
Headers
Body
```

Ví dụ:

```http
GET /customers HTTP/1.1
Host: localhost:8080
Accept: application/json
```

---

# 29. HTTP Response

Server trả về:

```text
Status Code
Headers
Body
```

Ví dụ:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

Body:

```json
[
    {
        "id": 1,
        "name": "Huy Nguyen"
    }
]
```

---

# 30. HTTP Methods

Các HTTP methods quan trọng:

| Method | Ý nghĩa                    |
| ------ | -------------------------- |
| GET    | Lấy dữ liệu                |
| POST   | Tạo dữ liệu                |
| PUT    | Cập nhật toàn bộ resource  |
| PATCH  | Cập nhật một phần resource |
| DELETE | Xóa dữ liệu                |

---

# 31. GET

Dùng để lấy dữ liệu.

Request:

```http
GET /customers
```

Spring Boot:

```java
@GetMapping("/customers")
public List<Customer> getCustomers() {
    return customerService.getAllCustomers();
}
```

---

# 32. POST

Dùng để tạo dữ liệu.

Request:

```http
POST /customers
Content-Type: application/json
```

Body:

```json
{
    "name": "Huy Nguyen",
    "phone": "0393763427",
    "email": "huy@example.com"
}
```

Spring Boot:

```java
@PostMapping("/customers")
public Customer createCustomer(
        @RequestBody Customer customer) {

    return customerService.create(customer);
}
```

---

# 33. PUT

Dùng để cập nhật resource.

```http
PUT /customers/1
```

Body:

```json
{
    "name": "Huy Nguyen",
    "phone": "0999999999",
    "email": "huy@example.com"
}
```

---

# 34. PATCH

Dùng để cập nhật một phần.

Ví dụ chỉ muốn thay đổi phone:

```http
PATCH /customers/1
```

Body:

```json
{
    "phone": "0999999999"
}
```

---

# 35. DELETE

Dùng để xóa resource.

```http
DELETE /customers/1
```

Spring Boot:

```java
@DeleteMapping("/customers/{id}")
public void deleteCustomer(@PathVariable Long id) {

    customerService.delete(id);

}
```

---

# 36. HTTP Status Code

Status code rất quan trọng trong Web Development.

## 2xx — Success

### 200 OK

Request thành công.

```http
HTTP/1.1 200 OK
```

Ví dụ:

```text
GET /customers
→ 200 OK
```

---

### 201 Created

Resource được tạo thành công.

```text
POST /customers
→ 201 Created
```

---

### 204 No Content

Request thành công nhưng không có response body.

Thường gặp với DELETE.

```text
DELETE /customers/1
→ 204 No Content
```

---

# 37. 4xx — Client Error

## 400 Bad Request

Request không hợp lệ.

Ví dụ:

```json
{
    "email": "invalid"
}
```

---

## 401 Unauthorized

Client chưa được authentication.

```text
401 Unauthorized
```

---

## 403 Forbidden

Client đã được xác thực nhưng không có quyền.

```text
403 Forbidden
```

---

## 404 Not Found

Resource không tồn tại.

```text
GET /customers/999999
→ 404 Not Found
```

---

# 38. 5xx — Server Error

## 500 Internal Server Error

Server gặp lỗi.

Ví dụ:

```text
GET /customers
→ 500 Internal Server Error
```

Có thể do:

* NullPointerException
* Database error
* Application bug
* Unexpected server error

---

# 39. JSON

JSON thường được sử dụng để trao đổi dữ liệu giữa frontend và backend.

Ví dụ:

```json
{
    "id": 1,
    "name": "Huy Nguyen",
    "phone": "0393763427",
    "email": "huy@example.com"
}
```

JSON array:

```json
[
    {
        "id": 1,
        "name": "Huy"
    },
    {
        "id": 2,
        "name": "John"
    }
]
```

---

# 40. JavaScript Object vs JSON

JavaScript Object:

```javascript
const customer = {
    name: "Huy",
    phone: "0393763427"
};
```

JSON:

```json
{
    "name": "Huy",
    "phone": "0393763427"
}
```

JSON là text format.

JavaScript Object là object trong JavaScript runtime.

---

# 41. JSON.stringify()

Chuyển JavaScript Object → JSON string.

```javascript
const customer = {
    name: "Huy",
    phone: "0393763427"
};

const json = JSON.stringify(customer);

console.log(json);
```

Output:

```json
{"name":"Huy","phone":"0393763427"}
```

---

# 42. JSON.parse()

Chuyển JSON string → JavaScript Object.

```javascript
const json = '{"name":"Huy","phone":"0393763427"}';

const customer = JSON.parse(json);

console.log(customer.name);
```

Output:

```text
Huy
```

---

# 43. AJAX

AJAX là cách JavaScript giao tiếp với server mà không cần reload toàn bộ page.

AJAX không phải là một programming language.

Có thể sử dụng:

* XMLHttpRequest
* jQuery AJAX
* Fetch API
* Axios

---

# 44. jQuery AJAX

Ví dụ gọi Spring Boot:

```javascript
$.ajax({
    url: "http://localhost:8080/customers",
    type: "GET",

    success: function(customers) {

        console.log(customers);

    },

    error: function(xhr) {

        console.error(xhr);

    }
});
```

---

# 45. Render dữ liệu vào DOM

Backend trả:

```json
[
    {
        "name": "Huy",
        "phone": "0393763427"
    },
    {
        "name": "John",
        "phone": "0123456789"
    }
]
```

HTML:

```html
<table>

    <thead>
        <tr>
            <th>Name</th>
            <th>Phone</th>
        </tr>
    </thead>

    <tbody id="customerTableBody">
    </tbody>

</table>
```

JavaScript:

```javascript
$.ajax({
    url: "http://localhost:8080/customers",
    type: "GET",

    success: function(customers) {

        const tbody = $("#customerTableBody");

        tbody.empty();

        customers.forEach(function(customer) {

            const row = `
                <tr>
                    <td>${customer.name}</td>
                    <td>${customer.phone}</td>
                </tr>
            `;

            tbody.append(row);
        });
    }
});
```

Flow:

```text
GET /customers
       ↓
Spring Boot
       ↓
JSON
       ↓
jQuery
       ↓
forEach()
       ↓
HTML
       ↓
DOM
       ↓
Browser UI
```

---

# 46. Fetch API

Fetch là API hiện đại của browser để thực hiện HTTP request.

Ví dụ:

```javascript
fetch("http://localhost:8080/customers")
    .then(response => response.json())
    .then(customers => {

        console.log(customers);

    })
    .catch(error => {

        console.error(error);

    });
```

---

# 47. async / await

Code Fetch có thể viết dễ đọc hơn bằng `async/await`.

```javascript
async function loadCustomers() {

    try {

        const response =
            await fetch("http://localhost:8080/customers");

        const customers =
            await response.json();

        console.log(customers);

    } catch (error) {

        console.error(error);

    }
}
```

Gọi:

```javascript
loadCustomers();
```

---

# 48. Kiểm tra HTTP Error với Fetch

Một điểm quan trọng:

`fetch()` không tự động throw error chỉ vì server trả về `404` hoặc `500`.

Nên kiểm tra:

```javascript
if (!response.ok) {
    throw new Error("HTTP Error: " + response.status);
}
```

Ví dụ:

```javascript
async function loadCustomers() {

    try {

        const response =
            await fetch("http://localhost:8080/customers");

        if (!response.ok) {
            throw new Error(
                `HTTP Error: ${response.status}`
            );
        }

        const customers =
            await response.json();

        console.log(customers);

    } catch (error) {

        console.error(error);

    }
}
```

---

# 49. CORS

## 49.1 CORS là gì?

CORS:

```text
Cross-Origin Resource Sharing
```

Browser có cơ chế bảo mật gọi là:

```text
Same-Origin Policy
```

Ví dụ frontend:

```text
http://127.0.0.1:5500
```

Backend:

```text
http://localhost:8080
```

Đây là hai origin khác nhau.

Browser có thể chặn request nếu backend không cho phép origin đó.

---

# 50. Origin là gì?

Origin gồm:

```text
Protocol + Host + Port
```

Ví dụ:

```text
http://localhost:8080
```

là một origin.

```text
http://localhost:5500
```

là origin khác.

```text
https://localhost:8080
```

cũng là origin khác.

---

# 51. CORS trong Spring Boot

Có thể sử dụng:

```java
@CrossOrigin(
    origins = "http://127.0.0.1:5500"
)
@RestController
@RequestMapping("/customers")
public class CustomerController {

    @GetMapping
    public List<Customer> getCustomers() {
        return customerService.getAllCustomers();
    }
}
```

Nếu frontend có thể chạy bằng cả:

```text
http://localhost:5500
```

và:

```text
http://127.0.0.1:5500
```

có thể cấu hình:

```java
@CrossOrigin(
    origins = {
        "http://localhost:5500",
        "http://127.0.0.1:5500"
    }
)
```

---

# 52. Preflight Request

Một số cross-origin request sẽ có request trước gọi là:

```http
OPTIONS
```

Ví dụ:

```text
Browser
   ↓
OPTIONS /customers
   ↓
Server
   ↓
Browser kiểm tra CORS
   ↓
GET /customers
```

Preflight thường xảy ra khi request không thuộc nhóm "simple request", chẳng hạn do method hoặc một số request headers/content type.

---

# 53. Content-Type

Header:

```http
Content-Type: application/json
```

cho biết request body chứa JSON.

Ví dụ POST:

```http
POST /customers
Content-Type: application/json
```

Body:

```json
{
    "name": "Huy"
}
```

Với GET request không có request body, thông thường không cần set:

```javascript
contentType: "application/json"
```

Ví dụ GET đơn giản:

```javascript
$.ajax({
    url: "http://localhost:8080/customers",
    type: "GET",

    success: function(data) {
        console.log(data);
    }
});
```

---

# 54. Request Headers

HTTP request có thể chứa headers.

Ví dụ:

```http
Accept: application/json
Authorization: Bearer xxx
Content-Type: application/json
```

Trong JavaScript:

```javascript
fetch("/customers", {
    headers: {
        "Accept": "application/json"
    }
});
```

---

# 55. Request Body

GET thường không cần body.

POST thường có body:

```javascript
fetch("/customers", {

    method: "POST",

    headers: {
        "Content-Type": "application/json"
    },

    body: JSON.stringify({
        name: "Huy",
        phone: "0393763427"
    })

});
```

---

# 56. HTTP và REST API

REST API thường sử dụng HTTP methods để thao tác resource.

Ví dụ resource:

```text
customers
```

API:

```text
GET    /customers
GET    /customers/1
POST   /customers
PUT    /customers/1
PATCH  /customers/1
DELETE /customers/1
```

Có thể hình dung:

```text
GET /customers
    ↓
Get all customers

GET /customers/1
    ↓
Get customer 1

POST /customers
    ↓
Create customer

PUT /customers/1
    ↓
Update customer 1

DELETE /customers/1
    ↓
Delete customer 1
```

---

# 57. Browser → Spring Boot Example

## Frontend

```html
<!DOCTYPE html>
<html>

<head>
    <title>Customer Management</title>

    <script
        src="https://code.jquery.com/jquery-3.7.1.min.js">
    </script>
</head>

<body>

    <h1>Customers</h1>

    <button id="loadCustomers">
        Load Customers
    </button>

    <table border="1">

        <thead>
            <tr>
                <th>Name</th>
                <th>Phone</th>
                <th>Email</th>
            </tr>
        </thead>

        <tbody id="customerTableBody">
        </tbody>

    </table>

    <script>

        $("#loadCustomers").click(function() {

            $.ajax({

                url: "http://localhost:8080/customers",

                type: "GET",

                success: function(customers) {

                    const tbody =
                        $("#customerTableBody");

                    tbody.empty();

                    customers.forEach(function(customer) {

                        tbody.append(`
                            <tr>
                                <td>${customer.name}</td>
                                <td>${customer.phone}</td>
                                <td>${customer.email}</td>
                            </tr>
                        `);

                    });

                },

                error: function(xhr) {

                    console.error(
                        "Error:",
                        xhr.status
                    );

                }

            });

        });

    </script>

</body>

</html>
```

---

# 58. Backend Spring Boot

Controller:

```java
@RestController
@RequestMapping("/customers")
@CrossOrigin(
    origins = {
        "http://localhost:5500",
        "http://127.0.0.1:5500"
    }
)
public class CustomerController {

    @GetMapping
    public List<Customer> getCustomers() {

        return customerService
                .getAllCustomers();

    }
}
```

---

# 59. Complete Flow

Khi user click:

```text
Load Customers
```

Flow:

```text
┌──────────────┐
│    User      │
└──────┬───────┘
       │ Click
       ↓
┌──────────────┐
│ JavaScript   │
│ / jQuery     │
└──────┬───────┘
       │
       │ GET /customers
       ↓
┌──────────────┐
│   Browser    │
└──────┬───────┘
       │
       │ HTTP Request
       ↓
┌──────────────┐
│ Spring Boot  │
└──────┬───────┘
       │
       │ Query Database
       ↓
┌──────────────┐
│   Database   │
└──────┬───────┘
       │
       │ Customer Data
       ↓
┌──────────────┐
│ Spring Boot  │
└──────┬───────┘
       │
       │ JSON Response
       ↓
┌──────────────┐
│ JavaScript   │
└──────┬───────┘
       │
       │ Update DOM
       ↓
┌──────────────┐
│     UI       │
└──────────────┘
```

---

# 60. Cache và HTTP 304

Khi sử dụng Browser, đôi khi Network hiển thị:

```text
304 Not Modified
```

Điều này thường liên quan đến HTTP caching.

Nó không nhất thiết có nghĩa API bị lỗi.

Ví dụ:

```text
Browser
   ↓
Request resource
   ↓
Server kiểm tra cache
   ↓
Resource chưa thay đổi
   ↓
304 Not Modified
```

Browser có thể sử dụng phiên bản đã cache.

---

# 61. Referrer Policy

DevTools đôi khi hiển thị:

```text
strict-origin-when-cross-origin
```

Đây là một **Referrer Policy**.

Nó quy định browser gửi thông tin referrer như thế nào trong các request.

Nó không phải nguyên nhân trực tiếp của lỗi CORS.

Khi debug CORS, nên tập trung vào:

```text
Access-Control-Allow-Origin
OPTIONS
Origin
Request Headers
Response Headers
```

---

# 62. Những kiến thức Browser quan trọng cho Developer

Nên nắm:

```text
Browser
├── URL
├── HTTP Request/Response
├── DevTools
│   ├── Elements
│   ├── Console
│   ├── Network
│   └── Application
├── Cookie
├── Local Storage
├── Session Storage
├── Cache
├── Same-Origin Policy
└── CORS
```

---

# 63. Những kiến thức DOM quan trọng

```text
DOM
├── DOM Tree
├── Selector
├── Element
├── textContent
├── innerHTML
├── Attribute
├── classList
├── style
├── createElement
├── appendChild
├── remove
└── Event
    ├── click
    ├── input
    ├── change
    ├── submit
    └── keyboard events
```

---

# 64. Những kiến thức HTTP quan trọng

```text
HTTP
├── Request
│   ├── Method
│   ├── URL
│   ├── Headers
│   └── Body
│
├── Response
│   ├── Status Code
│   ├── Headers
│   └── Body
│
├── Methods
│   ├── GET
│   ├── POST
│   ├── PUT
│   ├── PATCH
│   └── DELETE
│
├── Status Codes
│   ├── 2xx
│   ├── 4xx
│   └── 5xx
│
├── JSON
├── REST API
└── CORS
```

---

# 65. Bài tập thực hành

## Exercise 1 — DOM

Tạo:

```html
<h1 id="title">
    Hello
</h1>

<button id="changeButton">
    Change
</button>
```

Khi click button, thay đổi:

```text
Hello
```

thành:

```text
Hello Huy
```

---

## Exercise 2 — DOM + Input

Tạo:

```html
<input id="name">

<button id="button">
    Display
</button>

<p id="result"></p>
```

Khi user nhập:

```text
Huy
```

và click:

```text
Display
```

hiển thị:

```text
Hello Huy
```

---

# 66. Exercise 3 — Dynamic Table

Cho JSON:

```javascript
const customers = [
    {
        name: "Huy",
        phone: "0393763427"
    },
    {
        name: "John",
        phone: "0123456789"
    }
];
```

Render thành:

```text
+---------+------------+
| Name    | Phone      |
+---------+------------+
| Huy     | 0393763427 |
| John    | 0123456789 |
+---------+------------+
```

---

# 67. Exercise 4 — HTTP GET

Gọi API:

```text
GET http://localhost:8080/customers
```

bằng Fetch.

Yêu cầu:

1. Gọi API
2. Parse JSON
3. Log data
4. Render vào table
5. Handle error

---

# 68. Exercise 5 — POST

Tạo form:

```html
<input id="name">
<input id="phone">
<input id="email">

<button id="save">
    Save
</button>
```

Khi click:

```text
POST /customers
```

Body:

```json
{
    "name": "...",
    "phone": "...",
    "email": "..."
}
```

---

# 69. Exercise 6 — Customer Management

Xây dựng mini project:

```text
Customer Management
```

Chức năng:

```text
Create Customer
List Customers
Update Customer
Delete Customer
```

API:

```text
GET    /customers
GET    /customers/{id}
POST   /customers
PUT    /customers/{id}
DELETE /customers/{id}
```

Frontend:

```text
HTML
CSS
JavaScript
jQuery
```

Backend:

```text
Spring Boot
```

---

# 70. Sau khi học xong Browser + DOM + HTTP

Nên học tiếp theo thứ tự:

```text
JavaScript Fundamentals
        ↓
Browser
        ↓
DOM
        ↓
Events
        ↓
HTTP
        ↓
AJAX
        ↓
JSON
        ↓
Promise
        ↓
async / await
        ↓
Fetch API
        ↓
jQuery
        ↓
React
```

---

# 71. Tại sao học DOM trước React?

React thực tế giúp developer quản lý UI theo cách hiện đại hơn.

Nếu chưa hiểu DOM, developer dễ học React theo kiểu:

```text
Học thuộc useState
Học thuộc useEffect
Học thuộc props
```

nhưng khó hiểu bản chất.

Ví dụ React:

```javascript
const [name, setName] = useState("");
```

Khi:

```javascript
setName("Huy");
```

React sẽ cập nhật UI dựa trên state.

Để hiểu điều này tốt hơn, cần hiểu trước:

```text
State
    ↓
UI
    ↓
DOM
    ↓
Browser Render
```

---

# 72. Tại sao HTTP quan trọng khi học React?

React thường xuyên gọi API.

Ví dụ:

```javascript
useEffect(() => {

    fetch("/api/customers")
        .then(response => response.json())
        .then(data => {
            setCustomers(data);
        });

}, []);
```

Nếu không hiểu HTTP, developer sẽ khó hiểu:

```text
GET
POST
401
403
404
500
CORS
Authorization
Content-Type
JSON
Request
Response
```

---

# 73. Interview Questions

## Beginner

### Q1. DOM là gì?

DOM là viết tắt của Document Object Model.

Browser tạo DOM từ HTML để JavaScript có thể truy cập và thay đổi cấu trúc, nội dung và thuộc tính của trang.

---

### Q2. Browser làm gì với HTML?

Browser parse HTML và xây dựng DOM tree.

Sau đó browser sử dụng DOM, CSS và JavaScript để tạo và cập nhật giao diện.

---

### Q3. HTTP là gì?

HTTP là protocol cho phép client và server giao tiếp với nhau.

---

### Q4. GET và POST khác nhau như thế nào?

GET thường dùng để lấy dữ liệu.

POST thường dùng để tạo resource hoặc gửi dữ liệu lên server.

---

### Q5. 404 nghĩa là gì?

```text
404 Not Found
```

Resource được yêu cầu không tồn tại hoặc server không tìm thấy resource tương ứng.

---

### Q6. 500 nghĩa là gì?

```text
500 Internal Server Error
```

Server gặp lỗi khi xử lý request.

---

# 74. Intermediate Interview Questions

### Q7. CORS là gì?

CORS là cơ chế cho phép server quy định những cross-origin request nào browser được phép thực hiện.

---

### Q8. Same-Origin Policy là gì?

Đây là một cơ chế bảo mật của browser nhằm hạn chế việc một origin truy cập tài nguyên từ origin khác.

---

### Q9. Origin gồm những thành phần nào?

```text
Protocol
+
Host
+
Port
```

Ví dụ:

```text
http://localhost:8080
```

---

### Q10. 304 có phải lỗi không?

Không nhất thiết.

`304 Not Modified` thường được sử dụng trong cơ chế HTTP caching để báo rằng resource chưa thay đổi.

---

### Q11. Preflight request là gì?

Preflight là request `OPTIONS` mà browser có thể gửi trước một số cross-origin request để kiểm tra server có cho phép request đó hay không.

---

### Q12. `textContent` và `innerHTML` khác nhau thế nào?

`textContent` xử lý nội dung dưới dạng text.

```javascript
element.textContent = "<b>Hello</b>";
```

`innerHTML` parse nội dung như HTML.

```javascript
element.innerHTML = "<b>Hello</b>";
```

Khi sử dụng dữ liệu không tin cậy, cần đặc biệt cẩn thận với `innerHTML`.

---

# 75. Advanced Interview Questions

### Q13. Event Bubbling là gì?

Event Bubbling là cơ chế event xảy ra ở element con và tiếp tục bubble lên các ancestor.

Ví dụ:

```text
button
  ↓
div
  ↓
body
  ↓
html
```

---

### Q14. Fetch có tự throw error khi server trả 404 không?

Không.

Ví dụ:

```javascript
const response = await fetch("/customers");
```

Nếu server trả:

```text
404
```

Fetch vẫn có thể resolve Promise.

Do đó nên kiểm tra:

```javascript
if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
}
```

---

### Q15. HTTP Request gồm những gì?

Thông thường:

```text
Method
URL
Headers
Body
```

---

### Q16. HTTP Response gồm những gì?

```text
Status Code
Headers
Body
```

---

### Q17. REST API là gì?

REST API là một cách thiết kế API dựa trên resource và sử dụng HTTP methods để thao tác resource.

Ví dụ:

```text
GET    /customers
POST   /customers
GET    /customers/1
PUT    /customers/1
DELETE /customers/1
```

---

# 76. Checklist kiến thức

## Browser

* [ ] Browser là gì?
* [ ] URL
* [ ] Protocol
* [ ] Host
* [ ] Port
* [ ] localhost
* [ ] DevTools
* [ ] Elements
* [ ] Console
* [ ] Network
* [ ] Application
* [ ] Cookie
* [ ] Local Storage
* [ ] Session Storage
* [ ] Cache
* [ ] Same-Origin Policy
* [ ] CORS

## DOM

* [ ] DOM là gì?
* [ ] DOM Tree
* [ ] getElementById
* [ ] querySelector
* [ ] querySelectorAll
* [ ] textContent
* [ ] innerHTML
* [ ] Attribute
* [ ] classList
* [ ] style
* [ ] createElement
* [ ] appendChild
* [ ] remove
* [ ] Event
* [ ] Event Bubbling
* [ ] Form
* [ ] preventDefault

## HTTP

* [ ] Request
* [ ] Response
* [ ] URL
* [ ] Headers
* [ ] Body
* [ ] GET
* [ ] POST
* [ ] PUT
* [ ] PATCH
* [ ] DELETE
* [ ] 200
* [ ] 201
* [ ] 204
* [ ] 400
* [ ] 401
* [ ] 403
* [ ] 404
* [ ] 500
* [ ] JSON
* [ ] REST API
* [ ] CORS
* [ ] OPTIONS
* [ ] Preflight
* [ ] Content-Type

---

# 77. Mental Model cần nhớ

Điều quan trọng nhất không phải học thuộc từng API.

Hãy hiểu flow:

```text
User
 ↓
Browser
 ↓
JavaScript
 ↓
Event
 ↓
HTTP Request
 ↓
Backend
 ↓
Database
 ↓
Backend
 ↓
HTTP Response
 ↓
JSON
 ↓
JavaScript
 ↓
DOM
 ↓
Browser
 ↓
User nhìn thấy UI
```

Ví dụ cụ thể:

```text
User click "Load Customers"
            ↓
JavaScript bắt click event
            ↓
fetch("/customers")
            ↓
HTTP GET
            ↓
Spring Boot Controller
            ↓
Service
            ↓
Repository
            ↓
Database
            ↓
Customer List
            ↓
JSON Response
            ↓
JavaScript
            ↓
forEach()
            ↓
DOM manipulation
            ↓
HTML Table
            ↓
Browser render
```

Đây chính là nền tảng để hiểu tốt hơn:

```text
JavaScript
    ↓
jQuery
    ↓
Fetch / AJAX
    ↓
React
    ↓
React + REST API
    ↓
React + Spring Boot
```

---

# 78. Learning Roadmap

Một roadmap phù hợp cho Web Developer:

```text
                    JavaScript
                        │
            ┌───────────┴───────────┐
            ↓                       ↓
        Language                  Browser
            │                       │
            ↓                       ↓
    Function / Array /        DOM / Event
    Object / ES6              DevTools
            │                       │
            └───────────┬───────────┘
                        ↓
                       HTTP
                        │
             ┌──────────┼──────────┐
             ↓          ↓          ↓
           AJAX       Fetch      JSON
             │          │          │
             └──────────┼──────────┘
                        ↓
                  Promise
                        ↓
                  async/await
                        ↓
                     jQuery
                        ↓
                      React
                        ↓
              React + REST API
                        ↓
             React + Spring Boot
```

## Mục tiêu cuối cùng

Không chỉ biết viết:

```javascript
fetch("/customers");
```

mà phải hiểu:

```text
Tại sao fetch được gọi?
        ↓
Request đi đâu?
        ↓
HTTP method là gì?
        ↓
Backend nhận request thế nào?
        ↓
Backend trả status code gì?
        ↓
Response body là gì?
        ↓
JSON được parse thế nào?
        ↓
JavaScript nhận data thế nào?
        ↓
DOM/UI được cập nhật thế nào?
        ↓
Browser render lại giao diện thế nào?
```

Đây là nền tảng Web Development rất quan trọng trước khi chuyển sang các framework như **React, Vue hoặc Angular**.
