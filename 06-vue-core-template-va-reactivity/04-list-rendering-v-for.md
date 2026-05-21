# Giai đoạn 6 - Bài 4: List rendering — v-for và key

## Mục tiêu

Sau bài này bạn sẽ:

- Sử dụng **`v-for`** để render array, object, range (number).
- Hiểu vai trò **CỰC QUAN TRỌNG** của `:key` và lý do bắt buộc.
- Lồng nested `v-for`.
- Kết hợp `v-for` với `v-if` đúng cách (không phá luật).
- Render filter / sort / search list.
- Tránh các pitfall thường gặp với reactive array.

## Lý thuyết

### 1. `v-for` với array

```vue
<script setup>
import { ref } from 'vue';

const fruits = ref([
  { id: 1, name: 'Táo', price: 30 },
  { id: 2, name: 'Chuối', price: 15 },
  { id: 3, name: 'Cam', price: 25 },
]);
</script>

<template>
  <ul>
    <li v-for="fruit in fruits" :key="fruit.id">
      {{ fruit.name }} - {{ fruit.price }}đ
    </li>
  </ul>
</template>
```

#### Lấy cả index

```vue
<li v-for="(fruit, index) in fruits" :key="fruit.id">
  {{ index + 1 }}. {{ fruit.name }}
</li>
```

#### Destructure trong v-for

```vue
<li v-for="{ id, name, price } in fruits" :key="id">
  {{ name }}: {{ price }}đ
</li>
```

Cực gọn nếu chỉ dùng vài property.

### 2. `:key` — CỰC KỲ QUAN TRỌNG

`:key` là **identifier duy nhất** của mỗi item. Vue dùng nó để track item nào đã thay đổi/thêm/xóa.

#### Vì sao bắt buộc?

```vue
<!-- ❌ KHÔNG có key - Vue cảnh báo -->
<li v-for="user in users">{{ user.name }}</li>
```

Khi mảng đổi, Vue dùng thuật toán "in-place patch" — match từng item theo **vị trí**. Vấn đề:

```javascript
// Trước: [Alice, Bob, Charlie]
// Sau (xóa Bob): [Alice, Charlie]
```

Vue thấy:
- Index 0: Alice → Alice ✅ (giữ nguyên)
- Index 1: Bob → Charlie (update DOM của Bob thành Charlie text)
- Index 2: Charlie → null (xóa)

Vue làm 2 thao tác. Nếu mỗi item có form state, state của Charlie sẽ "kế thừa" state của Bob → BUG.

#### Với `:key`:

```vue
<li v-for="user in users" :key="user.id">{{ user.name }}</li>
```

Vue thấy:
- Key 1 (Alice): còn → giữ.
- Key 2 (Bob): mất → xóa.
- Key 3 (Charlie): còn → giữ.

Chỉ 1 thao tác. State chuẩn xác.

#### Quy tắc chọn `:key`

```vue
<!-- ✅ TỐT: id duy nhất, ổn định -->
<li v-for="u in users" :key="u.id">

<!-- ✅ TỐT: combination string -->
<li v-for="m in messages" :key="`${m.userId}-${m.timestamp}`">

<!-- ⚠ XẤU: index (chỉ chấp nhận khi list KHÔNG bao giờ reorder/insert giữa) -->
<li v-for="(item, i) in items" :key="i">

<!-- ❌ TỆ: Math.random() - mọi item luôn "khác" → re-render mọi thứ -->
<li v-for="item in items" :key="Math.random()">
```

**Quy tắc**: dùng property có sẵn (id, uuid, slug). Nếu list **không sort, không thêm giữa** → có thể dùng index. Còn lại luôn dùng id.

### 3. `v-for` với object

```vue
<script setup>
const user = ref({
  name: 'An',
  age: 25,
  city: 'HN',
});
</script>

<template>
  <!-- Chỉ value -->
  <li v-for="value in user" :key="value">{{ value }}</li>

  <!-- Cả key, value -->
  <li v-for="(value, key) in user" :key="key">
    {{ key }}: {{ value }}
  </li>

  <!-- Đủ key, value, index -->
  <li v-for="(value, key, i) in user" :key="key">
    {{ i }}. {{ key }} = {{ value }}
  </li>
</template>
```

### 4. `v-for` với range (number)

```vue
<!-- Lặp 1..5 -->
<span v-for="n in 5" :key="n">{{ n }}</span>
<!-- Output: 1 2 3 4 5 -->
```

Hữu ích cho:
- Star rating (render ⭐ × N).
- Pagination buttons.
- Loading skeleton placeholder.

### 5. `v-for` với `<template>` — Group element

```vue
<template>
  <dl>
    <template v-for="user in users" :key="user.id">
      <dt>{{ user.name }}</dt>
      <dd>{{ user.email }}</dd>
    </template>
  </dl>
</template>
```

Mỗi user render thành 2 element `<dt>` + `<dd>` — không có wrapper.

**Lưu ý**: với `<template v-for>`, đặt `:key` ở `<template>`, không phải con bên trong.

### 6. `v-for` + `v-if` — Đúng cách

```vue
<!-- ❌ Vue 3 không cho dùng cùng element -->
<li v-for="u in users" v-if="u.active" :key="u.id">{{ u.name }}</li>

<!-- ✅ Cách 1: filter trước (RECOMMENDED) -->
<script setup>
const activeUsers = computed(() => users.value.filter(u => u.active));
</script>
<template>
  <li v-for="u in activeUsers" :key="u.id">{{ u.name }}</li>
</template>

<!-- ✅ Cách 2: <template> wrapper -->
<template v-for="u in users" :key="u.id">
  <li v-if="u.active">{{ u.name }}</li>
</template>
```

Cách 1 tốt hơn:
- Computed tự cache.
- Tránh duyệt mảng lớn khi đa số bị filter.

### 7. Nested `v-for`

```vue
<script setup>
const categories = ref([
  {
    id: 1, name: 'Tech',
    products: [
      { id: 11, name: 'Laptop' },
      { id: 12, name: 'Phone' },
    ],
  },
  {
    id: 2, name: 'Fashion',
    products: [
      { id: 21, name: 'Shirt' },
    ],
  },
]);
</script>

<template>
  <div v-for="cat in categories" :key="cat.id">
    <h3>{{ cat.name }}</h3>
    <ul>
      <li v-for="prod in cat.products" :key="prod.id">
        {{ prod.name }}
      </li>
    </ul>
  </div>
</template>
```

Mỗi cấp `v-for` cần `:key` riêng.

### 8. Reactivity với array — Mutating vs Non-mutating

Vue **detect** thay đổi của array qua 2 cách:

#### Mutating methods (Vue track được)

```javascript
users.value.push(newUser);       // ✅
users.value.pop();                // ✅
users.value.splice(0, 1);         // ✅
users.value.sort();               // ✅
users.value.reverse();            // ✅
```

#### Reassignment (Vue cũng track được)

```javascript
users.value = [...users.value, newUser];     // ✅
users.value = users.value.filter(...);        // ✅
users.value = users.value.map(...);           // ✅
```

#### Direct index assignment (Vue 3 track được, Vue 2 không!)

```javascript
users.value[0] = newUser;     // ✅ Vue 3 OK, Vue 2 bug
users.value.length = 0;        // ✅ Vue 3 OK
```

→ Vue 3 fix hết quirk của Vue 2.

#### Pattern thực tế

```javascript
// Thêm
todos.value.push(newTodo);

// Xóa
todos.value = todos.value.filter(t => t.id !== targetId);

// Update 1 item
const index = todos.value.findIndex(t => t.id === targetId);
if (index >= 0) {
  todos.value[index] = { ...todos.value[index], done: true };
}

// Hoặc map (immutable)
todos.value = todos.value.map(t =>
  t.id === targetId ? { ...t, done: true } : t
);
```

### 9. Pattern: Filter + Sort + Search

```vue
<script setup>
import { ref, computed } from 'vue';

const products = ref([
  { id: 1, name: 'iPhone', price: 25_000_000, category: 'tech' },
  { id: 2, name: 'Áo thun', price: 200_000, category: 'fashion' },
  { id: 3, name: 'MacBook', price: 35_000_000, category: 'tech' },
  // ...
]);

const search = ref('');
const filterCategory = ref('');
const sortBy = ref('name');     // 'name' | 'price-asc' | 'price-desc'

const filtered = computed(() => {
  let result = products.value;

  // Filter category
  if (filterCategory.value) {
    result = result.filter(p => p.category === filterCategory.value);
  }

  // Search
  if (search.value) {
    const kw = search.value.toLowerCase();
    result = result.filter(p => p.name.toLowerCase().includes(kw));
  }

  // Sort
  switch (sortBy.value) {
    case 'name':       return [...result].sort((a, b) => a.name.localeCompare(b.name));
    case 'price-asc':  return [...result].sort((a, b) => a.price - b.price);
    case 'price-desc': return [...result].sort((a, b) => b.price - a.price);
    default: return result;
  }
});
</script>

<template>
  <input v-model="search" placeholder="Tìm..." />
  <select v-model="filterCategory">
    <option value="">Tất cả</option>
    <option value="tech">Tech</option>
    <option value="fashion">Fashion</option>
  </select>
  <select v-model="sortBy">
    <option value="name">Tên A-Z</option>
    <option value="price-asc">Giá thấp → cao</option>
    <option value="price-desc">Giá cao → thấp</option>
  </select>

  <p>Hiển thị {{ filtered.length }} / {{ products.length }} sản phẩm</p>

  <article v-for="p in filtered" :key="p.id">
    <h3>{{ p.name }}</h3>
    <p>{{ p.price.toLocaleString('vi-VN') }}đ</p>
  </article>

  <p v-if="filtered.length === 0">Không tìm thấy sản phẩm.</p>
</template>
```

Đây là pattern bạn dùng **mọi ngày**.

## Mô tả & Giải thích

### Khi nào index làm key OK?

```javascript
// List tĩnh, không thêm/xóa/sort
const tabs = ['Home', 'About', 'Contact'];
```

```vue
<li v-for="(tab, i) in tabs" :key="i">{{ tab }}</li>
```

OK vì:
- Không bao giờ insert giữa.
- Không có state ở mỗi item.

Còn list dynamic — luôn dùng id.

### Performance — List lớn

Với list > 1000 items:

1. **Virtual scrolling**: chỉ render item visible. Lib: `vue-virtual-scroller`.
2. **Pagination**: chia thành nhiều trang.
3. **Lazy load**: scroll xuống mới fetch thêm.

Vue không lo render list nhỏ-vừa (< 500 items). Nhưng đừng dump cả triệu rows.

### Mistake: Mutate object trong list

```javascript
// ❌ Mutate trực tiếp object reference
function toggleDone(id) {
  const t = todos.value.find(t => t.id === id);
  t.done = !t.done;   // OK với Vue 3, nhưng dễ nhầm
}

// ✅ Immutable update (chuẩn Vue/React)
function toggleDone(id) {
  todos.value = todos.value.map(t =>
    t.id === id ? { ...t, done: !t.done } : t
  );
}
```

Vue 3 cho phép mutate vì Proxy. Nhưng:
- Immutable code dễ debug (DevTools time-travel).
- Tránh subtle bug khi share object reference.

Bạn chọn style nào miễn nhất quán. Khóa này nghiêng về **immutable**.

### So sánh với .NET/Razor

```razor
@foreach (var user in users)
{
    <li @key="user.Id">@user.Name</li>
}
```

```vue
<li v-for="user in users" :key="user.id">{{ user.name }}</li>
```

Cùng concept. Blazor có `@key` y hệt Vue `:key` — cùng ý tưởng.

## Code mẫu

Tạo `src/components/VForDemo.vue`:

```vue
<script setup>
import { ref, computed } from 'vue';

// 1. List sản phẩm
const products = ref([
  { id: 1, name: 'iPhone 15', price: 25_990_000, category: 'tech', stock: 5 },
  { id: 2, name: 'Áo polo', price: 350_000, category: 'fashion', stock: 20 },
  { id: 3, name: 'MacBook M3', price: 32_990_000, category: 'tech', stock: 0 },
  { id: 4, name: 'Quần jeans', price: 500_000, category: 'fashion', stock: 15 },
  { id: 5, name: 'AirPods', price: 4_990_000, category: 'tech', stock: 12 },
]);

// 2. Object
const user = ref({
  name: 'Nguyễn An',
  email: 'an@vhec.vn',
  age: 25,
  city: 'Hà Nội',
});

// 3. Nested data
const categories = ref([
  {
    id: 1,
    name: 'Frontend',
    skills: [
      { id: 'html', name: 'HTML', level: 5 },
      { id: 'css', name: 'CSS', level: 4 },
      { id: 'js', name: 'JavaScript', level: 4 },
      { id: 'vue', name: 'Vue 3', level: 3 },
    ],
  },
  {
    id: 2,
    name: 'Backend',
    skills: [
      { id: 'csharp', name: 'C#', level: 5 },
      { id: 'dotnet', name: '.NET Core', level: 5 },
      { id: 'sql', name: 'SQL', level: 4 },
    ],
  },
]);

// 4. Filter + sort + search
const search = ref('');
const filter = ref('all');
const sortBy = ref('name');

const visibleProducts = computed(() => {
  let r = products.value;

  if (filter.value === 'in-stock') r = r.filter(p => p.stock > 0);
  if (filter.value === 'tech') r = r.filter(p => p.category === 'tech');
  if (filter.value === 'fashion') r = r.filter(p => p.category === 'fashion');

  if (search.value) {
    const kw = search.value.toLowerCase();
    r = r.filter(p => p.name.toLowerCase().includes(kw));
  }

  switch (sortBy.value) {
    case 'name':       return [...r].sort((a, b) => a.name.localeCompare(b.name));
    case 'price-asc':  return [...r].sort((a, b) => a.price - b.price);
    case 'price-desc': return [...r].sort((a, b) => b.price - a.price);
    default: return r;
  }
});

// 5. Mutation example - add/remove
function addProduct() {
  const id = Date.now();
  products.value.push({
    id,
    name: `Sản phẩm ${id}`,
    price: Math.floor(Math.random() * 10_000_000),
    category: 'tech',
    stock: 10,
  });
}

function removeProduct(id) {
  products.value = products.value.filter(p => p.id !== id);
}

function increaseStock(id) {
  products.value = products.value.map(p =>
    p.id === id ? { ...p, stock: p.stock + 1 } : p
  );
}
</script>

<template>
  <section>
    <h2>1. v-for với array (basic)</h2>
    <ul>
      <li v-for="p in products" :key="p.id">
        {{ p.name }} - {{ p.price.toLocaleString('vi-VN') }}đ
      </li>
    </ul>
  </section>

  <section>
    <h2>2. v-for với index</h2>
    <ol>
      <li v-for="(p, i) in products" :key="p.id">
        #{{ i + 1 }}: {{ p.name }}
      </li>
    </ol>
  </section>

  <section>
    <h2>3. v-for với destructuring</h2>
    <ul>
      <li v-for="{ id, name, price } in products" :key="id">
        {{ name }} ({{ price }})
      </li>
    </ul>
  </section>

  <section>
    <h2>4. v-for với object</h2>
    <dl>
      <template v-for="(value, key) in user" :key="key">
        <dt>{{ key }}</dt>
        <dd>{{ value }}</dd>
      </template>
    </dl>
  </section>

  <section>
    <h2>5. v-for với range (number)</h2>
    <p>Stars: <span v-for="n in 5" :key="n">⭐</span></p>
    <p>Numbers: <span v-for="n in 10" :key="n">{{ n }} </span></p>
  </section>

  <section>
    <h2>6. Nested v-for</h2>
    <div v-for="cat in categories" :key="cat.id">
      <h3>{{ cat.name }}</h3>
      <ul>
        <li v-for="skill in cat.skills" :key="skill.id">
          {{ skill.name }} - {{ '⭐'.repeat(skill.level) }}
        </li>
      </ul>
    </div>
  </section>

  <section>
    <h2>7. Filter + Search + Sort</h2>
    <div class="controls">
      <input v-model="search" placeholder="🔍 Tìm..." />
      <select v-model="filter">
        <option value="all">Tất cả</option>
        <option value="in-stock">Còn hàng</option>
        <option value="tech">Tech</option>
        <option value="fashion">Fashion</option>
      </select>
      <select v-model="sortBy">
        <option value="name">Tên A-Z</option>
        <option value="price-asc">Giá thấp → cao</option>
        <option value="price-desc">Giá cao → thấp</option>
      </select>
    </div>

    <p>Hiển thị {{ visibleProducts.length }} / {{ products.length }} sản phẩm</p>

    <article v-for="p in visibleProducts" :key="p.id" class="product">
      <h3>{{ p.name }} <small>({{ p.category }})</small></h3>
      <p>Giá: {{ p.price.toLocaleString('vi-VN') }}đ</p>
      <p>
        Tồn:
        <span :class="['stock', p.stock === 0 ? 'out' : p.stock < 10 ? 'low' : 'ok']">
          {{ p.stock === 0 ? 'Hết hàng' : `${p.stock} sp` }}
        </span>
      </p>
      <button @click="increaseStock(p.id)">+1 stock</button>
      <button @click="removeProduct(p.id)" class="danger">Xóa</button>
    </article>

    <p v-if="visibleProducts.length === 0" class="empty">
      Không có sản phẩm nào phù hợp.
    </p>

    <button @click="addProduct" class="add">+ Thêm sản phẩm</button>
  </section>
</template>

<style scoped>
section { background: #f9fafb; padding: 12px 16px; margin: 8px 0; border-radius: 8px; }
h2 { color: #2563eb; font-size: 1rem; margin: 0 0 12px; }
.controls { display: flex; gap: 8px; margin-bottom: 12px; flex-wrap: wrap; }
input, select { padding: 6px 10px; border: 1px solid #ccc; border-radius: 4px; }

.product {
  background: white; padding: 12px; margin: 8px 0;
  border: 1px solid #e5e7eb; border-radius: 4px;
}
.product h3 { margin: 0 0 4px; }
.product p { margin: 4px 0; font-size: 14px; }

.stock { font-weight: bold; padding: 2px 8px; border-radius: 4px; }
.stock.ok { background: #d1fae5; color: #065f46; }
.stock.low { background: #fef3c7; color: #92400e; }
.stock.out { background: #fee2e2; color: #991b1b; }

button { padding: 4px 10px; margin: 4px 2px; cursor: pointer; }
button.danger { background: #ef4444; color: white; border: none; }
button.add { background: #16a34a; color: white; border: none; padding: 8px 16px; }

.empty { color: #6b7280; text-align: center; padding: 24px; }

dl { display: grid; grid-template-columns: 100px 1fr; gap: 4px 12px; }
dt { font-weight: bold; }
</style>
```

## Thực hành

### Bài 1 — Warm-up (~10 phút)

Trong Playground hoặc local:

```javascript
const todos = ref([
  { id: 1, text: 'Học Vue', done: true },
  { id: 2, text: 'Học Router', done: false },
  { id: 3, text: 'Học Pinia', done: false },
]);
```

Trong template, render:

1. Số todo đã xong: "X / Y việc xong".
2. List todo, mỗi todo:
   - Checkbox (đã có `v-model`).
   - Text gạch ngang nếu done.
3. Section "Hoàn thành" và "Chưa hoàn thành" — group todo theo done.

### Bài 2 — Bài chính: Shopping Cart (~40 phút)

Tạo `ShoppingCart.vue`:

```vue
<script setup>
import { ref, computed } from 'vue';

const items = ref([
  { id: 1, name: 'Áo thun trắng', price: 250_000, qty: 1, image: 'https://picsum.photos/seed/shirt/100' },
  { id: 2, name: 'Quần jeans', price: 800_000, qty: 2, image: 'https://picsum.photos/seed/jeans/100' },
  { id: 3, name: 'Giày thể thao', price: 1_500_000, qty: 1, image: 'https://picsum.photos/seed/shoes/100' },
]);

const discount = ref(0);  // %
const couponCode = ref('');

// TODO: viết logic
function increase(id) {}
function decrease(id) {}
function remove(id) {}
function applyCoupon() {}

const subtotal = computed(() => {/* ... */});
const discountAmount = computed(() => {/* ... */});
const total = computed(() => {/* ... */});
</script>

<template>
  <!-- TODO: viết template -->
</template>
```

**Yêu cầu**:

1. Hiển thị list cart items, mỗi item có:
   - Ảnh (img).
   - Tên.
   - Giá đơn vị.
   - Quantity controls: `-`, số, `+`.
   - Subtotal của item = price × qty.
   - Button "Xóa".

2. Nếu cart rỗng → hiển thị "🛒 Giỏ hàng trống".

3. Methods:
   - `increase(id)`: qty + 1.
   - `decrease(id)`: qty - 1, nếu qty = 0 thì remove.
   - `remove(id)`: xóa khỏi cart (immutable).

4. Coupon code input và button "Apply":
   - Code `SALE10` → discount 10%.
   - Code `SALE20` → discount 20%.
   - Code khác → alert "Invalid code".

5. Tóm tắt:
   - Subtotal: tổng tiền hàng.
   - Discount: -X%.
   - Total: tiền cuối.

6. Sort items theo subtotal giảm dần (option toggle "Sort by total").

### Bài 3 — Thử thách: Tree component (optional)

Tạo `TreeView.vue` render data dạng tree:

```javascript
const tree = ref([
  {
    id: 1, name: 'Documents',
    children: [
      { id: 11, name: 'Resume.pdf' },
      {
        id: 12, name: 'Projects',
        children: [
          { id: 121, name: 'Vue tutorial' },
          { id: 122, name: 'Blog' },
        ],
      },
    ],
  },
  {
    id: 2, name: 'Pictures',
    children: [
      { id: 21, name: 'avatar.jpg' },
      { id: 22, name: 'vacation.jpg' },
    ],
  },
]);
```

Mỗi node có children → render nested v-for. Có thể expand/collapse khi click vào folder.

Gợi ý: tạo component **recursive** `TreeNode.vue` gọi chính nó.

## Tự kiểm tra

- [ ] Tôi luôn dùng `:key` với `v-for`, không bao giờ quên.
- [ ] Tôi chọn `:key` từ id duy nhất, không dùng index khi list dynamic.
- [ ] Tôi không kết hợp `v-for` và `v-if` cùng element.
- [ ] Tôi dùng `computed` để filter/sort thay vì làm trong template.
- [ ] Tôi dùng `<template v-for>` khi cần group element.
- [ ] Tôi nắm khi nào mutate (`push`, `splice`) vs immutable (`filter`, `map`).
- [ ] Tôi viết được pattern filter+sort+search trên array.

## Tham khảo

- v-for: <https://vuejs.org/guide/essentials/list.html>
- Maintaining state with key: <https://vuejs.org/api/built-in-special-attributes.html#key>
- v-for with v-if: <https://vuejs.org/guide/essentials/list.html#v-for-with-v-if>

---

⬅ [Bài 3: v-if & v-show](./03-conditional-rendering-v-if-v-show.md) &nbsp;|&nbsp; ➡ [Bài 5: Reactivity ref & reactive](./05-reactivity-ref-va-reactive.md)
