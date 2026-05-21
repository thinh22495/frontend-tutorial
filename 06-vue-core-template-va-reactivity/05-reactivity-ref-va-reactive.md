# Giai đoạn 6 - Bài 5: Reactivity — `ref` và `reactive`

## Mục tiêu

Đây là **bài quan trọng nhất GĐ6** — hiểu **trái tim của Vue**. Sau bài bạn sẽ:

- Hiểu **reactivity** trong Vue 3 hoạt động thế nào (Proxy-based).
- Sử dụng **`ref()`** cho mọi loại data — RECOMMENDED default.
- Sử dụng **`reactive()`** cho object lớn.
- Phân biệt `ref` và `reactive` — khi nào dùng cái nào.
- Hiểu các quirks: phải `.value` trong JS, tự unwrap trong template.
- Sử dụng `toRef`, `toRefs`, `unref`, `isRef`.
- Hiểu khái niệm **shallow reactivity**.
- Tránh các pitfall mất reactivity (destructure reactive sai cách).

## Lý thuyết

### 1. Reactivity là gì?

**Reactivity** = khi data đổi, mọi nơi phụ thuộc data đó **tự cập nhật**:

```vue
<script setup>
import { ref } from 'vue';
const count = ref(0);
</script>

<template>
  <p>Count: {{ count }}</p>
  <button @click="count++">+</button>
</template>
```

Khi click → `count.value++` → template **tự re-render** hiển thị giá trị mới.

Vue 3 dùng **JavaScript Proxy** để detect thay đổi. Proxy "bọc" object → mọi access/modify đều bị Vue trap.

Trước Vue 3 (Vue 2): dùng `Object.defineProperty` — không detect được thêm property mới, không xử lý được Map/Set. Vue 3 fix hết bằng Proxy.

> **Liên tưởng**: Reactivity = WPF `INotifyPropertyChanged` nhưng **tự động**, không cần code.

### 2. `ref()` — Reactive wrapper cho mọi giá trị

```javascript
import { ref } from 'vue';

const count = ref(0);
const name = ref('An');
const isActive = ref(true);
const items = ref([]);
const user = ref({ name: 'An', age: 25 });
```

**Đặc tính của ref**:

- Wrap giá trị vào object `{ value: ... }`.
- Trong **JS**: phải truy cập `.value`.
- Trong **template**: tự unwrap (không cần `.value`).

```javascript
const count = ref(0);

// Trong JS / <script setup>
console.log(count.value);   // 0
count.value++;
console.log(count.value);   // 1

// Trong template
// <p>{{ count }}</p>       ← không cần .value
// <button @click="count++">  ← không cần .value
```

**Vì sao thiết kế thế?**

Để JS Object có thể track. Primitive value (`number`, `string`) không thể track trực tiếp — phải bọc qua object có Proxy.

### 3. `reactive()` — Reactive cho object

```javascript
import { reactive } from 'vue';

const state = reactive({
  count: 0,
  user: { name: 'An', age: 25 },
});

state.count++;            // ✅ trực tiếp, không cần .value
state.user.name = 'B';    // ✅ nested cũng reactive
```

**Khác `ref`**:
- Không cần `.value`.
- Chỉ hoạt động với **object/array** (không primitive).
- Không thay thế được — `state = newObject` sẽ **mất reactivity** (chi tiết bên dưới).

### 4. `ref` vs `reactive` — Khi nào dùng cái nào?

| | `ref` | `reactive` |
|---|---|---|
| Wrap được primitive (number, string)? | ✅ | ❌ |
| Wrap object/array? | ✅ | ✅ |
| Cần `.value` trong JS? | ✅ | ❌ |
| Reassign được? | ✅ `count.value = newVal` | ❌ `state = ...` mất reactivity |
| Destructure giữ reactivity? | ✅ với `toRefs()` | ❌ trực tiếp mất |
| Truyền vào function khác? | ✅ giữ reactivity | ❌ thường mất |

#### **Quy tắc thực tế (Vue team RECOMMENDED)**:

> **Dùng `ref` mặc định**. Chỉ dùng `reactive` cho object lớn của 1 module local.

Lý do:
- `ref` linh hoạt hơn (wrap mọi loại).
- `ref` consistent — luôn `.value` trong JS.
- `ref` an toàn khi destructure / truyền function.

Khóa này dùng `ref` 99% thời gian.

### 5. Vì sao `reactive` dễ mất reactivity?

#### Pitfall 1: Reassign

```javascript
let state = reactive({ count: 0 });
state.count++;            // ✅ track được

state = { count: 99 };    // ❌ mất reactivity - thay biến mới
```

`reactive()` chỉ track mutation **trên proxy đó**. Khi reassign biến, mất proxy.

#### Pitfall 2: Destructure

```javascript
const state = reactive({ count: 0, name: 'A' });

// ❌ Mất reactivity
const { count, name } = state;
console.log(count);  // 0 (giá trị tại thời điểm destructure)
state.count = 99;    // count vẫn = 0!

// ✅ Dùng toRefs
import { toRefs } from 'vue';
const { count, name } = toRefs(state);
console.log(count.value);  // 0
state.count = 99;
console.log(count.value);  // 99 ✅
```

#### Pitfall 3: Truyền vào function

```javascript
function logCount(c) {
  console.log(c);   // số thường, không phải ref
}

const state = reactive({ count: 0 });
logCount(state.count);   // ❌ chỉ là number, không reactive
```

Với ref:

```javascript
function logCount(countRef) {
  console.log(countRef.value);
}

const count = ref(0);
logCount(count);   // ✅ giữ reactivity
```

→ Vì các lý do trên, **`ref` an toàn hơn**.

### 6. Khi nào dùng `reactive`?

Hoàn toàn không phải cấm. Cách dùng OK:

```javascript
// State module local, không destructure, không truyền ra ngoài
const form = reactive({
  name: '',
  email: '',
  age: 0,
});

// Trong template:
// <input v-model="form.name" />
// <input v-model="form.email" />
```

Đây là pattern hợp lý — form data dạng object phẳng, tất cả dùng qua `form.xxx`.

Nhưng `ref({ ... })` cũng làm được:

```javascript
const form = ref({
  name: '',
  email: '',
  age: 0,
});

// Template: <input v-model="form.name" />  ← cùng cú pháp (tự unwrap)
```

→ Quy ước thực tế: **chọn 1 style, dùng nhất quán**. Khóa này dùng `ref` cho mọi thứ.

### 7. `ref` với object — Vẫn reactive sâu

```javascript
const user = ref({
  name: 'An',
  profile: { city: 'HN' },
});

user.value.name = 'B';              // ✅ reactive
user.value.profile.city = 'HCM';    // ✅ reactive (nested)
user.value = { name: 'C' };          // ✅ reassign cũng OK
```

Internally, `ref(obj)` gọi `reactive(obj)` rồi wrap thêm `.value`. Nên reactive sâu giống nhau.

### 8. Template tự unwrap — chỉ ở "top level"

```vue
<script setup>
const count = ref(0);
const user = ref({ name: 'An' });
const items = ref([1, 2, 3]);
</script>

<template>
  <p>{{ count }}</p>          <!-- ✅ unwrap -->
  <p>{{ user.name }}</p>      <!-- ✅ unwrap rồi access .name -->
  <p>{{ items[0] }}</p>       <!-- ✅ -->

  <!-- ❌ Trong expression phức tạp - đôi khi cần .value -->
  <p>{{ items.value }}</p>    <!-- KHÔNG cần .value -->

  <!-- Edge case: ref trong object literal -->
  <p>{{ { val: count }.val }}</p>   <!-- ❌ không unwrap - hiện { value: 0 } -->
</template>
```

Quy tắc: Vue chỉ unwrap **trực tiếp**. Khi ref nằm bên trong expression phức tạp (object literal, etc.) → không unwrap → giá trị là `{ value, _isRef, ... }`.

→ Trong template, hầu hết case không cần `.value`. Cá biệt phức tạp thì thêm.

### 9. Helper functions

#### `toRef` — Convert property của reactive object → ref

```javascript
const state = reactive({ count: 0 });
const countRef = toRef(state, 'count');

// countRef.value === state.count
// Update countRef.value → state.count cũng đổi
```

#### `toRefs` — Convert tất cả properties

```javascript
const state = reactive({ count: 0, name: 'A' });
const { count, name } = toRefs(state);  // mỗi cái là ref riêng

count.value === state.count;   // true
state.count = 99;
count.value;   // 99 ✅
```

Dùng khi cần destructure `reactive` mà vẫn giữ reactivity.

#### `unref` — Trả về value (unwrap ref nếu có)

```javascript
unref(0);          // 0
unref(ref(0));     // 0
unref(undefined);  // undefined
```

Tiện trong function generic xử lý cả ref và value thường.

#### `isRef` — Check có phải ref không

```javascript
isRef(0);          // false
isRef(ref(0));     // true
```

### 10. Shallow Reactivity

#### `shallowRef` — Chỉ track `.value` thay đổi, không track nested

```javascript
const data = shallowRef({ count: 0 });

data.value.count++;   // ❌ KHÔNG trigger update
data.value = { count: 99 };   // ✅ trigger
```

Performance optimization cho data lớn không cần deep reactivity.

#### `shallowReactive`

```javascript
const state = shallowReactive({
  count: 0,
  nested: { value: 0 },
});

state.count++;          // ✅ trigger
state.nested.value++;   // ❌ KHÔNG trigger (nested không reactive)
```

Hiếm dùng. Chỉ khi performance là critical.

#### `readonly` — Tạo proxy chỉ đọc

```javascript
const original = reactive({ count: 0 });
const copy = readonly(original);

copy.count++;   // ❌ Warning: cannot mutate readonly
```

Dùng cho data export ra ngoài mà không cho consumer sửa.

### 11. So sánh với React `useState`

```jsx
// React
const [count, setCount] = useState(0);
setCount(count + 1);
```

```javascript
// Vue
const count = ref(0);
count.value++;
```

Khác biệt:
- React: 2 thứ trả về (value + setter), value **immutable**, setter trigger re-render.
- Vue: 1 ref object, mutate `.value` trực tiếp, Vue tự detect.

Vue đơn giản hơn về API. React giữ pattern "explicit state update" — debatable cái nào tốt hơn.

## Mô tả & Giải thích

### Mental model: ref là "box"

Imagine `ref` như 1 cái hộp:

```
ref(0)  →  ┌──────────┐
           │ .value=0 │
           └──────────┘

count.value      ← mở hộp
count.value = 5  ← thay đổi cái bên trong
count = ref(7)   ← thay hẳn cái hộp mới (mất hộp cũ)
```

Khi nói "reactive", Vue track việc **mở hộp** (truy cập `.value`) và **thay đổi bên trong**.

### Khi nào dùng nhiều ref, khi nào 1 reactive?

```javascript
// Nhiều ref - tốt khi state độc lập
const name = ref('');
const age = ref(0);
const email = ref('');

// 1 reactive - tốt khi state là 1 nhóm liên quan
const form = reactive({
  name: '',
  age: 0,
  email: '',
});

// Tương đương với ref + object
const form = ref({ name: '', age: 0, email: '' });
```

Lựa chọn theo "domain":
- **Nhiều ref** khi các state không liên quan (`isLoading`, `selectedTab`, `errorMessage`).
- **1 object** khi state là 1 entity (form data, user profile).

### Sai lầm thường gặp — Quên `.value`

```javascript
const count = ref(0);
count++;                  // ❌ count là object → NaN
count.value++;            // ✅

if (count > 5) {}         // ❌ comparing object > 5
if (count.value > 5) {}   // ✅

console.log(count);       // {value: 0, ...}, không phải 0
console.log(count.value); // 0
```

Cảnh giác. ESLint Vue rule sẽ bắt được hầu hết case.

### Sai lầm thường gặp — Mất reactivity

```javascript
// ❌ Truyền nested value ra component khác
const state = reactive({ count: 0 });

defineProps({ count: state.count });   // mất reactivity!

// ✅ Truyền cả state
defineProps({ state });

// ✅ Hoặc dùng ref
const count = ref(0);
defineProps({ count });
```

## Code mẫu

Tạo `src/components/ReactivityDemo.vue`:

```vue
<script setup>
import { ref, reactive, toRefs, isRef, computed, shallowRef } from 'vue';

// 1. Ref với primitive
const count = ref(0);
const name = ref('An');
const isActive = ref(true);

// 2. Ref với object/array
const user = ref({ name: 'An', age: 25 });
const items = ref(['apple', 'banana']);

// 3. Reactive object
const form = reactive({
  email: '',
  password: '',
  remember: false,
});

// 4. toRefs demo
const state = reactive({ a: 1, b: 2 });
const { a, b } = toRefs(state);

// 5. shallowRef demo
const heavyData = shallowRef({ count: 0, list: [] });

function incCount() {
  count.value++;
}

function updateNested() {
  user.value.age++;
}

function reassignUser() {
  user.value = { name: 'B', age: 100 };
}

function badDestructure() {
  // ❌ Mất reactivity
  const { name } = user.value;
  console.log('destructured name:', name);
  // name là string thường, không reactive
}

function tryShallowMutate() {
  heavyData.value.count++;   // KHÔNG trigger update
}

function shallowReplace() {
  heavyData.value = { ...heavyData.value, count: heavyData.value.count + 1 };
  // ✅ trigger update
}
</script>

<template>
  <section>
    <h2>1. Ref với primitive</h2>
    <p>Count: {{ count }}</p>
    <button @click="incCount">Inc (qua method)</button>
    <button @click="count++">Inc (trực tiếp template)</button>

    <p>Name: {{ name }}</p>
    <input v-model="name" />

    <p>Active: {{ isActive }}</p>
    <input type="checkbox" v-model="isActive" />
  </section>

  <section>
    <h2>2. Ref với object</h2>
    <p>{{ user.name }}, {{ user.age }} tuổi</p>
    <button @click="updateNested">Tăng tuổi (nested)</button>
    <button @click="reassignUser">Thay user mới</button>
    <p><small>Cả 2 đều reactive vì user là ref.</small></p>
  </section>

  <section>
    <h2>3. Reactive object (form)</h2>
    <form>
      <input v-model="form.email" placeholder="Email" />
      <input v-model="form.password" type="password" placeholder="Password" />
      <label>
        <input type="checkbox" v-model="form.remember" /> Remember me
      </label>
    </form>
    <pre>{{ form }}</pre>
  </section>

  <section>
    <h2>4. toRefs - destructure giữ reactivity</h2>
    <p>a = {{ a }}, b = {{ b }}</p>
    <p>state.a = {{ state.a }}, state.b = {{ state.b }}</p>
    <button @click="state.a++">Inc state.a</button>
    <button @click="a++">Inc a (qua toRef)</button>
    <p><small>Cả 2 cách đều update đồng bộ.</small></p>
  </section>

  <section>
    <h2>5. shallowRef - performance</h2>
    <p>Count: {{ heavyData.count }}</p>
    <button @click="tryShallowMutate">
      Mutate trực tiếp (KHÔNG trigger update)
    </button>
    <button @click="shallowReplace">
      Replace object (trigger update)
    </button>
  </section>

  <section>
    <h2>6. Debug helpers</h2>
    <p>isRef(count): {{ isRef(count) }}</p>
    <p>isRef(form): {{ isRef(form) }}</p>
    <p>isRef(0): {{ isRef(0) }}</p>
  </section>
</template>

<style scoped>
section { background: #f9fafb; padding: 12px 16px; margin: 8px 0; border-radius: 8px; }
h2 { color: #2563eb; font-size: 1rem; margin: 0 0 12px; }
button { padding: 6px 12px; margin: 4px; }
input { padding: 6px; border: 1px solid #ccc; border-radius: 4px; margin: 4px; }
pre { background: white; padding: 8px; border-radius: 4px; font-size: 13px; }
</style>
```

Test trong project. Mở DevTools Vue tab → xem state thay đổi real-time.

## Thực hành

### Bài 1 — Warm-up: Test ref vs reactive (~10 phút)

Trong project hoặc Playground:

```javascript
const refCount = ref(0);
const reactiveState = reactive({ count: 0 });

console.log(typeof refCount);          // ?
console.log(typeof refCount.value);    // ?
console.log(typeof reactiveState);     // ?
console.log(typeof reactiveState.count); // ?

console.log(isRef(refCount));          // ?
console.log(isRef(reactiveState));     // ?
console.log(isRef(reactiveState.count));// ?

// Mutate test
refCount.value++;
reactiveState.count++;

console.log(refCount.value);    // 1
console.log(reactiveState.count); // 1

// Lost reactivity test
const { count } = reactiveState;
console.log(count);    // 1
reactiveState.count = 99;
console.log(count);    // still 1 ← LOST
console.log(reactiveState.count);  // 99
```

Đoán kết quả trước, chạy verify. Hiểu rõ "tại sao".

### Bài 2 — Bài chính: Live Editor cho User Profile (~30 phút)

Tạo `UserProfileEditor.vue`:

```vue
<script setup>
import { ref } from 'vue';

// State
const profile = ref({
  name: 'Nguyễn An',
  email: 'an@vhec.vn',
  age: 25,
  bio: 'Backend dev đang học Vue',
  skills: ['C#', '.NET'],
  avatar: 'https://i.pravatar.cc/150?img=12',
  theme: {
    primary: '#2563eb',
    fontSize: 16,
  },
});

const newSkill = ref('');
const savedProfile = ref(null);

function addSkill() {
  if (newSkill.value.trim()) {
    profile.value.skills.push(newSkill.value.trim());
    newSkill.value = '';
  }
}

function removeSkill(index) {
  profile.value.skills.splice(index, 1);
}

function save() {
  // Deep clone để snapshot
  savedProfile.value = structuredClone(profile.value);
  alert('Đã lưu!');
}

function reset() {
  if (savedProfile.value) {
    profile.value = structuredClone(savedProfile.value);
  }
}
</script>

<template>
  <div class="editor">
    <!-- Edit form -->
    <section class="form">
      <h2>📝 Edit Profile</h2>

      <label>Avatar URL:</label>
      <input v-model="profile.avatar" />

      <label>Tên:</label>
      <input v-model="profile.name" />

      <label>Email:</label>
      <input v-model="profile.email" type="email" />

      <label>Tuổi:</label>
      <input v-model.number="profile.age" type="number" />

      <label>Bio:</label>
      <textarea v-model="profile.bio" rows="3"></textarea>

      <h3>Skills</h3>
      <ul>
        <li v-for="(skill, i) in profile.skills" :key="i">
          {{ skill }}
          <button @click="removeSkill(i)">×</button>
        </li>
      </ul>
      <input v-model="newSkill" @keyup.enter="addSkill" placeholder="Skill mới..." />
      <button @click="addSkill">+ Add</button>

      <h3>Theme</h3>
      <label>Primary color:</label>
      <input type="color" v-model="profile.theme.primary" />

      <label>Font size:</label>
      <input type="range" min="12" max="24" v-model.number="profile.theme.fontSize" />
      <span>{{ profile.theme.fontSize }}px</span>

      <div class="actions">
        <button @click="save" class="primary">💾 Lưu</button>
        <button @click="reset">↩ Restore</button>
      </div>
    </section>

    <!-- Live preview -->
    <section
      class="preview"
      :style="{
        '--primary': profile.theme.primary,
        '--font-size': profile.theme.fontSize + 'px',
      }"
    >
      <h2>👀 Live Preview</h2>
      <article class="card">
        <img :src="profile.avatar" alt="Avatar" class="avatar" />
        <h3>{{ profile.name }}</h3>
        <p class="email">{{ profile.email }}</p>
        <p class="age">Tuổi: {{ profile.age }}</p>
        <p class="bio">{{ profile.bio }}</p>
        <div class="skills">
          <span v-for="s in profile.skills" :key="s" class="tag">{{ s }}</span>
        </div>
      </article>
    </section>
  </div>
</template>

<style scoped>
.editor { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
section { background: #f9fafb; padding: 16px; border-radius: 8px; }
.form label { display: block; margin: 8px 0 4px; font-weight: 500; }
.form input, .form textarea { width: 100%; padding: 6px; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
.form ul { list-style: none; padding: 0; }
.form li { display: inline-flex; gap: 4px; align-items: center; background: #e0e7ff; padding: 4px 8px; border-radius: 4px; margin: 2px; }
.form li button { background: none; border: none; cursor: pointer; }
.actions { margin-top: 16px; display: flex; gap: 8px; }
.actions button.primary { background: #2563eb; color: white; border: none; padding: 8px 16px; border-radius: 4px; }

.preview .card {
  background: white; padding: 24px; border-radius: 8px;
  font-size: var(--font-size);
  border: 2px solid var(--primary);
}
.avatar { width: 100px; height: 100px; border-radius: 50%; }
.card h3 { color: var(--primary); }
.tag { background: var(--primary); color: white; padding: 2px 8px; border-radius: 12px; margin: 2px; display: inline-block; font-size: 0.875em; }
</style>
```

Quan sát: sửa bất kỳ field → preview cập nhật **ngay tức thì**. Đây là sức mạnh reactivity.

### Bài 3 — Thử thách: Build a small Pinia-like store (optional)

Trước khi học Pinia (GĐ9), tự build store dùng ref + reactive:

```javascript
// src/composables/useUserStore.js
import { ref, computed } from 'vue';

const user = ref(null);
const isLoading = ref(false);
const error = ref(null);

const isLoggedIn = computed(() => !!user.value);

async function login(credentials) {
  isLoading.value = true;
  error.value = null;
  try {
    // simulate API
    await new Promise(r => setTimeout(r, 1000));
    user.value = { name: 'An', email: credentials.email };
  } catch (e) {
    error.value = e.message;
  } finally {
    isLoading.value = false;
  }
}

function logout() {
  user.value = null;
}

export function useUserStore() {
  return { user, isLoggedIn, isLoading, error, login, logout };
}
```

Sử dụng trong nhiều component:

```vue
<script setup>
import { useUserStore } from '@/composables/useUserStore';
const { user, isLoggedIn, login, logout } = useUserStore();
</script>
```

Mọi component dùng `useUserStore()` đều **share cùng state** (vì ref ở module level). Đây là pattern composable cơ bản.

## Tự kiểm tra

- [ ] Tôi nhớ `count.value` trong JS, `{{ count }}` trong template.
- [ ] Tôi dùng `ref` cho 99% trường hợp.
- [ ] Tôi biết `reactive` chỉ cho object, không cho primitive.
- [ ] Tôi không destructure `reactive` trực tiếp (mất reactivity).
- [ ] Tôi biết `toRefs` khi cần destructure `reactive`.
- [ ] Tôi hiểu vì sao truyền `ref` an toàn hơn truyền `reactive.value`.
- [ ] Tôi biết `shallowRef` cho optimization.

## Tham khảo

- Reactivity API: <https://vuejs.org/api/reactivity-core.html>
- Reactivity Fundamentals: <https://vuejs.org/guide/essentials/reactivity-fundamentals.html>
- Reactivity in Depth: <https://vuejs.org/guide/extras/reactivity-in-depth.html>
- ref vs reactive: <https://vuejs.org/guide/extras/composition-api-faq.html#why-ref>

---

⬅ [Bài 4: v-for](./04-list-rendering-v-for.md) &nbsp;|&nbsp; ➡ [Bài 6: computed & watch](./06-computed-va-watch.md)
