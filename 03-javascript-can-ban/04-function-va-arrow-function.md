# Giai đoạn 3 - Bài 4: Function và arrow function

## Mục tiêu

Sau bài này bạn sẽ:

- Phân biệt **3 cách khai báo function**: declaration, expression, arrow function.
- Biết khi nào dùng cách nào.
- Hiểu **default parameters**, **rest parameters**, và spread `...`.
- Hiểu **first-class function** — function là 1 value, có thể truyền vào function khác.
- Biết khái niệm **callback function** — nền tảng của Vue event handler và async.
- Hiểu cơ bản **closure** — function "nhớ" được scope nơi nó được tạo ra.
- So sánh sự khác biệt giữa arrow function và function thường, đặc biệt về `this`.

## Lý thuyết

### 1. Function Declaration — cách cổ điển

```javascript
function add(a, b) {
  return a + b;
}

add(2, 3); // 5
```

- Có **tên** (`add`).
- Được **hoist** lên đầu file (xem Bài 7) — gọi được trước khi khai báo.
- Nên dùng cho function lớn, top-level, có ý nghĩa "nghiệp vụ".

> **Liên tưởng C#**: tương tự `int Add(int a, int b) { return a + b; }` — nhưng không có kiểu.

### 2. Function Expression — gán function vào biến

```javascript
const add = function(a, b) {
  return a + b;
};

add(2, 3); // 5
```

- Function là 1 **value** — gán vào biến `add`.
- **Không** được hoist.
- Có thể là anonymous (không tên) hoặc named.

```javascript
// Named function expression (hữu ích khi debug stack trace)
const factorial = function fact(n) {
  return n <= 1 ? 1 : n * fact(n - 1);
};
```

### 3. Arrow Function (ES6) — Cú pháp ngắn

```javascript
const add = (a, b) => {
  return a + b;
};

// Khi chỉ có 1 statement return, có thể bỏ {} và return:
const add2 = (a, b) => a + b;

// 1 tham số có thể bỏ ngoặc:
const square = x => x * x;

// Không tham số: ngoặc trống
const greet = () => 'Hello';
```

**Trả về object literal** — phải bọc trong ngoặc tròn vì `{}` bị nhầm là block:

```javascript
const makeUser = (name, age) => ({ name, age });   // ✅
const makeUser2 = (name, age) => { name, age };   // ❌ trả về undefined
```

Arrow function là **standard de facto** trong JS hiện đại. Vue Composition API dùng arrow rất nhiều.

> **Liên tưởng C#**: y hệt C# lambda `(a, b) => a + b`. Bạn đã quen rồi.

### 4. Sự khác biệt then chốt: `this`

Đây là điểm khác biệt lớn nhất giữa arrow function và function thường.

#### Function thường — `this` thay đổi theo cách gọi

```javascript
const user = {
  name: 'An',
  greet: function() {
    console.log(`Hello, I'm ${this.name}`);   // this = user
  },
};
user.greet();  // "Hello, I'm An"

const greet = user.greet;
greet();   // "Hello, I'm undefined" - this không còn là user!
```

#### Arrow function — `this` LẤY TỪ scope cha (lexical)

```javascript
const user = {
  name: 'An',
  greet: () => {
    console.log(`Hello, I'm ${this.name}`);   // this = scope cha (window)
  },
};
user.greet();  // "Hello, I'm undefined"
```

**Quy tắc thực tế**:

- **Method của object/class**: dùng `function` thường (cần `this` là object).
- **Callback ngắn**: dùng arrow (`map`, `filter`, `setTimeout`).
- **Event listener trong DOM**: arrow nếu muốn `this` là context cha, function thường nếu muốn `this` là element được click.

Trong Vue Composition API (sẽ học), gần như **luôn dùng arrow** — không có vấn đề gì với `this` vì cú pháp Vue 3 không dùng `this`.

### 5. Default Parameters

```javascript
function greet(name = 'Anonymous', greeting = 'Hi') {
  console.log(`${greeting}, ${name}!`);
}

greet();             // "Hi, Anonymous!"
greet('An');         // "Hi, An!"
greet('An', 'Hello');// "Hello, An!"
```

Cú pháp y hệt C# 4.0+.

### 6. Rest Parameters — Nhận n tham số

```javascript
function sum(...nums) {
  let total = 0;
  for (const n of nums) total += n;
  return total;
}

sum();           // 0
sum(1);          // 1
sum(1, 2, 3, 4); // 10
```

`...nums` gom mọi tham số vào 1 array. **Phải là tham số cuối**.

```javascript
function log(level, ...messages) {
  console.log(`[${level}]`, ...messages);
}

log('INFO', 'User logged in', 'id=42');
```

> **Liên tưởng C#**: `params int[] nums` trong C#.

### 7. Spread `...` — Giải nén array/object

Cùng cú pháp `...` nhưng vai trò **ngược**: thay vì gom, nó **rải** ra.

```javascript
const nums = [1, 2, 3, 4];

// Truyền array làm tham số
Math.max(...nums);            // 4

// Copy/merge array
const more = [...nums, 5, 6]; // [1,2,3,4,5,6]
const merged = [...arr1, ...arr2];

// Copy/merge object
const user = { name: 'An', age: 25 };
const updated = { ...user, age: 26 };  // { name: 'An', age: 26 }
const merged2 = { ...obj1, ...obj2 };  // obj2 override obj1
```

Spread là 1 trong những syntax được dùng nhiều nhất trong Vue/React.

### 8. First-class function — Function là value

```javascript
// Gán function vào biến
const sayHi = () => 'Hi';

// Truyền function làm tham số
function applyTwice(fn, value) {
  return fn(fn(value));
}
applyTwice(x => x + 1, 5);   // 7

// Trả về function từ function
function makeMultiplier(factor) {
  return (x) => x * factor;
}
const double = makeMultiplier(2);
const triple = makeMultiplier(3);
double(5);   // 10
triple(5);   // 15
```

Đây là khái niệm cốt lõi để hiểu callback, higher-order functions, và functional programming.

> **Liên tưởng C#**: `Func<int, int>` / `Action<>` / `delegate` — nhưng JS không cần khai báo type.

### 9. Callback Function — Truyền function làm tham số

Callback = function được truyền vào function khác và được gọi (call back) sau đó.

```javascript
// Callback của setTimeout
setTimeout(() => {
  console.log('Sau 1 giây');
}, 1000);

// Callback của event listener
button.addEventListener('click', (event) => {
  console.log('Clicked!', event);
});

// Callback của Array method
[1, 2, 3].forEach((n) => console.log(n));

// Callback của fetch (Promise) - sẽ học GĐ4
fetch('/api/users')
  .then((response) => response.json())
  .then((data) => console.log(data));
```

Mọi event handler trong DOM/Vue đều là callback. Bạn sẽ viết callback hàng ngày.

### 10. Higher-order function

Là function:
- Nhận function làm tham số, **hoặc**
- Trả về function.

```javascript
// .map() là higher-order: nhận callback
[1, 2, 3].map((x) => x * 2);

// makeMultiplier ở trên là higher-order: trả về function
```

Đây là nền tảng của LINQ trong .NET và `map`/`filter`/`reduce` trong JS.

### 11. Closure (sẽ chi tiết Bài 7) — Function nhớ scope

```javascript
function counter() {
  let count = 0;
  return () => {
    count++;
    return count;
  };
}

const c = counter();
c();  // 1
c();  // 2
c();  // 3

// Mỗi lần gọi counter() tạo 1 closure mới
const c2 = counter();
c2(); // 1 (độc lập với c)
```

Function bên trong "nhớ" được biến `count` của function ngoài, dù function ngoài đã chạy xong. Đây là **closure** — sẽ giải thích kỹ hơn ở Bài 7.

### 12. IIFE — Immediately Invoked Function Expression (ít dùng)

```javascript
(function() {
  console.log('Chạy ngay khi định nghĩa');
})();

(() => {
  console.log('Arrow IIFE');
})();
```

Trước ES6, IIFE dùng để tạo scope riêng tránh global pollution. Ngày nay có module/`let`/`const` rồi nên ít dùng.

## Mô tả & Giải thích

### Khi nào dùng `function`, khi nào dùng arrow?

**Dùng `function`** khi:
- Định nghĩa method trong object/class (cần `this` đúng).
- Cần `arguments` object (arrow không có).
- Cần hoisting.
- Hàm to, có nhiều logic, đặt top-level.

**Dùng arrow** khi:
- Callback ngắn (`.map(x => x*2)`).
- Function không cần `this` riêng.
- Inline trong JSX/Vue template.
- Trong Composition API.

Trong code base hiện đại, ~80% là arrow function, ~20% là `function`.

### Pure function — Khái niệm functional

Function "thuần":
1. Cùng input → cùng output (deterministic).
2. Không có side effect (không sửa biến ngoài, không gọi I/O).

```javascript
// Pure
const add = (a, b) => a + b;
const double = x => x * 2;

// Impure (có side effect)
let total = 0;
function addToTotal(x) { total += x; }   // sửa total

// Impure (không deterministic)
function rand() { return Math.random(); }
```

Pure function dễ test, dễ reason. Khi viết Vue, cố gắng tách logic thuần ra khỏi side effect (DOM, API call).

### So sánh tổng kết với C#

| Việc | C# | JS |
|---|---|---|
| Function | `int Add(int a, int b) { return a+b; }` | `function add(a, b) { return a+b; }` |
| Lambda | `(a, b) => a + b` | `(a, b) => a + b` (giống hệt!) |
| Default param | `void F(int x = 10)` | `function f(x = 10)` |
| Params (rest) | `void Log(params string[] m)` | `function log(...m)` |
| Func<int, int> | `Func<int, int> f = x => x*2;` | `const f = x => x*2;` |
| Truyền function | `void Run(Action a)` | `function run(fn)` |
| Closure | Có (LINQ closure) | Có |
| Method group `obj.Method` | Reference method | `obj.method` (mất `this` nếu rời object) |

## Code mẫu

Tạo `04-functions.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 4 — Functions</title>
  <style>
    body { font-family: monospace; padding: 24px; max-width: 800px; margin: 0 auto; line-height: 1.6; }
    .out { background: #f3f4f6; padding: 12px; border-left: 4px solid #2563eb; margin: 8px 0; white-space: pre-wrap; }
    h2 { color: #2563eb; font-family: sans-serif; }
  </style>
</head>
<body>
  <h1>Functions Demo</h1>
  <div id="output"></div>

  <script>
    const out = document.getElementById('output');
    function print(title, value) {
      const div = document.createElement('div');
      div.className = 'out';
      div.textContent = `${title}\n${value}`;
      out.appendChild(div);
    }

    // ===== 1. 3 cách khai báo =====
    function add1(a, b) { return a + b; }
    const add2 = function(a, b) { return a + b; };
    const add3 = (a, b) => a + b;
    print('add 3 cách:', `${add1(2,3)} ${add2(2,3)} ${add3(2,3)}`);

    // ===== 2. Arrow với nhiều dạng =====
    const square = x => x * x;
    const greet = () => 'Hello';
    const makeUser = (name, age) => ({ name, age });
    print('Arrow forms:',
      `square(5) = ${square(5)}\n` +
      `greet() = ${greet()}\n` +
      `makeUser = ${JSON.stringify(makeUser('An', 25))}`);

    // ===== 3. Default params =====
    function multiply(a, b = 10) {
      return a * b;
    }
    print('Default:', `multiply(5) = ${multiply(5)}\nmultiply(5, 2) = ${multiply(5, 2)}`);

    // ===== 4. Rest params =====
    function sum(...nums) {
      let t = 0;
      for (const n of nums) t += n;
      return t;
    }
    print('Rest:', `sum(1,2,3,4,5) = ${sum(1,2,3,4,5)}`);

    // ===== 5. Spread =====
    const nums = [1, 5, 3, 9, 2];
    print('Spread:',
      `Math.max(...nums) = ${Math.max(...nums)}\n` +
      `[0, ...nums, 99] = [${[0, ...nums, 99].join(', ')}]`);

    // ===== 6. First-class function =====
    function applyTwice(fn, val) {
      return fn(fn(val));
    }
    print('First-class:',
      `applyTwice(x=>x+1, 5) = ${applyTwice(x => x + 1, 5)}\n` +
      `applyTwice(x=>x*2, 3) = ${applyTwice(x => x * 2, 3)}`);

    // ===== 7. Higher-order: trả về function =====
    function makeGreeter(greeting) {
      return (name) => `${greeting}, ${name}!`;
    }
    const sayHi = makeGreeter('Hi');
    const sayHello = makeGreeter('Hello');
    print('Higher-order return:', `sayHi('An') = ${sayHi('An')}\nsayHello('Bình') = ${sayHello('Bình')}`);

    // ===== 8. Closure =====
    function counter() {
      let count = 0;
      return {
        inc: () => ++count,
        dec: () => --count,
        get: () => count,
      };
    }
    const c = counter();
    c.inc(); c.inc(); c.inc(); c.dec();
    print('Closure:', `counter sau 3+1-1 = ${c.get()}`);

    // ===== 9. this trong arrow vs function =====
    const user = {
      name: 'An',
      greetArrow: () => `Hi from ${this?.name ?? 'undefined'}`,    // this = window
      greetFn: function() { return `Hi from ${this.name}`; },     // this = user
    };
    print('this:', `arrow: ${user.greetArrow()}\nfunction: ${user.greetFn()}`);

    // ===== 10. Callback pattern - setTimeout =====
    print('Callback (mở Console xem):', 'Đặt timer 1s...');
    setTimeout(() => {
      console.log('🔔 Sau 1 giây - callback của setTimeout đã chạy');
    }, 1000);
  </script>
</body>
</html>
```

## Thực hành

### Bài 1 — Warm-up (~5 phút)

Trong console, viết và gọi thử:

```javascript
// 1. Function tính BMI: cân (kg) / chiều cao² (m)
const bmi = (kg, m) => kg / (m * m);
bmi(70, 1.75);

// 2. Tính giai thừa - dùng đệ quy
const factorial = (n) => n <= 1 ? 1 : n * factorial(n - 1);
factorial(5);  // 120

// 3. Function nhận callback
function repeat(times, action) {
  for (let i = 0; i < times; i++) action(i);
}
repeat(3, (i) => console.log(`Lần ${i+1}`));

// 4. Closure - private counter
function makeId() {
  let id = 0;
  return () => ++id;
}
const nextId = makeId();
nextId(); nextId(); nextId();  // 1, 2, 3
```

### Bài 2 — Bài chính: Utility library (~30 phút)

Tạo file `utils.js` chứa 1 thư viện tiện ích nhỏ. Viết các function sau (mỗi cái 1 dòng nếu có thể):

```javascript
// 1. clamp - giới hạn số trong khoảng
// clamp(15, 0, 10) -> 10
// clamp(-5, 0, 10) -> 0
// clamp(5, 0, 10)  -> 5
const clamp = (value, min, max) => /* TODO */;

// 2. randomInt - số nguyên ngẫu nhiên trong [min, max]
const randomInt = (min, max) => /* TODO */;

// 3. capitalize - viết hoa chữ cái đầu
// capitalize("hello") -> "Hello"
const capitalize = (str) => /* TODO */;

// 4. reverse - đảo ngược chuỗi
// reverse("abc") -> "cba"
const reverse = (str) => /* TODO */;

// 5. isPalindrome - kiểm tra chuỗi đối xứng
// isPalindrome("madam") -> true
const isPalindrome = (str) => /* TODO */;

// 6. range - tạo mảng số từ start đến end (exclusive)
// range(0, 5) -> [0, 1, 2, 3, 4]
// range(2, 7) -> [2, 3, 4, 5, 6]
const range = (start, end) => /* TODO */;

// 7. sum - tổng các số (nhận rest params)
// sum(1, 2, 3) -> 6
// sum(1, 2, 3, 4, 5) -> 15
const sum = (...nums) => /* TODO */;

// 8. debounce - delay function (advanced)
// Trả về function chỉ gọi sau khi không bị gọi nữa trong delay ms
function debounce(fn, delay) {
  let timerId;
  return (...args) => {
    clearTimeout(timerId);
    timerId = setTimeout(() => fn(...args), delay);
  };
}

// 9. memoize - cache kết quả function
// Nhận function, trả về function mới có cache
function memoize(fn) {
  const cache = new Map();
  return (arg) => {
    if (cache.has(arg)) return cache.get(arg);
    const result = fn(arg);
    cache.set(arg, result);
    return result;
  };
}
```

Test trong HTML file:

```html
<!DOCTYPE html>
<html><head>
  <script src="utils.js" defer></script>
  <script defer>
    window.addEventListener('DOMContentLoaded', () => {
      console.assert(clamp(15, 0, 10) === 10, 'clamp 1');
      console.assert(clamp(-5, 0, 10) === 0, 'clamp 2');
      console.assert(capitalize('hello') === 'Hello', 'capitalize');
      console.assert(reverse('abc') === 'cba', 'reverse');
      console.assert(isPalindrome('madam') === true, 'palindrome 1');
      console.assert(isPalindrome('abc') === false, 'palindrome 2');
      console.assert(JSON.stringify(range(0, 5)) === '[0,1,2,3,4]', 'range');
      console.assert(sum(1, 2, 3, 4, 5) === 15, 'sum');

      // Memoize: fibonacci chậm → nhanh
      const slowFib = (n) => n <= 1 ? n : slowFib(n-1) + slowFib(n-2);
      const fastFib = memoize(function fib(n) { return n <= 1 ? n : fib(n-1) + fib(n-2); });
      // (memoize fibonacci nâng cao hơn, có thể skip)

      console.log('✅ Tất cả test pass!');
    });
  </script>
</head><body><h1>Mở Console xem kết quả test</h1></body></html>
```

### Bài 3 — Thử thách (optional)

- Viết `compose(f, g) = x => f(g(x))` — composition của 2 function.
- Viết `pipe(...fns) = x => ...` — pipe nhiều function từ trái sang phải.
- Viết `curry(fn)` — chuyển `fn(a, b, c)` thành `fn(a)(b)(c)`.
- Viết `throttle(fn, ms)` — giới hạn fn chỉ gọi tối đa 1 lần mỗi `ms` mili giây.

## Tự kiểm tra

- [ ] Tôi viết được 3 dạng function (declaration, expression, arrow).
- [ ] Tôi biết arrow function ngắn nhất khi có 1 param và 1 return: `x => x * 2`.
- [ ] Tôi giải thích được sự khác biệt `this` của arrow vs function thường.
- [ ] Tôi dùng được default params, rest params, và spread.
- [ ] Tôi truyền function làm tham số (callback) thoải mái.
- [ ] Tôi hiểu cơ bản closure — function nhớ scope cha.
- [ ] Tôi viết được higher-order function trả về function.

## Tham khảo

- MDN — Functions: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions>
- MDN — Arrow functions: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions>
- JavaScript.info — Functions: <https://javascript.info/function-basics>
- JavaScript.info — Arrow functions revisited: <https://javascript.info/arrow-functions>

---

⬅ [Bài 3: Điều kiện và vòng lặp](./03-dieu-kien-va-vong-lap.md) &nbsp;|&nbsp; ➡ [Bài 5: Array & map/filter/reduce](./05-array-va-map-filter-reduce.md)
