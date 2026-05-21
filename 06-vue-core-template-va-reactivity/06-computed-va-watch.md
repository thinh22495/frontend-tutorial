# Giai đoạn 6 - Bài 6: `computed` và `watch`

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **`computed`** — derived state với cache tự động.
- Phân biệt `computed` vs **method** vs **plain function** — khi nào dùng cái nào.
- Sử dụng **writable computed** (getter + setter).
- Sử dụng **`watch`** để side-effect khi state đổi.
- Phân biệt `watch` vs **`watchEffect`** — và pattern khác nhau.
- Cấu hình `watch` với options: `immediate`, `deep`, `flush`.
- Hủy watcher khi cần.
- So sánh với .NET — `INotifyPropertyChanged` + computed property.

## Lý thuyết

### 1. `computed` — Derived state có cache

**Computed** = giá trị **tính từ** state khác. Tự cache và tự cập nhật khi dependency đổi.

```vue
<script setup>
import { ref, computed } from 'vue';

const firstName = ref('Nguyễn');
const lastName = ref('An');

const fullName = computed(() => `${firstName.value} ${lastName.value}`);
</script>

<template>
  <p>Họ tên: {{ fullName }}</p>
  <input v-model="firstName" />
  <input v-model="lastName" />
</template>
```

Đặc tính:
- `fullName` **tự re-compute** khi `firstName` hoặc `lastName` đổi.
- **Cache**: nếu dependency không đổi, gọi `fullName.value` 100 lần → chỉ tính 1 lần.
- Truy cập `.value` như ref (cũng là ref).

### 2. `computed` vs method — Tại sao computed?

```vue
<script setup>
import { ref, computed } from 'vue';

const items = ref([
  { price: 100, qty: 2 },
  { price: 50, qty: 5 },
]);

// Method
function getTotal() {
  console.log('Tính method');
  return items.value.reduce((s, i) => s + i.price * i.qty, 0);
}

// Computed
const total = computed(() => {
  console.log('Tính computed');
  return items.value.reduce((s, i) => s + i.price * i.qty, 0);
});
</script>

<template>
  <p>Method 1: {{ getTotal() }}</p>     <!-- log "Tính method" -->
  <p>Method 2: {{ getTotal() }}</p>     <!-- log "Tính method" lần 2 -->
  <p>Method 3: {{ getTotal() }}</p>     <!-- log "Tính method" lần 3 -->

  <p>Computed 1: {{ total }}</p>        <!-- log "Tính computed" -->
  <p>Computed 2: {{ total }}</p>        <!-- KHÔNG log - dùng cache -->
  <p>Computed 3: {{ total }}</p>        <!-- KHÔNG log - dùng cache -->
</template>
```

→ Method chạy mỗi lần render. Computed chỉ chạy khi cần.

**Quy tắc**:

- **Computed**: derived state phụ thuộc reactive data, sẽ hiển thị trong template.
- **Method**: action có side effect, hoặc cần argument runtime.

### 3. Writable Computed (ít dùng nhưng có chỗ)

```vue
<script setup>
import { ref, computed } from 'vue';

const firstName = ref('');
const lastName = ref('');

const fullName = computed({
  get() {
    return `${firstName.value} ${lastName.value}`.trim();
  },
  set(value) {
    const parts = value.split(' ');
    firstName.value = parts[0] ?? '';
    lastName.value = parts.slice(1).join(' ');
  },
});
</script>

<template>
  <!-- v-model có thể bind vào fullName -->
  <input v-model="fullName" placeholder="Họ và tên..." />
  <p>First: {{ firstName }}, Last: {{ lastName }}</p>
</template>
```

Gõ "Nguyễn An" vào input → setter chia thành firstName/lastName.

Dùng cho:
- Format/parse khi bind v-model.
- Adapter giữa state internal và UI display.

### 4. `watch` — Side effect khi state đổi

```vue
<script setup>
import { ref, watch } from 'vue';

const count = ref(0);

watch(count, (newVal, oldVal) => {
  console.log(`Count đổi từ ${oldVal} sang ${newVal}`);
});
</script>
```

Watch nhận:

1. **Source** — ref/computed/reactive/function trả về data.
2. **Callback** — chạy khi source đổi, nhận `(newValue, oldValue)`.

### 5. Watch các loại source

```javascript
// Single ref
watch(count, (newVal, oldVal) => { /* ... */ });

// Nhiều source (array)
watch([count, name], ([newCount, newName], [oldCount, oldName]) => {
  // chạy khi 1 trong 2 đổi
});

// Reactive object → cần dùng getter function
const user = reactive({ name: 'A', age: 25 });

watch(
  () => user.name,           // getter
  (newName) => { /* ... */ },
);

watch(
  () => user,                // toàn object
  (newUser) => { /* ... */ },
  { deep: true }              // mới detect nested changes
);

// Watch property của ref object
const user = ref({ name: 'A' });

watch(
  () => user.value.name,
  (newName) => { /* ... */ },
);
```

### 6. Options của watch

```javascript
watch(source, callback, {
  immediate: true,     // chạy callback ngay lập tức (không đợi đổi lần đầu)
  deep: true,          // theo dõi nested changes
  flush: 'post',       // chạy callback sau khi DOM update ('pre' | 'post' | 'sync')
  once: true,          // chỉ chạy 1 lần (Vue 3.4+)
});
```

#### `immediate: true`

```javascript
const userId = ref(1);

watch(userId, async (id) => {
  const user = await fetchUser(id);
  // ...
}, { immediate: true });   // chạy ngay với userId=1
```

Hữu ích khi cần fetch initial data dựa trên ref.

#### `deep: true`

```javascript
const form = reactive({ user: { name: 'A' } });

// ❌ Không trigger khi user.name đổi
watch(form, () => console.log('changed'));

// ✅ Deep
watch(form, () => console.log('changed'), { deep: true });

// Hoặc dùng getter (preferred):
watch(() => form.user.name, () => console.log('changed'));
```

`deep: true` tốn performance hơn — chỉ dùng khi cần.

### 7. `watchEffect` — Auto-track dependencies

Khác `watch` (phải khai báo source), `watchEffect` **tự detect** ref nào được dùng:

```javascript
import { ref, watchEffect } from 'vue';

const count = ref(0);
const name = ref('A');

watchEffect(() => {
  console.log(`count=${count.value}, name=${name.value}`);
});

// Khi count hoặc name đổi → callback chạy lại
// Chạy 1 lần đầu để detect deps
```

#### `watch` vs `watchEffect`

| | `watch` | `watchEffect` |
|---|---|---|
| Khai báo source | Tường minh | Tự auto-detect |
| Chạy lần đầu | Không (trừ `immediate: true`) | ✅ Chạy ngay |
| Có oldValue? | ✅ | ❌ |
| Granular control | Cao hơn | Thấp hơn |

Quy tắc:
- **`watch`** khi cần access `oldValue` hoặc kiểm soát chính xác source.
- **`watchEffect`** khi side-effect đơn giản, dependencies tự nhiên.

### 8. Pattern: Fetch khi prop đổi

```vue
<script setup>
import { ref, watch } from 'vue';
const props = defineProps(['userId']);

const user = ref(null);
const loading = ref(false);

watch(
  () => props.userId,
  async (id) => {
    if (!id) return;
    loading.value = true;
    user.value = await fetchUser(id);
    loading.value = false;
  },
  { immediate: true }   // fetch ngay với prop ban đầu
);
</script>
```

### 9. Pattern: Sync với localStorage

```javascript
const theme = ref(localStorage.getItem('theme') ?? 'light');

watchEffect(() => {
  localStorage.setItem('theme', theme.value);
});

// Mọi thay đổi theme → tự lưu localStorage
```

### 10. Pattern: Debounced watch (search)

```vue
<script setup>
import { ref, watch } from 'vue';

const search = ref('');
const results = ref([]);

let timer;
watch(search, (kw) => {
  clearTimeout(timer);
  timer = setTimeout(async () => {
    if (!kw) return;
    results.value = await fetchResults(kw);
  }, 300);
});
</script>

<template>
  <input v-model="search" placeholder="Search..." />
  <ul>
    <li v-for="r in results" :key="r.id">{{ r.title }}</li>
  </ul>
</template>
```

User gõ liên tục → chỉ fetch sau khi ngừng gõ 300ms.

### 11. Hủy watch

`watch` và `watchEffect` trả về **stop function**:

```javascript
const stop = watch(count, callback);

// Hủy thủ công
stop();
```

Trong `<script setup>`, watcher tự **hủy khi component unmount** — bạn ít khi cần tự hủy.

Hủy thủ công cần khi:
- Watch chỉ chạy đến khi đạt 1 điều kiện.
- Watch trong async setup (hiếm).

### 12. So sánh với .NET

| Vue | C# / WPF |
|---|---|
| `computed` | Computed property: `int Total => Items.Sum()` |
| Writable computed | `get`/`set` property với logic |
| `watch` | `PropertyChanged` event handler |
| `watchEffect` | Không có equivalent direct (auto-track) |

Vue computed cache là tự động. C# computed property chạy mỗi lần access — không cache trừ khi bạn lưu `_cachedValue`.

## Mô tả & Giải thích

### Quy tắc: Đừng mutate trong computed

```javascript
// ❌ Sai - computed phải PURE
const total = computed(() => {
  items.value.push('something');   // side effect
  return items.value.length;
});

// ❌ Sai - không trả về gì
const t = computed(() => {
  doSomething();
});

// ✅ Đúng - pure function trả về value
const total = computed(() => items.value.length);
```

Computed = **derived data**. Side effect đặt trong `watch`/method.

### Quy tắc: Watch không trigger được watcher khác (chain)

```javascript
const a = ref(0);
const b = ref(0);

watch(a, () => {
  b.value++;   // ✅ OK - trigger b's watcher
});

watch(b, () => {
  console.log('b changed');
});

a.value = 1;
// → 'b changed' (b tăng → watcher b chạy)
```

Nhưng tránh chain nhiều cấp — dễ rối, gây vòng lặp vô hạn.

### `flush: 'pre' | 'post' | 'sync'`

```javascript
// Mặc định 'pre' - chạy TRƯỚC khi DOM update
watch(count, callback);

// 'post' - chạy SAU khi DOM update (truy cập DOM mới được)
watch(count, callback, { flush: 'post' });

// 'sync' - chạy NGAY (synchronously) - không khuyến khích
watch(count, callback, { flush: 'sync' });
```

Dùng `'post'` khi callback cần truy cập DOM đã update.

### `watchPostEffect` và `watchSyncEffect`

Shortcut của `watchEffect` với `flush`:

```javascript
watchPostEffect(() => { ... });   // = watchEffect(..., { flush: 'post' })
watchSyncEffect(() => { ... });   // = watchEffect(..., { flush: 'sync' })
```

### Khi nào dùng computed, khi nào watch?

| Cần | Dùng |
|---|---|
| Tính 1 giá trị mới từ state | **computed** |
| Hiển thị trong template | **computed** |
| Trigger API call, console.log, localStorage | **watch** |
| Sync 2 state | **watch** với side effect |
| Trả về Promise | **watch** với async callback |
| Cache kết quả | **computed** |

Quy tắc đầu não:
- **Computed** = "tôi muốn 1 giá trị tính từ state khác".
- **Watch** = "tôi muốn làm gì đó (side effect) khi state đổi".

## Code mẫu

Tạo `src/components/ComputedWatchDemo.vue`:

```vue
<script setup>
import { ref, computed, watch, watchEffect } from 'vue';

// ===== 1. Basic computed =====
const firstName = ref('Nguyễn');
const lastName = ref('An');
const fullName = computed(() => `${firstName.value} ${lastName.value}`);

// ===== 2. Computed dùng cho stats =====
const items = ref([
  { name: 'Laptop', price: 25_000_000, qty: 1 },
  { name: 'Áo', price: 300_000, qty: 3 },
  { name: 'Sách', price: 150_000, qty: 5 },
]);

const totalItems = computed(() => items.value.reduce((s, i) => s + i.qty, 0));
const totalPrice = computed(() => items.value.reduce((s, i) => s + i.price * i.qty, 0));
const averagePrice = computed(() =>
  items.value.length > 0 ? totalPrice.value / totalItems.value : 0
);
const expensiveItems = computed(() => items.value.filter(i => i.price > 1_000_000));

// ===== 3. Writable computed =====
const tempC = ref(25);
const tempF = computed({
  get: () => tempC.value * 9 / 5 + 32,
  set: (f) => { tempC.value = (f - 32) * 5 / 9; },
});

// ===== 4. Basic watch =====
const count = ref(0);
const logs = ref([]);

watch(count, (newVal, oldVal) => {
  logs.value.unshift(`${new Date().toLocaleTimeString()}: ${oldVal} → ${newVal}`);
  if (logs.value.length > 5) logs.value.pop();
});

// ===== 5. Watch với immediate =====
const userId = ref(1);
const userInfo = ref('Loading...');

watch(userId, async (id) => {
  userInfo.value = 'Loading...';
  await new Promise(r => setTimeout(r, 500));
  userInfo.value = `User ${id} loaded`;
}, { immediate: true });

// ===== 6. Watch nhiều source =====
const a = ref(0);
const b = ref(0);

watch([a, b], ([newA, newB], [oldA, oldB]) => {
  console.log(`a: ${oldA}→${newA}, b: ${oldB}→${newB}`);
});

// ===== 7. Watch deep =====
const form = ref({
  name: '',
  address: { city: '', zip: '' },
});

const formChanges = ref(0);
watch(form, () => formChanges.value++, { deep: true });

// ===== 8. watchEffect =====
const x = ref(10);
const y = ref(20);
const effectRuns = ref(0);

watchEffect(() => {
  effectRuns.value++;
  console.log(`Sum: ${x.value + y.value}`);
});

// ===== 9. Debounce với watch =====
const search = ref('');
const results = ref([]);
let searchTimer;

watch(search, (kw) => {
  clearTimeout(searchTimer);
  searchTimer = setTimeout(() => {
    results.value = kw ? [`Result for "${kw}" 1`, `Result for "${kw}" 2`] : [];
  }, 500);
});

// ===== 10. Persistence với watchEffect =====
const theme = ref(localStorage.getItem('demo-theme') || 'light');
watchEffect(() => {
  localStorage.setItem('demo-theme', theme.value);
});
</script>

<template>
  <section>
    <h2>1. Computed - Full name</h2>
    <input v-model="firstName" placeholder="Họ" />
    <input v-model="lastName" placeholder="Tên" />
    <p>Full name: <strong>{{ fullName }}</strong></p>
    <p><small>fullName tự update khi firstName hoặc lastName đổi.</small></p>
  </section>

  <section>
    <h2>2. Computed - Stats từ array</h2>
    <ul>
      <li v-for="(item, i) in items" :key="i">
        {{ item.name }}: {{ item.price.toLocaleString() }}đ × {{ item.qty }}
      </li>
    </ul>
    <p>Total items: <strong>{{ totalItems }}</strong></p>
    <p>Total price: <strong>{{ totalPrice.toLocaleString() }}đ</strong></p>
    <p>Average per item: <strong>{{ Math.round(averagePrice).toLocaleString() }}đ</strong></p>
    <p>Expensive (&gt;1M): <strong>{{ expensiveItems.length }} items</strong></p>
    <button @click="items.push({ name: 'New', price: 500_000, qty: 1 })">+ Thêm item</button>
  </section>

  <section>
    <h2>3. Writable computed - Temp converter</h2>
    <label>°C: <input type="number" v-model.number="tempC" /></label>
    <label>°F: <input type="number" v-model.number="tempF" /></label>
    <p>{{ tempC }}°C = {{ tempF.toFixed(1) }}°F</p>
  </section>

  <section>
    <h2>4. Watch - Log changes</h2>
    <button @click="count++">Inc count ({{ count }})</button>
    <button @click="count = 0">Reset</button>
    <h3>Logs:</h3>
    <ul class="logs">
      <li v-for="(log, i) in logs" :key="i">{{ log }}</li>
    </ul>
  </section>

  <section>
    <h2>5. Watch với immediate (simulated API)</h2>
    <button v-for="id in [1, 2, 3]" :key="id" @click="userId = id">
      Load user {{ id }}
    </button>
    <p>{{ userInfo }}</p>
  </section>

  <section>
    <h2>6. Watch deep (object)</h2>
    <input v-model="form.name" placeholder="Tên" />
    <input v-model="form.address.city" placeholder="Thành phố" />
    <input v-model="form.address.zip" placeholder="Zip" />
    <p>Form changes detected: <strong>{{ formChanges }}</strong></p>
    <pre>{{ form }}</pre>
  </section>

  <section>
    <h2>7. watchEffect auto-track</h2>
    <button @click="x++">x++ ({{ x }})</button>
    <button @click="y++">y++ ({{ y }})</button>
    <p>x + y = {{ x + y }}</p>
    <p>Effect runs: {{ effectRuns }} (xem Console để thấy log)</p>
  </section>

  <section>
    <h2>8. Debounce search</h2>
    <input v-model="search" placeholder="Gõ tìm kiếm..." />
    <p>Search keyword: "{{ search }}"</p>
    <ul>
      <li v-for="r in results" :key="r">{{ r }}</li>
    </ul>
    <p><small>Search chỉ chạy sau 500ms ngừng gõ.</small></p>
  </section>

  <section>
    <h2>9. Theme persistence (localStorage)</h2>
    <select v-model="theme">
      <option>light</option>
      <option>dark</option>
      <option>sepia</option>
    </select>
    <p>Theme: <strong>{{ theme }}</strong> (auto save to localStorage)</p>
    <p><small>Reload page → theme giữ nguyên.</small></p>
  </section>
</template>

<style scoped>
section { background: #f9fafb; padding: 12px 16px; margin: 8px 0; border-radius: 8px; }
h2 { color: #2563eb; font-size: 1rem; margin: 0 0 12px; }
button, input, select { padding: 6px 10px; margin: 4px; border: 1px solid #ccc; border-radius: 4px; }
.logs { background: white; padding: 8px; border-radius: 4px; font-family: monospace; font-size: 12px; }
.logs li { padding: 2px 0; }
pre { background: white; padding: 8px; border-radius: 4px; font-size: 12px; }
</style>
```

## Thực hành

### Bài 1 — Warm-up (~10 phút)

Tạo `BMICalculator.vue`:

- Input cân nặng (kg) và chiều cao (cm).
- Computed: `bmi = weight / (height/100)²`.
- Computed: `category` dựa BMI:
  - < 18.5: "Underweight"
  - 18.5-25: "Normal"
  - 25-30: "Overweight"
  - ≥ 30: "Obese"
- Hiển thị BMI làm tròn 1 chữ số, category với màu khác nhau.

### Bài 2 — Bài chính: TaskManager với filter (~40 phút)

Tạo `TaskManager.vue`:

```vue
<script setup>
import { ref, computed, watch } from 'vue';

const tasks = ref(JSON.parse(localStorage.getItem('tasks') || '[]'));
const newTaskText = ref('');
const filter = ref('all'); // 'all' | 'pending' | 'done'
const searchQuery = ref('');
const sortBy = ref('newest'); // 'newest' | 'oldest' | 'name'

// TODO: Các computed
// const filteredTasks = computed(() => ...);
// const stats = computed(() => ({ total, done, pending, percent }));

// TODO: Các function
function addTask() { /* */ }
function toggleTask(id) { /* */ }
function deleteTask(id) { /* */ }
function clearCompleted() { /* */ }

// TODO: Watch tasks → save localStorage
</script>
```

**Yêu cầu**:

1. **State**:
   - `tasks`: array `{ id, text, done, createdAt }`. Load từ localStorage.
   - `newTaskText`, `filter`, `searchQuery`, `sortBy`.

2. **Computed `filteredTasks`**:
   - Filter theo `filter` (all / pending / done).
   - Search theo `searchQuery` (case insensitive).
   - Sort theo `sortBy`:
     - 'newest': mới nhất trên.
     - 'oldest': cũ nhất trên.
     - 'name': A-Z.

3. **Computed `stats`**:
   ```javascript
   {
     total: số task,
     done: số đã xong,
     pending: số chưa xong,
     percent: % đã xong (0-100, làm tròn)
   }
   ```

4. **Watch `tasks` → save localStorage** (deep watch):
   ```javascript
   watch(tasks, (val) => {
     localStorage.setItem('tasks', JSON.stringify(val));
   }, { deep: true });
   ```

5. **Template**:
   - Form add task (input + button + Enter).
   - Filter tabs: All / Pending / Done với count.
   - Search input.
   - Sort dropdown.
   - Progress bar: `style="width: ${stats.percent}%"`.
   - List filteredTasks: checkbox toggle, text, button delete.
   - Footer: "X tasks left · X done · Clear completed".

### Bài 3 — Thử thách: Form validation realtime (optional)

Tạo `SignupForm.vue` với validation:

```javascript
const email = ref('');
const password = ref('');
const confirmPassword = ref('');

const errors = computed(() => ({
  email: !email.value ? 'Required'
        : !/^.+@.+\..+$/.test(email.value) ? 'Invalid email' : '',
  password: !password.value ? 'Required'
           : password.value.length < 8 ? 'Min 8 chars' : '',
  confirm: password.value !== confirmPassword.value ? 'Not match' : '',
}));

const isValid = computed(() =>
  Object.values(errors.value).every(e => e === '')
);
```

Hiển thị error dưới mỗi field. Button submit disabled khi `!isValid`.

Watch `password` → reset `confirmPassword` errors khi password đổi.

## Tự kiểm tra

- [ ] Tôi dùng `computed` cho derived state (filter, sort, total...).
- [ ] Tôi biết computed có cache, method không.
- [ ] Tôi không mutate trong computed.
- [ ] Tôi viết writable computed cho v-model bridge.
- [ ] Tôi dùng `watch` cho side effect (API call, localStorage).
- [ ] Tôi dùng `watchEffect` khi muốn auto-track deps.
- [ ] Tôi biết `{ immediate: true }` cho watch run-on-mount.
- [ ] Tôi biết `{ deep: true }` cho watch nested object.

## Tham khảo

- Computed: <https://vuejs.org/guide/essentials/computed.html>
- Watchers: <https://vuejs.org/guide/essentials/watchers.html>
- watchEffect: <https://vuejs.org/api/reactivity-core.html#watcheffect>

---

⬅ [Bài 5: Reactivity](./05-reactivity-ref-va-reactive.md) &nbsp;|&nbsp; ➡ [Bài 7: Lifecycle hooks](./07-lifecycle-hooks.md)
