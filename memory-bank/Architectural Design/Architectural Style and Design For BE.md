# CẨM NĂNG THIẾT KẾ RESTful API VÀ KIẾN TRÚC BACK-END
> **Góc nhìn của Senior Back-end Developer**  
> *Được trích lọc, hệ thống hóa và cô đọng từ Luận án Tiến sĩ của Roy T. Fielding (2000) & Thực tiễn phát triển ứng dụng phân tán.*

---

## 1. TRIẾT LÝ NỀN TẢNG: THIẾT KẾ HƯỚNG THUỘC TÍNH CHẤT LƯỢNG

Trong vai trò Senior Back-end Developer, sai lầm phổ biến nhất là sao chép các mẫu URL (`/getUsers`, `/updateUser`) hoặc áp dụng công nghệ một cách máy móc. Kiến trúc REST của Roy Fielding không bắt đầu từ mã nguồn, mà bắt đầu từ việc **đánh đổi các thuộc tính chất lượng (Architectural Properties)** thông qua hệ ràng buộc.

### 1.1. Trừu tượng hóa thời gian chạy (Run-time Abstraction)
Kiến trúc phần mềm phân tán không phải là cây thư mục code tĩnh, mà là sự tương tác giữa các phần tử khi hệ thống đang vận hành:
* **Component**: Đơn vị tính toán hoặc quản lý dữ liệu (Origin Server, Microservice, Database, Proxy, Gateway).
* **Connector**: Cơ chế chuyển giao dữ liệu/điều khiển giữa các component (HTTP Client/Server Connector, gRPC Channel, Database Driver). Connector **không** xử lý logic nghiệp vụ.
* **Data Element**: Dữ liệu di chuyển qua connector (Resource Identifier/URI, Representation Payload, Header Metadata).

### 1.2. Các thuộc tính chất lượng sống còn của Back-end
1. **Scalability (Khả năng mở rộng)**: Đạt được nhờ ràng buộc **Stateless** (Server không lưu session state) và **Caching**.
2. **Performance (Hiệu năng)**: Phân biệt rõ *Network Performance* (băng thông, overhead), *User-Perceived Performance* (độ trễ người dùng cảm nhận) và *Network Efficiency* (giảm request thừa nhờ Caching/CDN).
3. **Visibility (Tính minh bạch)**: Khả năng các nút trung gian (Proxy, API Gateway, CDN) hiểu được ý nghĩa của thông điệp (qua HTTP Method & Status Code) mà không cần parse JSON Body.
4. **Evolvability (Khả năng tiến hóa)**: Đạt được nhờ **Uniform Interface** & **Layered System**, giúp nâng cấp Back-end độc lập với Client.

---

## 2. CHUẨN NĂNG THIẾT KẾ RESOURCE-ORIENTED API (LEVEL 2 REST)

### 2.1. Phân biệt Resource, Representation và Identifier
* **Resource (Tài nguyên)**: Thực thể thông tin trừu tượng (ví dụ: `Order`, `Customer`, `Product`).
* **Resource Identifier (URI)**: Tên định danh duy nhất cho tài nguyên (ví dụ: `/api/v1/orders/1024`).
* **Representation (Đại diện)**: Trạng thái đóng gói dữ liệu của tài nguyên trả về cho client kèm metadata (`Content-Type: application/json`).

### 2.2. Quy tắc đặt tên URI
- **Dùng danh từ số nhiều (Nouns), không dùng động từ (Verbs)**:
  - ❌ `POST /api/v1/getOrders`
  - ❌ `POST /api/v1/createCustomer`
  - ✅ `GET /api/v1/orders`
  - ✅ `POST /api/v1/customers`
- **Mối quan hệ phân cấp (Hierarchy)**:
  - ✅ `GET /api/v1/customers/88/orders` (Danh sách đơn hàng của khách hàng 88)
  - ✅ `GET /api/v1/customers/88/orders/1024` (Chi tiết đơn hàng 1024 của khách hàng 88)
- **Lọc và phân trang dùng Query Parameters**:
  - ✅ `GET /api/v1/orders?status=paid&page=1&limit=20`

### 2.3. Ngữ nghĩa HTTP Methods & Tính Lũy Đẳng (Idempotency)

| HTTP Method | Mục đích nghiệp vụ | Safe? | Idempotent? | Thành công HTTP Status |
| :--- | :--- | :---: | :---: | :--- |
| **`GET`** | Trả về thông tin tài nguyên | **Có** | **Có** | `200 OK` |
| **`POST`** | Tạo mới tài nguyên hoặc xử lý nghiệp vụ | Không | Không | `201 Created` / `200 OK` |
| **`PUT`** | Thay thế **toàn bộ** tài nguyên hiện có | Không | **Có** | `200 OK` / `204 No Content` |
| **`PATCH`** | Cập nhật **một phần** tài nguyên | Không | Phụ thuộc | `200 OK` |
| **`DELETE`** | Xóa tài nguyên | Không | **Có** | `204 No Content` / `200 OK` |

> **Lưu ý của Senior Dev**: *Safe* nghĩa là không thay đổi trạng thái server. *Idempotent* (lũy đẳng) nghĩa là gọi 1 lần hay $N$ lần với cùng tham số thì trạng thái cuối cùng trên DB/Server vẫn giống hệt nhau.

### 2.4. Bảng mã trạng thái HTTP (HTTP Status Codes) chuẩn Back-end
- **2xx (Success)**:
  - `200 OK`: Request thành công, có body trả về.
  - `201 Created`: Tạo mới resource thành công (nên kèm header `Location: /api/v1/orders/1024`).
  - `204 No Content`: Thao tác thành công nhưng không cần trả về body (thường dùng cho `DELETE` hoặc `PUT`).
- **4xx (Client Error)**:
  - `400 Bad Request`: Cú pháp request sai (JSON malformed).
  - `401 Unauthorized`: Chưa xác thực (thiếu JWT / Token hết hạn).
  - `403 Forbidden`: Đã xác thực nhưng không có quyền truy cập resource.
  - `404 Not Found`: Không tìm thấy URI resource.
  - `409 Conflict`: Xung đột dữ liệu (ví dụ: trùng Email / Unique constraint).
  - `422 Unprocessable Entity`: Dữ liệu JSON hợp lệ về cú pháp nhưng vi phạm Validation nghiệp vụ.
- **5xx (Server Error)**:
  - `500 Internal Server Error`: Lỗi unhandled exception ở Back-end (cần log lại).
  - `503 Service Unavailable`: Server quá tải hoặc đang bảo trì.

---

## 3. TỐI ƯU KIẾN TRÚC: STATELESSNESS, VISIBILITY & CACHING

### 3.1. Ràng buộc Statelessness (Phi trạng thái)
- **Quy tắc**: Mỗi HTTP Request từ Client phải mang đầy đủ ngữ cảnh (Authentication Header, Authorization Context) để Server xử lý độc lập. Server **không lưu session state** trong bộ nhớ RAM local.
- **Lợi ích**: Giúp nâng cấp và mở rộng ngang (Horizontal Scaling) vô cùng dễ dàng. Bất kỳ node Back-end nào đằng sau Load Balancer đều có thể xử lý request bất kỳ mà không cần sticky session.

### 3.2. HTTP Caching & Visibility
Sử dụng các Header chuẩn để CDN, Reverse Proxy (Nginx) và Browser tự động lưu đệm:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=3600, s-maxage=86400
ETag: "w/33a64df551425fcc55e"
```

- **`Cache-Control`**:
  - `max-age=3600`: Browser cache trong 1 giờ.
  - `s-maxage=86400`: Shared cache (CDN/Proxy) cache trong 24 giờ.
  - `private`: Chỉ Browser của người dùng được cache (chứa dữ liệu cá nhân).
  - `no-cache`: Phải validate lại với Server (`ETag`) trước khi dùng bản cache.
- **Validation-based Caching (`ETag` / `If-None-Match`)**:
  1. Server tính hash của dữ liệu và trả về `ETag: "v1-hash"`.
  2. Client lần sau gửi request đính kèm `If-None-Match: "v1-hash"`.
  3. Nếu dữ liệu chưa đổi, Back-end phản hồi ngay `304 Not Modified` (không cần gửi lại body), giúp tiết kiệm 95% băng thông mạng.

---

## 4. HATEOAS & THỰC TẾ CÔNG NGHIỆP (RICHARDSON MATURITY MODEL)

### 4.1. Richardson Maturity Model
* **Level 0**: Một endpoint duy nhất, một HTTP method (SOAP, XML-RPC).
* **Level 1**: Phân chia URI theo Resource (`/users`, `/orders`).
* **Level 2**: Sử dụng đúng HTTP Verbs (`GET`, `POST`, `PUT`, `DELETE`) & Status Codes.
* **Level 3 (HATEOAS)**: Phản hồi nhúng thêm tập hợp liên kết siêu văn bản (`_links`) điều hướng trạng thái ứng dụng động.

### 4.2. Ứng dụng HATEOAS trong thực tế khi nào?
Không cần dùng HATEOAS cho mọi CRUD API đơn giản. Tuy nhiên, đối với các **State Machine nghiệp vụ phức tạp** (như quy trình xử lý đơn hàng, thanh toán, duyệt hồ sơ tín dụng), HATEOAS phát huy sức mạnh vượt trội.

#### Ví dụ Payload HATEOAS cho quy trình Đơn hàng (Order Workflow):

**Trạng thái 1: Đơn hàng mới tạo (Pending Payment)**
```json
{
  "orderId": 1024,
  "status": "PENDING_PAYMENT",
  "totalAmount": 250.00,
  "currency": "USD",
  "_links": {
    "self": { "href": "/api/v1/orders/1024", "method": "GET" },
    "payment": { "href": "/api/v1/orders/1024/payments", "method": "POST" },
    "cancel": { "href": "/api/v1/orders/1024/cancel", "method": "PUT" }
  }
}
```

**Trạng thái 2: Đơn hàng đã thanh toán thành công (Paid)**
```json
{
  "orderId": 1024,
  "status": "PAID",
  "totalAmount": 250.00,
  "currency": "USD",
  "_links": {
    "self": { "href": "/api/v1/orders/1024", "method": "GET" },
    "shipment": { "href": "/api/v1/orders/1024/shipment", "method": "GET" },
    "refund": { "href": "/api/v1/orders/1024/refunds", "method": "POST" }
  }
}
```
> **Phân tích của Senior Dev**: Ở trạng thái `PAID`, Back-end tự động loại bỏ link `payment` và `cancel`. Client chỉ cần render giao diện dựa trên danh sách `_links` được trả về mà không cần viết lệnh `if (status == 'PAID')` ở giao diện.

---

## 5. SO SÁNH QUYẾT ĐỊNH CÔNG NGHỆ: REST vs GRAPHQL vs gRPC

| Tiêu chí | RESTful API | GraphQL | gRPC |
| :--- | :--- | :--- | :--- |
| **Định dạng dữ liệu** | JSON / XML | JSON | Binary Protocol Buffers (Protobuf) |
| **Giao thức truyền tải** | HTTP/1.1 hoặc HTTP/2 | HTTP/1.1 hoặc HTTP/2 | HTTP/2 Multiplexing |
| **Cơ chế Caching** | Rất tốt (Dựa vào HTTP/CDN Caching) | Phức tạp (phải cache ở tầng App) | Không dùng HTTP Caching |
| **Độ linh hoạt Query** | Cố định do Server định nghĩa | Rất linh hoạt (Tránh Over/Under-fetching) | Cố định theo Schema `.proto` |
| **Use Case tối ưu** | Public API, Web/Mobile Apps, E-commerce | Dashboard phức tạp, Mobile App tối ưu data | Microservices giao tiếp nội bộ (East-West Traffic) |

---

## 6. CODE DEMO: THIẾT KẾ RESTFUL BACK-END CHUẨN MỰC (EXPRESS.JS / NODE.JS)

```javascript
const express = require('express');
const app = express();
app.use(express.json());

// Giả lập cơ sở dữ liệu
let orders = [
  { id: 1024, customerId: 88, status: 'PENDING_PAYMENT', amount: 250.00 }
];

// 1. GET /api/v1/orders/:id - Lấy chi tiết đơn hàng (Safe & Idempotent, có HATEOAS & ETag)
app.get('/api/v1/orders/:id', (req, res) => {
  const order = orders.find(o => o.id === parseInt(req.params.id));
  if (!order) {
    return res.status(404).json({ error: 'Order not found', code: 'ORDER_NOT_FOUND' });
  }

  // Tạo ETag giả lập để Cache
  const etag = `"${order.id}-${order.status}"`;
  if (req.headers['if-none-match'] === etag) {
    return res.status(304).end(); // Not Modified
  }

  // Dựng HATEOAS links theo trạng thái
  const links = { self: { href: `/api/v1/orders/${order.id}`, method: 'GET' } };
  if (order.status === 'PENDING_PAYMENT') {
    links.payment = { href: `/api/v1/orders/${order.id}/payments`, method: 'POST' };
    links.cancel = { href: `/api/v1/orders/${order.id}/cancel`, method: 'PUT' };
  } else if (order.status === 'PAID') {
    links.shipment = { href: `/api/v1/orders/${order.id}/shipment`, method: 'GET' };
  }

  res.setHeader('Cache-Control', 'private, no-cache');
  res.setHeader('ETag', etag);
  return res.status(200).json({ data: order, _links: links });
});

// 2. POST /api/v1/orders - Tạo đơn hàng mới (Non-safe, Non-idempotent)
app.post('/api/v1/orders', (req, res) => {
  const { customerId, amount } = req.body;
  if (!customerId || !amount) {
    return res.status(422).json({ error: 'Validation failed', code: 'INVALID_INPUT' });
  }

  const newOrder = {
    id: orders.length + 1025,
    customerId,
    status: 'PENDING_PAYMENT',
    amount
  };
  orders.push(newOrder);

  res.setHeader('Location', `/api/v1/orders/${newOrder.id}`);
  return res.status(201).json({ data: newOrder });
});

// 3. DELETE /api/v1/orders/:id - Xóa đơn hàng (Idempotent)
app.delete('/api/v1/orders/:id', (req, res) => {
  const index = orders.findIndex(o => o.id === parseInt(req.params.id));
  if (index !== -1) {
    orders.splice(index, 1);
  }
  return res.status(204).send(); // No content
});

app.listen(3000, () => console.log('Server RESTful API đang chạy tại port 3000'));
```

---

## 7. TÓM TẮT THỰC HÀNH CHO SENIOR DEVELOPER

1. **Ràng buộc tạo nên thuộc tính**: Luôn đặt câu hỏi *"Thiết kế này hy sinh thuộc tính gì (Performance, Scalability hay Security) để lấy thuộc tính gì?"*.
2. **Không lạm dụng POST**: Dùng đúng `GET` cho đọc, `POST` cho tạo/xử lý, `PUT`/`PATCH` cho cập nhật, `DELETE` cho xóa. Tận dụng `304 Not Modified` & `ETag` để tiết kiệm băng thông.
3. **Stateless là chìa khóa để Scale**: Không lưu trạng thái người dùng trong bộ nhớ app server; dùng JWT hoặc token-based auth trong header.
4. **HATEOAS linh hoạt**: Áp dụng HATEOAS cho các luồng quy trình phức tạp (State Machine) để decoupling giao diện với Back-end.
