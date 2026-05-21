# Giai đoạn 4 - Bài 1: ES6+ syntax — destructuring, spread, template literal, optional chaining

## Mục tiêu

Bài này tổng hợp **mọi cú pháp ES6+ bạn sẽ gặp hàng ngày** trong code Vue. Đa số đã chạm ở GĐ3 — bài này gom lại + đào sâu các pattern thực tế.

Sau bài bạn sẽ:

- Sử dụng **destructuring** nâng cao: rename, default, nested, rest pattern.
- Sử dụng **spread** cho mọi tình huống: array, object, function call.
- Viết **template literal** với tagged function (giới thiệu).
- Sử dụng **optional chaining `?.`** với function call và array access.
- Sử dụng **nullish coalescing `??`** và **logical assignment** (`??=`, `||=`, `&&=`).
- Biết **short-circuit evaluation** và pattern dùng để viết code ngắn.
- Sử dụng `for...of` với destructuring kết hợp.

## Lý thuyết

### 1. Destructuring nâng cao

#### Object — rename + default + nested

```javascript
const response = {
  data: {
    user: {
      id: 1,
      name: 'An',
      profile: { city: 'HN' },
    },
  },
  meta: { total: 100 },
};

// Lấy nhiều cấp trong 1 dòng
const {
  data: {
    user: { id, name, profile: { city } },
  },
  meta: { total },
} = response;

console.log(id, name, city, total);  // 1 An HN 100

// Đổi tên + default
const { data: { user: u = {} } = {} } = response;

// Trong function param (cực phổ biến)
function showUser({ name, age = 0, role = 'guest' } = {}) {
  console.log(name, age, role);
}
showUser({ name: 'An', age: 25 });   // 'An' 25 'guest'
showUser();                          // undefined 0 'guest' - nhờ = {}
```

#### Array — skip + rest

```javascript
const colors = ['red', 'green', 'blue', 'yellow', 'purple'];

const [first, , third] = colors;
const [head, ...tail] = colors;       // head='red', tail=array 4 phần tử
const [, , ...rest] = colors;         // bỏ 2 phần tử đầu

// Swap
let a = 1, b = 2;
[a, b] = [b, a];

// Tuple-like
function divmod(n, d) {
  return [Math.floor(n / d), n % d];
}
const [quotient, remainder] = divmod(17, 5);   // 3, 2
```

#### Kết hợp với `for...of`

```javascript
const orders = [
  { id: 1, total: 100 },
  { id: 2, total: 200 },
];

for (const { id, total } of orders) {
  console.log(id, total);
}

// Index + value
for (const [i, order] of orders.entries()) {
  console.log(i, order.id);
}

// Object → entries
const config = { host: 'localhost', port: 5432 };
for (const [key, val] of Object.entries(config)) {
  console.log(`${key} = ${val}`);
}
```

### 2. Spread `...` — Mọi nơi

#### Array

```javascript
const a = [1, 2, 3];
const b = [4, 5, 6];

const merged = [...a, ...b];      // [1,2,3,4,5,6]
const inserted = [0, ...a, 99];   // [0,1,2,3,99]
const copy = [...a];               // shallow copy
const reversed = [...a].reverse(); // không mutate a

// Convert iterable → array
const str = "abc";
const chars = [...str];           // ['a','b','c']

const set = new Set([1,2,3,3,2]);
const unique = [...set];          // [1,2,3]

// Function call - rải array làm args
const nums = [1, 5, 3, 9, 2];
Math.max(...nums);                // 9
```

#### Object

```javascript
const user = { name: 'An', age: 25 };
const updated = { ...user, age: 26 };           // override age
const extended = { ...user, role: 'admin' };
const removed = (({ age, ...rest }) => rest)(user); // bỏ age (immutable)

// Merge nhiều object - cái sau ghi đè
const a = { x: 1, y: 2 };
const b = { y: 99, z: 3 };
const merged = { ...a, ...b };    // { x:1, y:99, z:3 }

// Conditional spread
const flag = true;
const obj = {
  base: 1,
  ...(flag && { extra: 'yes' }),  // nếu flag → thêm extra
};
```

### 3. Template Literal — Nâng cao

#### Multi-line

```javascript
const html = `
  <div class="card">
    <h3>${user.name}</h3>
    <p>Tuổi: ${user.age}</p>
  </div>
`;
```

#### Expression bên trong `${}`

```javascript
const msg = `Tổng: ${items.reduce((s, i) => s + i.price, 0).toLocaleString('vi-VN')}đ`;
const status = `Bạn ${age >= 18 ? 'đủ tuổi' : 'chưa đủ tuổi'}`;
```

#### Tagged template (advanced, ít dùng nhưng nên biết)

```javascript
function highlight(strings, ...values) {
  return strings.reduce((result, str, i) => {
    const val = values[i] !== undefined ? `<mark>${values[i]}</mark>` : '';
    return result + str + val;
  }, '');
}

const name = 'An';
const age = 25;
const html = highlight`Tên: ${name}, tuổi: ${age}`;
// "Tên: <mark>An</mark>, tuổi: <mark>25</mark>"
```

Tagged template được dùng trong các thư viện CSS-in-JS (styled-components), SQL builder…

### 4. Optional Chaining `?.` — Mở rộng

#### Property access

```javascript
const user = null;
user?.name              // undefined (không lỗi)
user?.profile?.city     // undefined
```

#### Function call

```javascript
const obj = { someMethod: null };

obj.someMethod();       // ❌ TypeError
obj.someMethod?.();     // ✅ undefined - skip nếu method null/undefined

// Hữu ích cho callback optional
function process(data, onSuccess) {
  // ... logic
  onSuccess?.(data);    // chỉ gọi nếu có
}
```

#### Array access

```javascript
const arr = null;
arr[0];                 // ❌ TypeError
arr?.[0];               // ✅ undefined
```

#### Kết hợp `??`

```javascript
const city = response?.data?.user?.profile?.city ?? 'Unknown';
```

### 5. Nullish coalescing `??`

```javascript
// || trả về fallback khi value là FALSY (0, "", false, null, undefined, NaN)
const a = 0 || 10;        // 10 (mất 0!)
const b = "" || 'default';// 'default' (mất "")

// ?? CHỈ trả về fallback khi null/undefined
const c = 0 ?? 10;        // 0 ✅
const d = "" ?? 'default';// "" ✅
const e = null ?? 'def';  // 'def'
const f = undefined ?? 1; // 1
```

**Khi nào dùng `||` vs `??`?**

| Trường hợp | Dùng |
|---|---|
| Default cho string không rỗng | `?? "default"` |
| Default cho number cho phép 0 | `?? 0` |
| Default cho object | `?? {}` |
| Thực sự muốn fallback cả falsy | `||` |

### 6. Logical assignment (ES2021)

```javascript
let x;

// Old way
if (x === null || x === undefined) x = 10;

// New: nullish assignment
x ??= 10;     // x = x ?? 10

// OR assignment
let y = 0;
y ||= 5;      // y = y || 5 → y = 5 (vì 0 falsy)

// AND assignment
let z = 10;
z &&= 20;     // z = z && 20 → z = 20 (vì 10 truthy)
```

Cú pháp tương tự `+=`, `-=`. Ngắn gọn.

### 7. Short-circuit evaluation — Viết code ngắn

```javascript
// Conditional execution
isLoggedIn && showWelcome();
// Tương đương: if (isLoggedIn) showWelcome();

// Default value
const name = userName || 'Anonymous';

// Conditional object property
const config = {
  base: true,
  ...(debugMode && { logs: 'verbose' }),
  ...(prod && { minified: true }),
};

// Conditional array item
const tags = [
  'common',
  isVip && 'vip',         // nếu false → 'false' (vào array)
  isAdmin && 'admin',
].filter(Boolean);          // bỏ falsy
// ['common', 'vip', 'admin'] hoặc subset

// Render trong template (Vue/React)
{isLoading && <Spinner />}
```

### 8. Numeric Separators (ES2021)

```javascript
const oneMillion = 1_000_000;          // dễ đọc
const phone = 0901_234_567;
const hex = 0xFF_FF_FF;
const binary = 0b1010_1100;
```

Chỉ là cú pháp đẹp — không ảnh hưởng giá trị.

### 9. `Array.at()` (ES2022)

```javascript
const arr = [1, 2, 3, 4, 5];

arr.at(-1);       // 5 (phần tử cuối) - tiện hơn arr[arr.length - 1]
arr.at(-2);       // 4
arr.at(0);        // 1
arr.at(100);      // undefined
```

### 10. Non-mutating array methods (ES2023)

Phiên bản **không mutate** của `sort`, `reverse`, `splice`:

```javascript
const arr = [3, 1, 2];

const sorted = arr.toSorted();         // [1,2,3] - không sửa arr
const reversed = arr.toReversed();     // [2,1,3]
const spliced = arr.toSpliced(0, 1);   // [1,2] - như splice nhưng trả new array
const withChange = arr.with(0, 99);    // [99, 1, 2] - thay index 0 = 99
```

Trước đây phải `[...arr].sort()` — giờ có method native.

## Mô tả & Giải thích

### Pattern thực tế trong Vue

```javascript
// 1. Component props destructure với default
function setup({ title = 'Default', items = [] }) {
  // ...
}

// 2. Update state immutable
const newTodos = [...todos, newTodo];                       // thêm
const filtered = todos.filter(t => t.id !== id);           // xóa
const updated = todos.map(t => t.id === id ? { ...t, done: true } : t);  // sửa

// 3. Conditional class binding
const cardClass = ['card', isActive && 'active', isError && 'error']
  .filter(Boolean)
  .join(' ');

// 4. Safe API access
const username = response?.data?.user?.username ?? 'Guest';

// 5. Lazy default
const config = userConfig ?? defaultConfig;
```

### Spread vs Object.assign vs structuredClone

```javascript
const orig = { a: 1, b: { c: 2 } };

// Spread - shallow
const s1 = { ...orig };
s1.a = 99;
console.log(orig.a);   // 1 (OK)
s1.b.c = 99;
console.log(orig.b.c); // 99 ❌ (b là reference)

// Object.assign - shallow (giống spread)
const s2 = Object.assign({}, orig);

// structuredClone - deep (ES2022)
const d = structuredClone(orig);
d.b.c = 99;
console.log(orig.b.c); // không đổi ✅

// JSON copy - deep nhưng mất Date/function
const d2 = JSON.parse(JSON.stringify(orig));
```

### Tin tốt cho dev .NET — Cú pháp song ánh

| JS hiện đại | C# tương đương |
|---|---|
| `const { name, age } = user` | `var (name, age) = (user.Name, user.Age)` |
| `{...obj, x: 1}` | `obj with { X = 1 }` (records) |
| `arr?.[0]?.name ?? "n/a"` | `arr?[0]?.Name ?? "n/a"` |
| `x ??= 10` | `x ??= 10` |
| `` `Hi ${name}` `` | `$"Hi {name}"` |
| Spread args `f(...arr)` | params spreading qua array (không trực tiếp) |
| `[...new Set(arr)]` | `arr.Distinct().ToArray()` |

C# 9+ đang dần học theo JS — record, with-expression, pattern matching… Hai ngôn ngữ ngày càng giống.

## Code mẫu

Tạo `01-es6.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 1 — ES6+ Syntax</title>
  <style>
    body { font-family: monospace; padding: 24px; max-width: 900px; margin: 0 auto; line-height: 1.6; }
    .out { background: #f3f4f6; padding: 10px; border-left: 4px solid #2563eb; margin: 6px 0; white-space: pre-wrap; }
    h2 { color: #2563eb; font-family: sans-serif; }
  </style>
</head>
<body>
  <h1>ES6+ Syntax Demo</h1>
  <div id="output"></div>

  <script>
    const out = document.getElementById('output');
    const log = (label, val) => {
      const d = document.createElement('div');
      d.className = 'out';
      d.innerHTML = `<strong>${label}:</strong>\n${
        typeof val === 'string' ? val : JSON.stringify(val, null, 2)
      }`;
      out.appendChild(d);
    };

    // ===== 1. Destructuring nâng cao =====
    const response = {
      data: { user: { id: 1, name: 'An', profile: { city: 'HN' } } },
      meta: { total: 100 },
    };
    const {
      data: { user: { id, name, profile: { city } } },
      meta: { total },
    } = response;
    log('Nested destructure', { id, name, city, total });

    // ===== 2. Default trong destructure =====
    function greet({ name = 'Khách', role = 'user' } = {}) {
      return `Hi ${name} (${role})`;
    }
    log('greet()', greet());
    log('greet({name:"An"})', greet({ name: 'An' }));

    // ===== 3. Spread array =====
    const a = [1, 2, 3];
    const b = [4, 5, 6];
    log('Spread merge', [...a, ...b]);
    log('Spread insert', [0, ...a, 99]);
    log('Math.max', Math.max(...a, ...b));
    log('Set unique', [...new Set([1, 2, 2, 3, 3, 3])]);

    // ===== 4. Spread object =====
    const user = { name: 'An', age: 25 };
    const debug = true;
    const built = {
      ...user,
      role: 'admin',
      ...(debug && { logs: 'on' }),
    };
    log('Conditional spread', built);

    // ===== 5. Optional chaining =====
    const u = null;
    log('u?.name', u?.name);
    log('u?.method?.()', u?.method?.());

    const data = { items: null };
    log('data?.items?.[0]?.name ?? "n/a"',
      data?.items?.[0]?.name ?? 'n/a');

    // ===== 6. ?? vs || =====
    log('0 || "fallback"', 0 || 'fallback');   // 'fallback'
    log('0 ?? "fallback"', 0 ?? 'fallback');   // 0
    log('"" ?? "default"', '' ?? 'default');   // ''
    log('null ?? "def"', null ?? 'def');       // 'def'

    // ===== 7. Logical assignment =====
    let config = {};
    config.timeout ??= 5000;
    config.retries ??= 3;
    log('Logical assign', config);

    // ===== 8. Tagged template =====
    function highlight(strings, ...values) {
      return strings.reduce((acc, s, i) =>
        acc + s + (values[i] !== undefined ? `<mark>${values[i]}</mark>` : ''),
      '');
    }
    log('Tagged template', highlight`Hi ${name}, age ${total}`);

    // ===== 9. ES2022 .at() =====
    const arr = [10, 20, 30, 40];
    log('arr.at(-1)', arr.at(-1));
    log('arr.at(0)', arr.at(0));

    // ===== 10. ES2023 non-mutating =====
    const orig = [3, 1, 2];
    log('toSorted (gốc giữ)', orig.toSorted?.() ?? '(ES2023 chưa support)');
    log('orig sau toSorted', orig);

    // ===== 11. Numeric separators =====
    const big = 1_000_000;
    const phone = 84_901_234_567;
    log('big', big);
    log('phone', phone);

    // ===== 12. Conditional array build =====
    const isVip = true;
    const isAdmin = false;
    const tags = [
      'user',
      isVip && 'vip',
      isAdmin && 'admin',
    ].filter(Boolean);
    log('Conditional tags', tags);
  </script>
</body>
</html>
```

## Thực hành

### Bài 1 — Warm-up (~10 phút)

Trong Console, viết 1 dòng cho mỗi yêu cầu:

```javascript
const order = {
  id: 1,
  customer: { name: 'An', email: 'a@b.c' },
  items: [
    { name: 'Laptop', qty: 1, price: 25000000 },
    { name: 'Mouse',  qty: 2, price: 350000 },
  ],
  meta: { createdAt: '2026-05-21' },
};

// 1. Destructure để lấy name của customer và mảng items trong 1 dòng
const { customer: { name }, items } = order;

// 2. Lấy item đầu tiên với destructure
const [first] = items;

// 3. Spread - copy order và sửa createdAt thành hôm nay
const updated = { ...order, meta: { ...order.meta, createdAt: '2026-05-22' } };

// 4. Tổng tiền (1 dòng)
const total = items.reduce((s, i) => s + i.qty * i.price, 0);

// 5. Optional chaining: lấy zipcode (không tồn tại) với default '00000'
const zip = order?.customer?.address?.zipcode ?? '00000';

// 6. Array.at: lấy item cuối
const last = items.at(-1);

// 7. Tagged template — viết function `vnd(strings, ...vals)` format mọi số trong template thành VND
function vnd(s, ...v) {
  return s.reduce((acc, str, i) =>
    acc + str + (typeof v[i] === 'number' ? v[i].toLocaleString('vi-VN') + 'đ' : v[i] ?? ''),
  '');
}
vnd`Tổng tiền là ${total}`;  // "Tổng tiền là 25.700.000đ"
```

### Bài 2 — Bài chính: Refactor "code cũ" → "ES6+" (~30 phút)

Cho file `legacy.js`:

```javascript
// CODE CŨ
function buildUser(name, age, options) {
  if (options === undefined) options = {};
  var role = options.role !== undefined ? options.role : 'user';
  var active = options.active !== undefined ? options.active : true;

  return {
    name: name,
    age: age,
    role: role,
    active: active,
    fullInfo: 'User ' + name + ', age ' + age + ', role ' + role,
  };
}

function processOrders(orders) {
  var result = [];
  for (var i = 0; i < orders.length; i++) {
    var order = orders[i];
    if (order.status === 'paid') {
      var copy = {
        id: order.id,
        total: order.total * 1.1,
      };
      if (order.customer) {
        copy.customerName = order.customer.name;
      } else {
        copy.customerName = 'Unknown';
      }
      result.push(copy);
    }
  }
  return result;
}

function mergeConfig(base, override) {
  var result = {};
  for (var key in base) result[key] = base[key];
  for (var key in override) result[key] = override[key];
  return result;
}

function getFirstAndRest(arr) {
  if (arr.length === 0) return { first: null, rest: [] };
  return {
    first: arr[0],
    rest: arr.slice(1),
  };
}
```

Refactor sang `modern.js`:

1. `buildUser`: dùng destructure trong param với default + shorthand + template literal.
2. `processOrders`: dùng `.filter().map()` + spread + optional chaining + `??`.
3. `mergeConfig`: 1 dòng với spread.
4. `getFirstAndRest`: dùng array destructure với rest.

Kỳ vọng: code mới ngắn ~50%, dễ đọc hơn.

### Bài 3 — Thử thách (optional)

Viết hàm `pick(obj, keys)` lấy 1 subset object — không mutate:

```javascript
pick({ a: 1, b: 2, c: 3 }, ['a', 'c']);   // { a: 1, c: 3 }
```

Viết hàm `omit(obj, keys)` ngược lại — bỏ keys:

```javascript
omit({ a: 1, b: 2, c: 3 }, ['b']);        // { a: 1, c: 3 }
```

Gợi ý dùng spread + destructure.

## Tự kiểm tra

- [ ] Tôi destructure được object nhiều cấp với rename + default.
- [ ] Tôi dùng destructure trong function parameter thoải mái.
- [ ] Tôi spread array/object để clone/merge không mutate.
- [ ] Tôi dùng `?.` cho property access, function call, array access.
- [ ] Tôi phân biệt khi nào dùng `??` vs `||`.
- [ ] Tôi dùng `??=` thay vì `if (x === undefined) x = ...`.
- [ ] Tôi viết template literal nhiều dòng với expression bên trong `${}`.

## Tham khảo

- MDN — Destructuring assignment: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment>
- MDN — Spread syntax: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax>
- MDN — Optional chaining: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining>
- MDN — Nullish coalescing: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing>

---

⬅ [Giai đoạn 3 - Bài 7: Truthy/Falsy](../03-javascript-can-ban/07-truthy-falsy-scope-hoisting.md) &nbsp;|&nbsp; ➡ [Bài 2: Module import/export](./02-module-import-export.md)
