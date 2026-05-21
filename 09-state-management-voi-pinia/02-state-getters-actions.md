# Giai đoạn 9 - Bài 2: state, getters, actions chuyên sâu

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu 3 thành phần chính của store: **state**, **getters**, **actions**.
- Sử dụng **`$patch`** để batch nhiều state update.
- Sử dụng **`$reset()`** để reset store về initial.
- Sử dụng **`$subscribe`** để listen state changes.
- Sử dụng **`$onAction`** để listen action calls (analytics, debug).
- Hiểu async actions với loading/error patterns.
- Build store `useCartStore` đầy đủ với getter phức tạp.

## Lý thuyết

### 1. State — Dữ liệu chính

Trong Setup Store, **state = `ref` hoặc `reactive`**:

```javascript
export const useCartStore = defineStore('cart', () => {
  // Primitive
  const total = ref(0);

  // Object
  const settings = ref({ currency: 'VND', tax: 0.1 });

  // Array
  const items = ref([]);

  // reactive (cũng OK)
  const filters = reactive({ category: '', priceRange: [0, Infinity] });

  return { total, settings, items, filters };
});
```

Khóa này khuyến nghị dùng `ref` thay vì `reactive` để consistent (đã giải thích GĐ6 Bài 5).

### 2. Getters — Computed cho store

**Getter = computed** dựa vào state:

```javascript
export const useCartStore = defineStore('cart', () => {
  const items = ref([]);
  const taxRate = ref(0.1);

  // Getters
  const totalItems = computed(() =>
    items.value.reduce((s, i) => s + i.qty, 0)
  );

  const subtotal = computed(() =>
    items.value.reduce((s, i) => s + i.price * i.qty, 0)
  );

  const tax = computed(() => subtotal.value * taxRate.value);

  const total = computed(() => subtotal.value + tax.value);

  const isEmpty = computed(() => items.value.length === 0);

  return { items, taxRate, totalItems, subtotal, tax, total, isEmpty };
});
```

Getter có cache như computed thường. Multi-getter dùng nhau OK.

#### Getter với tham số (workaround)

`computed` không nhận tham số. Workaround: return function:

```javascript
const getItemById = computed(() => (id) =>
  items.value.find(i => i.id === id)
);

// Usage:
cart.getItemById(42);   // call như function
```

Trade-off: mất cache (gọi lại mỗi lần).

### 3. Actions — Sửa state

**Action = function** thường, có thể async:

```javascript
export const useCartStore = defineStore('cart', () => {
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

  function updateQty(id, qty) {
    const item = items.value.find(i => i.id === id);
    if (!item) return;
    if (qty <= 0) {
      removeItem(id);
    } else {
      item.qty = qty;
    }
  }

  function clear() {
    items.value = [];
  }

  // Async action
  async function checkout(paymentInfo) {
    if (items.value.length === 0) throw new Error('Cart trống');

    const response = await api.checkout({
      items: items.value,
      payment: paymentInfo,
    });

    clear();   // clear sau khi thanh toán thành công
    return response.orderId;
  }

  return { items, addItem, removeItem, updateQty, clear, checkout };
});
```

Action có thể:
- Sync hoặc async.
- Gọi action khác trong store (`removeItem` từ `updateQty`).
- Trả về value (Promise nếu async).

### 4. `$patch` — Batch update

Update nhiều state cùng lúc:

```javascript
const store = useUserStore();

// ❌ Nhiều mutation (mỗi cái 1 update)
store.user.name = 'New Name';
store.user.email = 'new@email.com';
store.user.role = 'admin';

// ✅ $patch - 1 mutation
store.$patch({
  user: {
    name: 'New Name',
    email: 'new@email.com',
    role: 'admin',
  },
});

// ✅ $patch với function (cho logic phức tạp)
store.$patch((state) => {
  state.items.push(newItem);
  state.total += newItem.price;
  state.history.push({ type: 'add', timestamp: Date.now() });
});
```

Lợi ích:
- DevTools log 1 lần thay vì nhiều.
- Performance nhẹ hơn nếu update nhiều state.

### 5. `$reset()` — Reset state

```javascript
const store = useCartStore();
store.$reset();   // về initial state
```

⚠️ **Lưu ý quan trọng**: `$reset()` chỉ hoạt động với **Options Store**. Với **Setup Store**, phải tự code:

```javascript
export const useCartStore = defineStore('cart', () => {
  const items = ref([]);
  const taxRate = ref(0.1);

  function $reset() {
    items.value = [];
    taxRate.value = 0.1;
  }

  return { items, taxRate, $reset };
});
```

### 6. `$subscribe` — Listen state changes

```javascript
const cart = useCartStore();

cart.$subscribe((mutation, state) => {
  console.log('Cart đổi:', mutation.type, state.items);
  // Save localStorage
  localStorage.setItem('cart', JSON.stringify(state.items));
});
```

`mutation` object:
- `type`: 'direct' (mutate) hoặc 'patch object' / 'patch function'.
- `storeId`: 'cart'.
- `events`: chi tiết changes.

Hữu ích cho:
- Persistence (save localStorage).
- Analytics (track state changes).
- Sync với BE.

### 7. `$onAction` — Listen action calls

```javascript
cart.$onAction(({ name, store, args, after, onError }) => {
  console.log(`Action ${name} called with`, args);

  after((result) => {
    console.log(`Action ${name} returned`, result);
  });

  onError((err) => {
    console.error(`Action ${name} failed:`, err);
  });
});
```

Cực hữu ích cho:
- Logging hành vi user.
- Error tracking (Sentry, LogRocket).
- Undo/redo system.

### 8. Pattern: Async action với loading/error

```javascript
export const useUsersStore = defineStore('users', () => {
  const list = ref([]);
  const loading = ref(false);
  const error = ref(null);

  async function fetchUsers() {
    loading.value = true;
    error.value = null;
    try {
      const response = await fetch('/api/users');
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      list.value = await response.json();
    } catch (e) {
      error.value = e.message;
    } finally {
      loading.value = false;
    }
  }

  async function deleteUser(id) {
    const response = await fetch(`/api/users/${id}`, { method: 'DELETE' });
    if (!response.ok) throw new Error('Xóa thất bại');
    list.value = list.value.filter(u => u.id !== id);
  }

  return { list, loading, error, fetchUsers, deleteUser };
});
```

Sử dụng:

```vue
<script setup>
import { storeToRefs } from 'pinia';
import { useUsersStore } from '@/stores/users';

const store = useUsersStore();
const { list, loading, error } = storeToRefs(store);

// Auto fetch khi component mount
store.fetchUsers();
</script>

<template>
  <p v-if="loading">Loading...</p>
  <p v-else-if="error">{{ error }}</p>
  <ul v-else>
    <li v-for="u in list" :key="u.id">
      {{ u.name }}
      <button @click="store.deleteUser(u.id)">Delete</button>
    </li>
  </ul>
</template>
```

### 9. Pattern: Optimistic update

Update UI **trước** khi response, rollback nếu fail:

```javascript
async function toggleLike(postId) {
  const post = list.value.find(p => p.id === postId);
  if (!post) return;

  // 1. Optimistic update
  const oldLiked = post.liked;
  const oldLikes = post.likes;
  post.liked = !post.liked;
  post.likes += post.liked ? 1 : -1;

  try {
    // 2. Call API
    await api.toggleLike(postId);
  } catch (e) {
    // 3. Rollback
    post.liked = oldLiked;
    post.likes = oldLikes;
    throw e;
  }
}
```

UI feel instant. Failure rate thấp → trade-off chấp nhận được.

### 10. Cache pattern

Cache để tránh fetch lại:

```javascript
export const useUsersStore = defineStore('users', () => {
  const list = ref([]);
  const lastFetched = ref(null);

  const CACHE_TTL = 60 * 1000;   // 1 phút

  async function fetchUsers(force = false) {
    const isFresh = lastFetched.value &&
      Date.now() - lastFetched.value < CACHE_TTL;

    if (isFresh && !force) {
      return list.value;   // return cached
    }

    const response = await fetch('/api/users');
    list.value = await response.json();
    lastFetched.value = Date.now();
    return list.value;
  }

  return { list, fetchUsers };
});
```

Lần đầu component cần data → fetch. Lần 2 trong 1 phút → return cached.

## Mô tả & Giải thích

### Action vs Method trong component

Đặt logic ở action hay method?

**Action** khi:
- Sửa state global.
- Logic dùng từ nhiều component.
- Cần test riêng.

**Method (trong component)** khi:
- Chỉ tương tác UI (toggle modal, scroll).
- Logic specific cho component đó.

### Async action — best practices

```javascript
async function saveItem(data) {
  // ❌ Quên try/catch
  await api.save(data);

  // ✅ Có error handling
  loading.value = true;
  error.value = null;
  try {
    const result = await api.save(data);
    list.value.push(result);
    return result;
  } catch (e) {
    error.value = e.message;
    throw e;   // re-throw để component biết
  } finally {
    loading.value = false;
  }
}
```

Pattern này lặp lại nhiều → tạo composable helper:

```javascript
// composables/useAsyncAction.js
export function useAsyncAction(fn) {
  const loading = ref(false);
  const error = ref(null);

  async function execute(...args) {
    loading.value = true;
    error.value = null;
    try {
      return await fn(...args);
    } catch (e) {
      error.value = e.message;
      throw e;
    } finally {
      loading.value = false;
    }
  }

  return { execute, loading, error };
}
```

### Khi nào dùng `$patch` vs direct mutation?

```javascript
// 1-2 state đổi → direct (đơn giản)
store.count++;
store.name = 'New';

// 3+ state cùng đổi liên quan → $patch
store.$patch({
  user: { name: 'X' },
  loading: false,
  lastUpdated: Date.now(),
});
```

### So sánh với .NET DI Service

```csharp
// .NET Service
public class CartService
{
    private List<CartItem> _items = new();
    public IReadOnlyList<CartItem> Items => _items;

    public decimal Subtotal => _items.Sum(i => i.Price * i.Qty);
    public decimal Total => Subtotal * 1.1m;

    public void AddItem(Product p) { /* ... */ }
    public async Task CheckoutAsync() { /* ... */ }
}

// Component
@inject CartService Cart

<p>Total: @Cart.Total</p>
<button @onclick="() => Cart.AddItem(p)">Add</button>
```

```javascript
// Pinia store
export const useCartStore = defineStore('cart', () => {
  const items = ref([]);
  const subtotal = computed(() => items.value.reduce(...));
  const total = computed(() => subtotal.value * 1.1);

  function addItem(p) { /* ... */ }
  async function checkout() { /* ... */ }

  return { items, subtotal, total, addItem, checkout };
});
```

Cùng pattern OOP. Pinia auto-reactive — Blazor cần `StateHasChanged()` ở 1 số case.

## Code mẫu

### `src/stores/cart.js` — Đầy đủ

```javascript
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';

export const useCartStore = defineStore('cart', () => {
  // ===== State =====
  const items = ref([]);
  const taxRate = ref(0.1);
  const discountCode = ref('');
  const loading = ref(false);
  const error = ref(null);

  // ===== Getters =====
  const totalItems = computed(() =>
    items.value.reduce((s, i) => s + i.qty, 0)
  );

  const subtotal = computed(() =>
    items.value.reduce((s, i) => s + i.price * i.qty, 0)
  );

  const discount = computed(() => {
    if (discountCode.value === 'SALE10') return subtotal.value * 0.1;
    if (discountCode.value === 'SALE20') return subtotal.value * 0.2;
    return 0;
  });

  const tax = computed(() =>
    (subtotal.value - discount.value) * taxRate.value
  );

  const total = computed(() =>
    subtotal.value - discount.value + tax.value
  );

  const isEmpty = computed(() => items.value.length === 0);

  const getItemById = computed(() => (id) =>
    items.value.find(i => i.id === id)
  );

  // ===== Actions =====
  function addItem(product) {
    const existing = getItemById.value(product.id);
    if (existing) {
      existing.qty++;
    } else {
      items.value.push({ ...product, qty: 1 });
    }
  }

  function removeItem(id) {
    items.value = items.value.filter(i => i.id !== id);
  }

  function updateQty(id, qty) {
    const item = getItemById.value(id);
    if (!item) return;
    if (qty <= 0) {
      removeItem(id);
    } else {
      item.qty = qty;
    }
  }

  function increment(id) {
    const item = getItemById.value(id);
    if (item) item.qty++;
  }

  function decrement(id) {
    const item = getItemById.value(id);
    if (!item) return;
    if (item.qty <= 1) {
      removeItem(id);
    } else {
      item.qty--;
    }
  }

  function clear() {
    items.value = [];
    discountCode.value = '';
  }

  function applyCoupon(code) {
    discountCode.value = code.toUpperCase();
  }

  function $reset() {
    items.value = [];
    taxRate.value = 0.1;
    discountCode.value = '';
    error.value = null;
  }

  // Async action - simulate checkout
  async function checkout(paymentInfo) {
    if (isEmpty.value) {
      throw new Error('Giỏ hàng trống');
    }

    loading.value = true;
    error.value = null;

    try {
      await new Promise(r => setTimeout(r, 1500));

      // Simulate fail randomly 10%
      if (Math.random() < 0.1) throw new Error('Payment declined');

      const order = {
        id: Date.now(),
        items: [...items.value],
        total: total.value,
        payment: paymentInfo,
      };

      clear();
      return order;
    } catch (e) {
      error.value = e.message;
      throw e;
    } finally {
      loading.value = false;
    }
  }

  return {
    // State
    items, taxRate, discountCode, loading, error,

    // Getters
    totalItems, subtotal, discount, tax, total, isEmpty, getItemById,

    // Actions
    addItem, removeItem, updateQty, increment, decrement,
    clear, applyCoupon, checkout, $reset,
  };
});
```

### `src/views/ShopView.vue`

```vue
<script setup>
import { ref } from 'vue';
import { storeToRefs } from 'pinia';
import { useCartStore } from '@/stores/cart';

const products = ref([
  { id: 1, name: 'Laptop Dell', price: 25_000_000, image: 'https://picsum.photos/seed/laptop/120' },
  { id: 2, name: 'iPhone 15', price: 22_000_000, image: 'https://picsum.photos/seed/iphone/120' },
  { id: 3, name: 'AirPods', price: 4_500_000, image: 'https://picsum.photos/seed/airpods/120' },
  { id: 4, name: 'MacBook M3', price: 32_000_000, image: 'https://picsum.photos/seed/macbook/120' },
]);

const cart = useCartStore();
const { totalItems, subtotal, discount, tax, total, items, loading, error, isEmpty } = storeToRefs(cart);

const couponInput = ref('');

function applyCoupon() {
  cart.applyCoupon(couponInput.value);
  couponInput.value = '';
}

async function handleCheckout() {
  try {
    const order = await cart.checkout({ method: 'credit-card' });
    alert(`Đặt hàng thành công! Order #${order.id}\nTotal: ${order.total.toLocaleString('vi-VN')}đ`);
  } catch {
    // error đã hiện qua store
  }
}
</script>

<template>
  <main class="shop">
    <section class="products">
      <h2>🛒 Sản phẩm</h2>
      <article v-for="p in products" :key="p.id" class="product">
        <img :src="p.image" :alt="p.name" />
        <div>
          <h3>{{ p.name }}</h3>
          <p>{{ p.price.toLocaleString('vi-VN') }}đ</p>
        </div>
        <button @click="cart.addItem(p)">+ Thêm</button>
      </article>
    </section>

    <aside class="cart">
      <h2>🛍 Giỏ hàng ({{ totalItems }})</h2>

      <div v-if="isEmpty" class="empty">Giỏ trống</div>

      <ul v-else>
        <li v-for="item in items" :key="item.id" class="cart-item">
          <strong>{{ item.name }}</strong>
          <p>{{ item.price.toLocaleString() }}đ × {{ item.qty }} = {{ (item.price * item.qty).toLocaleString() }}đ</p>
          <div class="qty">
            <button @click="cart.decrement(item.id)">-</button>
            <span>{{ item.qty }}</span>
            <button @click="cart.increment(item.id)">+</button>
            <button @click="cart.removeItem(item.id)" class="del">×</button>
          </div>
        </li>
      </ul>

      <div v-if="!isEmpty" class="summary">
        <div class="coupon">
          <input v-model="couponInput" placeholder="Mã giảm giá (SALE10/SALE20)" />
          <button @click="applyCoupon">Apply</button>
        </div>

        <p>Subtotal: <strong>{{ subtotal.toLocaleString() }}đ</strong></p>
        <p v-if="discount > 0" class="discount">
          Discount: <strong>-{{ discount.toLocaleString() }}đ</strong>
        </p>
        <p>Tax (10%): <strong>{{ tax.toLocaleString() }}đ</strong></p>
        <p class="total">Total: <strong>{{ total.toLocaleString() }}đ</strong></p>

        <p v-if="error" class="error">{{ error }}</p>

        <button class="checkout" :disabled="loading" @click="handleCheckout">
          {{ loading ? 'Processing...' : '💳 Checkout' }}
        </button>
        <button class="clear" @click="cart.$reset()">Reset cart</button>
      </div>
    </aside>
  </main>
</template>

<style scoped>
.shop { display: grid; grid-template-columns: 1fr 360px; gap: 24px; padding: 24px; max-width: 1100px; margin: 0 auto; }
.products { display: flex; flex-direction: column; gap: 12px; }
.product {
  display: grid; grid-template-columns: 80px 1fr auto; gap: 12px; align-items: center;
  padding: 12px; background: white; border: 1px solid #e5e7eb; border-radius: 8px;
}
.product img { width: 80px; height: 80px; border-radius: 4px; }
.product h3 { margin: 0 0 4px; }
.product p { margin: 0; color: #ef4444; font-weight: bold; }

.cart { background: #f9fafb; padding: 16px; border-radius: 8px; height: fit-content; position: sticky; top: 20px; }
.empty { color: #9ca3af; text-align: center; padding: 24px; }
.cart-item { background: white; padding: 8px; margin: 8px 0; border-radius: 4px; }
.qty { display: flex; gap: 4px; align-items: center; margin-top: 4px; }
.qty button { width: 28px; height: 28px; padding: 0; }
.qty .del { margin-left: auto; background: #ef4444; color: white; border: none; }

.summary { border-top: 1px solid #e5e7eb; padding-top: 12px; margin-top: 12px; }
.summary p { margin: 4px 0; display: flex; justify-content: space-between; }
.summary .total { font-size: 1.2rem; padding-top: 8px; border-top: 1px solid #e5e7eb; margin-top: 8px; }
.discount { color: #16a34a; }
.coupon { display: flex; gap: 4px; margin-bottom: 12px; }
.coupon input { flex: 1; padding: 6px; border: 1px solid #ccc; border-radius: 4px; }
.error { color: #ef4444; }
.checkout {
  width: 100%; padding: 12px; background: #16a34a; color: white;
  border: none; border-radius: 4px; cursor: pointer; font-weight: bold;
}
.clear { width: 100%; padding: 6px; background: none; border: 1px solid #ccc; border-radius: 4px; margin-top: 8px; cursor: pointer; }
</style>
```

Test:
- Add nhiều sản phẩm.
- Apply "SALE10" → discount hiện.
- Click "+/-" → qty update, total auto recalc.
- Checkout → loading → alert success.
- Mở DevTools Pinia → time-travel mutations.

## Thực hành

### Bài 1 — Warm-up: `$subscribe` để log mutations (~10 phút)

Trong component dùng cart store:

```javascript
import { useCartStore } from '@/stores/cart';

const cart = useCartStore();

cart.$subscribe((mutation, state) => {
  console.log('🛒 Cart mutated:', mutation.type, 'items:', state.items.length);
});

cart.$onAction(({ name, args, after }) => {
  console.log(`📞 Action: ${name}(${args.map(a => JSON.stringify(a)).join(', ')})`);
  after(() => console.log(`✅ Action ${name} done`));
});
```

Thử các thao tác cart → xem console log.

### Bài 2 — Bài chính: Posts Store với pagination + cache (~40 phút)

Tạo `src/stores/posts.js`:

```javascript
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';

export const usePostsStore = defineStore('posts', () => {
  // State
  const items = ref([]);
  const currentPage = ref(1);
  const pageSize = ref(10);
  const totalPosts = ref(0);
  const loading = ref(false);
  const error = ref(null);

  // Cache by id
  const detailCache = ref({});
  const lastFetched = ref(null);

  // Getters
  const totalPages = computed(() => Math.ceil(totalPosts.value / pageSize.value));
  const hasNext = computed(() => currentPage.value < totalPages.value);
  const hasPrev = computed(() => currentPage.value > 1);
  const isCacheFresh = computed(() =>
    lastFetched.value && Date.now() - lastFetched.value < 60_000
  );

  // Actions
  async function fetchPage(page = 1, force = false) {
    if (page === currentPage.value && items.value.length && isCacheFresh.value && !force) {
      return;
    }
    loading.value = true;
    error.value = null;
    try {
      const response = await fetch(
        `https://jsonplaceholder.typicode.com/posts?_page=${page}&_limit=${pageSize.value}`
      );
      totalPosts.value = Number(response.headers.get('x-total-count')) || 100;
      items.value = await response.json();
      currentPage.value = page;
      lastFetched.value = Date.now();
    } catch (e) {
      error.value = e.message;
    } finally {
      loading.value = false;
    }
  }

  async function fetchDetail(id) {
    if (detailCache.value[id]) return detailCache.value[id];

    const response = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`);
    const post = await response.json();
    detailCache.value[id] = post;
    return post;
  }

  function nextPage() {
    if (hasNext.value) fetchPage(currentPage.value + 1);
  }

  function prevPage() {
    if (hasPrev.value) fetchPage(currentPage.value - 1);
  }

  function goToPage(p) {
    if (p >= 1 && p <= totalPages.value) fetchPage(p);
  }

  function invalidateCache() {
    items.value = [];
    detailCache.value = {};
    lastFetched.value = null;
  }

  return {
    items, currentPage, pageSize, totalPosts, loading, error,
    totalPages, hasNext, hasPrev,
    fetchPage, fetchDetail, nextPage, prevPage, goToPage, invalidateCache,
  };
});
```

Tạo `PostsListView.vue` dùng store:

```vue
<script setup>
import { onMounted } from 'vue';
import { storeToRefs } from 'pinia';
import { usePostsStore } from '@/stores/posts';

const store = usePostsStore();
const { items, currentPage, totalPages, loading, error, hasPrev, hasNext } = storeToRefs(store);

onMounted(() => store.fetchPage(1));
</script>

<template>
  <main>
    <h1>Posts</h1>
    <p v-if="loading">Loading...</p>
    <p v-else-if="error">{{ error }}</p>

    <article v-for="post in items" :key="post.id">
      <h3>
        <RouterLink :to="`/posts/${post.id}`">{{ post.title }}</RouterLink>
      </h3>
      <p>{{ post.body.slice(0, 80) }}...</p>
    </article>

    <nav>
      <button @click="store.prevPage()" :disabled="!hasPrev">← Prev</button>
      <span>Page {{ currentPage }} / {{ totalPages }}</span>
      <button @click="store.nextPage()" :disabled="!hasNext">Next →</button>
    </nav>
  </main>
</template>
```

Test:
- Load posts → list render.
- Click Next → fetch page 2.
- Click Prev → fetch page 1, **không re-fetch** vì cache fresh.

### Bài 3 — Thử thách: Undo/Redo (optional)

Build store có undo/redo:

```javascript
export const useEditorStore = defineStore('editor', () => {
  const content = ref('');
  const history = ref([]);
  const historyIndex = ref(-1);

  function setContent(newContent) {
    // Cắt forward history khi insert mới
    history.value = history.value.slice(0, historyIndex.value + 1);
    history.value.push(newContent);
    historyIndex.value++;
    content.value = newContent;
  }

  function undo() {
    if (historyIndex.value > 0) {
      historyIndex.value--;
      content.value = history.value[historyIndex.value];
    }
  }

  function redo() {
    if (historyIndex.value < history.value.length - 1) {
      historyIndex.value++;
      content.value = history.value[historyIndex.value];
    }
  }

  const canUndo = computed(() => historyIndex.value > 0);
  const canRedo = computed(() => historyIndex.value < history.value.length - 1);

  return { content, setContent, undo, redo, canUndo, canRedo };
});
```

Bonus: dùng `$onAction` để track mọi thay đổi → log analytics.

## Tự kiểm tra

- [ ] Tôi định nghĩa state, getters, actions trong Setup Store.
- [ ] Tôi dùng `$patch` cho batch update.
- [ ] Tôi viết async action với try/catch + loading.
- [ ] Tôi dùng `$subscribe` để persist hoặc log.
- [ ] Tôi dùng `$onAction` để track action calls.
- [ ] Tôi viết `$reset` thủ công cho Setup Store.
- [ ] Tôi implement cache pattern trong store.

## Tham khảo

- State: <https://pinia.vuejs.org/core-concepts/state.html>
- Getters: <https://pinia.vuejs.org/core-concepts/getters.html>
- Actions: <https://pinia.vuejs.org/core-concepts/actions.html>
- Subscribing: <https://pinia.vuejs.org/core-concepts/state.html#Subscribing-to-the-state>

---

⬅ [Bài 1: Vì sao Pinia](./01-vi-sao-can-pinia.md) &nbsp;|&nbsp; ➡ [Bài 3: Store modular](./03-store-modular.md)
