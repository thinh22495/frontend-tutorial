# Giai đoạn 3 - Bài 6: Object và JSON

## Mục tiêu

Sau bài này bạn sẽ:

- Tạo, đọc, sửa **object** trong JavaScript.
- Phân biệt 2 cách truy cập: **dot notation** (`obj.key`) vs **bracket notation** (`obj['key']`).
- Biết các phương thức quan trọng: `Object.keys`, `Object.values`, `Object.entries`, `Object.assign`.
- Sử dụng **shorthand property** và **computed property name**.
- Sử dụng **destructuring** để tách object thành biến.
- Hiểu **JSON** — định dạng dữ liệu quan trọng nhất của web.
- Sử dụng `JSON.stringify` và `JSON.parse`.
- Biết **shallow copy** vs **deep copy** — và cách `structuredClone` giải quyết.

## Lý thuyết

### 1. Khái niệm Object

Object trong JS = tập hợp các **cặp key-value**. Linh hoạt hơn class của C# rất nhiều — không cần khai báo trước, thêm/xóa property tự do.

```javascript
const user = {
  name: 'An',
  age: 25,
  email: 'an@vhec.vn',
  isActive: true,
};
```

So với C#:

```csharp
// C# - phải định nghĩa class trước
var user = new { Name = "An", Age = 25, Email = "..." };  // anonymous object
```

JS object ≈ C# anonymous type — nhưng có thể sửa, thêm property bất kỳ lúc nào.

### 2. Truy cập property

#### Dot notation (phổ biến)

```javascript
user.name        // 'An'
user.age = 26;   // sửa
user.city = 'HN'; // thêm property mới
```

#### Bracket notation (khi key động hoặc có ký tự đặc biệt)

```javascript
user['name']     // 'An'

const key = 'age';
user[key]        // 25 - key động

const data = { 'first-name': 'An' };  // key có dấu gạch ngang
data['first-name']    // 'An'
data.first-name       // ❌ SyntaxError
```

**Quy tắc**: dùng `.` khi key là identifier hợp lệ, dùng `[]` khi cần key động.

### 3. Thêm / Xóa property

```javascript
const user = { name: 'An' };

user.age = 25;            // thêm
delete user.age;          // xóa
'age' in user;            // false (sau khi xóa)

Object.keys(user)         // ['name']
Object.values(user)       // ['An']
Object.entries(user)      // [['name','An']]
```

### 4. Lặp qua object

```javascript
const user = { name: 'An', age: 25, city: 'HN' };

// Object.entries + for...of (CHUẨN)
for (const [key, value] of Object.entries(user)) {
  console.log(key, '=', value);
}

// Hoặc forEach
Object.entries(user).forEach(([k, v]) => console.log(k, v));

// for...in (chỉ key)
for (const key in user) {
  console.log(key, user[key]);
}
```

### 5. Shorthand property — Cú pháp ngắn

Khi biến và key trùng tên:

```javascript
const name = 'An';
const age = 25;

// Trước
const user1 = { name: name, age: age };

// Sau (ES6)
const user2 = { name, age };  // tương đương
```

Cực kỳ phổ biến trong code hiện đại.

### 6. Computed property name — Key động

```javascript
const dynamicKey = 'role';
const user = {
  name: 'An',
  [dynamicKey]: 'admin',     // tương đương { name: 'An', role: 'admin' }
  [`is${dynamicKey}`]: true, // 'isrole': true
};
```

Hữu ích khi build object từ data động.

### 7. Method — Function trong object

```javascript
const user = {
  name: 'An',

  // Cách 1: gán function expression
  greet: function() {
    return `Hi, I'm ${this.name}`;
  },

  // Cách 2: shorthand method (ES6) - dùng phổ biến
  sayHi() {
    return `Hi, I'm ${this.name}`;
  },

  // Cách 3: arrow function - CẨN THẬN với this
  greetArrow: () => `Hi, I'm ${this?.name ?? '?'}`,   // this = ngoài object
};

user.greet();    // "Hi, I'm An"
user.sayHi();    // "Hi, I'm An"
user.greetArrow(); // "Hi, I'm ?" - vì arrow this không phải user
```

### 8. Spread `...` với object — Copy / merge

```javascript
const user = { name: 'An', age: 25 };
const copy = { ...user };                     // shallow copy
const updated = { ...user, age: 26 };         // override age
const extended = { ...user, role: 'admin' };  // thêm property

const a = { x: 1, y: 2 };
const b = { y: 99, z: 3 };
const merged = { ...a, ...b };  // { x:1, y:99, z:3 } - b override a
```

> **Liên tưởng C#**: ≈ `with` expression của C# records.

### 9. Destructuring — Tách object thành biến

```javascript
const user = { name: 'An', age: 25, city: 'HN' };

// Trước
const name1 = user.name;
const age1 = user.age;

// Sau (ES6)
const { name, age } = user;
console.log(name, age);  // 'An' 25

// Đổi tên biến
const { name: userName, age: userAge } = user;

// Default value
const { name, role = 'user' } = user;  // role = 'user' vì user không có

// Lấy phần còn lại với rest
const { name, ...others } = user;
console.log(others);  // { age: 25, city: 'HN' }

// Nested destructuring
const order = { id: 1, customer: { name: 'An', email: 'a@b.c' } };
const { customer: { name, email } } = order;
```

#### Destructuring trong tham số function (CỰC PHỔ BIẾN)

```javascript
// Thay vì:
function greet(user) {
  return `Hi ${user.name}, age ${user.age}`;
}

// Viết:
function greet({ name, age }) {
  return `Hi ${name}, age ${age}`;
}

greet({ name: 'An', age: 25 });
```

Trong Vue, mọi component nhận `props` đều destructure như vậy.

#### Destructuring array

```javascript
const colors = ['red', 'green', 'blue'];

const [first, second, third] = colors;
const [r, , b] = colors;        // skip green
const [head, ...tail] = colors; // head='red', tail=['green','blue']

// Swap biến
let a = 1, b = 2;
[a, b] = [b, a];
```

### 10. JSON — JavaScript Object Notation

JSON là **format text** mô tả dữ liệu — y hệt object literal JS nhưng có vài giới hạn:

```json
{
  "name": "An",
  "age": 25,
  "isActive": true,
  "tags": ["admin", "vip"],
  "address": {
    "city": "HN",
    "zip": "10000"
  },
  "spouse": null
}
```

**Khác biệt so với JS object**:
- Key **bắt buộc** trong dấu ngoặc kép.
- String dùng `"` (không phải `'`).
- Không có comment.
- Không có `undefined`, `function`, `Symbol`, `Date`.
- Không có trailing comma.

JSON là **lingua franca** của web — mọi API .NET trả về JSON, mọi frontend đọc JSON.

### 11. JSON.stringify — Object → JSON string

```javascript
const user = { name: 'An', age: 25 };

JSON.stringify(user);
// '{"name":"An","age":25}'

// Pretty print với indent
JSON.stringify(user, null, 2);
/*
{
  "name": "An",
  "age": 25
}
*/

// Filter property
JSON.stringify(user, ['name']);  // '{"name":"An"}'
JSON.stringify(user, (key, value) => {
  if (key === 'password') return undefined; // bỏ password
  return value;
});
```

**Cẩn thận**: `function`, `undefined`, `Symbol` sẽ **bị mất** khi stringify:

```javascript
const obj = { name: 'An', fn: () => 1, age: undefined };
JSON.stringify(obj);  // '{"name":"An"}'
```

### 12. JSON.parse — JSON string → Object

```javascript
const json = '{"name":"An","age":25}';
const user = JSON.parse(json);

console.log(user.name);   // 'An'

// Date không tự convert - phải reviver
const data = '{"date":"2026-05-21"}';
const parsed = JSON.parse(data, (key, value) => {
  if (key === 'date') return new Date(value);
  return value;
});
```

**Lỗi khi parse JSON sai**:

```javascript
JSON.parse('{name: "An"}');  // ❌ SyntaxError - key cần ngoặc kép
JSON.parse("{'name':'An'}"); // ❌ SyntaxError - phải dùng "
JSON.parse('hello');         // ❌ SyntaxError
```

Trong production: luôn `try/catch` quanh `JSON.parse`:

```javascript
function safeParse(json) {
  try {
    return JSON.parse(json);
  } catch {
    return null;
  }
}
```

### 13. Shallow copy vs Deep copy

```javascript
const original = {
  name: 'An',
  address: { city: 'HN' },
};

// SHALLOW copy
const shallow = { ...original };
shallow.name = 'B';            // OK - không ảnh hưởng original
shallow.address.city = 'HCM';  // ❌ AFFECT original cũng! Vì address là reference

console.log(original.address.city); // 'HCM' - đã thay đổi

// DEEP copy với structuredClone (ES2022 - phổ biến)
const deep = structuredClone(original);
deep.address.city = 'DN';
console.log(original.address.city); // không đổi

// Cách cũ - dùng JSON (đơn giản nhưng có hạn chế)
const deep2 = JSON.parse(JSON.stringify(original));
// Hạn chế: mất Date, function, undefined
```

**Quy tắc**:
- Object phẳng → spread `{...obj}` là đủ.
- Object lồng nhau → `structuredClone(obj)` (modern).
- Cần performance → libraries như `lodash.cloneDeep`.

### 14. `Object.freeze` — Immutable

```javascript
const config = Object.freeze({ API_URL: '/api', TIMEOUT: 5000 });

config.API_URL = '/other';  // silently fails (strict mode: throw)
config.NEW_KEY = 1;         // không thêm được

Object.isFrozen(config);    // true
```

Hữu ích cho hằng số config.

## Mô tả & Giải thích

### Object literal vs Class — Khi nào dùng cái nào?

```javascript
// Object literal - đơn giản, ad-hoc data
const user = { name: 'An', age: 25 };

// Class - khi cần OOP, nhiều instance, có method/inheritance
class User {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
  greet() { return `Hi ${this.name}`; }
}
const u = new User('An', 25);
```

Trong Vue, dùng object literal 99% (data, props, state). Class hiếm khi cần.

### Pattern: Optional chaining + nullish coalescing

```javascript
// Lấy data từ API có thể thiếu nhiều cấp
const city = response?.data?.user?.address?.city ?? 'Unknown';
```

Không có optional chaining, code sẽ crash khi 1 cấp null. Có nó, biểu thức trả về `undefined` → `??` chuyển thành default.

### Map vs Object — Khi nào dùng Map?

JS có cấu trúc `Map` riêng:

```javascript
const map = new Map();
map.set('a', 1);
map.set('b', 2);
map.get('a');   // 1
map.has('a');   // true
map.size;       // 2
map.delete('a');

for (const [key, value] of map) {
  console.log(key, value);
}
```

**Map khác Object**:
- Key có thể là bất kỳ kiểu (object, function), không chỉ string.
- Giữ thứ tự insert.
- `size` property (Object không có).
- Iterate tốt hơn (built-in iterator).

Khi nào dùng Map? Khi key là dynamic và không phải string, hoặc cần kích thước. 90% trường hợp Object là đủ.

### So sánh với .NET

| JS | C# |
|---|---|
| `{ name: 'An', age: 25 }` | `new { Name = "An", Age = 25 }` (anonymous) |
| `obj.name` | `obj.Name` |
| `obj['name']` | `((dynamic)obj).Name` |
| `Object.keys(obj)` | `obj.GetType().GetProperties()` (qua reflection) |
| `Object.entries(obj)` | Reflection |
| Spread `{...a, ...b}` | `a with { ... }` (records) |
| Destructuring | `var (name, age) = (obj.Name, obj.Age);` (tuple decon) |
| `JSON.stringify` | `JsonSerializer.Serialize(obj)` |
| `JSON.parse` | `JsonSerializer.Deserialize<T>(json)` |
| `structuredClone` | Cần code thủ công hoặc lib |

## Code mẫu

Tạo `06-objects.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 6 — Objects & JSON</title>
  <style>
    body { font-family: monospace; padding: 24px; max-width: 900px; margin: 0 auto; line-height: 1.6; }
    .out { background: #f3f4f6; padding: 12px; border-left: 4px solid #2563eb; margin: 6px 0; white-space: pre-wrap; }
    h2 { color: #2563eb; font-family: sans-serif; }
  </style>
</head>
<body>
  <h1>Objects & JSON Demo</h1>
  <div id="output"></div>

  <script>
    const out = document.getElementById('output');
    const print = (label, val) => {
      const d = document.createElement('div');
      d.className = 'out';
      d.innerHTML = `<strong>${label}:</strong>\n${
        typeof val === 'string' ? val : JSON.stringify(val, null, 2)
      }`;
      out.appendChild(d);
    };

    // ===== 1. Tạo object =====
    const user = {
      name: 'An',
      age: 25,
      email: 'an@vhec.vn',
      sayHi() { return `Hi, I'm ${this.name}`; },
    };
    print('user', user);
    print('user.sayHi()', user.sayHi());

    // ===== 2. Thêm/sửa/xóa =====
    user.city = 'HN';
    user.age = 26;
    delete user.email;
    print('Sau thêm city, sửa age, xóa email', user);

    // ===== 3. Object.keys / values / entries =====
    print('Object.keys', Object.keys(user));
    print('Object.values', Object.values(user));
    print('Object.entries', Object.entries(user));

    // ===== 4. Shorthand + computed key =====
    const name = 'Bình';
    const age = 30;
    const role = 'admin';
    const u = {
      name,                         // shorthand
      age,                          // shorthand
      [`is_${role}`]: true,         // computed key
    };
    print('Shorthand + computed', u);

    // ===== 5. Spread / merge =====
    const a = { x: 1, y: 2 };
    const b = { y: 99, z: 3 };
    print('Spread merge', { ...a, ...b });

    // ===== 6. Destructuring =====
    const { name: n1, age: a1, city = 'Unknown' } = user;
    print('Destructure', { n1, a1, city });

    // Destructure trong function param
    function format({ name, age, city }) {
      return `${name}, ${age}t, ${city}`;
    }
    print('format(user)', format(user));

    // ===== 7. JSON.stringify =====
    const data = { name: 'An', age: 25, tags: ['vip','admin'] };
    print('stringify default', JSON.stringify(data));
    print('stringify pretty', JSON.stringify(data, null, 2));

    // ===== 8. JSON.parse =====
    const jsonStr = '{"id":1,"name":"An","scores":[8,9,7]}';
    const parsed = JSON.parse(jsonStr);
    print('parsed', parsed);
    print('parsed.scores[1]', parsed.scores[1]);

    // ===== 9. Shallow vs Deep copy =====
    const orig = { name: 'An', addr: { city: 'HN' } };
    const sh = { ...orig };
    sh.addr.city = 'HCM';  // affect orig
    print('Shallow - orig.addr.city', orig.addr.city);

    const deep = structuredClone(orig);
    deep.addr.city = 'DN';   // không affect orig
    print('Deep clone - orig.addr.city', orig.addr.city);
    print('Deep clone - deep.addr.city', deep.addr.city);

    // ===== 10. Optional chaining + nullish =====
    const response = { data: null };
    const city = response?.data?.user?.addr?.city ?? 'Unknown';
    print('Safe access', city);

    // ===== 11. Real: API response =====
    const apiResponse = `{
      "success": true,
      "data": {
        "user": { "id": 1, "name": "An" },
        "orders": [
          { "id": 101, "total": 250000 },
          { "id": 102, "total": 480000 }
        ]
      }
    }`;
    const res = JSON.parse(apiResponse);
    const { data: { user: u2, orders } } = res;
    const totalSpent = orders.reduce((s, o) => s + o.total, 0);
    print('API parse', { user: u2, totalSpent: totalSpent.toLocaleString('vi-VN') });
  </script>
</body>
</html>
```

## Thực hành

### Bài 1 — Warm-up (~10 phút)

Trong console:

```javascript
const product = {
  id: 1,
  name: 'Laptop',
  price: 25000000,
  specs: {
    cpu: 'i7',
    ram: '16GB',
    storage: '512GB SSD',
  },
  tags: ['gaming', 'workstation'],
};

// 1. Lấy CPU
product.specs.cpu;

// 2. Thêm property "inStock: true"
product.inStock = true;

// 3. Destructure name và price
const { name, price } = product;

// 4. Destructure cpu từ specs (1 dòng)
const { specs: { cpu } } = product;

// 5. Stringify pretty
console.log(JSON.stringify(product, null, 2));

// 6. Convert specs object thành array of "key: value" strings
const specLines = Object.entries(product.specs).map(([k, v]) => `${k}: ${v}`);
// ["cpu: i7", "ram: 16GB", "storage: 512GB SSD"]

// 7. Tạo object mới với price -10%
const discounted = { ...product, price: product.price * 0.9 };
```

### Bài 2 — Bài chính: User Profile Manager (~40 phút)

Tạo folder `profile-manager/` với 3 file. App cho phép quản lý nhiều profile user, lưu vào localStorage.

**Giao diện** (`index.html`):

```html
<main>
  <h1>👤 Profile Manager</h1>

  <form id="profile-form">
    <input id="name" placeholder="Họ tên" required />
    <input id="email" type="email" placeholder="Email" required />
    <input id="age" type="number" placeholder="Tuổi" min="0" max="120" required />
    <select id="role">
      <option value="user">User</option>
      <option value="admin">Admin</option>
      <option value="guest">Guest</option>
    </select>
    <input type="hidden" id="edit-id" />
    <button type="submit" id="submit-btn">Thêm</button>
    <button type="button" id="cancel-btn" hidden>Hủy</button>
  </form>

  <input id="search" placeholder="Tìm theo tên..." />
  <select id="filter-role">
    <option value="">Mọi role</option>
    <option value="user">User</option>
    <option value="admin">Admin</option>
    <option value="guest">Guest</option>
  </select>

  <ul id="profile-list"></ul>

  <h3>Export / Import</h3>
  <button id="export-btn">Export JSON</button>
  <textarea id="import-area" placeholder="Paste JSON để import..." rows="5"></textarea>
  <button id="import-btn">Import JSON</button>
</main>
```

**Yêu cầu** (`app.js`):

1. **State**: 1 mảng `profiles`. Mỗi profile: `{ id, name, email, age, role, createdAt }`.

2. **Load**: khi page load, đọc từ `localStorage.getItem('profiles')`. Nếu chưa có thì `profiles = []`.

3. **Save**: hàm `save()` → `localStorage.setItem('profiles', JSON.stringify(profiles))`.

4. **Render**: hàm `render()`:
   - Filter theo search + role.
   - Sort theo `createdAt` mới nhất trước.
   - Map → HTML `<li>` với nội dung profile và 2 button "Sửa", "Xóa".

5. **Submit form**:
   - Nếu `edit-id` rỗng → thêm mới: tạo profile với `id = Date.now()`, `createdAt = new Date().toISOString()`.
   - Nếu có `edit-id` → update profile có id đó (dùng `map` để tạo array mới).
   - Reset form.

6. **Sửa**: click "Sửa" trên item → fill form với data, set `edit-id`, đổi button thành "Cập nhật", hiện nút "Hủy".

7. **Xóa**: click "Xóa" → `confirm('Xóa?')` → `filter` ra khỏi mảng.

8. **Export**: tạo `Blob` từ `JSON.stringify(profiles, null, 2)`, tạo link download `.json`. Code mẫu:
   ```javascript
   const blob = new Blob([JSON.stringify(profiles, null, 2)], { type: 'application/json' });
   const url = URL.createObjectURL(blob);
   const a = document.createElement('a');
   a.href = url;
   a.download = 'profiles.json';
   a.click();
   URL.revokeObjectURL(url);
   ```

9. **Import**: đọc `<textarea>`, `JSON.parse`, validate là array, gán vào `profiles`. Có `try/catch`.

### Bài 3 — Thử thách (optional)

- Validate email/age — show error gần input.
- "Lưu nháp" — auto save form khi user typing (debounce 500ms) vào key `draft`.
- Bulk delete: checkbox cạnh mỗi profile + button "Xóa các profile đã chọn".
- Statistics ở header: "Tổng X profiles, Y admin, tuổi trung bình Z".

## Tự kiểm tra

- [ ] Tôi tạo, đọc, sửa, xóa property object thoải mái.
- [ ] Tôi dùng destructuring để tách object thành biến.
- [ ] Tôi dùng destructuring trong function parameter.
- [ ] Tôi viết được shorthand property và computed key.
- [ ] Tôi spread object để clone/merge mà không mutate gốc.
- [ ] Tôi dùng `JSON.stringify`/`JSON.parse` cho localStorage.
- [ ] Tôi biết `structuredClone` cho deep copy.
- [ ] Tôi dùng optional chaining `?.` và nullish `??` an toàn.

## Tham khảo

- MDN — Working with objects: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects>
- MDN — Destructuring: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment>
- MDN — JSON: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON>
- JavaScript.info — Objects: <https://javascript.info/object>

---

⬅ [Bài 5: Array methods](./05-array-va-map-filter-reduce.md) &nbsp;|&nbsp; ➡ [Bài 7: Truthy/Falsy, scope, hoisting](./07-truthy-falsy-scope-hoisting.md)
