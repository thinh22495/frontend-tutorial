# Giai đoạn 3 - Bài 5: Array và map/filter/reduce (so sánh LINQ)

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **Array** trong JS — vô cùng linh hoạt, không cố định kiểu.
- Sử dụng các method **mutating** (sửa array gốc): `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`.
- Sử dụng các method **non-mutating** (trả array/value mới): `slice`, `concat`, `includes`, `indexOf`, `find`, `findIndex`.
- Sử dụng thành thạo **`map`**, **`filter`**, **`reduce`** — bộ ba quan trọng nhất.
- Sử dụng `some`, `every`, `forEach`, `flat`, `flatMap`.
- Biết cách **chain** nhiều method và **không mutate** state (quan trọng cho Vue/React).
- Đối chiếu trực tiếp với **LINQ** của .NET.

## Lý thuyết

### 1. Tạo Array

```javascript
const fruits = ['apple', 'banana', 'cherry'];
const mixed = [1, 'two', true, null, { x: 1 }];   // JS array chứa nhiều kiểu được
const empty = [];
const sized = new Array(5);          // mảng độ dài 5, undefined
const filled = Array(5).fill(0);     // [0, 0, 0, 0, 0]
const range = Array.from({ length: 5 }, (_, i) => i + 1);  // [1, 2, 3, 4, 5]
```

> **Liên tưởng C#**: JS array ≈ `List<dynamic>` của C# — mọi thứ đều bỏ vào được.

### 2. Truy cập & sửa cơ bản

```javascript
const arr = ['a', 'b', 'c'];

arr[0]                // 'a'
arr[arr.length - 1]   // 'c'
arr.at(-1)            // 'c' (ES2022 - chỉ số âm tính từ cuối)

arr.length            // 3
arr.length = 2;       // [‘a’, ‘b’] - cắt mảng (mutate)

arr[10] = 'x';        // ['a','b',undefined×8,'x'] - tạo sparse array
```

### 3. Mutating methods (sửa array gốc)

```javascript
const a = [1, 2, 3];

a.push(4);          // [1,2,3,4] - thêm cuối
a.pop();            // [1,2,3], trả về 4 (xóa cuối)
a.unshift(0);       // [0,1,2,3] - thêm đầu
a.shift();          // [1,2,3], trả về 0

a.splice(1, 1);          // xóa 1 phần tử từ index 1: [1,3]
a.splice(1, 0, 'a','b'); // chèn không xóa: [1,'a','b',3]
a.splice(1, 2, 'x');     // xóa 2 chèn 'x'

a.reverse();    // mutate đảo ngược
a.sort();       // mutate sort - mặc định theo string!
[3, 11, 2].sort();        // [11, 2, 3] - lỗi vì so sánh string
[3, 11, 2].sort((a, b) => a - b);  // [2, 3, 11] - đúng
```

**Cảnh báo `sort`**: mặc định convert sang string rồi so → `11 < 2` về mặt string. Luôn truyền comparator khi sort số.

### 4. Non-mutating methods (trả về MỚI, gốc giữ nguyên)

```javascript
const arr = [1, 2, 3, 4, 5];

arr.slice(1, 3);      // [2, 3] - từ index 1 đến 3 (exclusive). Không sửa arr.
arr.concat([6, 7]);   // [1,2,3,4,5,6,7]
arr.includes(3);      // true
arr.indexOf(3);       // 2
arr.lastIndexOf(3);   // 2
arr.join(', ');       // "1, 2, 3, 4, 5"
arr.flat();           // dùng cho nested array
[1, [2, [3]]].flat(); // [1, 2, [3]]
[1, [2, [3]]].flat(2);// [1, 2, 3] - depth 2
```

### 5. `find` và `findIndex` — Tìm phần tử đầu thỏa mãn

```javascript
const users = [
  { id: 1, name: 'An' },
  { id: 2, name: 'Bình' },
  { id: 3, name: 'Cường' },
];

users.find(u => u.id === 2);       // { id: 2, name: 'Bình' }
users.findIndex(u => u.id === 2);  // 1
users.find(u => u.id === 99);      // undefined
```

> **LINQ**: `users.FirstOrDefault(u => u.Id == 2)`.

### 6. `some` và `every` — Boolean check

```javascript
const nums = [1, 2, 3, 4, 5];

nums.some(n => n > 3);    // true - có ít nhất 1
nums.every(n => n > 0);   // true - tất cả thỏa mãn
nums.every(n => n > 3);   // false
```

> **LINQ**: `Any()` và `All()`.

### 7. `forEach` — Lặp với side effect

```javascript
[1, 2, 3].forEach((value, index, arr) => {
  console.log(`${index}: ${value}`);
});

// Không return gì → chỉ dùng cho side effect (log, DOM update).
```

Khi nào dùng `forEach` vs `for...of`? Gần như tương đương. `forEach` thuận tiện khi chain method; `for...of` cho phép `break`/`continue` và `await`.

### 8. ⭐ `map` — Transform mỗi phần tử

```javascript
const nums = [1, 2, 3, 4];

nums.map(n => n * 2);        // [2, 4, 6, 8]
nums.map((n, i) => `#${i}: ${n}`);  // ["#0: 1", "#1: 2", ...]

const users = [
  { name: 'An', age: 25 },
  { name: 'Bình', age: 30 },
];
users.map(u => u.name);      // ['An', 'Bình']
users.map(u => ({ ...u, isAdult: u.age >= 18 }));  // thêm property
```

**Quy tắc**: `map` luôn trả về array **có cùng độ dài** với array gốc.

> **LINQ**: `nums.Select(n => n * 2)`.

### 9. ⭐ `filter` — Lọc phần tử theo điều kiện

```javascript
const nums = [1, 2, 3, 4, 5, 6];

nums.filter(n => n > 3);          // [4, 5, 6]
nums.filter(n => n % 2 === 0);    // [2, 4, 6]

const users = [
  { name: 'An', active: true },
  { name: 'Bình', active: false },
];
users.filter(u => u.active);      // [An]
```

`filter` trả về array **có thể ngắn hơn** array gốc.

> **LINQ**: `nums.Where(n => n > 3)`.

### 10. ⭐ `reduce` — Aggregate

`reduce` "rút gọn" mảng thành 1 giá trị (số, string, object, array khác...).

```javascript
const nums = [1, 2, 3, 4];

// Tính tổng
const sum = nums.reduce((acc, n) => acc + n, 0);  // 10

// Tính max
const max = nums.reduce((max, n) => n > max ? n : max, -Infinity);  // 4

// Đếm theo group
const words = ['a', 'b', 'a', 'c', 'b', 'a'];
const count = words.reduce((map, w) => {
  map[w] = (map[w] || 0) + 1;
  return map;
}, {});
// { a: 3, b: 2, c: 1 }

// Convert array thành object map by id
const users = [
  { id: 1, name: 'An' },
  { id: 2, name: 'Bình' },
];
const byId = users.reduce((map, u) => {
  map[u.id] = u;
  return map;
}, {});
// { 1: {...}, 2: {...} }
```

Cú pháp: `reduce((accumulator, currentValue) => nextAccumulator, initialValue)`.

`reduce` mạnh nhưng cũng khó nhất. Khi không biết dùng cái nào → thường là `reduce`.

> **LINQ**: `nums.Aggregate(0, (acc, n) => acc + n)`.

### 11. Chain method — Sức mạnh thực sự

Vì `map`/`filter`/`slice` trả về array, ta có thể nối liên tiếp:

```javascript
const orders = [
  { id: 1, total: 100, status: 'paid' },
  { id: 2, total: 50,  status: 'pending' },
  { id: 3, total: 200, status: 'paid' },
  { id: 4, total: 75,  status: 'paid' },
];

// Tổng tiền của đơn đã thanh toán, có total > 80
const total = orders
  .filter(o => o.status === 'paid')
  .filter(o => o.total > 80)
  .map(o => o.total)
  .reduce((sum, t) => sum + t, 0);
// 300
```

Đây là pattern **functional pipeline** — code đọc như đọc thuật toán: "lấy orders, lọc paid, lọc total>80, lấy total, cộng".

> **LINQ**: `orders.Where(o => o.Status == "paid").Where(o => o.Total > 80).Select(o => o.Total).Sum()`.

### 12. Bảng so sánh JS vs LINQ

| Tác vụ | JavaScript | LINQ (C#) |
|---|---|---|
| Transform | `.map(x => x*2)` | `.Select(x => x*2)` |
| Filter | `.filter(x => x>0)` | `.Where(x => x>0)` |
| Aggregate | `.reduce((a,x) => a+x, 0)` | `.Aggregate(0, (a,x) => a+x)` |
| Sum | `.reduce((a,x)=>a+x,0)` | `.Sum()` |
| Find first | `.find(x => x>0)` | `.FirstOrDefault(x => x>0)` |
| Any match | `.some(x => x>0)` | `.Any(x => x>0)` |
| All match | `.every(x => x>0)` | `.All(x => x>0)` |
| Sort | `.toSorted((a,b)=>a-b)` (ES2023) hoặc `[...arr].sort()` | `.OrderBy(x => x)` |
| Distinct | `[...new Set(arr)]` | `.Distinct()` |
| Group | dùng `reduce` hoặc `Object.groupBy` (ES2024) | `.GroupBy(x => x.Key)` |
| Take | `.slice(0, n)` | `.Take(n)` |
| Skip | `.slice(n)` | `.Skip(n)` |
| Concat | `[...a, ...b]` hoặc `a.concat(b)` | `.Concat()` |
| ToArray | `Array.from(...)` | `.ToArray()` |

### 13. Spread + non-mutating thay thế mutating

Trong Vue/React, ta **không nên mutate** state. Cách thay thế:

```javascript
// ❌ Mutate
arr.push(newItem);

// ✅ Non-mutate
const newArr = [...arr, newItem];

// ❌ Mutate
arr.splice(index, 1);

// ✅ Non-mutate
const newArr = arr.filter((_, i) => i !== index);

// ❌ Mutate
arr[index] = newValue;

// ✅ Non-mutate
const newArr = arr.map((item, i) => i === index ? newValue : item);

// ❌ Mutate
arr.sort();

// ✅ Non-mutate
const sorted = [...arr].sort();
// hoặc ES2023:
const sorted2 = arr.toSorted();
```

Pattern này quan trọng vô cùng cho Vue reactivity và immutability.

## Mô tả & Giải thích

### Khi nào dùng method nào? Cây quyết định

1. **Chỉ duyệt, không tạo gì mới** → `for...of` hoặc `forEach`.
2. **Tạo mảng mới, mỗi item transform** → `map`.
3. **Tạo mảng mới, lọc bớt item** → `filter`.
4. **Tạo mảng mới với cả 2** → `filter().map()` (theo thứ tự đó: lọc trước cho ít item hơn).
5. **Tạo 1 giá trị từ mảng** → `reduce` (hoặc `length`, `Math.max(...arr)`).
6. **Tìm 1 item đầu** → `find` (item) hoặc `findIndex` (index).
7. **Check tồn tại** → `some` hoặc `includes`.
8. **Check tất cả** → `every`.
9. **Lấy 1 phần mảng** → `slice`.
10. **Sort** → `[...arr].sort(...)` (không mutate).

### Pattern thực tế — Render list trong DOM

```javascript
const users = [
  { id: 1, name: 'An', age: 25, role: 'admin' },
  { id: 2, name: 'Bình', age: 17, role: 'user' },
  { id: 3, name: 'Cường', age: 30, role: 'user' },
  { id: 4, name: 'Dung', age: 22, role: 'admin' },
];

// Render list user lớn tuổi nhất (>=18), sort theo tên, mỗi user 1 <li>
const html = users
  .filter(u => u.age >= 18)
  .toSorted((a, b) => a.name.localeCompare(b.name))
  .map(u => `<li>${u.name} (${u.age}, ${u.role})</li>`)
  .join('');

document.getElementById('list').innerHTML = `<ul>${html}</ul>`;
```

Cực kỳ phổ biến — bạn sẽ viết pattern này **hàng ngày** trong Vue.

### Đối chiếu với LINQ — bạn sẽ thấy quen ngay

Code LINQ:
```csharp
var total = orders
    .Where(o => o.Status == "paid")
    .Select(o => o.Total)
    .Sum();
```

Code JS tương đương:
```javascript
const total = orders
    .filter(o => o.status === 'paid')
    .map(o => o.total)
    .reduce((sum, t) => sum + t, 0);
```

Cùng cấu trúc, chỉ tên method khác. Hành tinh chung của functional collection processing.

## Code mẫu

Tạo `05-array.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 5 — Array Methods</title>
  <style>
    body { font-family: monospace; padding: 24px; max-width: 900px; margin: 0 auto; line-height: 1.6; }
    .out { background: #f3f4f6; padding: 12px; border-left: 4px solid #2563eb; margin: 6px 0; }
    h2 { color: #2563eb; font-family: sans-serif; }
    table { border-collapse: collapse; width: 100%; margin: 12px 0; }
    th, td { border: 1px solid #d1d5db; padding: 6px 10px; text-align: left; }
    thead { background: #e0e7ff; }
  </style>
</head>
<body>
  <h1>Array Methods Demo</h1>
  <div id="output"></div>

  <script>
    const out = document.getElementById('output');
    const print = (label, val) => {
      const d = document.createElement('div');
      d.className = 'out';
      d.innerHTML = `<strong>${label}:</strong> ${JSON.stringify(val)}`;
      out.appendChild(d);
    };

    const nums = [3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5];

    // ===== Map =====
    print('map(n => n*2)', nums.map(n => n * 2));

    // ===== Filter =====
    print('filter(n => n > 3)', nums.filter(n => n > 3));

    // ===== Reduce =====
    print('reduce sum', nums.reduce((a, n) => a + n, 0));
    print('reduce max', nums.reduce((m, n) => n > m ? n : m, -Infinity));

    // ===== Find / FindIndex =====
    print('find(n > 4)', nums.find(n => n > 4));
    print('findIndex(n > 4)', nums.findIndex(n => n > 4));

    // ===== Some / Every =====
    print('some(n > 8)', nums.some(n => n > 8));
    print('every(n > 0)', nums.every(n => n > 0));

    // ===== Includes / IndexOf =====
    print('includes(9)', nums.includes(9));
    print('indexOf(5)', nums.indexOf(5));

    // ===== Sort (không mutate) =====
    print('sorted asc',  [...nums].sort((a, b) => a - b));
    print('sorted desc', [...nums].sort((a, b) => b - a));

    // ===== Distinct =====
    print('Set unique', [...new Set(nums)]);

    // ===== Chain method - real example =====
    const products = [
      { id: 1, name: 'Laptop',  price: 25_000_000, category: 'tech' },
      { id: 2, name: 'Áo',      price:    300_000, category: 'fashion' },
      { id: 3, name: 'Phone',   price: 15_000_000, category: 'tech' },
      { id: 4, name: 'Sách',    price:    150_000, category: 'book' },
      { id: 5, name: 'Tablet',  price: 12_000_000, category: 'tech' },
    ];

    // Tổng tiền hàng tech > 10tr
    const totalTechExpensive = products
      .filter(p => p.category === 'tech')
      .filter(p => p.price > 10_000_000)
      .map(p => p.price)
      .reduce((s, p) => s + p, 0);
    print('Tech >10tr total', totalTechExpensive);

    // Group by category - dùng reduce
    const grouped = products.reduce((acc, p) => {
      (acc[p.category] ||= []).push(p);   // logical-assignment ES2021
      return acc;
    }, {});
    print('Grouped by category', grouped);

    // Render HTML table
    const table = `
      <h2>Bảng sản phẩm (render bằng map+join)</h2>
      <table>
        <thead><tr><th>ID</th><th>Tên</th><th>Giá</th><th>Loại</th></tr></thead>
        <tbody>
          ${products.map(p => `
            <tr>
              <td>${p.id}</td>
              <td>${p.name}</td>
              <td>${p.price.toLocaleString('vi-VN')}đ</td>
              <td>${p.category}</td>
            </tr>
          `).join('')}
        </tbody>
      </table>
    `;
    out.insertAdjacentHTML('beforeend', table);
  </script>
</body>
</html>
```

## Thực hành

### Bài 1 — Warm-up (~10 phút)

Cho mảng:

```javascript
const orders = [
  { id: 1, customer: 'An',    items: 3, total: 250_000, paid: true  },
  { id: 2, customer: 'Bình',  items: 1, total: 100_000, paid: false },
  { id: 3, customer: 'Cường', items: 5, total: 500_000, paid: true  },
  { id: 4, customer: 'Dung',  items: 2, total: 180_000, paid: true  },
  { id: 5, customer: 'An',    items: 4, total: 320_000, paid: false },
];
```

Trong Console, viết các câu query:

1. Lấy danh sách tên customer (không trùng).
2. Tổng tiền các đơn đã paid.
3. Số đơn của customer "An".
4. Tổng số items khắp các đơn.
5. Đơn có total lớn nhất.
6. Trung bình total của các đơn paid.
7. Có ít nhất 1 đơn của Cường không?
8. Tất cả đơn có items > 0 không?
9. Sắp xếp giảm dần theo total.
10. Map sang array `["#1: An - 250.000đ", "#2: Bình - 100.000đ", ...]`.

### Bài 2 — Bài chính: Movie filter app (~40 phút)

Tạo folder `movies/` với 3 file.

**Dữ liệu** (đặt vào `data.js` hoặc inline):

```javascript
const movies = [
  { id: 1, title: 'Inception',        year: 2010, rating: 8.8, genre: 'sci-fi', votes: 2_300_000 },
  { id: 2, title: 'The Matrix',       year: 1999, rating: 8.7, genre: 'sci-fi', votes: 1_900_000 },
  { id: 3, title: 'Parasite',         year: 2019, rating: 8.5, genre: 'thriller', votes: 800_000 },
  { id: 4, title: 'Interstellar',     year: 2014, rating: 8.6, genre: 'sci-fi', votes: 1_800_000 },
  { id: 5, title: 'The Godfather',    year: 1972, rating: 9.2, genre: 'crime', votes: 1_900_000 },
  { id: 6, title: 'Pulp Fiction',     year: 1994, rating: 8.9, genre: 'crime', votes: 2_100_000 },
  { id: 7, title: 'Spirited Away',    year: 2001, rating: 8.6, genre: 'anime', votes: 800_000 },
  { id: 8, title: 'Your Name',        year: 2016, rating: 8.4, genre: 'anime', votes: 380_000 },
];
```

**Giao diện** (`index.html`):

```html
<input type="text" id="search" placeholder="Tìm kiếm tên phim..." />
<select id="genre">
  <option value="">Tất cả thể loại</option>
  <option>sci-fi</option>
  <option>thriller</option>
  <option>crime</option>
  <option>anime</option>
</select>
<select id="sort">
  <option value="rating-desc">Rating ↓</option>
  <option value="rating-asc">Rating ↑</option>
  <option value="year-desc">Năm ↓</option>
  <option value="year-asc">Năm ↑</option>
  <option value="title">Tên A-Z</option>
</select>
<label><input type="checkbox" id="hi-rating" /> Chỉ phim ≥ 8.5</label>

<div id="results"></div>
<p id="summary"></p>
```

**Yêu cầu logic** (`app.js`):

1. Đăng ký listener cho 4 input.
2. Mỗi khi input thay đổi → gọi `render()`.
3. Trong `render()`:
   - Lấy giá trị filter từ DOM.
   - Pipeline: `movies.filter(...).filter(...).filter(...).toSorted(...)`.
     - Filter theo title chứa search keyword (case insensitive).
     - Filter theo genre.
     - Filter theo rating ≥ 8.5 nếu checkbox tick.
     - Sort theo dropdown.
   - Map sang HTML và đặt vào `#results`:
     ```html
     <article class="movie">
       <h3>${title} (${year})</h3>
       <p>⭐ ${rating} · ${genre} · ${votes.toLocaleString()} votes</p>
     </article>
     ```
   - Cập nhật `#summary`: "Hiển thị X / Y phim, trung bình rating: Z".

### Bài 3 — Thử thách (optional)

- Thêm filter range year (2 input "from year" và "to year").
- Tính top 3 phim có rating cao nhất.
- Group phim theo decade (1970s, 1990s, 2000s, 2010s...): dùng `reduce`.
- Pagination: hiển thị 3 phim/trang, nút Prev/Next.

## Tự kiểm tra

- [ ] Tôi biết phân biệt method mutating (push, splice, sort) và non-mutating (map, filter, slice).
- [ ] Tôi viết được pipeline `filter().map().reduce()`.
- [ ] Tôi tự tin với `reduce` để aggregate.
- [ ] Tôi luôn nhớ `[...arr].sort()` thay vì `arr.sort()` khi cần immutable.
- [ ] Tôi đối chiếu được mọi method JS với LINQ tương đương.
- [ ] Tôi dùng được `Object.entries` + `reduce` để group/count.
- [ ] Tôi render list HTML bằng `map(...).join('')`.

## Tham khảo

- MDN — Array methods: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array>
- MDN — Array.prototype.reduce: <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce>
- JavaScript.info — Array methods: <https://javascript.info/array-methods>
- Eloquent JavaScript — Chapter 5 Higher-order functions: <https://eloquentjavascript.net/05_higher_order.html>

---

⬅ [Bài 4: Function](./04-function-va-arrow-function.md) &nbsp;|&nbsp; ➡ [Bài 6: Object và JSON](./06-object-va-json.md)
