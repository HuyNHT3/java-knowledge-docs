# 10 Bài Tập JavaScript Cơ Bản

## Mục tiêu

Sau 10 bài tập, học viên cần luyện được:

* Biến và kiểu dữ liệu
* `if / else`
* `switch`
* `for`
* `while`
* Nested loop
* Function
* Array
* Object
* String
* Các phương thức array cơ bản
* Tư duy giải quyết bài toán
* Tách bài toán thành các hàm nhỏ

> **Quy tắc:** Học viên nên tự viết logic bằng JavaScript thuần, chưa cần dùng DOM, jQuery hoặc React.

---

# Bài 1 — Kiểm tra số chẵn/lẻ

## Yêu cầu

Viết chương trình nhận vào một số nguyên `n`.

Kiểm tra và in ra:

* `"Even"` nếu `n` là số chẵn.
* `"Odd"` nếu `n` là số lẻ.

### Ví dụ

```text
Input: 10
Output: Even

Input: 7
Output: Odd
```

## Kiến thức luyện tập

* `let` / `const`
* Number
* Toán tử `%`
* `if / else`

## Gợi ý

Một số là số chẵn khi:

```js
n % 2 === 0
```

## Extension

Kiểm tra thêm trường hợp:

```text
Input: 0
Output: Even
```

---

# Bài 2 — Tìm số lớn nhất trong 3 số

## Yêu cầu

Viết chương trình nhận vào 3 số nguyên:

```js
a
b
c
```

Tìm và in ra số lớn nhất.

### Ví dụ

```text
Input:
a = 10
b = 25
c = 15

Output:
25
```

## Kiến thức luyện tập

* `if / else`
* Comparison operators
* Logical thinking

## Gợi ý

Có thể giải bằng:

```js
if / else if / else
```

Hoặc sử dụng:

```js
Math.max()
```

Tuy nhiên, **hãy yêu cầu học viên làm cách `if/else` trước** để luyện tư duy.

## Extension

Tìm cả:

* số lớn nhất
* số nhỏ nhất

---

# Bài 3 — Xếp loại điểm

## Yêu cầu

Viết chương trình nhận vào điểm của một học viên từ `0` đến `100`.

Xếp loại theo quy tắc:

|     Điểm | Xếp loại |
| -------: | -------- |
| 90 - 100 | A        |
|  80 - 89 | B        |
|  70 - 79 | C        |
|  60 - 69 | D        |
|     < 60 | F        |

### Ví dụ

```text
Input: 95
Output: A

Input: 82
Output: B

Input: 67
Output: D

Input: 45
Output: F
```

## Kiến thức luyện tập

* `if / else if / else`
* Comparison operators
* Range checking

## Yêu cầu thêm

Nếu điểm:

```text
< 0
> 100
```

thì in:

```text
Invalid score
```

## Extension

Viết một function:

```js
function getGrade(score) {
    // ...
}
```

Ví dụ:

```js
console.log(getGrade(95)); // A
console.log(getGrade(75)); // C
```

---

# Bài 4 — Tính tổng từ 1 đến N

## Yêu cầu

Cho một số nguyên dương `n`.

Tính:

```text
1 + 2 + 3 + ... + n
```

### Ví dụ

```text
Input: 5

Output:
15
```

Vì:

```text
1 + 2 + 3 + 4 + 5 = 15
```

## Kiến thức luyện tập

* `for`
* Biến accumulator
* Assignment
* Function

## Gợi ý

Khởi tạo:

```js
let sum = 0;
```

Sau đó sử dụng loop:

```js
for (...) {
    sum += ...
}
```

## Extension

Viết:

```js
function sumToN(n) {
    // ...
}
```

Sau đó:

```js
console.log(sumToN(5));  // 15
console.log(sumToN(10)); // 55
```

---

# Bài 5 — In bảng cửu chương

## Yêu cầu

Nhận vào một số `n`.

In bảng cửu chương từ `1` đến `10`.

### Ví dụ

```text
Input: 5

Output:

5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

## Kiến thức luyện tập

* `for`
* Template literals
* Function

## Gợi ý

Sử dụng:

```js
for (let i = 1; i <= 10; i++) {
    // ...
}
```

## Extension

In toàn bộ bảng cửu chương:

```text
1 x 1 = 1
...
9 x 9 = 81
```

Bài extension này yêu cầu học viên sử dụng **nested loop**.

---

# Bài 6 — Đếm số chẵn và số lẻ trong mảng

## Yêu cầu

Cho một array:

```js
const numbers = [10, 15, 20, 23, 30, 41, 50, 61];
```

Đếm xem có bao nhiêu:

* số chẵn
* số lẻ

### Output mong muốn

```text
Even: 5
Odd: 3
```

## Kiến thức luyện tập

* Array
* `for`
* `if / else`
* `%`
* Counter

## Gợi ý

Khởi tạo:

```js
let evenCount = 0;
let oddCount = 0;
```

Sau đó duyệt array.

## Extension

Tạo function:

```js
function countEvenOdd(numbers) {
    // ...
}
```

Function có thể trả về:

```js
{
    even: 5,
    odd: 3
}
```

Ví dụ:

```js
const result = countEvenOdd(numbers);

console.log(result.even);
console.log(result.odd);
```

---

# Bài 7 — Tìm số lớn nhất trong Array

## Yêu cầu

Cho:

```js
const numbers = [10, 25, 7, 89, 34, 56, 12];
```

Tìm số lớn nhất trong array.

### Output

```text
89
```

## Kiến thức luyện tập

* Array
* `for`
* `if`
* Comparison
* Variable initialization

## Gợi ý

Không sử dụng:

```js
Math.max(...numbers)
```

Hãy tự viết logic.

Ví dụ tư duy:

```text
max = phần tử đầu tiên

duyệt từng phần tử:
    nếu phần tử hiện tại > max
        cập nhật max
```

## Extension

Viết:

```js
function findMax(numbers) {
    // ...
}
```

Ví dụ:

```js
console.log(findMax([10, 25, 7, 89]));
// 89
```

## Challenge

Tìm đồng thời:

```text
max
min
```

trong **một lần duyệt array**.

---

# Bài 8 — Đảo ngược một String

## Yêu cầu

Viết chương trình đảo ngược một chuỗi.

### Ví dụ

```text
Input:
"hello"

Output:
"olleh"
```

Ví dụ khác:

```text
Input:
"javascript"

Output:
"tpircsavaj"
```

## Kiến thức luyện tập

* String
* `for`
* Array/String indexing
* Function

## Gợi ý

Không sử dụng ngay:

```js
split("")
reverse()
join("")
```

Hãy thử tự viết bằng loop.

Tư duy:

```text
original = "hello"

đọc từ ký tự cuối → ký tự đầu

h
e
l
l
o

=> o l l e h
```

## Extension

Viết:

```js
function reverseString(str) {
    // ...
}
```

---

# Bài 9 — Quản lý danh sách học viên

## Yêu cầu

Cho danh sách học viên:

```js
const students = [
    {
        name: "An",
        age: 20,
        score: 85
    },
    {
        name: "Binh",
        age: 21,
        score: 72
    },
    {
        name: "Cuong",
        age: 19,
        score: 91
    },
    {
        name: "Dung",
        age: 22,
        score: 58
    }
];
```

Thực hiện các yêu cầu sau.

### Task 1

In tên của tất cả học viên.

Expected:

```text
An
Binh
Cuong
Dung
```

### Task 2

Tìm học viên có điểm cao nhất.

Expected:

```text
Cuong
91
```

### Task 3

Đếm số học viên đạt:

```text
score >= 80
```

### Task 4

In danh sách học viên trượt:

```text
score < 60
```

### Task 5

Tính điểm trung bình của cả lớp.

---

## Kiến thức luyện tập

Đây là bài quan trọng vì bắt đầu kết hợp nhiều kiến thức:

* Array
* Object
* `for`
* `if`
* Property access
* Counter
* Accumulator
* Function

## Extension

Tách thành các function:

```js
function printStudents(students) {
    // ...
}

function findTopStudent(students) {
    // ...
}

function countPassedStudents(students) {
    // ...
}

function getAverageScore(students) {
    // ...
}
```

Mục tiêu là giúp học viên hiểu rằng:

> Một chương trình tốt không nên viết tất cả logic vào một block code duy nhất.

---

# Bài 10 — Mini Project: Quản lý sản phẩm

## Mục tiêu

Đây là bài tổng hợp.

Học viên xây dựng một chương trình quản lý danh sách sản phẩm bằng JavaScript.

Cho dữ liệu:

```js
const products = [
    {
        id: 1,
        name: "Laptop",
        price: 1500,
        quantity: 2
    },
    {
        id: 2,
        name: "Mouse",
        price: 25,
        quantity: 10
    },
    {
        id: 3,
        name: "Keyboard",
        price: 80,
        quantity: 5
    },
    {
        id: 4,
        name: "Monitor",
        price: 300,
        quantity: 3
    }
];
```

---

## Task 1 — In danh sách sản phẩm

Output:

```text
Laptop - $1500
Mouse - $25
Keyboard - $80
Monitor - $300
```

---

## Task 2 — Tính tổng số lượng sản phẩm

Ví dụ:

```text
2 + 10 + 5 + 3 = 20
```

Output:

```text
Total quantity: 20
```

---

## Task 3 — Tính tổng giá trị kho

Công thức:

```text
price × quantity
```

Ví dụ:

```text
Laptop:
1500 × 2 = 3000

Mouse:
25 × 10 = 250

Keyboard:
80 × 5 = 400

Monitor:
300 × 3 = 900
```

Tổng:

```text
4550
```

---

## Task 4 — Tìm sản phẩm đắt nhất

Expected:

```text
Laptop
$1500
```

---

## Task 5 — Tìm sản phẩm có quantity thấp nhất

Expected:

```text
Laptop
quantity = 2
```

---

## Task 6 — Tìm sản phẩm theo ID

Viết:

```js
function findProductById(products, id) {
    // ...
}
```

Ví dụ:

```js
findProductById(products, 3);
```

Expected:

```js
{
    id: 3,
    name: "Keyboard",
    price: 80,
    quantity: 5
}
```

---

## Task 7 — Tính tổng tiền của một sản phẩm

Viết:

```js
function calculateProductValue(product) {
    // ...
}
```

Ví dụ:

```js
calculateProductValue({
    name: "Mouse",
    price: 25,
    quantity: 10
});
```

Expected:

```text
250
```

---

## Task 8 — Lọc sản phẩm có giá > $100

Expected:

```text
Laptop
Monitor
```

---

## Task 9 — Tìm sản phẩm có quantity < 5

Expected:

```text
Laptop
Monitor
```

---

## Task 10 — Tạo báo cáo

Tạo function:

```js
function generateReport(products) {
    // ...
}
```

Kết quả có thể có dạng:

```js
{
    totalProducts: 4,
    totalQuantity: 20,
    totalValue: 4550,
    mostExpensiveProduct: "Laptop",
    lowestStockProduct: "Laptop"
}
```

---

# Yêu cầu kỹ thuật cho 10 bài

Trong quá trình làm bài, học viên nên tuân thủ các quy tắc sau.

## Rule 1 — Không copy code

Không tìm lời giải rồi copy trực tiếp.

Học viên nên:

```text
1. Đọc requirement
2. Phân tích input
3. Xác định output
4. Viết pseudo-code
5. Viết JavaScript
6. Test
7. Refactor
```

---

## Rule 2 — Ưu tiên viết Function

Thay vì:

```js
// tất cả code ở đây
```

hãy tập:

```js
function calculateSomething() {
    // logic
}
```

Ví dụ:

```js
function sumToN(n) {
    let sum = 0;

    for (let i = 1; i <= n; i++) {
        sum += i;
    }

    return sum;
}
```

---

# Quy trình làm bài đề xuất

Với mỗi bài, yêu cầu học viên làm theo 5 bước.

## Step 1 — Hiểu bài toán

Ví dụ:

```text
Input:
[10, 20, 30]

Output:
60
```

---

## Step 2 — Viết pseudo-code

Ví dụ:

```text
total = 0

for mỗi number:
    total = total + number

return total
```

---

## Step 3 — Code

```js
function sum(numbers) {
    let total = 0;

    for (const number of numbers) {
        total += number;
    }

    return total;
}
```

---

## Step 4 — Test

```js
console.log(sum([10, 20, 30]));
console.log(sum([1, 2, 3]));
console.log(sum([]));
```

---

## Step 5 — Refactor

Sau khi code chạy đúng mới hỏi:

* Có thể đặt tên biến tốt hơn không?
* Có thể tách function không?
* Có đoạn code bị lặp không?
* Có trường hợp edge case nào chưa xử lý không?

---

# Các cấu trúc lập trình cần học viên sử dụng

Sau 10 bài, học viên nên có khả năng sử dụng được:

## 1. Sequence

```js
const price = 100;
const quantity = 5;

const total = price * quantity;
```

---

## 2. Selection

```js
if (score >= 80) {
    console.log("Pass");
} else {
    console.log("Fail");
}
```

---

## 3. Multiple selection

```js
if (score >= 90) {
    grade = "A";
} else if (score >= 80) {
    grade = "B";
} else if (score >= 70) {
    grade = "C";
} else {
    grade = "F";
}
```

---

## 4. Iteration

```js
for (let i = 0; i < numbers.length; i++) {
    console.log(numbers[i]);
}
```

---

## 5. Nested iteration

```js
for (let i = 1; i <= 9; i++) {
    for (let j = 1; j <= 9; j++) {
        console.log(i * j);
    }
}
```

---

## 6. Function

```js
function add(a, b) {
    return a + b;
}
```

---

## 7. Array

```js
const numbers = [10, 20, 30];
```

---

## 8. Object

```js
const student = {
    name: "An",
    age: 20,
    score: 85
};
```

---

## 9. Array + Object

```js
const students = [
    {
        name: "An",
        score: 85
    },
    {
        name: "Binh",
        score: 72
    }
];
```

Đây là cấu trúc cực kỳ quan trọng trong JavaScript thực tế.

---

# Thứ tự độ khó

| Bài | Chủ đề               | Độ khó |
| --: | -------------------- | :----: |
|   1 | Even / Odd           |    ⭐   |
|   2 | Max of 3 numbers     |    ⭐   |
|   3 | Grade                |    ⭐   |
|   4 | Sum 1 → N            |    ⭐   |
|   5 | Multiplication table |   ⭐⭐   |
|   6 | Count Even / Odd     |   ⭐⭐   |
|   7 | Find Max in Array    |   ⭐⭐   |
|   8 | Reverse String       |   ⭐⭐   |
|   9 | Student Management   |   ⭐⭐⭐  |
|  10 | Product Management   |  ⭐⭐⭐⭐  |

---

# Mục tiêu cuối cùng

Sau khi hoàn thành 10 bài, học viên **chưa cần phải giỏi JavaScript**, nhưng phải có khả năng nhìn một bài toán và tự hỏi:

```text
Input là gì?
        ↓
Output là gì?
        ↓
Có cần condition không?
        ↓
Có cần loop không?
        ↓
Có cần array không?
        ↓
Có cần object không?
        ↓
Có nên tách function không?
        ↓
Code
        ↓
Test
```

Đây mới là mục tiêu chính của nhóm bài tập này: **rèn programming logic trước khi học DOM, jQuery, Fetch, Promise hoặc React.**

# Challenge sau 10 bài

Nếu học viên hoàn thành tốt 10 bài trên, có thể chuyển sang nhóm bài tập tiếp theo:

1. `Array.map()`
2. `Array.filter()`
3. `Array.find()`
4. `Array.some()`
5. `Array.every()`
6. `Array.reduce()`
7. Destructuring
8. Spread operator
9. Object manipulation
10. Callback function

Sau đó mới chuyển sang:

```text
JavaScript Logic
       ↓
Array / Object
       ↓
DOM
       ↓
Event
       ↓
HTTP
       ↓
AJAX / jQuery
       ↓
Fetch
       ↓
Promise
       ↓
async / await
       ↓
React
```
