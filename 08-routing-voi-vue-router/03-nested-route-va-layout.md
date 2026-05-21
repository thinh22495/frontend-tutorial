# Giai đoạn 8 - Bài 3: Nested Route và Layout

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **nested route** (route con lồng trong route cha).
- Sử dụng **`children`** trong route definition.
- Sử dụng nhiều **`<RouterView>`** lồng nhau.
- Pattern **layout system**: DefaultLayout vs AuthLayout vs AdminLayout.
- Sử dụng **named view** (multiple `<RouterView>` trên cùng level).
- Pattern Tab system với nested route.
- Default child route (redirect tự động).

## Lý thuyết

### 1. Nested route — Route con của route cha

Cảnh thường gặp: trang user profile có **3 tab**:

```
/users/42              → User profile (default)
/users/42/posts        → User's posts tab
/users/42/followers    → User's followers tab
```

3 route share **chung layout**: header + avatar + nav tabs. Chỉ phần body đổi.

**Nested route** giải quyết:

```javascript
const routes = [
  {
    path: '/users/:id',
    component: UserLayout,        // ← chứa <RouterView /> cho con
    children: [
      { path: '', component: UserOverview },         // /users/42
      { path: 'posts', component: UserPosts },        // /users/42/posts
      { path: 'followers', component: UserFollowers }, // /users/42/followers
    ],
  },
];
```

### 2. Cấu trúc nested view

```vue
<!-- UserLayout.vue (route cha) -->
<script setup>
import { useRoute } from 'vue-router';
const route = useRoute();
</script>

<template>
  <div class="user-layout">
    <!-- Common header cho mọi child -->
    <header>
      <img src="..." />
      <h1>User {{ route.params.id }}</h1>
    </header>

    <!-- Tab navigation -->
    <nav>
      <RouterLink :to="{ name: 'user-overview', params: route.params }">Overview</RouterLink>
      <RouterLink :to="{ name: 'user-posts', params: route.params }">Posts</RouterLink>
      <RouterLink :to="{ name: 'user-followers', params: route.params }">Followers</RouterLink>
    </nav>

    <!-- Child route render ở đây -->
    <RouterView />
  </div>
</template>
```

```vue
<!-- UserPosts.vue (route con) -->
<template>
  <section>
    <h2>Posts</h2>
    <ul>...</ul>
  </section>
</template>
```

```
URL /users/42        → UserLayout
URL /users/42/posts  → UserLayout > <RouterView /> = UserPosts
```

Khi navigate giữa các tab, **chỉ child component đổi** — header + nav giữ nguyên state.

### 3. Path con — Tương đối hay tuyệt đối

```javascript
{
  path: '/users/:id',
  component: UserLayout,
  children: [
    { path: '', component: UserOverview },      // /users/42 (default)
    { path: 'posts', component: UserPosts },     // /users/42/posts (relative)
    { path: '/profile', component: UserProfile },// /profile (absolute - thay vì /users/42/profile)
  ],
}
```

- Path không có `/` → **relative** với cha.
- Path có `/` → **absolute** từ root.

Đa số dùng relative cho nested children.

### 4. Default child route

```javascript
children: [
  { path: '', component: UserOverview },   // empty path = default
],
```

URL `/users/42` (không có sub-path) → render UserOverview.

Hoặc redirect:

```javascript
children: [
  { path: '', redirect: { name: 'user-posts' } },
  { path: 'posts', name: 'user-posts', component: UserPosts },
],
```

URL `/users/42` → auto redirect `/users/42/posts`.

### 5. Named routes cho nested

```javascript
const routes = [
  {
    path: '/users/:id',
    component: UserLayout,
    children: [
      { path: '', name: 'user-overview', component: UserOverview },
      { path: 'posts', name: 'user-posts', component: UserPosts },
      { path: 'followers', name: 'user-followers', component: UserFollowers },
    ],
  },
];
```

Navigate bằng name:

```vue
<RouterLink :to="{ name: 'user-posts', params: { id: 42 } }">Posts</RouterLink>
```

### 6. Pattern: Layout System

Khi app có nhiều layout (public, auth, admin), nested route giải quyết đẹp:

```javascript
const routes = [
  // Public pages
  {
    path: '/',
    component: DefaultLayout,
    children: [
      { path: '', name: 'home', component: HomeView },
      { path: 'about', name: 'about', component: AboutView },
      { path: 'blog/:slug', name: 'blog-post', component: BlogPostView },
    ],
  },

  // Auth pages (no header/footer)
  {
    path: '/auth',
    component: AuthLayout,
    children: [
      { path: 'login', name: 'login', component: LoginView },
      { path: 'register', name: 'register', component: RegisterView },
      { path: 'forgot', name: 'forgot', component: ForgotPasswordView },
    ],
  },

  // Admin pages (sidebar + admin header)
  {
    path: '/admin',
    component: AdminLayout,
    children: [
      { path: '', name: 'admin-dashboard', component: AdminDashboard },
      { path: 'users', name: 'admin-users', component: AdminUsers },
      { path: 'orders', name: 'admin-orders', component: AdminOrders },
    ],
  },
];
```

Mỗi layout có markup riêng:

```vue
<!-- DefaultLayout.vue -->
<template>
  <Header />
  <main><RouterView /></main>
  <Footer />
</template>

<!-- AuthLayout.vue -->
<template>
  <div class="centered-card">
    <RouterView />
  </div>
</template>

<!-- AdminLayout.vue -->
<template>
  <div class="admin-shell">
    <AdminSidebar />
    <main>
      <AdminHeader />
      <RouterView />
    </main>
  </div>
</template>
```

URL `/login` → AuthLayout. URL `/admin/users` → AdminLayout. URL `/` → DefaultLayout. Tất cả khai báo declarative trong router config.

### 7. Sâu hơn 1 cấp — Triple nested

```javascript
{
  path: '/admin',
  component: AdminLayout,
  children: [
    {
      path: 'users',
      component: UserManagement,    // có <RouterView /> riêng
      children: [
        { path: '', name: 'admin-users-list', component: UserList },
        { path: ':id', name: 'admin-user-detail', component: UserDetail },
        { path: 'new', name: 'admin-user-new', component: UserForm },
      ],
    },
  ],
}
```

URL `/admin/users/42` → AdminLayout > UserManagement > UserDetail (3 cấp <RouterView>).

### 8. Named View — Nhiều `<RouterView>` cùng level

Hiếm dùng nhưng có chỗ. Khi page có nhiều region riêng:

```vue
<!-- App.vue -->
<RouterView name="header" />
<RouterView />              <!-- default -->
<RouterView name="sidebar" />
<RouterView name="footer" />
```

Route config:

```javascript
{
  path: '/dashboard',
  components: {              // 'components' số nhiều
    default: DashboardMain,
    header: DashboardHeader,
    sidebar: DashboardSidebar,
    footer: DashboardFooter,
  },
}
```

Mỗi `<RouterView name="x">` lấy component tương ứng. Đa số app dùng layout component thay vì named view.

### 9. Tab system với nested route — Pattern hoàn chỉnh

```vue
<!-- UserProfile.vue (cha) -->
<script setup>
import { useRoute } from 'vue-router';
const route = useRoute();
</script>

<template>
  <article class="profile">
    <header>
      <img :src="user.avatar" />
      <h1>{{ user.name }}</h1>
    </header>

    <nav class="tabs">
      <RouterLink
        :to="{ name: 'user-overview', params: route.params }"
        class="tab"
      >Overview</RouterLink>
      <RouterLink
        :to="{ name: 'user-posts', params: route.params }"
        class="tab"
      >Posts</RouterLink>
      <RouterLink
        :to="{ name: 'user-orders', params: route.params }"
        class="tab"
      >Orders</RouterLink>
    </nav>

    <RouterView />
  </article>
</template>

<style scoped>
.tabs { display: flex; border-bottom: 2px solid #e5e7eb; }
.tab {
  padding: 8px 16px; text-decoration: none; color: #6b7280;
  border-bottom: 2px solid transparent; margin-bottom: -2px;
}
.tab.router-link-active {
  color: #2563eb; border-color: #2563eb; font-weight: 500;
}
</style>
```

Mỗi tab có URL riêng → bookmarkable + back/forward hoạt động.

## Mô tả & Giải thích

### Lợi ích layout system

1. **DRY**: header/footer/sidebar viết 1 lần.
2. **Tách logic**: layout component chỉ care cấu trúc, view chỉ care content.
3. **Performance**: layout giữ nguyên khi navigate giữa views cùng layout → không re-mount Header/Sidebar.
4. **State persistence**: state trong Header (open menu, search box) giữ qua navigation.

### Khi nào tách layout?

- Có **≥ 2 nhóm page** với layout khác hẳn (vd: marketing landing + dashboard).
- Auth pages cần khác (login/register thường không có header/footer).
- Admin có sidebar riêng.

App nhỏ: 1 App.vue với <RouterView /> là đủ.

### So sánh với Razor `_Layout.cshtml`

Razor:

```razor
@* _Layout.cshtml *@
<header>...</header>
@RenderBody()
<footer>...</footer>
```

```cshtml
@* About.cshtml *@
@{
    Layout = "_Layout";
}
<h1>About</h1>
```

Vue Router:

```vue
<!-- DefaultLayout.vue -->
<header>...</header>
<RouterView />
<footer>...</footer>
```

```javascript
{ path: '/about', component: About, parent: 'DefaultLayout' }   // via children
```

Cùng concept. Razor: `Layout` property trên view. Vue Router: route hierarchy.

### Common pitfall: Quên `<RouterView />` trong layout

```vue
<!-- AdminLayout.vue - SAI -->
<template>
  <AdminSidebar />
  <main>
    <!-- Quên <RouterView /> -->
  </main>
</template>
```

→ Click vào sub-route → URL đổi nhưng không render gì. **Luôn nhớ** `<RouterView />` cho cha có children.

### Reactive params trong layout

```vue
<!-- UserLayout.vue -->
<script setup>
import { watch } from 'vue';
import { useRoute } from 'vue-router';

const route = useRoute();
const user = ref(null);

// Fetch user khi id đổi
watch(() => route.params.id, async (id) => {
  user.value = await fetchUser(id);
}, { immediate: true });

provide('user', user);   // share xuống cho child views
</script>

<template>
  <div v-if="user">
    <header>{{ user.name }}</header>
    <nav>Tabs...</nav>
    <RouterView />
  </div>
</template>
```

Layout fetch user 1 lần, child tab nhận qua inject — không cần fetch lại trên mỗi tab.

## Code mẫu

### `src/router/index.js`

```javascript
import { createRouter, createWebHistory } from 'vue-router';

// Layouts
import DefaultLayout from '@/layouts/DefaultLayout.vue';
import AuthLayout from '@/layouts/AuthLayout.vue';
import AdminLayout from '@/layouts/AdminLayout.vue';

// Views
import HomeView from '@/views/HomeView.vue';
import AboutView from '@/views/AboutView.vue';
import LoginView from '@/views/auth/LoginView.vue';
import RegisterView from '@/views/auth/RegisterView.vue';

// Admin
import AdminDashboard from '@/views/admin/AdminDashboard.vue';
import AdminUsers from '@/views/admin/AdminUsers.vue';
import AdminUserDetail from '@/views/admin/AdminUserDetail.vue';

// User profile with tabs
import UserProfileLayout from '@/views/user/UserProfileLayout.vue';
import UserOverview from '@/views/user/UserOverview.vue';
import UserPosts from '@/views/user/UserPosts.vue';
import UserOrders from '@/views/user/UserOrders.vue';

import NotFoundView from '@/views/NotFoundView.vue';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/',
      component: DefaultLayout,
      children: [
        { path: '', name: 'home', component: HomeView },
        { path: 'about', name: 'about', component: AboutView },

        // User profile with nested tabs
        {
          path: 'users/:id(\\d+)',
          component: UserProfileLayout,
          props: true,
          children: [
            { path: '', redirect: { name: 'user-overview' } },
            { path: 'overview', name: 'user-overview', component: UserOverview, props: true },
            { path: 'posts', name: 'user-posts', component: UserPosts, props: true },
            { path: 'orders', name: 'user-orders', component: UserOrders, props: true },
          ],
        },
      ],
    },

    // Auth pages - different layout
    {
      path: '/auth',
      component: AuthLayout,
      children: [
        { path: '', redirect: { name: 'login' } },
        { path: 'login', name: 'login', component: LoginView },
        { path: 'register', name: 'register', component: RegisterView },
      ],
    },

    // Admin
    {
      path: '/admin',
      component: AdminLayout,
      children: [
        { path: '', name: 'admin-home', component: AdminDashboard },
        { path: 'users', name: 'admin-users', component: AdminUsers },
        { path: 'users/:id(\\d+)', name: 'admin-user-detail', component: AdminUserDetail, props: true },
      ],
    },

    { path: '/:pathMatch(.*)*', component: NotFoundView },
  ],
});

export default router;
```

### `src/layouts/DefaultLayout.vue`

```vue
<template>
  <div class="default-layout">
    <header>
      <RouterLink :to="{ name: 'home' }" class="brand">🚀 VHEC</RouterLink>
      <nav>
        <RouterLink :to="{ name: 'home' }">Home</RouterLink>
        <RouterLink :to="{ name: 'about' }">About</RouterLink>
        <RouterLink :to="{ name: 'admin-home' }">Admin</RouterLink>
        <RouterLink :to="{ name: 'login' }" class="btn">Login</RouterLink>
      </nav>
    </header>

    <main>
      <RouterView />
    </main>

    <footer>© 2026 VHEC</footer>
  </div>
</template>

<style scoped>
.default-layout { min-height: 100vh; display: flex; flex-direction: column; }
header {
  display: flex; justify-content: space-between; align-items: center;
  padding: 12px 24px; background: #1f2937; color: white;
}
.brand { color: white; text-decoration: none; font-weight: bold; font-size: 1.25rem; }
nav { display: flex; gap: 12px; align-items: center; }
nav a { color: #d1d5db; text-decoration: none; padding: 4px 12px; border-radius: 4px; }
nav a:hover { background: rgba(255,255,255,0.1); color: white; }
nav a.router-link-active { background: #2563eb; color: white; }
nav a.btn { background: #2563eb; }
main { flex: 1; padding: 24px; max-width: 1000px; width: 100%; margin: 0 auto; }
footer { padding: 16px; background: #f3f4f6; text-align: center; font-size: 14px; }
</style>
```

### `src/layouts/AuthLayout.vue`

```vue
<template>
  <div class="auth-layout">
    <div class="auth-card">
      <RouterLink to="/" class="brand">🚀 VHEC</RouterLink>
      <RouterView />
    </div>
  </div>
</template>

<style scoped>
.auth-layout {
  min-height: 100vh; display: flex; align-items: center; justify-content: center;
  background: linear-gradient(135deg, #2563eb, #7c3aed);
}
.auth-card {
  width: 100%; max-width: 400px; padding: 32px;
  background: white; border-radius: 12px;
  box-shadow: 0 20px 50px rgba(0,0,0,0.2);
}
.brand { display: block; text-align: center; font-size: 1.5rem; margin-bottom: 24px; text-decoration: none; color: #2563eb; }
</style>
```

### `src/layouts/AdminLayout.vue`

```vue
<template>
  <div class="admin-layout">
    <aside class="sidebar">
      <h2>Admin Panel</h2>
      <nav>
        <RouterLink :to="{ name: 'admin-home' }">📊 Dashboard</RouterLink>
        <RouterLink :to="{ name: 'admin-users' }">👥 Users</RouterLink>
      </nav>
      <RouterLink to="/" class="exit">← Exit Admin</RouterLink>
    </aside>

    <main>
      <header class="admin-header">
        <h1>Admin</h1>
      </header>
      <div class="admin-content">
        <RouterView />
      </div>
    </main>
  </div>
</template>

<style scoped>
.admin-layout { display: grid; grid-template-columns: 240px 1fr; min-height: 100vh; }
.sidebar {
  background: #1f2937; color: white; padding: 24px 16px;
  display: flex; flex-direction: column;
}
.sidebar h2 { margin: 0 0 16px; font-size: 1.1rem; color: #93c5fd; }
.sidebar nav { display: flex; flex-direction: column; gap: 4px; }
.sidebar a {
  color: #d1d5db; text-decoration: none; padding: 8px 12px; border-radius: 4px;
}
.sidebar a:hover { background: rgba(255,255,255,0.1); color: white; }
.sidebar a.router-link-active { background: #2563eb; color: white; }
.exit { margin-top: auto; }
.admin-header { padding: 16px 24px; background: white; border-bottom: 1px solid #e5e7eb; }
.admin-header h1 { margin: 0; }
.admin-content { padding: 24px; }
</style>
```

### `src/views/user/UserProfileLayout.vue`

```vue
<script setup>
import { ref, watch, provide } from 'vue';
import { useRoute } from 'vue-router';
import { fetchUser } from '@/data/users';

const props = defineProps({ id: String });
const route = useRoute();

const user = ref(null);
const loading = ref(true);

watch(() => props.id, async (id) => {
  loading.value = true;
  try {
    user.value = await fetchUser(id);
  } finally {
    loading.value = false;
  }
}, { immediate: true });

// Share xuống child tabs
provide('user', user);
</script>

<template>
  <article class="profile">
    <p v-if="loading">Loading...</p>

    <template v-else-if="user">
      <header class="profile-header">
        <img :src="user.avatar" :alt="user.name" />
        <div>
          <h1>{{ user.name }}</h1>
          <p>{{ user.email }}</p>
        </div>
      </header>

      <nav class="tabs">
        <RouterLink :to="{ name: 'user-overview', params: route.params }">Overview</RouterLink>
        <RouterLink :to="{ name: 'user-posts', params: route.params }">Posts</RouterLink>
        <RouterLink :to="{ name: 'user-orders', params: route.params }">Orders</RouterLink>
      </nav>

      <div class="tab-content">
        <RouterView />
      </div>
    </template>
  </article>
</template>

<style scoped>
.profile-header { display: flex; gap: 16px; align-items: center; margin-bottom: 16px; }
.profile-header img { width: 80px; height: 80px; border-radius: 50%; }
.profile-header h1 { margin: 0; }
.profile-header p { margin: 4px 0 0; color: #6b7280; }

.tabs { display: flex; border-bottom: 2px solid #e5e7eb; margin-bottom: 16px; }
.tabs a {
  padding: 8px 20px; text-decoration: none; color: #6b7280;
  border-bottom: 2px solid transparent; margin-bottom: -2px;
}
.tabs a.router-link-active { color: #2563eb; border-color: #2563eb; font-weight: 500; }
.tab-content { background: white; padding: 16px; border-radius: 8px; }
</style>
```

### `src/views/user/UserOverview.vue`

```vue
<script setup>
import { inject } from 'vue';
const user = inject('user');
</script>

<template>
  <div v-if="user">
    <h2>Overview</h2>
    <p><strong>Bio:</strong> {{ user.bio }}</p>
    <p><strong>Role:</strong> {{ user.role }}</p>
  </div>
</template>
```

### `src/views/user/UserPosts.vue`

```vue
<template>
  <div>
    <h2>Posts</h2>
    <ul>
      <li v-for="i in 5" :key="i">Post #{{ i }} của user này</li>
    </ul>
  </div>
</template>
```

### `src/views/user/UserOrders.vue`

```vue
<template>
  <div>
    <h2>Orders</h2>
    <ul>
      <li v-for="i in 3" :key="i">Order #{{ i }}</li>
    </ul>
  </div>
</template>
```

Tạo các view khác (LoginView, AdminDashboard...) đơn giản chỉ vài dòng.

`npm run dev` → test:
- `/` → DefaultLayout với HomeView.
- `/users/42` → DefaultLayout > UserProfileLayout (auto redirect `/overview`).
- `/users/42/posts` → same layout, body = Posts.
- `/auth/login` → AuthLayout (không có header/footer).
- `/admin` → AdminLayout với sidebar.

## Thực hành

### Bài 1 — Warm-up: Settings page với tabs (~25 phút)

Tạo route `/settings` với 3 sub-route:

- `/settings` → redirect `/settings/account`.
- `/settings/account` → AccountTab (form đổi email, password).
- `/settings/notifications` → NotificationsTab (checkboxes).
- `/settings/privacy` → PrivacyTab.

SettingsLayout có sidebar tabs bên trái, content bên phải.

### Bài 2 — Bài chính: E-commerce với 3 layout (~50 phút)

Tạo cấu trúc đầy đủ:

```
/                       → DefaultLayout > HomeView
/products               → DefaultLayout > ProductsView
/products/:id           → DefaultLayout > ProductDetailView
/cart                   → DefaultLayout > CartView
/checkout               → CheckoutLayout > CheckoutView (no header/footer)
/account                → AccountLayout
├── /profile            → ProfileTab
├── /orders             → OrdersTab
├── /addresses          → AddressesTab
└── /password           → PasswordTab
/login, /register       → AuthLayout
```

Yêu cầu:

1. 4 layouts: Default, Auth, Checkout, Account.
2. Mỗi layout có UI riêng phù hợp.
3. AccountLayout có sidebar với tabs (giống admin).
4. CheckoutLayout đơn giản: chỉ có logo + step indicator (không header/footer).

### Bài 3 — Thử thách: Nested deep (optional)

Build `/admin/users/42/orders/7/items`:

```
AdminLayout
  → AdminUsersLayout (UserList sidebar)
    → UserDetailLayout (tabs)
      → OrdersTab
        → OrderDetailLayout
          → ItemsList
```

5 cấp lồng nhau. Mỗi cấp có `<RouterView />`.

## Tự kiểm tra

- [ ] Tôi viết được nested route với `children`.
- [ ] Tôi nhớ đặt `<RouterView />` trong layout có children.
- [ ] Tôi tạo layout system: Default, Auth, Admin.
- [ ] Tôi dùng tabs system với nested route → URL phản ánh tab active.
- [ ] Tôi setup default child route với redirect hoặc empty path.
- [ ] Tôi share data từ cha xuống children qua `provide`/`inject`.

## Tham khảo

- Nested Routes: <https://router.vuejs.org/guide/essentials/nested-routes.html>
- Named Views: <https://router.vuejs.org/guide/essentials/named-views.html>

---

⬅ [Bài 2: Dynamic route & params](./02-dynamic-route-va-params.md) &nbsp;|&nbsp; ➡ [Bài 4: Navigation guard và bảo vệ route](./04-navigation-guard-bao-ve-route.md)
