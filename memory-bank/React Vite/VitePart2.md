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

## BUỔI 8: CẬP NHẬT STATE VỚI OBJECT & ARRAY (IMMUTABILITY)

### 1. Lý thuyết & Giải thích

#### 1.1. Vì sao không được mutate (sửa trực tiếp) Object và Array trong State?
- Ở Buổi 7, khi làm việc với kiểu nguyên thủy (`number`, `boolean`, `string`), mỗi lần gọi `setState` ta tạo ra giá trị mới.
- Với **Object** và **Array**, JavaScript lưu theo **tham chiếu (reference)**. Nếu bạn viết `user.name = "An"; setUser(user);` hoặc `items.push(newItem); setItems(items);`, tham chiếu trong bộ nhớ **không đổi**.
- React so sánh tham chiếu cũ và mới (`Object.is`) để quyết định re-render. Khi tham chiếu không đổi, React có thể **bỏ qua re-render** hoặc gây ra lỗi khó lần vết (stale UI, mất đồng bộ giữa các component).

#### 1.2. Tư duy bất biến (Immutability) và Spread Operator (`...`)
- **Nguyên tắc:** Luôn tạo ra một **bản sao mới** (object mới / array mới) với phần dữ liệu đã thay đổi, sau đó mới truyền bản sao đó vào `setState`.
- **Cập nhật Object:**
  ```jsx
  setProfile((prev) => ({
    ...prev,
    city: "Cần Thơ", // Ghi đè thuộc tính cần đổi
  }));
  ```

Cập nhật Nested Object (object lồng nhau): Copy từng cấp từ ngoài vào trong để tránh làm hỏng cấp con đang chia sẻ tham chiếu.

## 1.3. Các thao tác chuẩn với Array trong State (tránh push, pop, splice, sort trực tiếp)
Thêm phần tử: [...arr, newItem] (cuối) hoặc [newItem, ...arr] (đầu).
Xóa phần tử: arr.filter((item) => item.id !== targetId).
Sửa một phần tử: arr.map((item) => (item.id === targetId ? { ...item, done: !item.done } : item)).
Sắp xếp an toàn: [...arr].sort((a, b) => a.price - b.price) (clone trước khi sort).
## 2. Code minh họa
## 2.1. Cập nhật Object & Nested Object (src/components/ProfileEditor.jsx)
```jsx
import { useState } from "react";

function ProfileEditor() {
  const [profile, setProfile] = useState({
    fullName: "Nguyễn Minh Khoa",
    role: "Frontend Developer",
    preferences: {
      newsletter: true,
      compactMode: false,
    },
  });

  const handleToggleNewsletter = () => {
    setProfile((prev) => ({
      ...prev,
      preferences: {
        ...prev.preferences,
        newsletter: !prev.preferences.newsletter,
      },
    }));
  };

  const handlePromote = () => {
    setProfile((prev) => ({
      ...prev,
      role: "Senior Frontend Engineer",
    }));
  };

  return (
    <section className="card">
      <h3>{profile.fullName}</h3>
      <p>Vai trò: {profile.role}</p>
      <p>
        Nhận bản tin: {profile.preferences.newsletter ? "Bật" : "Tắt"} | Chế độ
        gọn: {profile.preferences.compactMode ? "Bật" : "Tắt"}
      </p>

      <div className="btn-group">
        <button type="button" onClick={handlePromote}>
          Cập nhật chức danh
        </button>
        <button type="button" onClick={handleToggleNewsletter}>
          Đổi trạng thái bản tin
        </button>
      </div>
    </section>
  );
}

export default ProfileEditor;
```
## 2.2. Thao tác Array bất biến (src/components/BookmarkManager.jsx)
```jsx
import { useState } from "react";

const INITIAL_BOOKMARKS = [
  { id: "bm-1", title: "Vite Build Docs", starred: false },
  { id: "bm-2", title: "React Rules of Hooks", starred: true },
];

function BookmarkManager() {
  const [bookmarks, setBookmarks] = useState(INITIAL_BOOKMARKS);

  const handleAddBookmark = () => {
    const nextIndex = bookmarks.length + 1;
    const newItem = {
      id: `bm-${Date.now()}`,
      title: `Tài liệu ghi chú #${nextIndex}`,
      starred: false,
    };
    setBookmarks((prev) => [...prev, newItem]);
  };

  const handleToggleStar = (id) => {
    setBookmarks((prev) =>
      prev.map((item) =>
        item.id === id ? { ...item, starred: !item.starred } : item
      )
    );
  };

  const handleRemove = (id) => {
    setBookmarks((prev) => prev.filter((item) => item.id !== id));
  };

  return (
    <section className="card">
      <h3>Danh sách dấu trang ({bookmarks.length})</h3>
      <button type="button" onClick={handleAddBookmark}>
        + Thêm dấu trang
      </button>

      <ul>
        {bookmarks.map((item) => (
          <li key={item.id}>
            <span>
              {item.starred ? "★" : "☆"} {item.title}
            </span>
            <button type="button" onClick={() => handleToggleStar(item.id)}>
              Đổi sao
            </button>
            <button type="button" onClick={() => handleRemove(item.id)}>
              Xóa
            </button>
          </li>
        ))}
      </ul>
    </section>
  );
}

export default BookmarkManager;
```

## 3. Bài tập thực hành Buổi 8
## Bài tập 1: Giỏ hàng mini với số lượng & tổng tiền (MiniCart.jsx)
Khởi tạo state cart là mảng các sản phẩm (id, name, price, quantity).
Cài đặt 3 thao tác bất biến: tăng số lượng (+), giảm số lượng (-, xóa khỏi giỏ nếu giảm về 0 hoặc khóa ở 1 tùy chọn), và xóa hẳn một món.
Tính tổng số lượng và tổng tiền trực tiếp từ cart trong lúc render (không tạo thêm state thừa cho tổng tiền).

## Bài tập 2: Bộ lọc & Sắp xếp danh sách thẻ kỹ năng (SkillFilterBoard.jsx)
Khởi tạo mảng object gồm id, name, level ("beginner" | "intermediate" | "advanced"), pinned.
Thêm nút bật/tắt pinned bằng .map(), xóa mục bằng .filter(), và sắp xếp theo tên A–Z bằng [...list].sort(...) để không làm đổi mảng gốc.
## Bài tập 3: Kiểm chứng lỗi Mutate trực tiếp (MutationTrapNote.jsx)
Tạo một ví dụ ghi chú ngắn (hoặc comment giải thích kèm thử nghiệm) so sánh việc dùng array.push() rồi gọi setState(array) với việc dùng [...array, item].
Ghi lại hiện tượng giao diện không cập nhật ngay khi click lần đầu hoặc cập nhật sai thứ tự sau khi thao tác.
<ElicitationsGroup message="Để tiếp tục mạch Giai đoạn 2:">
  <Elicitation label="Soạn nội dung Buổi 9 về Controlled Forms" query="Buổi 9"/>
  <Elicitation label="Mở rộng bài tập 1 thành giỏ hàng có mã giảm giá" query="Mở rộng bài tập 1 Buổi 8 thành giỏ hàng có áp dụng mã giảm giá"/>
</ElicitationsGroup>