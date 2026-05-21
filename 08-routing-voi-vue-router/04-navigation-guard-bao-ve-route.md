# Giai đoạn 8 - Bài 4: Navigation Guards và Bảo vệ Route

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **navigation guards** — interceptor trước khi route đổi.
- Sử dụng **`router.beforeEach`** cho global guard.
- Sử dụng **per-route guard** (`beforeEnter`) và **component guard** (`onBeforeRouteLeave`, `onBeforeRouteUpdate`).
- Implement **authentication guard** — chặn unauth user vào trang protected.
- Implement **permission guard** — admin only routes.
- Sử dụng **`meta`** field để mark route requirements.
- Pattern "leave confirmation" — cảnh báo khi user rời form chưa save.
- So sánh với **`[Authorize]`** của ASP.NET.

## Lý thuyết

### 1. Navigation Guards là gì?

Khi user navigate (click link, gọi `router.push`, F5 reload), Vue Router gọi **guard functions** trước/sau navigation. Bạn có thể:

- **Chặn** navigation.
- **Redirect** sang route khác.
- **Run side effect** (log, analytics).

3 loại guards:

| Loại | Vị trí | Khi nào dùng |
|---|---|---|
| **Global** | Router level (`router.beforeEach`) | Auth check, analytics, page title |
| **Per-route** | Route definition (`beforeEnter`) | Logic cho specific route |
| **Component** | Trong `<script setup>` | Cảnh báo unsaved changes |

### 2. Global guard — `router.beforeEach`

```javascript
// src/router/index.js
const router = createRouter({ ... });

router.beforeEach((to, from) => {
  console.log(`Navigate from ${from.path} to ${to.path}`);
  // Return false → cancel
  // Return path/route object → redirect
  // Return undefined/true → proceed
});

export default router;
```

3 cách return:

```javascript
router.beforeEach((to, from) => {
  // 1. Allow
  return true;        // hoặc không return gì

  // 2. Cancel
  return false;

  // 3. Redirect
  return '/login';
  return { name: 'login' };
  return { name: 'login', query: { redirect: to.fullPath } };
});
```

#### Async guard

Guard có thể là **async function**:

```javascript
router.beforeEach(async (to, from) => {
  const user = await getCurrentUser();
  if (!user) return { name: 'login' };
});
```

Navigation chờ guard resolve. Cẩn thận guard quá chậm → UX kém.

### 3. Pattern: Authentication Guard

```javascript
// router/index.js
import { useAuthStore } from '@/stores/auth';

router.beforeEach((to, from) => {
  const auth = useAuthStore();

  // Route yêu cầu login
  if (to.meta.requiresAuth && !auth.isLoggedIn) {
    return {
      name: 'login',
      query: { redirect: to.fullPath },   // lưu lại đường dẫn để redirect sau login
    };
  }

  // Đã login mà vào /login → redirect home
  if (to.name === 'login' && auth.isLoggedIn) {
    return { name: 'home' };
  }
});
```

Route config với `meta`:

```javascript
const routes = [
  { path: '/', component: HomeView },
  { path: '/login', name: 'login', component: LoginView },
  {
    path: '/dashboard',
    component: DashboardView,
    meta: { requiresAuth: true },          // ← gắn flag
  },
  {
    path: '/admin',
    component: AdminView,
    meta: { requiresAuth: true, role: 'admin' },
  },
];
```

`meta` là object tùy ý attach vào route — guard đọc để quyết định.

### 4. Pattern: Role-based authorization

```javascript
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

```javascript
const routes = [
  {
    path: '/admin/users',
    component: AdminUsers,
    meta: { requiresAuth: true, role: 'admin' },
  },
];
```

User không phải admin → redirect "Forbidden" page.

### 5. Login flow với redirect

```vue
<!-- LoginView.vue -->
<script setup>
import { useRouter, useRoute } from 'vue-router';
import { useAuthStore } from '@/stores/auth';

const router = useRouter();
const route = useRoute();
const auth = useAuthStore();

async function handleLogin(credentials) {
  await auth.login(credentials);

  // Redirect về trang user đã định đi, hoặc home
  const redirectPath = route.query.redirect || '/';
  router.replace(redirectPath);
  //     ↑ replace KHÔNG add /login vào history
}
</script>
```

User flow:
1. User vào `/dashboard` (chưa login).
2. Guard redirect `/login?redirect=/dashboard`.
3. Login form → submit thành công.
4. App redirect lại `/dashboard`.

Đây là UX chuẩn.

### 6. `router.afterEach` — Hook sau navigation

Không có khả năng cancel, chỉ để side effect:

```javascript
router.afterEach((to, from) => {
  // Set page title
  document.title = to.meta.title ?? 'My App';

  // Analytics
  trackPageView(to.path);

  // Scroll to top (alternative cho scrollBehavior)
  window.scrollTo(0, 0);
});
```

### 7. Per-route guard — `beforeEnter`

Guard chỉ áp cho 1 route cụ thể:

```javascript
const routes = [
  {
    path: '/admin',
    component: AdminView,
    beforeEnter: (to, from) => {
      // Chỉ áp khi vào /admin từ ngoài
      // KHÔNG chạy khi navigate giữa /admin/users → /admin/orders (same route)
      const auth = useAuthStore();
      if (auth.user?.role !== 'admin') return { name: 'forbidden' };
    },
  },
];
```

`beforeEach` chạy cho mọi navigation. `beforeEnter` chỉ chạy khi **vào route đó từ route khác**.

### 8. Component guards — `onBeforeRouteLeave`, `onBeforeRouteUpdate`

```vue
<!-- EditFormView.vue -->
<script setup>
import { onBeforeRouteLeave, onBeforeRouteUpdate } from 'vue-router';
import { ref } from 'vue';

const isDirty = ref(false);   // user đã thay đổi form?

onBeforeRouteLeave((to, from) => {
  if (isDirty.value) {
    const ok = confirm('Form chưa lưu. Bạn chắc chắn muốn rời?');
    if (!ok) return false;     // cancel navigation
  }
});

onBeforeRouteUpdate((to, from) => {
  // Khi cùng component nhưng params đổi (vd: /users/1 → /users/2)
  if (isDirty.value) {
    const ok = confirm('Bỏ thay đổi?');
    if (!ok) return false;
  }
});
</script>
```

Pattern "Save reminder" — cứu user khỏi mất data.

### 9. Async + tham số 3 (deprecated `next`)

Vue Router 4 đã chuyển sang return value pattern. **Không dùng** `next()` cũ:

```javascript
// ❌ Cách cũ (Vue Router 3)
router.beforeEach((to, from, next) => {
  if (auth) next();
  else next('/login');
});

// ✅ Cách mới (Vue Router 4)
router.beforeEach((to) => {
  if (!auth) return '/login';
});
```

Vẫn support `next()` để backward compat — không dùng cho code mới.

### 10. Order các guard

Khi navigate `/admin/users`:

1. `beforeEach` (global) — cho mọi route.
2. `beforeEnter` của `/admin` (parent).
3. `beforeEnter` của `/admin/users` (child).
4. Component `onBeforeRouteLeave` của route cũ.
5. Component `onBeforeRouteUpdate` (nếu reuse component).
6. `beforeResolve` (global).
7. **Navigation confirmed**.
8. `afterEach` (global).
9. Component `onBeforeMount`...

Nắm thứ tự khi cần. Đa số chỉ dùng `beforeEach` + `afterEach`.

### 11. So sánh với ASP.NET / Blazor

#### ASP.NET MVC `[Authorize]`

```csharp
[Authorize(Roles = "Admin")]
public IActionResult AdminPanel() { ... }
```

#### Blazor

```razor
@page "/admin"
@attribute [Authorize(Roles = "Admin")]
```

#### Vue Router

```javascript
{
  path: '/admin',
  component: AdminView,
  meta: { requiresAuth: true, role: 'admin' },
}

router.beforeEach((to) => {
  if (to.meta.role && user.role !== to.meta.role) return '/forbidden';
});
```

Cùng concept. .NET có decorator built-in, Vue tự code guard từ meta.

**Cảnh báo quan trọng**: Frontend guard CHỈ là UX. **Server vẫn phải authorize**. User có thể bypass FE guard dễ dàng (devtools, edit JS). FE guard giúp redirect, BE đảm bảo bảo mật.

## Mô tả & Giải thích

### Pattern: Initial auth check khi app load

Vấn đề: app khởi động, chưa biết user logged in chưa (token trong localStorage). Trong khi check thì user thấy gì?

```javascript
// stores/auth.js (Pinia - sẽ học GĐ9)
export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const isReady = ref(false);

  async function init() {
    const token = localStorage.getItem('token');
    if (token) {
      try {
        user.value = await fetchCurrentUser(token);
      } catch {
        localStorage.removeItem('token');
      }
    }
    isReady.value = true;
  }

  return { user, isReady, init };
});
```

```javascript
// main.js
import { useAuthStore } from '@/stores/auth';

const app = createApp(App);
app.use(router);
app.use(pinia);

const auth = useAuthStore();
auth.init().then(() => {
  app.mount('#app');     // mount sau khi auth check xong
});
```

Hoặc dùng **isReady flag** trong App.vue:

```vue
<template>
  <div v-if="auth.isReady">
    <RouterView />
  </div>
  <div v-else class="splash">⏳ Đang khởi động...</div>
</template>
```

### Tránh "flicker" khi guard redirect

Pattern xấu:

```vue
<!-- DashboardView.vue -->
<template>
  <div>Dashboard nội dung</div>   <!-- user thấy 1 nháy trước khi redirect -->
</template>
```

User chưa login vào `/dashboard` → guard redirect → nhưng nội dung dashboard hiện 1 frame.

→ Đảm bảo guard chạy **trước** khi component render. Vue Router làm sẵn — nhưng tránh delay async không cần thiết.

### Pattern: "Remember me" sau login

```javascript
// Sau login
async function login(creds) {
  const { token, user } = await api.login(creds);
  if (creds.rememberMe) {
    localStorage.setItem('token', token);
  } else {
    sessionStorage.setItem('token', token);   // mất khi đóng tab
  }
  user.value = user;
}
```

### Confirm dialog tốt hơn `confirm()`

```javascript
import { useDialogStore } from '@/stores/dialog';

onBeforeRouteLeave(async (to, from) => {
  if (!isDirty.value) return;

  const ok = await useDialogStore().showConfirm({
    title: 'Bỏ thay đổi?',
    message: 'Bạn có các thay đổi chưa lưu. Vẫn rời?',
    confirmText: 'Rời đi',
    cancelText: 'Ở lại',
  });

  if (!ok) return false;
});
```

Modal đẹp hơn `confirm()` native nhưng phức tạp hơn.

## Code mẫu

Đơn giản hoá: dùng ref cho auth, sẽ thay bằng Pinia ở GĐ9.

### `src/composables/useAuth.js` (đơn giản)

```javascript
import { ref, computed } from 'vue';

// Module-level state - shared across app
const user = ref(JSON.parse(localStorage.getItem('user') || 'null'));

export function useAuth() {
  const isLoggedIn = computed(() => !!user.value);
  const isAdmin = computed(() => user.value?.role === 'admin');

  async function login(email, password) {
    // Mock
    await new Promise(r => setTimeout(r, 500));

    if (email === 'admin@vhec.vn' && password === 'admin') {
      user.value = { id: 1, name: 'Admin User', email, role: 'admin' };
    } else if (email === 'user@vhec.vn' && password === 'user') {
      user.value = { id: 2, name: 'Regular User', email, role: 'user' };
    } else {
      throw new Error('Email hoặc password sai');
    }

    localStorage.setItem('user', JSON.stringify(user.value));
  }

  function logout() {
    user.value = null;
    localStorage.removeItem('user');
  }

  return { user, isLoggedIn, isAdmin, login, logout };
}
```

### `src/router/index.js`

```javascript
import { createRouter, createWebHistory } from 'vue-router';
import { useAuth } from '@/composables/useAuth';

import HomeView from '@/views/HomeView.vue';
import LoginView from '@/views/LoginView.vue';
import DashboardView from '@/views/DashboardView.vue';
import AdminView from '@/views/AdminView.vue';
import EditFormView from '@/views/EditFormView.vue';
import ForbiddenView from '@/views/ForbiddenView.vue';
import NotFoundView from '@/views/NotFoundView.vue';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', name: 'home', component: HomeView, meta: { title: 'Home' } },
    { path: '/login', name: 'login', component: LoginView, meta: { title: 'Login' } },
    {
      path: '/dashboard',
      name: 'dashboard',
      component: DashboardView,
      meta: { title: 'Dashboard', requiresAuth: true },
    },
    {
      path: '/admin',
      name: 'admin',
      component: AdminView,
      meta: { title: 'Admin', requiresAuth: true, role: 'admin' },
    },
    {
      path: '/edit-form',
      name: 'edit-form',
      component: EditFormView,
      meta: { title: 'Edit Form', requiresAuth: true },
    },
    { path: '/forbidden', name: 'forbidden', component: ForbiddenView },
    { path: '/:pathMatch(.*)*', name: 'not-found', component: NotFoundView },
  ],
});

// Global guard - authentication
router.beforeEach((to) => {
  const { isLoggedIn, user } = useAuth();

  // Require auth
  if (to.meta.requiresAuth && !isLoggedIn.value) {
    return {
      name: 'login',
      query: { redirect: to.fullPath },
    };
  }

  // Already logged in - bounce off login page
  if (to.name === 'login' && isLoggedIn.value) {
    return { name: 'home' };
  }

  // Role check
  if (to.meta.role && user.value?.role !== to.meta.role) {
    return { name: 'forbidden' };
  }
});

// After navigation - set page title
router.afterEach((to) => {
  document.title = `${to.meta.title ?? 'App'} | VHEC`;
});

export default router;
```

### `src/views/LoginView.vue`

```vue
<script setup>
import { ref } from 'vue';
import { useRouter, useRoute } from 'vue-router';
import { useAuth } from '@/composables/useAuth';

const router = useRouter();
const route = useRoute();
const { login } = useAuth();

const email = ref('');
const password = ref('');
const error = ref('');
const loading = ref(false);

async function submit() {
  loading.value = true;
  error.value = '';
  try {
    await login(email.value, password.value);
    const redirect = route.query.redirect || '/';
    router.replace(redirect);
  } catch (e) {
    error.value = e.message;
  } finally {
    loading.value = false;
  }
}
</script>

<template>
  <div class="login-page">
    <form @submit.prevent="submit">
      <h1>🔐 Login</h1>

      <input v-model="email" type="email" placeholder="Email" required />
      <input v-model="password" type="password" placeholder="Password" required />

      <p v-if="error" class="error">{{ error }}</p>

      <button :disabled="loading">
        {{ loading ? 'Đang đăng nhập...' : 'Login' }}
      </button>

      <div class="hint">
        <p>Demo accounts:</p>
        <ul>
          <li><code>admin@vhec.vn</code> / <code>admin</code> (admin)</li>
          <li><code>user@vhec.vn</code> / <code>user</code> (user)</li>
        </ul>
      </div>
    </form>
  </div>
</template>

<style scoped>
.login-page { padding: 40px; }
form { max-width: 400px; margin: 0 auto; padding: 24px; border: 1px solid #e5e7eb; border-radius: 8px; }
input { width: 100%; padding: 10px; margin: 8px 0; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
button { width: 100%; padding: 10px; background: #2563eb; color: white; border: none; border-radius: 4px; cursor: pointer; }
button:disabled { opacity: 0.5; }
.error { color: #ef4444; }
.hint { margin-top: 16px; font-size: 12px; color: #6b7280; }
.hint code { background: #f3f4f6; padding: 2px 4px; border-radius: 2px; }
</style>
```

### `src/views/EditFormView.vue` (component guard)

```vue
<script setup>
import { ref } from 'vue';
import { onBeforeRouteLeave } from 'vue-router';

const title = ref('');
const content = ref('');
const isDirty = ref(false);

function markDirty() {
  isDirty.value = true;
}

function save() {
  alert('Đã lưu!');
  isDirty.value = false;
}

onBeforeRouteLeave((to, from) => {
  if (!isDirty.value) return;
  return confirm('Form chưa lưu. Bạn chắc chắn muốn rời?');
});

// Cảnh báo khi reload page (F5/close tab)
window.addEventListener('beforeunload', (e) => {
  if (isDirty.value) {
    e.preventDefault();
    e.returnValue = '';
  }
});
</script>

<template>
  <div>
    <h1>📝 Edit Form</h1>
    <p>Thử gõ gì đó vào form, sau đó click link khác để xem cảnh báo.</p>

    <form>
      <input v-model="title" @input="markDirty" placeholder="Title" />
      <textarea v-model="content" @input="markDirty" placeholder="Content" rows="8"></textarea>

      <button type="button" @click="save" :disabled="!isDirty">
        💾 Save
      </button>
      <span v-if="isDirty" class="dirty">● Unsaved changes</span>
    </form>
  </div>
</template>

<style scoped>
form { display: flex; flex-direction: column; gap: 12px; max-width: 500px; }
input, textarea { padding: 8px; border: 1px solid #ccc; border-radius: 4px; font-family: inherit; }
button { padding: 10px; background: #16a34a; color: white; border: none; border-radius: 4px; cursor: pointer; }
button:disabled { background: #9ca3af; }
.dirty { color: #f59e0b; font-weight: 500; }
</style>
```

### `src/App.vue`

```vue
<script setup>
import { useAuth } from '@/composables/useAuth';
import { useRouter } from 'vue-router';

const { user, isLoggedIn } = useAuth();
const router = useRouter();

function handleLogout() {
  useAuth().logout();
  router.replace({ name: 'home' });
}
</script>

<template>
  <header>
    <div class="brand">🚀 VHEC</div>
    <nav>
      <RouterLink :to="{ name: 'home' }">Home</RouterLink>
      <RouterLink :to="{ name: 'dashboard' }">Dashboard</RouterLink>
      <RouterLink :to="{ name: 'admin' }">Admin</RouterLink>
      <RouterLink :to="{ name: 'edit-form' }">Edit Form</RouterLink>
    </nav>
    <div>
      <span v-if="isLoggedIn">
        Hi, {{ user.name }} ({{ user.role }})
        <button @click="handleLogout">Logout</button>
      </span>
      <RouterLink v-else :to="{ name: 'login' }">Login</RouterLink>
    </div>
  </header>

  <main>
    <RouterView />
  </main>
</template>

<style scoped>
header {
  display: flex; gap: 16px; padding: 12px 24px;
  background: #1f2937; color: white; align-items: center;
}
.brand { font-weight: bold; font-size: 1.25rem; }
nav { display: flex; gap: 8px; flex: 1; }
nav a { color: #d1d5db; text-decoration: none; padding: 4px 12px; border-radius: 4px; }
nav a.router-link-active { background: #2563eb; color: white; }
button { padding: 4px 12px; cursor: pointer; }
main { padding: 24px; max-width: 800px; margin: 0 auto; }
</style>
```

Test:
1. Vào `/dashboard` chưa login → redirect `/login?redirect=/dashboard`.
2. Login với `user@vhec.vn` → quay lại `/dashboard`.
3. Vào `/admin` → redirect `/forbidden` (role không phải admin).
4. Logout → login lại với `admin@vhec.vn` → vào `/admin` OK.
5. Vào `/edit-form` → gõ gì đó → click link khác → confirm dialog.

## Thực hành

### Bài 1 — Warm-up: Page title auto (~10 phút)

Sửa router để mọi route có `document.title` theo meta:

```javascript
const routes = [
  { path: '/', component: Home, meta: { title: 'Trang chủ - VHEC' } },
  { path: '/about', component: About, meta: { title: 'Giới thiệu - VHEC' } },
];

router.afterEach((to) => {
  document.title = to.meta.title || 'VHEC';
});
```

Verify: navigate → tab title đổi.

### Bài 2 — Bài chính: Multi-level guard (~40 phút)

Tạo app với 4 cấp permission:

- `public`: ai cũng vào (Home, About).
- `authenticated`: cần login (Dashboard, Profile).
- `moderator`: cần role moderator (Comments management).
- `admin`: cần role admin (User management).

Tạo composable `useAuth` với 3 mock account:
- `guest` (chưa login).
- `user@x.com` / role: 'user'.
- `mod@x.com` / role: 'moderator'.
- `admin@x.com` / role: 'admin'.

Implement guard:

```javascript
router.beforeEach((to) => {
  const { user, isLoggedIn } = useAuth();

  if (to.meta.requiresAuth && !isLoggedIn.value) {
    return { name: 'login', query: { redirect: to.fullPath } };
  }

  const requiredRoles = to.meta.roles;
  if (requiredRoles && !requiredRoles.includes(user.value?.role)) {
    return { name: 'forbidden' };
  }
});
```

Routes:

```javascript
{ path: '/comments', component: CommentsAdmin, meta: { requiresAuth: true, roles: ['moderator', 'admin'] } },
{ path: '/users', component: UsersAdmin, meta: { requiresAuth: true, roles: ['admin'] } },
```

UI: header hiện role hiện tại + button switch role (cho test). Forbidden page có nút "Login as admin".

### Bài 3 — Thử thách: Auto-logout sau idle (optional)

Khi user idle 5 phút (không di chuột/gõ phím) → tự logout và redirect login.

```javascript
let idleTimer;

function resetIdle() {
  clearTimeout(idleTimer);
  idleTimer = setTimeout(() => {
    useAuth().logout();
    router.replace({ name: 'login' });
  }, 5 * 60 * 1000);
}

['mousemove', 'keydown', 'click'].forEach(e =>
  window.addEventListener(e, resetIdle)
);
```

Hiện modal warning 30s trước khi logout.

## Tự kiểm tra

- [ ] Tôi dùng `router.beforeEach` cho auth check global.
- [ ] Tôi đặt `meta.requiresAuth` cho protected routes.
- [ ] Tôi handle redirect query để quay lại sau login.
- [ ] Tôi dùng `onBeforeRouteLeave` cảnh báo unsaved form.
- [ ] Tôi `router.afterEach` set page title.
- [ ] Tôi nhớ guard FE chỉ là UX, BE phải authorize.

## Tham khảo

- Navigation Guards: <https://router.vuejs.org/guide/advanced/navigation-guards.html>
- Meta Fields: <https://router.vuejs.org/guide/advanced/meta.html>

---

⬅ [Bài 3: Nested route](./03-nested-route-va-layout.md) &nbsp;|&nbsp; ➡ [Bài 5: Lazy loading route](./05-lazy-loading-route.md)
