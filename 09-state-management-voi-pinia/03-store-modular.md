# Giai đoạn 9 - Bài 3: Store Modular và Store tham chiếu Store

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu cách **chia 1 megastore thành nhiều store nhỏ** theo domain.
- Sử dụng **store từ store khác** đúng cách.
- Hiểu **thứ tự khởi tạo store** và pitfall circular dependency.
- Pattern **cross-store actions** (vd: checkout cần cart + auth + orders).
- Tổ chức `src/stores/` cho project lớn.
- Quản lý dependencies giữa stores tốt.

## Lý thuyết

### 1. Tại sao chia nhiều store?

#### ❌ 1 megastore — Anti-pattern

```javascript
export const useAppStore = defineStore('app', () => {
  const user = ref(null);
  const cart = ref([]);
  const products = ref([]);
  const notifications = ref([]);
  const theme = ref('light');
  const language = ref('vi');
  // ... 100+ state khác

  // Hàng trăm actions...

  return { /* ...everything */ };
});
```

Vấn đề:
- File quá lớn, khó tìm.
- Mọi component re-render khi BẤT KỲ state nào đổi (nếu không dùng storeToRefs cẩn thận).
- Khó test, khó refactor.
- DevTools 1 store khổng lồ — khó navigate.

#### ✅ Nhiều store nhỏ theo domain

```
src/stores/
├── auth.js              # current user, token
├── cart.js              # shopping cart
├── products.js          # products list + detail cache
├── orders.js            # order history
├── notifications.js     # toast queue
├── theme.js             # UI preferences
└── i18n.js              # language settings
```

Mỗi store **1 trách nhiệm**. Component chỉ import store cần.

### 2. Cấu trúc 1 store

Mỗi file 1 store:

```javascript
// src/stores/auth.js
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';

export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const token = ref(null);

  const isLoggedIn = computed(() => !!token.value);

  async function login(email, password) {
    // ...
  }

  function logout() {
    user.value = null;
    token.value = null;
  }

  return { user, token, isLoggedIn, login, logout };
});
```

### 3. Store dùng store khác

Một store có thể gọi store khác bằng cách **gọi `useXxxStore()` bên trong action**:

```javascript
// src/stores/cart.js
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import { useAuthStore } from './auth';
import { useNotificationStore } from './notifications';

export const useCartStore = defineStore('cart', () => {
  const items = ref([]);

  function addItem(product) {
    // Gọi store khác
    const auth = useAuthStore();
    const notify = useNotificationStore();

    if (!auth.isLoggedIn) {
      notify.warning('Vui lòng đăng nhập để mua hàng');
      return;
    }

    items.value.push({ ...product, qty: 1 });
    notify.success(`Đã thêm ${product.name}`);
  }

  return { items, addItem };
});
```

**Quan trọng**: gọi `useXxxStore()` **bên trong action**, không phải top-level. Vì:
- Top-level: store có thể chưa init.
- Inside action: chắc chắn Pinia đã sẵn sàng.

### 4. Read state từ store khác trong computed

```javascript
// src/stores/cart.js
import { useAuthStore } from './auth';

export const useCartStore = defineStore('cart', () => {
  const items = ref([]);

  // Computed phụ thuộc store khác
  const userDiscount = computed(() => {
    const auth = useAuthStore();
    if (auth.user?.role === 'vip') return 0.15;
    if (auth.user?.role === 'premium') return 0.10;
    return 0;
  });

  const subtotal = computed(() => items.value.reduce((s, i) => s + i.price * i.qty, 0));
  const discount = computed(() => subtotal.value * userDiscount.value);
  const total = computed(() => subtotal.value - discount.value);

  return { items, userDiscount, subtotal, discount, total };
});
```

VIP user → tự động được giảm 15%. Computed tự re-evaluate khi `auth.user` đổi.

### 5. Cross-store action — Pattern complex business logic

Ví dụ: checkout cần:
- Validate cart.
- Verify auth.
- Call API.
- Add to orders.
- Clear cart.
- Show notification.

```javascript
// src/stores/cart.js
import { useAuthStore } from './auth';
import { useOrdersStore } from './orders';
import { useNotificationStore } from './notifications';

export const useCartStore = defineStore('cart', () => {
  // ... state, getters, other actions

  async function checkout(paymentInfo) {
    const auth = useAuthStore();
    const ordersStore = useOrdersStore();
    const notify = useNotificationStore();

    if (!auth.isLoggedIn) {
      notify.error('Cần đăng nhập');
      return;
    }
    if (items.value.length === 0) {
      notify.warning('Cart trống');
      return;
    }

    try {
      const order = await api.checkout({
        userId: auth.user.id,
        items: items.value,
        payment: paymentInfo,
      });

      ordersStore.addOrder(order);   // thêm vào orders store
      clear();                        // clear cart
      notify.success(`Đặt hàng thành công! Order #${order.id}`);
      return order;
    } catch (e) {
      notify.error(`Lỗi: ${e.message}`);
      throw e;
    }
  }

  return { /* ... */, checkout };
});
```

`cart.checkout()` orchestrate 4 store. Logic phức tạp tập trung 1 chỗ.

### 6. Avoid circular dependency

```javascript
// ❌ Circular
// auth.js → import cart
// cart.js → import auth
// Cả 2 chờ nhau → undefined
```

Pinia thực ra **handle được** vì store lazy. Nhưng vẫn nên tránh để code rõ ràng.

**Refactor**: dùng store thứ 3 trung gian, hoặc emit event:

```javascript
// stores/checkout.js (orchestrator)
import { useAuthStore } from './auth';
import { useCartStore } from './cart';

export const useCheckoutStore = defineStore('checkout', () => {
  async function process(paymentInfo) {
    const auth = useAuthStore();
    const cart = useCartStore();
    // logic kết hợp
  }
  return { process };
});
```

### 7. `setActivePinia` — Khi nào cần?

Khi gọi `useXxxStore()` **ngoài Vue setup context** (vd: trong axios interceptor):

```javascript
// src/utils/apiClient.js
import axios from 'axios';
import { useAuthStore } from '@/stores/auth';

const client = axios.create();

client.interceptors.request.use((config) => {
  const auth = useAuthStore();   // OK trong app đã setup
  if (auth.token) {
    config.headers.Authorization = `Bearer ${auth.token}`;
  }
  return config;
});

// Tuy nhiên KHÔNG OK nếu gọi useAuthStore() ở top-level của module này
// vì lúc đó Pinia chưa setup.
```

`setActivePinia()` chỉ cần khi test hoặc SSR. Trong app browser thường, gọi `useXxxStore()` trong function call OK.

### 8. Pattern: Initialize app — Init multiple stores

Khi app load, cần initialize nhiều store:

```javascript
// src/stores/app.js (orchestrator)
import { defineStore } from 'pinia';
import { ref } from 'vue';
import { useAuthStore } from './auth';
import { useSettingsStore } from './settings';

export const useAppStore = defineStore('app', () => {
  const isReady = ref(false);

  async function initialize() {
    const auth = useAuthStore();
    const settings = useSettingsStore();

    // Init song song
    await Promise.all([
      auth.initFromStorage(),
      settings.loadFromStorage(),
    ]);

    isReady.value = true;
  }

  return { isReady, initialize };
});
```

Trong `main.js`:

```javascript
import { useAppStore } from '@/stores/app';

const app = createApp(App);
app.use(createPinia());
app.use(router);

const appStore = useAppStore();
appStore.initialize().then(() => {
  app.mount('#app');
});
```

Hoặc render splash screen:

```vue
<!-- App.vue -->
<template>
  <SplashScreen v-if="!appStore.isReady" />
  <RouterView v-else />
</template>
```

### 9. Tổ chức folder cho project lớn

```
src/stores/
├── index.js              # barrel (optional)
├── auth.js
├── cart.js
├── products.js
├── orders.js
├── notifications.js
├── ui/                   # UI state
│   ├── theme.js
│   ├── sidebar.js
│   └── modal.js
└── data/                 # data cache
    ├── users.js
    ├── posts.js
    └── comments.js
```

`index.js` barrel:

```javascript
// src/stores/index.js
export { useAuthStore } from './auth';
export { useCartStore } from './cart';
export { useNotificationStore } from './notifications';
// ...
```

Component import 1 dòng:

```javascript
import { useAuthStore, useCartStore } from '@/stores';
```

Optional — explicit import cũng OK.

### 10. Naming conventions

| Item | Convention |
|---|---|
| File | `kebab-case.js` (vd: `user-profile.js`) |
| Store ID (param 1 của defineStore) | `kebab-case` (vd: `'user-profile'`) |
| Function name | `useXxxStore` (camelCase) |
| State | `camelCase` (`currentUser`, `isLoading`) |
| Getter | adjective/noun (`isAdmin`, `totalAmount`) |
| Action | verb (`login`, `addItem`, `fetchUsers`) |

## Mô tả & Giải thích

### Quy tắc chia store

Hỏi: "Domain này có thể tồn tại độc lập không?"

- ✅ Có → tách store riêng.
- ❌ Không → gom với store cha.

Ví dụ:
- **Auth**: user info, token → 1 domain → riêng.
- **Cart**: items, discount → 1 domain → riêng.
- **CartItemDetail**: chi tiết 1 item → KHÔNG là domain → trong Cart.

### Khi nào dùng "shared composable" thay vì Pinia store?

```javascript
// composables/useCounter.js (module-level state)
const count = ref(0);
export function useCounter() {
  return { count };
}

// stores/counter.js (Pinia)
export const useCounterStore = defineStore('counter', () => {
  const count = ref(0);
  return { count };
});
```

Tương đương về behavior. Khác:

| | Composable shared | Pinia store |
|---|---|---|
| Setup | Đơn giản | Cần `createPinia()` |
| DevTools | Không | Có (cực tốt) |
| HMR | Mất state | Giữ state |
| Plugin (persist) | Tự code | Plugin có sẵn |
| Test | Module mock | `createPinia()` test instance |
| Phù hợp với | App nhỏ | App vừa + lớn |

→ App có Pinia → dùng Pinia hết. Đừng mix nhiều style.

### Cross-store call vs Event-based

Cách 1 — Cross-store direct call (đơn giản):

```javascript
// trong cart store
async function checkout() {
  const orders = useOrdersStore();
  orders.addOrder(...);
}
```

Cách 2 — Event-based (decoupled hơn):

```javascript
// emitter
import mitt from 'mitt';
export const bus = mitt();

// cart.js
async function checkout() {
  bus.emit('order-created', order);
}

// orders.js (listen)
bus.on('order-created', (order) => {
  list.value.push(order);
});
```

Cách 1 đơn giản, đủ cho 99% case. Cách 2 dùng khi muốn loose coupling cho microfrontend hoặc plugin.

### Avoid store coupling — Khi cần thiết

Trong test:

```javascript
// Cart store test - không muốn phụ thuộc auth thật
import { setActivePinia, createPinia } from 'pinia';

setActivePinia(createPinia());

const auth = useAuthStore();
auth.user = { id: 1, role: 'vip' };   // mock

const cart = useCartStore();
// test cart logic với mocked auth
```

### Performance: Store nào re-render component?

```vue
<script setup>
const auth = useAuthStore();
const cart = useCartStore();
const { user } = storeToRefs(auth);
const { items } = storeToRefs(cart);
</script>

<template>
  <p>{{ user.name }} - {{ items.length }} items</p>
</template>
```

Component re-render khi:
- `user` đổi (qua auth store).
- `items` đổi (qua cart store).

Vue chỉ track **reactive deps được dùng trong template**. Đổi state khác trong cùng store → KHÔNG re-render component này.

→ Chia store giúp giảm re-render không cần thiết.

## Code mẫu

### Cấu trúc

```
src/stores/
├── auth.js
├── cart.js
├── products.js
├── orders.js
└── notifications.js
```

### `src/stores/notifications.js`

```javascript
import { defineStore } from 'pinia';
import { ref } from 'vue';

let nextId = 0;

export const useNotificationStore = defineStore('notifications', () => {
  const items = ref([]);

  function add(message, type = 'info', duration = 3000) {
    const id = ++nextId;
    items.value.push({ id, message, type, createdAt: Date.now() });

    if (duration > 0) {
      setTimeout(() => remove(id), duration);
    }
    return id;
  }

  function remove(id) {
    items.value = items.value.filter(n => n.id !== id);
  }

  function info(msg, d = 3000)    { return add(msg, 'info', d); }
  function success(msg, d = 3000) { return add(msg, 'success', d); }
  function warning(msg, d = 4000) { return add(msg, 'warning', d); }
  function error(msg, d = 5000)   { return add(msg, 'error', d); }

  function clear() {
    items.value = [];
  }

  return { items, add, remove, info, success, warning, error, clear };
});
```

### `src/stores/auth.js`

```javascript
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import { useNotificationStore } from './notifications';

export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const token = ref(null);

  const isLoggedIn = computed(() => !!token.value);
  const isAdmin = computed(() => user.value?.role === 'admin');
  const isVip = computed(() => user.value?.role === 'vip');

  async function login(email, password) {
    const notify = useNotificationStore();

    await new Promise(r => setTimeout(r, 500));   // mock

    if (email === 'vip@vhec.vn' && password === 'vip') {
      user.value = { id: 1, name: 'VIP User', email, role: 'vip' };
      token.value = 'vip-token';
      notify.success('Đăng nhập thành công (VIP)');
    } else if (email === 'user@vhec.vn' && password === 'user') {
      user.value = { id: 2, name: 'Regular User', email, role: 'user' };
      token.value = 'user-token';
      notify.success('Đăng nhập thành công');
    } else {
      notify.error('Email hoặc password sai');
      throw new Error('Invalid credentials');
    }
  }

  function logout() {
    const notify = useNotificationStore();
    user.value = null;
    token.value = null;
    notify.info('Đã đăng xuất');
  }

  return { user, token, isLoggedIn, isAdmin, isVip, login, logout };
});
```

### `src/stores/cart.js`

```javascript
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import { useAuthStore } from './auth';
import { useNotificationStore } from './notifications';
import { useOrdersStore } from './orders';

export const useCartStore = defineStore('cart', () => {
  const items = ref([]);

  // Read from auth store
  const userDiscount = computed(() => {
    const auth = useAuthStore();
    if (auth.isVip) return 0.15;
    if (auth.isLoggedIn) return 0.05;
    return 0;
  });

  const subtotal = computed(() => items.value.reduce((s, i) => s + i.price * i.qty, 0));
  const discount = computed(() => subtotal.value * userDiscount.value);
  const total = computed(() => subtotal.value - discount.value);
  const totalItems = computed(() => items.value.reduce((s, i) => s + i.qty, 0));

  function addItem(product) {
    const auth = useAuthStore();
    const notify = useNotificationStore();

    if (!auth.isLoggedIn) {
      notify.warning('Cần đăng nhập để mua hàng');
      return;
    }

    const existing = items.value.find(i => i.id === product.id);
    if (existing) {
      existing.qty++;
      notify.info(`${product.name}: ${existing.qty}`);
    } else {
      items.value.push({ ...product, qty: 1 });
      notify.success(`Đã thêm ${product.name}`);
    }
  }

  function removeItem(id) {
    items.value = items.value.filter(i => i.id !== id);
  }

  function clear() {
    items.value = [];
  }

  async function checkout() {
    const auth = useAuthStore();
    const orders = useOrdersStore();
    const notify = useNotificationStore();

    if (!auth.isLoggedIn) {
      notify.error('Cần đăng nhập');
      return;
    }
    if (items.value.length === 0) {
      notify.warning('Cart trống');
      return;
    }

    try {
      await new Promise(r => setTimeout(r, 1000));

      const order = {
        id: Date.now(),
        userId: auth.user.id,
        items: [...items.value],
        total: total.value,
        createdAt: new Date().toISOString(),
        status: 'paid',
      };

      orders.addOrder(order);
      clear();
      notify.success(`Đặt hàng thành công! Order #${order.id}`);
      return order;
    } catch (e) {
      notify.error('Lỗi: ' + e.message);
      throw e;
    }
  }

  return {
    items, userDiscount, subtotal, discount, total, totalItems,
    addItem, removeItem, clear, checkout,
  };
});
```

### `src/stores/orders.js`

```javascript
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import { useAuthStore } from './auth';

export const useOrdersStore = defineStore('orders', () => {
  const list = ref([]);

  const myOrders = computed(() => {
    const auth = useAuthStore();
    if (!auth.user) return [];
    return list.value.filter(o => o.userId === auth.user.id);
  });

  const totalSpent = computed(() =>
    myOrders.value.reduce((s, o) => s + o.total, 0)
  );

  function addOrder(order) {
    list.value.unshift(order);
  }

  return { list, myOrders, totalSpent, addOrder };
});
```

### `src/components/NotificationContainer.vue`

```vue
<script setup>
import { storeToRefs } from 'pinia';
import { useNotificationStore } from '@/stores/notifications';

const store = useNotificationStore();
const { items } = storeToRefs(store);
</script>

<template>
  <TransitionGroup name="toast" tag="div" class="toast-container">
    <div
      v-for="t in items"
      :key="t.id"
      :class="['toast', `toast--${t.type}`]"
      @click="store.remove(t.id)"
    >
      {{ t.message }}
    </div>
  </TransitionGroup>
</template>

<style scoped>
.toast-container {
  position: fixed; bottom: 20px; right: 20px;
  display: flex; flex-direction: column-reverse; gap: 8px;
  z-index: 9999;
}
.toast {
  padding: 12px 20px; min-width: 240px;
  border-radius: 6px; color: white;
  box-shadow: 0 4px 12px rgba(0,0,0,0.2);
  cursor: pointer;
}
.toast--info    { background: #2563eb; }
.toast--success { background: #16a34a; }
.toast--warning { background: #f59e0b; }
.toast--error   { background: #ef4444; }

.toast-enter-active, .toast-leave-active { transition: all 0.3s; }
.toast-enter-from { opacity: 0; transform: translateX(100%); }
.toast-leave-to { opacity: 0; transform: translateX(100%); }
</style>
```

### `src/App.vue` (lắp ghép)

```vue
<script setup>
import { storeToRefs } from 'pinia';
import { useAuthStore } from '@/stores/auth';
import { useCartStore } from '@/stores/cart';
import NotificationContainer from '@/components/NotificationContainer.vue';

const auth = useAuthStore();
const cart = useCartStore();
const { user, isLoggedIn, isVip } = storeToRefs(auth);
const { totalItems, total } = storeToRefs(cart);
</script>

<template>
  <header>
    <strong>🚀 VHEC Shop</strong>
    <span v-if="isVip" class="vip">VIP -15%</span>

    <nav>
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/shop">Shop</RouterLink>
      <RouterLink to="/orders">Orders</RouterLink>
    </nav>

    <div class="cart-badge">
      🛒 {{ totalItems }} · {{ total.toLocaleString() }}đ
    </div>

    <div>
      <template v-if="isLoggedIn">
        Hi, {{ user.name }}
        <button @click="auth.logout()">Logout</button>
      </template>
      <button v-else @click="auth.login('user@vhec.vn', 'user')">Login</button>
    </div>
  </header>

  <main>
    <RouterView />
  </main>

  <NotificationContainer />
</template>

<style scoped>
header {
  display: flex; align-items: center; gap: 16px;
  padding: 12px 24px; background: #1f2937; color: white;
}
header nav { display: flex; gap: 12px; flex: 1; }
header nav a { color: #d1d5db; text-decoration: none; padding: 4px 12px; border-radius: 4px; }
header nav a.router-link-active { background: #2563eb; color: white; }
.vip {
  background: linear-gradient(135deg, #fbbf24, #ef4444);
  padding: 2px 8px; border-radius: 4px; font-size: 11px; font-weight: bold;
}
.cart-badge {
  background: rgba(255,255,255,0.1); padding: 4px 12px; border-radius: 4px;
}
button { padding: 4px 12px; cursor: pointer; }
main { padding: 24px; max-width: 1100px; margin: 0 auto; }
</style>
```

Test flow:
1. Click "Login" → notification "Đăng nhập thành công".
2. Vào shop → add item → notification + cart count update.
3. Header hiện VIP badge nếu user vip.
4. Cart total tự tính discount theo role.
5. Checkout → orders store thêm record + cart clear.
6. Mở DevTools Pinia → thấy 4 stores hoạt động độc lập.

## Thực hành

### Bài 1 — Warm-up: Notification store cross-call (~15 phút)

Trong project hiện tại:

1. Tạo `useNotificationStore`.
2. Trong `auth.login()` → call `notify.success()` khi thành công.
3. Trong `cart.addItem()` → call `notify.info()` mỗi lần thêm.
4. Add `<NotificationContainer />` vào App.

Test: thực hiện actions → notification hiện đúng.

### Bài 2 — Bài chính: Mini E-commerce với 4 stores (~50 phút)

Xây app đầy đủ với 4 stores như mẫu trên. Yêu cầu:

1. **products** store: list 10 sản phẩm, có category filter.
2. **cart** store: discount theo role (VIP -15%, regular -5%, guest 0%).
3. **orders** store: lưu lịch sử, computed `myOrders` filter theo user hiện tại.
4. **auth** + **notifications**: như mẫu.

Views:
- `/shop` — list + add to cart.
- `/cart` — sửa qty, apply coupon, checkout.
- `/orders` — lịch sử orders của user.

Test:
- Đặt 2-3 orders với user A.
- Logout, login user B → `/orders` empty.
- Login lại A → orders xuất hiện.

### Bài 3 — Thử thách: AppStore orchestrator (optional)

Tạo `src/stores/app.js`:

```javascript
export const useAppStore = defineStore('app', () => {
  const isReady = ref(false);
  const isInitializing = ref(false);

  async function initialize() {
    if (isReady.value || isInitializing.value) return;

    isInitializing.value = true;

    const auth = useAuthStore();
    const settings = useSettingsStore();
    const cart = useCartStore();

    try {
      await Promise.all([
        auth.initFromStorage(),
        settings.loadFromStorage(),
        cart.loadFromStorage(),
      ]);
      isReady.value = true;
    } finally {
      isInitializing.value = false;
    }
  }

  return { isReady, isInitializing, initialize };
});
```

Trong `main.js` gọi initialize trước mount. Splash screen khi isReady = false.

## Tự kiểm tra

- [ ] Tôi chia store theo domain (auth, cart, orders, notifications…).
- [ ] Tôi gọi store khác bên trong action với `useXxxStore()`.
- [ ] Tôi đọc state store khác trong computed của store hiện tại.
- [ ] Tôi tránh circular dependency giữa stores.
- [ ] Tôi orchestrate cross-store logic trong 1 action (vd: checkout).
- [ ] Tôi nắm naming conventions cho stores.
- [ ] Tôi biết khi nào cần `setActivePinia` (test/SSR).

## Tham khảo

- Using stores outside components: <https://pinia.vuejs.org/core-concepts/outside-component-usage.html>
- Cross-store actions: <https://pinia.vuejs.org/cookbook/composing-stores.html>

---

⬅ [Bài 2: state/getters/actions](./02-state-getters-actions.md) &nbsp;|&nbsp; ➡ [Bài 4: Persist state với localStorage](./04-persist-state-localstorage.md)
