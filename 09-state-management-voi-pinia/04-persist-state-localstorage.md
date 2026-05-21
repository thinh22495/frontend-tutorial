# Giai đoạn 9 - Bài 4: Persist State với localStorage

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu vì sao cần **persist state** (giữ qua reload).
- Persist thủ công với `$subscribe`.
- Cài và dùng **`pinia-plugin-persistedstate`** — plugin chính thức.
- Cấu hình **selective persistence** (chỉ persist 1 số field).
- Dùng **sessionStorage** vs **localStorage**.
- Encrypt sensitive data trước khi store.
- Build sync giữa tabs với `storage` event.
- Pattern hydration on app start.

## Lý thuyết

### 1. Vấn đề: F5 reload mất hết state

Pinia state trong memory. Refresh page → state reset:

```
User login → cart có 3 items → F5 → 😱 cart empty, phải login lại.
```

Giải pháp: persist state vào **storage**:
- **localStorage**: tồn tại đến khi user xóa.
- **sessionStorage**: tồn tại đến khi đóng tab.
- **IndexedDB**: cho data lớn.
- **Cookies**: nhỏ, gửi kèm request (auth token).

### 2. Cách thủ công với `$subscribe`

```javascript
// src/stores/cart.js
import { defineStore } from 'pinia';
import { ref, watch } from 'vue';

const STORAGE_KEY = 'cart';

export const useCartStore = defineStore('cart', () => {
  // Load từ localStorage
  const initial = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}');
  const items = ref(initial.items || []);

  function addItem(p) { items.value.push(p); }

  return { items, addItem };
});
```

Save khi state đổi:

```javascript
// Hook ở App.vue hoặc plugin
const cart = useCartStore();

cart.$subscribe((mutation, state) => {
  localStorage.setItem('cart', JSON.stringify({ items: state.items }));
});
```

Hoặc dùng `watchEffect`:

```javascript
import { watchEffect } from 'vue';

watchEffect(() => {
  localStorage.setItem('cart', JSON.stringify({ items: cart.items }));
});
```

Works nhưng mỗi store phải tự code. → Dùng plugin tốt hơn.

### 3. `pinia-plugin-persistedstate` — Plugin chính thức

Cài đặt:

```powershell
npm install pinia-plugin-persistedstate
```

Đăng ký:

```javascript
// src/main.js
import { createApp } from 'vue';
import { createPinia } from 'pinia';
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate';
import App from './App.vue';

const pinia = createPinia();
pinia.use(piniaPluginPersistedstate);

const app = createApp(App);
app.use(pinia);
app.mount('#app');
```

### 4. Persist 1 store — Setup Store syntax

```javascript
// src/stores/cart.js
export const useCartStore = defineStore('cart', () => {
  const items = ref([]);
  const taxRate = ref(0.1);

  function addItem(p) { /* ... */ }

  return { items, taxRate, addItem };
}, {
  // ← Options object (tham số 3) - chứa plugin config
  persist: true,
});
```

`persist: true` → tự lưu **mọi state** vào localStorage với key bằng store ID (`cart`).

Test:
1. Add items vào cart.
2. F5 reload.
3. Cart vẫn còn items. 🎉

### 5. Cấu hình advanced

```javascript
export const useCartStore = defineStore('cart', () => {
  // ...
}, {
  persist: {
    key: 'my-app-cart',                    // custom key (default = store id)
    storage: sessionStorage,                // dùng sessionStorage thay vì localStorage
    paths: ['items', 'taxRate'],           // chỉ persist các fields này
    debug: true,                            // log khi save/load
  },
});
```

Options đầy đủ:

| Option | Default | Mô tả |
|---|---|---|
| `key` | store ID | Tên key trong storage |
| `storage` | `localStorage` | `localStorage` hoặc `sessionStorage` |
| `paths` | undefined (all) | Array of state paths để persist |
| `serializer` | JSON | Custom serialize/deserialize |
| `beforeRestore` | undefined | Hook trước khi restore |
| `afterRestore` | undefined | Hook sau khi restore |
| `debug` | false | Console log |

### 6. Selective persistence — Quan trọng

KHÔNG persist:
- `loading`, `error` (state tạm).
- `errors` của form.
- Sensitive data (token nếu cần security cao).

```javascript
export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const token = ref(null);
  const loading = ref(false);     // KHÔNG persist
  const error = ref(null);         // KHÔNG persist

  return { user, token, loading, error };
}, {
  persist: {
    paths: ['user', 'token'],
  },
});
```

Sau reload: `user`, `token` restore từ storage. `loading`, `error` về default (false/null) — tránh "stuck at loading".

### 7. sessionStorage cho data tạm

```javascript
{
  persist: {
    storage: sessionStorage,   // mất khi đóng tab
  },
}
```

Phù hợp với:
- Wizard / multi-step form (đang dở).
- Filter state của trang search.
- Selected items trong shopping session.

### 8. Custom serializer — Date, Map, Set

`JSON.stringify` không handle Date, Map, Set:

```javascript
const date = new Date();
JSON.stringify({ d: date });           // '{"d":"2026-05-21T..."}'
JSON.parse('{"d":"2026-05-21T..."}'); // { d: "2026-05-21T..." }  ← string, không phải Date!
```

Custom serializer:

```javascript
{
  persist: {
    serializer: {
      serialize: (state) => JSON.stringify(state, (key, value) => {
        if (value instanceof Date) return { __type: 'date', value: value.toISOString() };
        if (value instanceof Map) return { __type: 'map', value: [...value] };
        if (value instanceof Set) return { __type: 'set', value: [...value] };
        return value;
      }),
      deserialize: (text) => JSON.parse(text, (key, value) => {
        if (value?.__type === 'date') return new Date(value.value);
        if (value?.__type === 'map') return new Map(value.value);
        if (value?.__type === 'set') return new Set(value.value);
        return value;
      }),
    },
  },
}
```

Hoặc dùng `superjson` lib.

### 9. Encrypt sensitive data

Token, PII không nên store plaintext. Đơn giản với crypto-js:

```javascript
import CryptoJS from 'crypto-js';
const SECRET = import.meta.env.VITE_STORAGE_SECRET || 'change-me';

{
  persist: {
    serializer: {
      serialize: (state) => CryptoJS.AES.encrypt(JSON.stringify(state), SECRET).toString(),
      deserialize: (cipher) => {
        try {
          const text = CryptoJS.AES.decrypt(cipher, SECRET).toString(CryptoJS.enc.Utf8);
          return JSON.parse(text);
        } catch {
          return {};
        }
      },
    },
  },
}
```

⚠️ Encryption ở browser **không thực sự an toàn** (key trong JS code, user xem được). Chỉ tăng độ khó cho user thường. **Token nhạy cảm nên dùng httpOnly cookie** từ server.

### 10. Sync giữa nhiều tab

User mở 2 tab cùng app:
- Tab 1: add item to cart.
- Tab 2: KHÔNG biết.

Sync với **storage event** (browser fire khi tab khác đổi localStorage):

```javascript
// Trong App.vue
import { useCartStore } from '@/stores/cart';

const cart = useCartStore();

window.addEventListener('storage', (e) => {
  if (e.key === 'cart' && e.newValue) {
    // Reload state từ storage
    const newState = JSON.parse(e.newValue);
    cart.$patch(newState);
  }
});
```

Hoặc dùng **BroadcastChannel** (modern):

```javascript
const bc = new BroadcastChannel('cart-channel');

cart.$subscribe((_, state) => {
  bc.postMessage({ type: 'cart-update', state });
});

bc.onmessage = (e) => {
  if (e.data.type === 'cart-update') {
    cart.$patch(e.data.state);
  }
};
```

`pinia-plugin-persistedstate` không built-in sync — phải tự code.

### 11. Hydration pattern

Khi app load:
1. Pinia store khởi tạo với default state.
2. Plugin restore từ localStorage → patch state.
3. App render với state đã restore.

Quá trình này sync và rất nhanh (< 1ms). Trừ khi state lớn hoặc cần fetch BE để verify token thì cần loading screen:

```vue
<!-- App.vue -->
<script setup>
import { ref, onMounted } from 'vue';
import { useAuthStore } from '@/stores/auth';

const isHydrated = ref(false);
const auth = useAuthStore();

onMounted(async () => {
  // Verify token còn valid không
  if (auth.token) {
    try {
      await auth.verifyToken();
    } catch {
      auth.logout();
    }
  }
  isHydrated.value = true;
});
</script>

<template>
  <SplashScreen v-if="!isHydrated" />
  <RouterView v-else />
</template>
```

## Mô tả & Giải thích

### Nên persist store nào?

| Store | Persist? | Storage |
|---|---|---|
| `auth` (user, token) | ✅ Có | localStorage |
| `cart` (giỏ hàng) | ✅ Có | localStorage |
| `theme`, `language` | ✅ Có | localStorage |
| `recentlyViewed` | ✅ Có | localStorage |
| `notifications` (toast queue) | ❌ Không | (in-memory) |
| `searchFilters` | ✅ Có | sessionStorage |
| `loading`, `error` | ❌ Không | (in-memory) |
| `wizardStep` (multi-step form) | ✅ Có | sessionStorage |

Quy tắc: chỉ persist data **vẫn đúng** sau reload.

### Storage quota

localStorage giới hạn **5-10MB** mỗi origin. Đừng persist:
- Toàn bộ products list (có thể fetch lại).
- Large arrays (1000+ items).
- Images base64.

Quota exceeded → throw error. Bắt và clear cache:

```javascript
try {
  localStorage.setItem(key, value);
} catch (e) {
  if (e.name === 'QuotaExceededError') {
    clearOldCaches();
    localStorage.setItem(key, value);
  }
}
```

### Version migration

Khi state shape đổi (vd: thêm field mới), state cũ trong storage có thể không tương thích:

```javascript
{
  persist: {
    afterRestore: (ctx) => {
      const state = ctx.store.$state;
      // Migration v1 → v2
      if (!state.version || state.version < 2) {
        state.newField = 'default';
        state.version = 2;
      }
    },
  },
}
```

Pattern này quan trọng cho app maintain lâu dài.

### Khi không nên persist auth token

```javascript
// ❌ Token trong localStorage - XSS attack có thể đọc
{
  persist: {
    paths: ['user', 'token'],
  },
}

// ✅ Tốt hơn - token trong httpOnly cookie (server set)
//    localStorage chỉ chứa user info không nhạy cảm
{
  persist: {
    paths: ['user'],   // không persist token
  },
}
```

Best practice: **token trong httpOnly cookie** (FE không đọc, gửi tự động với request). Yêu cầu BE config.

Nếu phải dùng localStorage → ít nhất:
- Token TTL ngắn (1-2h).
- Refresh token riêng.
- Sanitize input để giảm XSS.

### Performance: Debounce save

Mỗi mutation → save localStorage. Nhiều mutation/giây → chậm.

Plugin đã optimize. Nhưng nếu tự code:

```javascript
import { debounce } from 'lodash-es';

const save = debounce((state) => {
  localStorage.setItem('cart', JSON.stringify(state));
}, 300);

cart.$subscribe((_, state) => save(state));
```

## Code mẫu

### Cài plugin

```powershell
npm install pinia-plugin-persistedstate
```

### `src/main.js`

```javascript
import { createApp } from 'vue';
import { createPinia } from 'pinia';
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate';
import App from './App.vue';
import router from './router';

const pinia = createPinia();
pinia.use(piniaPluginPersistedstate);

const app = createApp(App);
app.use(pinia);
app.use(router);
app.mount('#app');
```

### `src/stores/cart.js` — Persist with paths

```javascript
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';

export const useCartStore = defineStore('cart', () => {
  const items = ref([]);
  const couponCode = ref('');
  const loading = ref(false);
  const error = ref(null);

  const subtotal = computed(() =>
    items.value.reduce((s, i) => s + i.price * i.qty, 0)
  );

  function addItem(p) {
    const ex = items.value.find(i => i.id === p.id);
    if (ex) ex.qty++;
    else items.value.push({ ...p, qty: 1 });
  }

  function removeItem(id) {
    items.value = items.value.filter(i => i.id !== id);
  }

  function applyCoupon(code) {
    couponCode.value = code.toUpperCase();
  }

  function clear() {
    items.value = [];
    couponCode.value = '';
  }

  return {
    items, couponCode, loading, error, subtotal,
    addItem, removeItem, applyCoupon, clear,
  };
}, {
  persist: {
    key: 'shop-cart',
    paths: ['items', 'couponCode'],   // KHÔNG persist loading/error
  },
});
```

### `src/stores/auth.js`

```javascript
export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const token = ref(null);
  const loading = ref(false);
  const error = ref(null);

  const isLoggedIn = computed(() => !!token.value);

  async function login(email, password) {
    loading.value = true;
    error.value = null;
    try {
      await new Promise(r => setTimeout(r, 500));
      user.value = { id: 1, name: 'An', email, role: 'admin' };
      token.value = `fake-token-${Date.now()}`;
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
  }

  return { user, token, loading, error, isLoggedIn, login, logout };
}, {
  persist: {
    paths: ['user', 'token'],   // skip loading/error
  },
});
```

### `src/stores/preferences.js` — Theme/language

```javascript
export const usePreferencesStore = defineStore('preferences', () => {
  const theme = ref('light');           // 'light' | 'dark' | 'auto'
  const language = ref('vi');
  const sidebarCollapsed = ref(false);
  const notifications = ref({
    email: true,
    push: false,
    sms: false,
  });

  function setTheme(t) { theme.value = t; }
  function setLanguage(l) { language.value = l; }
  function toggleSidebar() { sidebarCollapsed.value = !sidebarCollapsed.value; }

  return { theme, language, sidebarCollapsed, notifications,
           setTheme, setLanguage, toggleSidebar };
}, {
  persist: true,   // persist all
});
```

### `src/stores/recent.js` — Recently viewed (sessionStorage)

```javascript
export const useRecentStore = defineStore('recent', () => {
  const items = ref([]);
  const MAX = 10;

  function add(item) {
    items.value = items.value.filter(i => i.id !== item.id);
    items.value.unshift(item);
    if (items.value.length > MAX) items.value.length = MAX;
  }

  function clear() { items.value = []; }

  return { items, add, clear };
}, {
  persist: {
    storage: sessionStorage,   // mất khi đóng tab
  },
});
```

### `src/stores/wizard.js` — Multi-step form draft

```javascript
export const useWizardStore = defineStore('wizard', () => {
  const step = ref(1);
  const formData = ref({
    // Step 1
    email: '',
    password: '',
    // Step 2
    fullName: '',
    phone: '',
    // Step 3
    bio: '',
  });

  function next() {
    if (step.value < 3) step.value++;
  }

  function prev() {
    if (step.value > 1) step.value--;
  }

  function reset() {
    step.value = 1;
    formData.value = { email: '', password: '', fullName: '', phone: '', bio: '' };
  }

  return { step, formData, next, prev, reset };
}, {
  persist: {
    storage: sessionStorage,
  },
});
```

### `src/components/PersistDemo.vue`

```vue
<script setup>
import { storeToRefs } from 'pinia';
import { usePreferencesStore } from '@/stores/preferences';
import { useCartStore } from '@/stores/cart';
import { useRecentStore } from '@/stores/recent';

const prefs = usePreferencesStore();
const cart = useCartStore();
const recent = useRecentStore();

const { theme, language, sidebarCollapsed } = storeToRefs(prefs);
const { items: cartItems, subtotal } = storeToRefs(cart);
const { items: recentItems } = storeToRefs(recent);

const products = [
  { id: 1, name: 'Sản phẩm 1', price: 100_000 },
  { id: 2, name: 'Sản phẩm 2', price: 200_000 },
  { id: 3, name: 'Sản phẩm 3', price: 150_000 },
];

function viewProduct(p) {
  recent.add(p);
}
</script>

<template>
  <main>
    <h1>Persist State Demo</h1>
    <p>👉 Thay đổi state bất kỳ, F5 reload → state vẫn giữ!</p>

    <section>
      <h2>1. Preferences (localStorage)</h2>
      <label>
        Theme:
        <select v-model="theme">
          <option>light</option>
          <option>dark</option>
          <option>auto</option>
        </select>
      </label>

      <label>
        Language:
        <select v-model="language">
          <option value="vi">Tiếng Việt</option>
          <option value="en">English</option>
        </select>
      </label>

      <label>
        <input type="checkbox" v-model="sidebarCollapsed" />
        Sidebar collapsed
      </label>

      <p>Current: {{ theme }} / {{ language }} / sidebar {{ sidebarCollapsed ? 'collapsed' : 'open' }}</p>
    </section>

    <section>
      <h2>2. Cart (localStorage, selective paths)</h2>
      <div class="products">
        <article v-for="p in products" :key="p.id" class="product">
          <h3>{{ p.name }}</h3>
          <p>{{ p.price.toLocaleString() }}đ</p>
          <button @click="cart.addItem(p)">+ Add</button>
          <button @click="viewProduct(p)">👁 View</button>
        </article>
      </div>
      <p>Cart: {{ cartItems.length }} loại, subtotal: {{ subtotal.toLocaleString() }}đ</p>
      <button @click="cart.clear()">Clear cart</button>
    </section>

    <section>
      <h2>3. Recently viewed (sessionStorage)</h2>
      <p>Đóng tab → mất. Reload tab → giữ.</p>
      <ul>
        <li v-for="r in recentItems" :key="r.id">{{ r.name }}</li>
      </ul>
      <p v-if="recentItems.length === 0"><em>Chưa xem sản phẩm nào.</em></p>
    </section>

    <section>
      <h2>Storage Inspector</h2>
      <p>Mở DevTools → tab Application → Local/Session Storage để xem giá trị đã lưu.</p>
    </section>
  </main>
</template>

<style scoped>
section { padding: 16px; margin: 12px 0; background: #f9fafb; border-radius: 8px; }
h2 { color: #2563eb; margin-top: 0; }
label { display: block; margin: 8px 0; }
.products { display: flex; gap: 12px; flex-wrap: wrap; }
.product { padding: 12px; background: white; border: 1px solid #e5e7eb; border-radius: 4px; min-width: 180px; }
button { padding: 6px 12px; margin: 4px; cursor: pointer; }
</style>
```

Test:
1. Đổi theme = "dark" → F5 → vẫn là "dark".
2. Add 2 items vào cart → F5 → cart còn nguyên.
3. View 3 products → tab "Recently viewed" có 3 → F5 → vẫn còn (session) → đóng tab → mất.

Mở DevTools → Application → Local Storage → thấy keys: `shop-cart`, `preferences`, `auth`.

## Thực hành

### Bài 1 — Warm-up: Theme persist (~10 phút)

Tạo `usePreferencesStore` chỉ chứa `theme` ref. Persist. Verify F5 giữ theme.

Bonus: thêm `watchEffect` áp `data-theme` attribute lên `<html>` để CSS đổi.

### Bài 2 — Bài chính: Auth + Cart persist với security (~40 phút)

Yêu cầu:

1. `useAuthStore`:
   - State: user, token, refreshToken, expiresAt.
   - Persist: chỉ `user` (KHÔNG persist token nếu BE chuẩn dùng httpOnly cookie).
   - Hoặc persist user + token (chấp nhận tradeoff).
2. `useCartStore`:
   - State: items, couponCode, loading, error.
   - Persist: items + couponCode (skip loading/error).
3. `useFiltersStore`:
   - State: searchQuery, category, sortBy, pageSize.
   - Persist với sessionStorage (mỗi tab session riêng).

Verify:
- Login → F5 → vẫn login.
- Add items → F5 → cart giữ.
- Filter products → F5 → filter giữ. Đóng tab → mở lại → filter reset.

### Bài 3 — Thử thách: Multi-tab sync (optional)

Tạo `useCounterStore` đơn giản:

```javascript
export const useCounterStore = defineStore('counter', () => {
  const count = ref(0);
  function inc() { count.value++; }
  return { count, inc };
}, { persist: true });
```

Trong `App.vue`, sync giữa tabs:

```javascript
import { useCounterStore } from '@/stores/counter';

const counter = useCounterStore();

window.addEventListener('storage', (e) => {
  if (e.key === 'counter' && e.newValue) {
    const newState = JSON.parse(e.newValue);
    counter.$patch(newState);
  }
});
```

Test:
1. Mở 2 tab cùng app.
2. Tab 1: click +.
3. Tab 2: count tự update đồng bộ.

Bonus: dùng `BroadcastChannel` thay vì `storage` event.

## Tự kiểm tra

- [ ] Tôi cài và setup `pinia-plugin-persistedstate`.
- [ ] Tôi enable persist với `persist: true` cho store.
- [ ] Tôi dùng `paths` để selective persist.
- [ ] Tôi phân biệt khi nào localStorage vs sessionStorage.
- [ ] Tôi tránh persist `loading`, `error` state.
- [ ] Tôi hiểu rủi ro persist auth token.
- [ ] Tôi có thể sync state giữa tabs khi cần.

## Tham khảo

- pinia-plugin-persistedstate: <https://prazdevs.github.io/pinia-plugin-persistedstate/>
- Web Storage API: <https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API>
- BroadcastChannel: <https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel>

---

⬅ [Bài 3: Store modular](./03-store-modular.md) &nbsp;|&nbsp; ➡ [Bài 5: Pinia vs provide/inject](./05-pinia-vs-provide-inject.md)
