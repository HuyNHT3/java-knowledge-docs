# GIÁO ÁN CHI TIẾT GIAI ĐOẠN 1: NỀN TẢNG WEB, VITE, JSX & COMPONENT

---

## BUỔI 1: ÔN TẬP JAVASCRIPT ES6+ CỐT LÕI CHO REACT (1 tuần)

### 1. Lý thuyết & Giải thích

React không tạo ra một ngôn ngữ mới mà tận dụng tối đa cú pháp **JavaScript hiện đại (ES6+)** để xử lý dữ liệu và tạo giao diện. Việc nắm vững các cú pháp sau giúp viết code React ngắn gọn, rõ ràng và tránh lỗi thay đổi dữ liệu trực tiếp (mutation).

#### 1.1. `let`, `const` và Arrow Function

* **`const` & `let`:** `const` dùng cho biến không gán lại tham chiếu (mặc định nên dùng `const` trong React cho biến, hàm, component); `let` dùng khi cần gán lại giá trị. Tránh dùng `var` vì phạm vi hàm (function scope) dễ gây lỗi khó kiểm soát.
* **Arrow Function (`=>`):** Cú pháp viết hàm ngắn gọn, thường dùng làm callback trong `map`, `filter` hoặc định nghĩa Component và hàm xử lý sự kiện.

#### 1.2. Destructuring & Spread / Rest Operator (`...`)

* **Destructuring (Phân rã):** Trích xuất nhanh thuộc tính từ Object hoặc phần tử từ Array thành biến riêng lẻ. Trong React, cú pháp này dùng liên tục khi nhận `props` hoặc đọc dữ liệu từ `useState`.
* **Spread Operator (`...`):** Sao chép nông (shallow copy) hoặc gộp Object/Array mà **không làm biến đổi dữ liệu gốc** (nguyên tắc bất biến - Immutability).

#### 1.3. Các phương thức xử lý mảng: `.map()`, `.filter()`, `.find()`

* **`.map()`:** Biến đổi từng phần tử trong mảng thành một phần tử mới (trả về mảng mới cùng độ dài). Trong React, `.map()` dùng để biến mảng dữ liệu thành danh sách thẻ giao diện (JSX).
* **`.filter()`:** Lọc ra các phần tử thỏa mãn điều kiện (trả về mảng mới). Thường dùng cho chức năng tìm kiếm, lọc danh mục hoặc xóa phần tử khỏi danh sách.
* **`.find()`:** Trả về phần tử đầu tiên thỏa mãn điều kiện (dùng khi tìm chi tiết 1 sản phẩm theo `id`).

#### 1.4. Template Literals & ES Modules (`import` / `export`)

* **Template Literals (`` ` ` ``):** Nối chuỗi và chèn biểu thức linh hoạt với `${...}` (rất hữu ích khi ghép chuỗi `className` động hoặc URL API).
* **ES Modules:** Chia code thành nhiều file độc lập. Có 2 kiểu xuất:
  * **Named Export (`export const ...`):** Một file có thể export nhiều thứ; khi import phải dùng đúng tên trong dấu ngoặc nhọn `{ ... }`.
  * **Default Export (`export default ...`):** Mỗi file chỉ có tối đa 1 default export (thường dùng cho Component chính của file); khi import có thể đặt tên tùy ý.

---

### 2. Ví dụ minh họa

```javascript
// 1. Destructuring & Spread Operator
const user = { id: 1, name: "Minh", role: "Student", city: "Cần Thơ" };
const { name, role } = user; // Trích xuất nhanh
const updatedUser = { ...user, role: "Developer" }; // Tạo object mới, không sửa object gốc

// 2. Xử lý mảng với filter & map
const courses = [
  { id: 1, title: "HTML & CSS", price: 0, active: true },
  { id: 2, title: "JavaScript ES6", price: 500, active: true },
  { id: 3, title: "React Vite", price: 800, active: false },
];

// Lọc khóa học đang mở và tạo mảng chuỗi hiển thị
const activeCourseLabels = courses
  .filter((course) => course.active)
  .map((course) => `${course.title} - ${course.price === 0 ? "Miễn phí" : course.price + "k"}`);

console.log(activeCourseLabels);
// Kết quả: ["HTML & CSS - Miễn phí", "JavaScript ES6 - 500k"]

// 3. ES Modules (file: utils/math.js)
export const VAT_RATE = 0.1;
export const formatCurrency = (amount) => `${amount.toLocaleString("vi-VN")} đ`;
export default function calculateTotal(price) {
  return price * (1 + VAT_RATE);
}

// Import ở file khác (main.js)
import calculateTotal, { VAT_RATE, formatCurrency } from "./utils/math.js";
```

---

## BUỔI 2: KHỞI TẠO DỰ ÁN VỚI VITE & KIẾN TRÚC SPA

### 1. Lý thuyết & Giải thích

#### 1.1. Kiến trúc SPA (Single Page Application) và sự khác biệt với MPA

* **MPA (Multi-Page Application — Ứng dụng đa trang truyền thống):**
  * Mỗi khi người dùng bấm vào một liên kết hoặc chuyển sang trang khác, trình duyệt sẽ gửi một HTTP Request lên máy chủ (Server).
  * Server xử lý và trả về một trang HTML mới hoàn chỉnh (kèm theo CSS/JS tương ứng).
  * Trình duyệt phải hủy DOM cũ, tải lại toàn bộ tài nguyên và dựng lại trang từ đầu, dẫn đến hiện tượng nháy/chớp trắng màn hình và tốn băng thông cho các phần lặp lại (như Header, Sidebar, Footer).
* **SPA (Single Page Application — Ứng dụng trang đơn):**
  * Ngay từ lần truy cập đầu tiên, trình duyệt chỉ tải **duy nhất một file `index.html`** cùng gói mã JavaScript cốt lõi.
  * Khi người dùng thao tác hoặc điều hướng sang "trang" khác (ví dụ từ `/home` sang `/courses`), JavaScript phía client sẽ chặn hành vi tải lại trang mặc định, cập nhật URL qua History API và dùng React để thay đổi các node trên DOM một cách mượt mà.
  * Phần khung dùng chung (Navbar, Sidebar, Footer) được giữ nguyên, chỉ phần nội dung thay đổi được cập nhật.

#### 1.2. Tại sao chọn Vite cho dự án React hiện đại?

* **Vite** (tiếng Pháp nghĩa là "nhanh") là công cụ phát triển và đóng gói (build tool) thế hệ mới cho ứng dụng web hiện đại.
* **Khởi động Dev Server siêu tốc:**
  * Các trình đóng gói truyền thống (như Webpack ở chế độ cũ) thường phải gom và đóng gói toàn bộ mã nguồn của ứng dụng trước khi server sẵn sàng phục vụ, khiến thời gian khởi động tăng theo quy mô dự án.
  * Vite chia mã nguồn thành hai nhóm: **Dependencies** (các thư viện có sẵn trong `node_modules`, được tiền xử lý nhanh bằng `esbuild`) và **Source Code** (mã nguồn của bạn, được Vite phục vụ trực tiếp dưới dạng **Native ES Modules** theo yêu cầu của trình duyệt — chỉ biên dịch file nào trình duyệt thực sự yêu cầu tới).
* **HMR (Hot Module Replacement — Thay thế module nóng):**
  * Khi bạn chỉnh sửa một file component và lưu lại, Vite chỉ cập nhật đúng module đó trên trình duyệt mà không cần reload toàn trang.
  * Nhờ vậy, các trạng thái giao diện hiện tại (như nội dung đang gõ dở trong ô input hay vị trí cuộn) thường được bảo toàn, giúp vòng lặp *Sửa code -> Xem kết quả* diễn ra gần như tức thì.
* **Đóng gói tối ưu cho Production:**
  * Khi xuất bản ứng dụng (`npm run build`), Vite sử dụng Rollup để gộp, nén (minify), tree-shaking (loại bỏ mã dư thừa) và tối ưu tài nguyên tĩnh thành các file tối ưu cho trình duyệt.

#### 1.3. Giải phẫu cấu trúc thư mục của dự án React + Vite

Khi tạo một dự án mới bằng template `react`, cấu trúc cơ bản thường gồm:

* **`index.html`:** Điểm vào HTML duy nhất của ứng dụng SPA. Khác với dự án HTML tĩnh thông thường, file này thường có thẻ `<script type="module" src="/src/main.jsx"></script>` để nạp mã nguồn React. Bên trong `<body>` có thẻ `<div id="root"></div>` đóng vai trò là vùng chứa (container) nơi React gắn toàn bộ giao diện.
* **`package.json`:** File khai báo metadata của dự án, các danh sách thư viện (`dependencies` cho runtime, `devDependencies` phục vụ phát triển/build) và các câu lệnh tự động hóa trong trường `scripts` (`dev`, `build`, `preview`, `lint`).
* **`package-lock.json`:** Ghi lại chính xác cây phiên bản phụ thuộc đã được cài đặt để đảm bảo môi trường cài đặt lại đồng nhất giữa các máy và các thành viên trong nhóm.
* **`vite.config.js`:** File cấu hình của Vite, nơi khai báo các plugin (ví dụ `@vitejs/plugin-react`), cấu hình alias đường dẫn, biến môi trường hoặc cổng chạy dev server.
* **`public/`:** Chứa các tệp tĩnh được sao chép nguyên trạng vào thư mục đầu ra khi build mà không qua xử lý module của Vite (ví dụ `favicon.ico`, ảnh tĩnh truy cập bằng đường dẫn tuyệt đối `/logo.png`).
* **`src/`:** Thư mục làm việc chính chứa mã nguồn ứng dụng:
  * **`src/main.jsx`:** Điểm khởi chạy JavaScript đầu tiên của ứng dụng. Nó tìm phần tử `#root` trong `index.html`, tạo root bằng `createRoot(...)` của `react-dom/client` và render component gốc `<App />`.
  * **`src/App.jsx`:** Component gốc (Root Component) đầu tiên của cây giao diện ứng dụng, nơi tổ chức bố cục chính hoặc ghép nối các component con.
  * **`src/index.css` & `src/App.css`:** Các file định dạng CSS (toàn cục hoặc dành riêng cho `App`).

---

### 2. Ví dụ & Code minh họa

#### 2.1. Khởi tạo dự án và chạy môi trường phát triển (Terminal)

```bash
# 1. Tạo dự án React mới với Vite
npm create vite@latest vite-spa-demo -- --template react

# 2. Di chuyển vào thư mục dự án
cd vite-spa-demo

# 3. Cài đặt các gói phụ thuộc
npm install

# 4. Khởi chạy máy chủ phát triển (Dev Server)
npm run dev
```

#### 2.2. Kết nối `index.html` và `src/main.jsx`

**File: `index.html`**

```html
<!doctype html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>React Vite SPA Demo</title>
  </head>
  <body>
    <!-- Vùng DOM gốc nơi toàn bộ ứng dụng React sẽ được gắn vào -->
    <div id="root"></div>

    <!-- Nạp entry point module JS của Vite -->
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

**File: `src/main.jsx`**

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";
import "./index.css";

const rootElement = document.getElementById("root");

createRoot(rootElement).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

#### 2.3. Component gốc hiển thị thông tin cấu hình (`src/App.jsx`)

```jsx
const APP_META = {
  name: "React Vite Starter",
  version: "1.0.0",
  mode: import.meta.env.MODE,
};

function App() {
  return (
    <main className="container">
      <h1>{APP_META.name}</h1>
      <p>Phiên bản: {APP_META.version}</p>
      <p>Môi trường hiện tại: {APP_META.mode}</p>
    </main>
  );
}

export default App;
```

#### 2.4. Cấu hình alias đường dẫn `@` trong `vite.config.js`

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import path from "path";

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
});
```

---

### 3. Bài tập thực hành Buổi 2

#### Bài tập 1: Khởi tạo & Dọn dẹp dự án Vite chuẩn sạch

1. Tạo một dự án React Vite mới có tên là `buoi2-vite-setup`.
2. Khởi chạy ứng dụng và kiểm tra địa chỉ dev server (thường là `http://localhost:5173`) trên trình duyệt.
3. Dọn dẹp các file/mã mẫu mặc định không dùng đến trong `src/` (như bộ đếm mẫu hoặc ảnh minh họa mặc định), giữ lại cấu trúc gọn gàng cho `main.jsx`, `App.jsx` và file CSS.
4. Mở tab **Network** trong DevTools của trình duyệt và quan sát cách file HTML, CSS, JS được tải khi mở trang lần đầu.

#### Bài tập 2: Tách file thông tin ứng dụng & Kiểm thử HMR

1. Tạo file `src/config/siteConfig.js` và xuất ra các thông tin cơ bản của ứng dụng (ví dụ: tên ứng dụng, mô tả ngắn, tác giả, phiên bản).
2. Import `siteConfig.js` vào `src/App.jsx` để hiển thị thông tin lên giao diện.
3. Mở song song trình soạn thảo code và trình duyệt:
   * Sửa nội dung phần mô tả hoặc tiêu đề trong `src/App.jsx` rồi nhấn lưu.
   * Quan sát hiện tượng cập nhật giao diện mà không tải lại toàn bộ trang (HMR).
   * Thử thay đổi tiêu đề trang `<title>` trong `index.html` và quan sát sự khác biệt khi lưu file.

#### Bài tập 3: Khám phá `package.json`, `public/` và `npm run build`

1. Đọc file `package.json` và liệt kê chức năng của từng script có sẵn (`dev`, `build`, `lint`, `preview`).
2. Đặt một tệp ảnh mẫu vào thư mục `public/` (ví dụ `public/banner-demo.png`) và thử hiển thị nó trong `src/App.jsx` bằng đường dẫn `/banner-demo.png`. Giải thích ngắn gọn tại sao dùng đường dẫn bắt đầu bằng `/`.
3. Chạy lệnh tạo bản build (`npm run build`), kiểm tra thư mục đầu ra được sinh ra (`dist/`) và chạy `npm run preview` để xem trước bản đã build.


## BUỔI 3: JSX VÀ CÁCH REACT RENDER GIAO DIỆN

### 1. Lý thuyết & Giải thích

#### 1.1. JSX (JavaScript XML) là gì?
- **JSX** là cú pháp mở rộng cho phép viết cấu trúc giống HTML ngay bên trong file JavaScript.
- Trình duyệt không đọc được trực tiếp JSX. Trong môi trường Vite, trình biên dịch (như SWC hoặc Babel) chuyển đổi mã JSX thành các lời gọi hàm tạo phần tử (như `_jsx(...)` hoặc `React.createElement(...)`).
- Các lời gọi này tạo ra cấu trúc cây phần tử nhẹ trong bộ nhớ (thường gọi là **Virtual DOM / React Elements**). React dùng cây này để so sánh thay đổi và cập nhật phần tương ứng trên **DOM thật** của trình duyệt.

#### 1.2. Các quy tắc bắt buộc khi viết JSX
1. **Trả về một phần tử gốc duy nhất:**
   - Một function component hoặc biểu thức JSX chỉ trả về **một node gốc** ở cấp cao nhất.
   - Nếu có nhiều thẻ ngang hàng, cần bọc trong một thẻ cha (ví dụ `<div>`) hoặc dùng **Fragment** (`<Fragment>` hoặc cú pháp rút gọn `<> ... </>`). Fragment giúp nhóm phần tử mà không sinh thêm thẻ HTML dư thừa trên DOM.
2. **Đóng thẻ đầy đủ:**
   - Mọi thẻ đều phải có thẻ đóng tương ứng hoặc tự đóng với dấu `/` ở cuối (`<img />`, `<input />`, `<br />`, `<hr />`).
3. **Tên thuộc tính theo chuẩn `camelCase`:**
   - Vì JSX biên dịch thành JavaScript nên một số tên thuộc tính trùng từ khóa JS hoặc chứa dấu gạch ngang phải đổi tên:
     - `class` -> `className`
     - `for` -> `htmlFor`
     - `tabindex` -> `tabIndex`
     - `onclick` -> `onClick`
     - `readonly` -> `readOnly`
4. **Nhúng biểu thức JavaScript bằng cặp ngoặc nhọn `{}`:**
   - Bên trong `{}` có thể đặt **biểu thức trả về giá trị**: tên biến, phép tính số học, phép nối chuỗi, gọi hàm, toán tử điều kiện (`? :`), truy cập thuộc tính object/array.
   - **Không** đặt câu lệnh điều khiển khối như `if (...) { ... }`, `for (...) { ... }`, `switch (...) { ... }` trực tiếp bên trong `{}` của JSX.
   - Giá trị boolean (`true`, `false`), `null`, hoặc `undefined` khi render trực tiếp trong JSX sẽ không hiển thị gì trên màn hình (trừ trường hợp dùng toán tử `&&` với số `0` ở vế trái sẽ in ra `0`).
5. **Inline `style` truyền dưới dạng Object:**
   - Thuộc tính `style` nhận một JavaScript object (`style={{ color: "red", marginTop: "12px" }}`), trong đó cặp ngoặc nhọn ngoài là biểu thức JSX và cặp ngoặc nhọn trong là object JS.
   - Tên thuộc tính CSS viết theo `camelCase` (ví dụ `backgroundColor`, `fontSize`, `borderRadius`). Giá trị số không có đơn vị thường được React tự hiểu là `px` cho các thuộc tính kích thước/khoảng cách phổ biến.

---

### 2. Code minh họa

#### 2.1. Sử dụng Fragment, biểu thức `{}` và thẻ tự đóng trong Component
```jsx
function StudentBadge() {
  const fullName = "Trần Minh Khoa";
  const cohort = "K49";
  const completedCredits = 18;
  const totalCredits = 24;
  const avatarUrl = "[https://via.placeholder.com/120](https://via.placeholder.com/120)";
  const isActive = true;

  const statusStyle = {
    backgroundColor: isActive ? "#dcfce7" : "#fee2e2",
    color: isActive ? "#166534" : "#991b1b",
    padding: "4px 10px",
    borderRadius: "999px",
    fontWeight: 600,
    fontSize: "13px",
  };

  return (
    <>
      <section className="profile-card">
        <img
          src={avatarUrl}
          alt={`Ảnh đại diện của ${fullName}`}
          className="profile-avatar"
        />
        <h2>{fullName.toUpperCase()}</h2>
        <p>Khóa: {cohort}</p>
        <p>
          Tiến độ tín chỉ: {completedCredits}/{totalCredits} (
          {Math.round((completedCredits / totalCredits) * 100)}%)
        </p>

        <label htmlFor="note-input" className="note-label">
          Ghi chú học tập:
        </label>
        <input
          id="note-input"
          type="text"
          placeholder="Nhập ghi chú..."
          className="note-input"
        />

        <div className="status-row">
          <span style={statusStyle}>
            {isActive ? "Đang theo học" : "Tạm nghỉ"}
          </span>
        </div>
      </section>
    </>
  );
}

export default StudentBadge;
```

### Tách hàm định dạng dữ liệu để giữ JSX gọn gàng

```jsx
function formatPriceVND(amount) {
  return `${amount.toLocaleString("vi-VN")} ₫`;
}

function ProductPreview() {
  const productName = "Bàn phím cơ 75%";
  const basePrice = 1450000;
  const discountPercent = 15;
  const finalPrice = basePrice * (1 - discountPercent / 100);

  return (
    <article className="product-box">
      <h3>{productName}</h3>
      <p className="price-original">Giá gốc: {formatPriceVND(basePrice)}</p>
      <p
        className="price-sale"
        style={{ color: "#d97706", fontWeight: "bold", fontSize: "18px" }}
      >
        Giá ưu đãi (-{discountPercent}%): {formatPriceVND(finalPrice)}
      </p>
    </article>
  );
}

export default ProductPreview;
```

## BÀI TẬP THỰC HÀNH BUỔI 3: VIẾT JSX CHUẨN QUY TẮC

### Bài tập 1: Sửa lỗi cú pháp JSX phổ biến
Cho đoạn code sau đang gặp lỗi khi biên dịch/render trong React:

```jsx
function BrokenCard() {
  const title = "Khóa học nền tảng";
  const views = 350;

  return (
    <div class="card">
      <img src="[https://via.placeholder.com/150](https://via.placeholder.com/150)">
      <label for="email-field">Email</label>
      <input id="email-field" type="email">
      <h2>{title}</h2>
      <p>Lượt xem nhân đôi: {if (views > 100) { return views * 2; }}</p>
      <p style="color: blue; font-size: 16px;">Trạng thái: Đang mở</p>
    </div>
    <p>Ghi chú thêm nằm ngoài thẻ gốc</p>
  )
}
```

## BÀI TẬP BỔ SUNG BUỔI 3: VIẾT JSX CHUẨN QUY TẮC

### Bài tập 4: Thẻ thông tin thời tiết / lịch trình trong ngày (Biểu thức & Inline Style động)
Tạo component `DailySummary.jsx` và hiển thị trong `App.jsx` với các yêu cầu sau:

1. Khai báo các biến thông tin cho một ngày: `city` (tên thành phố), `temperature` (nhiệt độ °C), `humidity` (độ ẩm %), `isRaining` (boolean), `tasksCount` (số công việc cần làm), `completedCount` (số việc đã xong).
2. Sử dụng **Fragment (`<>...</>`)** làm phần tử bọc ngoài cùng cho ít nhất 2 khối giao diện ngang hàng (`<header>` và `<section>`).
3. Tính toán và hiển thị trực tiếp bên trong `{}`:
   - Nhiệt độ quy đổi sang độ F bằng công thức `temperature * 1.8 + 32`.
   - Tỷ lệ hoàn thành công việc theo phần trăm (`Math.round((completedCount / tasksCount) * 100)`).
4. Tạo kiểu bằng **inline `style={{ ... }}`** thay đổi linh hoạt dựa trên giá trị biến:
   - Nếu `temperature >= 32`: màu chữ nhiệt độ là `#dc2626` (đỏ); ngược lại là `#0284c7` (xanh dương).
   - Hiển thị trạng thái thời tiết bằng toán tử 3 ngôi (`isRaining ? "Có mưa - Nhớ mang áo mưa" : "Trời quang mây"`).

---

### Bài tập 5: Biểu mẫu đặt lịch tư vấn tĩnh (Thuộc tính `camelCase` & Thẻ tự đóng)
Xây dựng component `BookingForm.jsx` mô phỏng form đăng ký tư vấn khóa học (chưa dùng state/sự kiện), tuân thủ nghiêm ngặt quy tắc JSX:

1. Dùng `<form className="booking-form">` làm thẻ gốc.
2. Bao gồm đầy đủ các trường nhập liệu sau, mỗi trường đều có cặp `<label htmlFor="...">` và `<input id="...">` khớp nhau:
   - **Họ và tên:** `<input type="text" placeholder="Nhập họ tên" readOnly={false} />`
   - **Số điện thoại:** `<input type="tel" maxLength={10} />`
   - **Ngày dự kiến học:** `<input type="date" />`
   - **Ghi chú thêm:** `<textarea rows={3} placeholder="Nhu cầu học tập..." />`
3. Chèn một đường kẻ ngang `<hr />` tự đóng trước khu vực nút bấm.
4. Thêm nút `<button type="submit" tabIndex={1}>Gửi đăng ký</button>` và nút `<button type="reset" tabIndex={2}>Làm mới</button>`.
5. Kiểm tra trên trình duyệt:
   - Không có bất kỳ cảnh báo nào về thuộc tính HTML (`for`, `class`, `maxlength`, `tabindex`, `readonly`) trong tab **Console**.
   - Nhấp vào từng chữ của `<label>` để xác nhận con trỏ tự động nhảy vào đúng ô nhập liệu tương ứng.


### Bài tập 6: Thẻ hóa đơn thanh toán nhanh (Kết hợp hàm phụ trợ trong JSX)
Tạo component `QuickReceipt.jsx` để hiển thị tóm tắt một đơn hàng gồm 3 món cố định (lưu trong các biến/object riêng lẻ, chưa dùng `.map()`):

1. Khai báo 3 object đại diện cho 3 món hàng (`item1`, `item2`, `item3`), mỗi object gồm `name`, `price`, `quantity`.
2. Khai báo hằng số `VAT_RATE = 0.08` (thuế 8%) và `discountAmount = 20000`.
3. Viết hàm phụ trợ `formatVND(number)` bên ngoài component để định dạng số tiền sang chuỗi có dấu phân cách hàng nghìn kèm `" đ"`.
4. Trong JSX của `QuickReceipt`:
   - Tính thành tiền từng món (`item.price * item.quantity`).
   - Tính tổng tạm tính (`subTotal`), tiền thuế VAT (`subTotal * VAT_RATE`), và tổng thanh toán cuối cùng (`subTotal + vat - discountAmount`).
   - Sử dụng `className` cho khung hóa đơn và `style={{ ... }}` cho dòng **Tổng thanh toán** (in đậm, cỡ chữ lớn, màu nổi bật).
   - Nếu `discountAmount > 0`, hiển thị dòng giảm giá với màu chữ xanh lá (`#16a34a`).

## BUỔI 4: FUNCTION COMPONENT VÀ TRUYỀN DỮ LIỆU QUA PROPS

### 1. Lý thuyết & Giải thích

#### 1.1. Function Component là gì?
- Trong React hiện đại, **Component** là các khối xây dựng giao diện độc lập, có thể tái sử dụng nhiều lần (ví dụ: `Navbar`, `CourseCard`, `Button`, `Footer`).
- Về bản chất kỹ thuật, **Function Component** là một hàm JavaScript thông thường nhận đầu vào là một đối tượng `props` và trả về cấu trúc giao diện **JSX**.
- **Quy tắc đặt tên bắt buộc:** Tên Component phải viết hoa chữ cái đầu theo chuẩn **PascalCase** (ví dụ `MemberCard`, `UserAvatar`). Nếu viết thường (`memberCard`), React sẽ hiểu nhầm đó là một thẻ HTML tiêu chuẩn và không gọi hàm component.

#### 1.2. Tư duy chia nhỏ giao diện (Component Composition)
- Thay vì nhồi nhét toàn bộ trang web vào một file `App.jsx` dài hàng trăm dòng, lập trình viên tách giao diện thành các component nhỏ, mỗi component đảm nhận **một trách nhiệm rõ ràng** (Single Responsibility).
- **Lợi ích:** Dễ đọc, dễ tái sử dụng ở nhiều màn hình khác nhau, dễ khoanh vùng sửa lỗi và thuận tiện làm việc nhóm.

#### 1.3. Props (Properties) và Luồng dữ liệu một chiều
- **Props** là cơ chế truyền dữ liệu từ **Component Cha** xuống **Component Con** thông qua các thuộc tính trên thẻ JSX (tương tự như truyền tham số vào hàm).
- **Tính chất bất biến (Read-only / Immutability):** Component Con chỉ được phép **đọc** giá trị của `props` để hiển thị, **tuyệt đối không được tự ý gán lại hay sửa đổi** giá trị `props` nhận được.
- **Luồng dữ liệu một chiều (One-way Data Flow):** Dữ liệu chỉ chảy theo một hướng từ trên xuống dưới (Cha $\rightarrow$ Con). Điều này giúp ứng dụng dễ kiểm soát và dự đoán luồng thay đổi dữ liệu.
- **Destructuring & Default Props:** Nên phân rã (destructure) trực tiếp các thuộc tính ngay tại tham số hàm component và gán giá trị mặc định để tránh lỗi hiển thị khi component cha truyền thiếu dữ liệu.

#### 1.4. Prop đặc biệt `children`
- Mọi nội dung (văn bản, thẻ HTML, hoặc một component khác) được đặt **ở giữa cặp thẻ đóng mở** `<Card> ... </Card>` sẽ tự động được React gom lại và truyền vào component thông qua prop có tên là **`children`**.
- `children` cực kỳ hữu ích khi xây dựng các component khung bao bọc (Wrapper, Modal, Card, Layout) mà nội dung bên trong mỗi nơi sử dụng lại khác nhau.

---

### 2. Code minh họa

#### 2.1. Component nhỏ tái sử dụng (`src/components/SkillTag.jsx`)
```jsx
// Nhận props qua destructuring và đặt giá trị mặc định cho level
function SkillTag({ name, level = "Cơ bản" }) {
  const badgeStyle = {
    display: "inline-block",
    padding: "4px 10px",
    marginRight: "6px",
    marginBottom: "6px",
    borderRadius: "999px",
    fontSize: "12px",
    backgroundColor: level === "Nâng cao" ? "#dbeafe" : "#f1f5f9",
    color: level === "Nâng cao" ? "#1d4ed8" : "#334155",
    fontWeight: 500,
  };

  return (
    <span style={badgeStyle}>
      {name} • {level}
    </span>
  );
}

export default SkillTag;
```
## 2.2. Component khung nhận cả Props thường lẫn children (src/components/MemberCard.jsx)
JavaScript
```jsx
import SkillTag from "./SkillTag";

function MemberCard({ avatar, fullName, position, bio, children }) {
  return (
    <article className="member-card">
      <div className="member-header">
        <img
          src={avatar}
          alt={`Ảnh của ${fullName}`}
          className="member-avatar"
        />
        <div>
          <h3 className="member-name">{fullName}</h3>
          <p className="member-position">{position}</p>
        </div>
      </div>

      <p className="member-bio">{bio}</p>

      {/* Tái sử dụng component SkillTag bên trong MemberCard */}
      <div className="member-skills">
        <SkillTag level="Nâng cao" name="React"/>
        <SkillTag name="JavaScript"/>
      </div>

      {/* Render phần nội dung tùy biến được truyền lồng bên trong thẻ */}
      {children && <div className="member-actions">{children}</div>}
    </article>
  );
}

export default MemberCard;
```
## 2.3. Component Cha truyền dữ liệu xuống nhiều Component Con (src/App.jsx)
```jsx
import MemberCard from "./components/MemberCard";

function App() {
  return (
    <main className="team-container">
      <h1>Đội ngũ phát triển dự án</h1>

      <div className="team-grid">
        <MemberCard avatar="[https://via.placeholder.com/80](https://via.placeholder.com/80)" bio="Chuyên xây dựng kiến trúc giao diện React và tối ưu hiệu năng web." fullName="Nguyễn Minh Quân" position="Frontend Lead">
          <a href="#github">GitHub</a>
          <a href="#linkedin">LinkedIn</a>
        </MemberCard>

        <MemberCard avatar="[https://via.placeholder.com/80](https://via.placeholder.com/80)" bio="Thiết kế hệ thống Design System và trải nghiệm người dùng trên đa thiết bị." fullName="Lê Thu Hà" position="UI/UX Designer">
          <a href="#behance">Behance</a>
          <button type="button">Gửi lời nhắn</button>
        </MemberCard>
      </div>
    </main>
  );
}

export default App;
```
## 3. Bài tập thực hành Buổi 4
## Bài tập 1: Component nút bấm đa năng (CustomButton.jsx)
Tạo component CustomButton.jsx có thể tái sử dụng cho nhiều mục đích khác nhau trong ứng dụng:

Nhận các props:

variant (mặc định là "primary", hỗ trợ thêm "secondary" và "danger").

size (mặc định là "md", hỗ trợ "sm" và "lg").

disabled (mặc định là false).

children (nội dung hiển thị bên trong nút, có thể là chữ hoặc icon + chữ).

Áp dụng inline style hoặc className động để thay đổi màu nền và kích thước nút tương ứng với variant và size.

Trong App.jsx, render ít nhất 4 nút với các tổ hợp variant, size, disabled và nội dung children khác nhau.

## Bài tập 2: Hệ thống thẻ thông tin thành viên nhóm (SkillTag & MemberCard)
Mở rộng ví dụ trên lớp để xây dựng hoàn chỉnh danh sách thành viên nhóm:

Component SkillTag.jsx: Nhận name và level (mặc định "Cơ bản"), hiển thị nhãn kỹ năng gọn gàng.

Component MemberCard.jsx:

Nhận các props: avatar, fullName, position, email, skills (dưới dạng 3 biến riêng lẻ skill1, skill2, skill3 hoặc truyền trực tiếp qua children), và prop children.

Hiển thị đầy đủ ảnh đại diện, họ tên, chức vụ, email và khu vực children ở chân thẻ.

Trong App.jsx: Render ít nhất 3 thẻ <MemberCard /> với thông tin và các nút liên hệ (children) khác nhau cho từng người.

## Bài tập 3: Khung cảnh báo thông minh (AlertBox.jsx) dùng children
Xây dựng component AlertBox.jsx dùng để hiển thị thông báo trên giao diện:

Nhận props type (mặc định "info", hỗ trợ "success", "warning", "error"), title (tiêu đề thông báo) và children (nội dung chi tiết bên trong).

Tự động đổi màu viền, màu nền nhạt và biểu tượng tiền tố theo từng giá trị của type (ví dụ: "success" màu xanh lá, "warning" màu vàng cam, "error" màu đỏ, "info" màu xanh dương).

Trong App.jsx, sử dụng <AlertBox> để bọc các nội dung phức tạp bên trong children (ví dụ: một đoạn văn kèm danh sách <ul><li> các lưu ý hoặc một nút bấm hành động).