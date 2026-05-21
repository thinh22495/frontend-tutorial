# Giai đoạn 7 - Bài 4: provide / inject — Dependency Injection

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu vấn đề **prop drilling** và lý do cần `provide/inject`.
- Sử dụng **`provide`** và **`inject`** đúng cú pháp.
- Sử dụng **InjectionKey** (Symbol) cho type-safe inject.
- Cung cấp **default value** khi inject.
- Hiểu khi nào dùng `provide/inject` vs `props` vs **Pinia store** (GĐ9).
- Pattern: theme, i18n, current user — global state qua provide.
- So sánh với **DI của .NET / Blazor `[Inject]`**.

## Lý thuyết

### 1. Vấn đề: Prop Drilling

Tưởng tượng app có 5 cấp component:

```
App
└── Layout
    └── Sidebar
        └── UserMenu
            └── UserAvatar    ← cần `user.name`
```

Muốn `UserAvatar` có data `user`, phải truyền props qua **mọi cấp**:

```vue
<App :user="user">
  <Layout :user="user">
    <Sidebar :user="user">
      <UserMenu :user="user">
        <UserAvatar :user="user" />
      </UserMenu>
    </Sidebar>
  </Layout>
</App>
```

Mỗi component **trung gian** không cần `user` nhưng vẫn phải khai báo prop để chuyển tiếp. Đây là **prop drilling** — rất khó chịu.

### 2. Giải pháp: `provide` / `inject`

```vue
<!-- App.vue (provider) -->
<script setup>
import { provide, ref } from 'vue';

const user = ref({ name: 'An', email: 'an@vhec.vn' });
provide('user', user);
</script>

<template>
  <Layout />     <!-- không cần truyền prop user -->
</template>
```

```vue
<!-- UserAvatar.vue (consumer - bất kỳ cấp con cháu nào) -->
<script setup>
import { inject } from 'vue';

const user = inject('user');
</script>

<template>
  <img :src="user.avatar" :alt="user.name" />
</template>
```

Mọi cấp trung gian **không cần biết về user**. `inject` "đi xuyên" qua các cấp.

→ Tương tự **DI container** của .NET — service register 1 lần, mọi nơi dùng được.

### 3. Cú pháp `provide` và `inject`

```vue
<!-- Provider -->
<script setup>
import { provide, ref } from 'vue';

// Static value
provide('appName', 'My Vue App');
provide('version', '1.0.0');

// Reactive ref
const theme = ref('light');
provide('theme', theme);

// Object (reactive nếu reactive)
const config = reactive({ apiUrl: '/api', timeout: 5000 });
provide('config', config);

// Function (callback for child to call)
provide('addToCart', (product) => {
  cart.value.push(product);
});
</script>
```

```vue
<!-- Consumer -->
<script setup>
import { inject } from 'vue';

const appName = inject('appName');
const theme = inject('theme');         // ref - phải .value trong JS
const config = inject('config');
const addToCart = inject('addToCart');

// Sử dụng
console.log(theme.value);    // 'light'
config.timeout = 10_000;     // update config từ con (sẽ chi tiết bên dưới)
</script>
```

### 4. Default value cho `inject`

Tránh `inject` trả `undefined` khi không có provider:

```javascript
// Cách 1: default value
const theme = inject('theme', 'light');

// Cách 2: default factory (cho object/array)
const config = inject('config', () => ({ apiUrl: '/api' }), true);
// Tham số thứ 3 = true → coi factory là factory function
```

### 5. InjectionKey (Symbol) — Type safety

String key có thể trùng. Symbol unique:

```javascript
// src/keys.js
import { Symbol } from 'vue';

export const userKey = Symbol('user');
export const themeKey = Symbol('theme');
export const configKey = Symbol('config');
```

```vue
<!-- Provider -->
<script setup>
import { provide } from 'vue';
import { userKey } from './keys';

provide(userKey, currentUser);
</script>

<!-- Consumer -->
<script setup>
import { inject } from 'vue';
import { userKey } from './keys';

const user = inject(userKey);
</script>
```

Lợi ích:
- Tránh nhầm tên key.
- Trong TypeScript: type-safe (`InjectionKey<UserType>`).

### 6. App-level provide

Trong `main.js`:

```javascript
const app = createApp(App);

app.provide('apiUrl', 'https://api.example.com');
app.provide('appName', 'VHEC');

app.mount('#app');
```

Mọi component trong app inject được:

```javascript
const apiUrl = inject('apiUrl');   // 'https://api.example.com'
```

Đây là cách Pinia/Router register service xuống component.

### 7. Cho phép con sửa state cha (controlled mutation)

Mặc định, con inject **chỉ đọc** state. Nếu muốn cho con update:

#### Cách 1: Provide ref (con có thể mutate `.value`)

```vue
<!-- Provider -->
<script setup>
const count = ref(0);
provide('count', count);
</script>
```

```vue
<!-- Consumer -->
<script setup>
const count = inject('count');

function increment() {
  count.value++;        // cha tự cập nhật
}
</script>
```

Cha và con **share reactive ref** — không tốt cho long term nhưng nhanh.

#### Cách 2: Provide cả value + setter (RECOMMENDED)

```vue
<!-- Provider -->
<script setup>
const theme = ref('light');

function setTheme(value) {
  theme.value = value;
  // có thể thêm logic save localStorage, log...
}

provide('theme', {
  theme,      // readonly access
  setTheme,   // controlled mutation
});
</script>
```

```vue
<!-- Consumer -->
<script setup>
const { theme, setTheme } = inject('theme');

function toggle() {
  setTheme(theme.value === 'light' ? 'dark' : 'light');
}
</script>
```

Pattern này rõ ràng:
- Con **đọc** qua `theme.value`.
- Con **request update** qua `setTheme(value)`.
- Cha kiểm soát logic update.

#### Cách 3: Readonly + emit (an toàn nhất)

```javascript
import { ref, readonly, provide } from 'vue';

const theme = ref('light');

provide('theme', readonly(theme));   // con KHÔNG mutate được

// Cung cấp function riêng để mutate
provide('setTheme', (v) => { theme.value = v; });
```

### 8. Pattern: Theme provider

```vue
<!-- App.vue -->
<script setup>
import { ref, provide, watchEffect } from 'vue';

const theme = ref(localStorage.getItem('theme') || 'light');

function setTheme(value) {
  theme.value = value;
}

watchEffect(() => {
  localStorage.setItem('theme', theme.value);
  document.documentElement.setAttribute('data-theme', theme.value);
});

provide('theme', theme);
provide('setTheme', setTheme);
</script>

<template>
  <Layout />
</template>
```

```vue
<!-- ThemeToggle.vue (bất cứ đâu) -->
<script setup>
import { inject } from 'vue';

const theme = inject('theme');
const setTheme = inject('setTheme');

function toggle() {
  setTheme(theme.value === 'light' ? 'dark' : 'light');
}
</script>

<template>
  <button @click="toggle">
    {{ theme === 'light' ? '☀' : '🌙' }}
  </button>
</template>
```

Mọi component dùng theme **không cần truyền prop** qua các cấp.

### 9. Khi nào dùng provide/inject vs Pinia (GĐ9)?

| | `provide/inject` | Pinia store |
|---|---|---|
| Scope | Component subtree (chỉ con/cháu của provider) | Toàn app |
| DevTools | Hạn chế | Hỗ trợ đầy đủ (time-travel, state inspect) |
| Persistence plugin | Tự code | Plugin có sẵn |
| Code organization | Phân tán theo component | Tập trung trong stores/ |
| Modular | Khó | Dễ (nhiều store) |
| Khi nào dùng | Theme, i18n, dialog context cục bộ | App state global, business logic |

**Quy tắc**: dùng `provide/inject` cho **infrastructure** (theme, layout context). Dùng Pinia cho **business state** (user, cart, orders).

### 10. So sánh với Blazor `[Inject]`

```razor
@* MyComponent.razor *@
@inject IUserService UserService
@inject NavigationManager Navigation

@code {
    protected override void OnInitialized()
    {
        var user = UserService.GetCurrent();
    }
}
```

```csharp
// Program.cs
builder.Services.AddScoped<IUserService, UserService>();
```

```vue
<!-- App.vue -->
<script setup>
import { provide } from 'vue';
import userService from './services/userService';
provide('userService', userService);
</script>

<!-- MyComponent.vue -->
<script setup>
import { inject } from 'vue';

const userService = inject('userService');
const user = userService.getCurrent();
</script>
```

Concept giống hệt. `provide` ≈ `services.AddScoped`. `inject` ≈ `[Inject]`.

## Mô tả & Giải thích

### Pattern: Form context

Form lớn với nhiều input nested:

```vue
<!-- BigForm.vue -->
<script setup>
import { ref, provide } from 'vue';

const formData = ref({});
const errors = ref({});

function setField(name, value) {
  formData.value[name] = value;
}

function setError(name, error) {
  errors.value[name] = error;
}

provide('form', { formData, errors, setField, setError });
</script>

<template>
  <form>
    <slot />
  </form>
</template>
```

```vue
<!-- FormField.vue -->
<script setup>
import { inject } from 'vue';

const { formData, errors, setField } = inject('form');
const props = defineProps(['name', 'label']);
</script>

<template>
  <div class="field">
    <label>{{ label }}</label>
    <input
      :value="formData[name]"
      @input="setField(name, $event.target.value)"
    />
    <p v-if="errors[name]">{{ errors[name] }}</p>
  </div>
</template>
```

```vue
<!-- Sử dụng -->
<BigForm>
  <FormField name="email" label="Email" />
  <FormField name="password" label="Password" />
  <FormField name="confirmPassword" label="Confirm" />
</BigForm>
```

Mỗi field **tự liên kết** với form state — không cần truyền `formData` qua props.

### Pattern: i18n đơn giản

```javascript
// src/i18n.js
import { ref } from 'vue';

const locale = ref('vi');
const messages = {
  vi: { hello: 'Xin chào', bye: 'Tạm biệt' },
  en: { hello: 'Hello', bye: 'Goodbye' },
};

export function setLocale(value) { locale.value = value; }
export function t(key) { return messages[locale.value]?.[key] ?? key; }

export const i18n = { locale, t, setLocale };
```

```javascript
// main.js
import { i18n } from './i18n';
app.provide('i18n', i18n);
```

```vue
<!-- Mọi component -->
<script setup>
import { inject } from 'vue';
const i18n = inject('i18n');
</script>

<template>
  <p>{{ i18n.t('hello') }}</p>
  <button @click="i18n.setLocale('en')">EN</button>
</template>
```

Trong production dùng `vue-i18n` thay vì tự build. Nhưng pattern là cách `vue-i18n` hoạt động dưới hood.

### Cảnh báo: Đừng lạm dụng

```
Component không liên quan → KHÔNG cần provide/inject.
Chỉ pass 1-2 cấp → DÙNG props.
Cần share toàn app → DÙNG Pinia.
Subtree cụ thể với context tự nhiên → DÙNG provide/inject.
```

Lạm dụng `provide/inject` làm code khó trace — không biết data từ đâu đến.

## Code mẫu

### `src/keys.js` (centralize keys)

```javascript
export const THEME_KEY = Symbol('theme');
export const USER_KEY = Symbol('user');
export const TOAST_KEY = Symbol('toast');
```

### `src/App.vue` — Provider root

```vue
<script setup>
import { ref, provide, computed, watchEffect, reactive } from 'vue';
import { THEME_KEY, USER_KEY, TOAST_KEY } from './keys';
import Layout from './components/Layout.vue';

// === Theme ===
const theme = ref(localStorage.getItem('demo-theme') || 'light');

watchEffect(() => {
  localStorage.setItem('demo-theme', theme.value);
  document.documentElement.setAttribute('data-theme', theme.value);
});

provide(THEME_KEY, {
  theme: computed(() => theme.value),    // readonly view
  toggle: () => { theme.value = theme.value === 'light' ? 'dark' : 'light'; },
  set: (v) => { theme.value = v; },
});

// === User ===
const user = reactive({
  name: 'Nguyễn An',
  email: 'an@vhec.vn',
  avatar: 'https://i.pravatar.cc/100?img=12',
  isLoggedIn: true,
});

function logout() {
  user.isLoggedIn = false;
  user.name = '';
  user.email = '';
}

provide(USER_KEY, { user, logout });

// === Toast service ===
const toasts = ref([]);

function showToast(message, type = 'info') {
  const id = Date.now();
  toasts.value.push({ id, message, type });
  setTimeout(() => {
    toasts.value = toasts.value.filter(t => t.id !== id);
  }, 3000);
}

provide(TOAST_KEY, { toasts: computed(() => toasts.value), showToast });
</script>

<template>
  <Layout />

  <!-- Global toast container -->
  <div class="toasts">
    <div
      v-for="t in toasts"
      :key="t.id"
      :class="['toast', `toast--${t.type}`]"
    >
      {{ t.message }}
    </div>
  </div>
</template>

<style>
:root[data-theme="light"] { --bg: white; --text: #1f2937; }
:root[data-theme="dark"]  { --bg: #1f2937; --text: white; }
body { background: var(--bg); color: var(--text); transition: 0.3s; }
.toasts { position: fixed; bottom: 20px; right: 20px; z-index: 10000; }
.toast {
  padding: 12px 20px; margin: 4px 0; border-radius: 4px; color: white;
  box-shadow: 0 4px 12px rgba(0,0,0,0.2);
}
.toast--info { background: #2563eb; }
.toast--success { background: #16a34a; }
.toast--error { background: #ef4444; }
</style>
```

### `src/components/Layout.vue` (trung gian, không cần biết về state)

```vue
<script setup>
import Header from './Header.vue';
import Main from './Main.vue';
import Footer from './Footer.vue';
</script>

<template>
  <div class="layout">
    <Header />
    <Main />
    <Footer />
  </div>
</template>
```

### `src/components/Header.vue` (inject user + theme)

```vue
<script setup>
import { inject } from 'vue';
import { USER_KEY, THEME_KEY } from '../keys';

const { user, logout } = inject(USER_KEY);
const { theme, toggle: toggleTheme } = inject(THEME_KEY);
</script>

<template>
  <header>
    <strong>🚀 VHEC</strong>
    <div class="actions">
      <button @click="toggleTheme">
        {{ theme === 'light' ? '🌙' : '☀' }}
      </button>
      <span v-if="user.isLoggedIn">
        Hello, {{ user.name }}
        <button @click="logout">Logout</button>
      </span>
    </div>
  </header>
</template>

<style scoped>
header {
  display: flex; justify-content: space-between; align-items: center;
  padding: 12px 20px; border-bottom: 1px solid #ccc;
}
.actions { display: flex; align-items: center; gap: 12px; }
</style>
```

### `src/components/Main.vue` (gọi toast)

```vue
<script setup>
import { inject } from 'vue';
import { TOAST_KEY } from '../keys';

const { showToast } = inject(TOAST_KEY);
</script>

<template>
  <main>
    <h2>Main content</h2>
    <p>Click các button để hiển thị toast:</p>
    <button @click="showToast('Đây là info', 'info')">Info</button>
    <button @click="showToast('Lưu thành công!', 'success')">Success</button>
    <button @click="showToast('Có lỗi xảy ra', 'error')">Error</button>
  </main>
</template>

<style scoped>
main { padding: 24px; }
button { padding: 8px 16px; margin: 4px; }
</style>
```

### `src/components/Footer.vue`

```vue
<script setup>
import { inject } from 'vue';
import { USER_KEY } from '../keys';

const { user } = inject(USER_KEY);
</script>

<template>
  <footer>
    © 2026 — {{ user.isLoggedIn ? user.email : 'Guest' }}
  </footer>
</template>

<style scoped>
footer { padding: 12px 20px; border-top: 1px solid #ccc; text-align: center; }
</style>
```

Chạy → user info xuất hiện ở header và footer. Toggle theme từ header → cả trang đổi. Click toast button → toast hiện ở góc phải dưới. **Không hề có prop drilling**.

## Thực hành

### Bài 1 — Warm-up: Theme provider (~15 phút)

Tạo `ThemeProvider.vue` cung cấp theme + setTheme. Component con `ThemedButton.vue` inject theme và render với CSS variables.

### Bài 2 — Bài chính: Cart context với provide/inject (~40 phút)

Tách shopping cart từ GĐ6:

```
App.vue (provide cart state)
├── ProductList.vue
│   └── ProductCard.vue (inject addToCart)
└── CartView.vue (inject cart, removeFromCart)
```

#### `src/composables/useCartContext.js`

```javascript
import { ref, computed, provide, inject } from 'vue';

const CART_KEY = Symbol('cart');

export function provideCart() {
  const items = ref([]);

  function addItem(product) {
    const existing = items.value.find(i => i.id === product.id);
    if (existing) {
      existing.qty++;
    } else {
      items.value.push({ ...product, qty: 1 });
    }
  }

  function removeItem(id) {
    items.value = items.value.filter(i => i.id !== id);
  }

  function clear() {
    items.value = [];
  }

  const total = computed(() =>
    items.value.reduce((s, i) => s + i.price * i.qty, 0)
  );

  const count = computed(() =>
    items.value.reduce((s, i) => s + i.qty, 0)
  );

  const cart = { items, total, count, addItem, removeItem, clear };
  provide(CART_KEY, cart);
  return cart;
}

export function useCart() {
  const cart = inject(CART_KEY);
  if (!cart) throw new Error('useCart phải dùng bên trong CartProvider');
  return cart;
}
```

#### `App.vue`

```vue
<script setup>
import { provideCart } from './composables/useCartContext';
import ProductList from './components/ProductList.vue';
import CartView from './components/CartView.vue';

provideCart();
</script>

<template>
  <h1>Shopping App</h1>
  <ProductList />
  <CartView />
</template>
```

#### `ProductCard.vue`

```vue
<script setup>
import { useCart } from '../composables/useCartContext';

defineProps({ product: Object });
const { addItem } = useCart();
</script>

<template>
  <div class="product">
    <h3>{{ product.name }}</h3>
    <p>{{ product.price.toLocaleString() }}đ</p>
    <button @click="addItem(product)">+ Add to cart</button>
  </div>
</template>
```

#### `CartView.vue`

```vue
<script setup>
import { useCart } from '../composables/useCartContext';
const { items, total, count, removeItem, clear } = useCart();
</script>

<template>
  <aside>
    <h2>Cart ({{ count }})</h2>
    <ul>
      <li v-for="item in items" :key="item.id">
        {{ item.name }} × {{ item.qty }} = {{ (item.price * item.qty).toLocaleString() }}đ
        <button @click="removeItem(item.id)">×</button>
      </li>
    </ul>
    <p><strong>Total: {{ total.toLocaleString() }}đ</strong></p>
    <button v-if="items.length" @click="clear">Xóa giỏ</button>
  </aside>
</template>
```

→ ProductCard và CartView **không cần truyền prop qua nhau** — chia sẻ qua cart context.

### Bài 3 — Thử thách: Modal manager service (optional)

Tạo `ModalProvider.vue` cung cấp method `openModal(component, props)` cho phép mọi component gọi mở modal:

```javascript
// Trong bất kỳ component:
const { openModal } = useModalContext();

function showConfirm() {
  openModal('ConfirmDialog', {
    title: 'Delete?',
    message: 'Sure?',
    onConfirm: () => doDelete(),
  });
}
```

`ModalProvider` chứa `<component :is="...">` render modal hiện tại.

## Tự kiểm tra

- [ ] Tôi hiểu vấn đề prop drilling và cách provide/inject giải quyết.
- [ ] Tôi viết được `provide(key, value)` ở cha và `inject(key)` ở con.
- [ ] Tôi dùng Symbol làm key để tránh trùng.
- [ ] Tôi cung cấp default value cho `inject`.
- [ ] Tôi biết khi nào provide/inject vs Pinia store.
- [ ] Tôi tạo được pattern theme/i18n/toast với provide/inject.

## Tham khảo

- Provide/Inject: <https://vuejs.org/guide/components/provide-inject.html>
- API provide: <https://vuejs.org/api/composition-api-dependency-injection.html>

---

⬅ [Bài 3: Slot](./03-slot-va-named-slot.md) &nbsp;|&nbsp; ➡ [Bài 5: Composable — tách logic tái sử dụng](./05-composable-tach-logic.md)
