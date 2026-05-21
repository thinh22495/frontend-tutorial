# Giai đoạn 5 - Bài 2: Cài đặt môi trường — Node.js, npm, VS Code extension

## Mục tiêu

Bài này thuần thực hành — cài đặt mọi tool cần thiết. Sau bài bạn sẽ:

- Cài **Node.js** LTS và verify hoạt động.
- Hiểu **npm**, **npx**, **package.json**.
- Biết các package manager khác (`pnpm`, `yarn`) và khi nào dùng.
- Cài và config **VS Code** với các extension cần thiết cho Vue dev.
- Cài **Vue DevTools** cho Chrome/Edge.
- Hiểu cấu trúc `node_modules` và `.gitignore`.
- Chạy được lệnh `npm` đầu tiên thành công.

## Lý thuyết

### 1. Node.js — JS chạy ngoài browser

**Node.js** là runtime JavaScript chạy trên server / máy local (không phải browser). Trong khóa này, bạn dùng Node để:

- Chạy **build tools** (Vite).
- Cài **packages** từ npm registry.
- Chạy **scripts** (linter, formatter, test).

**Bạn không viết code Node** trong khóa này — chỉ dùng Node làm môi trường. Code Vue cuối cùng vẫn chạy trên browser.

### 2. npm — Node Package Manager

**npm** là 2 thứ:

1. **Online registry** (`npmjs.com`) — kho hàng triệu package open source.
2. **CLI tool** (cài kèm Node.js) — để install/update/manage packages.

Mọi project Vue có file `package.json` mô tả:
- Tên project, version.
- Dependencies (lib cần dùng).
- Scripts (npm run dev/build/test).

Folder `node_modules/` chứa các package đã tải về (rất nặng — thường ~200MB).

### 3. Package manager khác

| Tool | Mô tả | Tốc độ | Khi nào dùng |
|---|---|---|---|
| **npm** | Mặc định, cài kèm Node | Trung bình | Đủ dùng cho khóa này |
| **pnpm** | Tiết kiệm disk, link symlink | **Nhanh nhất** | Khuyên dùng cho project lớn |
| **yarn** | Cũ hơn, từng phổ biến | Nhanh | Project legacy |
| **bun** | All-in-one (runtime + manager) | Cực nhanh | Mới (2024+), thử nghiệm |

Khóa này dùng **npm** vì đi kèm sẵn. Sau khóa muốn nâng cấp → cài `pnpm`.

### 4. Hệ thống version

Node.js có 2 nhánh:

- **LTS** (Long-Term Support) — stable, khuyên dùng cho production.
- **Current** — mới nhất, có feature mới.

Hiện tại (2026), Node.js LTS là **22.x** (kiểm tra <https://nodejs.org/>).

Vue 3 yêu cầu **Node >= 18.3**, khuyên `>= 20`.

### 5. Quy ước version (SemVer)

Trong `package.json`, version có dạng `MAJOR.MINOR.PATCH`:

```json
"vue": "^3.4.21"
```

- `MAJOR` (3): breaking change.
- `MINOR` (4): feature mới, không phá.
- `PATCH` (21): bug fix.

Prefix:
- `^3.4.21` — cho phép `3.x.x` mới hơn (cùng major).
- `~3.4.21` — cho phép `3.4.x` mới hơn (cùng minor).
- `3.4.21` — chốt cứng version này.

## Phần thực hành — Cài đặt

### Bước 1: Cài Node.js

**Windows**:

1. Vào <https://nodejs.org/>.
2. Tải bản **LTS** (nút lớn bên trái).
3. Mở file `.msi`, next next... cài.
4. Trong quá trình cài, **đảm bảo** check option "Automatically install the necessary tools".

**Verify**:

Mở **PowerShell** (Windows + R → gõ `powershell`):

```powershell
node --version
# v22.x.x (hoặc cao hơn)

npm --version
# 10.x.x (hoặc cao hơn)
```

Nếu lệnh không nhận → restart PowerShell, hoặc restart máy nếu cần.

### Bước 2: Cấu hình npm (tùy chọn nhưng nên làm)

```powershell
# Set npm registry mirror (tải nhanh hơn ở VN)
# npm config set registry https://registry.npmmirror.com
# Bỏ comment dòng trên nếu mạng VN tải chậm

# Xem config hiện tại
npm config list

# Cài 1 package globally để test
npm install -g http-server
http-server --version
```

### Bước 3: Cài VS Code (nếu chưa có)

Tải tại <https://code.visualstudio.com/>.

### Bước 4: Cài extension VS Code cần thiết

Mở VS Code → click icon Extensions (Ctrl+Shift+X) → tìm và cài:

#### ⭐ Bắt buộc

1. **Vue - Official** (tác giả `Vue`)
   - Trước đây tên là **Volar**, giờ chính thức là "Vue - Official".
   - Syntax highlight + IntelliSense cho `.vue` file.
   - **Vô cùng quan trọng** — không có nó, viết Vue khổ.

2. **ESLint** (tác giả Microsoft)
   - Lint code, báo lỗi/cảnh báo theo quy tắc.

3. **Prettier - Code formatter**
   - Format code đẹp, nhất quán.

#### Khuyến khích

4. **Live Server** (Ritwick Dey) — mở HTML trong trình duyệt (đã dùng GĐ1-4).
5. **GitLens** — visualize git history.
6. **Auto Rename Tag** — đổi tag mở thì tag đóng tự đổi.
7. **Material Icon Theme** — icon đẹp cho file explorer.
8. **TODO Highlight** — highlight comment TODO/FIXME.

#### Không cần thiết (đã có)

- ❌ **Vetur** — extension cũ cho Vue 2. KHÔNG cài cùng với Volar (xung đột).
- ❌ **TypeScript Vue Plugin (Volar)** — đã gộp vào "Vue - Official".

### Bước 5: Cấu hình VS Code cho Vue

Tạo file `.vscode/settings.json` ở root project (hoặc đặt vào User Settings):

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "editor.tabSize": 2,
  "files.eol": "\n",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "[vue]": {
    "editor.defaultFormatter": "Vue.volar"
  }
}
```

Ý nghĩa:
- Format on save với Prettier.
- Tab = 2 spaces (chuẩn JS/Vue, khác với .NET là 4).
- Line ending Unix (LF).
- Auto-fix ESLint errors khi save.
- File `.vue` dùng Vue formatter riêng.

### Bước 6: Cài Vue DevTools browser extension

DevTools dành riêng cho Vue — debug component, state, props…

- **Chrome / Edge**: Chrome Web Store → search "Vue.js devtools" → cài.
- **Firefox**: addons.mozilla.org → search tương tự.

Sau khi cài, mở DevTools (F12) trên trang Vue → có tab "Vue" mới xuất hiện.

### Bước 7: Test cài đặt — Tạo project Vue tạm

```powershell
# Tạo project demo trong folder C:\temp (sẽ xóa)
cd C:\temp
npm create vue@latest demo-install

# Chọn các option khi hỏi:
# - Project name: demo-install (Enter)
# - Add TypeScript? → No
# - Add JSX Support? → No
# - Add Vue Router for SPA? → No
# - Add Pinia? → No
# - Add Vitest? → No
# - Add End-to-End Testing? → No
# - Add ESLint? → Yes
# - Add Prettier? → Yes

cd demo-install
npm install        # cài dependencies
npm run dev        # chạy dev server
```

Nếu hiện:

```
  VITE v5.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

→ Truy cập `http://localhost:5173/` trên Chrome — bạn thấy trang Vue demo. **Cài đặt thành công!**

Nhấn Ctrl+C để dừng dev server.

### Bước 8: Verify Vue DevTools

Vẫn ở trang `localhost:5173/`:

- Mở DevTools (F12).
- Sang tab **Vue**.
- Thấy cây component → DevTools hoạt động.

Nếu không thấy tab Vue → tắt extension khác → reload page.

### Bước 9: Cleanup

```powershell
cd ..
Remove-Item -Recurse -Force demo-install
```

Folder demo này không cần giữ. Project chính thức sẽ tạo ở Bài 3.

## Mô tả & Giải thích

### `node_modules` — Folder bí ẩn

Khi `npm install`, npm tải về **hàng trăm package** (đa số là dependencies of dependencies) vào folder `node_modules`. Folder này thường nặng **150-500MB**.

**Quy tắc**:
- KHÔNG commit `node_modules` vào Git (thêm vào `.gitignore`).
- KHÔNG sửa file trong `node_modules` (sẽ bị ghi đè khi `npm install`).
- Có thể xóa toàn bộ + `npm install` lại bất kỳ lúc nào.

### `package.json` vs `package-lock.json`

- **`package.json`**: bạn (hoặc tool) viết — list packages cần.
- **`package-lock.json`**: npm tự sinh — chốt **chính xác version** của mọi dependency.

→ **Commit cả 2** vào git. `package-lock.json` đảm bảo team mọi người dùng cùng version.

### npm scripts

Trong `package.json` có section `scripts`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint src --fix"
  }
}
```

Chạy bằng `npm run <name>`:

```powershell
npm run dev       # tương đương 'vite'
npm run build     # tương đương 'vite build'
```

`npm start` và `npm test` là 2 shortcut đặc biệt — không cần `run`. Nhưng `npm run start` cũng OK.

### npx — Chạy package mà không cần cài

```powershell
# Không cần npm install -g
npx create-vue
npx http-server
npx serve dist
```

`npx` tải tạm package, chạy 1 lần. Tiện cho tools dùng 1 lần.

### Khi nào dùng `-g` (global) vs local?

```powershell
npm install vue           # local — chỉ project hiện tại
npm install -g vue        # global — toàn máy
```

- **Local** (mặc định): 99% trường hợp. Mỗi project có dependency riêng.
- **Global**: chỉ cho CLI tools độc lập (`http-server`, `nodemon`). Ngày nay dùng `npx` thay vì cài global.

## Code mẫu

### `.gitignore` mẫu cho Vue project

Project Vue mặc định đã có. Nội dung quan trọng:

```gitignore
# Logs
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Node modules - QUAN TRỌNG nhất
node_modules

# Editor
.vscode/*
!.vscode/settings.json
!.vscode/extensions.json
.idea
*.swp
.DS_Store

# Build output
dist/
dist-ssr/
*.local

# Env files (chứa secret)
.env
.env.local
.env.*.local
```

### `package.json` mẫu Vue project

```json
{
  "name": "my-vue-app",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview --port 4173",
    "lint": "eslint . --fix"
  },
  "dependencies": {
    "vue": "^3.4.21"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^5.0.4",
    "eslint": "^8.57.0",
    "eslint-plugin-vue": "^9.23.0",
    "prettier": "^3.2.5",
    "vite": "^5.2.8"
  }
}
```

`dependencies` vs `devDependencies`:
- **dependencies**: lib cần khi **run app** (Vue, axios, lodash...).
- **devDependencies**: chỉ cần lúc **dev/build** (Vite, ESLint, Prettier, TypeScript...).

## Thực hành

### Bài 1 — Verify cài đặt (~10 phút)

Trong PowerShell, chạy và verify từng lệnh:

```powershell
node --version       # >= v20
npm --version        # >= 10
where node           # đường dẫn node.exe
where npm

# Tạo folder thử
mkdir test-npm
cd test-npm

# Init project
npm init -y          # tạo package.json mặc định

# Cài 1 package mini
npm install dayjs

# Test
node -e "const d=require('dayjs'); console.log(d().format('YYYY-MM-DD HH:mm'))"

# Cleanup
cd ..
Remove-Item -Recurse -Force test-npm
```

### Bài 2 — Cấu hình VS Code (~15 phút)

1. Mở VS Code → cài hết extension list ở phần Lý thuyết.
2. Tạo file `~/.vscode/settings.json` (User Settings) hoặc click bánh răng → Settings → Open Settings JSON. Thêm config mẫu phía trên.
3. Tạo file thử `.vue`:

   Mở VS Code → File → New File → đặt tên `test.vue`. Dán:

   ```vue
   <script setup>
   import { ref } from 'vue';
   const msg = ref('Hello Vue');
   </script>

   <template>
     <h1>{{ msg }}</h1>
   </template>

   <style scoped>
   h1 { color: blue; }
   </style>
   ```

4. Kiểm tra:
   - Syntax highlight 3 màu khác nhau cho `<script>`, `<template>`, `<style>`.
   - Hover vào `ref` → tooltip giải thích.
   - Save file → Prettier format tự động.

Nếu không thấy syntax highlight → extension "Vue - Official" chưa cài hoặc chưa enable.

### Bài 3 — Khám phá npm registry (~10 phút)

Vào <https://npmjs.com/>:

1. Search "vue" → xem trang package: download trong tuần, version, dependencies.
2. Search "axios" — sẽ dùng ở GĐ10.
3. Search "pinia" — sẽ dùng ở GĐ9.
4. Search "@vueuse/core" — collection composable hay dùng.

Đọc qua README của mỗi package để biết cách dùng.

## Tự kiểm tra

- [ ] `node --version` ra >= 20.
- [ ] `npm --version` ra >= 10.
- [ ] VS Code có extension "Vue - Official", ESLint, Prettier.
- [ ] Tab Vue xuất hiện trong DevTools của browser khi mở trang Vue.
- [ ] Tôi giải thích được khác biệt giữa `dependencies` vs `devDependencies`.
- [ ] Tôi biết `node_modules/` không commit vào git.
- [ ] Tôi đã chạy thử `npm create vue@latest` và thấy nó hoạt động.

## Troubleshooting

### `node` not found sau khi cài

- Mở PowerShell mới (cài đặt thêm PATH chỉ áp dụng cho terminal mới).
- Hoặc restart máy.

### `npm install` chậm

- Đổi mirror:
  ```powershell
  npm config set registry https://registry.npmmirror.com
  ```
- Hoặc dùng `pnpm` (cài: `npm install -g pnpm`).

### Quyền access denied khi `npm install -g`

- Run PowerShell as Administrator.
- Hoặc đổi npm prefix sang folder home:
  ```powershell
  npm config set prefix "$env:USERPROFILE\AppData\Roaming\npm"
  ```

### VS Code chạy chậm với project Vue

- Tăng RAM cho VS Code (hiếm khi cần).
- Disable extension không cần.
- Check folder `node_modules/` có quá lớn (>1GB) — xóa và `npm install` lại.

### Vue DevTools không thấy tab

- Đảm bảo trang dùng Vue 3 (không phải Vue 2 hay React).
- Reload trang sau khi cài extension.
- Check extension có bật cho trang đó không (chrome://extensions/).

## Tham khảo

- Node.js download: <https://nodejs.org/>
- VS Code download: <https://code.visualstudio.com/>
- Vue Official extension: <https://marketplace.visualstudio.com/items?itemName=Vue.volar>
- npm docs: <https://docs.npmjs.com/>
- Semantic Versioning: <https://semver.org/>
- pnpm (alternative): <https://pnpm.io/>

---

⬅ [Bài 1: Vì sao Vue](./01-vi-sao-vue-so-sanh-razor-blazor.md) &nbsp;|&nbsp; ➡ [Bài 3: Tạo project Vue với Vite](./03-tao-project-vue-voi-vite.md)
