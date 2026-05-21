# Giai đoạn 4 - Bài 4: DOM — querySelector, addEventListener, manipulate DOM

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **DOM (Document Object Model)** — cây HTML mà JS thao tác.
- Sử dụng các API để **tìm** element: `querySelector`, `querySelectorAll`, `getElementById`.
- Sửa **content, attribute, class, style** của element.
- **Tạo / thêm / xóa** element động.
- Đăng ký event với **`addEventListener`** — và hiểu các loại event phổ biến.
- Hiểu **event bubbling** và pattern **event delegation**.
- Sử dụng `FormData` cho form, `event.preventDefault()` cho form submit.
- Hiểu **vì sao Vue ra đời để thay thế** việc thao tác DOM thủ công.

## Lý thuyết

### 1. DOM là gì?

Khi trình duyệt đọc HTML, nó tạo ra **DOM** — 1 cây object trong memory:

```html
<html>
  <body>
    <h1>Hello</h1>
    <p>World</p>
  </body>
</html>
```

→ Cây DOM:

```
document
└── html
    └── body
        ├── h1 (text: "Hello")
        └── p  (text: "World")
```

Mỗi node là 1 object JS với property và method. JS thao tác DOM = sửa cây này → trình duyệt tự re-render.

`document` là biến global (cùng `window`) đại diện cho cả trang.

### 2. Tìm element

#### `getElementById` — Nhanh nhất, chỉ theo id

```javascript
const el = document.getElementById('my-button');
```

#### `querySelector` — CSS selector, trả về element ĐẦU tiên khớp

```javascript
document.querySelector('#header');           // theo id
document.querySelector('.btn');              // theo class
document.querySelector('button');             // theo tag
document.querySelector('input[type="email"]');// theo attribute
document.querySelector('.card .title');       // descendant
document.querySelector('button.primary:not(:disabled)'); // phức tạp
```

#### `querySelectorAll` — Trả về **NodeList** (tất cả matches)

```javascript
const buttons = document.querySelectorAll('.btn');
buttons.forEach(btn => btn.addEventListener('click', handle));

// Hoặc:
for (const btn of buttons) {
  btn.addEventListener('click', handle);
}

// Convert sang array nếu cần dùng map/filter
[...buttons].map(b => b.textContent);
```

#### `getElementsByClassName` / `getElementsByTagName`

```javascript
document.getElementsByClassName('btn');   // HTMLCollection
document.getElementsByTagName('p');        // HTMLCollection
```

**Khác `querySelectorAll`**: trả về **live collection** — tự cập nhật khi DOM đổi.

**Thực tế dùng nào?**

| API | Khi dùng |
|---|---|
| `getElementById` | Khi biết id, cần performance |
| `querySelector` | 1 element bằng CSS selector linh hoạt |
| `querySelectorAll` | Nhiều element |
| Others | Ít dùng |

### 3. Xem & sửa nội dung

```javascript
const el = document.getElementById('title');

// Đọc/sửa text
el.textContent = 'Mới';        // text thuần (an toàn)
el.innerText = 'Mới';          // tương tự nhưng tôn trọng CSS

// Đọc/sửa HTML
el.innerHTML = '<strong>Bold</strong>';   // ⚠ XSS risk nếu data từ user
el.outerHTML = '<p>Thay cả tag</p>';

// Value của input
const input = document.querySelector('input');
input.value;                   // đọc
input.value = 'new value';     // ghi
```

**Cảnh báo XSS**: KHÔNG bao giờ `innerHTML = userInput` vì attacker có thể nhúng `<script>`. An toàn:

```javascript
// ❌ NGUY HIỂM
el.innerHTML = userMessage;

// ✅ AN TOÀN - escape automatic
el.textContent = userMessage;
```

### 4. Attribute

```javascript
el.getAttribute('href');
el.setAttribute('href', '/new');
el.removeAttribute('disabled');
el.hasAttribute('checked');

// Shorthand cho 1 số attribute phổ biến
el.id;
el.className;
img.src;
input.disabled = true;
input.checked = false;

// data-* attributes → dataset
// HTML: <div data-user-id="42" data-role="admin">
el.dataset.userId;     // "42"
el.dataset.role;       // "admin"
el.dataset.foo = 'bar';// → <div data-foo="bar">
```

### 5. Class

```javascript
const el = document.querySelector('.box');

el.classList.add('active');
el.classList.remove('hidden');
el.classList.toggle('open');       // có thì xóa, không thì thêm
el.classList.toggle('open', isOpen); // theo điều kiện
el.classList.contains('active');
el.classList.replace('old', 'new');

// Ghi đè toàn bộ
el.className = 'card highlight';
```

### 6. Style inline

```javascript
el.style.color = 'red';
el.style.fontSize = '20px';        // camelCase (không phải font-size)
el.style.backgroundColor = '#eee';
el.style.cssText = 'color: red; font-size: 20px;';

// Đọc computed style (CSS thực tế đang áp)
getComputedStyle(el).fontSize;     // "20px"
```

**Best practice**: ít khi sửa `style` trực tiếp. Tốt hơn là **toggle class** rồi để CSS quyết style.

### 7. Tạo & chèn element

```javascript
const div = document.createElement('div');
div.className = 'card';
div.textContent = 'Hello';

// Chèn vào DOM
document.body.appendChild(div);       // thêm vào cuối body
parent.appendChild(div);
parent.insertBefore(div, otherChild);
parent.prepend(div);                   // thêm vào đầu
parent.append(div);                    // thêm vào cuối (giống appendChild nhưng linh hoạt hơn)

// Insert HTML
parent.insertAdjacentHTML('beforeend', '<p>HTML</p>');
// Vị trí: 'beforebegin', 'afterbegin', 'beforeend', 'afterend'
```

### 8. Xóa & thay thế

```javascript
el.remove();                          // tự xóa khỏi DOM
parent.removeChild(child);            // cách cũ
parent.replaceChild(newEl, oldEl);
el.replaceWith(newEl);                // ES6 - tiện hơn
```

### 9. Duyệt qua DOM

```javascript
el.parentElement;        // cha
el.parentNode;            // cha (rộng hơn, có thể là document)
el.children;              // mảng các con (HTMLCollection)
el.firstElementChild;
el.lastElementChild;
el.nextElementSibling;
el.previousElementSibling;
el.closest('.card');     // tìm ancestor gần nhất khớp selector
el.matches('.active');   // có khớp selector không
```

`closest` rất tiện cho event delegation:

```javascript
list.addEventListener('click', (e) => {
  const btn = e.target.closest('.delete-btn');
  if (!btn) return;
  // xử lý click delete
});
```

### 10. Events — `addEventListener`

```javascript
const btn = document.querySelector('#submit');

btn.addEventListener('click', (event) => {
  console.log('Clicked!', event);
});
```

**Bỏ event listener**:

```javascript
function handle(e) { /* ... */ }
btn.addEventListener('click', handle);
btn.removeEventListener('click', handle);     // phải là CÙNG function reference
```

### 11. Các loại event phổ biến

#### Mouse

```javascript
el.addEventListener('click', handler);
el.addEventListener('dblclick', handler);
el.addEventListener('mouseenter', handler);   // chuột vào
el.addEventListener('mouseleave', handler);   // chuột ra
el.addEventListener('mousemove', handler);
el.addEventListener('contextmenu', handler);  // chuột phải
```

#### Keyboard

```javascript
input.addEventListener('keydown', (e) => {
  if (e.key === 'Enter') doSomething();
  if (e.ctrlKey && e.key === 's') saveDocument();
});
input.addEventListener('keyup', handler);
```

#### Input / Form

```javascript
input.addEventListener('input', handler);     // mỗi khi gõ
input.addEventListener('change', handler);    // khi blur sau khi đổi
input.addEventListener('focus', handler);
input.addEventListener('blur', handler);

form.addEventListener('submit', (e) => {
  e.preventDefault();                          // chặn submit reload
  // ...
});
```

#### Lifecycle

```javascript
document.addEventListener('DOMContentLoaded', () => {
  // DOM đã parse xong (như jQuery $.ready)
});

window.addEventListener('load', () => {
  // Tất cả resource (CSS, img) đã load
});

window.addEventListener('beforeunload', (e) => {
  // Trước khi user rời trang
  e.preventDefault();
  e.returnValue = '';   // hiện popup "có muốn rời?"
});
```

#### Scroll / Resize

```javascript
window.addEventListener('scroll', handler);
window.addEventListener('resize', handler);
```

### 12. Event object

```javascript
btn.addEventListener('click', (event) => {
  event.target;             // element bị click (có thể là con của btn)
  event.currentTarget;      // element gắn handler (= btn)
  event.preventDefault();   // chặn default behavior
  event.stopPropagation();  // chặn bubble lên cha
  event.type;               // "click"

  // Mouse event
  event.clientX, event.clientY;   // tọa độ cursor

  // Keyboard event
  event.key, event.code;          // "Enter", "ArrowUp"
  event.ctrlKey, event.shiftKey;
});
```

### 13. Event bubbling & delegation

Khi click vào element con, event "bubble" lên các ancestor:

```html
<div id="outer">
  <div id="middle">
    <button id="inner">Click</button>
  </div>
</div>
```

```javascript
outer.addEventListener('click', () => console.log('outer'));
middle.addEventListener('click', () => console.log('middle'));
inner.addEventListener('click', () => console.log('inner'));

// Click button → log: inner, middle, outer (bubble)
```

#### Event delegation — Gắn 1 listener cho cha thay vì nhiều con

```javascript
// ❌ Cách kém - mỗi item 1 listener
document.querySelectorAll('.todo-item').forEach(item => {
  item.addEventListener('click', handle);
});
// Vấn đề: item mới thêm sau không có listener

// ✅ Event delegation
document.querySelector('#todo-list').addEventListener('click', (e) => {
  const item = e.target.closest('.todo-item');
  if (!item) return;
  handle(item);
});
// Item mới thêm vẫn hoạt động vì listener ở cha
```

Đây là pattern cực kỳ phổ biến cho list động.

### 14. FormData — Đọc form dễ dàng

```javascript
form.addEventListener('submit', (e) => {
  e.preventDefault();
  const formData = new FormData(form);

  // Lấy từng field
  formData.get('username');
  formData.get('email');

  // Convert thành object
  const data = Object.fromEntries(formData);
  console.log(data);   // { username: '...', email: '...' }

  // Convert thành JSON gửi API
  fetch('/api/users', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data),
  });
});
```

## Mô tả & Giải thích

### Vì sao DOM API "xấu xí"?

DOM được thiết kế năm 1998, ra trước cả jQuery. API dài, không nhất quán (`getElementById` vs `querySelector`...). Sau này jQuery `$('selector')` đẹp hơn nhiều, ai cũng dùng.

Ngày nay browser API hiện đại đã đủ tốt — jQuery không còn cần thiết. Nhưng vẫn dài hơn Vue:

```javascript
// DOM thuần
const el = document.getElementById('count');
el.textContent = count;
const btn = document.getElementById('inc');
btn.addEventListener('click', () => { count++; el.textContent = count; });
```

```vue
<!-- Vue -->
<button @click="count++">{{ count }}</button>
```

→ Vue **trừu tượng DOM** — bạn khai báo "state đổi → UI đổi" thay vì viết code thao tác DOM. Đây là lý do Vue ra đời.

Tuy nhiên: **học DOM thuần là quan trọng** vì:
- Khi gặp bug Vue, cần hiểu DOM thật bên dưới.
- Có nhiều thư viện 3rd-party dùng DOM trực tiếp (chart, map, datepicker).
- Để biết Vue tiết kiệm code mức nào, phải biết DOM cồng kềnh thế nào.

### Performance — Tránh layout thrashing

Mỗi lần sửa DOM, browser có thể phải **reflow** (tính lại layout). Sửa lặp lại nhiều lần → chậm:

```javascript
// ❌ Chậm — 100 lần reflow
for (let i = 0; i < 100; i++) {
  list.appendChild(makeItem(i));
}

// ✅ Nhanh — gom vào fragment, 1 lần reflow
const fragment = document.createDocumentFragment();
for (let i = 0; i < 100; i++) {
  fragment.appendChild(makeItem(i));
}
list.appendChild(fragment);
```

Hoặc dùng `innerHTML` 1 lần:

```javascript
const html = items.map(item => `<li>${item}</li>`).join('');
list.innerHTML = html;
```

Vue có **Virtual DOM** giải quyết tự động — bạn không cần lo nhưng nên biết.

### Cleanup khi remove element

```javascript
// ❌ Memory leak
function attach() {
  const btn = document.getElementById('btn');
  btn.addEventListener('click', () => doSomething());
}

// ✅ Cleanup khi xóa element
function attach() {
  const btn = document.getElementById('btn');
  const handler = () => doSomething();
  btn.addEventListener('click', handler);

  // Khi xong việc
  btn.removeEventListener('click', handler);
}

// Hoặc dùng AbortController (modern)
const ctrl = new AbortController();
btn.addEventListener('click', handler, { signal: ctrl.signal });
// Khi cần xóa
ctrl.abort();
```

Trong Vue, lifecycle hook `onUnmounted` tự cleanup.

## Code mẫu

Tạo `04-dom.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 4 — DOM Demo</title>
  <style>
    body { font-family: sans-serif; padding: 24px; max-width: 800px; margin: 0 auto; line-height: 1.6; }
    button { padding: 8px 16px; margin: 4px; cursor: pointer; }
    .box { padding: 12px; margin: 8px 0; border-radius: 4px; }
    .active { background: #dbeafe; }
    .danger { background: #fee2e2; }
    #demo-list li { padding: 8px; border-bottom: 1px solid #e5e7eb; cursor: pointer; }
    #demo-list li:hover { background: #f3f4f6; }
    .done { text-decoration: line-through; opacity: 0.6; }
    h2 { color: #2563eb; }
  </style>
</head>
<body>
  <h1>DOM Manipulation Demo</h1>

  <!-- ===== 1. Sửa text/HTML ===== -->
  <h2>1. Sửa nội dung</h2>
  <p id="greet">Chào</p>
  <button id="rename-btn">Đổi nội dung</button>

  <!-- ===== 2. Class toggle ===== -->
  <h2>2. Toggle class</h2>
  <div id="toggle-box" class="box">Hover/Click tôi</div>
  <button id="toggle-btn">Toggle active</button>
  <button id="danger-btn">Toggle danger</button>

  <!-- ===== 3. Tạo element ===== -->
  <h2>3. Thêm element động</h2>
  <input id="new-item-input" placeholder="Tên item..." />
  <button id="add-btn">Thêm</button>
  <ul id="demo-list"></ul>

  <!-- ===== 4. Form ===== -->
  <h2>4. Form với FormData</h2>
  <form id="contact-form">
    <input name="name" placeholder="Họ tên" required /><br>
    <input name="email" type="email" placeholder="Email" required /><br>
    <textarea name="message" placeholder="Nội dung" rows="3"></textarea><br>
    <button type="submit">Gửi</button>
  </form>
  <pre id="form-result"></pre>

  <!-- ===== 5. Event delegation ===== -->
  <h2>5. Event delegation</h2>
  <p>Click bất kỳ button bên dưới — chỉ 1 listener chung:</p>
  <div id="actions">
    <button data-action="save">Save</button>
    <button data-action="delete">Delete</button>
    <button data-action="share">Share</button>
    <button data-action="copy">Copy</button>
  </div>
  <p id="action-log"></p>

  <script type="module">
    // ===== 1. Sửa text =====
    const greet = document.getElementById('greet');
    let isOriginal = true;
    document.getElementById('rename-btn').addEventListener('click', () => {
      greet.textContent = isOriginal ? 'Xin chào' : 'Chào';
      isOriginal = !isOriginal;
    });

    // ===== 2. Class toggle =====
    const box = document.getElementById('toggle-box');
    document.getElementById('toggle-btn').addEventListener('click', () => {
      box.classList.toggle('active');
    });
    document.getElementById('danger-btn').addEventListener('click', () => {
      box.classList.toggle('danger');
    });

    // ===== 3. Add item =====
    const input = document.getElementById('new-item-input');
    const list = document.getElementById('demo-list');

    document.getElementById('add-btn').addEventListener('click', addItem);
    input.addEventListener('keydown', (e) => {
      if (e.key === 'Enter') addItem();
    });

    function addItem() {
      const text = input.value.trim();
      if (!text) return;

      const li = document.createElement('li');
      li.textContent = text;
      list.appendChild(li);
      input.value = '';
      input.focus();
    }

    // Event delegation cho list - toggle done khi click
    list.addEventListener('click', (e) => {
      const li = e.target.closest('li');
      if (!li) return;
      li.classList.toggle('done');
    });

    // ===== 4. Form =====
    const form = document.getElementById('contact-form');
    const result = document.getElementById('form-result');

    form.addEventListener('submit', (e) => {
      e.preventDefault();
      const data = Object.fromEntries(new FormData(form));
      result.textContent = JSON.stringify(data, null, 2);
    });

    // ===== 5. Event delegation =====
    const actions = document.getElementById('actions');
    const actionLog = document.getElementById('action-log');

    actions.addEventListener('click', (e) => {
      const btn = e.target.closest('button[data-action]');
      if (!btn) return;
      actionLog.textContent = `Bạn vừa click: ${btn.dataset.action} (button text "${btn.textContent}")`;
    });
  </script>
</body>
</html>
```

## Thực hành

### Bài 1 — Warm-up: DOM trong Console (~10 phút)

Mở **bất kỳ trang** (vd: google.com, vuejs.org). Trong Console:

```javascript
// 1. Đếm số link
document.querySelectorAll('a').length;

// 2. Lấy text của <h1> đầu tiên
document.querySelector('h1')?.textContent;

// 3. Đổi nền trang
document.body.style.background = 'lightyellow';

// 4. Bôi đậm mọi <p>
document.querySelectorAll('p').forEach(p => p.style.fontWeight = 'bold');

// 5. Thêm 1 element vào đầu body
const banner = document.createElement('div');
banner.textContent = '🚀 Tôi do JS tạo';
banner.style.cssText = 'background:#2563eb; color:white; padding:12px; position:fixed; top:0; left:0; right:0; z-index:9999';
document.body.prepend(banner);

// 6. Xóa banner
banner.remove();

// 7. Reload trang
location.reload();
```

### Bài 2 — Bài chính: Rebuild "Todo App" KHÔNG dùng innerHTML (~40 phút)

Ở GĐ3 Bài 3 bạn đã làm Todo dùng `innerHTML`. Giờ rebuild **chỉ dùng DOM API** (`createElement`, `appendChild`...). Lý do: an toàn XSS và hiệu năng tốt hơn cho list lớn.

**Yêu cầu**:

1. Cùng giao diện như Todo cũ.
2. Thay vì `list.innerHTML = html`, dùng:
   ```javascript
   function renderTodo(todo) {
     const li = document.createElement('li');
     li.className = 'todo-item';
     li.dataset.id = todo.id;

     const checkbox = document.createElement('input');
     checkbox.type = 'checkbox';
     checkbox.checked = todo.done;

     const text = document.createElement('span');
     text.className = 'text';
     text.textContent = todo.text;
     if (todo.done) text.classList.add('done');

     const deleteBtn = document.createElement('button');
     deleteBtn.textContent = '×';
     deleteBtn.className = 'delete-btn';

     li.append(checkbox, text, deleteBtn);
     return li;
   }
   ```
3. Render tất cả:
   ```javascript
   function renderAll() {
     list.replaceChildren();   // xóa hết children cũ (modern)
     for (const todo of todos) {
       list.appendChild(renderTodo(todo));
     }
   }
   ```
4. **Event delegation** cho list (1 listener cho cả `<ul>`):
   ```javascript
   list.addEventListener('click', (e) => {
     const li = e.target.closest('li.todo-item');
     if (!li) return;
     const id = Number(li.dataset.id);

     if (e.target.matches('input[type="checkbox"]')) {
       toggleTodo(id);
     } else if (e.target.matches('.delete-btn')) {
       deleteTodo(id);
     }
   });
   ```
5. **Form**: dùng `event.preventDefault()` và `FormData`.
6. **localStorage** — như cũ.

So sánh sau khi xong:
- Code dài hơn (~30%) nhưng không có XSS.
- Performance tốt hơn cho list 1000+ items.

### Bài 3 — Thử thách: Image Carousel (optional)

Tạo `carousel.html` — 1 slideshow ảnh:

```html
<div class="carousel">
  <button class="prev">‹</button>
  <img class="slide" src="" alt="" />
  <button class="next">›</button>
  <div class="dots"></div>
</div>
```

Yêu cầu:

- Mảng 5 URL ảnh (dùng `picsum.photos/seed/1/600/400`...).
- Tự động chuyển slide mỗi 3s.
- Click "Prev"/"Next" chuyển thủ công (reset auto timer).
- Hiển thị dots dưới carousel: 5 chấm, chấm hiện tại highlight.
- Click dot → nhảy tới slide đó.
- Pause khi hover vào carousel.

Dùng:
- `setInterval`/`clearInterval` cho auto.
- `event.target` để check dot nào được click.

## Tự kiểm tra

- [ ] Tôi tìm element bằng `querySelector`/`querySelectorAll`.
- [ ] Tôi sửa text bằng `textContent`, không dùng `innerHTML` cho data từ user.
- [ ] Tôi toggle class bằng `classList.add/remove/toggle`.
- [ ] Tôi tạo element bằng `createElement` + `appendChild`/`append`.
- [ ] Tôi gắn event bằng `addEventListener`, có nhớ `removeEventListener` khi cần.
- [ ] Tôi viết được pattern event delegation cho list.
- [ ] Tôi chặn form submit reload bằng `preventDefault()`.
- [ ] Tôi dùng `FormData` + `Object.fromEntries` để đọc form thành object.

## Tham khảo

- MDN — Document Object Model: <https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model>
- MDN — Element: <https://developer.mozilla.org/en-US/docs/Web/API/Element>
- MDN — Event reference: <https://developer.mozilla.org/en-US/docs/Web/Events>
- JavaScript.info — Browser: Document, Events, Interfaces: <https://javascript.info/document>

---

⬅ [Bài 3: Promise & async/await](./03-promise-va-async-await.md) &nbsp;|&nbsp; ➡ [Bài 5: Fetch API](./05-fetch-api-goi-http.md)
