# Giai đoạn 4 - Bài 2: Module ES (import/export)

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu vì sao **module** là cách tổ chức code chuẩn của JS hiện đại — không còn 1 file `app.js` khổng lồ.
- Sử dụng **`export`** và **`import`**: named export, default export, mixed.
- Phân biệt **ES Modules (ESM)** và **CommonJS (CJS)** — biết khi nào gặp loại nào.
- Cấu hình `<script type="module">` để chạy ES module trong trình duyệt.
- Hiểu **module path** và alias.
- Biết khái niệm **bundler** (Vite, Webpack) — và lý do tồn tại của chúng.
- Sử dụng **dynamic import** `import()` cho code-splitting/lazy load.

## Lý thuyết

### 1. Vì sao cần Module?

Trước module, JS chạy như sau:

```html
<script src="utils.js"></script>
<script src="api.js"></script>
<script src="app.js"></script>
```

Mọi biến trong các file đều **chung global namespace** → xung đột tên, khó test, khó maintain. Khi project lớn, đây là cơn ác mộng.

**ES Modules (ESM)** giải quyết: mỗi file là 1 module **độc lập**, có scope riêng. Chỉ export những gì cần ra ngoài.

> **Liên tưởng .NET**: 1 file `.js` ≈ 1 file `.cs`. `export` ≈ `public`. `import` ≈ `using`. Project trong Vue tổ chức theo module y hệt project .NET.

### 2. `export` — Đưa thứ gì ra ngoài

#### Named export (nhiều thứ/file)

```javascript
// math.js
export const PI = 3.14;
export const E = 2.71;

export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}
```

Hoặc gom cuối file:

```javascript
// math.js
const PI = 3.14;
function add(a, b) { return a + b; }
function multiply(a, b) { return a * b; }

export { PI, add, multiply };

// Có thể rename khi export
export { add as plus, multiply as times };
```

#### Default export (1 thứ/file)

```javascript
// counter.js
export default class Counter {
  constructor() { this.count = 0; }
  inc() { return ++this.count; }
}
```

Mỗi file **chỉ có 1 default export** (nhưng có thể có nhiều named cùng).

#### Re-export — Gom nhiều file thành 1 entry

```javascript
// index.js
export { add, multiply } from './math.js';
export { Counter } from './counter.js';
export * from './utils.js';
export { default as Counter } from './counter.js';
```

Pattern này dùng cho "barrel file" — gom mọi export của folder vào 1 chỗ.

### 3. `import` — Lấy thứ vào file

#### Named import

```javascript
import { add, multiply } from './math.js';

add(2, 3);

// Rename
import { add as plus, multiply as times } from './math.js';

// Import tất cả named exports
import * as math from './math.js';
math.add(2, 3);
math.PI;
```

#### Default import

```javascript
import Counter from './counter.js';
// Tên 'Counter' tự bạn chọn, không cần khớp tên trong file gốc.
import MyCounter from './counter.js'; // cũng OK
```

#### Mixed

```javascript
import Counter, { add, PI } from './math.js';
// default + named cùng lúc
```

#### Side-effect import

```javascript
import './polyfill.js';   // chỉ chạy code trong file, không lấy gì
import './styles.css';    // Vite cho phép import CSS vào JS file
```

### 4. Path resolution

```javascript
// Relative path
import { add } from './math.js';        // cùng folder
import { add } from '../utils/math.js'; // folder cha
import { add } from './math.js';         // file extension BẮT BUỘC trong ESM thuần

// Absolute (npm package)
import Vue from 'vue';
import axios from 'axios';

// Alias (cần bundler config)
import { add } from '@/utils/math';
```

`@/...` là alias trỏ tới `src/` — quy ước phổ biến trong Vue/React project.

### 5. `<script type="module">` — Chạy ESM trong trình duyệt

```html
<!-- Bắt buộc type="module" để dùng import/export -->
<script type="module" src="app.js"></script>

<!-- Hoặc inline -->
<script type="module">
  import { add } from './math.js';
  console.log(add(2, 3));
</script>
```

**Đặc tính khi `type="module"`**:
- `defer` mặc định (chạy sau DOM ready).
- Strict mode tự động.
- `this` không phải `window`.
- Mỗi file có scope riêng (không "rò" biến ra global).
- **CORS bắt buộc** — không mở file bằng `file://` được, phải qua HTTP server.

→ Mở `index.html` bằng Live Server (VS Code extension) để test, không double-click file.

### 6. ESM vs CommonJS — Phân biệt

**CommonJS (CJS)** là module system cũ của Node.js:

```javascript
// CJS
const { add } = require('./math');
module.exports = { Counter };
```

**ESM (ES Modules)** là chuẩn mới:

```javascript
// ESM
import { add } from './math.js';
export { Counter };
```

| | CJS | ESM |
|---|---|---|
| Cú pháp | `require`/`module.exports` | `import`/`export` |
| Sync/Async | Sync | Async (nhưng dùng như sync) |
| Static analysis | Không | Có (cho tree-shaking) |
| Phổ biến ở | Node.js cũ | Trình duyệt + Node.js mới |

Trong khóa này ta **luôn dùng ESM**. CJS chỉ cần biết để đọc code cũ.

### 7. Tree-shaking — Loại bỏ code không dùng

Vì ESM khai báo `import`/`export` ở **top-level**, bundler có thể **phân tích tĩnh** để loại bỏ code không được dùng:

```javascript
// math.js
export function add() {}
export function multiply() {}
export function divide() {}

// app.js
import { add } from './math.js';
add(1, 2);

// Bundle final chỉ chứa `add`, không có multiply/divide.
```

Trong bundle production, mọi function/class không được import sẽ bị xóa → file nhỏ hơn nhiều. Đây là 1 lợi thế lớn của ESM.

### 8. Dynamic Import — Lazy load

`import` thường là **static** (phải ở top, không thể trong if/function). `import()` (như function) là **dynamic**:

```javascript
// Tải module khi cần
button.addEventListener('click', async () => {
  const { default: Chart } = await import('./chart.js');
  new Chart().render();
});
```

Hữu ích cho:
- **Code splitting** — file nặng chỉ load khi cần.
- **Conditional loading** — chỉ load nếu user dùng feature.
- **Route-based splitting** — mỗi route 1 chunk.

Vue Router dùng dynamic import để lazy-load các page:

```javascript
const routes = [
  { path: '/admin', component: () => import('./pages/Admin.vue') },
];
```

### 9. Bundler — Vite/Webpack/Rollup

Trong production, bạn KHÔNG dùng ESM thuần — vì:
- Quá nhiều file → quá nhiều HTTP request → load chậm.
- Không support CSS, image, JSX, Vue SFC như là module.
- Không tree-shake / minify được nếu serve raw.

→ **Bundler** đọc tất cả module, gom thành vài bundle tối ưu:

```
src/
  ├─ app.js          ←┐
  ├─ math.js          ├──→ [bundler] ──→  dist/bundle.min.js
  ├─ utils.js         │
  └─ Component.vue   ←┘
```

Bundler phổ biến hiện nay:

| Bundler | Khi nào dùng |
|---|---|
| **Vite** ⭐ | Vue 3 (chuẩn). Cực nhanh. Sẽ dùng từ GĐ5. |
| Webpack | Project cũ, Vue 2/React cũ. Cấu hình phức tạp. |
| Rollup | Library nhỏ. Tree-shake tốt nhất. |
| esbuild, Parcel | Alternative |

Đến GĐ5 ta sẽ chạm Vite. Bài này chỉ cần biết khái niệm.

## Mô tả & Giải thích

### Tổ chức project tốt

```
src/
├── main.js                # entry point
├── App.vue                # root component
├── components/            # UI components
│   ├── Button.vue
│   ├── Card.vue
│   └── index.js           # barrel export
├── composables/           # reusable hooks
│   ├── useCounter.js
│   └── useFetch.js
├── stores/                # state (Pinia)
│   └── userStore.js
├── api/                   # API calls
│   ├── client.js
│   ├── users.js
│   └── orders.js
├── utils/                 # helpers
│   ├── format.js
│   └── validation.js
└── views/                 # pages
    ├── Home.vue
    └── About.vue
```

Mỗi file = 1 module. Quy tắc:

- 1 file = 1 chức năng/component (single responsibility).
- Export những gì cần dùng ở ngoài, còn lại để private.
- Path tương đối cho cùng module, alias `@/` cho cross-folder.

### Default vs Named — Khi nào dùng cái nào?

**Default export** — file định nghĩa **chính xác 1 thứ chính**:

```javascript
// Button.vue → 1 component → default
// userStore.js → 1 store → default
// MainLayout.vue → 1 layout → default
```

**Named export** — file có nhiều utility cùng category:

```javascript
// format.js → nhiều function (formatDate, formatMoney, formatPhone)
// constants.js → nhiều hằng
// validation.js → nhiều validator
```

Quy ước Vue: **component dùng default**, **utility/composable dùng named**.

### Common pitfalls

#### 1. Quên `type="module"`

```html
<!-- ❌ Lỗi: Cannot use import statement outside a module -->
<script src="app.js"></script>

<!-- ✅ -->
<script type="module" src="app.js"></script>
```

#### 2. Mở file bằng `file://`

Chrome chặn ESM khi load qua `file://` (CORS). Bạn cần serve HTTP:

- VS Code → cài extension **Live Server** → chuột phải `index.html` → "Open with Live Server".
- Hoặc `npx http-server` trong terminal.
- Hoặc dùng project Vite (GĐ5+).

#### 3. Quên file extension trong ESM thuần

```javascript
import { x } from './math';     // ❌ trong ESM thuần
import { x } from './math.js';  // ✅
```

Vite/Webpack tha thứ nhưng ESM thuần thì không.

#### 4. Circular import

```
A.js imports B.js
B.js imports A.js
```

Có thể gây bug. Tránh bằng cách refactor — đưa shared code ra module thứ 3.

## Code mẫu

Tạo folder `module-demo/` với cấu trúc:

```
module-demo/
├── index.html
├── main.js
├── math.js
├── utils.js
└── counter.js
```

**`math.js`** (named export):

```javascript
export const PI = 3.14159;

export function add(a, b) { return a + b; }

export function multiply(a, b) { return a * b; }

export function circleArea(r) {
  return PI * r * r;
}
```

**`utils.js`** (mixed):

```javascript
export function capitalize(s) {
  return s.charAt(0).toUpperCase() + s.slice(1);
}

export function formatMoney(n) {
  return n.toLocaleString('vi-VN') + 'đ';
}

// Hằng số
export const APP_NAME = 'Demo App';

// Default export
export default function log(...args) {
  console.log(`[${APP_NAME}]`, ...args);
}
```

**`counter.js`** (default class):

```javascript
export default class Counter {
  #count = 0;          // private field (modern JS)

  inc() { return ++this.#count; }
  dec() { return --this.#count; }
  get value() { return this.#count; }
  reset() { this.#count = 0; }
}
```

**`main.js`**:

```javascript
// Named imports
import { add, multiply, PI } from './math.js';

// Default + named import
import log, { capitalize, formatMoney, APP_NAME } from './utils.js';

// Default import
import Counter from './counter.js';

// Import all as namespace
import * as math from './math.js';

log('Khởi động', APP_NAME);
log('add(2,3) =', add(2, 3));
log('multiply(4,5) =', multiply(4, 5));
log('PI =', PI);
log('math.circleArea(5) =', math.circleArea(5));

log('capitalize:', capitalize('hello world'));
log('formatMoney:', formatMoney(1500000));

const c = new Counter();
c.inc(); c.inc(); c.inc(); c.dec();
log('Counter value:', c.value);

// Dynamic import - tải lazy khi click
document.getElementById('btn-lazy')?.addEventListener('click', async () => {
  log('Đang tải lazy module...');
  // Giả lập file lớn
  const url = `data:text/javascript;charset=utf-8,${
    encodeURIComponent('export default function lazy() { return "Lazy loaded!"; }')
  }`;
  const m = await import(url);
  log('Kết quả lazy:', m.default());
});
```

**`index.html`**:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Module Demo</title>
  <style>
    body { font-family: monospace; padding: 24px; }
    button { padding: 8px 16px; }
  </style>
</head>
<body>
  <h1>ES Modules Demo</h1>
  <p>Mở Console (F12) để xem log.</p>
  <button id="btn-lazy">Lazy load module</button>

  <!-- Quan trọng: type="module" -->
  <script type="module" src="main.js"></script>
</body>
</html>
```

**Chạy**: chuột phải `index.html` → Open with Live Server.

## Thực hành

### Bài 1 — Warm-up (~10 phút)

Tạo folder `practice/` với 3 file:

**`shapes.js`** — exports:

```javascript
// TODO:
// - named export: circleArea(r), squareArea(side), rectArea(w, h)
// - named export: const PI = 3.14159
// - default export: function describe(shape, ...args) trả về string mô tả
```

**`format.js`** — exports:

```javascript
// TODO:
// - named export: round(n, digits = 2)
// - named export: percent(n) → "12.34%"
// - default export: log với prefix [FORMAT]
```

**`app.js`** — imports và sử dụng:

```javascript
// TODO:
// - import circleArea, squareArea, default describe from shapes.js
// - import round, percent, default log from format.js
// - tính diện tích hình tròn r=5, format ra string đẹp, log
```

**`index.html`** với `<script type="module" src="app.js">`.

Chạy bằng Live Server, kiểm tra Console.

### Bài 2 — Bài chính: Tổ chức "Profile Manager" đã làm ở GĐ3 (~30 phút)

Lấy lại app **Profile Manager** từ GĐ3 Bài 6 (file `app.js` to 1 cục). Tách thành nhiều module:

```
profile-manager/
├── index.html
├── style.css
└── src/
    ├── main.js              # entry: nối DOM với logic
    ├── store.js             # state + localStorage
    ├── validation.js        # validate email, age, ...
    ├── format.js            # formatDate, formatProfile
    ├── render.js            # tạo HTML cho list
    └── exporter.js          # export/import JSON
```

**Yêu cầu**:

1. `store.js`:
   ```javascript
   const STORAGE_KEY = 'profiles';
   let profiles = JSON.parse(localStorage.getItem(STORAGE_KEY)) ?? [];

   export function getAll() { return profiles; }
   export function add(profile) { /* ... */ save(); }
   export function update(id, patch) { /* ... */ save(); }
   export function remove(id) { /* ... */ save(); }
   export function setAll(list) { profiles = list; save(); }

   function save() {
     localStorage.setItem(STORAGE_KEY, JSON.stringify(profiles));
   }
   ```

2. `validation.js`:
   ```javascript
   export function isValidEmail(s) { /* ... */ }
   export function isValidAge(n) { /* ... */ }
   export function validateProfile(profile) {
     const errors = {};
     // ...
     return errors;
   }
   ```

3. `format.js`:
   ```javascript
   export const formatDate = (iso) => new Date(iso).toLocaleDateString('vi-VN');
   export const formatProfile = (p) => `${p.name} (${p.age}, ${p.role})`;
   ```

4. `render.js`:
   ```javascript
   import { formatProfile, formatDate } from './format.js';

   export function renderList(profiles, container, { onEdit, onDelete }) {
     // Tạo <li> cho mỗi profile, attach event listener
   }
   ```

5. `exporter.js`:
   ```javascript
   export function exportJson(profiles) { /* download */ }
   export async function importJson(text) { /* parse + validate */ }
   ```

6. `main.js`: import từ các module trên, đăng ký listener, gọi render.

7. `index.html` dùng `<script type="module" src="src/main.js">`.

**Lợi ích**:
- Dễ test từng module riêng.
- Dễ tái sử dụng (vd: `validation.js` dùng được ở nhiều form).
- Khi cần sửa logic format, biết ngay vào file nào.

### Bài 3 — Thử thách (optional)

- Tạo `src/index.js` (barrel file) re-export mọi thứ public, để `main.js` chỉ cần `import { ... } from './src/index.js'`.
- Dùng dynamic `import()` để lazy load `exporter.js` chỉ khi user click button Export.
- Tách CSS theo component: `card.css`, `form.css`, gộp trong `style.css` qua `@import`.

## Tự kiểm tra

- [ ] Tôi biết khi nào dùng `default export` vs `named export`.
- [ ] Tôi import default + named cùng lúc đúng cú pháp.
- [ ] Tôi nhớ phải dùng `<script type="module">` cho ESM.
- [ ] Tôi biết Live Server cần thiết vì ESM không chạy qua `file://`.
- [ ] Tôi tổ chức được project nhiều module thay vì 1 file to.
- [ ] Tôi giải thích được vì sao cần bundler.
- [ ] Tôi biết khái niệm tree-shaking và dynamic import.

## Tham khảo

- MDN — JavaScript modules: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules>
- MDN — import: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import>
- MDN — export: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export>
- Vite docs (sẽ học GĐ5): <https://vitejs.dev/>

---

⬅ [Bài 1: ES6+ syntax](./01-es6-destructuring-spread-template-literal.md) &nbsp;|&nbsp; ➡ [Bài 3: Promise và async/await](./03-promise-va-async-await.md)
