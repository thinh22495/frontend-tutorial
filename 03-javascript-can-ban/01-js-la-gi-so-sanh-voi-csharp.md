# Giai đoạn 3 - Bài 1: JavaScript là gì, so sánh với C#

## Mục tiêu

Sau bài này bạn sẽ:

- Biết **JavaScript là gì**, nó chạy ở đâu (browser, Node.js, server, mobile).
- Biết 3 cách viết JavaScript trong project: inline, internal `<script>`, external `.js` file.
- Hiểu khái niệm **ECMAScript** và lịch sử phiên bản (ES5, ES6/2015, ES2026…).
- Nắm sự khác biệt giữa JavaScript và TypeScript (chỉ giới thiệu nhẹ).
- Có bản đồ tổng quát **JS ↔ C#** để đối chiếu khi học các bài sau.
- Chạy được JavaScript đầu tiên bằng 3 cách: trong HTML, trong DevTools Console, trong file `.js` riêng.

## Lý thuyết

### 1. JavaScript là gì?

**JavaScript (JS)** là ngôn ngữ lập trình chính của web.

Vài sự thật về JS:

- Tạo ra năm **1995** bởi Brendan Eich trong **10 ngày** — tên ban đầu là "Mocha", sau đổi thành "LiveScript", rồi "JavaScript" (chỉ để ăn theo hype của Java thời đó — **JS và Java không liên quan gì nhau**).
- Là ngôn ngữ **interpreted** (thông dịch) — không cần compile riêng, trình duyệt đọc và chạy.
- **Kiểu động** (dynamically typed) — biến không khai báo kiểu, kiểu có thể đổi giữa chừng.
- **Single-threaded** nhưng hỗ trợ **async** (Promise, async/await) — sẽ học GĐ4.

### 2. JS chạy ở đâu?

Ban đầu JS chỉ chạy trong trình duyệt. Hiện nay nó chạy ở **mọi nơi**:

| Môi trường | Mô tả |
|---|---|
| **Browser** | Trình duyệt — môi trường gốc. Code chạy trong DOM, dùng được window/document. |
| **Node.js** | JS chạy trên server (Linux/Windows/macOS). Tạo web server, REST API… |
| **Deno**, **Bun** | Runtime hiện đại thay Node (chưa phổ biến bằng). |
| **Electron** | App desktop (VS Code, Discord, Slack đều build trên Electron). |
| **React Native / Ionic** | App mobile cross-platform viết bằng JS. |
| **Embedded** | IoT (Espruino chạy JS trên vi điều khiển). |

Trong khóa này, JS chủ yếu chạy ở **browser**. Khi vào Vue (GĐ5), bạn sẽ dùng **Node.js** để build tool (Vite), nhưng code Vue cuối cùng vẫn là JS chạy trên trình duyệt.

### 3. ECMAScript — Cái tên "đúng" của JS

- **ECMAScript (ES)** là tiêu chuẩn (specification) — định nghĩa cú pháp, API.
- **JavaScript** là tên thương mại của implementation (Mozilla) — nhưng giờ tên chung cho ngôn ngữ này.

Các phiên bản quan trọng:

| Phiên bản | Năm | Tính năng nổi bật |
|---|---|---|
| **ES5** | 2009 | `JSON`, `Array.forEach`, strict mode |
| **ES6 / ES2015** | 2015 | **Cách mạng**: `let`/`const`, arrow function, class, Promise, module, template literal, destructuring… |
| ES2017 | 2017 | `async`/`await` |
| ES2020 | 2020 | Optional chaining `?.`, nullish coalescing `??` |
| ES2022 | 2022 | `Array.at()`, top-level await |
| ES2024+ | 2024+ | Cải tiến nhỏ liên tục |

**Quy ước trong khóa này**: ES6+ trở lên. Bạn sẽ không gặp cú pháp "JS cũ" như `var` (hầu như).

### 4. JavaScript vs TypeScript — Khác nhau ra sao?

- **JavaScript**: kiểu động, không khai báo kiểu.
- **TypeScript (TS)**: superset của JS, **thêm hệ thống kiểu tĩnh** (như C#).

Ví dụ:

```javascript
// JavaScript
function sum(a, b) {
  return a + b;
}
```

```typescript
// TypeScript
function sum(a: number, b: number): number {
  return a + b;
}
```

TypeScript được Microsoft tạo, **dev .NET sẽ thấy rất quen** (vì giống C#). Nhưng:

- Trong khóa này ta học **JavaScript trước** — vì TS chỉ là JS + type. Nắm JS trước rồi sang TS rất nhanh.
- Vue project mặc định có thể chọn JS hoặc TS. Ta sẽ dùng JS để giảm độ phức tạp.
- Sau khi xong khóa, học TS chỉ mất 1-2 ngày.

### 5. 3 cách nhúng JS vào HTML

#### ① Inline (event handler attribute)

```html
<button onclick="alert('Hello')">Click</button>
```

Chỉ dùng cho test nhanh. Không khuyến khích.

#### ② Internal — `<script>` trong HTML

```html
<!DOCTYPE html>
<html>
  <body>
    <h1 id="title">Hello</h1>

    <script>
      const el = document.getElementById('title');
      el.textContent = 'Xin chào từ JS!';
    </script>
  </body>
</html>
```

Lưu ý: `<script>` nên đặt **trước thẻ đóng `</body>`** — vì script chạy ngay khi đọc tới, và phải đợi DOM phía trên đã có. Nếu đặt trong `<head>`, code có thể chạy trước khi DOM tồn tại.

#### ③ External — file `.js` riêng

```html
<head>
  <!-- Cách hiện đại: dùng defer để chạy sau khi DOM sẵn sàng -->
  <script src="app.js" defer></script>
</head>
```

```javascript
// app.js
const el = document.getElementById('title');
el.textContent = 'Xin chào từ external JS!';
```

Thuộc tính `defer`:
- Tải song song với HTML (không chặn parse).
- Chạy **sau khi** HTML parse xong.
- Giữ thứ tự nhiều script.

Còn `async`: tải song song nhưng chạy ngay khi tải xong (không giữ thứ tự). Ít dùng.

**Quy tắc thực tế**: dùng `<script src="..." defer></script>` trong `<head>`.

### 6. Console — Nơi chạy JS thử nhanh

DevTools tab **Console** là REPL (Read-Eval-Print Loop) của trình duyệt — bạn gõ JS và thấy kết quả ngay.

Vài lệnh quan trọng:

```javascript
console.log('xin chào');                // Print
console.warn('Cảnh báo');               // Print với màu vàng
console.error('Lỗi');                   // Print với màu đỏ
console.table([{a:1, b:2}, {a:3, b:4}]); // In dạng bảng
console.time('myop'); /* code */ console.timeEnd('myop'); // Đo thời gian
```

Trong code dev, `console.log` là "printf debugging" — đặt khắp nơi khi cần xem giá trị.

### 7. Hello World JavaScript — Đầy đủ

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Hello JS</title>
  <script defer>
    // Code chạy sau khi DOM ready
    document.addEventListener('DOMContentLoaded', () => {
      const h1 = document.getElementById('greeting');
      h1.textContent = 'Xin chào, ' + prompt('Tên bạn là gì?');
    });
  </script>
</head>
<body>
  <h1 id="greeting"></h1>
</body>
</html>
```

Mở file → trang hiện popup hỏi tên → gõ tên → trang hiện "Xin chào, [tên]".

### 8. Bản đồ JS ↔ C# tổng quát

Bảng dưới là "cheat sheet" để bạn cảm thấy gần gũi. Chi tiết từng phần sẽ học ở các bài sau.

| Khái niệm | C# | JavaScript |
|---|---|---|
| Khai báo biến | `var x = 1;` `int x = 1;` `const int x = 1;` | `let x = 1;` `const x = 1;` |
| Kiểu | Tĩnh (`int`, `string`) | Động (kiểm tra runtime) |
| Chuỗi | `"hello"` hoặc `$"x={x}"` | `"hello"`, `'hello'`, `` `x=${x}` `` |
| Function | `int Add(int a, int b) { return a+b; }` | `function add(a, b) { return a+b; }` hoặc `const add = (a,b) => a+b;` |
| Class | `public class Foo { ... }` | `class Foo { ... }` |
| Async | `async Task<int>` + `await` | `async function` + `await` |
| Array/List | `int[]`, `List<int>` | `[]` (JS chỉ có Array, vô cùng linh hoạt) |
| Object | `new { Name = "a" }` | `{ name: "a" }` |
| Null | `null` | `null` và `undefined` (2 cái khác nhau!) |
| LINQ | `.Where().Select()` | `.filter().map()` |
| Module | namespace + `using` | `import` / `export` (ES Modules) |
| Comment | `//` `/* */` `///` | `//` `/* */` `/** JSDoc */` |
| Print | `Console.WriteLine(...)` | `console.log(...)` |

## Mô tả & Giải thích

### Khác biệt cốt lõi giữa JS và C#

**1. Kiểu động vs tĩnh**

```csharp
// C#: lỗi compile-time
int x = 1;
x = "hello";  // ❌ Cannot convert string to int
```

```javascript
// JS: hợp lệ
let x = 1;
x = "hello";  // ✅ Không có lỗi
console.log(x); // "hello"
```

Hai mặt:
- ✅ Linh hoạt — viết nhanh, không bị "type ceremony".
- ❌ Dễ bug — lỗi chỉ phát hiện khi chạy.

Giải pháp: dùng **TypeScript** để có kiểu tĩnh. Nhưng học JS thuần trước.

**2. JS có 2 loại "null"**

```javascript
let a;              // a là undefined - chưa gán
let b = null;       // b là null - cố ý đặt rỗng
console.log(a === b); // false! Hai cái khác nhau.
```

C# chỉ có 1 `null`. JS có 2 — ban đầu hơi rối, sẽ chi tiết ở Bài 7.

**3. Trong JS, function là "first-class citizen"**

Nghĩa là: function cũng là **value** — có thể gán biến, truyền vào function khác:

```javascript
const sayHi = function(name) { return `Hi ${name}`; };

function greet(fn, name) {
  return fn(name);
}

greet(sayHi, 'Vue'); // "Hi Vue"
```

C# 3.0+ cũng có (`Func<>`, `Action<>`, lambda). Nhưng JS làm điều này tự nhiên hơn — không cần khai báo `Func<string,string>`.

### Strict mode

```javascript
"use strict";
// Code sau dòng này chạy ở strict mode — nghiêm khắc hơn, ít phép tha thứ
```

Hoặc thêm vào đầu function. **Mọi module ES (`import`/`export`) tự động strict mode**.

Khi học ta luôn ngầm hiểu là strict mode — bỏ thói quen JS xấu cũ.

### Vì sao trong console gõ `JSON.parse('{"a":1}')` chạy được?

Vì DevTools Console là 1 JS execution context. Mọi tính năng JS đều xài được — `Math`, `JSON`, `fetch`…

Đây là "playground" lý tưởng để học JS — không cần lưu file, chạy thử ngay.

## Code mẫu

### File 1: HTML + script inline

Tạo `hello-js.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Hello JavaScript</title>
  <style>
    body { font-family: sans-serif; padding: 24px; max-width: 600px; margin: 0 auto; }
    button { padding: 8px 16px; background: #2563eb; color: white; border: none; border-radius: 4px; cursor: pointer; }
    #output { background: #f3f4f6; padding: 12px; border-radius: 4px; margin-top: 12px; min-height: 50px; font-family: monospace; }
  </style>
</head>
<body>
  <h1>Hello JavaScript 👋</h1>
  <button id="btn">Click tôi</button>
  <div id="output"></div>

  <script>
    // Lấy tham chiếu DOM
    const button = document.getElementById('btn');
    const output = document.getElementById('output');
    let count = 0;

    // Đăng ký sự kiện click
    button.addEventListener('click', () => {
      count++;
      output.textContent = `Đã click ${count} lần.`;
      console.log('Click #', count);
    });

    // Chạy ngay khi script load
    console.log('Script đã chạy lúc:', new Date().toLocaleTimeString());
  </script>
</body>
</html>
```

Mở file. Click button. Mở Console (F12) — xem log.

### File 2: External JS

Tạo 2 file cùng folder:

**`demo.html`**:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>External JS Demo</title>
  <script src="demo.js" defer></script>
</head>
<body>
  <h1 id="title">Đang tải...</h1>
  <p id="time"></p>
</body>
</html>
```

**`demo.js`**:

```javascript
// Đây là file JS bên ngoài
const title = document.getElementById('title');
const time = document.getElementById('time');

title.textContent = 'Hello từ file demo.js';
time.textContent = `Thời gian: ${new Date().toLocaleString('vi-VN')}`;

console.log('External JS loaded successfully');
```

### File 3: Playground trong Console

Mở DevTools (F12) → tab Console. Gõ từng dòng dưới (mỗi dòng Enter):

```javascript
2 + 2

"Hello " + "World"

`Số PI là ${Math.PI}`

let x = 10
x = "abc"   // ✅ JS cho phép đổi kiểu
typeof x

const user = { name: 'An', age: 30 }
user.name
user.age = 31
user

const nums = [1, 2, 3, 4, 5]
nums.map(n => n * 2)
nums.filter(n => n > 2)
nums.reduce((sum, n) => sum + n, 0)

console.table([
  { name: 'An',   age: 30 },
  { name: 'Bình', age: 25 }
])
```

Mục đích: cảm nhận JS chạy nhanh và "tương tác" thế nào.

## Thực hành

### Bài 1 — Console playground (~10 phút)

Mở DevTools Console của bất kỳ trang nào (vd: `about:blank`, hoặc trang Google). Thử các lệnh sau và **đoán kết quả trước khi Enter**:

```javascript
typeof 42
typeof "abc"
typeof true
typeof null         // bug huyền thoại của JS - sẽ giải thích Bài 7
typeof undefined
typeof []           // !!
typeof {}
typeof function(){}

1 + "1"             // string concat hay cộng số?
"5" - 2             // ?
1 == "1"            // ?
1 === "1"           // ?

[1,2,3].length
"hello".toUpperCase()
"abc".repeat(3)
```

Ghi lại 3 kết quả khiến bạn ngạc nhiên nhất.

### Bài 2 — Bài chính: Counter app (~25 phút)

Tạo folder `counter-app/` với 2 file:

**`index.html`**:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Counter App</title>
  <link rel="stylesheet" href="style.css" />
  <script src="app.js" defer></script>
</head>
<body>
  <main>
    <h1>Counter</h1>
    <div class="counter">
      <button id="dec">-</button>
      <span id="value">0</span>
      <button id="inc">+</button>
    </div>
    <button id="reset" class="reset">Reset</button>
    <p id="message"></p>
  </main>
</body>
</html>
```

**`style.css`** — tự viết theo ý bạn (dùng kỹ năng CSS đã học).

**`app.js`** — Yêu cầu chức năng:

1. Lấy element `#value`, `#inc`, `#dec`, `#reset`, `#message` bằng `document.getElementById`.
2. Biến `count = 0`.
3. Click `#inc` → tăng count lên 1, cập nhật text của `#value`.
4. Click `#dec` → giảm count đi 1, cập nhật.
5. Click `#reset` → đưa count về 0.
6. Sau mỗi lần click, kiểm tra:
   - Nếu count > 10 → đổi text `#message` thành "Số lớn rồi 😊" và đổi màu chữ xanh.
   - Nếu count < 0 → đổi text "Đừng âm chứ 🙃" và màu đỏ.
   - Nếu trong khoảng → để rỗng.
7. Mỗi lần click, `console.log('Count:', count)` để theo dõi qua DevTools.

Gợi ý code skeleton (đừng copy nguyên — tự viết):

```javascript
const valueEl = document.getElementById('value');
const incBtn = document.getElementById('inc');
// ... lấy các element khác

let count = 0;

function render() {
  valueEl.textContent = count;
  // cập nhật message và màu
}

incBtn.addEventListener('click', () => {
  count++;
  render();
  console.log('Count:', count);
});

// các handler khác

render();   // gọi ban đầu
```

### Bài 3 — Thử thách (optional)

- Lưu count vào `localStorage`:
  ```javascript
  // Khi count đổi:
  localStorage.setItem('count', count);
  // Khi page load:
  count = Number(localStorage.getItem('count')) || 0;
  ```
  → Reload trang vẫn giữ giá trị.
- Thêm button "x2" — double count.
- Đặt giới hạn min/max ±100, disable button khi đạt giới hạn.

## Tự kiểm tra

- [ ] Tôi giải thích được JavaScript là gì, chạy ở đâu.
- [ ] Tôi phân biệt được JS và TypeScript.
- [ ] Tôi biết khi nào dùng `<script defer>` vs script trong `<body>`.
- [ ] Tôi viết được `console.log` và đọc được kết quả trong DevTools Console.
- [ ] Tôi viết được code JS đầu tiên đơn giản (button click → đổi text).
- [ ] Tôi có bản đồ JS ↔ C# trong đầu để tham chiếu các bài sau.
- [ ] Tôi biết JS có cả `null` và `undefined` (2 cái khác nhau).

## Tham khảo

- MDN — Introduction to JavaScript: <https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps>
- JavaScript.info — bộ tutorial JS hay nhất tiếng Anh: <https://javascript.info/>
- MDN — `<script>` element: <https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script>
- Eloquent JavaScript (sách free): <https://eloquentjavascript.net/>

---

⬅ [Giai đoạn 2 - Bài 7: Responsive](../02-css-can-ban-va-layout/07-responsive-media-query.md) &nbsp;|&nbsp; ➡ [Bài 2: Biến, kiểu dữ liệu, toán tử](./02-bien-kieu-du-lieu-toan-tu.md)
