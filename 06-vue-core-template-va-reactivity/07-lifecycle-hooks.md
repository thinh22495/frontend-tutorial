# Giai đoạn 6 - Bài 7: Lifecycle hooks trong Composition API

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **lifecycle** của Vue component — từ tạo đến hủy.
- Sử dụng các hook chính: `onMounted`, `onUnmounted`, `onBeforeMount`, `onBeforeUnmount`, `onUpdated`, `onActivated`, `onDeactivated`.
- Hiểu **khi nào dùng hook nào** — bảng quyết định.
- Pattern chuẩn: fetch khi mount, cleanup khi unmount.
- Sử dụng **`onErrorCaptured`** để bắt error trong descendant.
- So sánh với Blazor: `OnInitialized`, `OnAfterRender`, `Dispose`.
- Hoàn thành GĐ6 với kiến thức Vue Core đầy đủ.

## Lý thuyết

### 1. Lifecycle là gì?

Mỗi component có **vòng đời**:

```
1. Tạo instance (script setup chạy)
2. Compile template
3. MOUNT vào DOM        ← onMounted
4. (Update mỗi lần state đổi)  ← onUpdated
5. UNMOUNT khỏi DOM     ← onUnmounted
```

Bạn có thể **móc** code vào từng giai đoạn để chạy logic phù hợp.

### 2. Các lifecycle hook chính

```vue
<script setup>
import {
  onBeforeMount,
  onMounted,
  onBeforeUpdate,
  onUpdated,
  onBeforeUnmount,
  onUnmounted,
} from 'vue';

onBeforeMount(() => {
  // Trước khi mount vào DOM
  // - script setup đã chạy
  // - DOM chưa có
});

onMounted(() => {
  // Mount xong, DOM có thật
  // - Fetch data lần đầu
  // - Setup library 3rd party (chart, map, editor)
  // - addEventListener vào window/document
});

onBeforeUpdate(() => {
  // Trước khi re-render do state đổi
});

onUpdated(() => {
  // Sau khi re-render xong
  // ⚠ Cẩn thận - chạy MỌI lần state đổi
});

onBeforeUnmount(() => {
  // Trước khi destroy
  // - Save data lần cuối
});

onUnmounted(() => {
  // Đã unmount
  // - Cleanup: clearInterval, removeEventListener, cancel API
});
</script>
```

### 3. Sơ đồ lifecycle đầy đủ

```
                      createApp().mount('#app')
                              │
                              ▼
                  ┌───────────────────────┐
                  │ script setup chạy     │
                  │ ref, reactive, ...    │
                  │ watch khai báo         │
                  └───────────┬───────────┘
                              │
                              ▼
                         onBeforeMount
                              │
                              ▼
                      Render template → DOM
                              │
                              ▼
                         onMounted        ★ phổ biến nhất
                              │
                              ▼
                       Component "alive"
                  ┌───────────┴────────────┐
                  │ Mỗi khi state đổi:     │
                  │ - onBeforeUpdate       │
                  │ - re-render            │
                  │ - onUpdated            │
                  └───────────┬────────────┘
                              │
                              ▼ (khi cha unmount hoặc v-if=false)
                       onBeforeUnmount
                              │
                              ▼
                      Cleanup (watcher, computed)
                              │
                              ▼
                         onUnmounted    ★ cleanup chính
```

### 4. `onMounted` — Hook quan trọng nhất

```vue
<script setup>
import { ref, onMounted } from 'vue';

const users = ref([]);
const loading = ref(true);

onMounted(async () => {
  try {
    const response = await fetch('/api/users');
    users.value = await response.json();
  } finally {
    loading.value = false;
  }
});
</script>

<template>
  <p v-if="loading">Loading...</p>
  <ul v-else>
    <li v-for="u in users" :key="u.id">{{ u.name }}</li>
  </ul>
</template>
```

90% case bạn dùng `onMounted` để:
- Fetch data lần đầu.
- Setup library cần DOM (charts, maps, video player).
- Listen global event.

### 5. `onUnmounted` — Cleanup

Mọi resource setup trong `onMounted` phải cleanup:

```vue
<script setup>
import { onMounted, onUnmounted } from 'vue';

let timer;
let chart;
let handleResize;

onMounted(() => {
  // Timer
  timer = setInterval(() => console.log('tick'), 1000);

  // Library
  chart = new Chart(document.getElementById('chart'));

  // Global event
  handleResize = () => console.log('resized');
  window.addEventListener('resize', handleResize);
});

onUnmounted(() => {
  clearInterval(timer);
  chart?.destroy();
  window.removeEventListener('resize', handleResize);
});
</script>
```

**Quên cleanup → memory leak**. Đặc biệt khi navigate giữa các page (sẽ học GĐ8).

### 6. Pattern: Fetch khi mount + Refresh khi prop đổi

```vue
<script setup>
import { ref, onMounted, watch } from 'vue';

const props = defineProps(['userId']);
const user = ref(null);
const loading = ref(false);

async function fetchUser() {
  loading.value = true;
  user.value = await api.getUser(props.userId);
  loading.value = false;
}

// Fetch lần đầu khi mount
onMounted(fetchUser);

// Re-fetch khi prop đổi
watch(() => props.userId, fetchUser);

// Hoặc gộp: watch với immediate=true (chạy ngay như onMounted)
watch(() => props.userId, fetchUser, { immediate: true });
</script>
```

### 7. `onUpdated` — Sau mỗi re-render

```vue
<script setup>
import { ref, onUpdated } from 'vue';

const count = ref(0);

onUpdated(() => {
  console.log('Component updated, count =', count.value);
});
</script>
```

**⚠ Cẩn thận**:
- Chạy SAU MỖI re-render (khi ANY state đổi).
- Không phải khi `count` đổi cụ thể (đó là `watch`).
- Đừng modify state trong `onUpdated` → vòng lặp vô tận.

Hiếm khi cần. Nếu thấy mình dùng `onUpdated`, suy nghĩ lại — có thể `watch` mới đúng.

### 8. `onActivated` / `onDeactivated` — Cho `<KeepAlive>`

`<KeepAlive>` giữ component không destroy khi unmount (dùng cho tab system):

```vue
<KeepAlive>
  <component :is="currentTab" />
</KeepAlive>
```

Component bên trong KeepAlive:

```vue
<script setup>
import { onActivated, onDeactivated, onMounted } from 'vue';

onMounted(() => console.log('Mounted (lần đầu)'));
onActivated(() => console.log('Activated (mỗi khi hiện lại)'));
onDeactivated(() => console.log('Deactivated (mỗi khi ẩn)'));
</script>
```

Lifecycle:
- Mount lần đầu: `onMounted` + `onActivated`.
- Ẩn (deactivate): `onDeactivated`.
- Hiện lại: `onActivated` (KHÔNG mount lại).
- Hủy hẳn: `onUnmounted`.

### 9. `onErrorCaptured` — Bắt error từ component con

```vue
<script setup>
import { onErrorCaptured, ref } from 'vue';

const error = ref(null);

onErrorCaptured((err, instance, info) => {
  console.error('Lỗi từ con:', err);
  error.value = err.message;
  return false;   // false = chặn error propagate lên trên
});
</script>

<template>
  <div v-if="error" class="error">{{ error }}</div>
  <slot v-else />
</template>
```

Pattern: Error Boundary component (giống React).

### 10. Bảng tổng kết khi nào dùng hook nào

| Mục đích | Hook |
|---|---|
| Fetch data lần đầu | `onMounted` |
| Setup chart/map/editor | `onMounted` |
| Listen global event (`window`, `document`) | `onMounted` + cleanup `onUnmounted` |
| Subscribe pub/sub, WebSocket | `onMounted` + cleanup `onUnmounted` |
| `setInterval` / `setTimeout` | `onMounted` + `clearInterval` `onUnmounted` |
| Save data trước khi rời | `onBeforeUnmount` |
| React khi state cụ thể đổi | `watch` (KHÔNG phải onUpdated) |
| Compute giá trị từ state | `computed` (KHÔNG phải watch) |
| Manipulate DOM lần đầu | `onMounted` |
| Pure: từ data → derived data | `computed` |

### 11. So sánh với Blazor

| Vue | Blazor |
|---|---|
| `onBeforeMount` | `OnParametersSet` (gần) |
| `onMounted` | `OnAfterRenderAsync(firstRender: true)` |
| `onUpdated` | `OnAfterRenderAsync(firstRender: false)` |
| `onBeforeUnmount` | `DisposeAsync` |
| `onUnmounted` | `Dispose` |

Cùng concept. Blazor tách `OnInitialized` (server) vs `OnAfterRender` (client) vì có 2 mode. Vue chỉ chạy client → đơn giản hơn.

## Mô tả & Giải thích

### Cleanup pattern — Quan trọng nhất

```vue
<script setup>
import { onMounted, onUnmounted } from 'vue';

let intervalId;
let abortController;

onMounted(async () => {
  // 1. Timer
  intervalId = setInterval(refresh, 5000);

  // 2. Listen window
  window.addEventListener('keydown', handleEsc);

  // 3. Fetch with abort
  abortController = new AbortController();
  await fetch('/api/data', { signal: abortController.signal });
});

onUnmounted(() => {
  clearInterval(intervalId);
  window.removeEventListener('keydown', handleEsc);
  abortController?.abort();
});

function refresh() { /* ... */ }
function handleEsc(e) { if (e.key === 'Escape') closeModal(); }
</script>
```

Bỏ cleanup sẽ leak memory khi navigate page. Đặc biệt nguy hiểm cho SPA.

### Tip: Wrap cleanup vào composable

Khi dùng pattern setup-cleanup nhiều lần, tách thành composable:

```javascript
// src/composables/useInterval.js
import { onMounted, onUnmounted } from 'vue';

export function useInterval(callback, delay) {
  let id;
  onMounted(() => { id = setInterval(callback, delay); });
  onUnmounted(() => { clearInterval(id); });
}

// Sử dụng:
useInterval(() => refresh(), 5000);
```

Composable tự xử lý lifecycle — chỉ gọi 1 dòng. Sẽ học chi tiết GĐ7.

### Common pitfall: Setup trong template

```vue
<!-- ❌ KHÔNG fetch trong template -->
<template>
  <p>{{ fetchUserName() }}</p>   <!-- fetch mỗi lần render! -->
</template>

<!-- ✅ Fetch trong onMounted -->
<script setup>
const userName = ref('');
onMounted(async () => {
  userName.value = await fetchUserName();
});
</script>

<template>
  <p>{{ userName }}</p>
</template>
```

### `script setup` chạy khi nào?

`script setup` chạy **mỗi lần component được tạo** — tương đương `setup()` của Composition API. Code top-level chạy 1 lần khi component mount.

```vue
<script setup>
console.log('Chạy 1 lần khi component tạo');

const count = ref(0);

// Code này chạy MỖI khi render → ko nên đặt code phức tạp
// (chỉ chạy 1 lần thôi - đừng nhầm)
</script>
```

Đừng nhầm với `onUpdated` (chạy mỗi re-render).

## Code mẫu

Tạo `src/components/LifecycleDemo.vue`:

```vue
<script setup>
import {
  ref,
  computed,
  onBeforeMount,
  onMounted,
  onBeforeUpdate,
  onUpdated,
  onBeforeUnmount,
  onUnmounted,
} from 'vue';

const props = defineProps({
  visible: Boolean,
});

const count = ref(0);
const time = ref(new Date().toLocaleTimeString());
const messages = ref([]);

function log(msg) {
  messages.value.unshift(`${new Date().toLocaleTimeString()}: ${msg}`);
  if (messages.value.length > 10) messages.value.pop();
  console.log('[Lifecycle]', msg);
}

// === Lifecycle ===
onBeforeMount(() => log('🟡 onBeforeMount'));
onMounted(() => log('🟢 onMounted'));
onBeforeUpdate(() => log('🟠 onBeforeUpdate'));
onUpdated(() => log('🔵 onUpdated'));
onBeforeUnmount(() => log('🟣 onBeforeUnmount'));
onUnmounted(() => console.log('[Lifecycle] 🔴 onUnmounted'));

// === Resources setup with cleanup ===
let intervalId;
let handleKeydown;

onMounted(() => {
  // 1. Timer
  intervalId = setInterval(() => {
    time.value = new Date().toLocaleTimeString();
  }, 1000);

  // 2. Listen window
  handleKeydown = (e) => {
    if (e.key === 'ArrowUp') count.value++;
    if (e.key === 'ArrowDown') count.value--;
  };
  window.addEventListener('keydown', handleKeydown);

  // 3. Initial fetch
  log('🌐 Mock fetch data...');
});

onUnmounted(() => {
  clearInterval(intervalId);
  window.removeEventListener('keydown', handleKeydown);
});
</script>

<template>
  <div class="lifecycle">
    <h2>Lifecycle Demo</h2>
    <p>Time: <strong>{{ time }}</strong> (cập nhật mỗi giây qua setInterval)</p>
    <p>Count: <strong>{{ count }}</strong> (nhấn ↑/↓)</p>
    <button @click="count++">Inc</button>
    <button @click="count = 0">Reset</button>

    <h3>Event log:</h3>
    <ul>
      <li v-for="(msg, i) in messages" :key="i">{{ msg }}</li>
    </ul>
    <p><small>Mở Console (F12) để xem log đầy đủ.</small></p>
  </div>
</template>

<style scoped>
.lifecycle {
  background: #f9fafb; padding: 16px; border-radius: 8px;
  border: 2px solid #2563eb;
}
button { padding: 6px 12px; margin: 4px; }
ul {
  background: white; padding: 8px;
  font-family: monospace; font-size: 12px;
  max-height: 200px; overflow-y: auto;
}
li { padding: 2px 0; }
</style>
```

Wrapper để toggle component:

```vue
<!-- App.vue -->
<script setup>
import { ref } from 'vue';
import LifecycleDemo from './components/LifecycleDemo.vue';

const showDemo = ref(true);
</script>

<template>
  <main>
    <button @click="showDemo = !showDemo">
      {{ showDemo ? 'Unmount' : 'Mount' }} component
    </button>
    <LifecycleDemo v-if="showDemo" />
  </main>
</template>
```

Toggle button:
- **Mount** → log: `🟡 onBeforeMount`, `🟢 onMounted`.
- **Inc count** → log: `🟠 onBeforeUpdate`, `🔵 onUpdated`.
- **Unmount** → log: `🟣 onBeforeUnmount`, `🔴 onUnmounted`. Timer stop, listener removed.

## Thực hành

### Bài 1 — Warm-up: Clock component (~10 phút)

Tạo `Clock.vue`:

```vue
<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const now = ref(new Date());
let timer;

onMounted(() => {
  timer = setInterval(() => {
    now.value = new Date();
  }, 1000);
});

onUnmounted(() => {
  clearInterval(timer);
});

const formatted = computed(() => now.value.toLocaleTimeString('vi-VN'));
</script>

<template>
  <div class="clock">⏰ {{ formatted }}</div>
</template>
```

Toggle clock on/off trong App.vue. Xác nhận setInterval cleanup khi unmount (mở DevTools → Performance Monitor → check số timer).

### Bài 2 — Bài chính: Stopwatch + Pomodoro (~40 phút)

Tạo `Pomodoro.vue`:

```vue
<script setup>
import { ref, computed, onUnmounted } from 'vue';

const WORK_TIME = 25 * 60;     // 25 phút
const BREAK_TIME = 5 * 60;     // 5 phút

const mode = ref('work');       // 'work' | 'break'
const secondsLeft = ref(WORK_TIME);
const isRunning = ref(false);

let timer;

// TODO:
// const minutes = computed(...);
// const seconds = computed(...);
// const formatted = computed(...);  // "25:00"
// const progress = computed(...);    // 0-100%

function start() { /* */ }
function pause() { /* */ }
function reset() { /* */ }
function switchMode() { /* */ }

onUnmounted(() => clearInterval(timer));
</script>

<template>
  <!-- TODO -->
</template>
```

**Yêu cầu**:

1. **Computed**:
   - `minutes`: `Math.floor(secondsLeft / 60)`.
   - `seconds`: `secondsLeft % 60`.
   - `formatted`: `'25:00'` (pad 0).
   - `progress`: %, từ 0 → 100 theo thời gian đã trôi.

2. **Logic**:
   - `start()`: `setInterval` giảm `secondsLeft` mỗi giây. Khi = 0 → switch mode + reset time + alert/beep.
   - `pause()`: `clearInterval`.
   - `reset()`: stop + reset về full time của mode.
   - `switchMode()`: đổi giữa work/break + reset time.

3. **Template**:
   - Mode label: "Work" hoặc "Break" với màu khác.
   - Time display lớn ở giữa.
   - Progress bar (circular hoặc linear).
   - Buttons: Start/Pause toggle, Reset.
   - Counter "Hoàn thành X pomodoros".

4. **Cleanup**: `onUnmounted` clear timer.

### Bài 3 — Thử thách: Auto-save form (optional)

Tạo `AutoSaveForm.vue`:

```vue
<script setup>
import { ref, watch, onUnmounted } from 'vue';

const STORAGE_KEY = 'form-draft';

const form = ref(
  JSON.parse(localStorage.getItem(STORAGE_KEY) ?? 'null') ??
  { title: '', content: '' }
);

const isSaving = ref(false);
const lastSaved = ref(null);

let saveTimer;

// Watch form → debounced save
watch(form, () => {
  isSaving.value = true;
  clearTimeout(saveTimer);
  saveTimer = setTimeout(() => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(form.value));
    lastSaved.value = new Date();
    isSaving.value = false;
  }, 1000);
}, { deep: true });

// Save khi rời page
function handleBeforeUnload() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(form.value));
}

onMounted(() => {
  window.addEventListener('beforeunload', handleBeforeUnload);
});

onUnmounted(() => {
  window.removeEventListener('beforeunload', handleBeforeUnload);
});
</script>

<template>
  <form>
    <input v-model="form.title" placeholder="Title" />
    <textarea v-model="form.content" rows="10" placeholder="Content"></textarea>

    <p v-if="isSaving">💾 Saving...</p>
    <p v-else-if="lastSaved">
      ✅ Saved {{ lastSaved.toLocaleTimeString() }}
    </p>
  </form>
</template>
```

Test:
1. Gõ vào form.
2. 1s sau ngừng gõ → "Saved".
3. Reload trang → form giữ giá trị.
4. Trong DevTools, mở 2 tab cùng trang → mỗi tab giữ state riêng.

## Tự kiểm tra

- [ ] Tôi biết sơ đồ lifecycle Vue.
- [ ] Tôi luôn nhớ cleanup trong `onUnmounted` cho mọi resource setup ở `onMounted`.
- [ ] Tôi dùng `onMounted` cho fetch initial data, không phải `onBeforeMount`.
- [ ] Tôi không dùng `onUpdated` cho logic data — đó là job của `watch`.
- [ ] Tôi biết `watch + immediate: true` là alternative cho `onMounted + watch`.
- [ ] Tôi biết `onErrorCaptured` cho Error Boundary.

## Kết thúc Giai đoạn 6 🎉

Hoàn thành GĐ6 = bạn nắm **trái tim Vue**:

- Template syntax & interpolation.
- Directives (v-bind, v-on, v-model).
- Conditional (v-if/show) và list (v-for).
- Reactivity (ref/reactive).
- Computed & Watch.
- Lifecycle hooks.

→ Bạn có thể **viết được 90% UI logic** của 1 SPA Vue chỉ với kiến thức GĐ6.

**Bước kế** — [Giai đoạn 7: Components & Composition API](../07-components-va-composition-api/): học cách tách app thành nhiều component nhỏ, props/emit, slot, composable, form validation. Đây là cách bạn scale Vue project lên kích thước thực tế.

## Tham khảo

- Lifecycle Hooks: <https://vuejs.org/guide/essentials/lifecycle.html>
- Composition API: Lifecycle hooks: <https://vuejs.org/api/composition-api-lifecycle.html>
- `<KeepAlive>`: <https://vuejs.org/guide/built-ins/keep-alive.html>

---

⬅ [Bài 6: computed & watch](./06-computed-va-watch.md) &nbsp;|&nbsp; ➡ [Giai đoạn 7 — Components & Composition API](../07-components-va-composition-api/01-component-co-ban-va-props.md)
