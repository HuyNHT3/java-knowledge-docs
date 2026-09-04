# JavaScript Fundamentals — Complete Guide

> Tài liệu JavaScript Fundamentals dành cho Web Developer, đặc biệt phù hợp với người làm **Java/Spring Boot + React/jQuery**.
>
> Mục tiêu:
>
> * Nắm vững JavaScript Core.
> * Có đủ kiến thức để đi phỏng vấn Junior/Middle.
> * Có nền tảng để học React.
> * Có thể làm việc với DOM, AJAX, Fetch và REST API.
> * Hiểu các vấn đề thường xuất hiện trong interview như Scope, Closure, `this`, Promise và Event Loop.

---

# Table of Contents

1. [JavaScript là gì & cách JavaScript chạy](#1-javascript-là-gì--cách-javascript-chạy)
2. [Variables & Data Types](#2-variables--data-types)
3. [Operators](#3-operators)
4. [Type Conversion & Coercion](#4-type-conversion--coercion)
5. [Control Flow](#5-control-flow)
6. [Functions](#6-functions)
7. [Scope](#7-scope)
8. [Hoisting](#8-hoisting)
9. [Arrays](#9-arrays)
10. [Array Methods](#10-array-methods)
11. [Objects](#11-objects)
12. [Object Methods](#12-object-methods)
13. [Destructuring](#13-destructuring)
14. [Spread & Rest Operator](#14-spread--rest-operator)
15. [String](#15-string)
16. [Numbers & Math](#16-numbers--math)
17. [Date](#17-date)
18. [JSON](#18-json)
19. [Error Handling](#19-error-handling)
20. [Modules](#20-modules)
21. [Callback](#21-callback)
22. [Synchronous vs Asynchronous](#22-synchronous-vs-asynchronous)
23. [Promise](#23-promise)
24. [async / await](#24-async--await)
25. [Promise nâng cao](#25-promise-nâng-cao)
26. [Event Loop](#26-event-loop)
27. [Closure](#27-closure)
28. [`this`](#28-this)
29. [Prototype & Prototype Chain](#29-prototype--prototype-chain)
30. [Classes & OOP](#30-classes--oop)
31. [Map & Set](#31-map--set)
32. [DOM Manipulation](#32-dom-manipulation)
33. [Events](#33-events)
34. [Browser Storage](#34-browser-storage)
35. [HTTP & API](#35-http--api)
36. [Fetch API](#36-fetch-api)
37. [jQuery](#37-jquery)
38. [Modern JavaScript / ES6+](#38-modern-javascript--es6)
39. [JavaScript Debugging](#39-javascript-debugging)
40. [JavaScript Performance & Best Practices](#40-javascript-performance--best-practices)

---

# 1. JavaScript là gì & cách JavaScript chạy

## 1.1 JavaScript là gì?

JavaScript là một programming language được sử dụng rất phổ biến để xây dựng Web Application.

JavaScript có thể chạy trong:

* Browser
* Node.js
* Deno
* Bun
* Một số runtime khác

Trong Web Development:

```text
HTML
↓
Structure

CSS
↓
Presentation

JavaScript
↓
Behavior / Logic
```

Ví dụ:

```html
<button id="button">
    Click me
</button>

<script>
    document
        .getElementById("button")
        .addEventListener("click", function () {
            alert("Hello Huy!");
        });
</script>
```

HTML tạo button.

JavaScript tạo behavior khi user click.

---

## 1.2 JavaScript Engine

Browser có JavaScript Engine để thực thi JavaScript.

Ví dụ:

* Chrome → V8
* Firefox → SpiderMonkey
* Safari → JavaScriptCore

Có thể hình dung:

```text
JavaScript Code
      ↓
JavaScript Engine
      ↓
Machine Code / Execution
      ↓
Result
```

---

## 1.3 JavaScript là interpreted hay compiled?

Câu hỏi này thường xuất hiện trong interview.

JavaScript hiện đại không đơn giản chỉ là "interpreted language".

Các engine hiện đại sử dụng:

* Parsing
* Compilation
* JIT compilation
* Optimization

Do đó câu trả lời tốt hơn là:

> JavaScript được thực thi bởi JavaScript engine và các engine hiện đại sử dụng nhiều kỹ thuật compilation/JIT để tối ưu hiệu năng.

---

## 1.4 JavaScript trong Browser

Browser cung cấp nhiều Web APIs cho JavaScript.

Ví dụ:

```javascript
setTimeout()
fetch()
document
localStorage
console
```

Một số API không phải bản thân JavaScript language mà được Browser cung cấp.

Ví dụ:

```javascript
document.querySelector("#title");
```

`document` đến từ Browser DOM API.

---

## 1.5 `defer` và `async`

HTML:

```html
<script src="app.js"></script>
```

Browser có thể block HTML parsing để load/execute script.

### defer

```html
<script src="app.js" defer></script>
```

Script được tải song song trong khi HTML được parse.

Sau khi HTML parse xong, script được execute.

Thường phù hợp cho application scripts cần DOM.

### async

```html
<script src="app.js" async></script>
```

Script tải song song và execute ngay khi tải xong.

Thứ tự execution giữa nhiều `async` scripts không được đảm bảo.

---

## Interview

### Câu hỏi

JavaScript engine là gì?

### Trả lời

JavaScript engine là môi trường thực thi JavaScript code. Ví dụ Chrome sử dụng V8. Engine parse, compile và execute JavaScript.

---

# 2. Variables & Data Types

## 2.1 `let`

```javascript
let name = "Huy";

name = "John";
```

`let` cho phép reassignment.

---

## 2.2 `const`

```javascript
const age = 25;
```

Không thể reassignment:

```javascript
const age = 25;

age = 30; // Error
```

Nhưng object được khai báo bằng `const` vẫn có thể thay đổi property:

```javascript
const user = {
    name: "Huy"
};

user.name = "John";
```

Điều này hợp lệ.

`const` ngăn thay đổi reference, không làm object immutable.

---

## 2.3 `var`

```javascript
var name = "Huy";
```

`var` có:

* Function scope
* Hoisting
* Có thể redeclare

Ví dụ:

```javascript
var name = "Huy";
var name = "John";
```

Code vẫn chạy.

Modern JavaScript nên ưu tiên:

```text
const
↓
let
↓
var chỉ dùng khi cần hiểu legacy code
```

---

# 2.4 Primitive Data Types

JavaScript có các primitive types:

```text
string
number
bigint
boolean
undefined
symbol
null
```

Ví dụ:

```javascript
const name = "Huy";
const age = 25;
const active = true;
const value = null;
let data;
```

---

# 2.5 Object

Object không phải primitive.

```javascript
const user = {
    name: "Huy",
    age: 25
};
```

Các loại object:

* Object
* Array
* Function
* Date
* Map
* Set
* RegExp

---

# 2.6 typeof

```javascript
typeof "Huy";
// string

typeof 100;
// number

typeof true;
// boolean

typeof undefined;
// undefined

typeof {};
// object

typeof [];
// object
```

Một điểm đặc biệt:

```javascript
typeof null;
```

Kết quả:

```text
"object"
```

Đây là behavior lịch sử của JavaScript.

---

# 2.7 Mutable vs Immutable

Primitive:

```javascript
let name = "Huy";
```

String immutable.

Object:

```javascript
const user = {
    name: "Huy"
};

user.name = "John";
```

Object mutable.

---

# 2.8 Interview

### `let`, `const`, `var` khác nhau như thế nào?

|           | var      | let          | const        |
| --------- | -------- | ------------ | ------------ |
| Scope     | Function | Block        | Block        |
| Reassign  | Có       | Có           | Không        |
| Redeclare | Có       | Không        | Không        |
| Hoisting  | Có       | Có nhưng TDZ | Có nhưng TDZ |

---

# 3. Operators

## 3.1 Arithmetic

```javascript
10 + 5
10 - 5
10 * 5
10 / 5
10 % 3
10 ** 2
```

---

## 3.2 Comparison

```javascript
5 > 3
5 < 3
5 >= 5
5 <= 5
```

---

## 3.3 Equality

### Loose equality

```javascript
5 == "5";
```

Kết quả:

```text
true
```

JavaScript thực hiện type coercion.

### Strict equality

```javascript
5 === "5";
```

Kết quả:

```text
false
```

Vì:

```text
number !== string
```

Trong modern JavaScript nên ưu tiên:

```javascript
===
!==
```

---

# 3.4 Logical Operators

```javascript
&&
||
!
```

Ví dụ:

```javascript
const age = 25;

if (age >= 18 && age <= 60) {
    console.log("Adult");
}
```

---

# 3.5 Nullish Coalescing

```javascript
const name = null;

const result = name ?? "Unknown";
```

Result:

```text
Unknown
```

`??` chỉ fallback khi:

```text
null
undefined
```

Khác với `||`.

```javascript
const age = 0;

console.log(age || 18);
// 18

console.log(age ?? 18);
// 0
```

---

# 3.6 Optional Chaining

```javascript
const user = {};

console.log(user.address?.city);
```

Thay vì:

```javascript
user.address.city
```

có thể gây error nếu `address` không tồn tại.

---

# 3.7 Ternary Operator

```javascript
const age = 20;

const result = age >= 18
    ? "Adult"
    : "Minor";
```

---

# 4. Type Conversion & Coercion

## 4.1 String → Number

```javascript
Number("100");
```

Result:

```text
100
```

---

## 4.2 Number → String

```javascript
String(100);
```

Result:

```text
"100"
```

---

## 4.3 Boolean Conversion

```javascript
Boolean(1);
// true

Boolean(0);
// false
```

---

# 4.4 Truthy / Falsy

Falsy values quan trọng:

```text
false
0
-0
0n
""
null
undefined
NaN
```

Ví dụ:

```javascript
if ("Huy") {
    console.log("true");
}
```

String không rỗng là truthy.

---

# 4.5 Type Coercion

Ví dụ:

```javascript
"5" + 2
```

Result:

```text
"52"
```

Vì `+` với string có thể thực hiện string concatenation.

Trong khi:

```javascript
"5" - 2
```

Result:

```text
3
```

JavaScript convert `"5"` thành number.

---

# 4.6 Interview

Đoán output:

```javascript
console.log("5" + 2);
console.log("5" - 2);
console.log(5 == "5");
console.log(5 === "5");
```

Answer:

```text
52
3
true
false
```

---

# 5. Control Flow

## 5.1 if / else

```javascript
const age = 20;

if (age >= 18) {
    console.log("Adult");
} else {
    console.log("Minor");
}
```

---

# 5.2 switch

```javascript
const role = "ADMIN";

switch (role) {

    case "ADMIN":
        console.log("Administrator");
        break;

    case "USER":
        console.log("User");
        break;

    default:
        console.log("Unknown");
}
```

---

# 5.3 for

```javascript
for (let i = 0; i < 5; i++) {
    console.log(i);
}
```

---

# 5.4 while

```javascript
let i = 0;

while (i < 5) {
    console.log(i);
    i++;
}
```

---

# 5.5 do while

```javascript
let i = 0;

do {
    console.log(i);
    i++;
} while (i < 5);
```

---

# 5.6 break

```javascript
for (let i = 0; i < 10; i++) {

    if (i === 5) {
        break;
    }

    console.log(i);
}
```

---

# 5.7 continue

```javascript
for (let i = 0; i < 5; i++) {

    if (i === 2) {
        continue;
    }

    console.log(i);
}
```

---

# 6. Functions

## 6.1 Function Declaration

```javascript
function add(a, b) {
    return a + b;
}

console.log(add(2, 3));
```

---

# 6.2 Function Expression

```javascript
const add = function(a, b) {
    return a + b;
};
```

---

# 6.3 Arrow Function

```javascript
const add = (a, b) => {
    return a + b;
};
```

Có thể viết ngắn:

```javascript
const add = (a, b) => a + b;
```

---

# 6.4 Default Parameters

```javascript
function greet(name = "Guest") {
    console.log(`Hello ${name}`);
}

greet();
```

Result:

```text
Hello Guest
```

---

# 6.5 Rest Parameter

```javascript
function sum(...numbers) {

    return numbers.reduce(
        (total, number) => total + number,
        0
    );

}

console.log(sum(1, 2, 3, 4));
```

---

# 6.6 Callback Function

```javascript
function processUser(name, callback) {

    console.log(`Processing ${name}`);

    callback();
}

processUser("Huy", function() {
    console.log("Done");
});
```

---

# 6.7 Higher-Order Function

Function nhận function:

```javascript
function process(callback) {
    callback();
}
```

hoặc trả về function:

```javascript
function createGreeting() {

    return function() {
        console.log("Hello");
    };

}
```

---

# 7. Scope

Scope xác định nơi variable có thể được truy cập.

---

# 7.1 Global Scope

```javascript
const name = "Huy";

function test() {
    console.log(name);
}
```

Function có thể access global variable.

---

# 7.2 Function Scope

```javascript
function test() {

    const name = "Huy";

}

console.log(name);
```

Error vì `name` chỉ tồn tại trong function.

---

# 7.3 Block Scope

`let` và `const` có block scope.

```javascript
if (true) {

    let name = "Huy";

}

console.log(name);
```

Error.

---

# 7.4 Scope Chain

```javascript
const a = 10;

function outer() {

    const b = 20;

    function inner() {

        const c = 30;

        console.log(a);
        console.log(b);
        console.log(c);
    }

    inner();
}
```

`inner()` có thể truy cập:

```text
c
b
a
```

JavaScript tìm variable từ scope hiện tại ra outer scope.

---

# 8. Hoisting

Hoisting là behavior trong đó declarations được xử lý trước khi execution của code bắt đầu.

---

# 8.1 var

```javascript
console.log(name);

var name = "Huy";
```

Kết quả:

```text
undefined
```

Có thể hình dung:

```javascript
var name;

console.log(name);

name = "Huy";
```

---

# 8.2 let / const

```javascript
console.log(name);

let name = "Huy";
```

Error:

```text
ReferenceError
```

Do Temporal Dead Zone.

---

# 8.3 Function Hoisting

```javascript
sayHello();

function sayHello() {
    console.log("Hello");
}
```

Code chạy được.

---

# 8.4 Function Expression

```javascript
sayHello();

const sayHello = function() {
    console.log("Hello");
};
```

Không chạy được.

---

# 8.5 Interview

### Temporal Dead Zone là gì?

Khoảng thời gian từ khi block scope bắt đầu cho đến khi variable `let`/`const` được initialized.

Trong khoảng thời gian này, truy cập variable sẽ gây `ReferenceError`.

---

# 9. Arrays

## 9.1 Tạo Array

```javascript
const numbers = [1, 2, 3, 4];
```

---

# 9.2 Access

```javascript
console.log(numbers[0]);
```

Result:

```text
1
```

---

# 9.3 Update

```javascript
numbers[0] = 100;
```

---

# 9.4 push

```javascript
numbers.push(5);
```

---

# 9.5 pop

```javascript
numbers.pop();
```

---

# 9.6 shift

```javascript
numbers.shift();
```

Xóa phần tử đầu.

---

# 9.7 unshift

```javascript
numbers.unshift(0);
```

Thêm phần tử đầu.

---

# 9.8 slice

```javascript
const numbers = [1, 2, 3, 4, 5];

const result = numbers.slice(1, 3);
```

Result:

```javascript
[2, 3]
```

`slice()` không thay đổi array gốc.

---

# 9.9 splice

```javascript
const numbers = [1, 2, 3, 4];

numbers.splice(1, 2);
```

Result:

```javascript
[1, 4]
```

`splice()` thay đổi array gốc.

---

# 9.10 includes

```javascript
const users = ["Huy", "John"];

users.includes("Huy");
```

Result:

```text
true
```

---

# 9.11 find

```javascript
const users = [
    { id: 1, name: "Huy" },
    { id: 2, name: "John" }
];

const user = users.find(
    user => user.id === 2
);
```

---

# 10. Array Methods

Đây là một trong những phần **quan trọng nhất của JavaScript interview**.

---

# 10.1 forEach

```javascript
const numbers = [1, 2, 3];

numbers.forEach(number => {
    console.log(number);
});
```

Dùng để iterate.

`forEach()` không tạo array mới.

---

# 10.2 map

```javascript
const numbers = [1, 2, 3];

const result = numbers.map(
    number => number * 2
);
```

Result:

```javascript
[2, 4, 6]
```

`map()` tạo array mới.

---

# 10.3 filter

```javascript
const numbers = [1, 2, 3, 4, 5];

const result = numbers.filter(
    number => number % 2 === 0
);
```

Result:

```javascript
[2, 4]
```

---

# 10.4 find

```javascript
const users = [
    { id: 1, name: "Huy" },
    { id: 2, name: "John" }
];

const user = users.find(
    user => user.id === 2
);
```

Result:

```javascript
{
    id: 2,
    name: "John"
}
```

---

# 10.5 some

Kiểm tra ít nhất một phần tử thỏa điều kiện.

```javascript
const numbers = [1, 3, 5, 6];

numbers.some(
    number => number % 2 === 0
);
```

Result:

```text
true
```

---

# 10.6 every

Kiểm tra tất cả phần tử.

```javascript
const numbers = [2, 4, 6];

numbers.every(
    number => number % 2 === 0
);
```

Result:

```text
true
```

---

# 10.7 reduce

Một trong những method quan trọng nhất.

```javascript
const numbers = [1, 2, 3, 4];

const sum = numbers.reduce(
    (total, number) => total + number,
    0
);
```

Result:

```text
10
```

---

# 10.8 sort

```javascript
const numbers = [10, 2, 5, 1];

numbers.sort(
    (a, b) => a - b
);
```

Result:

```javascript
[1, 2, 5, 10]
```

Lưu ý:

```javascript
[10, 2, 5].sort();
```

có thể cho kết quả không như mong đợi vì mặc định sort theo string representation.

---

# 10.9 Method Chaining

```javascript
const result = users
    .filter(user => user.age >= 18)
    .map(user => user.name);
```

Flow:

```text
users
 ↓
filter
 ↓
map
 ↓
result
```

Đây là pattern xuất hiện rất nhiều trong React.

---

# 11. Objects

## 11.1 Object

```javascript
const user = {
    name: "Huy",
    age: 25,
    email: "huy@example.com"
};
```

---

# 11.2 Access Property

Dot notation:

```javascript
user.name;
```

Bracket notation:

```javascript
user["name"];
```

---

# 11.3 Dynamic Property

```javascript
const property = "name";

console.log(user[property]);
```

---

# 11.4 Add Property

```javascript
user.phone = "0393763427";
```

---

# 11.5 Delete Property

```javascript
delete user.phone;
```

---

# 11.6 Nested Object

```javascript
const user = {
    name: "Huy",

    address: {
        city: "HCMC",
        country: "Vietnam"
    }
};
```

Access:

```javascript
user.address.city;
```

---

# 11.7 Object Method

```javascript
const user = {

    name: "Huy",

    sayHello() {
        console.log("Hello");
    }

};

user.sayHello();
```

---

# 12. Object Methods

## 12.1 Object.keys

```javascript
const user = {
    name: "Huy",
    age: 25
};

Object.keys(user);
```

Result:

```javascript
["name", "age"]
```

---

# 12.2 Object.values

```javascript
Object.values(user);
```

Result:

```javascript
["Huy", 25]
```

---

# 12.3 Object.entries

```javascript
Object.entries(user);
```

Result:

```javascript
[
    ["name", "Huy"],
    ["age", 25]
]
```

---

# 12.4 Object.assign

```javascript
const target = {};

Object.assign(
    target,
    { name: "Huy" }
);
```

---

# 12.5 Spread Object

Modern JavaScript thường sử dụng:

```javascript
const newUser = {
    ...user,
    age: 26
};
```

Điều này tạo object mới.

---

# 13. Destructuring

## 13.1 Object Destructuring

```javascript
const user = {
    name: "Huy",
    age: 25
};

const { name, age } = user;
```

---

# 13.2 Rename

```javascript
const {
    name: userName
} = user;
```

---

# 13.3 Default Value

```javascript
const {
    role = "USER"
} = user;
```

---

# 13.4 Array Destructuring

```javascript
const numbers = [10, 20];

const [a, b] = numbers;
```

---

# 13.5 Function Parameter Destructuring

```javascript
function printUser({ name, age }) {

    console.log(name);
    console.log(age);

}
```

---

# 14. Spread & Rest Operator

## 14.1 Array Spread

```javascript
const a = [1, 2];

const b = [...a, 3, 4];
```

Result:

```javascript
[1, 2, 3, 4]
```

---

# 14.2 Copy Array

```javascript
const copy = [...numbers];
```

Đây là shallow copy.

---

# 14.3 Object Spread

```javascript
const user = {
    name: "Huy",
    age: 25
};

const updatedUser = {
    ...user,
    age: 26
};
```

---

# 14.4 Rest Parameter

```javascript
function sum(...numbers) {

    return numbers.reduce(
        (sum, n) => sum + n,
        0
    );

}
```

Ở đây `...numbers` gom các arguments thành array.

---

# 14.5 Spread vs Rest

Cùng syntax:

```text
...
```

Nhưng behavior phụ thuộc context.

Spread:

```javascript
const result = [...numbers];
```

→ unpack.

Rest:

```javascript
function test(...numbers) {}
```

→ collect.

---

# 15. String

## 15.1 Template Literal

```javascript
const name = "Huy";

const message = `Hello ${name}`;
```

---

# 15.2 includes

```javascript
"Hello Huy".includes("Huy");
```

Result:

```text
true
```

---

# 15.3 startsWith

```javascript
"Hello".startsWith("He");
```

---

# 15.4 endsWith

```javascript
"Hello".endsWith("lo");
```

---

# 15.5 split

```javascript
const result = "JavaScript React".split(" ");
```

Result:

```javascript
["JavaScript", "React"]
```

---

# 15.6 trim

```javascript
const value = "   Huy   ";

value.trim();
```

Result:

```text
"Huy"
```

---

# 15.7 replace

```javascript
const result =
    "Hello World".replace("World", "Huy");
```

---

# 15.8 toLowerCase

```javascript
"Huy".toLowerCase();
```

---

# 15.9 toUpperCase

```javascript
"huy".toUpperCase();
```

---

# 16. Numbers & Math

## 16.1 Number

```javascript
Number("123");
```

---

# 16.2 parseInt

```javascript
parseInt("123px");
```

Result:

```text
123
```

---

# 16.3 parseFloat

```javascript
parseFloat("10.5");
```

Result:

```text
10.5
```

---

# 16.4 Number.isNaN

```javascript
Number.isNaN(NaN);
```

Result:

```text
true
```

---

# 16.5 Math.round

```javascript
Math.round(4.6);
```

Result:

```text
5
```

---

# 16.6 Math.floor

```javascript
Math.floor(4.9);
```

Result:

```text
4
```

---

# 16.7 Math.ceil

```javascript
Math.ceil(4.1);
```

Result:

```text
5
```

---

# 16.8 Math.random

```javascript
Math.random();
```

Sinh số từ:

```text
0 <= value < 1
```

---

# 17. Date

## 17.1 Current Date

```javascript
const now = new Date();
```

---

# 17.2 Get Year

```javascript
now.getFullYear();
```

---

# 17.3 Get Month

```javascript
now.getMonth();
```

Lưu ý:

```text
January = 0
February = 1
...
December = 11
```

---

# 17.4 Timestamp

```javascript
Date.now();
```

---

# 17.5 ISO String

```javascript
new Date().toISOString();
```

Ví dụ:

```text
2026-09-04T10:00:00.000Z
```

---

# 17.6 Lưu ý khi làm việc với Date

Date và timezone là một chủ đề dễ gây bug.

Khi làm application thực tế cần phân biệt:

```text
Local Time
UTC
Timezone
Timestamp
ISO 8601
```

Frontend và backend nên thống nhất cách serialize/deserialize thời gian.

---

# 18. JSON

JSON:

```text
JavaScript Object Notation
```

Được sử dụng rất phổ biến để trao đổi dữ liệu giữa frontend và backend.

---

# 18.1 JSON Object

```json
{
    "name": "Huy",
    "age": 25
}
```

---

# 18.2 JSON Array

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

# 18.3 JSON.stringify

Object:

```javascript
const user = {
    name: "Huy",
    age: 25
};
```

Convert:

```javascript
const json = JSON.stringify(user);
```

---

# 18.4 JSON.parse

```javascript
const json = '{"name":"Huy"}';

const user = JSON.parse(json);
```

---

# 18.5 Object vs JSON

JavaScript Object:

```javascript
const user = {
    name: "Huy"
};
```

JSON:

```json
{
    "name": "Huy"
}
```

JSON là data format/string representation.

---

# 19. Error Handling

## 19.1 try/catch

```javascript
try {

    const result = JSON.parse("invalid");

} catch (error) {

    console.error(error);

}
```

---

# 19.2 finally

```javascript
try {

    console.log("Try");

} catch (error) {

    console.log("Error");

} finally {

    console.log("Always");

}
```

---

# 19.3 throw

```javascript
function divide(a, b) {

    if (b === 0) {
        throw new Error(
            "Cannot divide by zero"
        );
    }

    return a / b;
}
```

---

# 19.4 Custom Error

```javascript
class ValidationError extends Error {

    constructor(message) {
        super(message);
        this.name = "ValidationError";
    }

}
```

---

# 19.5 Error Handling trong Application

Ví dụ:

```javascript
async function loadUser() {

    try {

        const response =
            await fetch("/users/1");

        if (!response.ok) {
            throw new Error(
                `HTTP ${response.status}`
            );
        }

        return await response.json();

    } catch (error) {

        console.error(
            "Failed to load user:",
            error
        );

    }

}
```

---

# 20. Modules

JavaScript module giúp chia code thành nhiều file.

---

# 20.1 Named Export

`math.js`

```javascript
export function add(a, b) {
    return a + b;
}

export function subtract(a, b) {
    return a - b;
}
```

Import:

```javascript
import {
    add,
    subtract
} from "./math.js";
```

---

# 20.2 Default Export

```javascript
export default function add(a, b) {
    return a + b;
}
```

Import:

```javascript
import add from "./math.js";
```

---

# 20.3 Named vs Default Export

Named:

```javascript
export { add };
```

Import:

```javascript
import { add } from "./math.js";
```

Default:

```javascript
export default add;
```

Import:

```javascript
import add from "./math.js";
```

---

# 20.4 Browser Module

HTML:

```html
<script
    type="module"
    src="app.js">
</script>
```

---

# 21. Callback

Callback là function được truyền vào function khác để được gọi sau đó.

---

# 21.1 Basic Callback

```javascript
function process(callback) {

    console.log("Processing");

    callback();

}

process(function() {
    console.log("Done");
});
```

---

# 21.2 Callback trong Array

```javascript
const numbers = [1, 2, 3];

numbers.map(function(number) {
    return number * 2;
});
```

Function truyền vào `map()` là callback.

---

# 21.3 Callback Hell

Code asynchronous lồng nhau:

```javascript
getUser(function(user) {

    getOrders(user.id, function(orders) {

        getProducts(orders, function(products) {

            console.log(products);

        });

    });

});
```

Có thể trở nên khó đọc.

Promise và async/await giúp giải quyết vấn đề này.

---

# 22. Synchronous vs Asynchronous

## 22.1 Synchronous

Code chạy tuần tự.

```javascript
console.log("A");
console.log("B");
console.log("C");
```

Output:

```text
A
B
C
```

---

# 22.2 Asynchronous

Một operation có thể hoàn thành sau.

```javascript
console.log("A");

setTimeout(() => {
    console.log("B");
}, 1000);

console.log("C");
```

Output:

```text
A
C
B
```

---

# 22.3 Blocking vs Non-blocking

Synchronous operation có thể block execution.

Asynchronous API cho phép application tiếp tục xử lý các công việc khác trong khi chờ operation hoàn thành.

---

# 22.4 Web APIs

Browser cung cấp:

```javascript
setTimeout()
fetch()
DOM events
```

JavaScript engine phối hợp với runtime để xử lý asynchronous work.

---

# 23. Promise

Promise đại diện cho kết quả của một asynchronous operation.

Promise có các trạng thái:

```text
pending
fulfilled
rejected
```

---

# 23.1 Tạo Promise

```javascript
const promise = new Promise(
    (resolve, reject) => {

        const success = true;

        if (success) {
            resolve("Success");
        } else {
            reject("Failed");
        }

    }
);
```

---

# 23.2 then

```javascript
promise.then(result => {
    console.log(result);
});
```

---

# 23.3 catch

```javascript
promise.catch(error => {
    console.error(error);
});
```

---

# 23.4 finally

```javascript
promise.finally(() => {
    console.log("Finished");
});
```

---

# 23.5 Promise Chaining

```javascript
fetch("/users")
    .then(response => response.json())
    .then(users => {
        return users.filter(
            user => user.active
        );
    })
    .then(activeUsers => {
        console.log(activeUsers);
    })
    .catch(error => {
        console.error(error);
    });
```

---

# 24. async / await

`async/await` là syntax giúp viết Promise-based asynchronous code dễ đọc hơn.

---

# 24.1 async

```javascript
async function test() {

    return "Hello";

}
```

Một `async function` luôn return Promise.

---

# 24.2 await

```javascript
async function test() {

    const result = await promise;

    console.log(result);

}
```

---

# 24.3 Fetch

```javascript
async function loadCustomers() {

    const response =
        await fetch("/customers");

    const customers =
        await response.json();

    console.log(customers);

}
```

---

# 24.4 Error Handling

```javascript
async function loadCustomers() {

    try {

        const response =
            await fetch("/customers");

        if (!response.ok) {
            throw new Error(
                `HTTP ${response.status}`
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

# 25. Promise nâng cao

## 25.1 Promise.all

Chạy nhiều Promise và chờ tất cả hoàn thành.

```javascript
const results = await Promise.all([
    fetch("/users"),
    fetch("/products")
]);
```

Nếu một Promise reject thì `Promise.all()` reject.

---

# 25.2 Sequential vs Parallel

Sequential:

```javascript
const users =
    await fetch("/users");

const products =
    await fetch("/products");
```

Request thứ hai chờ request thứ nhất.

Parallel:

```javascript
const [users, products] =
    await Promise.all([
        fetch("/users"),
        fetch("/products")
    ]);
```

Nếu hai request độc lập, parallel thường hiệu quả hơn.

---

# 25.3 Promise.allSettled

Chờ tất cả Promise hoàn thành dù fulfilled hay rejected.

```javascript
const results =
    await Promise.allSettled([
        fetch("/users"),
        fetch("/products")
    ]);
```

---

# 25.4 Promise.race

Promise đầu tiên settle sẽ quyết định kết quả.

```javascript
const result =
    await Promise.race([
        promise1,
        promise2
    ]);
```

---

# 25.5 Promise.any

Resolve khi Promise đầu tiên fulfilled.

```javascript
const result =
    await Promise.any([
        promise1,
        promise2,
        promise3
    ]);
```

Nếu tất cả reject thì Promise.any reject.

---

# 26. Event Loop

Đây là một trong những chủ đề **rất quan trọng trong JavaScript interview**.

---

# 26.1 Call Stack

JavaScript thực thi function thông qua Call Stack.

```javascript
function a() {
    b();
}

function b() {
    console.log("Hello");
}

a();
```

Flow:

```text
a()
 ↓
b()
 ↓
console.log()
```

---

# 26.2 Event Loop

Có thể hình dung:

```text
┌──────────────────┐
│    Call Stack    │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│   Web APIs       │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│ Callback Queue   │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│    Event Loop    │
└──────────────────┘
```

Thực tế còn có Microtask Queue.

---

# 26.3 Microtask Queue

Promise callbacks thường được đưa vào Microtask Queue.

Ví dụ:

```javascript
Promise.resolve().then(() => {
    console.log("Promise");
});
```

---

# 26.4 Macrotask

Ví dụ:

```javascript
setTimeout(() => {
    console.log("Timeout");
}, 0);
```

Callback của timer thuộc task queue/macrotask processing.

---

# 26.5 Interview Question

Code:

```javascript
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

Promise.resolve().then(() => {
    console.log("C");
});

console.log("D");
```

Output:

```text
A
D
C
B
```

Lý do:

```text
Synchronous code
↓
Microtasks
↓
Tasks
```

---

# 26.6 Vì sao Event Loop quan trọng?

React, browser event, Promise, Fetch, timers đều liên quan đến asynchronous execution.

Nếu hiểu Event Loop, bạn sẽ hiểu tốt hơn:

* Promise
* async/await
* API calls
* React state behavior
* Browser events
* setTimeout

---

# 27. Closure

Closure là một concept rất quan trọng trong JavaScript.

Một function có thể "nhớ" variables từ lexical scope nơi function được tạo.

---

# 27.1 Basic Example

```javascript
function counter() {

    let count = 0;

    return function() {

        count++;

        return count;
    };
}

const increment = counter();

console.log(increment());
console.log(increment());
console.log(increment());
```

Output:

```text
1
2
3
```

Function bên trong vẫn truy cập được `count` dù `counter()` đã return.

---

# 27.2 Practical Use

Closure có thể được sử dụng để tạo private state.

```javascript
function createCounter() {

    let count = 0;

    return {

        increment() {
            count++;
        },

        getCount() {
            return count;
        }

    };

}
```

---

# 27.3 Closure trong Loop

Một interview question kinh điển:

```javascript
for (var i = 0; i < 3; i++) {

    setTimeout(() => {
        console.log(i);
    }, 100);

}
```

Output:

```text
3
3
3
```

Vì `var` có function scope.

Nếu dùng:

```javascript
for (let i = 0; i < 3; i++) {

    setTimeout(() => {
        console.log(i);
    }, 100);

}
```

Output:

```text
0
1
2
```

`let` tạo binding theo từng iteration.

---

# 28. `this`

`this` là một trong những chủ đề khó nhưng rất quan trọng.

Giá trị của `this` phụ thuộc vào cách function được gọi.

---

# 28.1 Object Method

```javascript
const user = {

    name: "Huy",

    sayHello() {
        console.log(this.name);
    }

};

user.sayHello();
```

Output:

```text
Huy
```

---

# 28.2 Regular Function

```javascript
function test() {
    console.log(this);
}
```

Behavior phụ thuộc execution mode và environment.

Trong strict mode, `this` của standalone regular function là `undefined`.

---

# 28.3 Arrow Function

Arrow function không có `this` riêng.

```javascript
const user = {

    name: "Huy",

    sayHello: () => {
        console.log(this.name);
    }

};
```

Không nên sử dụng arrow function làm object method nếu bạn cần `this` trỏ tới object.

---

# 28.4 bind

```javascript
const user = {
    name: "Huy"
};

function sayHello() {
    console.log(this.name);
}

const bound =
    sayHello.bind(user);

bound();
```

---

# 28.5 call

```javascript
sayHello.call(user);
```

Gọi function ngay với `this` được chỉ định.

---

# 28.6 apply

```javascript
sayHello.apply(user);
```

Tương tự `call()` nhưng arguments được truyền dưới dạng array-like.

---

# 28.7 Interview

### Arrow function khác regular function ở điểm nào?

Một điểm quan trọng:

> Arrow function không có `this` riêng mà sử dụng lexical `this` từ scope bên ngoài.

Ngoài ra arrow function không có `arguments` riêng và không thể dùng với `new`.

---

# 29. Prototype & Prototype Chain

JavaScript sử dụng prototype-based inheritance.

---

# 29.1 Prototype

Object có thể kế thừa properties/methods từ prototype của nó.

Ví dụ:

```javascript
const user = {
    name: "Huy"
};
```

Object có prototype chain.

---

# 29.2 Prototype Chain

Khi truy cập:

```javascript
user.toString();
```

JavaScript tìm:

```text
user
 ↓
user prototype
 ↓
Object.prototype
 ↓
null
```

---

# 29.3 Constructor Function

Legacy JavaScript:

```javascript
function User(name) {
    this.name = name;
}

User.prototype.sayHello = function() {
    console.log(`Hello ${this.name}`);
};

const user =
    new User("Huy");
```

---

# 29.4 `prototype` vs `__proto__`

Đây là hai khái niệm dễ nhầm.

`prototype` thường được thấy trên constructor functions/classes.

`__proto__` là legacy accessor liên quan đến internal prototype của object.

Trong code modern, không nên dùng `__proto__` để thao tác prototype nếu không cần.

---

# 29.5 Interview

### JavaScript có inheritance không?

Có.

JavaScript sử dụng prototype-based inheritance.

`class` trong JavaScript cung cấp syntax hiện đại dễ sử dụng hơn cho prototype-based model.

---

# 30. Classes & OOP

## 30.1 Class

```javascript
class User {

    constructor(name) {
        this.name = name;
    }

    sayHello() {
        console.log(
            `Hello ${this.name}`
        );
    }

}
```

---

# 30.2 Instance

```javascript
const user =
    new User("Huy");

user.sayHello();
```

---

# 30.3 Inheritance

```javascript
class Admin extends User {

    constructor(name, role) {

        super(name);

        this.role = role;
    }

}
```

---

# 30.4 super

```javascript
super(name);
```

Gọi constructor của parent class.

---

# 30.5 Method

```javascript
class User {

    sayHello() {
        console.log("Hello");
    }

}
```

---

# 30.6 Class và Prototype

```javascript
class User {

    sayHello() {
        console.log("Hello");
    }

}
```

Method `sayHello` được đặt trên prototype của instances thay vì tạo một bản copy method riêng cho mỗi object.

---

# 31. Map & Set

## 31.1 Set

Set lưu các giá trị unique.

```javascript
const numbers =
    new Set([1, 2, 2, 3]);

console.log(numbers);
```

Conceptually:

```text
1
2
3
```

---

# 31.2 Add

```javascript
const set = new Set();

set.add("Huy");
set.add("John");
```

---

# 31.3 Has

```javascript
set.has("Huy");
```

---

# 31.4 Delete

```javascript
set.delete("Huy");
```

---

# 31.5 Map

Map lưu key-value.

```javascript
const users = new Map();

users.set(
    1,
    "Huy"
);

users.set(
    2,
    "John"
);
```

---

# 31.6 Get

```javascript
users.get(1);
```

---

# 31.7 Map vs Object

Object:

```javascript
const user = {
    name: "Huy"
};
```

Map:

```javascript
const users = new Map();

users.set(
    "user1",
    "Huy"
);
```

Map phù hợp khi:

* Key không nhất thiết là string.
* Cần API rõ ràng cho key-value collection.
* Cần quản lý collection động.

---

# 31.8 WeakMap / WeakSet

Đây là phần nên biết ở mức awareness.

WeakMap và WeakSet giữ weak references tới object và có behavior khác Map/Set liên quan đến garbage collection.

Không cần ưu tiên nếu mới học JavaScript.

---

# 32. DOM Manipulation

DOM:

```text
Document Object Model
```

Browser tạo DOM tree từ HTML.

---

# 32.1 getElementById

```javascript
const title =
    document.getElementById("title");
```

---

# 32.2 querySelector

```javascript
const title =
    document.querySelector("#title");
```

---

# 32.3 querySelectorAll

```javascript
const items =
    document.querySelectorAll(".item");
```

---

# 32.4 textContent

```javascript
element.textContent =
    "Hello Huy";
```

---

# 32.5 innerHTML

```javascript
element.innerHTML =
    "<strong>Hello</strong>";
```

Cẩn thận khi dữ liệu đến từ user.

---

# 32.6 Attribute

```javascript
element.setAttribute(
    "data-id",
    "123"
);
```

---

# 32.7 classList

```javascript
element.classList.add("active");

element.classList.remove("active");

element.classList.toggle("active");
```

---

# 32.8 createElement

```javascript
const p =
    document.createElement("p");

p.textContent = "Hello";

document.body.appendChild(p);
```

---

# 32.9 remove

```javascript
element.remove();
```

---

# 32.10 DOM Rendering

Ví dụ render list:

```javascript
const users = [
    {
        name: "Huy"
    },
    {
        name: "John"
    }
];

const list =
    document.querySelector("#users");

users.forEach(user => {

    const li =
        document.createElement("li");

    li.textContent = user.name;

    list.appendChild(li);

});
```

---

# 33. Events

## 33.1 click

```javascript
button.addEventListener(
    "click",
    () => {
        console.log("Clicked");
    }
);
```

---

# 33.2 input

```javascript
input.addEventListener(
    "input",
    event => {
        console.log(event.target.value);
    }
);
```

---

# 33.3 change

```javascript
select.addEventListener(
    "change",
    event => {
        console.log(event.target.value);
    }
);
```

---

# 33.4 submit

```javascript
form.addEventListener(
    "submit",
    event => {

        event.preventDefault();

        console.log("Submitted");
    }
);
```

---

# 33.5 Keyboard Event

```javascript
input.addEventListener(
    "keydown",
    event => {

        console.log(event.key);

    }
);
```

---

# 33.6 Event Object

```javascript
button.addEventListener(
    "click",
    event => {

        console.log(event.target);

    }
);
```

---

# 33.7 preventDefault

```javascript
form.addEventListener(
    "submit",
    event => {

        event.preventDefault();

    }
);
```

Ngăn default browser behavior.

---

# 33.8 Event Bubbling

HTML:

```html
<div id="parent">

    <button id="child">
        Click
    </button>

</div>
```

Nếu click button:

```text
button
 ↓
div
 ↓
body
 ↓
html
```

Event bubble lên ancestor.

---

# 33.9 Event Delegation

Thay vì gắn event cho hàng trăm button:

```javascript
buttons.forEach(button => {
    button.addEventListener(
        "click",
        handleClick
    );
});
```

Có thể gắn event cho parent:

```javascript
container.addEventListener(
    "click",
    event => {

        if (
            event.target.matches(".delete")
        ) {
            console.log("Delete");
        }

    }
);
```

Event delegation rất hữu ích với dynamic DOM.

---

# 34. Browser Storage

## 34.1 localStorage

Dữ liệu tồn tại qua browser sessions.

```javascript
localStorage.setItem(
    "username",
    "Huy"
);
```

Get:

```javascript
const name =
    localStorage.getItem("username");
```

Remove:

```javascript
localStorage.removeItem(
    "username"
);
```

Clear:

```javascript
localStorage.clear();
```

---

# 34.2 sessionStorage

Tương tự localStorage nhưng dữ liệu gắn với session của tab/window.

```javascript
sessionStorage.setItem(
    "username",
    "Huy"
);
```

---

# 34.3 Lưu Object

Storage lưu string.

Không thể:

```javascript
localStorage.setItem(
    "user",
    user
);
```

theo cách mong muốn cho object serialization.

Nên:

```javascript
localStorage.setItem(
    "user",
    JSON.stringify(user)
);
```

Get:

```javascript
const user =
    JSON.parse(
        localStorage.getItem("user")
    );
```

---

# 34.4 Cookie

Cookie thường được sử dụng cho:

* Session
* Authentication-related state
* Server-managed state

Cookie có thể được gửi tự động trong HTTP request tùy cấu hình.

Một số security attributes quan trọng:

```text
HttpOnly
Secure
SameSite
```

---

# 34.5 localStorage vs sessionStorage vs Cookie

| Feature                  | localStorage    | sessionStorage   | Cookie            |
| ------------------------ | --------------- | ---------------- | ----------------- |
| Capacity                 | Lớn hơn cookie  | Lớn hơn cookie   | Nhỏ               |
| Gửi tự động HTTP request | Không           | Không            | Có, tùy điều kiện |
| JavaScript access        | Có              | Có               | Có, trừ HttpOnly  |
| Persistence              | Dài hơn session | Theo tab/session | Theo expiry       |

---

# 35. HTTP & API

HTTP là protocol dùng cho client-server communication.

---

# 35.1 Request

Một HTTP request có:

```text
Method
URL
Headers
Body
```

Ví dụ:

```http
POST /customers HTTP/1.1
Content-Type: application/json
```

Body:

```json
{
    "name": "Huy",
    "phone": "0393763427"
}
```

---

# 35.2 Response

Response:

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
        "name": "Huy"
    }
]
```

---

# 35.3 HTTP Methods

```text
GET
POST
PUT
PATCH
DELETE
```

---

# 35.4 Status Codes

### 2xx

```text
200 OK
201 Created
204 No Content
```

### 4xx

```text
400 Bad Request
401 Unauthorized
403 Forbidden
404 Not Found
```

### 5xx

```text
500 Internal Server Error
502 Bad Gateway
503 Service Unavailable
```

---

# 35.5 REST API

Ví dụ:

```text
GET    /customers
GET    /customers/1
POST   /customers
PUT    /customers/1
PATCH  /customers/1
DELETE /customers/1
```

---

# 35.6 CORS

CORS:

```text
Cross-Origin Resource Sharing
```

Ví dụ:

```text
Frontend:
http://localhost:5500

Backend:
http://localhost:8080
```

Hai origin khác nhau.

Backend cần cung cấp CORS policy phù hợp để browser cho phép frontend truy cập.

---

# 35.7 Preflight

Một số cross-origin request có thể tạo:

```http
OPTIONS /customers
```

trước request chính.

Browser dùng preflight để kiểm tra server có cho phép request hay không.

---

# 36. Fetch API

## 36.1 GET

```javascript
fetch("/customers")
    .then(response => response.json())
    .then(data => {
        console.log(data);
    });
```

---

# 36.2 async/await

```javascript
async function loadCustomers() {

    const response =
        await fetch("/customers");

    const data =
        await response.json();

    console.log(data);

}
```

---

# 36.3 POST

```javascript
async function createCustomer() {

    const response =
        await fetch("/customers", {

            method: "POST",

            headers: {
                "Content-Type":
                    "application/json"
            },

            body: JSON.stringify({
                name: "Huy",
                phone: "0393763427"
            })

        });

    const data =
        await response.json();

    console.log(data);

}
```

---

# 36.4 Kiểm tra HTTP Error

Quan trọng:

```javascript
if (!response.ok) {

    throw new Error(
        `HTTP Error: ${response.status}`
    );

}
```

---

# 36.5 Complete Example

```javascript
async function loadCustomers() {

    try {

        const response =
            await fetch(
                "http://localhost:8080/customers"
            );

        if (!response.ok) {

            throw new Error(
                `HTTP ${response.status}`
            );

        }

        const customers =
            await response.json();

        renderCustomers(customers);

    } catch (error) {

        console.error(
            "Failed:",
            error
        );

    }

}
```

---

# 37. jQuery

jQuery là JavaScript library.

Nó không phải một programming language khác.

---

# 37.1 Selector

Vanilla JS:

```javascript
document.querySelector("#button");
```

jQuery:

```javascript
$("#button");
```

---

# 37.2 Event

Vanilla:

```javascript
button.addEventListener(
    "click",
    handler
);
```

jQuery:

```javascript
$("#button").click(handler);
```

---

# 37.3 DOM

jQuery:

```javascript
$("#title").text("Hello Huy");
```

HTML:

```javascript
$("#title").html(
    "<strong>Hello</strong>"
);
```

---

# 37.4 Class

```javascript
$("#box").addClass("active");

$("#box").removeClass("active");

$("#box").toggleClass("active");
```

---

# 37.5 AJAX

```javascript
$.ajax({

    url: "/customers",

    type: "GET",

    success: function(data) {

        console.log(data);

    },

    error: function(xhr) {

        console.error(xhr);

    }

});
```

---

# 37.6 jQuery vs Vanilla JavaScript

Vanilla:

```javascript
document
    .getElementById("title")
    .textContent = "Hello";
```

jQuery:

```javascript
$("#title").text("Hello");
```

Nên học:

```text
JavaScript
↓
DOM
↓
jQuery
```

Không nên học jQuery trước JavaScript.

---

# 38. Modern JavaScript / ES6+

Modern JavaScript rất quan trọng với React.

Các features cần nắm:

```text
let / const
Arrow Function
Template Literal
Destructuring
Spread
Rest
Default Parameters
Modules
Promise
async / await
Optional Chaining
Nullish Coalescing
Array Methods
Object Methods
Classes
Map
Set
```

---

# 38.1 Arrow Function

```javascript
const add =
    (a, b) => a + b;
```

---

# 38.2 Template Literal

```javascript
const name = "Huy";

const message =
    `Hello ${name}`;
```

---

# 38.3 Destructuring

```javascript
const {
    name,
    age
} = user;
```

---

# 38.4 Spread

```javascript
const newUser = {
    ...user,
    age: 26
};
```

---

# 38.5 Optional Chaining

```javascript
user.address?.city;
```

---

# 38.6 Nullish Coalescing

```javascript
const name =
    user.name ?? "Guest";
```

---

# 38.7 Modules

```javascript
import {
    getUsers
} from "./api.js";
```

---

# 38.8 Promise

```javascript
const result =
    await fetch("/users");
```

---

# 38.9 async/await

```javascript
async function load() {

    const response =
        await fetch("/users");

    return response.json();
}
```

---

# 39. JavaScript Debugging

Debugging là kỹ năng cực kỳ quan trọng khi làm việc thực tế.

---

# 39.1 console.log

```javascript
console.log(user);
```

---

# 39.2 console.error

```javascript
console.error(
    "Failed to load users"
);
```

---

# 39.3 console.table

```javascript
console.table(users);
```

Rất hữu ích khi debug array of objects.

---

# 39.4 debugger

```javascript
function calculate(a, b) {

    debugger;

    return a + b;
}
```

Browser sẽ pause tại dòng `debugger` khi DevTools đang mở.

---

# 39.5 Breakpoint

Trong Chrome DevTools:

```text
Sources
↓
Open JavaScript file
↓
Click line number
↓
Breakpoint
```

Sau đó browser sẽ pause khi execution đến dòng đó.

---

# 39.6 Step Over

Chạy dòng hiện tại và không đi sâu vào function call.

---

# 39.7 Step Into

Đi vào bên trong function được gọi.

---

# 39.8 Call Stack

Cho biết function nào đang gọi function nào.

Ví dụ:

```text
calculate()
 ↓
processOrder()
 ↓
submitOrder()
 ↓
apiCall()
```

---

# 39.9 Network Debugging

Khi API lỗi, kiểm tra:

```text
Request URL
Request Method
Status Code
Request Headers
Request Payload
Response Headers
Response Body
```

Ví dụ:

```text
GET /customers
→ 404
```

Có thể API URL sai.

Hoặc:

```text
POST /customers
→ 400
```

Có thể request body không hợp lệ.

---

# 39.10 Debugging Strategy

Khi gặp bug:

```text
1. Reproduce bug
        ↓
2. Check Console
        ↓
3. Check Network
        ↓
4. Check Request
        ↓
5. Check Response
        ↓
6. Add breakpoint
        ↓
7. Inspect variables
        ↓
8. Identify root cause
        ↓
9. Fix
        ↓
10. Test lại
```

---

# 40. JavaScript Performance & Best Practices

## 40.1 Không thao tác DOM quá nhiều

Không nên:

```javascript
for (...) {

    document.body.innerHTML += "...";

}
```

Thao tác DOM nhiều lần có thể không hiệu quả.

Có thể tạo một fragment/container rồi append một lần.

---

# 40.2 Event Delegation

Thay vì:

```javascript
buttons.forEach(button => {

    button.addEventListener(
        "click",
        handler
    );

});
```

Có thể:

```javascript
container.addEventListener(
    "click",
    event => {

        if (
            event.target.matches(".delete")
        ) {
            handler(event);
        }

    }
);
```

Đặc biệt hữu ích với dynamic elements.

---

# 40.3 Debounce

Debounce đảm bảo function chỉ chạy sau khi user ngừng trigger event trong một khoảng thời gian.

Ví dụ search:

```javascript
function debounce(
    callback,
    delay
) {

    let timer;

    return function(...args) {

        clearTimeout(timer);

        timer = setTimeout(() => {

            callback(...args);

        }, delay);

    };

}
```

Sử dụng:

```javascript
const search =
    debounce(
        value => {
            console.log(value);
        },
        500
    );
```

Phù hợp với:

```text
Search input
Autocomplete
Resize
```

---

# 40.4 Throttle

Throttle giới hạn function chỉ chạy tối đa một lần trong một khoảng thời gian.

Phù hợp với:

```text
Scroll
Mouse movement
Resize
```

---

# 40.5 Memory Leak

Một số nguyên nhân:

* Event listener không được remove.
* Timer không được clear.
* Reference không cần thiết vẫn được giữ.
* Subscription không được cleanup.

Ví dụ timer:

```javascript
const timer =
    setInterval(() => {
        console.log("Running");
    }, 1000);
```

Khi không cần:

```javascript
clearInterval(timer);
```

---

# 40.6 Immutability

Trong React, immutability đặc biệt quan trọng.

Không nên:

```javascript
user.name = "John";
```

trong những context cần giữ object cũ.

Thay vào đó:

```javascript
const updatedUser = {
    ...user,
    name: "John"
};
```

Tạo object mới.

---

# 40.7 Avoid Global Variables

Không nên:

```javascript
var user;
var data;
var result;
```

rải rác trong global scope.

Nên giới hạn scope:

```javascript
function process() {

    const user = ...;

}
```

---

# 40.8 const First

Một convention tốt:

```text
const
↓
Nếu cần reassignment → let
↓
Tránh var trong modern code
```

---

# 40.9 Không lạm dụng Array Methods

Code:

```javascript
users
    .filter(...)
    .map(...)
    .filter(...)
    .map(...)
    .filter(...);
```

có thể khó đọc và tạo nhiều intermediate arrays.

Không phải lúc nào cũng cần tối ưu premature, nhưng cần cân bằng readability và performance.

---

# 40.10 Clean Code

Bad:

```javascript
function x(a,b,c){
    ...
}
```

Better:

```javascript
function calculateOrderTotal(
    price,
    quantity,
    discount
) {
    ...
}
```

Tên biến/function nên mô tả rõ purpose.

---

# 41. Tổng hợp kiến thức JavaScript cần cho Interview

## Level 1 — Fundamental

Phải biết rất chắc:

```text
Variables
Data Types
Operators
Condition
Loop
Functions
Scope
Array
Object
String
JSON
```

---

# Level 2 — Modern JavaScript

```text
let / const
Arrow Function
Destructuring
Spread
Rest
Template Literal
Optional Chaining
Nullish Coalescing
Modules
```

---

# Level 3 — Functional JavaScript

```text
Callback
map
filter
find
reduce
some
every
forEach
Higher-order functions
```

---

# Level 4 — Async JavaScript

```text
Synchronous
Asynchronous
Callback
Promise
async/await
Promise.all
Promise.allSettled
Promise.race
Promise.any
```

---

# Level 5 — JavaScript Internals

Đây là phần giúp phân biệt người biết syntax và người hiểu JavaScript.

```text
Scope
Hoisting
Closure
this
Prototype
Prototype Chain
Event Loop
Call Stack
Microtask Queue
Task Queue
```

---

# Level 6 — Browser

```text
DOM
Events
Event Bubbling
Event Delegation
localStorage
sessionStorage
Cookie
HTTP
REST API
JSON
CORS
Fetch
DevTools
```

---

# Level 7 — Practical

```text
AJAX
jQuery
Fetch
Form handling
API integration
Error handling
Debugging
DOM rendering
Performance
Debounce
Throttle
```

---

# 42. Những câu hỏi Interview nên luyện

## Question 1

Output là gì?

```javascript
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

Promise.resolve().then(() => {
    console.log("C");
});

console.log("D");
```

Answer:

```text
A
D
C
B
```

---

# Question 2

```javascript
console.log(a);

var a = 10;
```

Answer:

```text
undefined
```

---

# Question 3

```javascript
console.log(a);

let a = 10;
```

Answer:

```text
ReferenceError
```

---

# Question 4

```javascript
console.log(
    "5" + 2
);

console.log(
    "5" - 2
);
```

Answer:

```text
52
3
```

---

# Question 5

```javascript
const users = [
    {
        name: "Huy",
        age: 25
    },
    {
        name: "John",
        age: 15
    }
];
```

Lấy tên user >= 18:

```javascript
const names = users
    .filter(user => user.age >= 18)
    .map(user => user.name);
```

Result:

```javascript
["Huy"]
```

---

# Question 6

Closure là gì?

Ví dụ:

```javascript
function counter() {

    let count = 0;

    return function() {

        count++;

        return count;
    };
}
```

Function bên trong giữ reference tới lexical environment bên ngoài.

---

# Question 7

Arrow function khác regular function thế nào?

Các điểm quan trọng:

```text
Arrow function không có this riêng
Arrow function sử dụng lexical this
Arrow function không có arguments riêng
Arrow function không thể dùng với new
```

---

# Question 8

`==` và `===` khác nhau thế nào?

```javascript
5 == "5";
// true

5 === "5";
// false
```

`===` kiểm tra strict equality và không thực hiện type coercion như `==`.

---

# Question 9

`map()` và `forEach()` khác nhau thế nào?

`map()`:

```javascript
const result = numbers.map(
    n => n * 2
);
```

Trả về array mới.

`forEach()`:

```javascript
numbers.forEach(
    n => console.log(n)
);
```

Chủ yếu dùng để iterate và không tạo result array mới.

---

# Question 10

`filter()` dùng để làm gì?

Lọc array theo condition.

```javascript
const adults =
    users.filter(
        user => user.age >= 18
    );
```

---

# Question 11

`reduce()` dùng để làm gì?

Dùng để accumulate array thành một result.

Ví dụ:

```javascript
const total =
    prices.reduce(
        (sum, price) => sum + price,
        0
    );
```

---

# Question 12

Promise là gì?

Promise đại diện cho kết quả của asynchronous operation.

Có ba trạng thái:

```text
pending
fulfilled
rejected
```

---

# Question 13

`async` function return gì?

Luôn return Promise.

```javascript
async function test() {
    return 10;
}
```

Tương đương conceptually với Promise fulfilled với giá trị `10`.

---

# Question 14

Fetch có throw error khi HTTP status là 404 không?

Không tự động.

Cần:

```javascript
if (!response.ok) {
    throw new Error(
        `HTTP ${response.status}`
    );
}
```

---

# Question 15

CORS là gì?

CORS là cơ chế browser/server dùng để kiểm soát việc truy cập resource giữa các origin khác nhau.

---

# 43. JavaScript Learning Roadmap

Nếu học từ đầu, nên đi theo thứ tự:

```text
01. JavaScript Introduction
        ↓
02. Variables
        ↓
03. Data Types
        ↓
04. Operators
        ↓
05. Type Conversion
        ↓
06. Condition
        ↓
07. Loop
        ↓
08. Functions
        ↓
09. Scope
        ↓
10. Hoisting
        ↓
11. Arrays
        ↓
12. Array Methods
        ↓
13. Objects
        ↓
14. Object Methods
        ↓
15. Destructuring
        ↓
16. Spread / Rest
        ↓
17. String
        ↓
18. Number / Math
        ↓
19. Date
        ↓
20. JSON
        ↓
21. Error Handling
        ↓
22. Modules
        ↓
23. Callback
        ↓
24. Async JavaScript
        ↓
25. Promise
        ↓
26. async / await
        ↓
27. Promise.all
        ↓
28. Event Loop
        ↓
29. Closure
        ↓
30. this
        ↓
31. Prototype
        ↓
32. Class / OOP
        ↓
33. Map / Set
        ↓
34. DOM
        ↓
35. Events
        ↓
36. Storage
        ↓
37. HTTP / REST
        ↓
38. Fetch
        ↓
39. jQuery
        ↓
40. Debugging / Performance
```

---

# 44. JavaScript → React Roadmap

Sau khi hoàn thành JavaScript Fundamentals:

```text
JavaScript
    ↓
DOM
    ↓
Events
    ↓
HTTP
    ↓
Fetch
    ↓
Promise
    ↓
async/await
    ↓
ES6+
    ↓
React
```

React sẽ sử dụng rất nhiều kiến thức JavaScript:

```text
Array.map()
    ↓
Render list

Object destructuring
    ↓
Props

Spread operator
    ↓
State update

Arrow function
    ↓
Event handler

Closure
    ↓
Hooks / callbacks

Promise
    ↓
API calls

async/await
    ↓
Async operations

Modules
    ↓
React components
```

---

# 45. JavaScript → Spring Boot Integration

Với Java/Spring Boot Developer, flow quan trọng nhất là:

```text
JavaScript
    ↓
Fetch / jQuery AJAX
    ↓
HTTP Request
    ↓
Spring Boot Controller
    ↓
Service
    ↓
Repository
    ↓
Database
    ↓
Spring Boot
    ↓
JSON Response
    ↓
JavaScript
    ↓
DOM / React
```

Ví dụ frontend:

```javascript
async function loadCustomers() {

    const response =
        await fetch(
            "http://localhost:8080/customers"
        );

    if (!response.ok) {
        throw new Error(
            `HTTP ${response.status}`
        );
    }

    const customers =
        await response.json();

    console.log(customers);
}
```

Backend:

```java
@GetMapping("/customers")
public List<Customer> getCustomers() {

    return customerService
        .getAllCustomers();

}
```

---

# 46. Final Checklist

## Core JavaScript

* [ ] Variables
* [ ] let
* [ ] const
* [ ] var
* [ ] Data Types
* [ ] Operators
* [ ] Type Conversion
* [ ] Truthy / Falsy
* [ ] Condition
* [ ] Loop
* [ ] Functions
* [ ] Arrow Functions
* [ ] Default Parameters
* [ ] Rest Parameters

## Scope & Execution

* [ ] Global Scope
* [ ] Function Scope
* [ ] Block Scope
* [ ] Scope Chain
* [ ] Hoisting
* [ ] Temporal Dead Zone

## Arrays & Objects

* [ ] Array
* [ ] Object
* [ ] map
* [ ] filter
* [ ] find
* [ ] reduce
* [ ] forEach
* [ ] some
* [ ] every
* [ ] sort
* [ ] Object.keys
* [ ] Object.values
* [ ] Object.entries
* [ ] Destructuring
* [ ] Spread
* [ ] Rest

## Async JavaScript

* [ ] Callback
* [ ] Synchronous
* [ ] Asynchronous
* [ ] Promise
* [ ] then
* [ ] catch
* [ ] finally
* [ ] async
* [ ] await
* [ ] Promise.all
* [ ] Promise.allSettled
* [ ] Promise.race
* [ ] Promise.any
* [ ] Event Loop
* [ ] Call Stack
* [ ] Microtask Queue
* [ ] Task Queue

## JavaScript Internals

* [ ] Closure
* [ ] this
* [ ] call
* [ ] apply
* [ ] bind
* [ ] Prototype
* [ ] Prototype Chain
* [ ] Class
* [ ] extends
* [ ] super

## Browser

* [ ] DOM
* [ ] Selector
* [ ] DOM manipulation
* [ ] Events
* [ ] Event Bubbling
* [ ] Event Delegation
* [ ] Form
* [ ] preventDefault
* [ ] localStorage
* [ ] sessionStorage
* [ ] Cookie
* [ ] DevTools

## Web Development

* [ ] HTTP
* [ ] HTTP Methods
* [ ] Status Codes
* [ ] Headers
* [ ] Request Body
* [ ] Response Body
* [ ] JSON
* [ ] REST API
* [ ] CORS
* [ ] Preflight
* [ ] Fetch
* [ ] AJAX
* [ ] jQuery

## Practical Skills

* [ ] Debugging
* [ ] Console
* [ ] Breakpoint
* [ ] Network debugging
* [ ] Error handling
* [ ] Debounce
* [ ] Throttle
* [ ] DOM performance
* [ ] Memory leak awareness
* [ ] Clean code

---

# 47. Mục tiêu cuối cùng

Sau khi hoàn thành tài liệu này, bạn nên có khả năng nhìn một Web Application theo flow:

```text
                    USER
                      │
                      ▼
                  BROWSER
                      │
                      ▼
                JAVASCRIPT
                      │
              ┌───────┴───────┐
              │               │
              ▼               ▼
             DOM            EVENT
              │               │
              └───────┬───────┘
                      │
                      ▼
                 FETCH/AJAX
                      │
                      ▼
                    HTTP
                      │
                      ▼
              SPRING BOOT API
                      │
                      ▼
                  DATABASE
                      │
                      ▼
              SPRING BOOT API
                      │
                      ▼
                  JSON
                      │
                      ▼
                JAVASCRIPT
                      │
                      ▼
                    DOM
                      │
                      ▼
                  BROWSER
                      │
                      ▼
                     UI
```

Điều quan trọng nhất là không chỉ học thuộc syntax.

Bạn cần có khả năng trả lời:

```text
"Code này chạy như thế nào?"
"Variable này nằm ở scope nào?"
"Tại sao output lại như vậy?"
"Tại sao Promise chạy trước setTimeout?"
"Tại sao this có giá trị này?"
"Tại sao closure vẫn nhớ variable?"
"Tại sao API trả 404?"
"Tại sao browser block request?"
"Tại sao CORS xảy ra?"
"Tại sao React cần immutable state?"
```

Nếu trả lời được các câu hỏi trên và tự xây dựng được một mini project:

```text
Customer Management
├── List customers
├── Create customer
├── Update customer
├── Delete customer
├── Form validation
├── HTTP API
├── JSON
├── DOM rendering
├── Error handling
└── Spring Boot backend
```

thì bạn đã có nền tảng JavaScript đủ tốt để chuyển sang **React và các câu hỏi JavaScript thực tế trong phỏng vấn**.
