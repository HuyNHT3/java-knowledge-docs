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

## BUỔI 9: CONTROLLED FORMS & XỬ LÝ BIỂU MẪU TRONG REACT

### 1. Lý thuyết & Giải thích

#### 1.1. Controlled Component là gì?
- Trong HTML thuần, các thẻ biểu mẫu như `<input>`, `<textarea>`, `<select>` tự lưu trữ giá trị nội bộ bên trong DOM.
- Trong React, **Controlled Component** là kỹ thuật đưa **React state làm nguồn chân lý duy nhất (Single Source of Truth)** cho giá trị của ô nhập liệu:
  - Thuộc tính `value` (hoặc `checked` đối với checkbox/radio) được gắn với `state`.
  - Sự kiện `onChange` cập nhật lại `state` mỗi khi người dùng gõ hoặc chọn giá trị mới.
- **Lợi ích:** Dễ kiểm soát định dạng dữ liệu ngay khi gõ, dễ validate trước khi submit, dễ reset form và dễ đồng bộ dữ liệu giữa nhiều thành phần trên cùng màn hình.

#### 1.2. Quản lý nhiều trường nhập liệu bằng một Object State
- Thay vì khai báo 5–10 biến `useState` rời rạc cho từng ô `<input>`, bạn có thể gom chúng vào một object state duy nhất `formData`.
- Gắn thuộc tính `name` cho từng thẻ input trùng với tên key trong `formData`, sau đó dùng **Computed Property Name** (`[name]: value`) để viết **một hàm `handleChange` duy nhất**:
```jsx
  const handleChange = (e) => {
    const { name, type, value, checked } = e.target;
    setFormData((prev) => ({
      ...prev,
      [name]: type === "checkbox" ? checked : value,
    }));
  };
```
## 1.3. Xử lý sự kiện onSubmit và ngăn tải lại trang
Mặc định khi bấm nút `<button type="submit">` trong thẻ `<form>`, trình duyệt sẽ tải lại toàn bộ trang, làm mất toàn bộ React state.
Luôn gọi e.preventDefault() ở dòng đầu tiên của hàm handleSubmit để chặn hành vi mặc định đó và xử lý dữ liệu bằng JavaScript.
## 1.4. Các lưu ý quan trọng khi làm Form trong React
Checkbox: Dùng checked={formData.agree} thay vì value, và đọc e.target.checked trong onChange.
Radio button: Dùng checked={formData.role === "student"} để React xác định nút nào đang được chọn.
Thẻ `<select>`: Đặt value={formData.level} trực tiếp trên thẻ `<select>` (không dùng thuộc tính selected trên thẻ `<option>`).
Nhãn `<label>`: Trong JSX phải dùng htmlFor thay cho for để liên kết với id của input.
## 2. Code minh họa
## 2.1. Form đăng ký khóa học đầy đủ (src/components/CourseRegistrationForm.jsx)
```jsx
import { useState } from "react";

const INITIAL_FORM = {
  fullName: "",
  email: "",
  course: "react-vite",
  studyMode: "online",
  agreeTerms: false,
};

function CourseRegistrationForm() {
  const [formData, setFormData] = useState(INITIAL_FORM);
  const [error, setError] = useState("");
  const [submittedData, setSubmittedData] = useState(null);

  const handleChange = (e) => {
    const { name, type, value, checked } = e.target;
    setFormData((prev) => ({
      ...prev,
      [name]: type === "checkbox" ? checked : value,
    }));
    // Xóa thông báo lỗi cũ ngay khi người dùng sửa lại
    if (error) setError("");
  };

  const handleSubmit = (e) => {
    e.preventDefault();

    // Kiểm tra hợp lệ cơ bản (Basic Validation)
    if (!formData.fullName.trim()) {
      setError("Vui lòng nhập họ và tên.");
      return;
    }
    if (!formData.email.includes("@")) {
      setError("Email không hợp lệ.");
      return;
    }
    if (!formData.agreeTerms) {
      setError("Bạn cần đồng ý với điều khoản đăng ký.");
      return;
    }

    setSubmittedData(formData);
    setFormData(INITIAL_FORM); // Reset form về trạng thái ban đầu
  };

  return (
    <section className="card">
      <h2>Đăng ký khóa học</h2>

      <form onSubmit={handleSubmit} className="form-stack">
        <div className="form-group">
          <label htmlFor="fullName">Họ và tên</label>
          <input
            id="fullName"
            name="fullName"
            type="text"
            placeholder="Ví dụ: Nguyễn Minh Anh"
            value={formData.fullName}
            onChange={handleChange}
          />
        </div>

        <div className="form-group">
          <label htmlFor="email">Email</label>
          <input
            id="email"
            name="email"
            type="email"
            placeholder="minhanh@example.com"
            value={formData.email}
            onChange={handleChange}
          />
        </div>

        <div className="form-group">
          <label htmlFor="course">Chọn khóa học</label>
          <select
            id="course"
            name="course"
            value={formData.course}
            onChange={handleChange}
          >
            <option value="react-vite">React & Vite Thực Chiến</option>
            <option value="js-es6">JavaScript ES6+ Nền Tảng</option>
            <option value="ui-ux">Thiết kế giao diện UI/UX</option>
          </select>
        </div>

        <div className="form-group">
          <span>Hình thức học:</span>
          <label>
            <input
              type="radio"
              name="studyMode"
              value="online"
              checked={formData.studyMode === "online"}
              onChange={handleChange}
            />
            Online
          </label>
          <label>
            <input
              type="radio"
              name="studyMode"
              value="offline"
              checked={formData.studyMode === "offline"}
              onChange={handleChange}
            />
            Offline tại lớp
          </label>
        </div>

        <div className="form-group">
          <label>
            <input
              type="checkbox"
              name="agreeTerms"
              checked={formData.agreeTerms}
              onChange={handleChange}
            />
            Tôi đồng ý với nội quy và điều khoản khóa học
          </label>
        </div>

        {error && <p style={{ color: "#dc2626", margin: 0 }}>{error}</p>}

        <button type="submit">Gửi đăng ký</button>
      </form>

      {submittedData && (
        <div className="success-box" style={{ marginTop: "16px" }}>
          <h4>Đăng ký thành công!</h4>
          <p>
            Học viên: <strong>{submittedData.fullName}</strong> (
            {submittedData.email}) — Hình thức: {submittedData.studyMode}
          </p>
        </div>
      )}
    </section>
  );
}

export default CourseRegistrationForm;
```
## 3. Bài tập thực hành Buổi 9
## Bài tập 1: Form tạo công việc mới (AddTaskForm.jsx)
Tạo form gồm 3 trường controlled:
title (input[type="text"]): tên công việc (bắt buộc nhập, tối thiểu 3 ký tự).
priority (select): "low" | "medium" | "high".
note (textarea): ghi chú thêm (không bắt buộc).
Khi bấm Thêm công việc:
Validate nếu title.trim().length < 3 thì hiển thị thông báo lỗi màu đỏ ngay dưới ô nhập.
Nếu hợp lệ, thêm object công việc mới (id: Date.now()) vào danh sách state hiển thị ngay bên dưới form và reset form về rỗng.
## Bài tập 2: Form đăng nhập có nút Ẩn/Hiện mật khẩu (LoginForm.jsx)
Quản lý state email, password và showPassword (boolean).
Thêm nút bấm cạnh ô mật khẩu để đổi thuộc tính type của ô nhập giữa "password" và "text".
Vô hiệu hóa nút Đăng nhập (disabled) khi email.trim() === "" hoặc password.length < 6.
## Bài tập 3: Thanh tìm kiếm & lọc kết hợp trên danh sách khóa học (CourseSearchBar.jsx)
Kết hợp một ô `<input type="search">` (state keyword) và một `<select>` chọn danh mục ("all" | "Frontend" | "Backend" | "UI/UX").
Hiển thị danh sách khóa học được lọc tức thì theo cả keyword (không phân biệt hoa/thường) lẫn danh mục đã chọn ngay trong lúc render (không tạo thêm state phụ cho mảng kết quả lọc).
Nếu không tìm thấy khóa học nào khớp điều kiện, hiển thị thông báo trống kèm nút "Xóa bộ lọc" để reset keyword và danh mục về mặc định.


## BUỔI 10: LIFTING STATE UP & TRUYỀN DỮ LIỆU NGƯỢC (CALLBACK PROPS)

### 1. Lý thuyết & Giải thích

#### 1.1. Bài toán thực tế: Hai Component "anh em" cần dùng chung dữ liệu
- Ở Buổi 4, ta đã biết dữ liệu trong React chảy theo **một chiều (One-way Data Flow)** từ Cha xuống Con qua `props`.
- Tuy nhiên, trong ứng dụng thực tế sẽ thường xuyên gặp tình huống:
  - `SearchBar` (Component Con A) cho người dùng nhập từ khóa.
  - `CourseList` (Component Con B) cần từ khóa đó để lọc và hiển thị danh sách.
  - Hoặc `CartSummary` và `ProductList` cùng cần biết tổng số lượng món trong giỏ hàng.
- Hai component ngang hàng (siblings) **không thể truyền trực tiếp state cho nhau**.

#### 1.2. Kỹ thuật Lifting State Up (Đưa State lên Component Cha gần nhất)
- **Giải pháp chuẩn của React:** Di chuyển (lift) state dùng chung lên **component cha gần nhất** chứa cả hai component con đó.
- Component Cha sẽ đóng vai trò là **nguồn chân lý duy nhất (Single Source of Truth)**:
  - Truyền **giá trị state** xuống cho các component con cần hiển thị/đọc dữ liệu.
  - Truyền **hàm cập nhật (callback prop)** xuống cho các component con có nhiệm vụ thay đổi dữ liệu.

#### 1.3. Callback Props (Truyền tín hiệu từ Con lên Cha)
- Vì React không hỗ trợ truyền dữ liệu trực tiếp ngược lên cha, ta truyền **một hàm** từ Cha xuống Con qua `props` (thường đặt tên bắt đầu bằng `on...`, ví dụ `onAddToCart`, `onKeywordChange`, `onDeleteTask`).
- Khi người dùng tương tác ở Component Con (click nút, gõ phím, submit form), Component Con sẽ **gọi hàm đó** và truyền dữ liệu cần gửi làm tham số. Hàm nằm ở Component Cha sẽ chạy và gọi `setState`.

#### 1.4. Phân biệt State cần lưu và Derived State (Dữ liệu dẫn xuất)
- **Không tạo state thừa** cho những giá trị có thể tính trực tiếp từ state/props hiện có (ví dụ: không cần `filteredCourses` hay `totalPrice` làm `useState` riêng).
- Hãy tính toán chúng trực tiếp ngay trong thân component khi render:
  ```jsx
  const filteredCourses = courses.filter((c) =>
    c.title.toLowerCase().includes(keyword.toLowerCase())
  );


## 2. Code minh họa
## 2.1. Component Con A — Ô tìm kiếm (src/components/SearchBar.jsx)
```jsx
// Nhận giá trị hiện tại (value) và hàm callback (onChange) từ Component Cha
function SearchBar({ keyword, onKeywordChange, onClear }) {
  return (
    <div className="search-bar">
      <input
        type="search"
        placeholder="Tìm theo tên khóa học..."
        value={keyword}
        onChange={(e) => onKeywordChange(e.target.value)}
      />
      {keyword && (
        <button type="button" onClick={onClear}>
          Xóa
        </button>
      )}
    </div>
  );
}

export default SearchBar;
```
## 2.2. Component Con B — Danh sách hiển thị (src/components/CourseList.jsx)
```jsx
function CourseList({ courses, onSelectCourse }) {
  if (courses.length === 0) {
    return <p>Không tìm thấy khóa học nào khớp với từ khóa.</p>;
  }

  return (
    <ul className="course-list">
      {courses.map((course) => (
        <li key={course.id} className="course-item">
          <span>
            <strong>{course.title}</strong> ({course.category})
          </span>
          <button type="button" onClick={() => onSelectCourse(course)}>
            Chọn khóa học
          </button>
        </li>
      ))}
    </ul>
  );
}

export default CourseList;
```
## 2.3. Component Cha — Nơi giữ State dùng chung (src/App.jsx)

```jsx
import { useState } from "react";
import SearchBar from "./components/SearchBar";
import CourseList from "./components/CourseList";

const ALL_COURSES = [
  { id: "c-1", title: "React & Vite Thực Chiến", category: "Frontend" },
  { id: "c-2", title: "JavaScript ES6+ Nền Tảng", category: "Frontend" },
  { id: "c-3", title: "Node.js & Express API", category: "Backend" },
];

function App() {
  // Lifting State Up: App giữ cả từ khóa tìm kiếm và khóa học đang chọn
  const [keyword, setKeyword] = useState("");
  const [selectedCourse, setSelectedCourse] = useState(null);

  // Derived State: Lọc trực tiếp khi render, không tạo thêm useState thừa
  const filteredCourses = ALL_COURSES.filter((course) =>
    course.title.toLowerCase().includes(keyword.trim().toLowerCase())
  );

  return (
    <main className="app-container">
      <h1>Tra cứu khóa học</h1>

      <SearchBar keyword="{keyword}" onClear="{()" onKeywordChange="{setKeyword}"> setKeyword("")}
      />

      {selectedCourse && (
        <p className="selected-banner">
          Bạn đang chọn: <strong>{selectedCourse.title}</strong>
        </p>
      )}

      <CourseList courses="{filteredCourses}" onSelectCourse="{setSelectedCourse}"/>
    </main>
  );
}
export default App;
```

## 3. Bài tập thực hành Buổi 10
## Bài tập 1: Bộ chuyển đổi nhiệt độ đồng bộ (TemperatureConverter.jsx)

Tạo 2 component con CelsiusInput.jsx và FahrenheitInput.jsx:

Đưa state nhiệt độ lên component cha TemperatureConverter.jsx (lưu giá trị và đơn vị vừa nhập, hoặc lưu chuẩn hóa theo độ C).
Khi người dùng gõ số vào ô Độ C, ô Độ F tự động cập nhật theo công thức F = (C * 9) / 5 + 32 và ngược lại (C = ((F - 32) * 5) / 9).
Thêm dòng trạng thái ở Component Cha hiển thị: "Nước đang sôi" nếu nhiệt độ $\ge 100^\circ\text{C}$, "Nước đóng băng" nếu $\le 0^\circ\text{C}$, hoặc "Nước ở thể lỏng".

## Bài tập 2: Chia tách ứng dụng Ghi chú / Todo Mini thành nhiều Component

Từ bài tập ở Buổi 8–9, tách ứng dụng thành 3 component con giao tiếp qua component cha App.jsx:

TodoForm.jsx: Chứa form nhập công việc mới, gọi onAddTodo(newTitle) để gửi dữ liệu lên App.
TodoStats.jsx: Nhận todos từ App và hiển thị tổng số công việc, số việc đã hoàn thành, số việc còn lại (tính bằng Derived State).
TodoList.jsx: Nhận todos, onToggleTodo(id), onDeleteTodo(id) để hiển thị và phát tín hiệu cập nhật ngược lên App.
## Bài tập 3: Thanh điều hướng hiển thị số lượng giỏ hàng (HeaderCartDemo)
Tạo Navbar.jsx hiển thị số lượng sản phẩm hiện có trong giỏ hàng (cartCount).
Tạo ProductGrid.jsx chứa danh sách sản phẩm và nút "Thêm vào giỏ" (gọi callback onAddToCart(product)).
Đưa state cartItems lên App.jsx để mỗi khi bấm "Thêm vào giỏ" ở ProductGrid, con số ở Navbar và tổng tiền ở CartSummary đều tự động đồng bộ ngay lập tức.


## BUỔI 11: TỔNG QUAN KIẾN TRÚC STATE & FORM VALIDATION NÂNG CAO

### 1. Lý thuyết & Giải thích

#### 1.1. Nguyên tắc thiết kế State sạch (Clean State Architecture)
Trước khi bước vào các bài toán phức tạp hơn, việc tổ chức state gọn gàng giúp tránh 80% lỗi giao diện không đồng bộ:
- **Gom nhóm state liên quan:** Nếu 2 giá trị luôn thay đổi cùng lúc (ví dụ tọa độ `x, y` hoặc dữ liệu các trường trong một form), hãy gom thành một object thay vì tạo nhiều `useState` rời rạc.
- **Tránh state mâu thuẫn (Contradictory State):** Thay vì dùng 2 boolean riêng `isLoading` và `isError` (dễ vô tình cùng là `true`), hãy dùng một biến `status` dạng chuỗi: `"idle" | "submitting" | "success" | "error"`.
- **Tránh state dư thừa (Redundant State):** Không lưu vào state bất kỳ giá trị nào có thể suy ra ngay từ `props` hoặc `state` hiện có (ví dụ `fullName` từ `firstName + lastName`, `filteredList` từ `list + keyword`).
- **Tránh nhân bản dữ liệu (Duplicate State):** Khi chọn một phần tử từ danh sách để xem/sửa, hãy lưu **`selectedId`** thay vì copy cả object vào state mới. Khi item gốc trong mảng đổi, dữ liệu hiển thị sẽ luôn mới nhất.

#### 1.2. Form Validation theo trải nghiệm người dùng (UX-friendly Validation)
Ở Buổi 9, ta mới validate đơn giản khi bấm **Submit**. Trong ứng dụng thực tế, ta kết hợp 2 cơ chế:
- **State `errors` (Object lưu lỗi theo từng trường):** `{ fullName: "...", email: "...", phone: "..." }` giúp hiển thị thông báo lỗi **đúng ngay dưới ô bị sai**, thay vì gom thành 1 dòng chung.
- **State `touched` (Object đánh dấu trường đã từng được tương tác / blur):**
  - Chỉ hiển thị lỗi khi người dùng **đã rời khỏi ô đó (`onBlur`)** hoặc **đã bấm Submit**.
  - Tránh trải nghiệm khó chịu khi người dùng vừa gõ chữ cái đầu tiên đã bị báo đỏ "Email không hợp lệ".

#### 1.3. Quy trình Validate chuẩn bằng hàm thuần (Pure Function)
Tách logic kiểm tra thành một hàm riêng `validateForm(values)` đặt **bên ngoài component**:
- Đầu vào: object `values` hiện tại của form.
- Đầu ra: object `errors` (chứa các key bị lỗi; nếu object rỗng `Object.keys(errors).length === 0` thì form hợp lệ).
- Nhờ là hàm thuần, bạn có thể tái sử dụng dễ dàng ở cả `onBlur`, `onChange` (khi đã touched) và `onSubmit`.

---

### 2. Code minh họa

#### 2.1. Form liên hệ & đăng ký có `errors`, `touched` và hàm `validate` tách riêng (`src/components/ValidatedSignupForm.jsx`)
```jsx
import { useState } from "react";

const INITIAL_VALUES = {
  fullName: "",
  email: "",
  phone: "",
  password: "",
  confirmPassword: "",
};

// Hàm thuần kiểm tra hợp lệ đặt ngoài component
function validateSignup(values) {
  const errors = {};

  if (!values.fullName.trim()) {
    errors.fullName = "Vui lòng nhập họ và tên.";
  } else if (values.fullName.trim().length < 2) {
    errors.fullName = "Họ và tên phải có ít nhất 2 ký tự.";
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!values.email.trim()) {
    errors.email = "Vui lòng nhập email.";
  } else if (!emailRegex.test(values.email)) {
    errors.email = "Định dạng email không hợp lệ.";
  }

  const phoneRegex = /^0\d{9}$/;
  if (!values.phone.trim()) {
    errors.phone = "Vui lòng nhập số điện thoại.";
  } else if (!phoneRegex.test(values.phone)) {
    errors.phone = "Số điện thoại phải gồm 10 chữ số và bắt đầu bằng số 0.";
  }

  if (values.password.length < 6) {
    errors.password = "Mật khẩu phải có ít nhất 6 ký tự.";
  }

  if (values.confirmPassword !== values.password) {
    errors.confirmPassword = "Mật khẩu xác nhận không khớp.";
  }

  return errors;
}

function ValidatedSignupForm() {
  const [values, setValues] = useState(INITIAL_VALUES);
  const [touched, setTouched] = useState({});
  const [status, setStatus] = useState("idle"); // "idle" | "success"

  // Derived State: Luôn tính errors từ values hiện tại, không cần lưu thừa vào useState
  const errors = validateSignup(values);
  const isValid = Object.keys(errors).length === 0;

  const handleChange = (e) => {
    const { name, value } = e.target;
    setValues((prev) => ({
      ...prev,
      [name]: value,
    }));
    if (status === "success") setStatus("idle");
  };

  const handleBlur = (e) => {
    const { name } = e.target;
    setTouched((prev) => ({
      ...prev,
      [name]: true,
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();

    // Đánh dấu tất cả các trường là đã touched để hiển thị toàn bộ lỗi nếu còn thiếu
    setTouched({
      fullName: true,
      email: true,
      phone: true,
      password: true,
      confirmPassword: true,
    });

    if (!isValid) return;

    setStatus("success");
    setValues(INITIAL_VALUES);
    setTouched({});
  };

  return (
    <section className="card">
      <h2>Tạo tài khoản học viên</h2>

      <form onSubmit={handleSubmit} className="form-stack" noValidate>
        <div className="form-group">
          <label htmlFor="fullName">Họ và tên</label>
          <input
            id="fullName"
            name="fullName"
            type="text"
            value={values.fullName}
            onChange={handleChange}
            onBlur={handleBlur}
          />
          {touched.fullName && errors.fullName && (
            <p className="error-text">{errors.fullName}</p>
          )}
        </div>

        <div className="form-group">
          <label htmlFor="email">Email</label>
          <input
            id="email"
            name="email"
            type="email"
            value={values.email}
            onChange={handleChange}
            onBlur={handleBlur}
          />
          {touched.email && errors.email && (
            <p className="error-text">{errors.email}</p>
          )}
        </div>

        <div className="form-group">
          <label htmlFor="phone">Số điện thoại</label>
          <input
            id="phone"
            name="phone"
            type="tel"
            value={values.phone}
            onChange={handleChange}
            onBlur={handleBlur}
          />
          {touched.phone && errors.phone && (
            <p className="error-text">{errors.phone}</p>
          )}
        </div>

        <div className="form-group">
          <label htmlFor="password">Mật khẩu</label>
          <input
            id="password"
            name="password"
            type="password"
            value={values.password}
            onChange={handleChange}
            onBlur={handleBlur}
          />
          {touched.password && errors.password && (
            <p className="error-text">{errors.password}</p>
          )}
        </div>

        <div className="form-group">
          <label htmlFor="confirmPassword">Nhập lại mật khẩu</label>
          <input
            id="confirmPassword"
            name="confirmPassword"
            type="password"
            value={values.confirmPassword}
            onChange={handleChange}
            onBlur={handleBlur}
          />
          {touched.confirmPassword && errors.confirmPassword && (
            <p className="error-text">{errors.confirmPassword}</p>
          )}
        </div>

        <button type="submit">Đăng ký</button>
      </form>

      {status === "success" && (
        <p className="success-text">Đăng ký tài khoản thành công!</p>
      )}
    </section>
  );
}

export default ValidatedSignupForm;
```

# 3. Bài tập thực hành Buổi 11
# Bài tập 1: Tối ưu lại State tránh Duplicate State (CoursePickerDemo.jsx)

Cho một mảng courses (mỗi phần tử gồm id, title, price, seatsLeft) và nút "Giảm 1 chỗ trống" trên mỗi dòng:

Lưu khóa học đang chọn bằng selectedCourseId (chuỗi ID) thay vì lưu cả object selectedCourse.
Tính selectedCourse bằng courses.find((c) => c.id === selectedCourseId).
Kiểm chứng: khi bấm "Giảm 1 chỗ trống" của khóa học đang được chọn, khung chi tiết bên dưới tự động cập nhật seatsLeft mới nhất mà không cần đồng bộ 2 state.
# Bài tập 2: Form thêm sản phẩm có Validation từng trường (AddProductForm.jsx)

Tạo form thêm sản phẩm gồm name, price, stock, category:

Viết hàm thuần validateProduct(values) kiểm tra:
name: bắt buộc, tối thiểu 3 ký tự.
price: phải là số hợp lệ và lớn hơn hoặc bằng 0.
stock: phải là số nguyên không âm.
category: bắt buộc chọn một danh mục.
Áp dụng state touched để chỉ hiện lỗi khi người dùng rời khỏi ô (onBlur) hoặc bấm Submit.
Khi hợp lệ, gọi callback onAddProduct(newProduct) để đưa sản phẩm lên component cha và reset form về rỗng.
# Bài tập 3: Thanh đo độ mạnh mật khẩu theo thời gian thực (PasswordStrengthField.jsx)
Tạo một ô nhập mật khẩu controlled kèm thanh trạng thái đánh giá độ mạnh mật khẩu được tính bằng Derived State (không tạo useState riêng cho độ mạnh):
Yếu: dưới 6 ký tự.
Trung bình: từ 6–8 ký tự hoặc thiếu chữ hoa/số.
Mạnh: từ 8 ký tự trở lên và có cả chữ hoa, chữ thường, chữ số.
Hiển thị màu sắc tương ứng (đỏ / vàng cam / xanh lá) và danh sách các tiêu chí đã đạt hoặc chưa đạt ngay bên dưới ô nhập.