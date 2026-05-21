# Giai đoạn 4 - Bài 3: Promise và async/await — Bất đồng bộ trong JS

## Mục tiêu

Đây là **bài quan trọng nhất GĐ4** vì là tiền đề để gọi API trong Vue. Sau bài bạn sẽ:

- Hiểu **synchronous vs asynchronous** và vì sao JS cần async.
- Biết khái niệm **callback hell** và lý do Promise được tạo ra.
- Tạo và sử dụng được **Promise**: `.then()`, `.catch()`, `.finally()`.
- Sử dụng **`async`/`await`** — cú pháp sạch hơn Promise.
- Xử lý lỗi với `try/catch` trong async function.
- Biết các utility: `Promise.all`, `Promise.allSettled`, `Promise.race`, `Promise.any`.
- Hiểu **event loop** cơ bản — task queue, microtask queue.
- So sánh với **`async/await` của C#** (rất giống).

## Lý thuyết

### 1. Sync vs Async

#### Synchronous — Đồng bộ

```javascript
console.log('A');
console.log('B');
console.log('C');
// Output: A, B, C - chạy tuần tự, đợi xong từng dòng
```

#### Asynchronous — Bất đồng bộ

```javascript
console.log('A');
setTimeout(() => console.log('B'), 1000);   // chờ 1s rồi log
console.log('C');
// Output: A, C, B - không đợi setTimeout
```

JS là **single-thread** (1 luồng) — không thể "ngồi đợi" như C# `Thread.Sleep`. Thay vào đó, JS dùng **event loop**: việc tốn thời gian (timer, network, file) **giao cho hệ thống** (browser/Node), khi xong **gọi callback** lại.

→ Đây là lý do JS cực mạnh cho I/O bound nhưng yếu cho CPU bound.

### 2. Callback hell — Lý do Promise ra đời

Cách cũ: dùng callback. Khi nhiều bước phụ thuộc nhau:

```javascript
getUser(1, (err, user) => {
  if (err) return handleError(err);
  getOrders(user.id, (err, orders) => {
    if (err) return handleError(err);
    getProducts(orders[0].productId, (err, products) => {
      if (err) return handleError(err);
      sendEmail(user.email, products, (err) => {
        if (err) return handleError(err);
        // ... lồng tiếp
      });
    });
  });
});
```

Pyramid of doom — khó đọc, khó debug, khó handle error. → **Promise** ra đời.

### 3. Promise — Đại diện cho "giá trị tương lai"

Promise có 3 trạng thái:

- **pending**: đang chờ.
- **fulfilled** (resolved): hoàn thành thành công với 1 giá trị.
- **rejected**: thất bại với 1 lý do (error).

```
   ┌────────┐
   │ pending│
   └───┬────┘
       │ ┌─→ fulfilled (resolved value)
       │ │
       └─┤
         │
         └─→ rejected (reason / error)
```

Một khi đã chuyển sang fulfilled/rejected, **không đổi nữa** (gọi là "settled").

#### Tạo Promise

```javascript
const promise = new Promise((resolve, reject) => {
  // Việc async ở đây
  setTimeout(() => {
    const success = Math.random() > 0.5;
    if (success) {
      resolve('Done!');         // chuyển sang fulfilled
    } else {
      reject(new Error('Fail')); // chuyển sang rejected
    }
  }, 1000);
});
```

Trong thực tế bạn ít tạo Promise mới — thường dùng promise đã có (từ `fetch`, `setTimeout` wrapper…). Nhưng hiểu nguyên lý quan trọng.

### 4. Tiêu thụ Promise — `.then` / `.catch` / `.finally`

```javascript
promise
  .then((value) => {
    console.log('OK:', value);
  })
  .catch((error) => {
    console.error('Lỗi:', error);
  })
  .finally(() => {
    console.log('Hoàn tất (bất kể OK/Lỗi)');
  });
```

#### Chain — Tránh callback hell

```javascript
getUser(1)
  .then(user => getOrders(user.id))      // promise mới
  .then(orders => getProducts(orders[0].productId))
  .then(products => sendEmail(user.email, products))
  .catch(err => handleError(err));        // 1 catch bắt mọi lỗi
```

Mỗi `.then` trả về 1 promise mới — chain liên tiếp được. Code dễ đọc theo "đi xuống" thay vì "thụt vào".

### 5. `async`/`await` — Cú pháp đẹp hơn (ES2017)

`async`/`await` là **syntactic sugar** trên Promise. Code trông sync nhưng vẫn async.

```javascript
async function loadData() {
  const user = await getUser(1);
  const orders = await getOrders(user.id);
  const products = await getProducts(orders[0].productId);
  await sendEmail(user.email, products);
}
```

So với chain promise — **không có `.then` lồng nhau**, đọc như code đồng bộ.

#### Quy tắc

- **`async`** trước function → function trả về Promise tự động.
- **`await`** chỉ dùng được trong `async` function (và top-level trong ES Module 2022+).
- `await` giá trị thường → trả lại y nguyên.

```javascript
async function foo() {
  return 42;          // tự động wrap thành Promise<42>
}

foo().then(v => console.log(v));   // 42
```

#### Error handling

```javascript
async function loadData() {
  try {
    const user = await getUser(1);
    const orders = await getOrders(user.id);
    return { user, orders };
  } catch (err) {
    console.error('Lỗi load:', err);
    throw err;            // re-throw để caller biết
  } finally {
    setLoading(false);    // luôn chạy
  }
}
```

→ Cú pháp y hệt C# `try-catch-finally`. Bạn đã quen.

### 6. So sánh `async/await` JS với C#

| Việc | JavaScript | C# |
|---|---|---|
| Function async | `async function f()` | `async Task F()` |
| Await | `await promise` | `await task` |
| Return type | `Promise<T>` | `Task<T>` |
| Try-catch async | `try { await ... } catch (e) {}` | `try { await ... } catch (e) {}` |
| Chạy song song | `Promise.all([a, b])` | `Task.WhenAll(a, b)` |
| Race | `Promise.race([a, b])` | `Task.WhenAny(a, b)` |

→ **Gần như giống y hệt**. Microsoft và TC39 đã thống nhất pattern này.

### 7. `Promise.all` — Chạy song song

Khi nhiều promise độc lập, chạy cùng lúc nhanh hơn:

```javascript
// Sequential - tổng 3s
const user = await getUser(1);       // 1s
const product = await getProduct(2); // 1s
const order = await getOrder(3);     // 1s

// Parallel - tổng 1s (theo cái lâu nhất)
const [user, product, order] = await Promise.all([
  getUser(1),
  getProduct(2),
  getOrder(3),
]);
```

**Cẩn thận**: `Promise.all` reject **ngay khi 1 promise reject** — các promise khác không bị hủy nhưng kết quả bị mất.

### 8. `Promise.allSettled` — Đợi tất cả xong (kể cả fail)

```javascript
const results = await Promise.allSettled([
  fetch('/api/a'),
  fetch('/api/b'),
  fetch('/api/c'),
]);

results.forEach((r, i) => {
  if (r.status === 'fulfilled') {
    console.log(`Promise ${i}:`, r.value);
  } else {
    console.error(`Promise ${i} failed:`, r.reason);
  }
});
```

Hữu ích khi bạn cần "thử mọi cái, ghi nhận kết quả từng cái".

### 9. `Promise.race` và `Promise.any`

- `Promise.race`: trả về **kết quả đầu tiên settle** (fulfilled hoặc rejected).
- `Promise.any`: trả về **promise đầu tiên fulfilled** (bỏ qua rejected).

```javascript
// Timeout pattern
const result = await Promise.race([
  fetchData(),
  new Promise((_, reject) => setTimeout(() => reject(new Error('Timeout')), 5000)),
]);
```

### 10. Event Loop (giới thiệu)

Để hiểu sâu hơn vì sao `setTimeout(fn, 0)` không chạy ngay:

```javascript
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
console.log('D');

// Output: A, D, C, B
```

Vì sao? JS có 2 queue ngoài call stack:

- **Microtask queue**: Promise callbacks.
- **Macrotask queue**: setTimeout, setInterval, I/O.

Event loop ưu tiên microtask trước → `C` trước `B`.

Trong thực tế, hiếm khi bạn cần đào sâu event loop. Nhưng biết để debug khi gặp.

### 11. Sleep helper — Promise utility phổ biến

```javascript
function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

async function demo() {
  console.log('Bắt đầu');
  await sleep(2000);
  console.log('Sau 2s');
  await sleep(1000);
  console.log('Sau thêm 1s');
}
```

Đây là helper bạn sẽ viết hàng ngày.

## Mô tả & Giải thích

### Khi nào async, khi nào sync?

**Async** khi việc đó **tốn thời gian không phụ thuộc CPU**:
- Network request (API, fetch).
- File I/O (Node.js).
- Database query.
- `setTimeout`/`setInterval`.

**Sync** khi việc đó **chỉ là tính toán**:
- `arr.map(x => x*2)` — chỉ tính, không có async.
- `JSON.parse`, `Math.sqrt`...

Một nguyên tắc: **không có lý do để await 1 sync operation**.

### Common pitfalls

#### 1. Quên await

```javascript
async function loadUser() {
  const data = fetch('/api/user');     // ❌ không await → data = Promise pending
  console.log(data);                    // Promise { <pending> }
}

async function loadUser2() {
  const response = await fetch('/api/user');
  const data = await response.json();   // ✅
  console.log(data);
}
```

#### 2. Quên try-catch

```javascript
async function load() {
  const data = await fetch('/api');    // nếu reject → throw, app crash nếu không catch
}
load();   // ❌ uncaught error
```

Phải:

```javascript
try {
  await load();
} catch (e) {
  // ...
}

// Hoặc dùng .catch ở caller
load().catch(handleError);
```

#### 3. forEach + async — KHÔNG đợi được

```javascript
[1,2,3].forEach(async (id) => {
  await processItem(id);
});
console.log('Xong');   // chạy NGAY, không đợi
```

→ Sửa bằng `for...of`:

```javascript
for (const id of [1,2,3]) {
  await processItem(id);
}
console.log('Xong');   // ✅ thực sự xong
```

Hoặc parallel với `Promise.all`:

```javascript
await Promise.all([1,2,3].map(id => processItem(id)));
```

#### 4. Sequential khi nên parallel

```javascript
// ❌ Chậm
const a = await fetch('/api/a');
const b = await fetch('/api/b');
const c = await fetch('/api/c');

// ✅ Nhanh hơn 3 lần
const [a, b, c] = await Promise.all([
  fetch('/api/a'),
  fetch('/api/b'),
  fetch('/api/c'),
]);
```

Chỉ sequential khi b/c phụ thuộc kết quả a.

### Top-level await (ES2022)

Trong **ES Module** bạn có thể `await` ngay ở top-level, không cần wrap trong `async function`:

```javascript
// main.js (module)
const data = await fetch('/api/config').then(r => r.json());
console.log(data);
```

Tiện cho khởi tạo. Nhưng chỉ trong module, không trong script thường.

## Code mẫu

Tạo `03-promise.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 3 — Promise & Async</title>
  <style>
    body { font-family: monospace; padding: 24px; max-width: 900px; margin: 0 auto; line-height: 1.6; }
    .out { background: #f3f4f6; padding: 10px; border-left: 4px solid #2563eb; margin: 6px 0; }
    .err { border-color: #ef4444; background: #fef2f2; }
    .ok { border-color: #16a34a; background: #f0fdf4; }
    h2 { color: #2563eb; font-family: sans-serif; }
    button { padding: 8px 16px; }
  </style>
</head>
<body>
  <h1>Promise & async/await Demo</h1>
  <button id="run">Chạy demo</button>
  <div id="output"></div>

  <script type="module">
    const out = document.getElementById('output');
    const log = (label, val, cls = '') => {
      const d = document.createElement('div');
      d.className = `out ${cls}`;
      d.innerHTML = `<strong>${new Date().toLocaleTimeString()} ${label}:</strong> ${val}`;
      out.appendChild(d);
    };

    // ===== Helper =====
    const sleep = (ms) => new Promise(r => setTimeout(r, ms));

    // Giả lập API call
    function fakeApi(name, ms = 1000, shouldFail = false) {
      return new Promise((resolve, reject) => {
        setTimeout(() => {
          if (shouldFail) reject(new Error(`${name} failed`));
          else resolve({ name, data: Math.random().toFixed(3) });
        }, ms);
      });
    }

    // ===== Demo 1: Basic promise =====
    async function demoBasic() {
      log('Demo 1: Basic', 'bắt đầu...');
      try {
        const r = await fakeApi('getUser', 500);
        log('Result', JSON.stringify(r), 'ok');
      } catch (e) {
        log('Error', e.message, 'err');
      }
    }

    // ===== Demo 2: Sequential vs Parallel =====
    async function demoSequentialVsParallel() {
      // Sequential
      log('Demo 2a: Sequential', 'start');
      const t1 = Date.now();
      await fakeApi('A', 500);
      await fakeApi('B', 500);
      await fakeApi('C', 500);
      log('Sequential xong', `${Date.now() - t1}ms`);

      // Parallel
      log('Demo 2b: Parallel', 'start');
      const t2 = Date.now();
      await Promise.all([
        fakeApi('A', 500),
        fakeApi('B', 500),
        fakeApi('C', 500),
      ]);
      log('Parallel xong', `${Date.now() - t2}ms`, 'ok');
    }

    // ===== Demo 3: Promise.allSettled =====
    async function demoAllSettled() {
      log('Demo 3: allSettled', 'mixed success/fail');
      const results = await Promise.allSettled([
        fakeApi('A', 300),
        fakeApi('B', 600, true),   // fail
        fakeApi('C', 200),
      ]);
      results.forEach((r, i) => {
        if (r.status === 'fulfilled') {
          log(`Promise ${i}`, JSON.stringify(r.value), 'ok');
        } else {
          log(`Promise ${i}`, r.reason.message, 'err');
        }
      });
    }

    // ===== Demo 4: Race với timeout =====
    async function demoRace() {
      log('Demo 4: Race', 'fetch vs timeout 800ms');
      try {
        const result = await Promise.race([
          fakeApi('slow', 1500),
          sleep(800).then(() => { throw new Error('Timeout'); }),
        ]);
        log('Result', JSON.stringify(result), 'ok');
      } catch (e) {
        log('Error', e.message, 'err');
      }
    }

    // ===== Demo 5: forEach pitfall =====
    async function demoForEachPitfall() {
      log('Demo 5: forEach', 'sai cách');
      const t1 = Date.now();
      const ids = [1, 2, 3];

      ids.forEach(async (id) => {
        await fakeApi(`item-${id}`, 300);
        log('forEach item', id);
      });
      // Đến đây log 'Xong' NGAY - không đợi
      log('forEach Xong (?)', `${Date.now() - t1}ms - bug! Đáng lẽ ~900ms`, 'err');

      await sleep(1000);   // chờ các fake api kia chạy xong

      // Đúng cách
      const t2 = Date.now();
      for (const id of ids) {
        await fakeApi(`item-${id}`, 300);
      }
      log('for...of Xong', `${Date.now() - t2}ms`, 'ok');
    }

    // ===== Run on click =====
    document.getElementById('run').addEventListener('click', async () => {
      out.innerHTML = '';
      await demoBasic();
      await demoSequentialVsParallel();
      await demoAllSettled();
      await demoRace();
      await demoForEachPitfall();
      log('🏁 Hoàn tất tất cả demo', '');
    });
  </script>
</body>
</html>
```

Mở bằng Live Server, click button "Chạy demo" để xem từng bước.

## Thực hành

### Bài 1 — Warm-up: Promisify (~10 phút)

Viết hàm `delay(ms)` trả về Promise resolve sau `ms`. Đã có ở trên, gõ lại trong console:

```javascript
const delay = (ms) => new Promise(r => setTimeout(r, ms));

// Test
(async () => {
  console.log('Start');
  await delay(1000);
  console.log('Sau 1s');
  await delay(2000);
  console.log('Sau thêm 2s');
})();
```

Viết hàm `withTimeout(promise, ms)`:

```javascript
function withTimeout(promise, ms) {
  return Promise.race([
    promise,
    new Promise((_, reject) => setTimeout(() => reject(new Error('Timeout')), ms))
  ]);
}

// Test
withTimeout(delay(2000).then(() => 'OK'), 1000)
  .then(v => console.log('Result:', v))
  .catch(e => console.log('Error:', e.message));   // "Timeout"
```

### Bài 2 — Bài chính: "Loading" UX cho API calls (~30 phút)

Tạo trang `loading-demo.html` mô phỏng UX khi gọi API:

**Yêu cầu**:

1. Trang có 1 button "Tải dữ liệu" và 1 div `#result`.
2. Click button → gọi 3 "API giả" song song với `Promise.all`:
   - `getUser(1)` — delay 800ms, trả `{ name: 'An' }`.
   - `getOrders(1)` — delay 1200ms, trả `[{ id: 1, total: 100 }, ...]`.
   - `getStats(1)` — delay 600ms, trả `{ totalSpent: 500000 }`.
3. Trong khi đợi:
   - Disable button + đổi text thành "Đang tải...".
   - Hiện skeleton placeholder hoặc spinner trong `#result`.
4. Khi xong:
   - Hiển thị kết quả formatted vào `#result`.
   - Enable lại button.
   - Log tổng thời gian thực tế (Date.now() trước và sau).
5. Có phần "Test fail": button thứ 2 với 1 API đôi khi fail (random 30%). Hiển thị error message thân thiện vào `#result` (không alert).

Skeleton code:

```javascript
async function loadAll() {
  const button = document.getElementById('btn');
  const result = document.getElementById('result');

  button.disabled = true;
  button.textContent = 'Đang tải...';
  result.innerHTML = '<div class="skeleton">Loading...</div>';

  const t1 = Date.now();
  try {
    const [user, orders, stats] = await Promise.all([
      getUser(1),
      getOrders(1),
      getStats(1),
    ]);
    const elapsed = Date.now() - t1;
    result.innerHTML = `
      <h3>${user.name}</h3>
      <p>Đơn hàng: ${orders.length}</p>
      <p>Đã chi: ${stats.totalSpent.toLocaleString('vi-VN')}đ</p>
      <p><small>Tải xong sau ${elapsed}ms</small></p>
    `;
  } catch (e) {
    result.innerHTML = `<p class="error">❌ ${e.message}</p>`;
  } finally {
    button.disabled = false;
    button.textContent = 'Tải lại';
  }
}
```

### Bài 3 — Thử thách: Retry logic (optional)

Viết hàm `retry(fn, options)` chạy lại function khi fail, tối đa N lần:

```javascript
async function retry(fn, { times = 3, delay = 1000, backoff = 2 } = {}) {
  let lastError;
  for (let i = 0; i < times; i++) {
    try {
      return await fn();
    } catch (e) {
      lastError = e;
      if (i < times - 1) {
        await sleep(delay * Math.pow(backoff, i));
      }
    }
  }
  throw lastError;
}

// Test
const flakyApi = () => Math.random() > 0.7 ? Promise.resolve('OK') : Promise.reject(new Error('Fail'));

retry(flakyApi, { times: 5, delay: 500, backoff: 2 })
  .then(v => console.log('Cuối cùng:', v))
  .catch(e => console.log('Bỏ cuộc:', e.message));
```

Mỗi lần fail wait gấp đôi (exponential backoff). Pattern phổ biến cho API call thực tế.

## Tự kiểm tra

- [ ] Tôi giải thích được 3 trạng thái của Promise.
- [ ] Tôi viết được Promise chain với `.then`/`.catch`.
- [ ] Tôi dùng `async`/`await` thay vì `.then` lồng.
- [ ] Tôi luôn bọc `await` trong `try/catch` (hoặc `.catch` ở caller).
- [ ] Tôi biết khi nào parallel (`Promise.all`) vs sequential.
- [ ] Tôi tránh được pitfall `forEach + async`.
- [ ] Tôi liên tưởng được JS async với C# async/await.

## Tham khảo

- MDN — Promise: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise>
- MDN — async/await: <https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous>
- JavaScript.info — Promises & async/await: <https://javascript.info/async>
- Jake Archibald — Tasks, microtasks, queues, schedules: <https://jakearchibald.com/2015/tasks-microtasks-queues-and-schedules/>

---

⬅ [Bài 2: Module](./02-module-import-export.md) &nbsp;|&nbsp; ➡ [Bài 4: DOM — querySelector, event](./04-dom-querySelector-event.md)
