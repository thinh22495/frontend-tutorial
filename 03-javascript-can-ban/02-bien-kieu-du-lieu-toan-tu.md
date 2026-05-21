# Giai đoạn 3 - Bài 2: Biến, kiểu dữ liệu, toán tử

## Mục tiêu

Sau bài này bạn sẽ:

- Phân biệt được **`let`** vs **`const`** vs **`var`** — và vì sao gần như không bao giờ dùng `var`.
- Biết các **primitive type** của JS: `number`, `string`, `boolean`, `null`, `undefined`, `symbol`, `bigint`.
- Hiểu sự khác biệt giữa primitive (truyền theo giá trị) và object (truyền theo tham chiếu).
- Sử dụng được **template literal** với backtick `` ` ``.
- Biết các **toán tử**: arithmetic, comparison (`==` vs `===`), logical, assignment.
- Hiểu **type coercion** (ép kiểu ngầm) — đặc sản của JS — và cách tránh bug.

## Lý thuyết

### 1. Khai báo biến: `let`, `const`, `var`

#### `let` — biến có thể gán lại

```javascript
let age = 25;
age = 26;        // OK
age = "hello";   // OK (JS động, đổi kiểu được)
```

#### `const` — biến KHÔNG thể gán lại

```javascript
const PI = 3.14;
PI = 3.15;       // ❌ TypeError: Assignment to constant variable
```

Lưu ý: `const` khóa **tham chiếu**, không khóa **nội dung**:

```javascript
const user = { name: 'An' };
user.name = 'Bình';   // ✅ OK - object bên trong vẫn sửa được
user = { name: 'C' }; // ❌ Lỗi - gán lại biến
```

#### `var` — cách cũ, ĐỪNG DÙNG

```javascript
var x = 1;
var x = 2;   // ✅ Cho phép khai báo lại (xấu)
```

`var` có scope kỳ lạ (function scope thay vì block scope) và cho phép redeclare → nhiều bug. **Code JS 2015+ luôn dùng `let`/`const`**.

#### Best practice

**Dùng `const` mặc định. Chỉ dùng `let` khi cần gán lại.** Tránh `var` hoàn toàn.

```javascript
const TAX_RATE = 0.1;            // hằng số
const userName = 'Alice';        // không đổi giá trị

let counter = 0;                 // sẽ đổi
counter++;

let userInput;                   // chưa biết giá trị
userInput = prompt('Tên?');
```

> **Liên tưởng C#**: `const` của JS ≈ `const`/`readonly` trong C#. `let` ≈ `var` trong C#.

### 2. Các kiểu dữ liệu nguyên thủy (Primitive)

JS có **7 primitive type**:

| Kiểu | Ví dụ | Mô tả |
|---|---|---|
| `number` | `42`, `3.14`, `-7`, `NaN`, `Infinity` | Số (cả nguyên và thực, không phân biệt int/float) |
| `bigint` | `9007199254740993n` | Số nguyên lớn (có hậu tố `n`) |
| `string` | `"hello"`, `'world'`, `` `xin chào` `` | Chuỗi |
| `boolean` | `true`, `false` | Đúng/sai |
| `null` | `null` | Cố ý đặt rỗng |
| `undefined` | `undefined` | Chưa có giá trị |
| `symbol` | `Symbol('id')` | Định danh duy nhất (ít dùng) |

Kiểm tra kiểu bằng `typeof`:

```javascript
typeof 42         // "number"
typeof "abc"      // "string"
typeof true       // "boolean"
typeof undefined  // "undefined"
typeof null       // "object" - bug kinh điển của JS (sẽ giải thích Bài 7)
typeof []         // "object"
typeof {}         // "object"
typeof function(){} // "function"
```

### 3. Number — không phân biệt int và float

```javascript
const a = 10;        // typeof a === 'number'
const b = 10.5;      // cùng kiểu 'number'
const c = -5;
const d = 0.1 + 0.2; // 0.30000000000000004 (lỗi floating point - giống C# double)

Math.PI              // 3.141592653589793
Math.round(4.6)      // 5
Math.floor(4.9)      // 4
Math.ceil(4.1)       // 5
Math.max(1, 5, 3)    // 5
Math.random()        // [0, 1)
Number.MAX_SAFE_INTEGER  // 9007199254740991

// Đặc biệt
NaN              // Not-a-Number, ví dụ 0/0 hay "abc" * 2
isNaN(NaN)       // true
Number.isNaN("abc") // false (chỉ kiểm tra value === NaN thực sự)

Infinity         // 1/0
-Infinity
```

> **Liên tưởng C#**: JS `number` = C# `double`. Không có `int`, `long`, `float`. Cần số nguyên lớn → dùng `bigint`.

### 4. String — chuỗi

3 cách viết:

```javascript
const a = "hello";         // double quote
const b = 'world';         // single quote (phổ biến hơn)
const c = `xin chào`;      // backtick (template literal)
```

3 cách tương đương trừ khi cần đặc biệt.

**Template literal** (ES6) — siêu mạnh:

```javascript
const name = 'An';
const age = 25;

// Cách cũ (ES5)
const msg1 = 'Xin chào ' + name + ', bạn ' + age + ' tuổi';

// Cách mới (ES6+) - chèn biến bằng ${}
const msg2 = `Xin chào ${name}, bạn ${age} tuổi`;

// Hỗ trợ nhiều dòng
const html = `
  <div>
    <h1>${name}</h1>
    <p>Tuổi: ${age}</p>
  </div>
`;
```

> **Liên tưởng C#**: Template literal `` `Hello ${name}` `` ≈ C# interpolated string `$"Hello {name}"`. Cú pháp gần như giống hệt.

Các phương thức string thông dụng:

```javascript
const s = "Hello World";

s.length              // 11
s.toUpperCase()       // "HELLO WORLD"
s.toLowerCase()       // "hello world"
s.indexOf('o')        // 4 (vị trí đầu tiên)
s.includes('World')   // true
s.startsWith('Hello') // true
s.endsWith('World')   // true
s.replace('World', 'JS') // "Hello JS"
s.replaceAll('o', '0')   // "Hell0 W0rld"
s.split(' ')          // ["Hello", "World"]
s.trim()              // bỏ space đầu/cuối
s.slice(0, 5)         // "Hello" (substring)
s.padStart(15, '*')   // "****Hello World"
s.repeat(3)           // "Hello WorldHello WorldHello World"
```

### 5. Boolean — true/false

```javascript
const isActive = true;
const isLoggedIn = false;
```

Không có gì đặc biệt — giống C# `bool`.

### 6. null vs undefined

```javascript
let a;                   // undefined - chưa gán giá trị
let b = null;            // null - cố ý gán rỗng

a === undefined          // true
b === null               // true
a == b                   // true (== thường so loose, sẽ giải thích)
a === b                  // false (strict equal)
```

**Quy ước**:
- `undefined`: do hệ thống — biến chưa khai báo giá trị, function không return, property không tồn tại.
- `null`: do bạn — bạn cố ý gán "không có".

> **Liên tưởng C#**: JS không có 2 khái niệm này. C# chỉ có `null` (và `default`). JS chia 2 — gây rắc rối ban đầu.

### 7. Primitive vs Reference — Khái niệm cực quan trọng

**Primitive type** (number, string, boolean, null, undefined): truyền theo **giá trị**.

```javascript
let a = 10;
let b = a;     // b = COPY của a
b = 20;
console.log(a, b); // 10, 20 - a không đổi
```

**Object/Array/Function**: truyền theo **tham chiếu (reference)**.

```javascript
const arr1 = [1, 2, 3];
const arr2 = arr1;   // arr2 = TRỎ TỚI cùng object
arr2.push(4);
console.log(arr1);   // [1, 2, 3, 4] - cả 2 cùng đổi!

const o1 = { x: 1 };
const o2 = o1;
o2.x = 99;
console.log(o1.x);   // 99
```

**Hệ quả quan trọng**: muốn copy array/object thật, phải dùng kỹ thuật riêng:

```javascript
const arr1 = [1, 2, 3];
const arr2 = [...arr1];        // spread - shallow copy
const arr3 = arr1.slice();     // tạo array mới

const o1 = { x: 1 };
const o2 = { ...o1 };          // spread cho object
const o3 = Object.assign({}, o1);
const o4 = structuredClone(o1);// deep clone (modern)
```

> **Liên tưởng C#**: Giống hệt nhau — `int`/`bool` là value type, `class` là reference type. Nhưng JS `string` là value (immutable) khác C# `string`.

### 8. Toán tử

#### Arithmetic — Số học

```javascript
1 + 2          // 3
5 - 3          // 2
4 * 2          // 8
10 / 3         // 3.333...
10 % 3         // 1 (modulo)
2 ** 10        // 1024 (lũy thừa)
-7             // âm

// Increment/Decrement
let x = 5;
x++;           // x = 6 (post-increment)
++x;           // x = 7 (pre-increment)
x--;           // x = 6
```

#### Assignment — Gán

```javascript
let x = 10;
x += 5;        // x = x + 5 = 15
x -= 3;        // x = x - 3 = 12
x *= 2;        // x = x * 2 = 24
x /= 4;        // x = x / 4 = 6
x **= 2;       // x = x ** 2 = 36
x %= 5;        // x = x % 5 = 1
```

#### Comparison — So sánh (CỰC QUAN TRỌNG)

```javascript
// Loose equality (==) - so sánh CÓ ép kiểu - tránh
1 == "1"       // true  - ép kiểu
0 == false     // true
null == undefined // true
"" == 0        // true
"" == false    // true

// Strict equality (===) - so sánh KHÔNG ép kiểu - DÙNG NÀY
1 === "1"      // false
0 === false    // false
null === undefined // false

// Greater/less
5 > 3          // true
5 >= 5         // true
3 < 5          // true
3 <= 3         // true
```

**Quy tắc vàng**: **Luôn dùng `===` và `!==`. KHÔNG dùng `==`/`!=`.**

Đây là quy ước của mọi linter (ESLint), mọi code base hiện đại. `==` chỉ tồn tại vì lý do lịch sử.

#### Logical — Logic

```javascript
true && true     // true (AND)
true && false    // false
true || false    // true (OR)
!true            // false (NOT)

// Short-circuit (ngắn mạch)
const x = a || b;   // nếu a truthy → x = a, ngược lại x = b
const y = a && b;   // nếu a falsy → y = a, ngược lại y = b
```

Mẹo dùng short-circuit:

```javascript
// Default value
const name = userName || 'Anonymous';

// Conditional execution
isLoggedIn && showWelcome();
```

#### Nullish coalescing `??` (ES2020) — Default tốt hơn `||`

```javascript
const a = null ?? 'default';    // 'default'
const b = undefined ?? 'default'; // 'default'
const c = 0 ?? 'default';        // 0  (vì 0 không phải null/undefined)
const d = '' ?? 'default';       // ''  (chuỗi rỗng cũng không phải null/undefined)

// So với ||
const e = 0 || 'default';        // 'default' (vì 0 là falsy)
const f = '' || 'default';       // 'default'
```

→ Khi cần default value mà **vẫn cho phép `0` hay chuỗi rỗng**, dùng `??`.

#### Ternary `? :` — if 3 ngôi

```javascript
const status = age >= 18 ? 'adult' : 'minor';

// Cú pháp y hệt C#
```

### 9. Type Coercion — Ép kiểu ngầm (gây nhiều bug)

JS tự động ép kiểu khi cần — đôi khi kỳ lạ:

```javascript
"5" + 3        // "53"   (string + number = string concat)
"5" - 3        // 2      (string - number → ép thành number)
"5" * "2"      // 10
true + 1       // 2      (true → 1)
"abc" * 2      // NaN
[] + []        // ""
[] + {}        // "[object Object]"
{} + []        // 0      (browser inconsistency)
```

**Cách tránh**: dùng cast tường minh:

```javascript
Number("5")    // 5
Number("abc")  // NaN
parseInt("5px") // 5
parseFloat("3.14") // 3.14

String(5)      // "5"
String(true)   // "true"

Boolean(0)     // false
Boolean("")    // false
Boolean("0")   // true (! không phải false)
Boolean([])    // true (! mảng rỗng vẫn truthy)
```

> **Liên tưởng C#**: C# strict, không tự ép kiểu (`"5" + 3` ra `"53"` cả ở C# vì string concat). Nhưng C# không cho `"5" - 3` chạy — JS thì cho.

## Mô tả & Giải thích

### Vì sao luôn dùng `===`?

```javascript
if (value == 0) {
  // chạy khi value là 0, "0", false, "", null, ...
}

if (value === 0) {
  // chạy khi value là số 0
}
```

Loose equality làm logic không rõ ràng — chỉ cần dùng `===` thì code dễ hiểu, ít bug.

ESLint mặc định cảnh báo khi gặp `==`. Sống chung với quy ước này.

### Spread operator `...` — Copy nhanh

```javascript
const arr = [1, 2, 3];
const copy = [...arr];          // copy array
const more = [...arr, 4, 5];    // [1, 2, 3, 4, 5]

const obj = { a: 1 };
const clone = { ...obj };
const extended = { ...obj, b: 2 };  // { a:1, b:2 }

// Truyền vào function
const nums = [1, 2, 3];
Math.max(...nums);   // 3
```

Sẽ chi tiết ở GĐ4 Bài 1 (ES6+ features).

### Optional chaining `?.` — Tránh "Cannot read property of undefined"

```javascript
const user = null;

user.name           // ❌ TypeError: Cannot read property 'name' of null
user?.name          // ✅ undefined (an toàn)
user?.address?.city // ✅ undefined nếu user hoặc address rỗng
```

Cực hữu ích cho data từ API.

> **Liên tưởng C#**: `?.` giống hệt C# null-conditional operator.

### So sánh tổng kết với C#

| Việc | C# | JS |
|---|---|---|
| Khai báo biến đổi | `var x = 1;` | `let x = 1;` |
| Khai báo hằng | `const int X = 1;` | `const X = 1;` |
| Số nguyên | `int x = 10;` | `let x = 10;` (chung số) |
| Số thực | `double x = 1.5;` | `let x = 1.5;` |
| Chuỗi nội suy | `$"Hello {name}"` | `` `Hello ${name}` `` |
| Cast | `(int)"5"` (lỗi) | `Number("5")` |
| Null check | `x ?? "default"` | `x ?? "default"` (giống hệt!) |
| Null safe access | `user?.Name` | `user?.name` |
| So sánh | `==` (strict cho value type) | `===` (luôn dùng) |
| `var` của JS | ≈ `dynamic` nguy hiểm | Tránh |

## Code mẫu

Tạo `02-types.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 2 — Types & Operators</title>
  <style>
    body { font-family: monospace; padding: 24px; max-width: 800px; margin: 0 auto; line-height: 1.6; }
    .result { background: #f3f4f6; padding: 12px; border-left: 4px solid #2563eb; margin: 8px 0; }
    h2 { color: #2563eb; }
  </style>
</head>
<body>
  <h1>Types & Operators Demo</h1>
  <p>Mở DevTools Console (F12) để xem chi tiết.</p>
  <div id="output"></div>

  <script>
    const output = document.getElementById('output');

    function show(label, value) {
      const div = document.createElement('div');
      div.className = 'result';
      div.innerHTML = `<strong>${label}:</strong> ${JSON.stringify(value)} <em>(${typeof value})</em>`;
      output.appendChild(div);
      console.log(label, value);
    }

    // ===== 1. Khai báo biến =====
    const PI = 3.14;
    let counter = 0;
    counter++;

    show('PI', PI);
    show('counter sau ++', counter);

    // ===== 2. Primitive types =====
    show('Number', 42);
    show('String double quote', "hello");
    show('String single quote', 'world');
    show('Template literal', `1+1 = ${1+1}`);
    show('Boolean', true);
    show('null', null);
    show('undefined', undefined);

    // ===== 3. Template literal nhiều dòng =====
    const user = { name: 'An', age: 25 };
    const card = `
      Tên: ${user.name}
      Tuổi: ${user.age}
      Status: ${user.age >= 18 ? 'adult' : 'minor'}
    `;
    show('Card', card);

    // ===== 4. Primitive copy vs Reference copy =====
    let x = 10;
    let y = x;
    y = 20;
    show('Primitive copy: x', x);  // 10 - không đổi
    show('Primitive copy: y', y);  // 20

    const arr1 = [1, 2, 3];
    const arr2 = arr1;          // tham chiếu
    arr2.push(4);
    show('Reference: arr1', arr1); // [1,2,3,4] - bị thay!
    show('Reference: arr2', arr2);

    const arr3 = [...arr1];     // copy thật
    arr3.push(99);
    show('Spread copy: arr1', arr1); // không đổi nữa
    show('Spread copy: arr3', arr3);

    // ===== 5. Toán tử so sánh =====
    show('1 == "1"', 1 == "1");   // true (xấu)
    show('1 === "1"', 1 === "1"); // false (đúng)
    show('null == undefined', null == undefined); // true
    show('null === undefined', null === undefined); // false

    // ===== 6. Type coercion =====
    show('"5" + 3', "5" + 3);    // "53"
    show('"5" - 3', "5" - 3);    // 2
    show('true + 1', true + 1);  // 2

    // ===== 7. Nullish coalescing =====
    show('null ?? "fallback"', null ?? "fallback");
    show('0 || "fallback"', 0 || "fallback");   // "fallback"
    show('0 ?? "fallback"', 0 ?? "fallback");   // 0 - dùng ??

    // ===== 8. Optional chaining =====
    const u = { profile: { name: 'An' } };
    show('u?.profile?.name', u?.profile?.name);
    show('u?.address?.city', u?.address?.city); // undefined, không lỗi
  </script>
</body>
</html>
```

## Thực hành

### Bài 1 — Warm-up Console (~10 phút)

Mở DevTools Console, đoán kết quả TRƯỚC khi Enter:

```javascript
typeof typeof 1            // ?
typeof null                // ?
1 + "2" + 3                // ?
"5" - "2" * "3"            // ?
[] + {}                    // ?
true + true + true         // ?
"10" / 2                   // ?
+"-7"                      // ? (toán tử + đơn nguyên)
!!"abc"                    // ?
!!0                        // ?
null + 1                   // ?
undefined + 1              // ?
0.1 + 0.2 === 0.3          // ?
```

Ghi 3 kết quả thấy ngạc nhiên.

### Bài 2 — Bài chính: Calculator app (~30 phút)

Tạo folder `calculator/` với file `index.html` và `app.js`.

**Yêu cầu**:

1. Giao diện: 2 input number, 4 button (+, -, ×, ÷), 1 div hiển thị kết quả.
2. Lấy giá trị 2 input bằng `Number(input.value)`.
3. Khi click button, tính kết quả tương ứng và hiển thị ra div.
4. Validation:
   - Nếu 1 trong 2 input rỗng hoặc không phải số → hiện "Vui lòng nhập số".
   - Khi chia cho 0 → hiện "Không thể chia cho 0".
5. Format kết quả:
   - Số nguyên hiển thị không có chấm thập phân.
   - Số thực giới hạn 4 chữ số sau dấu chấm: `Number(x.toFixed(4))`.
   - Số rất lớn: dùng `.toLocaleString('vi-VN')` để có dấu chấm phân cách: `1234567` → `1.234.567`.
6. Hiển thị thêm dòng "Phép toán: 5 + 3 = 8" bằng template literal.
7. Mỗi lần tính, `console.log` ra phép toán và kết quả.

Bài tập phụ trong console:

```javascript
// Tính tiền hoàn lại sau khi giảm giá
const price = 250000;
const discount = 0.15;     // 15%
const total = price - price * discount;
console.log(`Tổng: ${total.toLocaleString('vi-VN')}đ`);  // "212.500đ"
```

### Bài 3 — Thử thách (optional)

- Thêm các phép toán: `%` (modulo), `**` (lũy thừa), `√` (căn bậc 2 — `Math.sqrt`).
- Hỗ trợ "history" — lưu mỗi phép toán đã tính vào 1 mảng, hiển thị danh sách dưới.
- Sử dụng `localStorage.setItem('history', JSON.stringify(historyArray))` để giữ lịch sử qua reload.

## Tự kiểm tra

- [ ] Tôi luôn dùng `const` mặc định, chỉ dùng `let` khi cần gán lại.
- [ ] Tôi nhớ không dùng `var`.
- [ ] Tôi luôn dùng `===` và `!==`, không dùng `==`/`!=`.
- [ ] Tôi phân biệt được `null` và `undefined`.
- [ ] Tôi hiểu primitive truyền theo giá trị, object truyền theo tham chiếu.
- [ ] Tôi viết được template literal với `${}`.
- [ ] Tôi dùng `??` thay vì `||` khi cần default value với `0`/`""`.
- [ ] Tôi dùng `?.` để truy cập an toàn property có thể null.

## Tham khảo

- MDN — Variables: <https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/Variables>
- MDN — Equality comparisons: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness>
- MDN — Template literals: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals>
- JavaScript.info — Type conversions: <https://javascript.info/type-conversions>

---

⬅ [Bài 1: JS là gì](./01-js-la-gi-so-sanh-voi-csharp.md) &nbsp;|&nbsp; ➡ [Bài 3: Điều kiện và vòng lặp](./03-dieu-kien-va-vong-lap.md)
