# Giai đoạn 8 - Bài 5: Lazy Loading Route

## Mục tiêu

Bài cuối GĐ8 — tối ưu performance bằng route-level code splitting. Sau bài bạn sẽ:

- Hiểu **lazy route** — mỗi route 1 chunk JS riêng, chỉ tải khi cần.
- Sử dụng `() => import()` thay vì `import` thường.
- Sử dụng **`webpackChunkName`** comment để gom chunk.
- Verify chunk splitting trong production build.
- Combine **lazy route + Suspense** cho loading UX.
- Pattern **route preloading** — preload chunk khi user "có vẻ sắp click".
- Hoàn thành GĐ8 với app routing production-ready.

## Lý thuyết

### 1. Vấn đề: Bundle size khi nhiều route

Khi app có nhiều page với nhiều dependencies:

```javascript
// router/index.js
import HomeView from '@/views/HomeView.vue';
import DashboardView from '@/views/DashboardView.vue';      // → 200KB (charts)
import EditorView from '@/views/EditorView.vue';            // → 500KB (rich editor)
import AdminPanelView from '@/views/AdminPanelView.vue';    // → 300KB (admin libs)
```

Mọi import trên = bundle vào main JS file → user phải tải **2MB** chỉ để xem Home.

Đa số user không bao giờ vào Editor / Admin. Tại sao tải?

### 2. Lazy route — Dynamic import

Đổi `import` tĩnh thành function trả về `import()`:

```javascript
const router = createRouter({
  routes: [
    // ❌ Eager - tải hết khi app start
    { path: '/dashboard', component: DashboardView },

    // ✅ Lazy - chỉ tải khi navigate
    { path: '/dashboard', component: () => import('@/views/DashboardView.vue') },
  ],
});
```

Vite/Webpack tự tách `DashboardView` thành chunk riêng. Lần đầu vào `/dashboard` → tải chunk. Lần sau → cache.

### 3. Cấu trúc routes lazy

```javascript
import { createRouter, createWebHistory } from 'vue-router';

// Chỉ eager import cho trang đầu (Home) - cần render ngay
import HomeView from '@/views/HomeView.vue';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', name: 'home', component: HomeView },  // eager

    // Lazy
    { path: '/about', name: 'about', component: () => import('@/views/AboutView.vue') },
    { path: '/blog', name: 'blog', component: () => import('@/views/BlogView.vue') },
    { path: '/blog/:slug', name: 'blog-post', component: () => import('@/views/BlogPostView.vue') },
    { path: '/contact', name: 'contact', component: () => import('@/views/ContactView.vue') },

    // Admin - heavy
    { path: '/admin', component: () => import('@/views/admin/AdminLayout.vue') },
  ],
});
```

**Quy tắc**:
- **Home** (landing) thường eager — load ngay với main bundle.
- **Mọi route khác** lazy — tránh bloat initial bundle.

### 4. Verify chunk splitting

```powershell
npm run build
```

Xem thư mục `dist/assets/`:

```
dist/assets/
├── index-abc123.js          # main bundle (~50KB)
├── HomeView-def456.js       # eager - không có (gộp vào main)
├── AboutView-ghi789.js      # lazy chunk (~5KB)
├── BlogView-jkl012.js       # lazy chunk (~8KB)
├── AdminLayout-mno345.js    # lazy chunk (~30KB)
└── index-pqr678.css
```

Mỗi route lazy → 1 file `.js` riêng. Visit `/about` → browser tải `AboutView-ghi789.js`.

### 5. Combine với nested route

Mỗi cấp đều lazy:

```javascript
const routes = [
  {
    path: '/admin',
    component: () => import('@/layouts/AdminLayout.vue'),
    children: [
      { path: '', component: () => import('@/views/admin/Dashboard.vue') },
      { path: 'users', component: () => import('@/views/admin/Users.vue') },
      { path: 'orders', component: () => import('@/views/admin/Orders.vue') },
    ],
  },
];
```

User vào `/admin` lần đầu → tải `AdminLayout` + `Dashboard`. Click "Users" → tải `Users` chunk. Mỗi page chỉ tốn vài chục KB.

### 6. Group multiple components vào 1 chunk

Đôi khi muốn các route liên quan share 1 chunk (vd: tất cả admin):

#### Cách 1: Magic comment (Webpack/Vite)

```javascript
{
  path: '/admin',
  component: () => import(/* webpackChunkName: "admin" */ '@/layouts/AdminLayout.vue'),
  children: [
    { path: '', component: () => import(/* webpackChunkName: "admin" */ '@/views/admin/Dashboard.vue') },
    { path: 'users', component: () => import(/* webpackChunkName: "admin" */ '@/views/admin/Users.vue') },
  ],
}
```

Tất cả file có `webpackChunkName: "admin"` → gộp vào file `admin.js`.

#### Cách 2: Vite config (manual chunks)

```javascript
// vite.config.js
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          admin: [
            './src/layouts/AdminLayout.vue',
            './src/views/admin/Dashboard.vue',
            './src/views/admin/Users.vue',
          ],
          editor: [
            './src/views/EditorView.vue',
            './src/components/Editor/*',
          ],
        },
      },
    },
  },
});
```

Manual chunks giúp:
- Cache hit tốt (chunk ít đổi).
- Giảm số file (HTTP/2 vẫn nên 5-20 chunk thay vì 100).

### 7. Lazy + Suspense — Loading UX

```vue
<!-- App.vue -->
<template>
  <header>...</header>

  <RouterView v-slot="{ Component }">
    <Suspense>
      <component :is="Component" />
      <template #fallback>
        <div class="page-loader">⏳ Đang tải...</div>
      </template>
    </Suspense>
  </RouterView>
</template>
```

Khi navigate route lazy → trong khi tải chunk → hiện fallback. Sau khi tải → render component.

### 8. NProgress-style loading bar

Pattern: thanh progress nhỏ trên top khi navigate.

```vue
<!-- App.vue -->
<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';

const loading = ref(false);
const router = useRouter();

router.beforeEach(() => {
  loading.value = true;
});

router.afterEach(() => {
  setTimeout(() => loading.value = false, 200);
});
</script>

<template>
  <div v-if="loading" class="loading-bar"></div>
  <!-- ... -->
</template>

<style>
.loading-bar {
  position: fixed; top: 0; left: 0; right: 0;
  height: 3px; background: #2563eb;
  animation: load 1s ease-in-out infinite;
  z-index: 9999;
}
@keyframes load {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}
</style>
```

Cảm giác app rất responsive.

### 9. Preload chunk khi hover link

Nâng cao: preload chunk khi user **hover** vào RouterLink (vài trăm ms trước click).

```vue
<RouterLink
  :to="{ name: 'about' }"
  @mouseenter="preloadAbout"
>About</RouterLink>

<script setup>
function preloadAbout() {
  import('@/views/AboutView.vue');   // trigger tải
}
</script>
```

Khi user click thật → chunk đã tải xong → instant load.

Vue Router không native support nhưng dễ tự code. Lib `vue-router` 4 + `@vueuse/core` có sẵn helpers.

### 10. Error handling cho lazy load

Mạng mất khi đang tải chunk:

```javascript
router.onError((error) => {
  if (
    /failed to fetch dynamically imported module/i.test(error.message) ||
    /Loading chunk \d+ failed/i.test(error.message)
  ) {
    // App deployed new version, chunk URL changed
    window.location.reload();
  }
});
```

Pattern này quan trọng: khi deploy version mới (chunk hash đổi), user đang trên trang cũ click route mới → 404 chunk → reload page lấy version mới.

### 11. Pattern hoàn chỉnh

```javascript
// router/index.js
import { createRouter, createWebHistory } from 'vue-router';
import HomeView from '@/views/HomeView.vue';   // eager

const router = createRouter({
  history: createWebHistory(),
  routes: [
    // Eager - landing
    { path: '/', name: 'home', component: HomeView },

    // Lazy - main pages
    { path: '/about', component: () => import('@/views/AboutView.vue') },
    { path: '/contact', component: () => import('@/views/ContactView.vue') },

    // Group: auth pages
    {
      path: '/auth',
      component: () => import('@/layouts/AuthLayout.vue'),
      children: [
        { path: 'login', component: () => import('@/views/auth/LoginView.vue') },
        { path: 'register', component: () => import('@/views/auth/RegisterView.vue') },
      ],
    },

    // Group: admin (heavy)
    {
      path: '/admin',
      component: () => import('@/layouts/AdminLayout.vue'),
      meta: { requiresAuth: true, role: 'admin' },
      children: [
        { path: '', component: () => import('@/views/admin/Dashboard.vue') },
        { path: 'users', component: () => import('@/views/admin/Users.vue') },
      ],
    },

    {
      path: '/:pathMatch(.*)*',
      component: () => import('@/views/NotFoundView.vue'),
    },
  ],
});

router.beforeEach((to) => {
  // auth guard
});

router.afterEach((to) => {
  document.title = to.meta.title ?? 'App';
});

router.onError((err) => {
  if (/Loading chunk/i.test(err.message)) {
    window.location.reload();
  }
});

export default router;
```

## Mô tả & Giải thích

### Khi nào eager, khi nào lazy?

| Route | Eager hay Lazy? |
|---|---|
| Landing page (`/`) | **Eager** (need fast) |
| Auth pages | Lazy (ít user, không cần ngay) |
| Public pages (about, contact) | Lazy |
| Dashboard | Lazy (sau login mới vào) |
| Admin | Lazy (rất ít user) |
| Heavy editor / chart | **Bắt buộc lazy** |

Quy tắc: route nào **không xuất hiện trong 5s đầu** → lazy.

### Performance metrics — Đo lường

Trong DevTools → tab **Lighthouse**:

- **First Contentful Paint (FCP)**: thấp hơn khi bundle nhỏ.
- **Time to Interactive (TTI)**: thấp hơn nhiều với lazy.
- **Total Bundle Size**: chia nhỏ, tải on-demand.

Lazy route có thể giảm initial bundle **70-80%** trên app lớn.

### Caveat: Quá nhiều chunk → vấn đề HTTP

Nếu 1 trang vào cần tải 20 chunks → 20 HTTP request. HTTP/1.1 chỉ song song 6/host → bottleneck.

HTTP/2 (mặc định trên modern server) handles tốt. Vẫn nên gom chunks thông minh — không phải mọi component lazy.

Quy tắc:
- Component nhỏ (< 5KB) → đừng lazy.
- Component vừa (10-50KB) → lazy.
- Component lớn (> 100KB) → lazy bắt buộc.

### Loading state UX

```vue
<!-- ❌ Trang trắng khi load chunk -->
<RouterView />

<!-- ✅ Có loading hint -->
<Suspense>
  <RouterView />
  <template #fallback>
    <LoadingBar />
  </template>
</Suspense>
```

User không bao giờ thấy "khoảnh khắc trắng".

### So sánh với Blazor Server vs WASM

Blazor Server: mọi component pre-loaded ở server, gửi diff qua SignalR. Không cần lazy load như SPA.

Blazor WASM: có `[BlazorWebAssemblyLazyLoad]` cho assembly, nhưng phức tạp hơn Vue. Vue + Vite có DX tốt hơn.

## Code mẫu

Update `src/router/index.js` thành full lazy:

```javascript
import { createRouter, createWebHistory } from 'vue-router';
import HomeView from '@/views/HomeView.vue';   // eager
import { useAuth } from '@/composables/useAuth';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    // Landing - eager
    {
      path: '/',
      name: 'home',
      component: HomeView,
      meta: { title: 'Trang chủ' },
    },

    // Public lazy
    {
      path: '/about',
      name: 'about',
      component: () => import('@/views/AboutView.vue'),
      meta: { title: 'Giới thiệu' },
    },
    {
      path: '/contact',
      name: 'contact',
      component: () => import('@/views/ContactView.vue'),
      meta: { title: 'Liên hệ' },
    },
    {
      path: '/blog',
      name: 'blog',
      component: () => import('@/views/BlogView.vue'),
      meta: { title: 'Blog' },
    },
    {
      path: '/blog/:slug',
      name: 'blog-post',
      component: () => import('@/views/BlogPostView.vue'),
      props: true,
    },

    // Auth - grouped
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

    // Dashboard - requires auth
    {
      path: '/dashboard',
      name: 'dashboard',
      component: () => import('@/views/DashboardView.vue'),
      meta: { title: 'Dashboard', requiresAuth: true },
    },

    // Admin - grouped + requires admin
    {
      path: '/admin',
      component: () => import('@/layouts/AdminLayout.vue'),
      meta: { requiresAuth: true, role: 'admin' },
      children: [
        {
          path: '',
          name: 'admin-home',
          component: () => import('@/views/admin/Dashboard.vue'),
          meta: { title: 'Admin Dashboard' },
        },
        {
          path: 'users',
          name: 'admin-users',
          component: () => import('@/views/admin/Users.vue'),
          meta: { title: 'Admin Users' },
        },
        {
          path: 'reports',
          name: 'admin-reports',
          component: () => import('@/views/admin/Reports.vue'),
          meta: { title: 'Admin Reports' },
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
  const { isLoggedIn, user } = useAuth();

  if (to.meta.requiresAuth && !isLoggedIn.value) {
    return { name: 'login', query: { redirect: to.fullPath } };
  }
  if (to.meta.role && user.value?.role !== to.meta.role) {
    return { name: 'forbidden' };
  }
});

// Page title
router.afterEach((to) => {
  document.title = to.meta.title ? `${to.meta.title} | VHEC` : 'VHEC';
});

// Error retry on stale chunk
router.onError((err) => {
  if (/Loading chunk|Failed to fetch dynamically imported/i.test(err.message)) {
    console.warn('Stale chunk detected, reloading...');
    window.location.reload();
  }
});

export default router;
```

### `src/App.vue` với loading bar và Suspense

```vue
<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';

const loading = ref(false);
const router = useRouter();

router.beforeEach(() => {
  loading.value = true;
});

router.afterEach(() => {
  setTimeout(() => loading.value = false, 200);
});
</script>

<template>
  <div class="app">
    <!-- Loading bar -->
    <div v-if="loading" class="loading-bar"></div>

    <header>
      <RouterLink :to="{ name: 'home' }">🚀 VHEC</RouterLink>
      <nav>
        <RouterLink :to="{ name: 'home' }">Home</RouterLink>
        <RouterLink :to="{ name: 'about' }">About</RouterLink>
        <RouterLink :to="{ name: 'blog' }">Blog</RouterLink>
        <RouterLink :to="{ name: 'dashboard' }">Dashboard</RouterLink>
        <RouterLink :to="{ name: 'admin-home' }">Admin</RouterLink>
      </nav>
    </header>

    <main>
      <RouterView v-slot="{ Component, route }">
        <Suspense>
          <component :is="Component" :key="route.fullPath" />
          <template #fallback>
            <div class="page-loader">⏳ Đang tải...</div>
          </template>
        </Suspense>
      </RouterView>
    </main>
  </div>
</template>

<style scoped>
.app { min-height: 100vh; display: flex; flex-direction: column; }
.loading-bar {
  position: fixed; top: 0; left: 0; right: 0; height: 3px;
  background: linear-gradient(90deg, #2563eb, #7c3aed);
  animation: progress 1.5s ease-in-out infinite;
  z-index: 9999;
}
@keyframes progress {
  0%, 100% { transform: translateX(-100%); width: 30%; }
  50% { transform: translateX(50%); width: 60%; }
}

header { padding: 12px 24px; background: #1f2937; color: white; display: flex; gap: 16px; align-items: center; }
header > a { color: white; text-decoration: none; font-weight: bold; }
nav { display: flex; gap: 8px; }
nav a { color: #d1d5db; text-decoration: none; padding: 4px 12px; border-radius: 4px; }
nav a.router-link-active { background: #2563eb; color: white; }

main { flex: 1; padding: 24px; max-width: 1000px; width: 100%; margin: 0 auto; }

.page-loader {
  padding: 60px; text-align: center; color: #6b7280; font-size: 1.5rem;
}
</style>
```

`npm run build` → verify chunks splitting:

```powershell
Get-ChildItem dist/assets -Filter '*.js' | Sort-Object Length
```

Bạn sẽ thấy nhiều chunk nhỏ thay vì 1 file lớn.

## Thực hành

### Bài 1 — Warm-up: Convert tất cả route sang lazy (~15 phút)

Mở `src/router/index.js` của project. Convert mọi `import X from '@/views/X.vue'` thành `() => import('@/views/X.vue')`. Trừ HomeView (giữ eager).

Build và verify:

```powershell
npm run build
ls dist/assets/*.js
```

Đếm số chunk. So với trước (chỉ 1 file).

### Bài 2 — Bài chính: Build app với loading UX hoàn chỉnh (~40 phút)

Yêu cầu:

1. **Lazy hết** trừ HomeView.
2. **Loading bar** top khi navigate (như NProgress).
3. **Suspense fallback** cho lazy route.
4. **Smooth scroll** to top khi đổi page.
5. **Page title** auto theo meta.
6. **Error handler** retry khi chunk fail.
7. **Preload on hover** cho RouterLink ở top nav.

Code preload:

```vue
<template>
  <RouterLink
    :to="{ name: 'about' }"
    @mouseenter="preloadView('about')"
  >
    About
  </RouterLink>
</template>

<script setup>
const preloaders = {
  about: () => import('@/views/AboutView.vue'),
  blog: () => import('@/views/BlogView.vue'),
  dashboard: () => import('@/views/DashboardView.vue'),
};

function preloadView(name) {
  preloaders[name]?.();
}
</script>
```

Test trong Chrome → Network tab → throttle "Slow 3G" → hover link → thấy chunk tải. Click → load instant.

### Bài 3 — Thử thách: Lighthouse score (optional)

Build production:

```powershell
npm run build
npm run preview
```

Mở `http://localhost:4173` → Chrome DevTools → tab **Lighthouse** → "Analyze page load" (Mobile).

Mục tiêu:
- **Performance**: ≥ 90.
- **First Contentful Paint**: < 1.5s.
- **Time to Interactive**: < 3s.

Nếu chưa đạt:
- Compress images.
- Lazy components nặng (modal, chart).
- Inline critical CSS.
- Bật gzip/brotli ở server.

## Tự kiểm tra

- [ ] Tôi viết route lazy: `component: () => import('...')`.
- [ ] Tôi thấy nhiều chunk trong `dist/assets/` sau build.
- [ ] Tôi giữ HomeView eager.
- [ ] Tôi dùng Suspense fallback cho lazy route.
- [ ] Tôi setup loading bar UX.
- [ ] Tôi handle stale chunk error với `router.onError`.
- [ ] Tôi biết khi nào nên gộp chunks (admin group).

## Kết thúc Giai đoạn 8 🎉

Bạn đã có:
- **Routing đầy đủ** — multi-page SPA.
- **Dynamic + nested routes** — flexible URL structure.
- **Auth guards** — bảo vệ pages.
- **Lazy load** — performance tối ưu.

→ App của bạn giờ là 1 SPA production-ready ở mức cơ bản. Chỉ còn thiếu **state management toàn app** (GĐ9) và **API integration thực** (GĐ10) là đủ build product.

**Bước kế** — [Giai đoạn 9: Pinia State Management](../09-state-management-voi-pinia/). Quản lý state global (user, cart, theme) trong store tập trung — như Redux nhưng đơn giản hơn nhiều.

## Tham khảo

- Lazy Loading Routes: <https://router.vuejs.org/guide/advanced/lazy-loading.html>
- Code Splitting (Vite): <https://vitejs.dev/guide/features.html#dynamic-import>
- Rollup manual chunks: <https://rollupjs.org/configuration-options/#output-manualchunks>

---

⬅ [Bài 4: Navigation guard](./04-navigation-guard-bao-ve-route.md) &nbsp;|&nbsp; ➡ [Giai đoạn 9 — State management với Pinia](../09-state-management-voi-pinia/01-vi-sao-can-pinia.md)
