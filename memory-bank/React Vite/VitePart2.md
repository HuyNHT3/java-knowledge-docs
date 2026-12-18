# GIAI ĐOẠN 2: QUẢN LÝ TRẠNG THÁI (STATE) & BIỂU MẪU (FORMS)

## BUỔI 7: STATE VÀ XỬ LÝ SỰ KIỆN (`useState` & EVENT HANDLING)

### 1. Lý thuyết & Giải thích

#### 1.1. Vì sao biến thông thường không làm giao diện tự cập nhật?
- Trong Giai đoạn 1, mọi giao diện đều là **tĩnh** (dữ liệu từ biến hoặc `props` không thay đổi sau khi render lần đầu).
- Nếu bạn khai báo một biến thường như `let count = 0;` và tăng `count++` khi bấm nút, giá trị biến trong bộ nhớ JavaScript **có tăng**, nhưng React **không hề biết** để vẽ lại (re-render) giao diện trên trình duyệt.
- Để giao diện phản hồi theo thao tác người dùng, component cần có **State** (trạng thái nội bộ).

#### 1.2. Hook `useState` là gì?
- **`useState`** là một Hook tích hợp sẵn của React giúp component "ghi nhớ" dữ liệu giữa các lần render và **tự động kích hoạt render lại** mỗi khi dữ liệu đó thay đổi.
- **Cú pháp:**
  ```jsx
  import { useState } from "react";

  const [state, setState] = useState(initialValue);
  ```
- state: Giá trị trạng thái hiện tại (dùng để hiển thị trong JSX).
- setState: Hàm dùng để cập nhật state. Tuyệt đối không gán trực tiếp kiểu state = newValue, luôn phải gọi setState(newValue).
- initialValue: Giá trị khởi tạo ban đầu (số, chuỗi, boolean, mảng, object...).
## 1.3. Quy tắc sử dụng Hook (Rules of Hooks)
Chỉ gọi ở cấp cao nhất (Top-level): Đặt useState ngay bên trong thân function component; không đặt trong vòng lặp for, câu lệnh điều kiện if hay hàm lồng nhau.
Chỉ gọi trong React Function Component (hoặc Custom Hook).
## 1.4. Cơ chế cập nhật bất đồng bộ & Functional Update
Khi gọi setCount(count + 1) nhiều lần liên tiếp trong cùng một hàm xử lý sự kiện, React gộp các lần cập nhật (batching) và cả 3 lần có thể đọc cùng một giá trị count cũ.
Giải pháp chuẩn: Khi giá trị mới phụ thuộc vào giá trị trước đó, hãy truyền vào một callback function (Functional Update):
setCount((prevCount) => prevCount + 1);
## 1.5. Xử lý sự kiện (Event Handling) trong JSX
Tên sự kiện viết theo chuẩn camelCase: onClick, onChange, onSubmit, onMouseEnter, onKeyDown...
Truyền vào tham chiếu hàm (function reference), không gọi hàm ngay lập tức khi render:
Đúng: <button onClick={handleIncrement}>Tăng</button>
Đúng (khi cần truyền tham số): <button onClick={() => handleAdd(5)}>+5</button>
Sai: <button onClick={handleIncrement()}>Tăng</button> (gây gọi hàm ngay khi render, dễ tạo vòng lặp vô tận).
## 2. Code minh họa
## 2.1. Bộ đếm tương tác & Functional Update (src/components/CounterDemo.jsx)
```jsx
import { useState } from "react";

function CounterDemo() {
  const [count, setCount] = useState(0);

  const handleIncrement = () => {
    setCount((prev) => prev + 1);
  };

  const handleIncrementByThree = () => {
    // Dùng Functional Update để đảm bảo tăng đủ 3 đơn vị trong 1 lần bấm
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1);
  };

  const handleDecrement = () => {
    setCount((prev) => (prev > 0 ? prev - 1 : 0));
  };

  const handleReset = () => {
    setCount(0);
  };

  return (
    <section className="demo-card">
      <h2>Bộ đếm sản phẩm</h2>
      <p className="counter-value">{count}</p>

      <div className="btn-group">
        <button type="button" onClick={handleDecrement} disabled={count === 0}>
          -1
        </button>
        <button type="button" onClick={handleIncrement}>
          +1
        </button>
        <button type="button" onClick={handleIncrementByThree}>
          +3 (Functional Update)
        </button>
        <button type="button" onClick={handleReset}>
          Đặt lại
        </button>
      </div>
    </section>
  );
}

export default CounterDemo;
```
### 2.2. Bật/Tắt trạng thái Boolean (src/components/TogglePanel.jsx)
```jsx
import { useState } from "react";

function TogglePanel() {
  const [isDark, setIsDark] = useState(false);
  const [showDetails, setShowDetails] = useState(false);

  const panelStyle = {
    padding: "20px",
    borderRadius: "10px",
    backgroundColor: isDark ? "#0f172a" : "#f8fafc",
    color: isDark ? "#f8fafc" : "#0f172a",
    border: "1px solid #cbd5e1",
    marginTop: "16px",
  };

  return (
    <div style={panelStyle}>
      <h3>Bảng điều khiển giao diện</h3>

      <div className="btn-group">
        <button type="button" onClick={() => setIsDark((prev) => !prev)}>
          Chuyển sang {isDark ? "Chế độ Sáng" : "Chế độ Tối"}
        </button>

        <button type="button" onClick={() => setShowDetails((prev) => !prev)}>
          {showDetails ? "Ẩn mô tả" : "Xem mô tả"}
        </button>
      </div>

      {showDetails && (
        <p style={{ marginTop: "12px" }}>
          Trạng thái hiện tại đang được lưu trong React state và tự động re-render
          mỗi khi bạn bấm nút.
        </p>
      )}
    </div>
  );
}

export default TogglePanel;
```
### 3. Bài tập thực hành Buổi 7
## Bài tập 1: Bộ điều chỉnh số lượng trong giỏ hàng (QuantitySelector.jsx)

Tạo component QuantitySelector.jsx mô phỏng ô chọn số lượng sản phẩm trên trang thương mại điện tử:

Nhận các props: productName, unitPrice (giá 1 sản phẩm), và maxStock (số lượng tồn kho tối đa, ví dụ 10).
Dùng useState(1) để quản lý số lượng đang chọn (quantity).
Có 2 nút - và +:
Không cho phép giảm dưới 1 (tự động disabled nút - khi quantity === 1).
Không cho phép tăng vượt quá maxStock (tự động disabled nút + khi quantity === maxStock).
Hiển thị Thành tiền tạm tính (quantity * unitPrice) định dạng tiền Việt (₫) cập nhật tức thì mỗi lần bấm.
Nếu quantity === maxStock, hiển thị dòng lưu ý nhỏ màu cam: "Đã đạt số lượng tối đa trong kho."

## Bài tập 2: Nút Thả tim & Đếm lượt thích (LikeButton.jsx)

Xây dựng component LikeButton.jsx có thể tái sử dụng cho nhiều bài viết:

Nhận prop initialLikes (số lượt thích ban đầu, mặc định là 0).
Khai báo 2 state: isLiked (false) và likeCount (initialLikes).
Khi bấm vào nút:
Đảo trạng thái isLiked (true ↔ false).
Nếu chuyển sang đã thích: tăng likeCount lên 1; ngược lại giảm likeCount đi 1.
Đổi màu nền/viền và biểu tượng (ví dụ 🤍 Thích ↔ ❤️ Đã thích).
Trong App.jsx, render ít nhất 3 bài viết có initialLikes khác nhau để kiểm chứng mỗi component giữ state độc lập hoàn toàn với nhau.

## Bài tập 3: Khung câu hỏi thường gặp Accordion (FaqItem.jsx)

Tạo component FaqItem.jsx nhận props question và answer:

Dùng useState(false) để quản lý trạng thái mở/đóng (isOpen).
Khi click vào thanh tiêu đề câu hỏi, đảo trạng thái isOpen và đổi ký hiệu mũi tên (+ / − hoặc ▼ / ▲).
Chỉ hiển thị phần answer khi isOpen === true.
Trong App.jsx, tạo một mảng gồm 4 cặp câu hỏi/trả lời về React & Vite, dùng .map() để render danh sách các <FaqItem key={item.id} />.