# Giai đoạn 5 - Bài 5: Vue instance, mounting, createApp

## Mục tiêu

Đây là bài cuối GĐ5 — hiểu **cách Vue khởi động và sống trên trang**. Sau bài bạn sẽ:

- Hiểu **Vue app instance** là gì và lifecycle của nó.
- Sử dụng **`createApp()`** với tất cả options.
- Hiểu khái niệm **mounting** và **unmounting**.
- Dùng **app-level configuration**: `app.use()`, `app.component()`, `app.directive()`, `app.config.globalProperties`.
- Hiểu cách **cài plugin** (Router, Pinia, i18n...) vào app.
- Phân biệt app instance vs component instance.
- Hiểu tại sao Vue 3 dùng `createApp` thay vì `new Vue()` của Vue 2.

## Lý thuyết

### 1. Vue App Instance

Mỗi Vue application là 1 **app instance** — được tạo bằng `createApp()`:

```javascript
import { createApp } from 'vue';
import App from './App.vue';

const app = createApp(App);
app.mount('#app');
```

App instance là **trung tâm điều phối** của cả ứng dụng:
- Quản lý cây component.
- Cài plugin (Router, Pinia, i18n...).
- Đăng ký global component/directive.
- Cấu hình global (error handler, performance flag...).

### 2. `createApp(rootComponent, rootProps?)`

```javascript
import { createApp } from 'vue';
import App from './App.vue';

// Đơn giản
const app = createApp(App);

// Với props cho root component
const app = createApp(App, {
  initialUser: 'An',
  initialCount: 10,
});

// Inline root component (ít dùng)
const app = createApp({
  setup() {
    return { msg: 'Hello' };
  },
  template: '<h1>{{ msg }}</h1>',
});
```

`createApp()` **không** mount ngay. Bạn cần gọi `.mount()` sau khi cấu hình xong.

### 3. `.mount(selector | element)`

Mount = "gắn" app vào DOM:

```javascript
app.mount('#app');                       // selector CSS
app.mount(document.getElementById('app')); // DOM element trực tiếp

// Tùy chọn (hiếm dùng)
app.mount('#app', false);  // hydrate SSR
```

**Lưu ý**: nội dung sẵn có trong `#app` của HTML sẽ bị **thay thế** bởi component render ra.

`.mount()` trả về **proxy** của root component instance.

### 4. App vs Component Instance

| App instance | Component instance |
|---|---|
| Tạo bằng `createApp()` | Tự tạo khi Vue gặp component trong template |
| Có `app.use`, `app.component`, `app.config` | Có `props`, `emit`, `slots`, lifecycle hooks |
| Toàn cục cho cả app | Cục bộ cho 1 element |
| 1 đến vài instance/page | Hàng trăm instance/page |

Trong code thực tế, bạn:
- Chỉ tương tác với **app instance** trong `main.js` (cấu hình 1 lần).
- Tương tác với **component instance** trong mỗi `.vue` file (qua `<script setup>`).

### 5. App configuration methods

#### `app.use(plugin, options?)` — Cài plugin

```javascript
import { createApp } from 'vue';
import { createPinia } from 'pinia';
import router from './router';
import App from './App.vue';

const app = createApp(App);

app.use(createPinia());    // cài Pinia
app.use(router);            // cài Vue Router

app.mount('#app');
```

`.use()` **chain được** (trả về app instance):

```javascript
createApp(App).use(pinia).use(router).mount('#app');
```

#### `app.component(name, component)` — Đăng ký global component

```javascript
import BaseButton from './components/BaseButton.vue';
import BaseInput from './components/BaseInput.vue';

app.component('BaseButton', BaseButton);
app.component('BaseInput', BaseInput);

// Bây giờ mọi file .vue dùng được mà không cần import
```

**Nên hay không?**

- ✅ **Nên** với base/atom component dùng cực nhiều nơi (`BaseButton`, `BaseInput`, `Icon`).
- ❌ **Không nên** với component bình thường — import explicit dễ trace, tree-shaking tốt hơn.

#### `app.directive(name, definition)` — Custom directive

```javascript
app.directive('focus', {
  mounted(el) {
    el.focus();
  },
});

// Trong template
// <input v-focus />
```

Sẽ học chi tiết GĐ6.

#### `app.provide(key, value)` — App-level inject

```javascript
app.provide('apiUrl', 'https://api.example.com');

// Trong bất kỳ component:
// const apiUrl = inject('apiUrl');
```

Pattern này được Pinia/Router dùng để inject service vào tất cả component.

### 6. `app.config` — Cấu hình global

#### Error handler

```javascript
app.config.errorHandler = (err, instance, info) => {
  console.error('Vue error:', err);
  console.error('In component:', instance);
  console.error('Info:', info);
  // Gửi error tới Sentry, etc.
};
```

→ Mọi error trong component (template, lifecycle, watcher) đi qua đây.

#### Warning handler

```javascript
app.config.warnHandler = (msg, instance, trace) => {
  // Chỉ chạy ở dev mode
  console.warn(msg);
};
```

#### Global properties (ít dùng)

```javascript
app.config.globalProperties.$formatMoney = (n) =>
  n.toLocaleString('vi-VN') + 'đ';

// Trong template
// <p>Giá: {{ $formatMoney(price) }}</p>
```

Đây là cách Vue 2 thường dùng cho `axios`, `i18n`. Vue 3 khuyến khích dùng **composable** thay vì global property.

#### Performance metrics (dev)

```javascript
app.config.performance = true;   // chỉ dev, hiện performance trong DevTools
```

### 7. `.unmount()` — Hủy app

```javascript
app.unmount();
// App bị xóa khỏi DOM, mọi lifecycle hook unmount chạy
```

Ít khi dùng trong SPA thông thường — app chạy mãi đến khi đóng tab. Hữu ích cho:

- Test (mount, test, unmount).
- Vue micro-frontend embed vào trang khác.
- Vue dùng làm widget nhỏ trong trang Razor truyền thống.

### 8. Multiple Vue apps trên 1 trang

Khác Vue 2 (chỉ 1 `new Vue()` global), Vue 3 cho phép **nhiều app instance**:

```html
<div id="app1"></div>
<div id="app2"></div>
<script type="module">
  import { createApp } from 'vue';
  createApp({ /* ... */ }).mount('#app1');
  createApp({ /* ... */ }).mount('#app2');
</script>
```

Mỗi app **độc lập**: config riêng, plugin riêng. Hữu ích khi nhúng Vue vào trang đã có sẵn (vd: thêm Vue widget vào trang Razor).

### 9. Lifecycle của App instance

```
createApp(App)            ← tạo instance, chưa mount
   ↓
app.use(plugin)            ← cài plugin
app.component(...)         ← đăng ký
app.config = ...           ← config
   ↓
app.mount('#app')          ← bắt đầu render
   ↓
   App component setup() chạy
   ↓
   App template render thành DOM
   ↓
   onMounted của App chạy
   ↓
   App hoạt động bình thường
   ↓
app.unmount()              ← (optional) hủy app
   ↓
   onBeforeUnmount, onUnmounted chạy ngược từ component cuối
```

## Mô tả & Giải thích

### Vì sao Vue 3 bỏ `new Vue()` của Vue 2?

Vue 2 có vấn đề:

```javascript
// Vue 2
Vue.use(VueRouter);
Vue.use(Vuex);
Vue.component('MyButton', MyButton);
new Vue({ render: h => h(App) }).$mount('#app');
```

- Mọi config global → **share giữa các Vue instance** nếu có nhiều (vd: trong test).
- Plugin pollution toàn global.
- Plugin của app A ảnh hưởng app B (nếu cùng page).

Vue 3 đổi sang **app-scoped config**:

```javascript
const app = createApp(App);
app.use(router);              // chỉ app này
app.use(pinia);                // chỉ app này
app.mount('#app');
```

Mỗi app có config riêng. **Tốt hơn nhiều** cho test, microfrontend, embed.

### Khi nào đụng vào `app.config`?

Đa số dev:
- **Hầu như không bao giờ** đụng đến.
- Chỉ khi setup project ban đầu (errorHandler để gửi sentry).
- Hoặc khi tích hợp lib đặc biệt.

`main.js` của 1 project Vue trung bình chỉ ~10-20 dòng. Khá đơn giản.

### Pattern: Tách config khỏi `main.js`

Khi project lớn:

```javascript
// src/main.js
import { createApp } from 'vue';
import App from './App.vue';
import { setupPlugins } from './plugins';
import { setupErrorHandling } from './error';

const app = createApp(App);
setupPlugins(app);          // app.use(...) các plugin
setupErrorHandling(app);    // app.config.errorHandler = ...
app.mount('#app');
```

Trong `src/plugins/index.js`:

```javascript
import router from '@/router';
import pinia from '@/stores';
import { i18n } from './i18n';

export function setupPlugins(app) {
  app.use(pinia);
  app.use(router);
  app.use(i18n);
}
```

→ `main.js` gọn, plugin config tách riêng. Dễ test.

### So sánh với .NET `Program.cs`

Vue 3 `main.js`:

```javascript
const app = createApp(App);
app.use(router);
app.use(pinia);
app.use(i18n);
app.mount('#app');
```

.NET 6+ `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddRouting();
builder.Services.AddDbContext<AppDbContext>();
builder.Services.AddAuthentication();
var app = builder.Build();
app.UseRouting();
app.MapControllers();
app.Run();
```

Tư duy y hệt: **setup builder → add services/plugins → run**.

## Code mẫu

### `main.js` đầy đủ (sẽ build dần qua các GĐ)

```javascript
import { createApp } from 'vue';
import App from './App.vue';

// CSS global
import './assets/main.css';

// Tạo app
const app = createApp(App);

// Error handler
app.config.errorHandler = (err, instance, info) => {
  console.error('[Vue Error]', err);
  console.error('Component:', instance?.$options?.name ?? 'Anonymous');
  console.error('Info:', info);
};

// Performance (chỉ dev mode)
if (import.meta.env.DEV) {
  app.config.performance = true;
}

// Global component (sẽ thêm GĐ7)
// import BaseButton from './components/BaseButton.vue';
// app.component('BaseButton', BaseButton);

// Plugins (sẽ thêm GĐ8-10)
// app.use(router);
// app.use(pinia);

// Mount
app.mount('#app');
```

### Multiple apps trên 1 trang

Tạo file `src/multi-app.html` để demo:

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Multi Vue Apps</title>
</head>
<body>
  <div id="widget-counter"></div>
  <hr>
  <div id="widget-clock"></div>

  <script type="module">
    import { createApp, ref, onMounted, onUnmounted } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js';

    // App 1 — Counter
    createApp({
      setup() {
        const count = ref(0);
        return { count };
      },
      template: `
        <div style="padding: 16px; border: 1px solid #ccc">
          <h2>Widget Counter</h2>
          <button @click="count++">Click {{ count }}</button>
        </div>
      `,
    }).mount('#widget-counter');

    // App 2 — Clock (độc lập với app 1)
    createApp({
      setup() {
        const time = ref(new Date().toLocaleTimeString());
        let timer;
        onMounted(() => {
          timer = setInterval(() => {
            time.value = new Date().toLocaleTimeString();
          }, 1000);
        });
        onUnmounted(() => clearInterval(timer));
        return { time };
      },
      template: `
        <div style="padding: 16px; border: 1px solid #ccc">
          <h2>Widget Clock</h2>
          <p>{{ time }}</p>
        </div>
      `,
    }).mount('#widget-clock');
  </script>
</body>
</html>
```

Pattern này hữu ích khi muốn **nhúng Vue vào trang Razor truyền thống** — không cần SPA toàn bộ.

### Vue với CDN (không cần Vite)

Bạn có thể dùng Vue mà không cần Node/build:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Vue CDN</title>
  <script src="https://unpkg.com/vue@3"></script>
</head>
<body>
  <div id="app">
    {{ message }}
    <button @click="count++">Click {{ count }}</button>
  </div>

  <script>
    const { createApp, ref } = Vue;
    createApp({
      setup() {
        return {
          message: ref('Hello Vue!'),
          count: ref(0),
        };
      },
    }).mount('#app');
  </script>
</body>
</html>
```

→ Mở trực tiếp file HTML là chạy. Khi nào dùng?
- Prototype nhanh.
- Nhúng vào trang Razor cũ.
- Demo / tutorial.

**Không** dùng cho production app — không có SFC, không tree-shake, performance kém.

## Thực hành

### Bài 1 — Khám phá `main.js` (~10 phút)

Mở `src/main.js` của project `vue-tutorial`. Thêm error handler:

```javascript
app.config.errorHandler = (err, instance, info) => {
  console.error('🔥 Vue Error:', err);
  console.error('Component:', instance?.$options?.name ?? 'Unknown');
  console.error('Info:', info);
};
```

Trong 1 component bất kỳ, thêm code gây lỗi để test:

```vue
<script setup>
import { ref, onMounted } from 'vue';
onMounted(() => {
  throw new Error('Test error!');
});
</script>
```

Refresh trang → mở Console → bạn thấy 🔥 Vue Error log với thông tin chi tiết.

Sau đó xóa code gây lỗi.

### Bài 2 — Bài chính: Global component + custom directive (~25 phút)

1. Đăng ký `BaseButton` (đã tạo Bài 4) thành global component:

   ```javascript
   // main.js
   import BaseButton from './components/BaseButton.vue';
   app.component('BaseButton', BaseButton);
   ```

2. Trong `App.vue`, xóa import + dùng `<BaseButton>` trực tiếp — không cần import. Vẫn chạy được.

3. Tạo custom directive `v-focus`:

   ```javascript
   // main.js
   app.directive('focus', {
     mounted(el) {
       el.focus();
     },
   });
   ```

4. Tạo `src/components/FocusInput.vue`:

   ```vue
   <template>
     <input v-focus type="text" placeholder="Tự focus khi mount" />
   </template>
   ```

5. Đặt `<FocusInput />` trong App. Refresh trang → input tự focus.

6. Thêm directive `v-uppercase`:

   ```javascript
   app.directive('uppercase', {
     mounted(el) {
       el.addEventListener('input', () => {
         el.value = el.value.toUpperCase();
       });
     },
   });
   ```

   Dùng:
   ```vue
   <input v-uppercase type="text" />
   ```

   Gõ vào → tự chuyển HOA.

### Bài 3 — Thử thách: Multi-app embed (optional)

Tạo file `public/widget.html` (public/ → URL trực tiếp):

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Embed Vue Widget</title>
</head>
<body>
  <h1>Trang Razor giả lập (không Vue)</h1>
  <p>Đây là trang HTML tĩnh, không có Vue.</p>

  <div id="widget-1"></div>
  <div id="widget-2"></div>

  <p>Còn lại trang vẫn HTML tĩnh.</p>

  <script type="module">
    import { createApp, ref } from 'https://unpkg.com/vue@3/dist/vue.esm-browser.js';

    createApp({
      setup() {
        return { count: ref(0) };
      },
      template: `
        <div style="padding:16px; background:#eef; margin:16px 0">
          Vue widget 1 - count: <button @click="count++">{{ count }}</button>
        </div>
      `,
    }).mount('#widget-1');

    createApp({
      setup() {
        const items = ref(['apple', 'banana', 'cherry']);
        return { items };
      },
      template: `
        <div style="padding:16px; background:#efe; margin:16px 0">
          Vue widget 2 - list:
          <ul>
            <li v-for="item in items" :key="item">{{ item }}</li>
          </ul>
        </div>
      `,
    }).mount('#widget-2');
  </script>
</body>
</html>
```

Vào `http://localhost:5173/widget.html` (file `public/` được serve trực tiếp). Bạn thấy: trang HTML tĩnh có 2 Vue widget độc lập nhau.

Đây là pattern để **modernize từng phần** trang web cũ — không cần rewrite cả app sang SPA.

## Tự kiểm tra

- [ ] Tôi hiểu `createApp` tạo app instance độc lập.
- [ ] Tôi biết `app.use()` để cài plugin (Router, Pinia).
- [ ] Tôi biết `app.component()` để đăng ký global component.
- [ ] Tôi biết `app.directive()` để tạo custom directive.
- [ ] Tôi viết được `app.config.errorHandler` cho global error catching.
- [ ] Tôi biết có thể tạo nhiều Vue app trên cùng trang.
- [ ] Tôi liên tưởng được `main.js` với `Program.cs` của .NET.

## Kết thúc Giai đoạn 5 🎉

Hoàn thành GĐ5 nghĩa là bạn:

- Có project Vue 3 đang chạy trên máy.
- Hiểu cấu trúc project và vai trò mỗi file.
- Tự tạo được component .vue đầu tiên.
- Hiểu cách app khởi động và config.

→ **Bạn đã sẵn sàng học Vue Core**.

**Bước kế** — [Giai đoạn 6: Vue Core — Template & Reactivity](../06-vue-core-template-va-reactivity/): học `v-bind`, `v-on`, `v-model`, `ref`/`reactive`, `computed`, `watch`, lifecycle hooks. Đây là **70% công sức Vue dev hàng ngày**.

## Tham khảo

- Vue Application API: <https://vuejs.org/api/application.html>
- `createApp`: <https://vuejs.org/api/application.html#createapp>
- App config: <https://vuejs.org/api/application.html#app-config>
- Plugins: <https://vuejs.org/guide/reusability/plugins.html>

---

⬅ [Bài 4: SFC](./04-cau-truc-project-va-single-file-component.md) &nbsp;|&nbsp; ➡ [Giai đoạn 6 - Bài 1: Template syntax](../06-vue-core-template-va-reactivity/01-template-syntax-va-interpolation.md)
