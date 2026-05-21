# Giai đoạn 7 - Bài 6: Async Component và Suspense

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **async component** — component được load bất đồng bộ (lazy load).
- Sử dụng **`defineAsyncComponent`** với options đầy đủ.
- Hiểu **code splitting** và lợi ích cho performance.
- Sử dụng **`<Suspense>`** — Vue's built-in cho loading state.
- Combine async component + Suspense + Error Boundary.
- Lazy load route (preview cho GĐ8).
- So sánh với `OwningComponentBase` của Blazor.

## Lý thuyết

### 1. Vấn đề: Bundle size lớn

Khi build production, mọi import được bundle:

```javascript
// main.js
import App from './App.vue';
import HomePage from './pages/HomePage.vue';
import AdminPage from './pages/AdminPage.vue';    // ← 500KB
import ReportPage from './pages/ReportPage.vue';  // ← 300KB
import Charts from './components/Charts.vue';     // ← 1MB
```

Bundle final = tổng các file → user phải tải hết **lần đầu**. Trang load chậm.

Đa số user không bao giờ vào Admin/Report. Tại sao tải?

→ **Code splitting**: tách bundle thành nhiều chunk, load on-demand.

### 2. Dynamic import — Native ES module feature

```javascript
// Thay vì:
import HeavyChart from './HeavyChart.vue';

// Dùng:
const HeavyChart = () => import('./HeavyChart.vue');
//                  ^^^ trả về Promise
```

`import()` (như function) trả Promise. Vite/Webpack sẽ tách module này thành chunk riêng — chỉ tải khi gọi.

### 3. `defineAsyncComponent` — Vue API

```vue
<script setup>
import { defineAsyncComponent } from 'vue';

const HeavyChart = defineAsyncComponent(() => import('./HeavyChart.vue'));
</script>

<template>
  <button @click="showChart = !showChart">Toggle chart</button>
  <HeavyChart v-if="showChart" />
</template>
```

Khi `HeavyChart` được render lần đầu:
1. Vue gọi function loader.
2. Tải file `HeavyChart-xyz.js` (chunk riêng).
3. Render component.

Kết quả: chunk này KHÔNG có trong bundle chính. Tải sau khi cần.

Kiểm tra: `npm run build` → xem `dist/assets/` — sẽ thấy nhiều chunk khác nhau.

### 4. `defineAsyncComponent` với options đầy đủ

```javascript
const AsyncComp = defineAsyncComponent({
  loader: () => import('./AsyncComp.vue'),

  // Loading state - hiển thị khi đang tải
  loadingComponent: LoadingSpinner,
  delay: 200,  // chờ 200ms trước khi show loading (tránh flash)

  // Error state - khi load fail
  errorComponent: ErrorDisplay,
  timeout: 5000,  // sau 5s mà chưa load xong → coi như error

  // (Vue 3.4+) - cấu hình retry
  onError(error, retry, fail, attempts) {
    if (error.message.includes('timeout') && attempts <= 3) {
      retry();
    } else {
      fail();
    }
  },
});
```

### 5. `<Suspense>` — Built-in loading state

Vue cung cấp component `<Suspense>` để xử lý async children dễ hơn:

```vue
<template>
  <Suspense>
    <!-- Default slot - async component -->
    <UserProfile />

    <!-- Fallback slot - hiện trong khi UserProfile đang load -->
    <template #fallback>
      <p>⏳ Loading user...</p>
    </template>
  </Suspense>
</template>
```

#### Async setup function

Khi component có **top-level await** trong `<script setup>`:

```vue
<!-- UserProfile.vue -->
<script setup>
const user = await fetch('/api/me').then(r => r.json());
</script>

<template>
  <div>
    <h2>{{ user.name }}</h2>
    <p>{{ user.email }}</p>
  </div>
</template>
```

→ Component tự động trở thành "async" — `<Suspense>` chờ data load xong rồi mới render.

### 6. Suspense vs async component — Khi nào dùng cái nào?

| | `defineAsyncComponent` | `<Suspense>` + async setup |
|---|---|---|
| Lý do | Lazy load chunk (file lớn) | Đợi data trước khi render |
| Loading | `loadingComponent` | `#fallback` slot |
| Pattern | `import('./X.vue')` | top-level `await` |
| Sử dụng | Component nặng | Component cần data async |

Có thể **combine**:

```vue
<template>
  <Suspense>
    <AsyncReportPage />     <!-- vừa lazy load vừa fetch -->

    <template #fallback>
      <Skeleton />
    </template>
  </Suspense>
</template>

<script setup>
import { defineAsyncComponent } from 'vue';
const AsyncReportPage = defineAsyncComponent(() => import('./ReportPage.vue'));
</script>
```

### 7. Pattern: Lazy load tab content

```vue
<script setup>
import { ref, defineAsyncComponent } from 'vue';

const activeTab = ref('overview');

const tabs = {
  overview: defineAsyncComponent(() => import('./tabs/Overview.vue')),
  analytics: defineAsyncComponent(() => import('./tabs/Analytics.vue')),
  reports: defineAsyncComponent(() => import('./tabs/Reports.vue')),
};
</script>

<template>
  <nav>
    <button v-for="tab in Object.keys(tabs)" :key="tab" @click="activeTab = tab">
      {{ tab }}
    </button>
  </nav>

  <Suspense>
    <component :is="tabs[activeTab]" />
    <template #fallback>⏳ Loading {{ activeTab }}...</template>
  </Suspense>
</template>
```

User chỉ tải code cho tab họ xem. Performance tốt hơn nhiều.

### 8. Suspense với error handling

`<Suspense>` không tự handle error. Cần combine với `onErrorCaptured` (Bài 7 GĐ6) hoặc Error Boundary:

```vue
<!-- ErrorBoundary.vue -->
<script setup>
import { ref, onErrorCaptured } from 'vue';

const error = ref(null);

onErrorCaptured((err) => {
  error.value = err;
  return false;   // prevent error propagation
});

function retry() {
  error.value = null;
}
</script>

<template>
  <div v-if="error">
    <p>❌ {{ error.message }}</p>
    <button @click="retry">Thử lại</button>
  </div>
  <slot v-else />
</template>
```

```vue
<!-- Sử dụng -->
<ErrorBoundary>
  <Suspense>
    <AsyncPage />
    <template #fallback>Loading...</template>
  </Suspense>
</ErrorBoundary>
```

3-tầng: Error Boundary > Suspense > AsyncComponent.

### 9. Lazy route (sneak peek cho GĐ8)

Vue Router native support lazy load:

```javascript
const routes = [
  { path: '/', component: () => import('./pages/Home.vue') },
  { path: '/admin', component: () => import('./pages/Admin.vue') },
  { path: '/report', component: () => import('./pages/Report.vue') },
];
```

Mỗi route 1 chunk riêng. SPA load page tương ứng khi navigate.

### 10. So sánh với .NET / Blazor

```csharp
// Blazor server: lazy load assembly
[Route("/admin")]
@page "/admin"
@code {
    [Inject] private IServiceProvider Provider { get; set; }
    // Lazy load service
}
```

Blazor có Lazy Loading Assemblies cho WebAssembly:

```xml
<BlazorWebAssemblyLazyLoad Include="Admin.dll" />
```

Vue + Vite: dùng dynamic import, trực tiếp ở code level, không cần build tool config phức tạp.

## Mô tả & Giải thích

### Khi nào lazy load?

✅ **Nên lazy**:
- Route không phải landing page.
- Component nặng (chart, editor, video player).
- Modal hiếm khi mở.
- Admin/reports section.

❌ **Không lazy**:
- Component nhỏ (< 10KB).
- Component hiển thị ngay đầu trang.
- Tooltip, button, badge.

Quy tắc: lazy mọi chunk > 100KB và không xuất hiện ngay đầu trang.

### Performance: Preload

Chunk lazy không bị block initial load. Nhưng nếu user **chắc chắn sẽ click** → có thể preload:

```html
<!-- index.html -->
<link rel="modulepreload" href="/assets/AdminPage-xyz.js">
```

Hoặc Vite tự thêm khi config.

### Common pitfall: Async component không cần state

```vue
<!-- ❌ Vô nghĩa - component nhỏ, lazy không có lợi -->
const Hello = defineAsyncComponent(() => import('./Hello.vue'));

<!-- ✅ Hợp lý - chỉ render khi cần -->
const ReportChart = defineAsyncComponent(() => import('./ReportChart.vue'));
<ReportChart v-if="showReport" />
```

Lazy quá nhỏ tăng overhead (HTTP request) mà không tiết kiệm bytes.

### Pattern: Skeleton loader

```vue
<!-- UserCardSkeleton.vue -->
<template>
  <div class="skeleton">
    <div class="skeleton-avatar"></div>
    <div class="skeleton-text" style="width: 60%"></div>
    <div class="skeleton-text" style="width: 80%"></div>
  </div>
</template>

<style scoped>
.skeleton-avatar, .skeleton-text {
  background: linear-gradient(90deg, #eee, #ddd, #eee);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
}
.skeleton-avatar { width: 60px; height: 60px; border-radius: 50%; }
.skeleton-text { height: 16px; margin: 8px 0; border-radius: 4px; }
@keyframes shimmer {
  0% { background-position: 100% 0; }
  100% { background-position: -100% 0; }
}
</style>
```

```vue
<Suspense>
  <UserCard />
  <template #fallback>
    <UserCardSkeleton />
  </template>
</Suspense>
```

UX tốt hơn nhiều so với spinner đơn thuần.

## Code mẫu

### Folder structure

```
src/
├── components/
│   ├── LoadingSpinner.vue
│   ├── ErrorDisplay.vue
│   └── UserCardSkeleton.vue
├── pages/
│   ├── Overview.vue
│   ├── HeavyChart.vue
│   └── AdminPanel.vue
└── App.vue
```

### `src/components/LoadingSpinner.vue`

```vue
<template>
  <div class="spinner-wrap">
    <div class="spinner"></div>
    <p>Đang tải...</p>
  </div>
</template>

<style scoped>
.spinner-wrap { text-align: center; padding: 40px; color: #6b7280; }
.spinner {
  width: 40px; height: 40px; border: 4px solid #e5e7eb;
  border-top-color: #2563eb; border-radius: 50%;
  animation: spin 1s linear infinite;
  margin: 0 auto 12px;
}
@keyframes spin { to { transform: rotate(360deg); } }
</style>
```

### `src/components/ErrorDisplay.vue`

```vue
<template>
  <div class="error">
    <p>❌ Không tải được component</p>
    <button @click="$emit('retry')">Thử lại</button>
  </div>
</template>

<script setup>
defineEmits(['retry']);
</script>

<style scoped>
.error { padding: 40px; text-align: center; color: #ef4444; background: #fef2f2; border-radius: 8px; }
</style>
```

### `src/pages/HeavyChart.vue` (giả lập component nặng)

```vue
<script setup>
// Giả lập import lib lớn (vd: chart.js)
await new Promise(r => setTimeout(r, 1500));   // top-level await
</script>

<template>
  <div class="chart">
    <h2>📊 Heavy Chart</h2>
    <p>Component này giả lập 1.5s load time.</p>
    <div class="bars">
      <div v-for="n in 10" :key="n" :style="{ height: Math.random() * 100 + 'px' }"></div>
    </div>
  </div>
</template>

<style scoped>
.chart { padding: 24px; background: white; border-radius: 8px; }
.bars { display: flex; gap: 4px; align-items: flex-end; height: 120px; }
.bars > div { flex: 1; background: linear-gradient(180deg, #2563eb, #7c3aed); border-radius: 4px 4px 0 0; }
</style>
```

### `src/App.vue`

```vue
<script setup>
import { ref, defineAsyncComponent } from 'vue';
import LoadingSpinner from './components/LoadingSpinner.vue';
import ErrorDisplay from './components/ErrorDisplay.vue';

// 1. Simple async component
const SimpleAsync = defineAsyncComponent(() =>
  // Simulate slow loading
  new Promise(resolve => {
    setTimeout(() => resolve(import('./pages/Overview.vue')), 1000);
  })
);

// 2. With loading + error + timeout
const AdvancedAsync = defineAsyncComponent({
  loader: () => import('./pages/HeavyChart.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  delay: 200,
  timeout: 5000,
});

// 3. Toggle states
const showSimple = ref(false);
const showAdvanced = ref(false);
const showSuspense = ref(false);

// 4. Tab system với lazy load
const activeTab = ref(null);
const tabs = {
  home: defineAsyncComponent(() => import('./pages/Overview.vue')),
  chart: defineAsyncComponent(() => import('./pages/HeavyChart.vue')),
};
</script>

<template>
  <main>
    <h1>Async Component & Suspense Demo</h1>

    <section>
      <h2>1. Simple defineAsyncComponent</h2>
      <button @click="showSimple = !showSimple">
        Toggle Simple Async
      </button>
      <SimpleAsync v-if="showSimple" />
    </section>

    <section>
      <h2>2. Advanced (loading + timeout)</h2>
      <button @click="showAdvanced = !showAdvanced">
        Toggle Advanced Async
      </button>
      <AdvancedAsync v-if="showAdvanced" />
    </section>

    <section>
      <h2>3. Suspense với async setup</h2>
      <button @click="showSuspense = !showSuspense">
        Toggle Suspense
      </button>
      <Suspense v-if="showSuspense">
        <AdvancedAsync />
        <template #fallback>
          <p>🌀 Suspense fallback...</p>
        </template>
      </Suspense>
    </section>

    <section>
      <h2>4. Lazy loaded tabs</h2>
      <nav>
        <button @click="activeTab = 'home'">Home</button>
        <button @click="activeTab = 'chart'">Chart</button>
      </nav>

      <Suspense v-if="activeTab">
        <component :is="tabs[activeTab]" />
        <template #fallback>
          <LoadingSpinner />
        </template>
      </Suspense>

      <p v-else><small>👆 Click tab để lazy load.</small></p>
    </section>
  </main>
</template>

<style scoped>
main { max-width: 800px; margin: 0 auto; padding: 24px; font-family: system-ui, sans-serif; }
section { margin: 24px 0; padding: 16px; background: #f9fafb; border-radius: 8px; }
h2 { color: #2563eb; }
button { padding: 8px 16px; margin: 4px; cursor: pointer; }
nav button { background: #e5e7eb; border: none; border-radius: 4px; padding: 8px 16px; }
</style>
```

`npm run dev` → click các button. Mở DevTools Network → tab "JS" → thấy chunk được tải khi click. `npm run build` → xem `dist/assets/` có chunk riêng.

## Thực hành

### Bài 1 — Warm-up: Lazy modal (~10 phút)

Modal hiếm khi mở → lazy load:

```vue
<script setup>
import { defineAsyncComponent, ref } from 'vue';

const ConfirmDialog = defineAsyncComponent(() =>
  import('@/components/ConfirmDialog.vue')
);

const showDialog = ref(false);
</script>

<template>
  <button @click="showDialog = true">Delete</button>
  <ConfirmDialog v-if="showDialog" @close="showDialog = false" />
</template>
```

Lần đầu click "Delete" → modal load. Click lại → cache.

### Bài 2 — Bài chính: Dashboard với lazy widgets (~40 phút)

Tạo `Dashboard.vue` có nhiều widget, mỗi widget lazy:

```vue
<script setup>
import { defineAsyncComponent } from 'vue';
import LoadingSpinner from '@/components/LoadingSpinner.vue';

const StatsWidget = defineAsyncComponent({
  loader: () => import('@/widgets/Stats.vue'),
  loadingComponent: LoadingSpinner,
  delay: 200,
});

const ChartWidget = defineAsyncComponent({
  loader: () => import('@/widgets/Chart.vue'),
  loadingComponent: LoadingSpinner,
});

const ActivityWidget = defineAsyncComponent({
  loader: () => import('@/widgets/Activity.vue'),
  loadingComponent: LoadingSpinner,
});
</script>

<template>
  <main class="dashboard">
    <h1>Dashboard</h1>
    <div class="grid">
      <Suspense><StatsWidget /></Suspense>
      <Suspense><ChartWidget /></Suspense>
      <Suspense><ActivityWidget /></Suspense>
    </div>
  </main>
</template>

<style scoped>
.dashboard { padding: 24px; }
.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 16px; }
</style>
```

Tạo 3 widget với delay khác nhau (top-level await). Quan sát Network tab — 3 chunk được tải song song.

### Bài 3 — Thử thách: Image gallery lazy (optional)

Mỗi image card có 1 button "Xem chi tiết" → lazy load `ImageDetail.vue` (large component với editor, comments). Chỉ load khi click. Cache lần thứ 2.

## Tự kiểm tra

- [ ] Tôi viết được `defineAsyncComponent(() => import('./X.vue'))`.
- [ ] Tôi cấu hình loadingComponent + errorComponent + timeout.
- [ ] Tôi dùng `<Suspense>` cho component có async setup.
- [ ] Tôi kết hợp Suspense + async component cho lazy + fallback.
- [ ] Tôi biết khi nào nên lazy (component nặng, ít dùng).
- [ ] Tôi kiểm tra được chunk được tách trong `dist/assets/`.

## Tham khảo

- Async Components: <https://vuejs.org/guide/components/async.html>
- Suspense: <https://vuejs.org/guide/built-ins/suspense.html>
- Code splitting (Vite): <https://vitejs.dev/guide/features.html#dynamic-import>

---

⬅ [Bài 5: Composable](./05-composable-tach-logic.md) &nbsp;|&nbsp; ➡ [Bài 7: Form validation cơ bản](./07-form-validation-co-ban.md)
