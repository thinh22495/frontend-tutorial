# Giai đoạn 9 - Bài 1: Vì sao cần Pinia và cài đặt

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu vấn đề **state global** trong app vừa và lớn.
- Biết các lựa chọn: prop drilling, provide/inject, **Pinia**, Vuex.
- Cài đặt **Pinia 2** vào project Vue.
- Tạo store đầu tiên với **Setup Stores** syntax (RECOMMENDED).
- Sử dụng store trong component qua `useXxxStore()`.
- Hiểu Pinia DevTools — debug state thay đổi real-time.
- So sánh Pinia với **Singleton Service** trong .NET DI.

## Lý thuyết

### 1. Vấn đề state khi app lớn dần

#### Trường hợp 1: State cần chia sẻ giữa các trang

Ví dụ user đăng nhập:

```
LoginView (set user)
   ↓
HomeView (cần hiển thị "Hi, User")
   ↓
ProfileView (cần lấy user.id)
   ↓
SettingsView (cần sửa user)
```

3 view không phải parent-child → **không truyền props được**. Cần state global.

#### Trường hợp 2: Cart (giỏ hàng) trên nhiều trang

```
ProductsView → click "Add to cart" → cart++
CartView → hiển thị items
CheckoutView → đọc total để tính tiền
HeaderBadge (mọi page) → hiển thị số items
```

Mỗi page sửa/đọc cart từ nhiều nơi.

#### Trường hợp 3: Cache data từ API

User load danh sách users → vào profile user → quay lại list → **không muốn fetch lại**.

→ Cần **layer state shared** giữa các component.

### 2. Các lựa chọn

| Cách | Phạm vi | Phù hợp khi |
|---|---|---|
| **Props** | Parent-child | Component liên quan trực tiếp |
| **Emit** | Child → parent | Event đơn giản |
| **Provide/Inject** | Subtree (cha + cháu) | Context cục bộ (theme, form) |
| **Composable với module-level state** | Toàn app | State đơn giản, ít store |
| **Pinia** | Toàn app | App vừa + lớn, nhiều store |
| **Vuex** (deprecated cho Vue 3) | Toàn app | App Vue 2 cũ |

Vue 3 → **Pinia chính thức**. Vuex không còn maintain.

### 3. Pinia là gì?

**Pinia** = thư viện state management chính thức của Vue 3:

- API gần Vue Composition API → tự nhiên với dev Vue.
- TypeScript-friendly out-of-box.
- **Modular** — chia nhiều store thay vì 1 store khổng lồ.
- **DevTools** support cực tốt (time-travel, state inspect).
- Plugin system (persist, undo, logger…).
- Lightweight (~1KB).

Tên: tiếng Tây Ban Nha "Piña" (dứa) + "Vue" → Pinia. Tác giả: Eduardo San Martin Morote (Vue Router maintainer).

### 4. So sánh Pinia vs Composable thuần

#### Composable shared (đã học GĐ7)

```javascript
// composables/useCartStore.js
import { ref } from 'vue';

const items = ref([]);   // module-level → shared

export function useCartStore() {
  function addItem(p) { items.value.push(p); }
  return { items, addItem };
}
```

Đơn giản, hoạt động. Hạn chế:
- Không có DevTools UI.
- Không có plugin system.
- HMR mất state (reload page).
- Khó test (state global).

#### Pinia

```javascript
// stores/cart.js
import { defineStore } from 'pinia';
import { ref } from 'vue';

export const useCartStore = defineStore('cart', () => {
  const items = ref([]);
  function addItem(p) { items.value.push(p); }
  return { items, addItem };
});
```

API gần như identical. Lợi ích:
- ✅ DevTools tab "Pinia" — xem state, mutate trực tiếp.
- ✅ Plugin: `pinia-plugin-persistedstate` cho localStorage.
- ✅ HMR giữ state.
- ✅ Server-Side Rendering ready.

→ Recommend **Pinia** cho app vừa + lớn. Composable thuần OK cho prototype.

### 5. Cài đặt

```powershell
cd vue-tutorial
npm install pinia
```

Đăng ký vào `main.js`:

```javascript
import { createApp } from 'vue';
import { createPinia } from 'pinia';
import App from './App.vue';
import router from './router';

const app = createApp(App);

app.use(createPinia());     // ← thêm dòng này
app.use(router);

app.mount('#app');
```

### 6. Tạo store đầu tiên

Tạo file `src/stores/counter.js`:

```javascript
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';

export const useCounterStore = defineStore('counter', () => {
  // STATE = ref
  const count = ref(0);

  // GETTER = computed
  const doubled = computed(() => count.value * 2);

  // ACTION = function
  function increment() {
    count.value++;
  }

  function reset() {
    count.value = 0;
  }

  return { count, doubled, increment, reset };
});
```

**Quy ước**:

- Tên file: `xxx.js` (kebab) hoặc `xxx.store.js`.
- Tên function: `useXxxStore` (camelCase, `use` prefix, `Store` suffix).
- Tham số 1 của `defineStore` = **id duy nhất** (sẽ hiện trong DevTools).

### 7. Sử dụng store trong component

```vue
<script setup>
import { useCounterStore } from '@/stores/counter';

const counter = useCounterStore();
</script>

<template>
  <p>Count: {{ counter.count }}</p>
  <p>Doubled: {{ counter.doubled }}</p>
  <button @click="counter.increment()">+</button>
  <button @click="counter.reset()">Reset</button>
</template>
```

Mọi component dùng `useCounterStore()` đều **share cùng state**. Click button → mọi nơi update.

### 8. Destructuring store — CẨN THẬN

```vue
<script setup>
import { useCounterStore } from '@/stores/counter';

const counter = useCounterStore();

// ❌ Mất reactivity (giống reactive object)
const { count, doubled } = counter;
console.log(count);   // số thường, không reactive

// ✅ Dùng storeToRefs cho state/getter
import { storeToRefs } from 'pinia';
const { count, doubled } = storeToRefs(counter);
console.log(count.value);   // ref - giữ reactivity

// ✅ Actions destructure được trực tiếp (function không cần reactivity)
const { increment, reset } = counter;
</script>
```

`storeToRefs` chỉ apply cho **state + getter**. Action vẫn destructure thường.

### 9. Setup Store vs Options Store

#### Setup Store (RECOMMENDED — bài này dùng)

```javascript
export const useCounterStore = defineStore('counter', () => {
  const count = ref(0);
  const doubled = computed(() => count.value * 2);
  function increment() { count.value++; }
  return { count, doubled, increment };
});
```

Giống `<script setup>` của component. Code tự nhiên.

#### Options Store (cú pháp cũ, vẫn support)

```javascript
export const useCounterStore = defineStore('counter', {
  state: () => ({
    count: 0,
  }),
  getters: {
    doubled: (state) => state.count * 2,
  },
  actions: {
    increment() {
      this.count++;   // this = store
    },
  },
});
```

Giống Options API. Vẫn dùng được nhưng Setup Store là hiện đại.

**Khóa này dùng Setup Store**.

### 10. Pinia DevTools

Sau khi cài Pinia + Vue DevTools extension:

1. Mở browser DevTools (F12).
2. Sang tab **Vue**.
3. Click icon Pinia (cây hệ thống).
4. Xem:
   - Tất cả stores.
   - State của từng store.
   - Sửa state trực tiếp.
   - **Time travel**: undo/redo state changes.

Đây là một trong những lý do **nên dùng Pinia thay vì composable thuần** — debug DX vượt trội.

### 11. So sánh với .NET / Blazor

| Vue + Pinia | .NET / Blazor |
|---|---|
| Pinia Store | Singleton Service trong DI |
| `useUserStore()` | `[Inject] IUserService` |
| `store.user` (state) | `service.User` |
| `store.login(creds)` (action) | `service.LoginAsync(creds)` |
| `storeToRefs` | Reactive binding qua property |
| Plugin (persist) | Custom service decorator |

Pinia store ≈ Singleton service trong DI container, nhưng có thêm reactivity và DevTools.

#### Ví dụ tương đương

```csharp
// .NET: UserService.cs
public class UserService
{
    public User? CurrentUser { get; private set; }

    public async Task LoginAsync(string email, string password)
    {
        CurrentUser = await api.LoginAsync(email, password);
    }
}

// Program.cs
builder.Services.AddSingleton<UserService>();

// Component.razor
@inject UserService UserService

@if (UserService.CurrentUser != null) {
    <p>Hi, @UserService.CurrentUser.Name</p>
}
```

```javascript
// Vue: stores/user.js
export const useUserStore = defineStore('user', () => {
  const user = ref(null);

  async function login(email, password) {
    user.value = await api.login(email, password);
  }

  return { user, login };
});
```

```vue
<!-- Component.vue -->
<script setup>
import { useUserStore } from '@/stores/user';
const userStore = useUserStore();
</script>

<template>
  <p v-if="userStore.user">Hi, {{ userStore.user.name }}</p>
</template>
```

Cùng tư duy. Vue auto reactive nên không cần `INotifyPropertyChanged`.

## Mô tả & Giải thích

### Khi nào dùng Pinia, khi nào không?

| | Pinia |
|---|---|
| App có ≤ 5 component, state đơn giản | ❌ overkill, dùng ref + props |
| State global (user, theme, cart) | ✅ |
| Cache data từ API | ✅ |
| Cross-component communication | ✅ |
| Theme cho 1 page riêng | ❌ dùng provide/inject |
| Form state đơn lẻ | ❌ dùng `useForm` composable |

Quy tắc: dùng Pinia khi state thật sự "global" và được nhiều component không liên quan đụng tới.

### Quy ước tổ chức stores

```
src/stores/
├── auth.js         # current user, login, logout
├── cart.js          # shopping cart
├── products.js      # cache products list/detail
├── notifications.js # toast/alert queue
└── settings.js      # theme, language
```

Mỗi store **1 trách nhiệm** (Single Responsibility). Không tạo 1 megastore.

### "Source of truth" — Đặt state ở đâu?

Quy tắc:

```
Local state (ref ở component) → state riêng component
   ↓
Provide/inject → state cho subtree
   ↓
Pinia store → state global, share toàn app
```

Đừng nhồi mọi thứ vào Pinia. Ví dụ:

- Tab active của 1 widget → ref local (không global).
- Form đang nhập → ref local (chưa submit thì chưa có ý nghĩa global).
- User đã login → Pinia (mọi nơi cần).

### Pitfall: Mutate state ngoài store

```vue
<script setup>
const userStore = useUserStore();

// ❌ Mutate trực tiếp từ component
userStore.user.name = 'New name';

// ✅ Gọi action
userStore.updateName('New name');
</script>
```

Pinia cho phép cả 2. Nhưng quy ước **mutate qua action** để:
- Logic tập trung trong store.
- DevTools track được action (rõ nguyên nhân).
- Easier test.

## Code mẫu

### `src/stores/counter.js`

```javascript
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';

export const useCounterStore = defineStore('counter', () => {
  // ===== State =====
  const count = ref(0);
  const history = ref([]);   // log mỗi action

  // ===== Getters =====
  const doubled = computed(() => count.value * 2);
  const isPositive = computed(() => count.value > 0);
  const lastAction = computed(() => history.value.at(-1) ?? 'N/A');

  // ===== Actions =====
  function increment(by = 1) {
    count.value += by;
    history.value.push(`+${by} → ${count.value}`);
  }

  function decrement(by = 1) {
    count.value -= by;
    history.value.push(`-${by} → ${count.value}`);
  }

  function reset() {
    count.value = 0;
    history.value = [];
  }

  // Async action
  async function loadInitial() {
    await new Promise(r => setTimeout(r, 500));
    count.value = Math.floor(Math.random() * 100);
    history.value.push(`Load → ${count.value}`);
  }

  return {
    count,
    history,
    doubled,
    isPositive,
    lastAction,
    increment,
    decrement,
    reset,
    loadInitial,
  };
});
```

### `src/main.js`

```javascript
import { createApp } from 'vue';
import { createPinia } from 'pinia';
import App from './App.vue';
import router from './router';

const app = createApp(App);

app.use(createPinia());
app.use(router);

app.mount('#app');
```

### `src/views/CounterDemoView.vue`

```vue
<script setup>
import { storeToRefs } from 'pinia';
import { useCounterStore } from '@/stores/counter';

const counter = useCounterStore();

// State + getter cần storeToRefs để giữ reactivity
const { count, doubled, isPositive, history, lastAction } = storeToRefs(counter);

// Actions có thể destructure trực tiếp
const { increment, decrement, reset, loadInitial } = counter;
</script>

<template>
  <main>
    <h1>Counter Store Demo</h1>

    <section class="display">
      <h2>{{ count }}</h2>
      <p>Doubled: {{ doubled }}</p>
      <p :class="{ positive: isPositive }">
        Status: {{ isPositive ? 'Positive ✅' : 'Zero/Negative' }}
      </p>
    </section>

    <section class="controls">
      <button @click="decrement()">-1</button>
      <button @click="decrement(5)">-5</button>
      <button @click="reset()">Reset</button>
      <button @click="increment(5)">+5</button>
      <button @click="increment()">+1</button>
    </section>

    <section>
      <button @click="loadInitial()" class="load-btn">
        🌐 Load random từ "API"
      </button>
    </section>

    <section class="history">
      <h3>History (last: {{ lastAction }})</h3>
      <ul>
        <li v-for="(h, i) in history.slice(-10).reverse()" :key="i">
          {{ h }}
        </li>
      </ul>
    </section>

    <p class="tip">
      💡 Mở DevTools → tab Vue → Pinia để xem state real-time.
    </p>
  </main>
</template>

<style scoped>
main { max-width: 600px; margin: 0 auto; padding: 24px; font-family: system-ui, sans-serif; }
.display { text-align: center; padding: 24px; background: #f9fafb; border-radius: 8px; }
.display h2 { font-size: 4rem; margin: 0; color: #2563eb; }
.controls { display: flex; justify-content: center; gap: 8px; margin: 16px 0; }
.controls button { padding: 10px 16px; font-size: 1rem; cursor: pointer; }
.load-btn { padding: 10px 20px; background: #16a34a; color: white; border: none; border-radius: 4px; cursor: pointer; }
.history { margin-top: 24px; padding: 16px; background: #f3f4f6; border-radius: 8px; }
.history ul { list-style: none; padding: 0; font-family: monospace; font-size: 14px; }
.history li { padding: 2px 0; }
.positive { color: #16a34a; font-weight: bold; }
.tip { margin-top: 24px; padding: 12px; background: #fef3c7; border-radius: 4px; font-size: 14px; }
</style>
```

### Component thứ 2 — Đọc cùng store

```vue
<!-- src/components/CounterBadge.vue -->
<script setup>
import { storeToRefs } from 'pinia';
import { useCounterStore } from '@/stores/counter';

const { count } = storeToRefs(useCounterStore());
</script>

<template>
  <span class="badge">Count: {{ count }}</span>
</template>

<style scoped>
.badge {
  display: inline-block; padding: 4px 12px;
  background: #2563eb; color: white; border-radius: 999px;
  font-weight: bold;
}
</style>
```

Đặt `CounterBadge` ở header. Click `+` ở CounterDemoView → badge ở header tự update. **Đó là state global qua Pinia.**

## Thực hành

### Bài 1 — Warm-up: Cài Pinia + counter store (~15 phút)

1. Cài: `npm install pinia`.
2. Đăng ký vào `main.js`.
3. Tạo `src/stores/counter.js` như mẫu.
4. Tạo `CounterDemoView.vue` + `CounterBadge.vue`.
5. Đặt `<CounterBadge />` ở header `App.vue`.
6. Test: click button ở demo view → badge ở header update.
7. Mở DevTools → tab Vue → Pinia → xem state.

### Bài 2 — Bài chính: Auth Store (~40 phút)

Tách `useAuth` composable (từ GĐ8) thành **Pinia store**.

#### `src/stores/auth.js`

```javascript
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';

export const useAuthStore = defineStore('auth', () => {
  // ===== State =====
  const user = ref(null);
  const token = ref(null);
  const loading = ref(false);
  const error = ref(null);

  // ===== Getters =====
  const isLoggedIn = computed(() => !!user.value);
  const isAdmin = computed(() => user.value?.role === 'admin');
  const userName = computed(() => user.value?.name ?? 'Guest');

  // ===== Actions =====
  async function login(email, password) {
    loading.value = true;
    error.value = null;
    try {
      // Mock API
      await new Promise(r => setTimeout(r, 800));
      if (email === 'admin@vhec.vn' && password === 'admin') {
        user.value = { id: 1, name: 'Admin', email, role: 'admin' };
        token.value = 'fake-jwt-admin';
      } else if (email === 'user@vhec.vn' && password === 'user') {
        user.value = { id: 2, name: 'User', email, role: 'user' };
        token.value = 'fake-jwt-user';
      } else {
        throw new Error('Email hoặc password sai');
      }
    } catch (e) {
      error.value = e.message;
      throw e;
    } finally {
      loading.value = false;
    }
  }

  function logout() {
    user.value = null;
    token.value = null;
    error.value = null;
  }

  function updateProfile(updates) {
    if (!user.value) return;
    user.value = { ...user.value, ...updates };
  }

  return {
    user, token, loading, error,
    isLoggedIn, isAdmin, userName,
    login, logout, updateProfile,
  };
});
```

#### Sử dụng trong `LoginView.vue`

```vue
<script setup>
import { ref } from 'vue';
import { useRouter, useRoute } from 'vue-router';
import { storeToRefs } from 'pinia';
import { useAuthStore } from '@/stores/auth';

const router = useRouter();
const route = useRoute();
const authStore = useAuthStore();
const { loading, error } = storeToRefs(authStore);

const email = ref('');
const password = ref('');

async function submit() {
  try {
    await authStore.login(email.value, password.value);
    router.replace(route.query.redirect || '/');
  } catch {
    // error đã set trong store
  }
}
</script>

<template>
  <form @submit.prevent="submit">
    <input v-model="email" type="email" required />
    <input v-model="password" type="password" required />
    <p v-if="error">{{ error }}</p>
    <button :disabled="loading">{{ loading ? 'Loading...' : 'Login' }}</button>
  </form>
</template>
```

#### Sử dụng trong `App.vue` header

```vue
<script setup>
import { storeToRefs } from 'pinia';
import { useAuthStore } from '@/stores/auth';
import { useRouter } from 'vue-router';

const authStore = useAuthStore();
const { user, isLoggedIn, isAdmin } = storeToRefs(authStore);
const router = useRouter();

function handleLogout() {
  authStore.logout();
  router.push('/');
}
</script>

<template>
  <header>
    <RouterLink to="/">🚀 VHEC</RouterLink>
    <nav>
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/dashboard">Dashboard</RouterLink>
      <RouterLink v-if="isAdmin" to="/admin">Admin</RouterLink>
    </nav>
    <div>
      <template v-if="isLoggedIn">
        Hi, {{ user.name }} ({{ user.role }})
        <button @click="handleLogout">Logout</button>
      </template>
      <RouterLink v-else to="/auth/login">Login</RouterLink>
    </div>
  </header>
</template>
```

#### Update navigation guard

```javascript
// router/index.js
import { useAuthStore } from '@/stores/auth';

router.beforeEach((to) => {
  const auth = useAuthStore();

  if (to.meta.requiresAuth && !auth.isLoggedIn) {
    return { name: 'login', query: { redirect: to.fullPath } };
  }
  if (to.meta.role && auth.user?.role !== to.meta.role) {
    return { name: 'forbidden' };
  }
});
```

Test full flow:
1. Vào `/dashboard` chưa login → redirect login.
2. Login → quay lại dashboard.
3. Click "Admin" → vào `/admin` (nếu là admin).
4. Logout → quay lại home, header đổi.
5. Mở DevTools Pinia → thấy state `auth` đổi real-time.

### Bài 3 — Thử thách: Notification store (optional)

Tạo `src/stores/notifications.js`:

```javascript
export const useNotificationStore = defineStore('notifications', () => {
  const items = ref([]);

  function add(message, type = 'info', duration = 3000) {
    const id = Date.now() + Math.random();
    items.value.push({ id, message, type });
    setTimeout(() => remove(id), duration);
    return id;
  }

  function remove(id) {
    items.value = items.value.filter(n => n.id !== id);
  }

  function info(msg) { return add(msg, 'info'); }
  function success(msg) { return add(msg, 'success'); }
  function warning(msg) { return add(msg, 'warning'); }
  function error(msg) { return add(msg, 'error', 5000); }

  return { items, add, remove, info, success, warning, error };
});
```

Tạo component `<ToastContainer />` ở root render notifications.

Trigger từ bất kỳ component:

```vue
<script setup>
const notify = useNotificationStore();

function saveItem() {
  // ... logic
  notify.success('Đã lưu thành công!');
}
</script>
```

Pattern này thay thế `alert()` xấu xí.

## Tự kiểm tra

- [ ] Tôi cài được Pinia và đăng ký với `app.use(createPinia())`.
- [ ] Tôi tạo store với `defineStore('id', setup)`.
- [ ] Tôi sử dụng store qua `useXxxStore()` trong component.
- [ ] Tôi dùng `storeToRefs` để destructure state/getter.
- [ ] Tôi không destructure action (giữ qua store).
- [ ] Tôi mutate state qua action, không trực tiếp từ component.
- [ ] Tôi thấy state real-time trong DevTools Pinia tab.

## Tham khảo

- Pinia docs: <https://pinia.vuejs.org/>
- Getting Started: <https://pinia.vuejs.org/getting-started.html>
- Setup Stores: <https://pinia.vuejs.org/core-concepts/#Setup-Stores>

---

⬅ [Giai đoạn 8 - Bài 5: Lazy load](../08-routing-voi-vue-router/05-lazy-loading-route.md) &nbsp;|&nbsp; ➡ [Bài 2: state, getters, actions](./02-state-getters-actions.md)
