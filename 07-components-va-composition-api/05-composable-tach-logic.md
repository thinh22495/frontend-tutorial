# Giai đoạn 7 - Bài 5: Composable — Tách logic tái sử dụng

## Mục tiêu

Composable là **đặc sản của Vue 3 Composition API** — và là điểm mạnh lớn nhất so với Options API cũ. Sau bài bạn sẽ:

- Hiểu **composable là gì** và vì sao quan trọng.
- Tạo composable đầu tiên: `useCounter`, `useMouse`, `useLocalStorage`.
- Áp dụng convention: tên `useXxx`, return object.
- Tách lifecycle vào composable.
- Sử dụng các **composable phổ biến** từ VueUse library.
- Hiểu khái niệm **scoped composable** (mỗi component instance riêng) vs **shared composable** (singleton).
- So sánh với **extension method / service class** của .NET.

## Lý thuyết

### 1. Composable là gì?

**Composable** = function đóng gói **logic reactive** có thể tái sử dụng giữa nhiều component.

```javascript
// useCounter.js — composable
import { ref } from 'vue';

export function useCounter(initial = 0) {
  const count = ref(initial);
  const increment = () => count.value++;
  const decrement = () => count.value--;
  const reset = () => count.value = initial;

  return { count, increment, decrement, reset };
}
```

```vue
<!-- Trong bất kỳ component -->
<script setup>
import { useCounter } from '@/composables/useCounter';

const { count, increment, reset } = useCounter(10);
</script>

<template>
  <button @click="increment">Count: {{ count }}</button>
  <button @click="reset">Reset</button>
</template>
```

→ Mọi component dùng `useCounter()` có **count độc lập** với state riêng.

### 2. Convention

| | |
|---|---|
| Tên file | `useCounter.js`, `useFetch.js` — bắt đầu `use*` |
| Tên function | `useCounter`, `useFetch` — camelCase, `use` prefix |
| Folder | `src/composables/` |
| Return | Object với `{ state, methods }` |
| State trong return | Thường là `ref` (để destructure giữ reactivity) |

### 3. Composable với side effect

Composable có thể chứa lifecycle hooks:

```javascript
// useMouse.js
import { ref, onMounted, onUnmounted } from 'vue';

export function useMouse() {
  const x = ref(0);
  const y = ref(0);

  function update(event) {
    x.value = event.pageX;
    y.value = event.pageY;
  }

  onMounted(() => window.addEventListener('mousemove', update));
  onUnmounted(() => window.removeEventListener('mousemove', update));

  return { x, y };
}
```

```vue
<script setup>
import { useMouse } from '@/composables/useMouse';
const { x, y } = useMouse();
</script>

<template>
  <p>Chuột: ({{ x }}, {{ y }})</p>
</template>
```

Composable tự cleanup khi component unmount — gọi 1 lần, lo hết.

### 4. Composable với options

```javascript
// useInterval.js
import { onMounted, onUnmounted } from 'vue';

export function useInterval(callback, delay = 1000, options = {}) {
  const { immediate = true, autoStart = true } = options;
  let id;

  function start() {
    if (immediate) callback();
    id = setInterval(callback, delay);
  }

  function stop() {
    clearInterval(id);
    id = null;
  }

  onMounted(() => { if (autoStart) start(); });
  onUnmounted(stop);

  return { start, stop };
}
```

```vue
<script setup>
import { ref } from 'vue';
import { useInterval } from '@/composables/useInterval';

const time = ref(new Date().toLocaleTimeString());

useInterval(() => {
  time.value = new Date().toLocaleTimeString();
}, 1000);
</script>

<template>
  <p>{{ time }}</p>
</template>
```

### 5. Composable kết hợp composable

```javascript
// useDebouncedSearch.js
import { ref, watch } from 'vue';
import { useFetch } from './useFetch';

export function useDebouncedSearch(searchFn, delay = 300) {
  const query = ref('');
  const results = ref([]);
  const loading = ref(false);

  let timer;

  watch(query, (q) => {
    clearTimeout(timer);
    if (!q) {
      results.value = [];
      return;
    }
    loading.value = true;
    timer = setTimeout(async () => {
      results.value = await searchFn(q);
      loading.value = false;
    }, delay);
  });

  return { query, results, loading };
}
```

```vue
<script setup>
import { useDebouncedSearch } from '@/composables/useDebouncedSearch';
import { searchUsers } from '@/api/users';

const { query, results, loading } = useDebouncedSearch(searchUsers, 500);
</script>

<template>
  <input v-model="query" placeholder="Tìm user..." />
  <p v-if="loading">Loading...</p>
  <ul v-else>
    <li v-for="u in results" :key="u.id">{{ u.name }}</li>
  </ul>
</template>
```

### 6. Composable phổ biến — Xây thường gặp

#### `useLocalStorage` — Sync ref với localStorage

```javascript
// useLocalStorage.js
import { ref, watch } from 'vue';

export function useLocalStorage(key, defaultValue = null) {
  const stored = localStorage.getItem(key);
  const initial = stored !== null ? JSON.parse(stored) : defaultValue;
  const data = ref(initial);

  watch(data, (newVal) => {
    if (newVal === null || newVal === undefined) {
      localStorage.removeItem(key);
    } else {
      localStorage.setItem(key, JSON.stringify(newVal));
    }
  }, { deep: true });

  return data;
}
```

```vue
<script setup>
import { useLocalStorage } from '@/composables/useLocalStorage';

const theme = useLocalStorage('theme', 'light');
const todos = useLocalStorage('todos', []);
</script>
```

#### `useFetch` — Fetch API với loading/error

```javascript
// useFetch.js
import { ref, onMounted } from 'vue';

export function useFetch(url, options = {}) {
  const data = ref(null);
  const loading = ref(false);
  const error = ref(null);

  async function execute() {
    loading.value = true;
    error.value = null;
    try {
      const response = await fetch(url, options);
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      data.value = await response.json();
    } catch (e) {
      error.value = e;
    } finally {
      loading.value = false;
    }
  }

  if (options.immediate !== false) {
    onMounted(execute);
  }

  return { data, loading, error, execute };
}
```

```vue
<script setup>
import { useFetch } from '@/composables/useFetch';

const { data: users, loading, error, execute } = useFetch('/api/users');
</script>

<template>
  <p v-if="loading">⏳ Loading...</p>
  <p v-else-if="error" class="error">{{ error.message }}</p>
  <ul v-else>
    <li v-for="u in users" :key="u.id">{{ u.name }}</li>
  </ul>
  <button @click="execute">Reload</button>
</template>
```

#### `useDarkMode`

```javascript
// useDarkMode.js
import { ref, watchEffect } from 'vue';
import { useLocalStorage } from './useLocalStorage';

export function useDarkMode() {
  const stored = useLocalStorage('dark-mode', null);

  // Default từ system preference
  const isDark = ref(
    stored.value ?? window.matchMedia('(prefers-color-scheme: dark)').matches
  );

  watchEffect(() => {
    document.documentElement.classList.toggle('dark', isDark.value);
    stored.value = isDark.value;
  });

  function toggle() {
    isDark.value = !isDark.value;
  }

  return { isDark, toggle };
}
```

#### `useEventListener` — Auto cleanup

```javascript
// useEventListener.js
import { onMounted, onUnmounted } from 'vue';

export function useEventListener(target, event, handler, options) {
  onMounted(() => {
    const el = typeof target === 'function' ? target() : target;
    if (el) el.addEventListener(event, handler, options);
  });

  onUnmounted(() => {
    const el = typeof target === 'function' ? target() : target;
    if (el) el.removeEventListener(event, handler, options);
  });
}

// Sử dụng:
useEventListener(window, 'resize', () => console.log('resized'));
useEventListener(document, 'keydown', (e) => { if (e.key === 'Esc') closeModal(); });
```

### 7. VueUse — Thư viện composable chính thức

Hơn 200 composable sẵn có:

```bash
npm install @vueuse/core
```

```vue
<script setup>
import {
  useStorage,         // = useLocalStorage trên + sessionStorage
  useDark,            // = useDarkMode
  useMouse,           // mouse position
  useEventListener,
  useFetch,
  useClipboard,
  useDebounceFn,
  useThrottleFn,
  useWindowSize,
  useScroll,
  useElementSize,
  useIntersectionObserver,
} from '@vueuse/core';

const { x, y } = useMouse();
const isDark = useDark();
const { width, height } = useWindowSize();
const { copy, copied } = useClipboard();
</script>
```

**Khuyến nghị**: project thật dùng VueUse. Tự viết composable cho logic đặc thù.

### 8. Scoped vs Shared composable

#### Scoped (mặc định) — Mỗi component instance riêng

```javascript
export function useCounter() {
  const count = ref(0);   // mỗi lần gọi useCounter() tạo count mới
  return { count };
}
```

Component A và B đều dùng `useCounter()` → có 2 `count` riêng.

#### Shared — Singleton, mọi component share

```javascript
// Cách 1: state ngoài function (module-level)
const sharedCount = ref(0);

export function useSharedCounter() {
  return { count: sharedCount };
}
```

Component A `count++` → component B thấy update.

Khi nào dùng shared?
- App-wide state (user, theme).
- Cache data.

Đa số dùng Pinia (GĐ9) thay vì shared composable — DevTools tốt hơn.

### 9. So sánh với .NET

| Vue | .NET |
|---|---|
| Composable | Extension method / Service class |
| `useFetch` | `HttpClientService` |
| `useLocalStorage` | `IStorageService` |
| Scoped composable | Transient service |
| Shared composable | Singleton service |

Composable đóng vai trò "service injection" của Vue. Khác là composable tự reactive, không phải class.

## Mô tả & Giải thích

### Quy tắc: 1 composable = 1 nhiệm vụ

```javascript
// ❌ Composable làm quá nhiều
export function useEverything() {
  const user = ref();
  const theme = ref();
  const cart = ref([]);
  const notifications = ref([]);
  // ...
  return { user, theme, cart, notifications };
}

// ✅ Mỗi composable 1 việc
export function useUser() { /* ... */ }
export function useTheme() { /* ... */ }
export function useCart() { /* ... */ }
export function useNotifications() { /* ... */ }
```

Quy tắc Single Responsibility áp dụng tại đây.

### Khi nào tách composable?

- Logic dùng > 1 lần.
- Logic phức tạp >50 dòng → tách để test riêng.
- Logic có lifecycle (cleanup) → composable giữ lifecycle bên trong.

### Quy tắc: Gọi composable ở top-level

```javascript
// ❌ Sai - không gọi trong condition/loop
if (someCondition) {
  const { x } = useMouse();   // KHÔNG
}

function setup() {
  for (let i = 0; i < 5; i++) {
    useFetch('/api/x');         // KHÔNG
  }
}

// ✅ Đúng - top level của <script setup>
const { x } = useMouse();
const { data } = useFetch('/api/data');
```

Lý do: lifecycle hooks (`onMounted` trong composable) cần bind đúng vào component instance hiện tại — chỉ đúng nếu gọi ở setup top-level.

> **Quen thuộc**: giống "Rules of Hooks" của React.

### Test composable

Composable là pure function → dễ test:

```javascript
import { describe, it, expect } from 'vitest';
import { useCounter } from './useCounter';

describe('useCounter', () => {
  it('starts at 0', () => {
    const { count } = useCounter();
    expect(count.value).toBe(0);
  });

  it('increments', () => {
    const { count, increment } = useCounter();
    increment();
    expect(count.value).toBe(1);
  });
});
```

Component khó test hơn (cần mount DOM). Composable test cực dễ.

## Code mẫu

Tạo folder `src/composables/`:

### `useCounter.js`

```javascript
import { ref, computed } from 'vue';

export function useCounter(initial = 0, options = {}) {
  const { min = -Infinity, max = Infinity, step = 1 } = options;

  const count = ref(initial);

  const increment = () => {
    if (count.value + step <= max) count.value += step;
  };

  const decrement = () => {
    if (count.value - step >= min) count.value -= step;
  };

  const reset = () => count.value = initial;

  const isAtMin = computed(() => count.value <= min);
  const isAtMax = computed(() => count.value >= max);

  return {
    count,
    increment,
    decrement,
    reset,
    isAtMin,
    isAtMax,
  };
}
```

### `useLocalStorage.js`

```javascript
import { ref, watch } from 'vue';

export function useLocalStorage(key, defaultValue = null) {
  const stored = localStorage.getItem(key);
  let initial = defaultValue;

  try {
    if (stored !== null) initial = JSON.parse(stored);
  } catch (e) {
    console.warn(`Failed to parse localStorage key "${key}":`, e);
  }

  const data = ref(initial);

  watch(data, (newVal) => {
    if (newVal === null || newVal === undefined) {
      localStorage.removeItem(key);
    } else {
      localStorage.setItem(key, JSON.stringify(newVal));
    }
  }, { deep: true });

  return data;
}
```

### `useMouse.js`

```javascript
import { ref, onMounted, onUnmounted } from 'vue';

export function useMouse() {
  const x = ref(0);
  const y = ref(0);

  function update(e) {
    x.value = e.pageX;
    y.value = e.pageY;
  }

  onMounted(() => window.addEventListener('mousemove', update));
  onUnmounted(() => window.removeEventListener('mousemove', update));

  return { x, y };
}
```

### `useFetch.js`

```javascript
import { ref, onMounted, watch, isRef } from 'vue';

export function useFetch(url, options = {}) {
  const data = ref(null);
  const loading = ref(false);
  const error = ref(null);

  async function execute() {
    loading.value = true;
    error.value = null;
    try {
      const resolvedUrl = isRef(url) ? url.value : url;
      const response = await fetch(resolvedUrl, options);
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      data.value = await response.json();
    } catch (e) {
      error.value = e;
    } finally {
      loading.value = false;
    }
  }

  // Auto-execute on mount
  if (options.immediate !== false) {
    onMounted(execute);
  }

  // Re-fetch when url changes (if url is ref)
  if (isRef(url)) {
    watch(url, execute);
  }

  return { data, loading, error, execute };
}
```

### `useDebounce.js`

```javascript
import { customRef } from 'vue';

export function useDebounce(value, delay = 300) {
  let timer;
  return customRef((track, trigger) => ({
    get() {
      track();
      return value;
    },
    set(newValue) {
      clearTimeout(timer);
      timer = setTimeout(() => {
        value = newValue;
        trigger();
      }, delay);
    },
  }));
}

// Sử dụng:
// const search = useDebounce('', 300);
// <input v-model="search" />  // input v-model normal
// watch(search, ...);   // chỉ trigger sau 300ms
```

### `useDarkMode.js`

```javascript
import { watchEffect } from 'vue';
import { useLocalStorage } from './useLocalStorage';

export function useDarkMode() {
  const stored = useLocalStorage('dark-mode', null);

  const isDark = useLocalStorage('dark-mode',
    window.matchMedia('(prefers-color-scheme: dark)').matches
  );

  watchEffect(() => {
    document.documentElement.classList.toggle('dark', isDark.value);
  });

  function toggle() {
    isDark.value = !isDark.value;
  }

  return { isDark, toggle };
}
```

### `App.vue` — Demo tất cả composable

```vue
<script setup>
import { ref } from 'vue';
import { useCounter } from './composables/useCounter';
import { useLocalStorage } from './composables/useLocalStorage';
import { useMouse } from './composables/useMouse';
import { useFetch } from './composables/useFetch';
import { useDarkMode } from './composables/useDarkMode';

// Counter với min/max
const { count, increment, decrement, reset, isAtMin, isAtMax } = useCounter(0, { min: 0, max: 10 });

// localStorage
const name = useLocalStorage('user-name', 'Bạn');
const settings = useLocalStorage('user-settings', { notifications: true, theme: 'auto' });

// Mouse position
const { x, y } = useMouse();

// Fetch
const userId = ref(1);
const { data: user, loading, error } = useFetch(`https://jsonplaceholder.typicode.com/users/1`);

// Dark mode
const { isDark, toggle: toggleDark } = useDarkMode();
</script>

<template>
  <main>
    <h1>Composable Demo</h1>

    <h2>1. useCounter (với min/max)</h2>
    <button @click="decrement" :disabled="isAtMin">-</button>
    <strong style="margin: 0 16px; font-size: 1.5rem">{{ count }}</strong>
    <button @click="increment" :disabled="isAtMax">+</button>
    <button @click="reset">Reset</button>

    <h2>2. useLocalStorage</h2>
    <p>Tên (auto save):</p>
    <input v-model="name" />
    <p>Hello, <strong>{{ name }}</strong>! (reload page → giữ giá trị)</p>

    <h3>Settings</h3>
    <label>
      <input type="checkbox" v-model="settings.notifications" />
      Notifications
    </label>
    <label>
      Theme:
      <select v-model="settings.theme">
        <option>auto</option>
        <option>light</option>
        <option>dark</option>
      </select>
    </label>
    <pre>{{ settings }}</pre>

    <h2>3. useMouse</h2>
    <p>Mouse position: <strong>({{ x }}, {{ y }})</strong></p>

    <h2>4. useFetch</h2>
    <p v-if="loading">⏳ Loading user...</p>
    <p v-else-if="error" style="color: red">{{ error.message }}</p>
    <div v-else-if="user">
      <h3>{{ user.name }}</h3>
      <p>Email: {{ user.email }}</p>
      <p>Phone: {{ user.phone }}</p>
    </div>

    <h2>5. useDarkMode</h2>
    <button @click="toggleDark">
      {{ isDark ? '☀ Light mode' : '🌙 Dark mode' }}
    </button>
  </main>
</template>

<style>
:root {
  --bg: white;
  --text: #1f2937;
}
.dark {
  --bg: #1f2937;
  --text: white;
}
body {
  background: var(--bg);
  color: var(--text);
  transition: 0.3s;
  margin: 0;
}
main { max-width: 700px; margin: 0 auto; padding: 24px; font-family: system-ui, sans-serif; }
button { padding: 8px 16px; margin: 4px; cursor: pointer; }
input, select { padding: 6px; margin: 4px; }
pre { background: #f3f4f6; color: #1f2937; padding: 12px; border-radius: 4px; font-size: 12px; }
</style>
```

## Thực hành

### Bài 1 — Warm-up: useToggle (~10 phút)

Tạo `useToggle.js`:

```javascript
import { ref } from 'vue';

export function useToggle(initial = false) {
  const value = ref(initial);
  const toggle = () => value.value = !value.value;
  const set = (v) => value.value = v;

  return { value, toggle, set };
}
```

Test:

```vue
<script setup>
import { useToggle } from '@/composables/useToggle';
const { value: showModal, toggle: toggleModal } = useToggle();
const { value: showSidebar, toggle: toggleSidebar } = useToggle(true);
</script>
```

### Bài 2 — Bài chính: Tách Todo logic thành composable (~30 phút)

Mở Todo app GĐ6. Tách logic thành `useTodos.js`:

```javascript
import { computed } from 'vue';
import { useLocalStorage } from './useLocalStorage';

export function useTodos() {
  const todos = useLocalStorage('todos', []);

  function add(text) {
    todos.value.push({
      id: Date.now(),
      text,
      done: false,
      createdAt: new Date().toISOString(),
    });
  }

  function remove(id) {
    todos.value = todos.value.filter(t => t.id !== id);
  }

  function toggle(id) {
    todos.value = todos.value.map(t =>
      t.id === id ? { ...t, done: !t.done } : t
    );
  }

  function clearCompleted() {
    todos.value = todos.value.filter(t => !t.done);
  }

  const stats = computed(() => ({
    total: todos.value.length,
    done: todos.value.filter(t => t.done).length,
    pending: todos.value.filter(t => !t.done).length,
  }));

  return {
    todos,
    add,
    remove,
    toggle,
    clearCompleted,
    stats,
  };
}
```

Sử dụng trong component:

```vue
<script setup>
import { ref } from 'vue';
import { useTodos } from '@/composables/useTodos';

const newText = ref('');
const { todos, add, remove, toggle, clearCompleted, stats } = useTodos();

function submit() {
  if (newText.value.trim()) {
    add(newText.value.trim());
    newText.value = '';
  }
}
</script>

<template>
  <form @submit.prevent="submit">
    <input v-model="newText" />
    <button>Add</button>
  </form>

  <p>{{ stats.done }}/{{ stats.total }} done</p>

  <li v-for="t in todos" :key="t.id">
    <input type="checkbox" :checked="t.done" @change="toggle(t.id)" />
    <span :class="{ done: t.done }">{{ t.text }}</span>
    <button @click="remove(t.id)">×</button>
  </li>

  <button @click="clearCompleted">Clear done</button>
</template>
```

Lợi ích sau khi tách:
- Component template ngắn hơn — chỉ UI.
- Logic reusable: gọi `useTodos()` ở component khác → ✅.
- Test `useTodos` riêng dễ dàng.

### Bài 3 — Thử thách: usePagination (optional)

Tạo `usePagination.js`:

```javascript
export function usePagination(items, { pageSize = 10 } = {}) {
  // TODO:
  // - currentPage (ref)
  // - totalPages (computed)
  // - pagedItems (computed - slice của items)
  // - next, prev, goToPage methods
  // - hasNext, hasPrev (computed)
}
```

Sử dụng cho list 100 items:

```vue
<script setup>
const allItems = ref([/* 100 items */]);
const { currentPage, totalPages, pagedItems, next, prev, hasNext, hasPrev } =
  usePagination(allItems, { pageSize: 10 });
</script>

<template>
  <ul>
    <li v-for="item in pagedItems" :key="item.id">{{ item.name }}</li>
  </ul>
  <button @click="prev" :disabled="!hasPrev">Prev</button>
  <span>{{ currentPage }} / {{ totalPages }}</span>
  <button @click="next" :disabled="!hasNext">Next</button>
</template>
```

## Tự kiểm tra

- [ ] Tôi tạo được composable với tên `useXxx`.
- [ ] Tôi return object `{ state, methods }` từ composable.
- [ ] Tôi dùng lifecycle hooks bên trong composable.
- [ ] Tôi gọi composable ở top-level của script setup.
- [ ] Tôi phân biệt scoped (mặc định) và shared composable.
- [ ] Tôi biết VueUse cung cấp nhiều composable sẵn.
- [ ] Tôi tách logic phức tạp ra composable thay vì để component to.

## Tham khảo

- Composables: <https://vuejs.org/guide/reusability/composables.html>
- VueUse library: <https://vueuse.org/>
- Anthony Fu (creator VueUse) on Composables: <https://antfu.me/posts/composables>

---

⬅ [Bài 4: provide/inject](./04-provide-inject-dependency-injection.md) &nbsp;|&nbsp; ➡ [Bài 6: Async component & Suspense](./06-async-component-va-suspense.md)
