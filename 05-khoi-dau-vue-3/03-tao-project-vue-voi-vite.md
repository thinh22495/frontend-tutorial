# Giai đoạn 5 - Bài 3: Tạo project Vue 3 đầu tiên với Vite

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **Vite là gì** và lý do nó được chọn cho Vue 3.
- Tạo project Vue 3 từ template chính thức bằng `npm create vue@latest`.
- Hiểu các option khi tạo (TypeScript, Router, Pinia, ESLint…).
- Chạy được lệnh **`npm run dev`** và mở dev server.
- Hiểu khái niệm **HMR (Hot Module Replacement)** — đặc sản của Vite.
- Build được production bundle với `npm run build`.
- Đọc và hiểu `package.json`, `vite.config.js`.

## Lý thuyết

### 1. Vite là gì?

**Vite** (đọc /vit/, tiếng Pháp nghĩa "nhanh") là **build tool** thế hệ mới do Evan You (cha đẻ Vue) tạo năm 2020.

**Vai trò của Vite**:

1. **Dev server** — chạy lệnh `npm run dev`, có server local phục vụ trang.
2. **Hot Module Replacement (HMR)** — sửa code → trang update tức thì mà không reload.
3. **Bundler production** — `npm run build` gom file thành bundle tối ưu.
4. **Transform** — biến `.vue`, `.ts`, `.scss` thành JS browser hiểu được.

So với **Webpack** (bundler cũ):

| | Webpack | Vite |
|---|---|---|
| Cold start | 30s - 2 phút | **< 1s** ⚡ |
| HMR | 1-3s | **< 100ms** ⚡ |
| Config | Phức tạp | Đơn giản |
| Dev server | Bundle hết rồi serve | Serve native ESM, transform lazy |

Vite nhanh hơn nhờ:
- **Dev mode**: dùng ESM trực tiếp, chỉ transform file khi browser request.
- **Build mode**: dùng **Rollup** (tree-shake tốt nhất).
- Pre-bundle dependencies bằng **esbuild** (viết bằng Go, cực nhanh).

**Tóm gọn**: Vite = "magic" giúp Vue dev nhanh không tưởng.

### 2. Cách tạo project Vue

Có 3 cách phổ biến:

#### Cách 1: `npm create vue@latest` (chính thức, RECOMMENDED)

Template chính thức do Vue team duy trì:

```powershell
npm create vue@latest my-project
```

Hỏi 7-8 câu hỏi (TypeScript, Router, Pinia, ESLint, Prettier...). Cài tự động.

#### Cách 2: `npm create vite@latest` với template `vue`

Template tối giản hơn (chỉ Vue + Vite, không hỏi gì):

```powershell
npm create vite@latest my-project -- --template vue
```

Phù hợp khi muốn cấu hình tay từ đầu.

#### Cách 3: Clone từ GitHub

Một số starter có sẵn config phức tạp:

```powershell
git clone https://github.com/some-author/vue-starter my-project
```

Khóa này dùng **Cách 1** vì đầy đủ và là quy chuẩn.

### 3. Các option khi `npm create vue@latest`

```
✔ Project name: … my-vue-app
✔ Add TypeScript? … No / Yes
✔ Add JSX Support? … No / Yes
✔ Add Vue Router for Single Page Application development? … No / Yes
✔ Add Pinia for state management? … No / Yes
✔ Add Vitest for Unit Testing? … No / Yes
✔ Add an End-to-End Testing Solution? … No / Cypress / Playwright / Nightwatch
✔ Add ESLint for code quality? … No / Yes
✔ Add Prettier for code formatting? … No / Yes
```

Giải thích từng option:

| Option | Mô tả | Khóa này chọn |
|---|---|---|
| **TypeScript** | Thêm `.ts` thay `.js`. Khóa này dùng JS — học TS sau. | **No** |
| **JSX** | Hỗ trợ viết Vue trong JSX (như React). Ít dùng. | **No** |
| **Vue Router** | Routing chính thức. Cần cho SPA. | **No** (sẽ thêm GĐ8) |
| **Pinia** | State management. Cần cho app phức tạp. | **No** (sẽ thêm GĐ9) |
| **Vitest** | Unit testing. | **No** (ngoài phạm vi) |
| **E2E Testing** | Cypress/Playwright. | **No** |
| **ESLint** | Linter — bắt lỗi code style. | **Yes** ⭐ |
| **Prettier** | Format code. | **Yes** ⭐ |

→ Cho bài tiếp ta sẽ tạo project với ESLint + Prettier, **chưa có** Router/Pinia. Sẽ thêm dần theo từng GĐ.

### 4. Các lệnh npm trong project Vue

Sau khi `cd my-project`, các lệnh chính:

```powershell
# Cài tất cả dependencies (chạy 1 lần sau create)
npm install

# Khởi động dev server với HMR
npm run dev
# → http://localhost:5173

# Build production
npm run build
# → folder dist/ chứa bundle tối ưu

# Preview production build (test trước khi deploy)
npm run preview
# → http://localhost:4173

# Lint code
npm run lint
```

### 5. Hot Module Replacement (HMR)

Khi đang `npm run dev` và sửa file `.vue`:

- **Không reload trang**.
- Component bị sửa **update ngay**, state khác **giữ nguyên**.
- Update trong 50-200ms.

Ví dụ: bạn đang ở form đăng ký, đã điền 5 field. Sửa CSS của button → button đổi style, **5 field giữ nguyên data**. Cực kỳ tiện khi dev form phức tạp.

So với Razor/Blazor hot reload (.NET 6+): tương tự ý tưởng, nhưng Vite nhanh hơn nhiều và stable hơn.

### 6. Vite config — `vite.config.js`

File này ở root project, mô tả cấu hình Vite:

```javascript
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import { fileURLToPath, URL } from 'node:url';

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
      // Proxy /api → localhost:5000 (BE .NET)
      '/api': {
        target: 'http://localhost:5000',
        changeOrigin: true,
      },
    },
  },
});
```

Quan trọng:
- **alias `@`** → trỏ tới `src/`. Cho phép viết `import X from '@/components/X.vue'`.
- **proxy** → khi gọi `/api/users` từ Vue dev, Vite forward sang `http://localhost:5000/api/users` → **bypass CORS** khi dev với BE riêng port. Cực kỳ hữu ích cho stack .NET + Vue.

Khi mới học, không cần sửa config. Mặc định đã chạy được.

## Phần thực hành — Tạo project chính thức

### Bước 1: Quyết định nơi đặt project

Trong khóa này ta sẽ tạo 1 project Vue **chính** xuyên suốt GĐ5-10. Tên: `vue-tutorial`.

Đặt ở đâu cũng được. Đề xuất:

```
d:\Code\frontend-tutorial\vue-tutorial\
```

Cùng folder với các bài học cho dễ tìm.

### Bước 2: Tạo project

Mở **PowerShell**, đi vào folder chứa các bài học:

```powershell
cd d:\Code\frontend-tutorial
```

Chạy lệnh tạo:

```powershell
npm create vue@latest
```

Trả lời các câu hỏi:

```
✔ Project name: … vue-tutorial
✔ Add TypeScript? … No
✔ Add JSX Support? … No
✔ Add Vue Router for SPA development? … No
✔ Add Pinia for state management? … No
✔ Add Vitest for Unit Testing? … No
✔ Add an End-to-End Testing Solution? … No
✔ Add ESLint for code quality? … Yes
✔ Add Prettier for code formatting? … Yes
```

Sau khi xong sẽ thấy:

```
Scaffolding project in d:\Code\frontend-tutorial\vue-tutorial...
Done.

Now run:

  cd vue-tutorial
  npm install
  npm run format
  npm run dev
```

### Bước 3: Cài dependencies và chạy

```powershell
cd vue-tutorial
npm install
```

Đợi vài chục giây — npm tải về `node_modules/` (~200MB).

Chạy dev server:

```powershell
npm run dev
```

Hiện:

```
  VITE v5.x.x  ready in 432 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

Mở Chrome/Edge → truy cập `http://localhost:5173/`.

Bạn thấy trang **demo Vue 3** với logo + welcome text.

🎉 **Project Vue đầu tiên đã chạy!**

### Bước 4: Khám phá HMR

Vẫn để dev server chạy. Mở VS Code và mở folder `vue-tutorial`:

```powershell
code .
```

Mở file `src/components/HelloWorld.vue`. Tìm dòng `<h1>` chứa welcome text. Sửa text → save (Ctrl+S).

→ Quay lại Chrome: **trang đã đổi tức thì**, không reload, **không mất state**.

Đây là HMR. Bạn sẽ dev với cảm giác này suốt khóa.

### Bước 5: Build production

Trong terminal khác (Ctrl+C để dừng dev server, hoặc mở terminal mới):

```powershell
cd d:\Code\frontend-tutorial\vue-tutorial
npm run build
```

Vite bundle tất cả thành file tối ưu trong `dist/`:

```
dist/
├── index.html
├── assets/
│   ├── index-[hash].js     # ~30KB minified
│   ├── index-[hash].css    # CSS
│   └── logo-[hash].svg
```

Bundle này có thể deploy lên bất kỳ static hosting (Netlify, Vercel, GitHub Pages, S3...).

Preview bundle local:

```powershell
npm run preview
```

→ `http://localhost:4173` — production version.

So sánh:
- Dev (`npm run dev`): file rời rạc, HMR, source map đầy đủ — không cho production.
- Production (`npm run build`): 1 bundle JS minified, gzip — cho deploy.

### Bước 6: Mở Vue DevTools

Vào lại `http://localhost:5173` (dev mode). Mở DevTools (F12):

- Tab **Vue** xuất hiện.
- Hiện cây component: `App` → `HelloWorld`.
- Click vào component → bên phải thấy props/data.

Nếu sau này có state phức tạp, đây là công cụ debug số 1.

## Mô tả & Giải thích

### Cấu trúc project sau khi tạo

```
vue-tutorial/
├── .vscode/              # config VS Code (settings, recommended extensions)
├── public/                # static files - phục vụ y nguyên không qua build
│   └── favicon.ico
├── src/                   # source code chính
│   ├── assets/            # CSS, ảnh được bundler xử lý
│   ├── components/        # các Vue component
│   │   └── HelloWorld.vue
│   ├── App.vue            # root component
│   └── main.js            # entry point JS
├── .editorconfig          # config IDE (indent, line ending)
├── .gitignore
├── .prettierrc.json       # config Prettier
├── eslint.config.js       # config ESLint
├── index.html             # template HTML chính
├── jsconfig.json          # IDE/IntelliSense config (cho JS)
├── package.json           # metadata + dependencies
├── package-lock.json
├── README.md
└── vite.config.js         # Vite config
```

Sẽ phân tích chi tiết ở Bài 4. Bây giờ chỉ cần biết:
- Code bạn viết: trong `src/`.
- `main.js`: nơi app start.
- `App.vue`: component gốc.

### Vì sao `index.html` ở root, không phải `src/`?

Vite coi `index.html` là **entry point chính** (giống `_Layout.cshtml` của Razor). Khi build, Vite parse `index.html`, theo `<script type="module" src="/src/main.js">` để bắt đầu bundle.

Đây là khác biệt so với Webpack — Webpack thường có `index.html` trong `public/`. Vite đặt ở root cho gần với HTML truyền thống.

### Hệ sinh thái scripts

| Script | Khi nào chạy |
|---|---|
| `npm run dev` | Suốt thời gian dev. Để chạy mỗi ngày. |
| `npm run build` | Trước khi deploy. |
| `npm run preview` | Test production build local trước deploy. |
| `npm run lint` | Trước commit / CI check. |
| `npm run format` | Format code (Prettier) thủ công nếu chưa "format on save". |

### Khi nào restart dev server?

- Đổi `vite.config.js` → restart.
- Đổi `package.json` (cài thêm package) → restart.
- Đổi `.env` → restart.
- Code app thông thường → KHÔNG cần (HMR lo).

### Pitfall — Port 5173 đã dùng

Nếu hiện "Port 5173 is in use, trying another one...":

- Port khác (5174, 5175...) sẽ tự chọn.
- Hoặc force port khác: `npm run dev -- --port 3000`.
- Hoặc kill process đang chiếm port:
  ```powershell
  netstat -ano | findstr :5173
  taskkill /PID <PID> /F
  ```

## Code mẫu

### `package.json` của project mới tạo

```json
{
  "name": "vue-tutorial",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint . --fix",
    "format": "prettier --write src/"
  },
  "dependencies": {
    "vue": "^3.4.x"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^5.x.x",
    "eslint": "^8.x.x",
    "eslint-plugin-vue": "^9.x.x",
    "prettier": "^3.x.x",
    "vite": "^5.x.x"
  }
}
```

### `main.js` của Vue project

```javascript
import './assets/main.css';

import { createApp } from 'vue';
import App from './App.vue';

createApp(App).mount('#app');
```

3 dòng:
1. Import global CSS.
2. Tạo Vue app từ component gốc `App.vue`.
3. Mount vào element có id `app` trong `index.html`.

### `App.vue` gốc

```vue
<script setup>
import HelloWorld from './components/HelloWorld.vue';
</script>

<template>
  <header>
    <img alt="Vue logo" src="@/assets/logo.svg" />
    <HelloWorld msg="You did it!" />
  </header>
  <main>
    <!-- ... -->
  </main>
</template>

<style>
/* Global style */
</style>
```

### `index.html` (root)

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

Chỉ có 1 `<div id="app">` — Vue mount mọi thứ vào đó.

## Thực hành

### Bài 1 — Tạo project và chạy (~15 phút)

Làm đầy đủ Bước 1-6 ở phần "Phần thực hành" phía trên. Kiểm tra:

- [ ] `npm run dev` chạy không lỗi.
- [ ] Trang demo Vue hiện ở `localhost:5173`.
- [ ] Sửa text trong `HelloWorld.vue` → HMR cập nhật.
- [ ] `npm run build` tạo folder `dist/`.
- [ ] Vue DevTools tab xuất hiện trong browser.

### Bài 2 — Tùy biến trang demo (~25 phút)

Sửa project mới tạo cho cá nhân hơn:

1. Mở `index.html` ở root. Đổi `<title>` thành "Vue Tutorial - Tên bạn".

2. Mở `src/App.vue`. Xóa hết nội dung trong `<template>` và `<style>`. Đặt:

   ```vue
   <script setup>
   import { ref } from 'vue';

   const name = ref('Bạn');
   const count = ref(0);
   </script>

   <template>
     <main>
       <h1>Xin chào, {{ name }}!</h1>
       <input v-model="name" placeholder="Tên bạn..." />

       <div class="counter">
         <button @click="count--">-</button>
         <span>{{ count }}</span>
         <button @click="count++">+</button>
       </div>
     </main>
   </template>

   <style scoped>
   main {
     max-width: 600px;
     margin: 40px auto;
     padding: 24px;
     text-align: center;
     font-family: system-ui, sans-serif;
   }
   h1 { color: #41b883; }
   input {
     padding: 8px 12px;
     border: 1px solid #ccc;
     border-radius: 4px;
     font-size: 1rem;
   }
   .counter {
     margin-top: 24px;
     display: flex;
     justify-content: center;
     align-items: center;
     gap: 12px;
   }
   .counter button {
     width: 40px; height: 40px;
     font-size: 1.5rem;
     background: #41b883;
     color: white;
     border: none;
     border-radius: 50%;
     cursor: pointer;
   }
   .counter span {
     font-size: 2rem;
     font-weight: bold;
     min-width: 60px;
   }
   </style>
   ```

3. Save → xem HMR cập nhật ngay.

4. Khám phá:
   - Gõ vào input → text trên `<h1>` thay đổi (đó là `v-model`).
   - Click +/- → count thay đổi.
   - Đổi giá trị `count.value` trong DevTools Vue tab → UI cập nhật.

### Bài 3 — Đọc và sửa `vite.config.js` (~15 phút)

Mở file `vite.config.js`. Thêm config:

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
    port: 3000,                  // đổi port từ 5173 → 3000
    open: true,                  // tự mở browser khi `npm run dev`
  },
});
```

Restart dev server (Ctrl+C → `npm run dev`). Bây giờ chạy ở `localhost:3000` và tự mở browser.

### Bài 4 — Khám phá output build (~10 phút)

```powershell
npm run build
```

Sau khi xong:

- Mở folder `dist/`.
- Xem cấu trúc: `index.html` + `assets/*.js`, `*.css`.
- Mở `dist/index.html` bằng VS Code: bạn thấy HTML đã đường minified, script + link CSS có hash tên file.
- Kích thước? Bundle Vue 3 đầy đủ ~50KB gzip — cực nhỏ.

So với 1 trang Razor compile ra (DLL + view assembly): bundle Vue chỉ cần ~50KB tải xuống đầu, sau đó mọi thứ chạy client.

## Tự kiểm tra

- [ ] Tôi đã tạo thành công project Vue 3 với `npm create vue@latest`.
- [ ] Tôi chạy được `npm run dev` và mở browser thấy app.
- [ ] Tôi cảm nhận được HMR khi sửa file.
- [ ] Tôi build production thành công với `npm run build`.
- [ ] Tôi biết alias `@` trong Vite trỏ tới `src/`.
- [ ] Tôi đọc và sửa được `vite.config.js` (đổi port).
- [ ] Tôi biết khi nào cần restart dev server.

## Tham khảo

- Vite docs: <https://vitejs.dev/>
- Vue create tool: <https://github.com/vuejs/create-vue>
- Why Vite: <https://vitejs.dev/guide/why.html>
- Vite Plugin API: <https://vitejs.dev/guide/api-plugin.html>

---

⬅ [Bài 2: Cài đặt môi trường](./02-cai-dat-node-vscode-extension.md) &nbsp;|&nbsp; ➡ [Bài 4: Cấu trúc project & Single File Component](./04-cau-truc-project-va-single-file-component.md)
