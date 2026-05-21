# Giai đoạn 8 - Bài 1: Cài đặt Vue Router và route cơ bản

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **client-side routing** trong SPA và khác biệt so với navigation truyền thống.
- Cài đặt **Vue Router 4** vào project.
- Cấu hình route đơn giản trong `src/router/index.js`.
- Sử dụng **`<RouterLink>`** thay cho `<a href>`.
- Sử dụng **`<RouterView>`** để render component theo route.
- Hiểu khác biệt **`history`** mode vs **`hash`** mode.
- Programmatic navigation với **`useRouter()`** và **`useRoute()`**.
- So sánh với **ASP.NET Routing** và **Blazor `@page`**.

## Lý thuyết

### 1. Client-side routing là gì?

#### Multi-page Application (MPA) — truyền thống

```
User click link /about
  ↓
Browser: GET /about
  ↓
Server: trả HTML mới
  ↓
Browser: reload toàn trang (flash trắng)
```

Razor Pages, MVC, mỗi page là 1 request riêng.

#### Single-page Application (SPA) — Vue/React/Angular

```
User click link /about
  ↓
JS chặn navigation, không gửi request server
  ↓
JS: thay đổi component đang render
  ↓
URL bar đổi → không reload
```

Mượt như native app. Đây là cái Vue Router làm.

### 2. Vue Router 4 là gì?

**Vue Router** = thư viện routing **chính thức** của Vue 3.

```bash
npm install vue-router@4
```

Chức năng:
- Map URL → component.
- Navigate giữa các "page" mà không reload.
- Pass params/query qua URL.
- Nested routes (parent-child).
- Navigation guards (auth, permissions).
- Lazy load chunk.

### 3. Hai mode: `history` vs `hash`

#### `createWebHistory()` — Mode `history` (RECOMMENDED)

URL bình thường:

```
http://localhost:5173/users/42
http://localhost:5173/about
```

Cần server config: mọi 404 → trả `index.html` (vì server không có file `/users/42`).

Vite dev server tự xử lý. Production: Nginx/Apache cần rewrite rule.

#### `createWebHashHistory()` — Mode `hash`

URL có dấu `#`:

```
http://localhost:5173/#/users/42
http://localhost:5173/#/about
```

Phần sau `#` không gửi lên server → không cần config. Dùng cho:
- Static hosting đơn giản (GitHub Pages free tier).
- Embedded app.

URL "xấu" hơn, ít chuẩn cho SEO → đa số dùng `history`.

### 4. Cài đặt và setup

#### Bước 1: Install

```powershell
cd vue-tutorial
npm install vue-router@4
```

#### Bước 2: Tạo `src/router/index.js`

```javascript
import { createRouter, createWebHistory } from 'vue-router';

import HomeView from '@/views/HomeView.vue';
import AboutView from '@/views/AboutView.vue';
import ContactView from '@/views/ContactView.vue';

const routes = [
  { path: '/', name: 'home', component: HomeView },
  { path: '/about', name: 'about', component: AboutView },
  { path: '/contact', name: 'contact', component: ContactView },
];

const router = createRouter({
  history: createWebHistory(),
  routes,
});

export default router;
```

#### Bước 3: Đăng ký vào app — `src/main.js`

```javascript
import { createApp } from 'vue';
import App from './App.vue';
import router from './router';

const app = createApp(App);
app.use(router);
app.mount('#app');
```

#### Bước 4: Tạo các view components

Tạo folder `src/views/`:

```vue
<!-- src/views/HomeView.vue -->
<template>
  <main>
    <h1>🏠 Trang chủ</h1>
    <p>Chào mừng đến với app Vue!</p>
  </main>
</template>
```

```vue
<!-- src/views/AboutView.vue -->
<template>
  <main>
    <h1>ℹ Giới thiệu</h1>
    <p>Đây là trang About.</p>
  </main>
</template>
```

```vue
<!-- src/views/ContactView.vue -->
<template>
  <main>
    <h1>📧 Liên hệ</h1>
    <p>Email: hello@vhec.vn</p>
  </main>
</template>
```

> **Quy ước**: file trong `src/views/` là **trang** (page-level), trong `src/components/` là **component tái sử dụng**. Một số project dùng `pages/` thay cho `views/`.

#### Bước 5: Setup `App.vue`

```vue
<script setup>
// Không cần import gì - RouterLink, RouterView là global khi cài router
</script>

<template>
  <header>
    <nav>
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/about">About</RouterLink>
      <RouterLink to="/contact">Contact</RouterLink>
    </nav>
  </header>

  <RouterView />
</template>

<style scoped>
nav { display: flex; gap: 16px; padding: 12px; background: #1f2937; }
nav a { color: white; text-decoration: none; }
nav a.router-link-active { font-weight: bold; color: #fbbf24; }
</style>
```

Chạy `npm run dev` → click các link, URL đổi nhưng page không reload.

### 5. `<RouterLink>` thay cho `<a>`

```vue
<!-- ❌ Reload trang -->
<a href="/about">About</a>

<!-- ✅ SPA navigation -->
<RouterLink to="/about">About</RouterLink>
```

`<RouterLink>` render ra `<a>` thật nhưng intercept click.

#### Cú pháp `to`

```vue
<!-- String path -->
<RouterLink to="/about">About</RouterLink>

<!-- Object - dùng route name (RECOMMENDED) -->
<RouterLink :to="{ name: 'about' }">About</RouterLink>

<!-- Object - với params/query -->
<RouterLink :to="{ name: 'user', params: { id: 42 } }">User 42</RouterLink>
<RouterLink :to="{ path: '/search', query: { q: 'vue', page: 2 } }">Search</RouterLink>
```

**Khuyến nghị**: dùng `:to="{ name: ... }"` thay vì string path. Khi đổi URL pattern → chỉ sửa router config, không phải mọi link.

#### Active link styling

Vue Router tự thêm class:
- `router-link-active`: route match (bao gồm cha với children active).
- `router-link-exact-active`: route match chính xác.

```css
nav a.router-link-active { color: yellow; }
nav a.router-link-exact-active { font-weight: bold; }
```

Custom class:

```vue
<RouterLink to="/about" active-class="my-active" exact-active-class="my-exact">
  About
</RouterLink>
```

### 6. `<RouterView>` — Nơi render route component

```vue
<template>
  <Header />
  <RouterView />     <!-- ← component của route hiện tại render ở đây -->
  <Footer />
</template>
```

Khi navigate `/about` → `AboutView.vue` được mount vào `<RouterView>`. Khi sang `/contact` → `ContactView.vue` thay thế.

#### Truyền prop vào view

```vue
<RouterView v-slot="{ Component }">
  <component :is="Component" :user="currentUser" />
</RouterView>
```

Ít dùng — thường data lấy qua composable/store.

### 7. Programmatic navigation — `useRouter()` và `useRoute()`

#### `useRouter()` — Navigate trong code

```vue
<script setup>
import { useRouter } from 'vue-router';

const router = useRouter();

function goHome() {
  router.push('/');                                    // string
  router.push({ name: 'home' });                       // object
  router.push({ name: 'user', params: { id: 42 } });
  router.push({ path: '/search', query: { q: 'abc' } });
}

function goBack() {
  router.back();   // window.history.back()
}

function goForward() {
  router.forward();
}

function replaceUrl() {
  router.replace('/login');   // KHÔNG thêm vào history (back không quay về)
}
</script>

<template>
  <button @click="goHome">Home</button>
  <button @click="goBack">Back</button>
</template>
```

#### `useRoute()` — Đọc route hiện tại

```vue
<script setup>
import { useRoute } from 'vue-router';

const route = useRoute();

console.log(route.path);       // '/users/42'
console.log(route.name);       // 'user'
console.log(route.params);     // { id: '42' }
console.log(route.query);      // { tab: 'profile' }
console.log(route.fullPath);   // '/users/42?tab=profile'
console.log(route.hash);       // '#section-2'
console.log(route.meta);       // { requiresAuth: true } (sẽ học Bài 4)
</script>
```

`route` là **reactive** — đổi khi navigate. Dùng được trong `computed`/`watch`.

```vue
<script setup>
import { computed } from 'vue';
import { useRoute } from 'vue-router';

const route = useRoute();
const isHome = computed(() => route.name === 'home');
</script>
```

### 8. Catch-all route — 404

```javascript
const routes = [
  { path: '/', name: 'home', component: HomeView },
  { path: '/about', name: 'about', component: AboutView },

  // 404 - đặt CUỐI cùng
  { path: '/:pathMatch(.*)*', name: 'not-found', component: NotFoundView },
];
```

```vue
<!-- NotFoundView.vue -->
<template>
  <main>
    <h1>404</h1>
    <p>Trang không tồn tại</p>
    <RouterLink to="/">Về trang chủ</RouterLink>
  </main>
</template>
```

URL `/asdfgh` → render NotFoundView.

### 9. Redirect

```javascript
const routes = [
  { path: '/', redirect: '/home' },
  { path: '/home', component: HomeView },

  // Redirect với object
  { path: '/old-about', redirect: { name: 'about' } },

  // Redirect dynamic (function)
  { path: '/profile', redirect: (to) => ({
    name: 'user',
    params: { id: currentUserId },
  })},
];
```

### 10. So sánh với .NET / Blazor

#### ASP.NET Razor Pages

```
Pages/
├── Index.cshtml         → /
├── About.cshtml         → /about
├── Users/
│   ├── Index.cshtml     → /users
│   └── Details.cshtml   → /users/details
```

File-based routing — Vue Router là **config-based** (khai báo trong code).

#### Blazor

```razor
@page "/about"
@page "/about/{id:int}"
```

Decorator `@page` ở mỗi component.

Vue Router config trung tâm → dễ quản lý hơn khi route phức tạp.

```javascript
// vue-router
const routes = [
  { path: '/', component: Home },
  { path: '/about', component: About },
  { path: '/users/:id', component: UserDetail },
];
```

### 11. Pattern: Layout cố định + view thay đổi

```vue
<!-- App.vue -->
<template>
  <Header />
  <Sidebar />
  <main class="content">
    <RouterView />        <!-- chỉ phần này thay đổi -->
  </main>
  <Footer />
</template>
```

Header/Sidebar/Footer giữ nguyên khi navigate → state (mở/đóng menu, scroll position của sidebar) được giữ.

## Mô tả & Giải thích

### Workflow tạo trang mới

1. Tạo `src/views/MyPage.vue`.
2. Thêm vào `src/router/index.js`:
   ```javascript
   { path: '/my-page', name: 'my-page', component: MyPage }
   ```
3. Thêm link trong `App.vue`:
   ```vue
   <RouterLink :to="{ name: 'my-page' }">My Page</RouterLink>
   ```
4. Test navigate.

Đó là toàn bộ. Không cần edit Nginx/Apache config (như Razor Pages).

### History mode + Production deploy

Khi deploy:

```
http://example.com/users/42
```

User F5 reload → Nginx tìm file `/users/42` trong thư mục → 404.

**Fix**: config Nginx:

```nginx
location / {
  try_files $uri $uri/ /index.html;
}
```

Apache (`.htaccess`):

```apache
RewriteEngine On
RewriteBase /
RewriteRule ^index\.html$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.html [L]
```

Mọi static host SPA-aware (Netlify, Vercel) tự config.

### Khi gặp `Failed to fetch dynamically imported module`

Khi deploy version mới + user đang trên trang cũ → click route mới → lazy chunk URL cũ không còn → error.

Pattern fix:

```javascript
router.onError((error) => {
  if (/Failed to fetch dynamically imported/.test(error.message)) {
    window.location.reload();   // force reload
  }
});
```

### So sánh: vue-router vs Next.js routing

Next.js (React) dùng **file-based routing** — folder structure quyết định route:

```
pages/
├── index.tsx           → /
├── about.tsx           → /about
└── users/
    └── [id].tsx        → /users/:id
```

Nuxt (Vue) cũng file-based.

Vue Router thuần — **config-based**. Trade-off:
- File-based: ít boilerplate, ít phải nhớ.
- Config-based: linh hoạt hơn (nhiều route → 1 component, lazy custom, redirect phức tạp).

Khóa này dùng vue-router thuần. Sau khoá học Nuxt là next step.

## Code mẫu

### `src/router/index.js`

```javascript
import { createRouter, createWebHistory } from 'vue-router';

import HomeView from '@/views/HomeView.vue';
import AboutView from '@/views/AboutView.vue';
import ContactView from '@/views/ContactView.vue';
import NotFoundView from '@/views/NotFoundView.vue';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', name: 'home', component: HomeView },
    { path: '/about', name: 'about', component: AboutView },
    { path: '/contact', name: 'contact', component: ContactView },

    // Redirect
    { path: '/home', redirect: { name: 'home' } },

    // 404
    { path: '/:pathMatch(.*)*', name: 'not-found', component: NotFoundView },
  ],

  // Scroll behavior: về đầu trang khi navigate (UX)
  scrollBehavior(to, from, savedPosition) {
    return savedPosition ?? { top: 0, behavior: 'smooth' };
  },
});

export default router;
```

### `src/main.js`

```javascript
import './assets/main.css';
import { createApp } from 'vue';
import App from './App.vue';
import router from './router';

const app = createApp(App);
app.use(router);
app.mount('#app');
```

### `src/App.vue`

```vue
<script setup>
import { useRouter, useRoute } from 'vue-router';

const router = useRouter();
const route = useRoute();
</script>

<template>
  <div class="app">
    <header>
      <div class="brand">🚀 VHEC</div>
      <nav>
        <RouterLink :to="{ name: 'home' }">Home</RouterLink>
        <RouterLink :to="{ name: 'about' }">About</RouterLink>
        <RouterLink :to="{ name: 'contact' }">Contact</RouterLink>
      </nav>
    </header>

    <main>
      <RouterView v-slot="{ Component, route: r }">
        <Transition name="fade" mode="out-in">
          <component :is="Component" :key="r.fullPath" />
        </Transition>
      </RouterView>
    </main>

    <footer>
      <p>Current route: <code>{{ route.fullPath }}</code></p>
      <p>Name: <code>{{ route.name }}</code></p>
      <button @click="router.back()">← Back</button>
      <button @click="router.forward()">Forward →</button>
    </footer>
  </div>
</template>

<style>
* { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, sans-serif; }
.app { min-height: 100vh; display: flex; flex-direction: column; }

header {
  display: flex; justify-content: space-between; align-items: center;
  padding: 16px 24px; background: #1f2937; color: white;
}
.brand { font-size: 1.25rem; font-weight: bold; }
nav { display: flex; gap: 16px; }
nav a { color: #d1d5db; text-decoration: none; padding: 4px 12px; border-radius: 4px; }
nav a:hover { background: rgba(255,255,255,0.1); color: white; }
nav a.router-link-active { background: #2563eb; color: white; }

main { flex: 1; padding: 24px; max-width: 800px; margin: 0 auto; width: 100%; }

footer {
  background: #f3f4f6; padding: 12px 24px;
  border-top: 1px solid #e5e7eb; font-size: 14px;
}
code { background: white; padding: 2px 6px; border-radius: 4px; }
button { padding: 4px 12px; margin: 0 4px; cursor: pointer; }

.fade-enter-active, .fade-leave-active { transition: opacity 0.2s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>
```

### `src/views/HomeView.vue`

```vue
<script setup>
import { useRouter } from 'vue-router';

const router = useRouter();

function goToAbout() {
  router.push({ name: 'about' });
}
</script>

<template>
  <article>
    <h1>🏠 Trang chủ</h1>
    <p>Chào mừng đến với app Vue + Router demo!</p>
    <button @click="goToAbout">Đi sang About (programmatic)</button>
    <p>
      Hoặc click
      <RouterLink :to="{ name: 'contact' }">Contact</RouterLink>
      (RouterLink).
    </p>
  </article>
</template>
```

### `src/views/AboutView.vue`

```vue
<template>
  <article>
    <h1>ℹ Giới thiệu</h1>
    <p>Khoá học Vue 3 cho dev .NET</p>
    <ul>
      <li>HTML / CSS / JavaScript căn bản</li>
      <li>Vue 3 từ A → Z</li>
      <li>Project kết nối .NET API</li>
    </ul>
  </article>
</template>
```

### `src/views/ContactView.vue`

```vue
<template>
  <article>
    <h1>📧 Liên hệ</h1>
    <p>Email: <a href="mailto:hello@vhec.vn">hello@vhec.vn</a></p>
    <p>GitHub: <a href="https://github.com" target="_blank">github.com</a></p>
  </article>
</template>
```

### `src/views/NotFoundView.vue`

```vue
<template>
  <article class="not-found">
    <h1>🚫 404</h1>
    <p>Trang không tồn tại.</p>
    <RouterLink :to="{ name: 'home' }">← Về trang chủ</RouterLink>
  </article>
</template>

<style scoped>
.not-found { text-align: center; padding: 80px 20px; }
.not-found h1 { font-size: 6rem; margin: 0; color: #ef4444; }
</style>
```

`npm run dev` → click các link, gõ URL không tồn tại → 404 hiện.

## Thực hành

### Bài 1 — Warm-up: Cài Router + 3 trang (~20 phút)

Thực hiện theo các bước phía trên. Verify:

- [ ] Click "About" → URL đổi `/about` nhưng KHÔNG reload trang.
- [ ] DevTools Network → tab JS: lần đầu load, không có request mới khi navigate.
- [ ] Active link có style highlight.
- [ ] Click "Back" trên browser → quay về Home.
- [ ] Gõ URL `/asdf` → 404 page.
- [ ] Click logo → về Home (set `<RouterLink :to="{name:'home'}">` cho logo).

### Bài 2 — Bài chính: Mini Blog với 5 trang (~40 phút)

Tạo cấu trúc:

```
src/views/
├── HomeView.vue       → / (banner + featured posts)
├── BlogView.vue       → /blog (list posts)
├── AboutView.vue      → /about
├── ContactView.vue    → /contact (form)
└── NotFoundView.vue   → 404
```

**Yêu cầu**:

1. `HomeView`: hero section + 3 featured post cards (data hardcode). Click card → navigate `/blog`.

2. `BlogView`: list 6 posts với title, date, excerpt, button "Read more" (chưa navigate được — bài kế tiếp).

3. `ContactView`: form (Name, Email, Message). Submit → alert + `router.push('/')`.

4. `App.vue`:
   - Header với logo + nav 4 link.
   - Footer với copyright + social links.
   - Sticky header.

5. Đảm bảo:
   - Tất cả routes có `name`.
   - Dùng `<RouterLink :to="{ name: ... }">` thay vì string path.
   - Active link có style rõ ràng.
   - 404 page hoạt động.

6. Bonus: thêm `scrollBehavior` để scroll-to-top khi đổi trang.

### Bài 3 — Thử thách: Loading indicator (optional)

Khi navigate giữa route, hiện thanh loading nhỏ trên cùng (như NProgress trên Vue docs):

```vue
<script setup>
import { useRouter } from 'vue-router';
import { ref } from 'vue';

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
```

(`beforeEach`/`afterEach` là navigation guards — Bài 4.)

## Tự kiểm tra

- [ ] Tôi cài được Vue Router và cấu hình route đầu tiên.
- [ ] Tôi dùng `<RouterLink :to="{ name: 'x' }">` thay cho `<a>`.
- [ ] Tôi đặt `<RouterView />` ở vị trí nội dung động.
- [ ] Tôi navigate programmatic với `router.push()`.
- [ ] Tôi đọc route hiện tại với `useRoute()`.
- [ ] Tôi tạo route 404 với pattern `'/:pathMatch(.*)*'`.
- [ ] Tôi hiểu history mode cần server config khi deploy.

## Tham khảo

- Vue Router docs: <https://router.vuejs.org/>
- Getting started: <https://router.vuejs.org/guide/>
- `<RouterLink>` API: <https://router.vuejs.org/api/#RouterLink>
- HTML5 history mode: <https://router.vuejs.org/guide/essentials/history-mode.html>

---

⬅ [Giai đoạn 7 - Bài 7: Form validation](../07-components-va-composition-api/07-form-validation-co-ban.md) &nbsp;|&nbsp; ➡ [Bài 2: Dynamic route và params](./02-dynamic-route-va-params.md)
