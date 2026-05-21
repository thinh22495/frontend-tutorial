# Giai đoạn 6 - Bài 1: Template syntax và interpolation

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **template** trong Vue là gì và cách Vue render template ra DOM.
- Sử dụng **text interpolation** `{{ }}` để hiển thị data.
- Hiểu các loại **expression** dùng được trong template.
- Hiển thị **raw HTML** an toàn với `v-html`.
- Sử dụng `v-text`, `v-pre`, `v-once`, `v-cloak`.
- Hiểu khái niệm **virtual DOM** cơ bản — và lý do Vue nhanh.
- So sánh template Vue với Razor và Blazor (cùng triết lý).

## Lý thuyết

### 1. Template trong Vue là gì?

**Template** = HTML mở rộng với **directive Vue** và **interpolation**. Vue parse template, compile thành render function (JS), khi state đổi → re-render và update DOM thông minh (qua Virtual DOM).

```vue
<template>
  <div>
    <h1>{{ title }}</h1>
    <p>Người dùng: {{ user.name }}</p>
    <button @click="increment">{{ count }}</button>
  </div>
</template>
```

So với Razor:

```razor
<div>
  <h1>@title</h1>
  <p>Người dùng: @user.Name</p>
  <button @onclick="Increment">@count</button>
</div>
```

Cùng tư duy: chèn biến vào HTML, gắn event. Cú pháp khác nhau:

| Vue | Razor |
|---|---|
| `{{ value }}` | `@value` |
| `:attr="value"` | `attr="@value"` (tag helper) |
| `@click="handler"` | `@onclick="Handler"` |
| `v-if="condition"` | `@if (condition) { }` |
| `v-for="item in list"` | `@foreach (var item in list) { }` |

### 2. Text Interpolation — `{{ expression }}`

Cú pháp "mustache" — hai cặp ngoặc nhọn, chèn vào nơi cần text:

```vue
<script setup>
import { ref } from 'vue';

const message = ref('Hello Vue');
const count = ref(5);
const user = ref({ name: 'An', age: 25 });
</script>

<template>
  <p>{{ message }}</p>                      <!-- Hello Vue -->
  <p>Số: {{ count }}</p>                    <!-- Số: 5 -->
  <p>Gấp đôi: {{ count * 2 }}</p>           <!-- Gấp đôi: 10 -->
  <p>{{ user.name }} - {{ user.age }} tuổi</p>
  <p>{{ message.toUpperCase() }}</p>        <!-- HELLO VUE -->
  <p>{{ count > 3 ? 'lớn' : 'nhỏ' }}</p>    <!-- lớn -->
</template>
```

**Quy tắc**:

- Chỉ dùng cho **text content**, KHÔNG cho attribute (xem `v-bind` bài sau).
- Chấp nhận **JavaScript expression**, không phải statement.
- Vue tự động **HTML-escape** → an toàn XSS:

```vue
<script setup>
const userInput = '<script>alert("XSS")<\/script>';
</script>

<template>
  <p>{{ userInput }}</p>
  <!-- Render: &lt;script&gt;alert("XSS")&lt;/script&gt; -->
  <!-- HIỂN THỊ NHƯ TEXT, không chạy script -->
</template>
```

### 3. Expressions hợp lệ trong template

```vue
<template>
  <!-- ✅ Expression -->
  {{ count + 1 }}
  {{ message.split('').reverse().join('') }}
  {{ items.length === 0 ? 'Trống' : `${items.length} items` }}
  {{ user?.profile?.city ?? 'N/A' }}
  {{ formatDate(createdAt) }}

  <!-- ❌ Statement (KHÔNG hợp lệ) -->
  {{ const x = 1 }}        <!-- declaration không phải expression -->
  {{ if (x) { ... } }}     <!-- if statement -->
  {{ for (...) {} }}       <!-- for statement -->
</template>
```

**Có thể truy cập**:
- Mọi biến/function khai báo trong `<script setup>`.
- `Math`, `Date`, `JSON`, `console` (qua `app.config.globalProperties`).
- Globals như `Number`, `String`, `Array`...

**KHÔNG truy cập được**:
- `window`, `document` (vì lý do bảo mật template).
- Function/variable user-defined ngoài component (phải import vào).

### 4. Attribute Binding (giới thiệu)

`{{ }}` chỉ cho text content. Đối với attribute, dùng `v-bind:` hoặc shortcut `:`:

```vue
<template>
  <!-- ❌ SAI: {{ }} trong attribute -->
  <a href="{{ url }}">Link</a>

  <!-- ✅ ĐÚNG: v-bind: -->
  <a v-bind:href="url">Link</a>

  <!-- ✅ Shortcut -->
  <a :href="url">Link</a>
  <img :src="imageUrl" :alt="title" />
  <button :disabled="isLoading">Submit</button>
</template>
```

Chi tiết ở Bài 2.

### 5. `v-html` — Hiển thị HTML thô

Khi cần render HTML từ data (vd: nội dung blog):

```vue
<script setup>
const html = '<strong>Đậm</strong> và <em>nghiêng</em>';
</script>

<template>
  <p>{{ html }}</p>              <!-- text thô: <strong>Đậm</strong>... -->
  <p v-html="html"></p>           <!-- render HTML thật -->
</template>
```

**⚠ Cảnh báo XSS**: KHÔNG dùng `v-html` với data từ user. Chỉ dùng cho:
- HTML từ CMS (đã sanitize ở server).
- HTML từ markdown sau khi chạy qua sanitizer (vd: DOMPurify).

```javascript
// Trong .vue
import DOMPurify from 'dompurify';
const safeHtml = computed(() => DOMPurify.sanitize(rawHtml.value));
```

### 6. `v-text` — Alternative cho `{{ }}`

```vue
<template>
  <span>{{ message }}</span>
  <span v-text="message"></span>   <!-- tương đương -->
</template>
```

`v-text` ít dùng vì `{{ }}` ngắn hơn. Chỉ dùng khi cần override toàn bộ content của element.

### 7. `v-pre` — Bỏ qua compile

```vue
<template>
  <span v-pre>{{ this is not compiled }}</span>
  <!-- Render literal text: {{ this is not compiled }} -->
</template>
```

Hữu ích cho documentation hoặc display ví dụ Vue.

### 8. `v-once` — Render 1 lần (không re-render)

```vue
<template>
  <h1 v-once>{{ initialTitle }}</h1>
  <!-- initialTitle có đổi sau này thì vẫn giữ giá trị ban đầu -->
</template>
```

Tối ưu performance cho data tĩnh.

### 9. `v-memo` (Vue 3.2+) — Memoize template

```vue
<template>
  <div v-memo="[item.id, item.updatedAt]">
    <!-- Chỉ re-render khi item.id hoặc updatedAt thay đổi -->
    <ExpensiveComponent :item="item" />
  </div>
</template>
```

Tối ưu cao cấp, hiếm khi cần.

### 10. `v-cloak` — Tránh "flash" khi load

Khi page load chưa kịp, template `{{ }}` có thể hiện thô:

```html
<div id="app">
  {{ message }}    <!-- user thấy text "literal" trong 1 nháy -->
</div>
```

Cách tránh:

```vue
<template>
  <div v-cloak>{{ message }}</div>
</template>

<style>
[v-cloak] { display: none; }
</style>
```

Ít cần với Vite (HTML đã hidden) — nhưng biết để khi gặp.

### 11. Virtual DOM — Tại sao Vue nhanh

**Virtual DOM** = đại diện trong memory của DOM thật:

```
Virtual DOM = lightweight JS object
Real DOM    = browser API thật (chậm)
```

Khi state đổi:
1. Vue tạo Virtual DOM mới.
2. **Diff** với Virtual DOM cũ → tìm sự khác biệt.
3. Chỉ update **DOM thật** ở những chỗ đổi.

Lợi ích:
- Sửa state nhiều lần → batch update 1 lần.
- Không tự sửa DOM bằng tay → ít bug, code declarative.
- Cross-platform: có thể render ra Native (Vue Native), Canvas...

Bạn không phải code Virtual DOM — Vue làm hết.

## Mô tả & Giải thích

### Quy tắc 1 — Đừng đặt logic phức tạp trong template

```vue
<!-- ❌ Khó đọc, không tối ưu -->
<p>
  {{ orders.filter(o => o.status === 'paid')
            .reduce((s, o) => s + o.total, 0)
            .toLocaleString('vi-VN') }}đ
</p>

<!-- ✅ Đưa vào computed (Bài 6) -->
<script setup>
const totalPaid = computed(() =>
  orders.value
    .filter(o => o.status === 'paid')
    .reduce((s, o) => s + o.total, 0)
);
</script>

<template>
  <p>{{ totalPaid.toLocaleString('vi-VN') }}đ</p>
</template>
```

Lý do:
- Template phải đơn giản, dễ đọc.
- Logic phức tạp chạy lại MỖI lần re-render → có thể chậm.
- Computed có cache → chỉ tính khi dependency đổi.

### Quy tắc 2 — Đừng mutate trong template

```vue
<!-- ❌ -->
<p>{{ items.push('new') }}</p>    <!-- side effect trong render -->

<!-- ✅ -->
<button @click="items.push('new')">Add</button>
```

Template **chỉ đọc** state để render. Mutate state qua event handler.

### Quy tắc 3 — Reactive value tự unwrap trong template

```vue
<script setup>
const count = ref(0);
</script>

<template>
  <p>{{ count }}</p>          <!-- Không phải count.value - Vue tự unwrap -->
  <button @click="count++">+</button>   <!-- cũng tự unwrap -->
</template>
```

Trong `<script>` phải `count.value`. Trong template Vue tự xử lý → cú pháp gọn.

(Sẽ chi tiết ở Bài 5.)

### Tài liệu hay so sánh với Razor/Blazor

| | Vue | Razor |
|---|---|---|
| Text interp | `{{ value }}` | `@value` |
| Logic phức tạp | computed | property/method với `@()` |
| Raw HTML | `v-html="html"` | `@Html.Raw(html)` |
| Comment | `<!-- -->` | `@* *@` |
| Code block | `<script setup>` | `@code { }` |

Razor `@` strong typed compile-time. Vue `{{ }}` runtime, JS expression. Trade-off khác nhau.

## Code mẫu

Tạo component `src/components/TemplateDemo.vue` trong project `vue-tutorial`:

```vue
<script setup>
import { ref } from 'vue';

const message = ref('Hello, Vue!');
const count = ref(5);
const user = ref({
  name: 'Nguyễn An',
  age: 25,
  email: 'an@vhec.vn',
  profile: {
    city: 'Hà Nội',
    bio: '<strong>BE developer</strong> đang học Vue',
  },
});

const items = ref(['apple', 'banana', 'cherry']);
const price = ref(1_250_000);

function formatMoney(n) {
  return n.toLocaleString('vi-VN') + 'đ';
}
</script>

<template>
  <section>
    <h2>1. Text Interpolation</h2>
    <p>Message: {{ message }}</p>
    <p>Số: {{ count }}</p>
    <p>Gấp đôi: {{ count * 2 }}</p>
    <p>Số có làm tròn: {{ count.toFixed(2) }}</p>
  </section>

  <section>
    <h2>2. Property access (nested)</h2>
    <p>Tên: {{ user.name }}</p>
    <p>Tuổi: {{ user.age }}</p>
    <p>Thành phố: {{ user.profile.city }}</p>

    <h3>Optional chaining:</h3>
    <p>Phone: {{ user?.phone ?? 'Chưa có' }}</p>
    <p>Address: {{ user?.address?.zipCode ?? 'N/A' }}</p>
  </section>

  <section>
    <h2>3. Expression - method call</h2>
    <p>Hoa: {{ message.toUpperCase() }}</p>
    <p>Đảo: {{ message.split('').reverse().join('') }}</p>
    <p>Độ dài: {{ message.length }}</p>
    <p>Items: {{ items.join(' / ') }}</p>
    <p>Items count: {{ items.length }}</p>
  </section>

  <section>
    <h2>4. Ternary &amp; conditional</h2>
    <p>{{ count > 3 ? 'Lớn' : 'Nhỏ' }}</p>
    <p>{{ items.length === 0 ? 'Rỗng' : `Có ${items.length} item` }}</p>
  </section>

  <section>
    <h2>5. Gọi function</h2>
    <p>Giá: {{ formatMoney(price) }}</p>
    <p>Math: π = {{ Math.PI.toFixed(4) }}</p>
    <p>Date: {{ new Date().toLocaleDateString('vi-VN') }}</p>
  </section>

  <section>
    <h2>6. v-html (cẩn thận XSS)</h2>
    <p>v-text: {{ user.profile.bio }}</p>
    <p v-html="user.profile.bio"></p>
  </section>

  <section>
    <h2>7. v-once (chỉ render 1 lần)</h2>
    <p v-once>Init message: {{ message }}</p>
    <button @click="message = 'Đã đổi'">Đổi message</button>
    <p>Reactive message: {{ message }}</p>
  </section>

  <section>
    <h2>8. v-pre</h2>
    <code v-pre>Nội dung này không compile: {{ count }}</code>
  </section>
</section>
</template>

<style scoped>
section {
  background: #f9fafb;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 12px 16px;
  margin: 8px 0;
}
h2 { color: #2563eb; margin: 0 0 8px; font-size: 1rem; }
h3 { margin: 8px 0 4px; color: #6b7280; }
p { margin: 4px 0; font-family: monospace; }
code { background: #fef3c7; padding: 4px 8px; border-radius: 4px; }
button { padding: 6px 12px; margin: 4px 0; }
</style>
```

Thêm vào `App.vue`:

```vue
<script setup>
import TemplateDemo from './components/TemplateDemo.vue';
</script>

<template>
  <main>
    <h1>Template Syntax Demo</h1>
    <TemplateDemo />
  </main>
</template>
```

Chạy `npm run dev` → bạn thấy tất cả mục được render đúng.

## Thực hành

### Bài 1 — Warm-up trong Playground (~10 phút)

Vào <https://play.vuejs.org/> hoặc dùng project local.

Tạo component:

```vue
<script setup>
import { ref } from 'vue';

const todo = ref({
  id: 1,
  title: 'Học Vue 3',
  completed: false,
  priority: 'high',
  tags: ['urgent', 'important'],
  createdAt: '2026-05-21',
});
</script>

<template>
  <!-- TODO: render todo theo các yêu cầu -->
</template>
```

Trong `<template>` viết:

1. Tiêu đề: `<h2>` chứa `todo.title`.
2. Badge bên cạnh tiêu đề:
   - Nếu completed → "✅ Done"
   - Chưa → "⏳ Pending"
3. Hiển thị priority bằng emoji:
   - 'high' → 🔴
   - 'medium' → 🟡
   - 'low' → 🟢
4. Hiển thị tags: cách nhau bằng dấu phẩy.
5. Date: `new Date(todo.createdAt).toLocaleDateString('vi-VN')`.
6. Số tags: nếu 0 thì "Không có tag", còn không thì "X tag".

Gợi ý: dùng ternary và method `.join()`, `.length`.

### Bài 2 — Bài chính: Card sản phẩm (~30 phút)

Tạo `src/components/ProductCard.vue`:

```vue
<script setup>
import { ref } from 'vue';

const product = ref({
  id: 1,
  name: 'iPhone 15 Pro',
  price: 27_990_000,
  originalPrice: 30_990_000,
  discount: 10,         // %
  rating: 4.8,
  reviews: 1243,
  stock: 5,
  description: 'Smartphone <strong>cao cấp</strong> của Apple với chip A17 Pro.',
  tags: ['new', 'hot'],
  image: 'https://picsum.photos/seed/iphone/400/300',
});
</script>

<template>
  <!-- TODO -->
</template>

<style scoped>
/* TODO: style đẹp */
</style>
```

**Yêu cầu trong `<template>`**:

1. Hình sản phẩm (img `:src`).
2. Tên sản phẩm — h3.
3. Giá hiện tại (formatted VND, in đỏ to).
4. Giá gốc (gạch ngang, nhỏ, xám) — chỉ hiện nếu `discount > 0`.
5. Badge `-10%` ở góc — chỉ hiện nếu có discount.
6. Rating: dùng emoji ⭐ × số nguyên rating (gợi ý: `'⭐'.repeat(Math.round(product.rating))`).
7. Số reviews trong ngoặc: `(1.243 reviews)`.
8. Stock:
   - `> 10` → "Còn hàng" (xanh).
   - `1-10` → "Chỉ còn {n} sản phẩm" (cam).
   - `0` → "Hết hàng" (đỏ).
9. Description: dùng `v-html` (mock OK vì hardcode).
10. Tags: hiển thị từng tag dưới dạng badge nhỏ.

Lưu ý: dùng ternary trong template; cố tránh viết logic phức tạp trong `{{ }}`.

### Bài 3 — Thử thách: Stat card dashboard (optional)

Tạo `StatCard.vue` hiển thị:

```javascript
const stats = ref({
  totalUsers: 12_345,
  growth: 8.5,           // %
  trend: 'up',           // 'up' | 'down' | 'same'
  comparedTo: 'tháng trước',
});
```

- Số to ở giữa, format bằng `toLocaleString('vi-VN')`.
- Mũi tên: ↗ (up, xanh) / ↘ (down, đỏ) / → (same, xám).
- % growth có dấu + nếu up.
- Tooltip mô tả khi hover.

## Tự kiểm tra

- [ ] Tôi dùng `{{ }}` để chèn data vào HTML.
- [ ] Tôi viết expression (không statement) trong `{{ }}`.
- [ ] Tôi dùng `v-html` cho HTML thô và biết XSS risk.
- [ ] Tôi nhớ `{{ }}` chỉ cho text content, không cho attribute (phải `:`).
- [ ] Tôi đưa logic phức tạp ra computed thay vì viết dài trong template.
- [ ] Tôi không mutate state trong template.
- [ ] Tôi nhớ trong template `ref` tự unwrap, không cần `.value`.

## Tham khảo

- Template syntax: <https://vuejs.org/guide/essentials/template-syntax.html>
- v-html: <https://vuejs.org/api/built-in-directives.html#v-html>
- Virtual DOM explainer: <https://vuejs.org/guide/extras/rendering-mechanism.html>

---

⬅ [Giai đoạn 5 - Bài 5: Vue instance](../05-khoi-dau-vue-3/05-vue-instance-va-createApp.md) &nbsp;|&nbsp; ➡ [Bài 2: Directives v-bind, v-on, v-model](./02-directives-v-bind-v-on-v-model.md)
