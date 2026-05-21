# Giai đoạn 10 - Bài 4: Project Blog App — Phần 1: Setup & Layout

## Mục tiêu

Đây là **project tổng kết** của khóa học. Build 1 Blog App hoàn chỉnh kết nối .NET API.

Sau bài này bạn sẽ:

- Hiểu **scope** của project Blog App.
- Tạo project Vue mới với cấu trúc production-ready.
- Setup đầy đủ: Vue Router + Pinia + axios + persist + Tailwind/CSS framework.
- Cấu trúc folder cho project lớn.
- Build **layout system** (Default, Auth, Admin).
- Setup **routing skeleton** cho tất cả pages.
- Khởi tạo **auth store** + login/logout.
- (Bài 5 sẽ làm CRUD posts, comments.)
- (Bài 6 sẽ build + deploy.)

## Lý thuyết

### 1. Blog App — Scope

App có 2 vai trò:

#### Visitor (không login)
- Trang chủ: list bài viết public.
- Đọc chi tiết bài viết.
- Xem comments.
- Đăng ký / Đăng nhập.

#### User (đã login)
- Mọi thứ visitor có.
- Like bài viết.
- Comment.
- Edit profile.

#### Admin
- Mọi thứ user có.
- Tạo / Sửa / Xóa bài viết.
- Quản lý comments (delete).
- Quản lý users.

### 2. Tech stack

```
Frontend:
- Vue 3 + Vite
- Vue Router
- Pinia + persistedstate
- axios
- TailwindCSS (hoặc CSS plain - tùy chọn)
- VueUse (composables)

Backend (cần có sẵn hoặc mock):
- .NET 8 Web API
- JWT auth
- Entity Framework + SQL Server / SQLite
- Endpoints REST
```

### 3. Cấu trúc folder

```
blog-app/
├── public/
├── src/
│   ├── assets/              # Global CSS, fonts
│   ├── api/                 # Axios client + endpoint modules
│   │   ├── client.js
│   │   ├── auth.js
│   │   ├── posts.js
│   │   ├── comments.js
│   │   └── users.js
│   ├── components/          # Reusable UI components
│   │   ├── BaseButton.vue
│   │   ├── BaseInput.vue
│   │   ├── BaseModal.vue
│   │   ├── BaseSpinner.vue
│   │   ├── NotificationContainer.vue
│   │   └── PostCard.vue
│   ├── composables/         # Reusable composition logic
│   │   ├── useApi.js
│   │   ├── useAutoLogout.js
│   │   └── usePagination.js
│   ├── layouts/             # Page layouts
│   │   ├── DefaultLayout.vue
│   │   ├── AuthLayout.vue
│   │   └── AdminLayout.vue
│   ├── router/
│   │   └── index.js
│   ├── stores/              # Pinia stores
│   │   ├── auth.js
│   │   ├── posts.js
│   │   ├── comments.js
│   │   └── notifications.js
│   ├── views/               # Page components (route targets)
│   │   ├── HomeView.vue
│   │   ├── PostListView.vue
│   │   ├── PostDetailView.vue
│   │   ├── auth/
│   │   │   ├── LoginView.vue
│   │   │   └── RegisterView.vue
│   │   ├── admin/
│   │   │   ├── AdminDashboard.vue
│   │   │   ├── AdminPosts.vue
│   │   │   ├── PostEditor.vue
│   │   │   └── AdminUsers.vue
│   │   └── NotFoundView.vue
│   ├── utils/               # Pure helpers
│   │   ├── format.js
│   │   └── jwt.js
│   ├── App.vue
│   └── main.js
├── .env.development
├── .env.production
├── .gitignore
├── index.html
├── package.json
├── vite.config.js
└── tailwind.config.js       # (nếu dùng Tailwind)
```

### 4. Bước 1: Tạo project mới

```powershell
cd d:\Code\frontend-tutorial
npm create vue@latest blog-app
```

Options:
- TypeScript: No (đơn giản hóa)
- JSX: No
- Vue Router: **Yes**
- Pinia: **Yes**
- Vitest: No
- ESLint: Yes
- Prettier: Yes

```powershell
cd blog-app
npm install
npm install axios pinia-plugin-persistedstate
npm run dev
```

### 5. Bước 2: Cài Tailwind CSS (optional nhưng khuyến nghị)

```powershell
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

`tailwind.config.js`:

```javascript
export default {
  content: [
    './index.html',
    './src/**/*.{vue,js}',
  ],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

`src/assets/main.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .btn {
    @apply px-4 py-2 rounded font-medium transition;
  }
  .btn-primary {
    @apply bg-blue-600 text-white hover:bg-blue-700 disabled:bg-gray-400;
  }
  .btn-secondary {
    @apply bg-gray-200 text-gray-800 hover:bg-gray-300;
  }
  .btn-danger {
    @apply bg-red-600 text-white hover:bg-red-700;
  }
  .input {
    @apply w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500;
  }
  .card {
    @apply bg-white border border-gray-200 rounded-lg shadow-sm p-4;
  }
}
```

Import trong `main.js`:

```javascript
import './assets/main.css';
```

**Tùy chọn**: nếu không quen Tailwind, dùng CSS plain. Code mẫu bên dưới sẽ dùng cả 2 — tùy chọn.

### 6. Bước 3: Cấu hình Vite

`vite.config.js`:

```javascript
import { fileURLToPath, URL } from 'node:url';
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:5000',   // .NET API
        changeOrigin: true,
      },
    },
  },
});
```

`.env.development`:

```
VITE_API_BASE_URL=
VITE_APP_TITLE=Blog Dev
```

(Empty `VITE_API_BASE_URL` để dùng Vite proxy. Production set URL thật.)

`.env.production`:

```
VITE_API_BASE_URL=https://api.vhec.vn
VITE_APP_TITLE=VHEC Blog
```

### 7. Bước 4: Setup `main.js`

```javascript
// src/main.js
import './assets/main.css';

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

// Init auth khi app load
import { useAuthStore } from '@/stores/auth';
const auth = useAuthStore();
auth.checkAndCleanExpired();

app.mount('#app');
```

### 8. Bước 5: API client

`src/api/client.js`:

```javascript
import axios from 'axios';
import { useAuthStore } from '@/stores/auth';
import { useNotificationStore } from '@/stores/notifications';

const client = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || '',
  timeout: 15_000,
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
  },
});

client.interceptors.request.use((config) => {
  const auth = useAuthStore();
  if (auth.token) {
    config.headers.Authorization = `Bearer ${auth.token}`;
  }
  return config;
});

client.interceptors.response.use(
  (response) => response,
  (error) => {
    const status = error.response?.status;
    const notify = useNotificationStore();

    if (!error.response) {
      notify.error('Không có kết nối mạng');
      return Promise.reject(error);
    }

    if (status === 401) {
      const auth = useAuthStore();
      auth.logout();
      // router.push handle bên route guard
    } else if (status === 403) {
      notify.error('Không có quyền');
    } else if (status >= 500) {
      notify.error('Lỗi server');
    }

    return Promise.reject(error);
  }
);

export default client;
```

### 9. Bước 6: API endpoints

`src/api/auth.js`:

```javascript
import client from './client';

export const authApi = {
  login: (credentials) => client.post('/api/auth/login', credentials).then(r => r.data),
  register: (data) => client.post('/api/auth/register', data).then(r => r.data),
  me: () => client.get('/api/auth/me').then(r => r.data),
  logout: () => client.post('/api/auth/logout').catch(() => {}),
};
```

`src/api/posts.js`:

```javascript
import client from './client';

export const postsApi = {
  list: (params = {}) => client.get('/api/posts', { params }).then(r => r.data),
  get: (slugOrId) => client.get(`/api/posts/${slugOrId}`).then(r => r.data),
  create: (data) => client.post('/api/posts', data).then(r => r.data),
  update: (id, data) => client.put(`/api/posts/${id}`, data).then(r => r.data),
  delete: (id) => client.delete(`/api/posts/${id}`),
  like: (id) => client.post(`/api/posts/${id}/like`).then(r => r.data),
  unlike: (id) => client.delete(`/api/posts/${id}/like`),
};
```

`src/api/comments.js`:

```javascript
import client from './client';

export const commentsApi = {
  byPost: (postId) => client.get(`/api/posts/${postId}/comments`).then(r => r.data),
  create: (postId, content) => client.post(`/api/posts/${postId}/comments`, { content }).then(r => r.data),
  delete: (id) => client.delete(`/api/comments/${id}`),
};
```

### 10. Bước 7: Stores

`src/stores/notifications.js` (đã làm GĐ9):

```javascript
import { defineStore } from 'pinia';
import { ref } from 'vue';

let nextId = 0;

export const useNotificationStore = defineStore('notifications', () => {
  const items = ref([]);

  function add(message, type = 'info', duration = 3000) {
    const id = ++nextId;
    items.value.push({ id, message, type });
    if (duration > 0) setTimeout(() => remove(id), duration);
    return id;
  }

  function remove(id) {
    items.value = items.value.filter(n => n.id !== id);
  }

  return {
    items, add, remove,
    info: (m) => add(m, 'info'),
    success: (m) => add(m, 'success'),
    warning: (m) => add(m, 'warning'),
    error: (m) => add(m, 'error', 5000),
  };
});
```

`src/stores/auth.js`:

```javascript
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import { authApi } from '@/api/auth';
import { isTokenExpired } from '@/utils/jwt';
import { useNotificationStore } from './notifications';

export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const token = ref(null);
  const loading = ref(false);
  const error = ref(null);

  const isLoggedIn = computed(() => !!token.value && !isTokenExpired(token.value));
  const isAdmin = computed(() => user.value?.role === 'admin');

  async function login(email, password) {
    loading.value = true;
    error.value = null;
    try {
      const result = await authApi.login({ email, password });
      token.value = result.token;
      user.value = result.user;
      useNotificationStore().success(`Chào mừng ${result.user.name}!`);
    } catch (e) {
      error.value = e.response?.data?.message || 'Đăng nhập thất bại';
      throw e;
    } finally {
      loading.value = false;
    }
  }

  async function register(data) {
    loading.value = true;
    error.value = null;
    try {
      const result = await authApi.register(data);
      token.value = result.token;
      user.value = result.user;
      useNotificationStore().success('Đăng ký thành công!');
    } catch (e) {
      error.value = e.response?.data?.message || 'Đăng ký thất bại';
      throw e;
    } finally {
      loading.value = false;
    }
  }

  function logout() {
    authApi.logout();
    user.value = null;
    token.value = null;
    useNotificationStore().info('Đã đăng xuất');
  }

  async function fetchMe() {
    if (!token.value) return;
    try {
      user.value = await authApi.me();
    } catch {
      logout();
    }
  }

  function checkAndCleanExpired() {
    if (token.value && isTokenExpired(token.value)) {
      logout();
    }
  }

  return {
    user, token, loading, error,
    isLoggedIn, isAdmin,
    login, register, logout, fetchMe, checkAndCleanExpired,
  };
}, {
  persist: { paths: ['user', 'token'] },
});
```

### 11. Bước 8: Router setup

`src/router/index.js`:

```javascript
import { createRouter, createWebHistory } from 'vue-router';
import { useAuthStore } from '@/stores/auth';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    // Public + visitor pages
    {
      path: '/',
      component: () => import('@/layouts/DefaultLayout.vue'),
      children: [
        {
          path: '',
          name: 'home',
          component: () => import('@/views/HomeView.vue'),
          meta: { title: 'Trang chủ' },
        },
        {
          path: 'posts',
          name: 'posts',
          component: () => import('@/views/PostListView.vue'),
          meta: { title: 'Bài viết' },
        },
        {
          path: 'posts/:slug',
          name: 'post-detail',
          component: () => import('@/views/PostDetailView.vue'),
          props: true,
        },
      ],
    },

    // Auth pages
    {
      path: '/auth',
      component: () => import('@/layouts/AuthLayout.vue'),
      children: [
        { path: '', redirect: { name: 'login' } },
        {
          path: 'login',
          name: 'login',
          component: () => import('@/views/auth/LoginView.vue'),
          meta: { title: 'Đăng nhập' },
        },
        {
          path: 'register',
          name: 'register',
          component: () => import('@/views/auth/RegisterView.vue'),
          meta: { title: 'Đăng ký' },
        },
      ],
    },

    // Admin pages
    {
      path: '/admin',
      component: () => import('@/layouts/AdminLayout.vue'),
      meta: { requiresAuth: true, role: 'admin' },
      children: [
        {
          path: '',
          name: 'admin-dashboard',
          component: () => import('@/views/admin/AdminDashboard.vue'),
        },
        {
          path: 'posts',
          name: 'admin-posts',
          component: () => import('@/views/admin/AdminPosts.vue'),
        },
        {
          path: 'posts/new',
          name: 'admin-post-new',
          component: () => import('@/views/admin/PostEditor.vue'),
        },
        {
          path: 'posts/:id/edit',
          name: 'admin-post-edit',
          component: () => import('@/views/admin/PostEditor.vue'),
          props: true,
        },
      ],
    },

    // 404
    {
      path: '/:pathMatch(.*)*',
      component: () => import('@/views/NotFoundView.vue'),
      meta: { title: 'Không tìm thấy' },
    },
  ],

  scrollBehavior(to, from, savedPosition) {
    return savedPosition ?? { top: 0, behavior: 'smooth' };
  },
});

// Auth guard
router.beforeEach((to) => {
  const auth = useAuthStore();

  if (to.meta.requiresAuth && !auth.isLoggedIn) {
    return { name: 'login', query: { redirect: to.fullPath } };
  }
  if (to.name === 'login' && auth.isLoggedIn) {
    return { name: 'home' };
  }
  if (to.meta.role && auth.user?.role !== to.meta.role) {
    return { name: 'home' };
  }
});

router.afterEach((to) => {
  document.title = to.meta.title ? `${to.meta.title} | VHEC Blog` : 'VHEC Blog';
});

router.onError((err) => {
  if (/Loading chunk|Failed to fetch dynamically imported/i.test(err.message)) {
    window.location.reload();
  }
});

export default router;
```

### 12. Bước 9: Layouts

`src/layouts/DefaultLayout.vue`:

```vue
<script setup>
import { storeToRefs } from 'pinia';
import { useAuthStore } from '@/stores/auth';
import { useRouter } from 'vue-router';

const auth = useAuthStore();
const router = useRouter();
const { user, isLoggedIn, isAdmin } = storeToRefs(auth);

function handleLogout() {
  auth.logout();
  router.push({ name: 'home' });
}
</script>

<template>
  <div class="min-h-screen bg-gray-50 flex flex-col">
    <header class="bg-white border-b border-gray-200 sticky top-0 z-10">
      <div class="max-w-5xl mx-auto px-4 py-3 flex items-center gap-6">
        <RouterLink :to="{ name: 'home' }" class="text-xl font-bold text-blue-600">
          📝 VHEC Blog
        </RouterLink>

        <nav class="flex gap-4 flex-1">
          <RouterLink :to="{ name: 'home' }" class="hover:text-blue-600">Home</RouterLink>
          <RouterLink :to="{ name: 'posts' }" class="hover:text-blue-600">Posts</RouterLink>
          <RouterLink v-if="isAdmin" :to="{ name: 'admin-dashboard' }" class="hover:text-blue-600 text-purple-600">
            Admin
          </RouterLink>
        </nav>

        <div class="flex items-center gap-3">
          <template v-if="isLoggedIn">
            <span class="text-sm">👤 {{ user.name }}</span>
            <button @click="handleLogout" class="btn btn-secondary text-sm">
              Logout
            </button>
          </template>
          <template v-else>
            <RouterLink :to="{ name: 'login' }" class="btn btn-primary text-sm">
              Login
            </RouterLink>
          </template>
        </div>
      </div>
    </header>

    <main class="flex-1 max-w-5xl mx-auto px-4 py-6 w-full">
      <RouterView />
    </main>

    <footer class="bg-gray-100 border-t border-gray-200 py-4 text-center text-sm text-gray-600">
      © 2026 VHEC Blog - Made with Vue 3
    </footer>
  </div>
</template>
```

`src/layouts/AuthLayout.vue`:

```vue
<template>
  <div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-blue-500 to-purple-600 px-4">
    <div class="w-full max-w-md">
      <RouterLink to="/" class="block text-center text-white text-3xl font-bold mb-6">
        📝 VHEC Blog
      </RouterLink>
      <div class="bg-white rounded-lg shadow-xl p-8">
        <RouterView />
      </div>
    </div>
  </div>
</template>
```

`src/layouts/AdminLayout.vue`:

```vue
<script setup>
import { storeToRefs } from 'pinia';
import { useAuthStore } from '@/stores/auth';

const auth = useAuthStore();
const { user } = storeToRefs(auth);
</script>

<template>
  <div class="min-h-screen grid grid-cols-[240px_1fr]">
    <aside class="bg-gray-900 text-white p-4 flex flex-col">
      <h2 class="text-xl font-bold mb-6 text-purple-300">⚙ Admin</h2>

      <nav class="flex flex-col gap-1 flex-1">
        <RouterLink :to="{ name: 'admin-dashboard' }" class="px-3 py-2 rounded hover:bg-gray-800">
          📊 Dashboard
        </RouterLink>
        <RouterLink :to="{ name: 'admin-posts' }" class="px-3 py-2 rounded hover:bg-gray-800">
          📝 Posts
        </RouterLink>
        <RouterLink :to="{ name: 'admin-post-new' }" class="px-3 py-2 rounded hover:bg-gray-800">
          ➕ New Post
        </RouterLink>
      </nav>

      <div class="mt-auto pt-4 border-t border-gray-700">
        <p class="text-sm text-gray-400">{{ user?.name }}</p>
        <RouterLink to="/" class="text-sm text-blue-400 hover:underline">
          ← Exit Admin
        </RouterLink>
      </div>
    </aside>

    <main class="bg-gray-50 overflow-auto">
      <div class="max-w-4xl mx-auto p-6">
        <RouterView />
      </div>
    </main>
  </div>
</template>

<style scoped>
nav a.router-link-active {
  background: #2563eb;
  color: white;
}
</style>
```

### 13. Bước 10: App.vue + base views

`src/App.vue`:

```vue
<script setup>
import NotificationContainer from '@/components/NotificationContainer.vue';
</script>

<template>
  <RouterView />
  <NotificationContainer />
</template>
```

`src/views/HomeView.vue` (placeholder):

```vue
<template>
  <section class="text-center py-12">
    <h1 class="text-4xl font-bold mb-4">📝 VHEC Blog</h1>
    <p class="text-gray-600 mb-6">
      Nơi chia sẻ kiến thức về Vue 3 cho dev .NET
    </p>
    <RouterLink :to="{ name: 'posts' }" class="btn btn-primary text-lg">
      Đọc bài viết →
    </RouterLink>
  </section>
</template>
```

`src/views/auth/LoginView.vue`:

```vue
<script setup>
import { ref } from 'vue';
import { storeToRefs } from 'pinia';
import { useRouter, useRoute } from 'vue-router';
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
    router.replace(route.query.redirect || { name: 'home' });
  } catch {
    // error đã set trong store
  }
}
</script>

<template>
  <form @submit.prevent="submit" class="space-y-4">
    <h2 class="text-2xl font-bold text-center">Đăng nhập</h2>

    <div>
      <label class="block text-sm font-medium mb-1">Email</label>
      <input v-model="email" type="email" required class="input" />
    </div>

    <div>
      <label class="block text-sm font-medium mb-1">Mật khẩu</label>
      <input v-model="password" type="password" required class="input" />
    </div>

    <p v-if="error" class="text-red-500 text-sm">{{ error }}</p>

    <button :disabled="loading" type="submit" class="btn btn-primary w-full">
      {{ loading ? 'Loading...' : 'Đăng nhập' }}
    </button>

    <p class="text-center text-sm">
      Chưa có tài khoản?
      <RouterLink :to="{ name: 'register' }" class="text-blue-600 hover:underline">
        Đăng ký
      </RouterLink>
    </p>
  </form>
</template>
```

`src/views/NotFoundView.vue`:

```vue
<template>
  <div class="text-center py-16">
    <h1 class="text-6xl font-bold text-red-500 mb-4">404</h1>
    <p class="text-xl mb-6">Trang không tồn tại</p>
    <RouterLink to="/" class="btn btn-primary">← Về trang chủ</RouterLink>
  </div>
</template>
```

`src/components/NotificationContainer.vue`:

```vue
<script setup>
import { storeToRefs } from 'pinia';
import { useNotificationStore } from '@/stores/notifications';

const store = useNotificationStore();
const { items } = storeToRefs(store);

const styles = {
  info: 'bg-blue-600',
  success: 'bg-green-600',
  warning: 'bg-amber-500',
  error: 'bg-red-600',
};
</script>

<template>
  <TransitionGroup
    tag="div"
    name="toast"
    class="fixed bottom-4 right-4 flex flex-col-reverse gap-2 z-50 pointer-events-none"
  >
    <div
      v-for="t in items"
      :key="t.id"
      :class="['toast pointer-events-auto px-4 py-3 rounded shadow-lg text-white cursor-pointer min-w-[240px]', styles[t.type]]"
      @click="store.remove(t.id)"
    >
      {{ t.message }}
    </div>
  </TransitionGroup>
</template>

<style scoped>
.toast-enter-active, .toast-leave-active { transition: all 0.3s; }
.toast-enter-from { opacity: 0; transform: translateX(100%); }
.toast-leave-to { opacity: 0; transform: translateX(100%); }
</style>
```

### 14. Bước 11: Verify

```powershell
npm run dev
```

Test:
1. Mở `localhost:5173` → HomeView hiện.
2. Click "Đọc bài viết" → `/posts` (chưa code → blank — OK).
3. Click "Login" → AuthLayout đẹp.
4. Form login chưa connect API thật (chỉ test UI).
5. Vào `/admin` chưa login → redirect login.
6. `/asdf` → 404 view.

**Setup hoàn thành.** Bài 5 sẽ implement chức năng CRUD.

## Mô tả & Giải thích

### Tại sao tạo project mới?

Project `vue-tutorial` đã có nhiều demo code rải rác. Tạo `blog-app` riêng để:
- Code sạch, production-ready từ đầu.
- Học cách setup project từ scratch.
- Dễ deploy độc lập.

Giữ cả 2 project trong workspace tutorial OK.

### Vì sao layout system phức tạp thế?

3 layouts khác hẳn nhau:
- Default: sticky header + footer + content max-width.
- Auth: full-screen gradient với card center.
- Admin: sidebar fixed + content scroll.

Nếu nhồi vào 1 `App.vue` với v-if → 200+ dòng, khó maintain. Layout system là pattern enterprise chuẩn.

### Sao chưa thấy CRUD?

Phần 1 là **infrastructure**:
- Project setup.
- Router skeleton.
- Auth store.
- Layouts.
- Notification system.
- API client.

Phần 2 (Bài 5) sẽ:
- Implement posts CRUD.
- Comments.
- Edit profile.
- Like/unlike.

Tách bước giúp tập trung từng phần. Trong thực tế cũng phát triển theo flow này.

### .NET API có sẵn hay không?

Nếu **có** .NET API:
- Chạy `dotnet run` ở project BE.
- Vue dev kết nối qua proxy.
- Login với account thật.

Nếu **chưa có**:
- Dùng JSONPlaceholder cho posts (read only).
- Mock auth với localStorage thuần.
- Hoặc dùng `json-server` cho fake REST API.

Khoá học cung cấp source .NET API mẫu (nếu giảng viên có). Sinh viên có thể tự xây dựng theo specs.

## Code mẫu

### `src/views/auth/RegisterView.vue`

```vue
<script setup>
import { ref } from 'vue';
import { storeToRefs } from 'pinia';
import { useRouter } from 'vue-router';
import { useAuthStore } from '@/stores/auth';

const router = useRouter();
const authStore = useAuthStore();
const { loading, error } = storeToRefs(authStore);

const form = ref({
  name: '',
  email: '',
  password: '',
  confirmPassword: '',
});

const localError = ref('');

async function submit() {
  localError.value = '';
  if (form.value.password !== form.value.confirmPassword) {
    localError.value = 'Mật khẩu không khớp';
    return;
  }
  try {
    await authStore.register({
      name: form.value.name,
      email: form.value.email,
      password: form.value.password,
    });
    router.replace({ name: 'home' });
  } catch {
    // error in store
  }
}
</script>

<template>
  <form @submit.prevent="submit" class="space-y-4">
    <h2 class="text-2xl font-bold text-center">Đăng ký</h2>

    <div>
      <label class="block text-sm font-medium mb-1">Họ tên</label>
      <input v-model="form.name" required class="input" />
    </div>

    <div>
      <label class="block text-sm font-medium mb-1">Email</label>
      <input v-model="form.email" type="email" required class="input" />
    </div>

    <div>
      <label class="block text-sm font-medium mb-1">Mật khẩu</label>
      <input v-model="form.password" type="password" required minlength="8" class="input" />
    </div>

    <div>
      <label class="block text-sm font-medium mb-1">Nhập lại mật khẩu</label>
      <input v-model="form.confirmPassword" type="password" required class="input" />
    </div>

    <p v-if="localError || error" class="text-red-500 text-sm">
      {{ localError || error }}
    </p>

    <button :disabled="loading" type="submit" class="btn btn-primary w-full">
      {{ loading ? 'Loading...' : 'Đăng ký' }}
    </button>

    <p class="text-center text-sm">
      Đã có tài khoản?
      <RouterLink :to="{ name: 'login' }" class="text-blue-600 hover:underline">
        Đăng nhập
      </RouterLink>
    </p>
  </form>
</template>
```

### `src/utils/jwt.js`

```javascript
export function decodeJwt(token) {
  try {
    const payload = token.split('.')[1];
    return JSON.parse(atob(payload.replace(/-/g, '+').replace(/_/g, '/')));
  } catch {
    return null;
  }
}

export function isTokenExpired(token) {
  if (!token) return true;
  const p = decodeJwt(token);
  return !p?.exp || Date.now() >= p.exp * 1000;
}
```

### `src/utils/format.js`

```javascript
export function formatDate(date) {
  return new Date(date).toLocaleDateString('vi-VN', {
    year: 'numeric', month: 'short', day: 'numeric',
  });
}

export function formatDateTime(date) {
  return new Date(date).toLocaleString('vi-VN');
}

export function timeAgo(date) {
  const diff = Date.now() - new Date(date).getTime();
  const seconds = Math.floor(diff / 1000);

  if (seconds < 60) return 'vừa xong';
  const minutes = Math.floor(seconds / 60);
  if (minutes < 60) return `${minutes} phút trước`;
  const hours = Math.floor(minutes / 60);
  if (hours < 24) return `${hours} giờ trước`;
  const days = Math.floor(hours / 24);
  if (days < 30) return `${days} ngày trước`;
  return formatDate(date);
}

export function truncate(text, length = 100) {
  if (!text || text.length <= length) return text;
  return text.slice(0, length).trim() + '...';
}
```

## Thực hành

### Bài 1 — Setup full project (~60 phút)

Làm hết Bước 1-11 trong phần Lý thuyết. Kiểm tra:

- [ ] Project chạy `npm run dev` thành công.
- [ ] HomeView, LoginView, RegisterView, NotFoundView render đẹp.
- [ ] Click Login → AuthLayout, click Admin → AdminLayout.
- [ ] Notification hiển thị khi gọi `useNotificationStore().success('Test')` trong console.
- [ ] Route guard: `/admin` chưa login → redirect.
- [ ] Tailwind compile classes đúng (nếu dùng).

### Bài 2 — Mock API hoặc kết nối .NET (~40 phút)

**Option A — .NET API**:
- Tạo `VHEC.Api` với endpoints `/api/auth/login`, `/api/auth/register`, `/api/auth/me`.
- CORS + JWT setup.
- Test login: `admin@vhec.vn` / `admin123` → trả token + user.

**Option B — Mock**:

```javascript
// src/api/auth.js - mock implementation
const MOCK_USERS = [
  { email: 'admin@vhec.vn', password: 'admin123', name: 'Admin', role: 'admin' },
  { email: 'user@vhec.vn', password: 'user123', name: 'User', role: 'user' },
];

export const authApi = {
  async login({ email, password }) {
    await new Promise(r => setTimeout(r, 500));
    const u = MOCK_USERS.find(u => u.email === email && u.password === password);
    if (!u) throw { response: { status: 401, data: { message: 'Sai thông tin' } } };
    return {
      token: 'fake-jwt-' + Date.now(),
      user: { email: u.email, name: u.name, role: u.role },
    };
  },
  async register(data) {
    await new Promise(r => setTimeout(r, 500));
    return {
      token: 'fake-jwt-' + Date.now(),
      user: { email: data.email, name: data.name, role: 'user' },
    };
  },
  async me() {
    return { /* current user */ };
  },
  logout: async () => {},
};
```

Login flow hoạt động full với mock này.

### Bài 3 — Thử thách: Profile page (optional)

Tạo `/profile` (requires auth):
- Hiển thị thông tin user.
- Form update profile (name, email).
- Change password (current + new + confirm).
- Avatar upload (multipart/form-data).

## Tự kiểm tra

- [ ] Tôi setup được project Vue + Pinia + Router + axios.
- [ ] Tôi tổ chức folder theo production pattern.
- [ ] Tôi build 3 layouts khác nhau.
- [ ] Tôi viết auth store với persist token.
- [ ] Tôi setup route guards.
- [ ] Tôi tạo notification system.
- [ ] Tôi config Vite proxy cho .NET API.

## Tham khảo

- Vue 3 + Vite best practices: <https://vuejs.org/guide/best-practices/>
- TailwindCSS + Vue: <https://tailwindcss.com/docs/guides/vite>
- Real-world Vue example: <https://github.com/gothinkster/vue-realworld-example-app>

---

⬅ [Bài 3: JWT Auth](./03-authentication-jwt-interceptor.md) &nbsp;|&nbsp; ➡ [Bài 5: Blog App — Phần 2 CRUD](./05-project-blog-app-phan-2-crud.md)
