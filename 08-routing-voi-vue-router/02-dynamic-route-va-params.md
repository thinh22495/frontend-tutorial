# Giai đoạn 8 - Bài 2: Dynamic Route và Params

## Mục tiêu

Sau bài này bạn sẽ:

- Sử dụng **dynamic segment** `:param` trong route path.
- Đọc params bằng `useRoute()`.
- **React khi params đổi** với watch (component không re-mount khi route đổi cùng path pattern).
- Sử dụng **route props** — clean hơn dùng `useRoute()`.
- Sử dụng **query string** cho filter/sort/pagination.
- Hiểu **multiple params** và **optional params**.
- Hiểu **params type matching** với regex.
- Pattern: list page → detail page với route param.

## Lý thuyết

### 1. Dynamic Segment — `:param`

Khi có **nhiều page cùng pattern** (user 1, user 2, user 3...), không thể tạo route riêng cho từng cái:

```javascript
// ❌ Không khả thi
{ path: '/users/1', component: User1View }
{ path: '/users/2', component: User2View }
// ... vô tận
```

Dùng dynamic segment:

```javascript
{ path: '/users/:id', name: 'user', component: UserView }
```

URL `/users/42` → match → `route.params.id === '42'`.

### 2. Đọc params

```vue
<!-- UserView.vue -->
<script setup>
import { useRoute } from 'vue-router';
import { onMounted, ref } from 'vue';

const route = useRoute();
const user = ref(null);

onMounted(async () => {
  user.value = await fetchUser(route.params.id);
});
</script>

<template>
  <h1>User #{{ route.params.id }}</h1>
  <p v-if="user">{{ user.name }} - {{ user.email }}</p>
</template>
```

**Lưu ý**: `params.id` luôn là **string** dù URL là `/users/42`. Nếu cần number → `Number(route.params.id)`.

### 3. React khi params đổi — Component KHÔNG re-mount

Vấn đề:

```
Navigate /users/1 → fetch user 1 → render
Navigate /users/2 → cùng component → KHÔNG re-mount → KHÔNG fetch user 2
```

Vue Router **reuse component** khi route name giống nhau. `onMounted` chỉ chạy 1 lần.

**Cách fix #1: watch params**

```vue
<script setup>
import { useRoute } from 'vue-router';
import { watch, ref, onMounted } from 'vue';

const route = useRoute();
const user = ref(null);

async function loadUser(id) {
  user.value = await fetchUser(id);
}

onMounted(() => loadUser(route.params.id));
watch(() => route.params.id, (id) => loadUser(id));
</script>
```

**Cách fix #2: `watch + immediate: true`** (gọn hơn)

```vue
<script setup>
import { useRoute } from 'vue-router';
import { watch, ref } from 'vue';

const route = useRoute();
const user = ref(null);

watch(
  () => route.params.id,
  async (id) => {
    user.value = await fetchUser(id);
  },
  { immediate: true }
);
</script>
```

**Cách fix #3: Force re-mount với `:key`**

```vue
<!-- App.vue -->
<RouterView :key="$route.fullPath" />
```

Mọi navigate → component unmount + mount. Đơn giản nhưng mất hiệu năng (re-create chart, scroll position…).

→ **Khuyến nghị Cách 2** cho hầu hết case.

### 4. Route Props — Clean code

Thay vì `useRoute().params.id`, route có thể truyền params làm prop:

```javascript
// router/index.js
const routes = [
  {
    path: '/users/:id',
    name: 'user',
    component: UserView,
    props: true,                  // ← truyền params làm props
  },
];
```

```vue
<!-- UserView.vue - bây giờ id là prop -->
<script setup>
import { watch, ref } from 'vue';

const props = defineProps({ id: String });

const user = ref(null);

watch(
  () => props.id,
  async (id) => {
    user.value = await fetchUser(id);
  },
  { immediate: true }
);
</script>

<template>
  <h1>User #{{ id }}</h1>
</template>
```

Component không cần biết về `useRoute`. **Dễ test** vì chỉ phụ thuộc prop.

#### Props variants

```javascript
// Pass params as props
{ path: '/users/:id', component: User, props: true }

// Static props (route + custom data)
{ path: '/promo', component: PromoView, props: { campaign: 'spring2026' } }

// Function - flexible
{
  path: '/search',
  component: SearchView,
  props: (route) => ({
    query: route.query.q || '',
    page: Number(route.query.page) || 1,
  }),
}
```

Function form rất tiện cho query string → prop conversion.

### 5. Multiple Params

```javascript
{ path: '/users/:userId/posts/:postId', component: PostView }
```

URL `/users/42/posts/7`:

```javascript
route.params.userId   // '42'
route.params.postId   // '7'
```

### 6. Optional Params

Thêm `?` sau param:

```javascript
{ path: '/products/:category?', component: ProductsView }
```

URL `/products` → `params.category === undefined`.
URL `/products/tech` → `params.category === 'tech'`.

### 7. Param Patterns (Regex)

Limit param theo regex:

```javascript
{ path: '/users/:id(\\d+)', component: User }
// Chỉ match số: /users/42 OK, /users/abc → không match (404)

{ path: '/version/:v(latest|stable|\\d+\\.\\d+)', component: Version }
// Match 'latest', 'stable', '1.2', '3.4'
```

Hữu ích phân biệt route:

```javascript
const routes = [
  { path: '/users/:id(\\d+)', component: UserById },     // /users/42
  { path: '/users/:username', component: UserByUsername }, // /users/john
];
```

### 8. Query String

Query không phải param (không cần khai báo trong path):

```
URL: /search?q=vue&page=2&sort=date
```

```vue
<script setup>
import { useRoute } from 'vue-router';
const route = useRoute();

console.log(route.query.q);     // 'vue'
console.log(route.query.page);  // '2'
console.log(route.query.sort);  // 'date'
</script>
```

Set query khi navigate:

```javascript
router.push({ path: '/search', query: { q: 'vue', page: 2 } });

// Hoặc giữ route hiện tại, chỉ update query
router.push({ query: { ...route.query, page: 3 } });
```

### 9. Params vs Query — Khi nào cái nào?

| | Params | Query |
|---|---|---|
| Cú pháp | `/users/:id` → `/users/42` | `/search?q=vue` |
| Trong path | ✅ | ❌ |
| Tùy chọn | Không (required, trừ khi `?`) | Có (`?q=x` hay không) |
| Khi nào dùng | Identify **resource** | Filter/sort/page |
| Encode | URL-encode tự động | URL-encode tự động |

Ví dụ:

```
/users/42                          ← params (resource)
/users?role=admin&sort=name         ← query (filter)
/users/42?tab=orders                ← cả 2 (resource + state)
```

### 10. URL encoding

```javascript
router.push({ path: '/search', query: { q: 'vue 3 & router' } });
// → /search?q=vue%203%20%26%20router
```

Vue Router tự encode/decode. Bạn không phải lo.

## Mô tả & Giải thích

### Pattern: List → Detail

```vue
<!-- UsersListView.vue -->
<script setup>
import { ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';

const router = useRouter();
const users = ref([]);

onMounted(async () => {
  users.value = await fetchUsers();
});

function viewUser(id) {
  router.push({ name: 'user-detail', params: { id } });
}
</script>

<template>
  <div>
    <h1>Users</h1>
    <ul>
      <li v-for="u in users" :key="u.id">
        <RouterLink :to="{ name: 'user-detail', params: { id: u.id } }">
          {{ u.name }}
        </RouterLink>
        <!-- Hoặc programmatic: -->
        <button @click="viewUser(u.id)">View</button>
      </li>
    </ul>
  </div>
</template>
```

```vue
<!-- UserDetailView.vue -->
<script setup>
import { ref, watch } from 'vue';
import { useRouter } from 'vue-router';

const props = defineProps({ id: String });
const router = useRouter();

const user = ref(null);
const loading = ref(false);
const error = ref(null);

watch(() => props.id, async (id) => {
  loading.value = true;
  error.value = null;
  try {
    user.value = await fetchUser(id);
  } catch (e) {
    error.value = e.message;
  } finally {
    loading.value = false;
  }
}, { immediate: true });
</script>

<template>
  <div>
    <button @click="router.back()">← Back</button>
    <p v-if="loading">Loading...</p>
    <p v-else-if="error" class="error">{{ error }}</p>
    <article v-else-if="user">
      <h1>{{ user.name }}</h1>
      <p>{{ user.email }}</p>
    </article>
  </div>
</template>
```

Đây là pattern bạn sẽ viết **rất nhiều** lần.

### Pattern: Filter qua query

```vue
<!-- ProductsListView.vue -->
<script setup>
import { computed, watch } from 'vue';
import { useRoute, useRouter } from 'vue-router';

const route = useRoute();
const router = useRouter();

// Đọc query với default
const search = computed(() => route.query.q ?? '');
const category = computed(() => route.query.cat ?? '');
const page = computed(() => Number(route.query.page) || 1);
const sortBy = computed(() => route.query.sort ?? 'newest');

const products = ref([]);

// Watch query → fetch
watch([search, category, page, sortBy], async () => {
  products.value = await fetchProducts({
    search: search.value,
    category: category.value,
    page: page.value,
    sortBy: sortBy.value,
  });
}, { immediate: true });

function updateQuery(updates) {
  router.push({
    query: { ...route.query, ...updates, page: 1 },  // reset page khi đổi filter khác
  });
}

function setSearch(v) { updateQuery({ q: v || undefined }); }
function setCategory(c) { updateQuery({ cat: c || undefined }); }
function setSort(s) { updateQuery({ sort: s || undefined }); }
function setPage(p) { router.push({ query: { ...route.query, page: p } }); }
</script>

<template>
  <input :value="search" @input="setSearch($event.target.value)" />
  <select :value="category" @change="setCategory($event.target.value)">...</select>
  <select :value="sortBy" @change="setSort($event.target.value)">...</select>

  <div v-for="p in products" :key="p.id">...</div>

  <button @click="setPage(page - 1)">Prev</button>
  <span>Page {{ page }}</span>
  <button @click="setPage(page + 1)">Next</button>
</template>
```

Lợi ích query-driven:
- URL shareable: copy URL `/products?cat=tech&page=3` → người khác mở thấy cùng state.
- Browser back/forward giữ filter.
- Browser bookmark filter state.

Pattern này gọi là **URL is source of truth**.

### Reactive Params Destructure — Cẩn thận

```javascript
// ❌ Mất reactivity
const { id } = useRoute().params;

// ✅ Giữ qua route
const route = useRoute();
console.log(route.params.id);   // luôn cập nhật

// ✅ Hoặc dùng route props
defineProps({ id: String });
```

`useRoute()` trả về **reactive object**. Destructure thông thường mất reactivity → luôn truy cập qua `route.xxx`.

### So sánh với Razor / Blazor

```razor
@page "/users/{id:int}"

@code {
    [Parameter] public int Id { get; set; }
}
```

```javascript
// vue-router
{ path: '/users/:id(\\d+)', component: User, props: true }

// User.vue
defineProps({ id: String });   // string, manual convert
const userId = computed(() => Number(props.id));
```

Blazor có type constraint `{id:int}` tự convert. Vue Router cần manual. Cú pháp gần như tương đồng.

## Code mẫu

### `src/router/index.js`

```javascript
import { createRouter, createWebHistory } from 'vue-router';

import HomeView from '@/views/HomeView.vue';
import UsersListView from '@/views/UsersListView.vue';
import UserDetailView from '@/views/UserDetailView.vue';
import ProductsView from '@/views/ProductsView.vue';
import NotFoundView from '@/views/NotFoundView.vue';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', name: 'home', component: HomeView },

    // List + Detail
    { path: '/users', name: 'users', component: UsersListView },
    {
      path: '/users/:id(\\d+)',     // chỉ match số
      name: 'user-detail',
      component: UserDetailView,
      props: true,                    // pass params as props
    },

    // Products with query
    {
      path: '/products',
      name: 'products',
      component: ProductsView,
      props: (route) => ({
        category: route.query.cat || '',
        page: Number(route.query.page) || 1,
        search: route.query.q || '',
      }),
    },

    { path: '/:pathMatch(.*)*', name: 'not-found', component: NotFoundView },
  ],
  scrollBehavior() { return { top: 0 }; },
});

export default router;
```

### `src/data/users.js` (mock data)

```javascript
const users = Array.from({ length: 20 }, (_, i) => ({
  id: i + 1,
  name: `User ${i + 1}`,
  email: `user${i + 1}@vhec.vn`,
  avatar: `https://i.pravatar.cc/100?img=${i + 1}`,
  role: i % 3 === 0 ? 'admin' : 'user',
  bio: `Bio của user số ${i + 1}.`,
}));

export async function fetchUsers() {
  await new Promise(r => setTimeout(r, 300));
  return users;
}

export async function fetchUser(id) {
  await new Promise(r => setTimeout(r, 400));
  const user = users.find(u => u.id === Number(id));
  if (!user) throw new Error(`User ${id} không tồn tại`);
  return user;
}
```

### `src/views/UsersListView.vue`

```vue
<script setup>
import { ref, onMounted } from 'vue';
import { fetchUsers } from '@/data/users';

const users = ref([]);
const loading = ref(true);

onMounted(async () => {
  users.value = await fetchUsers();
  loading.value = false;
});
</script>

<template>
  <main>
    <h1>👥 Users ({{ users.length }})</h1>

    <p v-if="loading">Loading...</p>

    <ul v-else class="user-list">
      <li v-for="u in users" :key="u.id">
        <RouterLink
          :to="{ name: 'user-detail', params: { id: u.id } }"
          class="user-card"
        >
          <img :src="u.avatar" :alt="u.name" />
          <div>
            <h3>{{ u.name }}</h3>
            <small>{{ u.email }}</small>
          </div>
          <span :class="['badge', u.role]">{{ u.role }}</span>
        </RouterLink>
      </li>
    </ul>
  </main>
</template>

<style scoped>
.user-list { list-style: none; padding: 0; display: grid; gap: 12px; }
.user-card {
  display: flex; align-items: center; gap: 12px; padding: 12px;
  background: white; border: 1px solid #e5e7eb; border-radius: 8px;
  text-decoration: none; color: inherit; transition: 0.2s;
}
.user-card:hover { border-color: #2563eb; transform: translateY(-2px); }
.user-card img { width: 48px; height: 48px; border-radius: 50%; }
.user-card h3 { margin: 0; }
.user-card small { color: #6b7280; }
.badge { margin-left: auto; padding: 2px 10px; border-radius: 12px; font-size: 12px; }
.badge.admin { background: #fef3c7; color: #92400e; }
.badge.user { background: #dbeafe; color: #1e40af; }
</style>
```

### `src/views/UserDetailView.vue`

```vue
<script setup>
import { ref, watch } from 'vue';
import { useRouter } from 'vue-router';
import { fetchUser } from '@/data/users';

const props = defineProps({ id: String });
const router = useRouter();

const user = ref(null);
const loading = ref(false);
const error = ref(null);

watch(() => props.id, async (id) => {
  loading.value = true;
  error.value = null;
  user.value = null;
  try {
    user.value = await fetchUser(id);
  } catch (e) {
    error.value = e.message;
  } finally {
    loading.value = false;
  }
}, { immediate: true });

function goBack() {
  router.back();
}

function next() {
  router.push({ name: 'user-detail', params: { id: Number(props.id) + 1 } });
}

function prev() {
  router.push({ name: 'user-detail', params: { id: Number(props.id) - 1 } });
}
</script>

<template>
  <main>
    <button @click="goBack">← Back</button>

    <p v-if="loading">Loading...</p>
    <p v-else-if="error" class="error">❌ {{ error }}</p>

    <article v-else-if="user" class="profile">
      <img :src="user.avatar" :alt="user.name" />
      <h1>{{ user.name }}</h1>
      <p class="role">{{ user.role }}</p>
      <p class="email">{{ user.email }}</p>
      <p>{{ user.bio }}</p>

      <nav class="prev-next">
        <button @click="prev" :disabled="Number(id) <= 1">← Previous user</button>
        <span>User {{ id }}</span>
        <button @click="next">Next user →</button>
      </nav>
    </article>
  </main>
</template>

<style scoped>
main { max-width: 600px; margin: 0 auto; padding: 24px; }
.profile { text-align: center; padding: 24px; background: white; border: 1px solid #e5e7eb; border-radius: 8px; }
.profile img { width: 120px; height: 120px; border-radius: 50%; }
.role { display: inline-block; padding: 4px 12px; background: #dbeafe; border-radius: 12px; font-size: 12px; }
.email { color: #6b7280; }
.prev-next { display: flex; justify-content: space-between; align-items: center; margin-top: 24px; padding-top: 16px; border-top: 1px solid #e5e7eb; }
button { padding: 8px 16px; cursor: pointer; }
.error { color: #ef4444; }
</style>
```

### `src/views/ProductsView.vue` (query-driven)

```vue
<script setup>
import { ref, watch } from 'vue';
import { useRouter, useRoute } from 'vue-router';

const props = defineProps({
  category: String,
  page: Number,
  search: String,
});

const router = useRouter();
const route = useRoute();
const products = ref([]);

async function fetchProducts({ category, page, search }) {
  await new Promise(r => setTimeout(r, 200));
  // mock
  let all = Array.from({ length: 30 }, (_, i) => ({
    id: i + 1,
    name: `Product ${i + 1}`,
    category: ['tech', 'fashion', 'book'][i % 3],
    price: (i + 1) * 100_000,
  }));
  if (category) all = all.filter(p => p.category === category);
  if (search) all = all.filter(p => p.name.toLowerCase().includes(search.toLowerCase()));
  return {
    items: all.slice((page - 1) * 10, page * 10),
    total: all.length,
  };
}

const total = ref(0);
const pages = computed(() => Math.ceil(total.value / 10));

watch(() => [props.category, props.page, props.search], async () => {
  const result = await fetchProducts(props);
  products.value = result.items;
  total.value = result.total;
}, { immediate: true });

function update(query) {
  router.push({ query: { ...route.query, ...query, page: 1 } });
}

function setPage(p) {
  router.push({ query: { ...route.query, page: p } });
}
</script>

<script>
import { computed } from 'vue';
</script>

<template>
  <main>
    <h1>🛒 Products</h1>

    <div class="filters">
      <input
        :value="search"
        @input="update({ q: $event.target.value || undefined })"
        placeholder="Tìm..."
      />
      <select
        :value="category"
        @change="update({ cat: $event.target.value || undefined })"
      >
        <option value="">Tất cả</option>
        <option value="tech">Tech</option>
        <option value="fashion">Fashion</option>
        <option value="book">Book</option>
      </select>
    </div>

    <p>{{ total }} sản phẩm</p>

    <ul>
      <li v-for="p in products" :key="p.id">
        {{ p.name }} - {{ p.category }} - {{ p.price.toLocaleString() }}đ
      </li>
    </ul>

    <div class="pagination">
      <button @click="setPage(page - 1)" :disabled="page <= 1">← Prev</button>
      <span>{{ page }} / {{ pages || 1 }}</span>
      <button @click="setPage(page + 1)" :disabled="page >= pages">Next →</button>
    </div>

    <p><small>URL hiện tại: {{ route.fullPath }}</small></p>
  </main>
</template>

<style scoped>
.filters { display: flex; gap: 8px; margin: 16px 0; }
input, select { padding: 6px; }
.pagination { display: flex; gap: 12px; align-items: center; margin-top: 16px; }
button { padding: 6px 12px; }
</style>
```

Mở `/users` → click 1 user → URL `/users/3` → Detail. Click "Next user →" → URL `/users/4` → data update tự (nhờ watch). Mở `/products?cat=tech&page=2` trực tiếp → state khôi phục từ URL.

## Thực hành

### Bài 1 — Warm-up: Posts list + detail (~25 phút)

Tạo:

```javascript
const posts = [
  { id: 1, slug: 'hello-vue', title: 'Hello Vue', body: '...' },
  { id: 2, slug: 'router-tips', title: 'Router Tips', body: '...' },
  // ...5 posts
];
```

Routes:
- `/blog` — PostsListView (list 5 posts).
- `/blog/:slug` — PostDetailView (detail).

Yêu cầu:
- Detail dùng `props: true`.
- Detail có button "← Back", "← Previous post", "Next post →".
- Watch params changes để fetch khi navigate prev/next.

### Bài 2 — Bài chính: Mini search app (~40 phút)

Tạo search page với URL-driven state:

`/search?q=vue&category=video&duration=short&page=2`

**Yêu cầu**:

1. Route `/search` với props function convert query.

2. UI:
   - Input search.
   - Select category.
   - Select duration (any/short/medium/long).
   - Sort dropdown.
   - Pagination.

3. Khi user thay đổi bất kỳ filter → update URL → re-fetch.

4. F5 reload trang → state khôi phục từ URL.

5. Browser back/forward giữ filter state.

6. Có nút "Clear filters" → `router.push({ name: 'search' })` (xóa hết query).

7. Hiển thị URL hiện tại ở footer cho debug.

### Bài 3 — Thử thách: Tab system với route (optional)

User profile có 3 tab: Posts, Followers, Following.

```
/users/42           → /users/42/posts (redirect default)
/users/42/posts     → tab Posts
/users/42/followers → tab Followers
/users/42/following → tab Following
```

URL phản ánh tab → bookmarkable + shareable.

(Bài 3 GĐ8 - Nested route sẽ làm pattern này dễ hơn.)

## Tự kiểm tra

- [ ] Tôi viết được route với dynamic segment `:param`.
- [ ] Tôi đọc params bằng `useRoute().params` hoặc qua `props: true`.
- [ ] Tôi watch params changes để re-fetch khi cùng component.
- [ ] Tôi dùng `props: true` để clean component code.
- [ ] Tôi dùng query string cho filter/sort/page.
- [ ] Tôi navigate với `router.push({ name, params, query })`.
- [ ] Tôi hiểu khi nào params vs query.

## Tham khảo

- Dynamic Route Matching: <https://router.vuejs.org/guide/essentials/dynamic-matching.html>
- Passing Props to Route: <https://router.vuejs.org/guide/essentials/passing-props.html>
- Programmatic Navigation: <https://router.vuejs.org/guide/essentials/navigation.html>

---

⬅ [Bài 1: Cài Vue Router](./01-cai-dat-vue-router.md) &nbsp;|&nbsp; ➡ [Bài 3: Nested route và layout](./03-nested-route-va-layout.md)
