# Giai đoạn 5 - Bài 4: Cấu trúc project Vue và Single File Component (SFC)

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu vai trò **từng file/folder** trong Vue project.
- Phân biệt `public/` vs `src/assets/`.
- Hiểu **Single File Component (.vue)** — đặc sản của Vue.
- Phân biệt 3 block `<script>`, `<template>`, `<style>`.
- Hiểu `<script setup>` vs Options API cũ — biết tại sao `<script setup>` là chuẩn 2026.
- Sử dụng **CSS scoped** và **CSS modules**.
- Biết quy ước đặt tên component (PascalCase) và file (PascalCase hoặc kebab-case).

## Lý thuyết

### 1. Cấu trúc project Vue đầy đủ

Sau khi tạo project với `npm create vue@latest`:

```
vue-tutorial/
├── .vscode/                       # config VS Code (workspace level)
│   └── extensions.json            # đề xuất extension cho team
│
├── public/                        # static assets - copy y nguyên vào dist/
│   └── favicon.ico                # icon tab
│
├── src/                           # ⭐ TOÀN BỘ source code app
│   ├── assets/                    # assets cần build (CSS, ảnh được import vào component)
│   │   ├── base.css
│   │   ├── main.css
│   │   └── logo.svg
│   ├── components/                # các Vue component reusable
│   │   ├── HelloWorld.vue
│   │   ├── TheWelcome.vue
│   │   └── icons/                 # group icon components
│   │       ├── IconCommunity.vue
│   │       └── ...
│   ├── App.vue                    # root component - cha của tất cả
│   └── main.js                    # entry JS - tạo Vue app, mount vào DOM
│
├── .editorconfig                  # config indent/EOL cho editor
├── .gitattributes
├── .gitignore                     # bỏ qua node_modules, dist
├── .prettierrc.json               # config Prettier
├── eslint.config.js               # config ESLint
├── index.html                     # ⭐ HTML template gốc - mọi thứ inject vào đây
├── jsconfig.json                  # IDE/IntelliSense config (JS path mapping)
├── package.json                   # ⭐ metadata + scripts + dependencies
├── package-lock.json
├── README.md
├── vite.config.js                 # ⭐ Vite build config
└── node_modules/                  # dependencies tải về (KHÔNG commit)
```

### 2. Vai trò từng file/folder

#### `index.html` — Template HTML

```html
<!DOCTYPE html>
<html lang="">
  <head>
    <meta charset="UTF-8">
    <link rel="icon" href="/favicon.ico">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vite App</title>
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

- Vue mount toàn bộ app vào `<div id="app">`.
- Script `/src/main.js` là entry point.
- Đây là **file HTML duy nhất** trong cả app (vì là SPA).
- Khi build, Vite tự inject CSS/JS bundle vào file này.

#### `src/main.js` — Entry point JavaScript

```javascript
import './assets/main.css';
import { createApp } from 'vue';
import App from './App.vue';

createApp(App).mount('#app');
```

3 dòng nhưng là **trái tim của app**:

1. Import CSS global.
2. Tạo Vue app instance từ component gốc `App.vue`.
3. Mount vào `#app` của `index.html`.

Sau này khi thêm Router, Pinia, axios → cấu hình ở đây (sẽ học GĐ8+).

#### `src/App.vue` — Root component

Component gốc của app. Mọi component khác là con/cháu của nó.

#### `src/components/` — Component reusable

Mỗi file `.vue` là 1 component. Quy ước:
- Tên file **PascalCase**: `UserCard.vue`, `NavBar.vue`.
- Tên component (trong template) cũng PascalCase: `<UserCard />`.
- Component dùng riêng cho 1 page → đặt cạnh page.
- Component dùng chung nhiều nơi → đặt trong `components/`.

#### `src/assets/` vs `public/`

| | `src/assets/` | `public/` |
|---|---|---|
| Khi nào | Import từ JS/CSS | Tham chiếu trực tiếp qua path |
| Build | **Bundler xử lý** (hash, optimize) | Copy y nguyên |
| Path | `import logo from '@/assets/logo.png'` | `/logo.png` (gốc absolute) |
| Use case | Logo, ảnh component, SCSS | favicon, robots.txt, manifest.json |

**Quy tắc**:
- Ảnh hay dùng trong component → `src/assets/`.
- File phải có URL cố định (favicon, OG image, sitemap) → `public/`.

#### `vite.config.js` — Cấu hình Vite

Đã xem ở Bài 3. Quan trọng: alias `@` = `src/`.

#### `package.json`

Đã xem. Chú ý phần `scripts` và `dependencies`.

#### `eslint.config.js` và `.prettierrc.json`

Cấu hình tool quality code. Không cần đụng tới lúc đầu — chấp nhận default.

### 3. Single File Component — SFC (.vue file)

Đây là **đặc sản** của Vue. 1 file `.vue` chứa **3 block**:

```vue
<script setup>
// JavaScript / TypeScript - logic
</script>

<template>
  <!-- HTML - markup -->
</template>

<style scoped>
/* CSS - styling */
</style>
```

#### Vì sao 1 file thay vì 3 file?

Trong .NET/Blazor:

```
Counter.razor       ← markup + @code
Counter.razor.cs    ← code-behind (optional)
Counter.razor.css   ← scoped CSS
```

Vue gộp 3 thứ vào 1 file `.vue`. Lý do:

- **Cohesion** — code/markup/style của 1 component nằm gần nhau, dễ hiểu.
- **Scoped CSS** — CSS chỉ ảnh hưởng template trong cùng file.
- **Type safety** — TS hiểu được template tham chiếu data từ script.

#### So sánh với JSX (React)

```jsx
// React JSX - script và markup TRỘN
export default function Counter() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <h1>{count}</h1>
      <button onClick={() => setCount(count + 1)}>+</button>
    </div>
  );
}
// CSS thường ở file riêng .css hoặc CSS-in-JS
```

Vue SFC giữ 3 thứ **tách biệt nhưng cùng file** — middle ground. Dev .NET thấy gần Blazor hơn.

### 4. Block `<script>` — Logic

#### `<script setup>` — Cú pháp mới (RECOMMENDED 2026)

```vue
<script setup>
import { ref, computed } from 'vue';

const count = ref(0);
const doubled = computed(() => count.value * 2);

function increment() {
  count.value++;
}
</script>
```

**Đặc tính**:

- Mọi thứ khai báo ở top-level → **tự động expose** cho template.
- Không cần `return { ... }` như Composition API thường.
- Không có `this` — không nhầm lẫn.
- Cú pháp gọn nhất, idiomatic Vue 3.

→ Khóa này **luôn dùng `<script setup>`**.

#### Composition API thường (verbose hơn)

```vue
<script>
import { ref, computed } from 'vue';

export default {
  setup() {
    const count = ref(0);
    const doubled = computed(() => count.value * 2);

    function increment() {
      count.value++;
    }

    return { count, doubled, increment };   // phải return
  },
};
</script>
```

Đây là cú pháp Vue 3.0 ban đầu, trước khi có `<script setup>` (3.2+). Bạn sẽ gặp khi đọc code/tutorial cũ. Khóa này không dùng.

#### Options API (Vue 2 / Vue 3 cũ)

```vue
<script>
export default {
  data() {
    return {
      count: 0,
    };
  },
  computed: {
    doubled() { return this.count * 2; }
  },
  methods: {
    increment() { this.count++; }
  },
};
</script>
```

Pattern này còn nhiều trong code Vue 2. Vue 3 vẫn support nhưng **không khuyên dùng cho code mới**. Khi đọc code legacy, biết để hiểu.

> Tóm: **Khóa này dùng `<script setup>` từ đầu đến cuối**.

### 5. Block `<template>` — HTML markup

```vue
<template>
  <div class="counter">
    <h1>{{ count }}</h1>
    <button @click="increment">+</button>
  </div>
</template>
```

Đặc điểm:

- HTML thuần + **directive Vue** (`v-if`, `v-for`, `v-model`, `:bind`, `@event`).
- Mỗi component **chỉ có 1 `<template>`** trong file.
- Vue 2 yêu cầu **1 root element**, Vue 3 cho phép **nhiều root** (fragment).

Vue 3 hợp lệ:

```vue
<template>
  <header>...</header>
  <main>...</main>
  <footer>...</footer>
</template>
```

Vue 2 phải bọc:

```vue
<template>
  <div>
    <header>...</header>
    ...
  </div>
</template>
```

### 6. Block `<style>` — CSS

```vue
<style scoped>
.counter {
  padding: 16px;
}
</style>
```

#### `scoped` attribute — Đặc sản Vue

Khi có `scoped`, CSS chỉ áp cho **template trong file này**, không ảnh hưởng component khác.

Vue làm điều này bằng cách thêm attribute `data-v-xxx` cho mọi element trong template và CSS:

```html
<!-- Vue tự transform -->
<div data-v-7ba5bd90 class="counter">
  <button data-v-7ba5bd90>+</button>
</div>

<style>
.counter[data-v-7ba5bd90] { ... }
button[data-v-7ba5bd90] { ... }
</style>
```

→ Không lo trùng class với component khác.

Tương tự CSS isolation của Blazor (`.razor.css`).

#### Không có `scoped` — CSS global

```vue
<style>
/* Áp toàn app - cẩn thận */
body { background: #f9fafb; }
</style>
```

Chỉ dùng cho global style (reset, theme variables).

#### Style scoped với child component

Khi component A `<style scoped>` và chứa component B:

- CSS của A **không** áp được cho element bên trong B.
- Muốn áp → dùng `:deep()` selector:

```vue
<style scoped>
.parent :deep(.child-element) {
  color: red;
}
</style>
```

#### CSS Modules

Một option khác (ít dùng hơn scoped):

```vue
<style module>
.button { color: red; }
</style>

<template>
  <button :class="$style.button">Click</button>
</template>
```

CSS module → class tự generate hash, dùng qua biến `$style`.

#### Preprocessor (Sass, Less)

```vue
<style scoped lang="scss">
.btn {
  background: #2563eb;
  &:hover { background: darken(#2563eb, 10%); }
}
</style>
```

Cần cài `sass` (`npm install -D sass`). Vite tự xử lý.

### 7. Quy ước đặt tên

#### File name: PascalCase (RECOMMENDED)

```
UserCard.vue       ← OK
UserCardItem.vue   ← OK
TheNavigation.vue  ← "The" prefix cho component duy nhất app
```

Hoặc kebab-case nếu thích:

```
user-card.vue      ← cũng OK nhưng ít gặp hơn
```

Quan trọng: **chọn 1 style, dùng nhất quán**.

#### Component name trong template

PascalCase trong SFC:

```vue
<template>
  <UserCard :user="user" />
  <NavBar />
</template>
```

Kebab-case khi viết HTML thuần (vd: `index.html`):

```html
<user-card></user-card>
```

#### Tên component đặc biệt

- **Multi-word** — luôn dùng (vd: `UserCard` không phải `User`). Vì Vue cảnh báo nếu tên 1 từ trùng HTML tag.
- **The prefix** — component **duy nhất** trong app: `TheHeader`, `TheSidebar`.
- **Base prefix** — base/atom component dùng nhiều nơi: `BaseButton`, `BaseInput`.

## Mô tả & Giải thích

### Tổ chức folder cho project lớn

Ở GĐ5-7 chỉ có vài component → đặt hết trong `src/components/`. Khi project lớn (Blog App ở GĐ10):

```
src/
├── assets/
├── components/             # base/shared components
│   ├── BaseButton.vue
│   ├── BaseInput.vue
│   └── BaseModal.vue
├── composables/            # reusable hooks
│   ├── useAuth.js
│   ├── useFetch.js
│   └── useDebounce.js
├── layouts/                # page layouts
│   ├── DefaultLayout.vue
│   └── AuthLayout.vue
├── pages/ (hoặc views/)   # router views
│   ├── HomePage.vue
│   ├── PostListPage.vue
│   └── PostDetailPage.vue
├── stores/                 # Pinia stores
│   ├── auth.js
│   └── posts.js
├── api/                    # API calls
│   ├── client.js
│   ├── posts.js
│   └── users.js
├── utils/                  # pure helpers
│   ├── format.js
│   └── validation.js
├── App.vue
├── main.js
└── router/                 # Vue Router config
    └── index.js
```

Đây là cấu trúc tiêu chuẩn của 1 Vue project trung bình. Sẽ build dần qua các GĐ.

### Khi nào tách thành component?

Quy tắc đơn giản:

- File `.vue` > 200 dòng → cân nhắc tách.
- Block code lặp ≥ 2 lần → tách thành component.
- Logic đặc biệt cần tái dụng → tách thành **composable** (`use*.js`), không phải component.

### SFC compile như thế nào?

Khi Vite gặp `import HelloWorld from './HelloWorld.vue'`:

1. Plugin `@vitejs/plugin-vue` parse file.
2. Tách 3 block.
3. Transform:
   - `<script setup>` → function component thường.
   - `<template>` → render function (`h(...)`).
   - `<style scoped>` → CSS với hash, inject vào `<head>`.
4. Trả về JS module sẵn để import.

Bạn không cần biết chi tiết — chỉ cần biết "Vite làm phép màu".

## Code mẫu

Tạo 3 component trong project `vue-tutorial` của bạn:

### `src/components/BaseButton.vue`

```vue
<script setup>
defineProps({
  variant: { type: String, default: 'primary' },   // primary | secondary | danger
  disabled: Boolean,
});
</script>

<template>
  <button :class="['btn', `btn--${variant}`]" :disabled="disabled">
    <slot />
  </button>
</template>

<style scoped>
.btn {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
}
.btn:disabled { opacity: 0.5; cursor: not-allowed; }

.btn--primary   { background: #2563eb; color: white; }
.btn--primary:hover:not(:disabled) { background: #1d4ed8; }

.btn--secondary { background: #e5e7eb; color: #1f2937; }
.btn--secondary:hover:not(:disabled) { background: #d1d5db; }

.btn--danger    { background: #ef4444; color: white; }
.btn--danger:hover:not(:disabled) { background: #dc2626; }
</style>
```

### `src/components/UserCard.vue`

```vue
<script setup>
defineProps({
  name: { type: String, required: true },
  email: { type: String, required: true },
  avatar: { type: String, default: '' },
});
</script>

<template>
  <article class="user-card">
    <img v-if="avatar" :src="avatar" :alt="name" class="avatar" />
    <div class="info">
      <h3>{{ name }}</h3>
      <p>{{ email }}</p>
    </div>
  </article>
</template>

<style scoped>
.user-card {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  background: white;
}
.avatar {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  object-fit: cover;
}
.info h3 { margin: 0 0 4px; }
.info p { margin: 0; color: #6b7280; font-size: 14px; }
</style>
```

### `src/App.vue` (cập nhật)

```vue
<script setup>
import { ref } from 'vue';
import BaseButton from './components/BaseButton.vue';
import UserCard from './components/UserCard.vue';

const users = ref([
  { id: 1, name: 'Nguyễn An', email: 'an@vhec.vn', avatar: 'https://i.pravatar.cc/120?img=1' },
  { id: 2, name: 'Trần Bình', email: 'binh@vhec.vn', avatar: 'https://i.pravatar.cc/120?img=2' },
  { id: 3, name: 'Lê Cường', email: 'cuong@vhec.vn', avatar: 'https://i.pravatar.cc/120?img=3' },
]);

function addRandomUser() {
  const id = Date.now();
  users.value.push({
    id,
    name: `User ${id}`,
    email: `user${id}@vhec.vn`,
    avatar: `https://i.pravatar.cc/120?img=${(id % 70) + 1}`,
  });
}

function clearUsers() {
  users.value = [];
}
</script>

<template>
  <main>
    <h1>Danh sách User</h1>

    <div class="actions">
      <BaseButton variant="primary" @click="addRandomUser">+ Thêm user</BaseButton>
      <BaseButton variant="danger" :disabled="users.length === 0" @click="clearUsers">
        Xóa hết
      </BaseButton>
    </div>

    <div class="user-list">
      <UserCard
        v-for="user in users"
        :key="user.id"
        :name="user.name"
        :email="user.email"
        :avatar="user.avatar"
      />
      <p v-if="users.length === 0" class="empty">Chưa có user.</p>
    </div>
  </main>
</template>

<style scoped>
main {
  max-width: 600px;
  margin: 40px auto;
  padding: 24px;
  font-family: system-ui, sans-serif;
}
h1 { color: #1f2937; margin-bottom: 24px; }
.actions { display: flex; gap: 8px; margin-bottom: 16px; }
.user-list { display: flex; flex-direction: column; gap: 12px; }
.empty {
  text-align: center;
  color: #9ca3af;
  padding: 24px;
  border: 2px dashed #e5e7eb;
  border-radius: 8px;
}
</style>
```

`npm run dev` → bạn có 1 trang với 3 user, nút thêm/xóa. Component được tách rõ ràng, mỗi cái có CSS riêng.

## Thực hành

### Bài 1 — Khám phá project mặc định (~10 phút)

Mở project Vue đã tạo, lần lượt:

1. Đọc qua `package.json` — list dependencies.
2. Đọc `index.html` — find `<div id="app">`.
3. Đọc `src/main.js` — xem 3 dòng tạo app.
4. Đọc `src/App.vue` — phân tích 3 block.
5. Mở 1 component trong `src/components/icons/`. Nhận xét: chỉ có `<template>` cho SVG.

### Bài 2 — Bài chính: Refactor thành component (~40 phút)

Lấy lại app **Counter + Greeting** từ Bài 3 Bài 2. Hiện tại mọi thứ ở `App.vue`. Refactor:

1. Tạo `src/components/CounterWidget.vue`:
   - Có `<script setup>` với `ref count = 0`.
   - Template: 3 button (-, 0, +) và 1 span hiển thị count.
   - Scoped CSS đẹp.

2. Tạo `src/components/GreetingForm.vue`:
   - `<script setup>` với `ref name = 'World'`.
   - Template: input `v-model="name"` và h1 hiển thị.
   - Scoped CSS.

3. Tạo `src/components/AppHeader.vue`:
   - Template thuần: logo (text "🚀 Vue") + nav placeholder.
   - Scoped CSS với position sticky.

4. Sửa `App.vue`:
   ```vue
   <script setup>
   import AppHeader from './components/AppHeader.vue';
   import GreetingForm from './components/GreetingForm.vue';
   import CounterWidget from './components/CounterWidget.vue';
   </script>

   <template>
     <AppHeader />
     <main>
       <GreetingForm />
       <CounterWidget />
     </main>
   </template>

   <style scoped>
   main { padding: 24px; max-width: 600px; margin: 0 auto; }
   </style>
   ```

5. Test:
   - Counter component có state count **độc lập** — đặt 2 `<CounterWidget />` trong `<App>`, mỗi cái có count riêng.
   - Mở DevTools Vue tab → thấy cây component có structure: App → AppHeader, GreetingForm, CounterWidget × 2.

### Bài 3 — Thử thách CSS scoped (optional)

1. Trong `BaseButton.vue` thêm class `.title` cho text bên trong:
   ```vue
   <template>
     <button class="btn">
       <span class="title"><slot /></span>
     </button>
   </template>
   <style scoped>
   .btn .title { font-weight: bold; }
   </style>
   ```

2. Trong `App.vue`, viết:
   ```vue
   <style scoped>
   .title { color: red; }
   </style>
   ```

3. Quan sát: chữ trong BaseButton **không** đỏ vì scoped CSS của App không chạm tới BaseButton.

4. Đổi thành:
   ```vue
   <style scoped>
   :deep(.title) { color: red; }
   </style>
   ```

   → Bây giờ chữ trong BaseButton đỏ. Đây là cách "vượt scope" khi cần.

## Tự kiểm tra

- [ ] Tôi biết vai trò từng file/folder trong Vue project.
- [ ] Tôi phân biệt được `public/` và `src/assets/`.
- [ ] Tôi viết được SFC có 3 block đầy đủ.
- [ ] Tôi dùng `<script setup>`, không phải Options API.
- [ ] Tôi hiểu `<style scoped>` không ảnh hưởng component khác.
- [ ] Tôi biết tên component PascalCase và quy ước "The"/"Base" prefix.
- [ ] Tôi tách được logic ra component và import dùng lại.

## Tham khảo

- Vue SFC docs: <https://vuejs.org/guide/scaling-up/sfc.html>
- Vue Style Guide (chính thức): <https://vuejs.org/style-guide/>
- `<script setup>`: <https://vuejs.org/api/sfc-script-setup.html>
- SFC syntax spec: <https://vuejs.org/api/sfc-spec.html>

---

⬅ [Bài 3: Tạo project Vue với Vite](./03-tao-project-vue-voi-vite.md) &nbsp;|&nbsp; ➡ [Bài 5: Vue instance & createApp](./05-vue-instance-va-createApp.md)
