# Giai đoạn 3 - Bài 3: Câu lệnh điều kiện và vòng lặp

## Mục tiêu

Sau bài này bạn sẽ:

- Viết được câu lệnh điều kiện `if` / `else if` / `else`.
- Sử dụng **toán tử ba ngôi** (`? :`) cho điều kiện ngắn gọn.
- Sử dụng `switch` (và lý do nó ít dùng hơn trong JS).
- Viết được 5 loại vòng lặp: `for`, `while`, `do-while`, `for...of`, `for...in`.
- Biết khi nào dùng loại nào (đặc biệt phân biệt `for...of` vs `for...in`).
- Sử dụng `break` và `continue` để kiểm soát luồng vòng lặp.
- Hiểu khi nào nên thay vòng lặp bằng `map`/`filter`/`reduce` (Bài 5).

## Lý thuyết

### 1. `if` / `else if` / `else`

Cú pháp giống C# y hệt:

```javascript
const age = 20;

if (age < 13) {
  console.log('Trẻ em');
} else if (age < 18) {
  console.log('Vị thành niên');
} else if (age < 65) {
  console.log('Người lớn');
} else {
  console.log('Cao tuổi');
}
```

Khối `{}` không bắt buộc khi chỉ có 1 câu lệnh, nhưng **luôn nên viết** để tránh bug:

```javascript
// ❌ Dễ gây bug khi thêm dòng
if (x > 0) doA();
else doB();

// ✅ Rõ ràng
if (x > 0) {
  doA();
} else {
  doB();
}
```

### 2. Toán tử 3 ngôi (Ternary)

```javascript
const status = age >= 18 ? 'adult' : 'minor';
// Tương đương:
// let status;
// if (age >= 18) { status = 'adult'; }
// else           { status = 'minor'; }
```

Có thể lồng nhau (nhưng đừng quá 2 cấp — khó đọc):

```javascript
const tier =
  score >= 90 ? 'A' :
  score >= 80 ? 'B' :
  score >= 70 ? 'C' : 'F';
```

Trong JSX/Vue template, ternary cực kỳ phổ biến — vì không thể đặt `if` trong biểu thức.

> **Liên tưởng C#**: y hệt — `var status = age >= 18 ? "adult" : "minor";`.

### 3. `switch`

```javascript
const day = 3;

switch (day) {
  case 1:
    console.log('Thứ Hai');
    break;
  case 2:
    console.log('Thứ Ba');
    break;
  case 3:
    console.log('Thứ Tư');
    break;
  case 4:
  case 5:
    console.log('Thứ Năm hoặc Sáu');
    break;
  default:
    console.log('Cuối tuần');
}
```

**Quan trọng**:
- `break` bắt buộc nếu không muốn "fall-through" (chảy xuống case dưới).
- `switch` dùng `===` để so sánh (strict).
- Trong JS, người ta dùng `switch` ít hơn C#. Hay thay bằng object lookup:

```javascript
// Thay vì switch
const dayNames = {
  1: 'Thứ Hai',
  2: 'Thứ Ba',
  3: 'Thứ Tư',
  4: 'Thứ Năm',
  5: 'Thứ Sáu',
};
const name = dayNames[day] ?? 'Cuối tuần';
```

→ Ngắn gọn, dễ extend.

### 4. Vòng lặp `for` cổ điển

Cú pháp giống C#:

```javascript
for (let i = 0; i < 10; i++) {
  console.log(i);
}
```

3 phần: khởi tạo / điều kiện tiếp tục / sau mỗi vòng.

Đếm ngược:

```javascript
for (let i = 10; i > 0; i--) {
  console.log(i);
}
```

Bước nhảy 2:

```javascript
for (let i = 0; i < 20; i += 2) {
  console.log(i);
}
```

### 5. `while`

Lặp khi điều kiện đúng:

```javascript
let n = 1;
while (n < 100) {
  console.log(n);
  n *= 2;
}
```

### 6. `do...while`

Chạy **ít nhất 1 lần**, kiểm tra điều kiện ở cuối:

```javascript
let answer;
do {
  answer = prompt('Nhập "yes"');
} while (answer !== 'yes');
```

Ít dùng. Thường dùng cho retry loop.

### 7. `for...of` — Duyệt giá trị (CHUẨN ES6)

Dùng cho **array** và các "iterable":

```javascript
const fruits = ['apple', 'banana', 'cherry'];

for (const fruit of fruits) {
  console.log(fruit);   // 'apple', 'banana', 'cherry'
}

// String cũng iterable
for (const ch of "abc") {
  console.log(ch);  // 'a', 'b', 'c'
}
```

Nếu cần cả index:

```javascript
for (const [i, fruit] of fruits.entries()) {
  console.log(i, fruit);
}
```

> **Liên tưởng C#**: `for...of` ≈ `foreach (var item in list)`.

### 8. `for...in` — Duyệt KEY của object (CẨN THẬN)

```javascript
const user = { name: 'An', age: 25, city: 'HN' };

for (const key in user) {
  console.log(key, '=', user[key]);
}
// name = An
// age = 25
// city = HN
```

**Lưu ý NGUY HIỂM**: KHÔNG dùng `for...in` cho array!

```javascript
const arr = ['a', 'b', 'c'];

for (const key in arr) {
  console.log(key);  // "0", "1", "2" - là STRING, không phải number!
}
```

Vì array trong JS là object, `for...in` duyệt index dưới dạng key string. Lỗi tiềm ẩn.

**Quy tắc**:

| Cần | Dùng |
|---|---|
| Duyệt array element | `for...of` |
| Duyệt key của object | `for...in` hoặc `Object.keys(obj)` |
| Cần cả key và value object | `Object.entries(obj)` |

### 9. So sánh `for`, `for...of`, `forEach`

```javascript
const arr = [10, 20, 30];

// 1. for cổ điển
for (let i = 0; i < arr.length; i++) {
  console.log(i, arr[i]);
}

// 2. for...of (chỉ value)
for (const value of arr) {
  console.log(value);
}

// 3. for...of với entries (cả index và value)
for (const [i, value] of arr.entries()) {
  console.log(i, value);
}

// 4. forEach method (xem Bài 5)
arr.forEach((value, i) => {
  console.log(i, value);
});
```

Khi nào dùng cái nào:

- `for` cổ điển: khi cần kiểm soát index linh hoạt (đếm ngược, bước nhảy).
- `for...of`: 99% trường hợp duyệt mảng/iterable.
- `forEach`: trong chuỗi method chain.

### 10. `break` và `continue`

```javascript
// break - thoát hẳn vòng lặp
for (let i = 0; i < 10; i++) {
  if (i === 5) break;
  console.log(i);  // 0,1,2,3,4
}

// continue - bỏ qua vòng hiện tại, tiếp vòng tiếp
for (let i = 0; i < 10; i++) {
  if (i % 2 === 0) continue;
  console.log(i);  // 1,3,5,7,9
}
```

### 11. Vòng lặp lồng nhau

```javascript
// In bảng cửu chương
for (let i = 1; i <= 9; i++) {
  for (let j = 1; j <= 9; j++) {
    console.log(`${i} x ${j} = ${i*j}`);
  }
}

// In hình tam giác
for (let i = 1; i <= 5; i++) {
  console.log('*'.repeat(i));
}
// *
// **
// ***
// ****
// *****
```

## Mô tả & Giải thích

### Truthy / Falsy — Quan trọng cho điều kiện

JS không bắt buộc giá trị trong `if()` phải là boolean. JS sẽ **tự convert** sang boolean:

**Các giá trị "falsy"** (coi như `false`):

```javascript
false
0, -0, 0n
""     // chuỗi rỗng
null
undefined
NaN
```

**Mọi thứ khác đều "truthy"** — kể cả:

```javascript
"0"          // truthy! chuỗi không rỗng
"false"      // truthy!
[]           // truthy! mảng rỗng
{}           // truthy! object rỗng
function(){} // truthy
Infinity     // truthy
```

Vì vậy:

```javascript
if (user) { /* user khác null/undefined */ }
if (arr.length) { /* arr có element */ }
if (str) { /* str không rỗng */ }
```

Sẽ chi tiết ở Bài 7.

### Pattern phổ biến — Guard clause

Thay vì:

```javascript
function process(user) {
  if (user) {
    if (user.isActive) {
      // do something
      doStuff();
    }
  }
}
```

Viết:

```javascript
function process(user) {
  if (!user) return;
  if (!user.isActive) return;

  doStuff();
}
```

→ Tránh nesting sâu, dễ đọc hơn.

### Early return / Early break

Khi tìm phần tử trong mảng, break ngay khi tìm thấy:

```javascript
function findIndex(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) {
      return i;  // hoặc break
    }
  }
  return -1;
}
```

### Loop hay method? Hỏi mình câu này

JS có nhiều cách lặp. Quy tắc:

- **Tạo mảng mới (transform mọi phần tử)** → `.map()`.
- **Lọc phần tử** → `.filter()`.
- **Tính tổng / aggregate** → `.reduce()`.
- **Tìm phần tử đầu thỏa mãn** → `.find()`.
- **Kiểm tra có tồn tại không** → `.some()`.
- **Kiểm tra tất cả thỏa mãn** → `.every()`.
- **Chỉ cần side effect (console.log, DOM)** → `.forEach()` hoặc `for...of`.

Chi tiết Bài 5. Hiện tại nắm `for`/`for...of` là đủ.

### So sánh với C#

| Việc | C# | JS |
|---|---|---|
| `if` | `if (cond) { }` | `if (cond) { }` (giống hệt) |
| Ternary | `cond ? a : b` | `cond ? a : b` (giống hệt) |
| `switch` | switch-case có pattern matching | switch-case cơ bản, ít dùng |
| `for` cổ điển | `for (int i=0; i<n; i++)` | `for (let i=0; i<n; i++)` (chỉ khác type) |
| `foreach` | `foreach (var x in list)` | `for (const x of arr)` |
| `while` | giống hệt | giống hệt |
| LINQ Where | `.Where(x => x > 0)` | `.filter(x => x > 0)` |
| LINQ Select | `.Select(x => x*2)` | `.map(x => x*2)` |

## Code mẫu

Tạo `03-conditions-loops.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 3 — Conditions & Loops</title>
  <style>
    body { font-family: sans-serif; padding: 24px; max-width: 800px; margin: 0 auto; line-height: 1.6; }
    .out { background: #f3f4f6; padding: 12px; border-left: 4px solid #2563eb; margin: 8px 0; white-space: pre-wrap; font-family: monospace; }
    h2 { color: #2563eb; }
  </style>
</head>
<body>
  <h1>Conditions & Loops Demo</h1>
  <div id="output"></div>

  <script>
    const out = document.getElementById('output');
    function print(title, value) {
      const div = document.createElement('div');
      div.className = 'out';
      div.innerHTML = `<strong>${title}</strong>\n${value}`;
      out.appendChild(div);
    }

    // ===== 1. if / else if / else =====
    const score = 85;
    let grade;
    if (score >= 90) grade = 'A';
    else if (score >= 80) grade = 'B';
    else if (score >= 70) grade = 'C';
    else grade = 'F';
    print('Grade (if):', `score=${score} → ${grade}`);

    // ===== 2. Ternary =====
    const status = score >= 50 ? 'PASS' : 'FAIL';
    print('Ternary:', `status=${status}`);

    // ===== 3. switch =====
    const day = 3;
    let dayName;
    switch (day) {
      case 1: dayName = 'Hai'; break;
      case 2: dayName = 'Ba'; break;
      case 3: dayName = 'Tư'; break;
      default: dayName = '?';
    }
    print('Switch:', `day=${day} → Thứ ${dayName}`);

    // ===== 4. for cổ điển =====
    let sum = 0;
    for (let i = 1; i <= 100; i++) sum += i;
    print('Sum 1..100:', sum);

    // ===== 5. for...of mảng =====
    const fruits = ['apple', 'banana', 'cherry'];
    const lines = [];
    for (const fruit of fruits) lines.push(`- ${fruit}`);
    print('for...of array:', lines.join('\n'));

    // ===== 6. for...of với entries (cả index) =====
    const indexed = [];
    for (const [i, fruit] of fruits.entries()) {
      indexed.push(`${i}. ${fruit}`);
    }
    print('for...of entries:', indexed.join('\n'));

    // ===== 7. for...in object =====
    const user = { name: 'An', age: 25, city: 'HN' };
    const props = [];
    for (const key in user) props.push(`${key} = ${user[key]}`);
    print('for...in object:', props.join('\n'));

    // ===== 8. Object.entries =====
    const props2 = [];
    for (const [k, v] of Object.entries(user)) props2.push(`${k}: ${v}`);
    print('Object.entries():', props2.join('\n'));

    // ===== 9. break / continue =====
    const evens = [];
    for (let i = 1; i <= 20; i++) {
      if (i > 15) break;       // dừng khi quá 15
      if (i % 2 !== 0) continue; // bỏ qua số lẻ
      evens.push(i);
    }
    print('Even 1..15:', evens.join(', '));

    // ===== 10. Nested loop - bảng cửu chương =====
    const table = [];
    for (let i = 2; i <= 5; i++) {
      const row = [];
      for (let j = 1; j <= 5; j++) {
        row.push(`${i}×${j}=${i*j}`);
      }
      table.push(row.join('  '));
    }
    print('Multiplication table:', table.join('\n'));

    // ===== 11. Object lookup thay switch =====
    const messages = {
      success: 'Thành công ✅',
      error:   'Có lỗi ❌',
      pending: 'Đang xử lý ⏳',
    };
    const result = messages['success'] ?? 'Không xác định';
    print('Object lookup:', result);
  </script>
</body>
</html>
```

## Thực hành

### Bài 1 — Warm-up (~5 phút)

Trong DevTools Console, đoán kết quả trước khi Enter:

```javascript
if ("0") console.log("a"); else console.log("b");  // a hay b?
if (0) console.log("a"); else console.log("b");
if ([]) console.log("a"); else console.log("b");
if ({}) console.log("a"); else console.log("b");
if (null) console.log("a"); else console.log("b");

// Đếm chữ 'a' trong chuỗi
let s = "JavaScript là ngôn ngữ của internet";
let count = 0;
for (const ch of s) {
  if (ch.toLowerCase() === 'a') count++;
}
console.log('Số "a":', count);
```

### Bài 2 — Bài chính: To-do List (~40 phút)

Tạo folder `todo-app/` với 3 file. Đây là project kinh điển để học JS.

**`index.html`**:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>To-do List</title>
  <link rel="stylesheet" href="style.css" />
  <script src="app.js" defer></script>
</head>
<body>
  <main>
    <h1>📝 To-do List</h1>

    <form id="todo-form">
      <input type="text" id="todo-input" placeholder="Nhập việc cần làm..." required />
      <button type="submit">Thêm</button>
    </form>

    <ul id="todo-list"></ul>

    <p id="counter"></p>
    <button id="clear-done" type="button">Xóa các việc đã xong</button>
  </main>
</body>
</html>
```

**`style.css`** — tự thiết kế (vận dụng GĐ2).

**`app.js`** — Yêu cầu:

1. **State**: 1 mảng `todos`. Mỗi todo là object: `{ id, text, done }`.
2. **Add** — submit form:
   - Lấy giá trị input.
   - Nếu rỗng → bỏ qua.
   - Tạo todo mới, push vào `todos`.
   - Clear input.
   - Re-render danh sách.
3. **Render**: function `render()`:
   - Xóa nội dung `<ul>` cũ.
   - Dùng `for...of` duyệt `todos`, mỗi todo tạo `<li>` chứa:
     - Checkbox tick/un-tick → toggle `done`.
     - Text (gạch ngang nếu `done`).
     - Button "Xóa" → xóa todo khỏi mảng.
   - Cập nhật counter: `"X / Y việc đã xong"`.
4. **Clear done** — button → lọc `todos`, giữ lại những cái chưa done.
5. **localStorage** — mỗi khi `todos` thay đổi, lưu lại; khi page load, đọc ra:
   ```javascript
   const STORAGE_KEY = 'my-todos';
   todos = JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
   // ... sau mỗi thay đổi:
   localStorage.setItem(STORAGE_KEY, JSON.stringify(todos));
   ```

Skeleton:

```javascript
const STORAGE_KEY = 'my-todos';
let todos = JSON.parse(localStorage.getItem(STORAGE_KEY) ?? '[]');

const form = document.getElementById('todo-form');
const input = document.getElementById('todo-input');
const list = document.getElementById('todo-list');
const counter = document.getElementById('counter');

function save() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(todos));
}

function render() {
  list.innerHTML = '';
  for (const todo of todos) {
    const li = document.createElement('li');
    // ... build li
    list.appendChild(li);
  }

  // counter
  let doneCount = 0;
  for (const t of todos) {
    if (t.done) doneCount++;
  }
  counter.textContent = `${doneCount} / ${todos.length} việc đã xong`;
}

form.addEventListener('submit', (e) => {
  e.preventDefault();
  const text = input.value.trim();
  if (!text) return;
  todos.push({ id: Date.now(), text, done: false });
  input.value = '';
  save();
  render();
});

// ... handler clear-done, toggle, delete

render();
```

### Bài 3 — Thử thách (optional)

- Thêm filter buttons: "Tất cả" / "Chưa xong" / "Đã xong" — show subset của todos.
- Cho phép edit text khi double-click vào todo.
- Sắp xếp: chưa xong lên đầu, đã xong xuống cuối.
- Hiển thị thời gian thêm bằng `new Date(todo.id).toLocaleString('vi-VN')`.

## Tự kiểm tra

- [ ] Tôi viết được `if`/`else if`/`else` để xếp loại nhiều bậc.
- [ ] Tôi dùng ternary thay if-else đơn giản khi phù hợp.
- [ ] Tôi biết phân biệt `for`, `for...of`, `for...in`.
- [ ] Tôi KHÔNG dùng `for...in` cho array.
- [ ] Tôi dùng `Object.entries()` khi cần cả key và value object.
- [ ] Tôi viết được vòng lặp lồng nhau.
- [ ] Tôi biết thay `switch` bằng object lookup khi phù hợp.

## Tham khảo

- MDN — Control flow: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Control_flow_and_error_handling>
- MDN — Loops and iteration: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration>
- JavaScript.info — Conditional branching: <https://javascript.info/ifelse>

---

⬅ [Bài 2: Biến, kiểu dữ liệu, toán tử](./02-bien-kieu-du-lieu-toan-tu.md) &nbsp;|&nbsp; ➡ [Bài 4: Function và arrow function](./04-function-va-arrow-function.md)
