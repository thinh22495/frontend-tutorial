# Giai đoạn 9 - Bài 5: Pinia vs provide/inject — Khi nào dùng gì

## Mục tiêu

Bài cuối GĐ9 — quyết định pattern state phù hợp. Sau bài bạn sẽ:

- Hiểu rõ **scope của data** trong app.
- Có bảng quyết định chính xác giữa: local state, props, provide/inject, composable, Pinia.
- Pattern chuẩn cho mỗi tình huống thực tế.
- Tránh **over-engineering** với Pinia khi không cần.
- Tránh **under-engineering** với props drilling.
- Build app với mix nhiều pattern hợp lý.

## Lý thuyết

### 1. 5 cấp độ state trong Vue app

```
┌─────────────────────────────────────────────────────────┐
│ Cấp 5: Pinia store (global toàn app)                    │
│        - User, cart, theme, notifications              │
├─────────────────────────────────────────────────────────┤
│ Cấp 4: Composable shared (module-level state)          │
│        - Đơn giản hơn Pinia, không DevTools             │
├─────────────────────────────────────────────────────────┤
│ Cấp 3: provide/inject (subtree)                        │
│        - Form context, modal context, layout context    │
├─────────────────────────────────────────────────────────┤
│ Cấp 2: props/emit (parent-child)                       │
│        - Component communication trực tiếp              │
├─────────────────────────────────────────────────────────┤
│ Cấp 1: Local ref (state riêng 1 component)             │
│        - UI state: toggle modal, tab active, input      │
└─────────────────────────────────────────────────────────┘
```

**Quy tắc**: dùng cấp **thấp nhất** vẫn đủ cho nhu cầu. Đừng leo lên cấp 5 nếu cấp 2 đủ.

### 2. Bảng quyết định

| Tình huống | Pattern |
|---|---|
| Toggle dropdown của 1 menu | Cấp 1 — `ref` local |
| Form input (chưa submit) | Cấp 1 — `ref` local |
| List + selected item index | Cấp 1 — `ref` local |
| Counter trên page | Cấp 1 — `ref` local |
| Modal show/hide từ button trong page | Cấp 2 — props/emit |
| Tab active của TabContainer | Cấp 2 — props/emit (v-model) |
| Validation context của form lớn | Cấp 3 — provide/inject |
| Theme cho 1 dashboard riêng | Cấp 3 — provide/inject |
| Layout context (sidebar collapsed) | Cấp 3 — provide/inject |
| Helper composable (useMouse, useFetch) | Cấp 4 — composable |
| Window size, online status | Cấp 4 — composable shared |
| Current user (auth) | **Cấp 5 — Pinia** |
| Shopping cart | **Cấp 5 — Pinia** |
| Notifications/toasts | **Cấp 5 — Pinia** |
| App-wide settings (theme persist) | **Cấp 5 — Pinia** |
| Cache data từ API (users, products) | **Cấp 5 — Pinia** |

### 3. Quy tắc nhận biết cần Pinia

Hỏi 3 câu:

1. **State này có cần share giữa các component KHÔNG liên quan trực tiếp không?**
   - Có → Cấp 4 hoặc 5.

2. **Có cần persist qua reload không?**
   - Có → Pinia + persist plugin tốt hơn.

3. **Có nhiều action phức tạp (async, cross-store) không?**
   - Có → Pinia store sạch hơn.

3 câu **YES** → Pinia chắc chắn.
1-2 câu YES → cân nhắc composable shared.
Không YES nào → đừng dùng Pinia.

### 4. Anti-pattern: Lạm dụng Pinia

```javascript
// ❌ Over-engineering
export const useModalStore = defineStore('modal', () => {
  const isOpen = ref(false);
  function open() { isOpen.value = true; }
  function close() { isOpen.value = false; }
  return { isOpen, open, close };
});
```

Modal toggle là UI state cục bộ → dùng `ref` local trong parent component.

```javascript
// ❌ Quá chi tiết
export const useButtonStateStore = defineStore('button-state', () => {
  const isHovering = ref(false);   // ?!
  return { isHovering };
});
```

CSS `:hover` hoặc local ref đủ.

```javascript
// ❌ State của 1 form
export const useFormStore = defineStore('contact-form', () => {
  const name = ref('');
  const email = ref('');
  // ...
});
```

Form chưa submit chỉ là UI state. Dùng local ref + useForm composable (GĐ7 Bài 7).

### 5. Anti-pattern: Tránh Pinia bằng prop drilling

```vue
<!-- ❌ Cấp 1 → 5 truyền user qua mỗi cấp -->
<App :user="user">
  <Layout :user="user">
    <Header :user="user">
      <UserMenu :user="user">
        <UserAvatar :user="user" />
      </UserMenu>
    </Header>
  </Layout>
</App>
```

`user` là state global rõ ràng. Dùng Pinia thay vì truyền 5 cấp.

### 6. Pattern chuẩn cho từng case

#### Case 1: Single component state

```vue
<!-- Counter.vue -->
<script setup>
const count = ref(0);
</script>

<template>
  <button @click="count++">{{ count }}</button>
</template>
```

Local state. Không vượt bug.

#### Case 2: Parent-child communication

```vue
<!-- TodoList.vue (parent) -->
<TodoItem
  v-for="todo in todos"
  :key="todo.id"
  :todo="todo"
  @toggle="handleToggle"
  @delete="handleDelete"
/>
```

Props down, events up.

#### Case 3: Form context

```vue
<!-- FormContainer.vue -->
<script setup>
import { reactive, provide } from 'vue';
const formData = reactive({ /* ... */ });
const errors = reactive({});
provide('form', { formData, errors });
</script>
```

```vue
<!-- FormField.vue (deep child) -->
<script setup>
const { formData, errors } = inject('form');
</script>
```

Subtree context.

#### Case 4: Composable for app-wide

```javascript
// useOnlineStatus.js
const online = ref(navigator.onLine);
window.addEventListener('online', () => online.value = true);
window.addEventListener('offline', () => online.value = false);

export function useOnlineStatus() {
  return { online };
}
```

```vue
<script setup>
const { online } = useOnlineStatus();
</script>

<template>
  <p v-if="!online">⚠ Offline</p>
</template>
```

#### Case 5: Pinia for business state

```javascript
// stores/auth.js
export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const isLoggedIn = computed(() => !!user.value);
  async function login(...) { /* ... */ }
  return { user, isLoggedIn, login };
});
```

Global, persistent, complex.

### 7. Mix patterns trong cùng app

App thực tế dùng **cả 5 cấp**:

```
App.vue
├── Pinia (auth, cart, theme)         ← Cấp 5
├── useWindowSize (composable)         ← Cấp 4
├── DefaultLayout
│   ├── provide('layout')              ← Cấp 3
│   ├── Header
│   │   ├── UserMenu (inject auth from Pinia) ← Cấp 5
│   │   └── ThemeToggle (inject theme Pinia)
│   ├── Sidebar (props from layout)    ← Cấp 2
│   └── <RouterView />
│       └── HomeView
│           ├── ref local: showWelcome  ← Cấp 1
│           ├── HeroSection (props)
│           └── ProductGrid
│               └── ProductCard (props + emit add-to-cart Pinia)
```

Mỗi pattern dùng đúng chỗ → code sạch, dễ maintain.

### 8. Khi convert giữa patterns

#### Local → Pinia (khi state cần share)

```vue
<!-- Trước -->
<script setup>
const cart = ref([]);
function addItem(p) { cart.value.push(p); }
</script>
```

```vue
<!-- Sau -->
<script setup>
import { useCartStore } from '@/stores/cart';
const cart = useCartStore();
// Component dùng cart.items, cart.addItem
</script>
```

Refactor: tách logic ra store, component chỉ binding UI.

#### Pinia → Composable (khi không cần global)

```javascript
// Trước
export const useFormDraftStore = defineStore('draft', () => {
  const data = ref({});
  return { data };
});
```

```javascript
// Sau (chỉ dùng 1 component)
export function useFormDraft() {
  const data = ref({});
  return { data };
}
```

Đơn giản hóa.

### 9. Performance considerations

**Pinia overhead**: rất nhỏ. Pinia chỉ là wrap quanh `reactive()`. ~1KB lib.

Khi nào Pinia chậm?
- Quá nhiều subscriber → DevTools chậm (chỉ dev mode).
- State quá lớn (1000+ items array) → reactive overhead.

Tip: dùng `shallowRef` cho large data nếu chỉ replace toàn bộ:

```javascript
const products = shallowRef([]);   // không track nested

function loadProducts() {
  products.value = await fetchProducts();   // OK, trigger update
}

products.value[0].name = 'X';   // KHÔNG trigger - shallow!
```

### 10. So sánh với Redux/Zustand (React)

| Vue | React equivalent |
|---|---|
| Local ref | useState |
| Composable | Custom hook |
| Provide/Inject | Context |
| Pinia | Redux / Zustand / Jotai |

Pinia gần **Zustand** (đơn giản, modular) hơn Redux (boilerplate). Đa số dev React 2026 dùng Zustand → Pinia tự nhiên cho dev React chuyển sang Vue.

## Mô tả & Giải thích

### Câu hỏi quan trọng: "State này có business value độc lập không?"

- ✅ User identity → business state → Pinia.
- ✅ Cart → business → Pinia.
- ❌ Dropdown open/closed → UI noise → local.
- ❌ Form chưa submit → tạm thời → local.
- ❌ Selected tab → UI → local hoặc URL.

### Pattern: URL is source of truth

Trước khi dùng Pinia cho filter/pagination, cân nhắc **đặt vào URL query** (GĐ8 Bài 2):

```javascript
// ❌ Pinia store
const useFilterStore = defineStore('filter', () => {
  const category = ref('');
  const page = ref(1);
  return { category, page };
});

// ✅ URL query
// /products?cat=tech&page=2
const category = computed(() => route.query.cat ?? '');
const page = computed(() => Number(route.query.page) || 1);
```

Lợi ích URL:
- Share URL → người khác mở thấy same state.
- Bookmark / browser back.
- Không cần persist.

### Quy tắc: 1 source of truth

State không được tồn tại **ở 2 nơi**:

```javascript
// ❌ Double source of truth
const userStore = useUserStore();
const myUserCopy = ref({ ...userStore.user });   // copy → có thể out-of-sync
```

Đọc trực tiếp `userStore.user` thay vì copy.

### Khi nào split store?

App lớn → split:

```
Trước: useShopStore (cart + orders + checkout + ...)
Sau:
  useCartStore
  useOrdersStore
  useCheckoutStore
```

Mỗi store < 300 dòng. Vượt → tách.

### Khi nào unified store?

App rất nhỏ → gộp:

```javascript
// 1 store cho toàn app prototype
export const useAppStore = defineStore('app', () => {
  const user = ref(null);
  const todos = ref([]);
  const theme = ref('light');
  // ...
});
```

App < 10 component, < 5 state → OK.

## Code mẫu — App mix nhiều pattern

Project minh hoạ dùng đủ 5 cấp.

### Pinia stores (Cấp 5)

```javascript
// stores/auth.js
export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const isLoggedIn = computed(() => !!user.value);
  function login(u) { user.value = u; }
  function logout() { user.value = null; }
  return { user, isLoggedIn, login, logout };
}, { persist: true });

// stores/cart.js
export const useCartStore = defineStore('cart', () => {
  const items = ref([]);
  const total = computed(() => items.value.reduce((s, i) => s + i.price * i.qty, 0));
  function addItem(p) { items.value.push({ ...p, qty: 1 }); }
  return { items, total, addItem };
}, { persist: true });

// stores/notifications.js (đã làm Bài 3)
```

### Composable shared (Cấp 4)

```javascript
// composables/useOnlineStatus.js
import { ref } from 'vue';

const online = ref(typeof navigator !== 'undefined' ? navigator.onLine : true);

if (typeof window !== 'undefined') {
  window.addEventListener('online', () => online.value = true);
  window.addEventListener('offline', () => online.value = false);
}

export function useOnlineStatus() {
  return { online };
}
```

### Provide/Inject (Cấp 3)

```vue
<!-- DefaultLayout.vue -->
<script setup>
import { ref, provide, readonly } from 'vue';

const sidebarCollapsed = ref(false);

provide('layout', {
  sidebarCollapsed: readonly(sidebarCollapsed),
  toggleSidebar: () => sidebarCollapsed.value = !sidebarCollapsed.value,
});
</script>

<template>
  <div class="layout">
    <Sidebar />
    <main><RouterView /></main>
  </div>
</template>
```

```vue
<!-- Sidebar.vue -->
<script setup>
import { inject } from 'vue';
const { sidebarCollapsed, toggleSidebar } = inject('layout');
</script>

<template>
  <aside :class="{ collapsed: sidebarCollapsed }">
    <button @click="toggleSidebar">☰</button>
    <!-- ... -->
  </aside>
</template>
```

### Props/emit (Cấp 2)

```vue
<!-- ProductCard.vue -->
<script setup>
defineProps({ product: Object });
const emit = defineEmits(['add-to-cart']);
</script>

<template>
  <article>
    <h3>{{ product.name }}</h3>
    <button @click="emit('add-to-cart', product)">+ Add</button>
  </article>
</template>
```

```vue
<!-- ProductList.vue -->
<script setup>
import { useCartStore } from '@/stores/cart';
const cart = useCartStore();
</script>

<template>
  <ProductCard
    v-for="p in products"
    :key="p.id"
    :product="p"
    @add-to-cart="cart.addItem"
  />
</template>
```

### Local state (Cấp 1)

```vue
<!-- ProductFilters.vue -->
<script setup>
import { ref, computed } from 'vue';

defineProps({ products: Array });
const emit = defineEmits(['filter']);

const searchInput = ref('');       // local
const showAdvanced = ref(false);    // local
</script>

<template>
  <div>
    <input v-model="searchInput" placeholder="Tìm..." />
    <button @click="showAdvanced = !showAdvanced">
      {{ showAdvanced ? 'Hide' : 'Show' }} advanced filters
    </button>
    <!-- showAdvanced chỉ dùng cục bộ -->
  </div>
</template>
```

### App.vue tổng hợp

```vue
<script setup>
import { storeToRefs } from 'pinia';
import { useAuthStore } from '@/stores/auth';
import { useCartStore } from '@/stores/cart';
import { useOnlineStatus } from '@/composables/useOnlineStatus';

const auth = useAuthStore();
const cart = useCartStore();
const { online } = useOnlineStatus();
const { user, isLoggedIn } = storeToRefs(auth);
const { items: cartItems, total } = storeToRefs(cart);
</script>

<template>
  <header>
    <strong>🚀 Shop</strong>

    <!-- Cấp 4: composable -->
    <span v-if="!online" class="offline-badge">⚠ Offline</span>

    <!-- Cấp 5: Pinia auth -->
    <span v-if="isLoggedIn">Hi, {{ user.name }}</span>

    <!-- Cấp 5: Pinia cart -->
    <span>🛒 {{ cartItems.length }} ({{ total.toLocaleString() }}đ)</span>
  </header>

  <DefaultLayout>     <!-- Cấp 3: provide layout context -->
    <RouterView />
  </DefaultLayout>

  <NotificationContainer />   <!-- Cấp 5: Pinia notifications -->
</template>
```

Mỗi state ở đúng cấp. Component đọc qua API phù hợp. Code tự document.

## Thực hành

### Bài 1 — Warm-up: Đánh giá state hiện tại (~15 phút)

Mở project Vue của bạn. List tất cả `ref()`, `reactive()` trong các component và store. Phân loại theo 5 cấp.

Câu hỏi:
1. Có state nào ở cấp sai không? (vd: cấp 5 nhưng chỉ component cần → nên cấp 1).
2. Có prop drilling > 3 cấp không? → cân nhắc cấp 3-5.
3. Có 2 nơi giữ cùng data không? → đảm bảo 1 source of truth.

### Bài 2 — Bài chính: Refactor scattered state (~40 phút)

Tình huống: bạn có 1 app với code "messy":

```vue
<!-- App.vue -->
<script setup>
const user = ref(null);
const cart = ref([]);
const theme = ref('light');
const sidebarOpen = ref(true);

provide('user', user);
provide('cart', cart);
provide('theme', theme);
provide('sidebarOpen', sidebarOpen);
</script>

<template>
  <Header :user="user" :cart="cart" />
  <Sidebar :open="sidebarOpen" />
  <main><RouterView /></main>
</template>
```

Mỗi component con `inject` từ App. Khó maintain, conflict pattern.

**Refactor**:

1. `user`, `cart`, `theme` → Pinia stores với persist.
2. `sidebarOpen` → provide/inject (subtree only).
3. Tách `useWindowSize` composable nếu cần size check.
4. Component đọc Pinia trực tiếp, không qua inject.

So sánh `App.vue` trước và sau:

```vue
<!-- Sau -->
<script setup>
import { ref, provide } from 'vue';

const sidebarOpen = ref(true);
provide('sidebarOpen', sidebarOpen);
</script>

<template>
  <Header />
  <Sidebar />
  <RouterView />
</template>
```

Sạch hơn nhiều. Component tự lấy state từ store/inject.

### Bài 3 — Thử thách: Memory leak test (optional)

Tạo `useCounterShared` composable level state. Mount/unmount component 100 lần:

```vue
<template>
  <button @click="show = !show">Toggle</button>
  <Counter v-if="show" />
</template>
```

Mở DevTools Memory tab → take heap snapshot → toggle 100 lần → take snapshot lại. Kiểm tra leak.

Pinia store cũng test tương tự — verify không leak khi component dùng store mount/unmount.

## Tự kiểm tra

- [ ] Tôi nắm 5 cấp state và biết khi nào dùng cấp nào.
- [ ] Tôi không lạm dụng Pinia cho UI state đơn giản.
- [ ] Tôi không prop drilling > 3 cấp.
- [ ] Tôi tránh 2 source of truth.
- [ ] Tôi biết khi nào URL > Pinia (filter, page).
- [ ] Tôi mix nhiều pattern trong cùng app phù hợp.

## Kết thúc Giai đoạn 9 🎉

Bạn vừa hoàn thành **state management** — phần thường gây stress nhất khi học framework FE. Giờ bạn có:

- **Pinia** đầy đủ: stores, getters, actions, modular.
- **Persist** state qua reload.
- **Quyết định** chính xác giữa local/props/inject/composable/Pinia.

→ App Vue của bạn có thể scale lên kích thước **enterprise**. Combined với GĐ8 (Router) → đã đủ infrastructure cho mọi loại app.

**Bước kế** — [Giai đoạn 10: API & Project tổng hợp](../10-giao-tiep-api-va-project-tong-hop/). 6 bài cuối — kết nối .NET API thật với axios, JWT auth, và build project **Blog App** hoàn chỉnh.

## Tham khảo

- Pinia State Management Patterns: <https://pinia.vuejs.org/cookbook/>
- When NOT to use Pinia: <https://pinia.vuejs.org/introduction.html#What-is-a-Store->
- Vue.js Guide — Reusability: <https://vuejs.org/guide/reusability/composables.html>

---

⬅ [Bài 4: Persist state](./04-persist-state-localstorage.md) &nbsp;|&nbsp; ➡ [Giai đoạn 10 — API & Project tổng hợp](../10-giao-tiep-api-va-project-tong-hop/01-axios-vs-fetch-setup-base.md)
