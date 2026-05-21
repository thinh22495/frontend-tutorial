# Giai đoạn 3 - Bài 7: Truthy/Falsy, scope, hoisting — "Những bẫy" của JS

## Mục tiêu

Bài này tổng kết những **đặc tính kỳ lạ** của JavaScript khiến dev .NET (đã quen ngôn ngữ tĩnh, nghiêm) thường gặp bug. Sau bài bạn sẽ:

- Hiểu rõ **truthy / falsy** — đặc biệt các trường hợp "lừa người".
- Hiểu **scope** của JS: function scope vs block scope.
- Hiểu **hoisting** — và lý do nên dùng `let`/`const` chứ không phải `var`.
- Hiểu **closure** — cơ chế "function nhớ scope cha".
- Biết về **TDZ** (Temporal Dead Zone).
- Cuối cùng hiểu được **vì sao `typeof null === 'object'`** và các "bug" lịch sử khác.

## Lý thuyết

### 1. Truthy / Falsy — Ép kiểu sang Boolean

Khi JS dùng giá trị bất kỳ trong context boolean (như `if`, `while`, `&&`, `||`), nó tự convert sang `true`/`false`.

**7 giá trị falsy** (coi như `false`):

```javascript
false
0       // số 0
-0
0n      // bigint 0
""      // chuỗi rỗng
null
undefined
NaN
```

**Mọi thứ khác đều truthy**, kể cả:

```javascript
"0"          // truthy! - chuỗi không rỗng
"false"      // truthy!
" "          // truthy! - chuỗi có space
[]           // truthy! - mảng rỗng
{}           // truthy! - object rỗng
function(){} // truthy
Infinity     // truthy
-Infinity    // truthy
```

**Lỗi hay gặp**:

```javascript
const arr = [];

if (arr) console.log('có array');         // ✅ 'có array' - mảng rỗng vẫn truthy
if (arr.length) console.log('có item');   // ❌ không in - vì length=0 là falsy

// Đúng cách check rỗng
if (arr.length === 0) console.log('rỗng');
if (arr.length > 0)   console.log('có item');
```

**Ép kiểu rõ ràng** bằng `Boolean()` hoặc `!!`:

```javascript
Boolean(0);      // false
Boolean("");     // false
Boolean("0");    // true
Boolean([]);     // true

!!0;             // false
!!"abc";         // true
```

### 2. `==` vs `===` — Bài học từ Bài 2 nhắc lại

```javascript
0 == false        // true
"" == false       // true
0 == ""           // true
null == undefined // true
[] == false       // true (!)
[0] == 0          // true (!)

// Quy tắc: LUÔN dùng ===
```

Quy tắc duy nhất bạn cần nhớ: **không bao giờ dùng `==`**. Mọi linter sẽ ép bạn dùng `===`.

### 3. Scope — Phạm vi biến

JS có 3 loại scope:

1. **Global scope** — toàn file (hoặc cả `window` trong browser).
2. **Function scope** — biến `var` chỉ tồn tại trong function.
3. **Block scope** — biến `let`/`const` chỉ tồn tại trong block `{}`.

#### `var` — function scope (xấu)

```javascript
function test() {
  if (true) {
    var x = 10;
  }
  console.log(x);   // 10 - x "thoát" khỏi if!
}
```

#### `let`/`const` — block scope (đúng)

```javascript
function test() {
  if (true) {
    let x = 10;
  }
  console.log(x);   // ❌ ReferenceError: x is not defined
}
```

Đây là lý do **luôn dùng `let`/`const`** — block scope an toàn hơn.

#### Lexical scope — Biến tìm từ trong ra ngoài

```javascript
const outer = 'A';

function fn1() {
  const middle = 'B';

  function fn2() {
    const inner = 'C';
    console.log(outer, middle, inner);   // 'A' 'B' 'C' - thấy hết
  }

  fn2();
  console.log(outer, middle);   // 'A' 'B'
  // console.log(inner);         // ❌ ReferenceError
}

fn1();
console.log(outer);   // 'A'
// console.log(middle); // ❌
```

Function "nhìn được" biến ở scope cha. Đây là **lexical scoping**.

### 4. Hoisting — "Nâng" khai báo lên đầu

JS engine "đọc trước" code và "nâng" mọi khai báo lên đầu scope.

#### Function declaration được hoist HOÀN TOÀN

```javascript
greet();   // ✅ "Hi" - gọi được trước khi khai báo

function greet() {
  console.log('Hi');
}
```

#### `var` được hoist nhưng giá trị là `undefined`

```javascript
console.log(x);   // undefined (không phải error!)
var x = 10;
console.log(x);   // 10

// JS đọc thành:
// var x;
// console.log(x);  // undefined
// x = 10;
// console.log(x);  // 10
```

#### `let`/`const` cũng hoist NHƯNG có TDZ

```javascript
console.log(y);   // ❌ ReferenceError - không phải undefined
let y = 10;
```

`y` thực ra được hoist (engine biết nó tồn tại), nhưng truy cập trước khi khai báo → ReferenceError. Khoảng "không thể truy cập" này gọi là **Temporal Dead Zone (TDZ)**.

→ `let`/`const` an toàn hơn `var` — báo lỗi rõ ràng thay vì âm thầm trả về `undefined`.

### 5. Closure — Function "nhớ" scope cha

Closure là **đặc tính then chốt** của JS. Khi function được tạo, nó "khóa" được scope nơi nó định nghĩa.

```javascript
function makeCounter() {
  let count = 0;          // biến này thuộc scope của makeCounter

  return function() {     // function này "đóng" biến count vào nó
    count++;
    return count;
  };
}

const counter1 = makeCounter();
counter1();   // 1
counter1();   // 2
counter1();   // 3

const counter2 = makeCounter();   // tạo closure mới với count riêng
counter2();   // 1 (độc lập với counter1)
```

Sau khi `makeCounter()` chạy xong, **biến `count` vẫn tồn tại** trong closure của function trả về. Khác với hầu hết ngôn ngữ — biến local thường biến mất khi function return.

#### Ứng dụng closure phổ biến

**1. Private state** — như field private của class:

```javascript
function createUser(name) {
  let _internalId = Math.random();   // private

  return {
    getName: () => name,
    getId: () => _internalId,
    // _internalId không truy cập từ ngoài
  };
}

const u = createUser('An');
u.getName();    // 'An'
u._internalId;  // undefined - không thấy được
```

**2. Factory function**:

```javascript
function makeAdder(x) {
  return (y) => x + y;
}

const add5 = makeAdder(5);
const add10 = makeAdder(10);

add5(3);    // 8
add10(3);   // 13
```

**3. Memoization (cache)**:

```javascript
function memoize(fn) {
  const cache = new Map();   // closure-captured cache

  return function(...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}
```

**4. Event handler giữ state**:

```javascript
function setupCounter(buttonElement) {
  let count = 0;
  buttonElement.addEventListener('click', () => {
    count++;
    buttonElement.textContent = `Clicked ${count} times`;
  });
}
```

#### Bug closure kinh điển

```javascript
// Sai - dùng var
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Output: 3 3 3 (không phải 0 1 2!)
// Lý do: var function-scoped, tất cả closure trỏ tới CÙNG i (giá trị cuối)

// Đúng - dùng let
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Output: 0 1 2
// let block-scoped, mỗi vòng lặp tạo binding mới
```

Đây là lý do `var` đã chết. Cảnh giác khi đọc code cũ.

### 6. `this` — chỉ điểm rắc rối

`this` trong JS phụ thuộc **cách gọi function**, không phải nơi khai báo (trừ arrow function).

```javascript
// 1. Method call - this = object
const user = {
  name: 'An',
  greet() { console.log(this.name); }
};
user.greet();   // 'An'

// 2. Function call - this = undefined (strict) hoặc window
function show() { console.log(this); }
show();   // undefined (strict) / window

// 3. Mất this khi rời object
const fn = user.greet;
fn();    // 'An' biến mất

// 4. Constructor call - this = instance mới
function User(name) { this.name = name; }
const u = new User('An');
u.name;   // 'An'

// 5. Arrow function - this = scope lexical
const obj = {
  name: 'A',
  fn: () => console.log(this.name),   // this = window
  fn2() { return () => console.log(this.name); },  // arrow giữ this của fn2
};
obj.fn();         // undefined
obj.fn2()();      // 'A'

// 6. bind/call/apply - explicit set
const greet = function() { console.log(this.name); };
greet.bind({ name: 'X' })();   // 'X'
greet.call({ name: 'Y' });     // 'Y'
greet.apply({ name: 'Z' });    // 'Z'
```

**Quy tắc thực tế trong Vue 3 (Composition API)**: bạn gần như **không dùng `this`**. Đây là 1 trong những lý do Vue 3 chuyển sang Composition — tránh hết rối loạn `this`.

### 7. Các "WTF JS" kinh điển

#### `typeof null === 'object'`

```javascript
typeof null;     // 'object'   // BUG lịch sử từ 1995
typeof null === null   // false
null === null    // true (so sánh giá trị OK)
```

Đây là 1 bug từ phiên bản đầu của JS, không fix được vì sẽ làm vỡ code cũ. Quy ước sống chung.

Check null đúng:

```javascript
if (x === null) { /* ... */ }
if (x == null) { /* x null hoặc undefined */ }
```

#### `[] + [] === ""`

```javascript
[] + []           // ""
[] + {}           // "[object Object]"
{} + []           // 0 (browser-dependent)
true + true       // 2
NaN === NaN       // false! Number.isNaN(NaN) // true
0.1 + 0.2         // 0.30000000000000004
[1,2,3] + [4,5,6] // "1,2,34,5,6"
```

Đừng cố nhớ — chỉ cần biết JS coerce kiểu lung tung. Luôn dùng `===` và cast tường minh.

#### `Number("")` vs `parseInt("")`

```javascript
Number("");        // 0
Number(" ");       // 0
Number(null);      // 0
Number(undefined); // NaN
Number("12px");    // NaN

parseInt("12px");  // 12 - parser tolerant
parseInt("");      // NaN
parseFloat("3.14abc"); // 3.14
```

Dùng `Number()` strict; `parseInt`/`parseFloat` lenient.

### 8. `use strict` — Strict mode

Đầu file hoặc đầu function:

```javascript
'use strict';
```

Bật mode "nghiêm khắc":
- Cấm gán biến chưa khai báo (silently → throw).
- Cấm duplicate parameter name.
- `this` trong function call = `undefined` (không phải `window`).
- Cấm 1 số cú pháp deprecated.

**Mọi ES Module (`import`/`export`) tự động strict mode** — không cần ghi.

### 9. Bảng tổng kết "best practices" tránh bẫy

| Vấn đề | Tránh | Thay bằng |
|---|---|---|
| `var` function-scoped, hoisting | `var x = 1` | `let x = 1` hoặc `const x = 1` |
| `==` coerce kiểu | `if (a == b)` | `if (a === b)` |
| Falsy nhập nhằng | `if (arr)` để check rỗng | `if (arr.length === 0)` |
| `||` cho default fail với `0`/`""` | `x = a \|\| 'def'` | `x = a ?? 'def'` |
| `this` trong callback | `function() { this... }` | Arrow function `() => this...` |
| Mutate prop của object | `obj.x = newVal` | `{ ...obj, x: newVal }` |
| Mutate array | `arr.push(x)` | `[...arr, x]` |

## Mô tả & Giải thích

### Vì sao JS có nhiều "bẫy" thế?

JS được tạo trong **10 ngày** năm 1995 để bổ sung script cho trình duyệt — không ai nghĩ nó thành ngôn ngữ chính của web. Đến khi phổ biến, sửa thiết kế đã muộn vì sẽ vỡ trang web cũ. Vì vậy:

- `var` quirks vẫn còn (ES6 thêm `let`/`const` thay vì sửa `var`).
- `==` coerce vẫn còn (thêm `===`).
- `null === 'object'` vẫn còn (không sửa được).

→ Tin tốt: **dùng đúng best practices**, bạn tránh được hết. Code JS hiện đại (ES6+ với linter) gần như không gặp bẫy này.

### Closure trong Vue Composition

Composition API của Vue 3 dựa **mạnh** trên closure:

```javascript
import { ref } from 'vue';

function useCounter(initial = 0) {
  const count = ref(initial);

  function increment() { count.value++; }
  function reset() { count.value = initial; }

  return { count, increment, reset };
}
```

Function `increment` và `reset` "đóng" được biến `count` và `initial` qua closure. Mỗi component dùng `useCounter()` có 1 instance state riêng. Đây là cú đẹp của Vue 3.

Hiểu closure là điều kiện tiên quyết để hiểu Vue Composition.

### So sánh tóm tắt với C#

| JS | C# |
|---|---|
| Falsy: `0`, `""`, `null`, `undefined`, `NaN`, `false` | C# strict: chỉ `false` là false |
| `var` hoist | C# không có hoisting (chỉ method) |
| `let`/`const` block scope | `var` C# luôn block scope |
| Closure | C# có closure (LINQ lambda capture) |
| `this` thay đổi | C# `this` luôn instance hiện tại |
| Arrow giữ this | C# lambda cũng capture `this` |
| `typeof null === 'object'` | C# `obj is null` rõ ràng |
| Ép kiểu ngầm `1 + "1"` | C# strict, không tự ép |

## Code mẫu

Tạo `07-quirks.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 7 — JS Quirks</title>
  <style>
    body { font-family: monospace; padding: 24px; max-width: 900px; margin: 0 auto; line-height: 1.5; }
    .out { background: #f3f4f6; padding: 10px; border-left: 4px solid #2563eb; margin: 6px 0; }
    .bad { border-color: #ef4444; background: #fef2f2; }
    h2 { color: #2563eb; font-family: sans-serif; }
  </style>
</head>
<body>
  <h1>JavaScript "WTF" Demo</h1>
  <div id="output"></div>

  <script>
    'use strict';
    const out = document.getElementById('output');
    const log = (label, value, bad = false) => {
      const d = document.createElement('div');
      d.className = 'out' + (bad ? ' bad' : '');
      d.innerHTML = `<strong>${label}</strong> = <code>${JSON.stringify(value)}</code> <em>(${typeof value})</em>`;
      out.appendChild(d);
    };

    // ===== 1. Truthy/Falsy =====
    log('Boolean(0)', Boolean(0));         // false
    log('Boolean("")', Boolean(""));       // false
    log('Boolean("0")', Boolean("0"));     // true (lừa!)
    log('Boolean([])', Boolean([]));       // true (lừa!)
    log('Boolean({})', Boolean({}));       // true

    // ===== 2. == vs === =====
    log('0 == false',  0 == false, true);   // true (xấu)
    log('0 === false', 0 === false);        // false
    log('null == undefined', null == undefined, true);   // true
    log('null === undefined', null === undefined);

    // ===== 3. NaN =====
    log('NaN === NaN', NaN === NaN);                    // false
    log('Number.isNaN(NaN)', Number.isNaN(NaN));         // true

    // ===== 4. typeof null =====
    log('typeof null', typeof null, true);   // 'object' - BUG

    // ===== 5. Floating point =====
    log('0.1 + 0.2', 0.1 + 0.2, true);                  // 0.300000...4
    log('0.1+0.2 === 0.3', (0.1+0.2) === 0.3, true);    // false

    // ===== 6. Hoisting =====
    // function declaration được hoist hoàn toàn
    log('Gọi hoisted()', hoisted());
    function hoisted() { return 'OK'; }

    // var hoist với undefined
    let earlyVar;
    try { earlyVar = beforeVar; } catch(e) { earlyVar = 'ReferenceError'; }
    var beforeVar = 'hello';
    log('var trước khi gán', earlyVar);  // undefined (sau tái assign vẫn show var hoisting)

    // let/const TDZ
    try {
      console.log(beforeLet);
      log('beforeLet', 'should throw');
    } catch (e) {
      log('let TDZ', e.message);  // Cannot access 'beforeLet' before initialization
    }
    let beforeLet = 1;

    // ===== 7. Closure =====
    function makeCounter() {
      let count = 0;
      return () => ++count;
    }
    const c1 = makeCounter();
    const c2 = makeCounter();
    c1(); c1(); c1();
    c2();
    log('counter1', c1());   // 4
    log('counter2', c2());   // 2

    // ===== 8. Bug closure với var trong loop =====
    const resultsBad = [];
    for (var i = 0; i < 3; i++) {
      resultsBad.push(() => i);
    }
    log('var in loop', resultsBad.map(f => f()), true);   // [3, 3, 3]

    const resultsGood = [];
    for (let j = 0; j < 3; j++) {
      resultsGood.push(() => j);
    }
    log('let in loop', resultsGood.map(f => f()));         // [0, 1, 2]

    // ===== 9. this trong arrow vs function =====
    const obj = {
      name: 'A',
      fnArrow: () => obj?.name ?? '?',
      fnNormal() { return this.name; },
    };
    log('arrow this', obj.fnArrow());     // 'A' (truy cập qua biến)
    log('function this', obj.fnNormal()); // 'A'

    const detached = obj.fnNormal;
    try { log('detached this', detached()); }
    catch (e) { log('detached this', e.message, true); } // strict: this undefined
  </script>
</body>
</html>
```

## Thực hành

### Bài 1 — Warm-up: Quiz "Đoán kết quả" (~15 phút)

Đoán kết quả TRƯỚC khi chạy:

```javascript
// 1.
console.log(typeof []);
console.log(typeof null);
console.log(typeof typeof 1);

// 2.
console.log(0.1 + 0.2 === 0.3);
console.log(Math.abs(0.1 + 0.2 - 0.3) < 0.0001);

// 3.
console.log(!!"false");
console.log(!!0);
console.log(!![]);
console.log(!!{});

// 4. Hoisting
console.log(a);
var a = 1;
// console.log(b);  // sẽ throw nếu uncomment
let b = 2;

// 5. Closure
const fns = [];
for (var i = 0; i < 3; i++) fns.push(() => i);
console.log(fns.map(f => f()));

const fns2 = [];
for (let i = 0; i < 3; i++) fns2.push(() => i);
console.log(fns2.map(f => f()));

// 6. this
const u = { name: 'A', f: function() { return this.name; } };
console.log(u.f());
const g = u.f;
console.log(g());  // strict: lỗi vì this undefined

// 7. NaN
console.log(NaN === NaN);
console.log([NaN].includes(NaN));   // true vì includes dùng SameValueZero
console.log([NaN].indexOf(NaN));    // -1 vì indexOf dùng ===
```

### Bài 2 — Bài chính: Refactor "var" thành "let/const" (~30 phút)

Cho đoạn code **JS cũ** (legacy) sau, hãy refactor để hiện đại:

```javascript
// ===== CODE CŨ =====
var users = [];

function addUser(name, age) {
  if (typeof name == 'string' && name != '') {
    var user = { name: name, age: age };
    users.push(user);
    return user;
  }
}

function findOldest() {
  var oldest = null;
  for (var i = 0; i < users.length; i++) {
    if (oldest == null || users[i].age > oldest.age) {
      oldest = users[i];
    }
  }
  return oldest;
}

function getNames() {
  var names = [];
  for (var i = 0; i < users.length; i++) {
    names.push(users[i].name);
  }
  return names;
}

function applyDiscount(items, discount) {
  for (var i = 0; i < items.length; i++) {
    items[i].price = items[i].price * (1 - discount);
  }
  return items;
}

function createCounter() {
  var count = 0;
  return {
    inc: function() { count = count + 1; return count; },
    get: function() { return count; }
  };
}
```

**Yêu cầu refactor**:

1. Đổi tất cả `var` → `let`/`const` phù hợp.
2. Đổi `==`/`!=` → `===`/`!==`.
3. Đổi `function expression` thành arrow khi không cần `this`.
4. Đổi `findOldest` dùng `.reduce`.
5. Đổi `getNames` dùng `.map`.
6. Đổi `applyDiscount` thành **non-mutating** (trả về array mới).
7. Đổi shorthand: `{ name: name }` → `{ name }`.
8. Đổi check string không rỗng dùng `?.trim()` hoặc `length > 0`.
9. Thêm default param `discount = 0` cho `applyDiscount`.

Code mới sẽ ngắn hơn ~40% và an toàn hơn.

### Bài 3 — Thử thách closure (optional)

Viết hàm `once(fn)`: trả về 1 function chỉ chạy 1 lần đầu, gọi sau đó trả về kết quả lần đầu.

```javascript
function once(fn) {
  // ... dùng closure
}

const init = once(() => {
  console.log('Khởi tạo!');
  return 42;
});

init();   // log "Khởi tạo!" và trả về 42
init();   // không log, vẫn trả về 42
init();   // không log, 42
```

Viết hàm `lazy(fn)`: trả về object với property `.value` chỉ tính khi truy cập lần đầu, sau đó cache.

```javascript
const cfg = lazy(() => {
  console.log('compute');
  return { api: '/v1', timeout: 5000 };
});

cfg.value;  // log "compute" và trả về object
cfg.value;  // không log, trả về cached
```

## Tự kiểm tra

- [ ] Tôi nhớ 7 falsy values: `false`, `0`, `0n`, `""`, `null`, `undefined`, `NaN`.
- [ ] Tôi luôn dùng `===`, không bao giờ `==`.
- [ ] Tôi hiểu vì sao `let`/`const` an toàn hơn `var`.
- [ ] Tôi giải thích được closure và viết được counter dùng closure.
- [ ] Tôi biết bug closure cổ điển với `var` trong loop và cách fix bằng `let`.
- [ ] Tôi hiểu 5 cách `this` thay đổi và lý do arrow function "giữ" `this`.
- [ ] Tôi sống chung được với các "WTF" của JS bằng best practices.

## Kết thúc Giai đoạn 3 🎉

Bạn đã hoàn thành **JavaScript căn bản**. Trang bị:

- Cú pháp nền tảng: biến, kiểu, function, vòng lặp, condition.
- Cấu trúc dữ liệu: array, object, JSON.
- Tư duy functional: `map`/`filter`/`reduce`, callback, closure.
- Nắm được "đặc tính kỳ lạ" của JS — phòng tránh bẫy.

**Bước kế** — [Giai đoạn 4 — JavaScript hiện đại & DOM](../04-javascript-hien-dai-va-dom/): ES6+ features (destructuring sâu, module, async/await), tương tác DOM, gọi Fetch API. Đây là phần "đụng vào trang web thật" — chuẩn bị bệ phóng cho Vue.

## Tham khảo

- MDN — Truthy/Falsy: <https://developer.mozilla.org/en-US/docs/Glossary/Truthy>
- MDN — Closures: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures>
- MDN — Hoisting: <https://developer.mozilla.org/en-US/docs/Glossary/Hoisting>
- JavaScript.info — Variable scope, closure: <https://javascript.info/closure>
- Github WTF JS: <https://github.com/denysdovhan/wtfjs> (giải trí — đừng cố nhớ)

---

⬅ [Bài 6: Object và JSON](./06-object-va-json.md) &nbsp;|&nbsp; ➡ [Giai đoạn 4 — JavaScript hiện đại & DOM](../04-javascript-hien-dai-va-dom/01-es6-destructuring-spread-template-literal.md)
