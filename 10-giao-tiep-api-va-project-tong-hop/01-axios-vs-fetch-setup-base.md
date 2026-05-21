# Giai đoạn 10 - Bài 1: axios vs fetch — Setup base instance

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu vì sao **axios** vẫn phổ biến dù có `fetch` native.
- Cài đặt và setup axios trong project Vue.
- Tạo **API client** với base URL, default headers, timeout.
- Sử dụng **interceptors** request/response.
- Tổ chức folder `src/api/` cho project lớn.
- Pattern wrapping mỗi API endpoint thành function.
- Cấu hình **environment variables** với Vite.
- So sánh với **`HttpClient`** của .NET.

## Lý thuyết

### 1. axios vs fetch — Recap

Đã so sánh ở GĐ4 Bài 5. Tóm tắt:

| | `fetch` | `axios` |
|---|---|---|
| Built-in | ✅ | ❌ npm install |
| Auto JSON | ❌ phải `.json()` | ✅ tự động |
| Auto throw 4xx/5xx | ❌ check `response.ok` | ✅ |
| Interceptors | ❌ tự code | ✅ built-in |
| Timeout | AbortController | ✅ `timeout: ms` |
| Progress (upload) | Khó | ✅ |
| Cancel token | AbortController | ✅ CancelToken / AbortController |
| Size | 0KB (native) | ~13KB gzip |

**Quyết định**: Vue project production thường dùng **axios** vì ergonomics và interceptors. Khóa này dùng axios cho project chính.

### 2. Cài axios

```powershell
cd vue-tutorial
npm install axios
```

### 3. Tạo API client cơ bản

```javascript
// src/api/client.js
import axios from 'axios';

const apiClient = axios.create({
  baseURL: 'https://api.example.com',
  timeout: 10_000,
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
  },
});

export default apiClient;
```

Sử dụng:

```javascript
import apiClient from '@/api/client';

const response = await apiClient.get('/users');
console.log(response.data);   // ← KHÔNG cần .json()

const newUser = await apiClient.post('/users', { name: 'An' });

const updated = await apiClient.put('/users/42', { name: 'B' });
const patched = await apiClient.patch('/users/42', { email: '...' });

await apiClient.delete('/users/42');
```

### 4. Environment Variables với Vite

URL API khác giữa dev và production. Đừng hardcode!

#### Tạo `.env.development`

```
VITE_API_BASE_URL=http://localhost:5000/api
VITE_APP_TITLE=VHEC Dev
```

#### Tạo `.env.production`

```
VITE_API_BASE_URL=https://api.vhec.vn
VITE_APP_TITLE=VHEC
```

#### Sử dụng

```javascript
// src/api/client.js
import axios from 'axios';

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 10_000,
});

console.log('API URL:', import.meta.env.VITE_API_BASE_URL);
```

**Quy tắc Vite**:
- Biến phải có prefix `VITE_` mới expose cho client.
- `.env` files commit hoặc không (.gitignore secret).
- `.env.local`, `.env.production.local` → KHÔNG commit (cho secret cá nhân).

### 5. Interceptors — Sức mạnh axios

#### Request interceptor

Chỉnh sửa mọi request **trước khi gửi**:

```javascript
apiClient.interceptors.request.use(
  (config) => {
    // Thêm Authorization header
    const token = localStorage.getItem('token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }

    // Log
    console.log(`[API] ${config.method.toUpperCase()} ${config.url}`);

    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);
```

#### Response interceptor

Xử lý mọi response **sau khi nhận**:

```javascript
apiClient.interceptors.response.use(
  (response) => {
    // Success - trả lại nguyên
    return response;
  },
  (error) => {
    // Error - xử lý toàn cục
    if (error.response?.status === 401) {
      // Token hết hạn
      localStorage.removeItem('token');
      window.location.href = '/login';
    }
    if (error.response?.status === 500) {
      console.error('Server error');
    }
    return Promise.reject(error);
  }
);
```

Interceptor chạy cho **mọi request** từ `apiClient`. Không phải viết logic auth/error ở mỗi API call.

### 6. Tổ chức folder `src/api/`

```
src/api/
├── client.js              # axios instance + interceptors
├── auth.js                # /auth endpoints
├── users.js               # /users endpoints
├── posts.js               # /posts endpoints
├── comments.js
└── index.js               # barrel (optional)
```

Mỗi file 1 nhóm endpoint. Pattern:

```javascript
// src/api/users.js
import client from './client';

export function getUsers(params = {}) {
  return client.get('/users', { params });
}

export function getUser(id) {
  return client.get(`/users/${id}`);
}

export function createUser(data) {
  return client.post('/users', data);
}

export function updateUser(id, data) {
  return client.put(`/users/${id}`, data);
}

export function deleteUser(id) {
  return client.delete(`/users/${id}`);
}
```

Sử dụng trong component/store:

```javascript
import { getUsers, createUser } from '@/api/users';

const { data: users } = await getUsers({ page: 1, limit: 10 });
const { data: newUser } = await createUser({ name: 'An' });
```

### 7. Pattern: Unwrap `response.data`

axios response có structure:

```javascript
{
  data: { /* JSON body */ },
  status: 200,
  statusText: 'OK',
  headers: { ... },
  config: { ... },
}
```

Component chỉ cần `data` → unwrap sớm:

```javascript
// src/api/users.js
export async function getUsers(params) {
  const response = await client.get('/users', { params });
  return response.data;   // ← unwrap
}

// Sử dụng
const users = await getUsers();   // luôn là data
```

Hoặc dùng response interceptor unwrap toàn cục:

```javascript
apiClient.interceptors.response.use(
  (response) => response.data,   // chỉ trả data
  (error) => Promise.reject(error)
);

// Bây giờ:
const users = await client.get('/users');   // users = data trực tiếp
```

Tradeoff: mất access vào status, headers (hiếm cần).

### 8. Pattern: Error wrapper

Wrap mọi response thành chuẩn `{ data, error }`:

```javascript
export async function safeGet(url, config) {
  try {
    const response = await client.get(url, config);
    return { data: response.data, error: null };
  } catch (e) {
    return {
      data: null,
      error: e.response?.data?.message ?? e.message,
    };
  }
}

// Component
const { data, error } = await safeGet('/users');
if (error) {
  // ...
} else {
  // use data
}
```

Pattern này tránh phải `try/catch` ở mọi nơi. Hữu ích cho UX-driven code.

### 9. Cancel request

#### Với AbortController (modern)

```javascript
const controller = new AbortController();

apiClient.get('/users', { signal: controller.signal });

// Sau đó:
controller.abort();   // hủy request
```

#### Pattern: cancel khi user gõ liên tục

```javascript
let cancelToken;

async function search(query) {
  cancelToken?.abort();
  cancelToken = new AbortController();

  try {
    const response = await client.get('/search', {
      params: { q: query },
      signal: cancelToken.signal,
    });
    return response.data;
  } catch (e) {
    if (e.name === 'CanceledError') return;   // ignored
    throw e;
  }
}
```

### 10. Timeout + Retry

```javascript
const client = axios.create({
  baseURL: 'https://api.example.com',
  timeout: 15_000,   // 15s
});

// Retry với retry library (axios-retry)
import axiosRetry from 'axios-retry';

axiosRetry(client, {
  retries: 3,
  retryDelay: axiosRetry.exponentialDelay,
  retryCondition: (error) => {
    return axiosRetry.isNetworkOrIdempotentRequestError(error)
      || error.response?.status >= 500;
  },
});
```

### 11. Upload file

```javascript
async function uploadAvatar(file, onProgress) {
  const formData = new FormData();
  formData.append('file', file);

  const response = await client.post('/upload', formData, {
    headers: { 'Content-Type': 'multipart/form-data' },
    onUploadProgress: (event) => {
      const percent = Math.round((event.loaded / event.total) * 100);
      onProgress?.(percent);
    },
  });

  return response.data;
}

// Component
fileInput.value.files[0]
const url = await uploadAvatar(file, (p) => uploadProgress.value = p);
```

### 12. So sánh với .NET `HttpClient`

```csharp
// .NET
public class ApiClient
{
    private readonly HttpClient _http;

    public ApiClient(HttpClient http)
    {
        _http = http;
        _http.BaseAddress = new Uri("https://api.example.com");
        _http.Timeout = TimeSpan.FromSeconds(10);
    }

    public async Task<User> GetUserAsync(int id)
    {
        var response = await _http.GetAsync($"/users/{id}");
        response.EnsureSuccessStatusCode();
        return await response.Content.ReadFromJsonAsync<User>();
    }
}

// Program.cs - DelegatingHandler (= interceptor)
services.AddHttpClient<ApiClient>()
    .AddHttpMessageHandler<AuthHandler>();
```

```javascript
// Vue + axios
const client = axios.create({
  baseURL: 'https://api.example.com',
  timeout: 10_000,
});

// Interceptor
client.interceptors.request.use((config) => {
  const token = getToken();
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// Function
export async function getUser(id) {
  const response = await client.get(`/users/${id}`);
  return response.data;
}
```

Cùng pattern: instance + interceptors/handlers + methods. axios trực tiếp hơn .NET (không cần DI).

## Mô tả & Giải thích

### Khi nào dùng axios, khi nào dùng fetch?

**Dùng axios** khi:
- Project có nhiều API call.
- Cần interceptors (auth token tự động).
- Cần progress (upload).
- Cần timeout dễ dàng.
- Team đã quen axios.

**Dùng fetch** khi:
- Project nhỏ, ít request.
- Quan tâm bundle size (axios ~13KB).
- Chỉ vài request đơn giản.

Khoá này Blog App dùng axios. Đa số real-world Vue apps cũng axios.

### Pattern: Centralized API definitions

```javascript
// ❌ Rải rác trong components
// HomeView.vue
const response = await axios.get('http://localhost:5000/api/posts');

// PostDetail.vue
const response = await axios.get(`http://localhost:5000/api/posts/${id}`);

// Search bar
const response = await axios.get('http://localhost:5000/api/posts?q=...');
```

```javascript
// ✅ Centralized
// src/api/posts.js
export const postsApi = {
  list: (params) => client.get('/posts', { params }),
  get: (id) => client.get(`/posts/${id}`),
  create: (data) => client.post('/posts', data),
  update: (id, data) => client.put(`/posts/${id}`, data),
  delete: (id) => client.delete(`/posts/${id}`),
  search: (q) => client.get('/posts/search', { params: { q } }),
};

// Component
import { postsApi } from '@/api/posts';
const { data } = await postsApi.list({ page: 1 });
```

Lợi ích:
- Đổi URL → 1 chỗ.
- Auto complete (IDE biết endpoint nào tồn tại).
- Test mock dễ.

### Type safety với TypeScript (giới thiệu)

Trong TS project:

```typescript
// types/user.ts
export interface User {
  id: number;
  name: string;
  email: string;
}

// api/users.ts
export async function getUser(id: number): Promise<User> {
  const response = await client.get<User>(`/users/${id}`);
  return response.data;
}

// Component (TypeScript)
const user = await getUser(42);
console.log(user.name);   // ← auto-complete, type-safe
```

Khoá này JS, nhưng TS rất khuyên cho production.

### Common pitfalls

1. **Forget unwrap `response.data`** → access `response.name` lỗi.
2. **Quên Authorization header** → 401. Dùng interceptor.
3. **CORS errors** → server vấn đề, không phải client. (Đã giải thích GĐ4 Bài 5.)
4. **Race conditions** với search → AbortController.
5. **Hardcode URL** → khó deploy. Dùng env vars.

## Code mẫu

### `.env.development`

```
VITE_API_BASE_URL=http://localhost:5000/api
VITE_APP_TITLE=VHEC Dev
```

### `.env.production`

```
VITE_API_BASE_URL=https://api.vhec.vn
VITE_APP_TITLE=VHEC
```

### `src/api/client.js`

```javascript
import axios from 'axios';

const client = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || 'http://localhost:5000/api',
  timeout: 15_000,
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
  },
});

// Request interceptor - log + auth (token sẽ thêm Bài 3)
client.interceptors.request.use(
  (config) => {
    // Log dev only
    if (import.meta.env.DEV) {
      console.log(`%c[API →] ${config.method.toUpperCase()} ${config.url}`, 'color: #2563eb');
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// Response interceptor - log + error handling
client.interceptors.response.use(
  (response) => {
    if (import.meta.env.DEV) {
      console.log(`%c[API ←] ${response.status} ${response.config.url}`, 'color: #16a34a');
    }
    return response;
  },
  (error) => {
    if (import.meta.env.DEV) {
      console.error(`%c[API ✕] ${error.response?.status || 'NET'} ${error.config?.url}`, 'color: #ef4444');
    }
    return Promise.reject(error);
  }
);

export default client;
```

### `src/api/posts.js` (dùng JSONPlaceholder mock)

```javascript
import client from './client';

// JSONPlaceholder base
const BASE = 'https://jsonplaceholder.typicode.com';

export const postsApi = {
  async list(params = {}) {
    const response = await client.get(`${BASE}/posts`, { params });
    return {
      items: response.data,
      total: Number(response.headers['x-total-count']) || response.data.length,
    };
  },

  async get(id) {
    const response = await client.get(`${BASE}/posts/${id}`);
    return response.data;
  },

  async create(data) {
    const response = await client.post(`${BASE}/posts`, data);
    return response.data;
  },

  async update(id, data) {
    const response = await client.put(`${BASE}/posts/${id}`, data);
    return response.data;
  },

  async patch(id, data) {
    const response = await client.patch(`${BASE}/posts/${id}`, data);
    return response.data;
  },

  async delete(id) {
    await client.delete(`${BASE}/posts/${id}`);
  },
};
```

### `src/api/users.js`

```javascript
import client from './client';
const BASE = 'https://jsonplaceholder.typicode.com';

export const usersApi = {
  list: () => client.get(`${BASE}/users`).then(r => r.data),
  get: (id) => client.get(`${BASE}/users/${id}`).then(r => r.data),
};
```

### `src/api/comments.js`

```javascript
import client from './client';
const BASE = 'https://jsonplaceholder.typicode.com';

export const commentsApi = {
  byPost: (postId) =>
    client.get(`${BASE}/comments`, { params: { postId } }).then(r => r.data),
};
```

### `src/views/PostsView.vue`

```vue
<script setup>
import { ref, onMounted } from 'vue';
import { postsApi } from '@/api/posts';

const posts = ref([]);
const loading = ref(false);
const error = ref(null);

async function loadPosts() {
  loading.value = true;
  error.value = null;
  try {
    const { items } = await postsApi.list({ _limit: 10 });
    posts.value = items;
  } catch (e) {
    error.value = e.response?.data?.message || e.message;
  } finally {
    loading.value = false;
  }
}

async function createPost() {
  const newPost = await postsApi.create({
    title: 'Bài mới ' + Date.now(),
    body: 'Nội dung test',
    userId: 1,
  });
  posts.value.unshift(newPost);
}

async function deletePost(id) {
  if (!confirm('Xóa?')) return;
  await postsApi.delete(id);
  posts.value = posts.value.filter(p => p.id !== id);
}

onMounted(loadPosts);
</script>

<template>
  <main>
    <h1>📝 Posts (with axios)</h1>

    <button @click="loadPosts">🔄 Reload</button>
    <button @click="createPost">+ Tạo bài mới</button>

    <p v-if="loading">Loading...</p>
    <p v-else-if="error" class="error">❌ {{ error }}</p>

    <article v-for="post in posts" :key="post.id">
      <h3>{{ post.title }}</h3>
      <p>{{ post.body }}</p>
      <button @click="deletePost(post.id)">Delete</button>
    </article>

    <p><small>Open Console để xem request logs.</small></p>
  </main>
</template>

<style scoped>
main { max-width: 700px; margin: 0 auto; padding: 24px; }
button { padding: 6px 12px; margin: 4px; cursor: pointer; }
article { padding: 12px; margin: 8px 0; border: 1px solid #e5e7eb; border-radius: 4px; }
.error { color: #ef4444; }
</style>
```

Mở DevTools Console → thấy log mỗi request/response với màu sắc.

Mở Network tab → xem request thật, headers, status.

## Thực hành

### Bài 1 — Warm-up: Setup axios client (~15 phút)

1. Install axios: `npm install axios`.
2. Tạo `.env.development` với `VITE_API_BASE_URL`.
3. Tạo `src/api/client.js` với interceptors log.
4. Tạo `src/api/posts.js` với 5 endpoints.
5. Test: gọi `postsApi.list()` từ component → xem logs.

### Bài 2 — Bài chính: API client cho User CRUD (~40 phút)

Tạo full CRUD interface với JSONPlaceholder API:

```
src/api/users.js — endpoints
src/stores/users.js — Pinia store dùng api
src/views/UsersView.vue — UI list + form
```

#### `src/api/users.js`

```javascript
import client from './client';
const BASE = 'https://jsonplaceholder.typicode.com';

export const usersApi = {
  list: () => client.get(`${BASE}/users`).then(r => r.data),
  get: (id) => client.get(`${BASE}/users/${id}`).then(r => r.data),
  create: (data) => client.post(`${BASE}/users`, data).then(r => r.data),
  update: (id, data) => client.put(`${BASE}/users/${id}`, data).then(r => r.data),
  delete: (id) => client.delete(`${BASE}/users/${id}`),
};
```

#### `src/stores/users.js`

```javascript
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import { usersApi } from '@/api/users';

export const useUsersStore = defineStore('users', () => {
  const items = ref([]);
  const loading = ref(false);
  const error = ref(null);

  async function fetchAll() {
    loading.value = true;
    error.value = null;
    try {
      items.value = await usersApi.list();
    } catch (e) {
      error.value = e.message;
    } finally {
      loading.value = false;
    }
  }

  async function createUser(data) {
    const created = await usersApi.create(data);
    items.value.unshift(created);
    return created;
  }

  async function updateUser(id, data) {
    const updated = await usersApi.update(id, data);
    items.value = items.value.map(u => u.id === id ? updated : u);
    return updated;
  }

  async function deleteUser(id) {
    await usersApi.delete(id);
    items.value = items.value.filter(u => u.id !== id);
  }

  return { items, loading, error, fetchAll, createUser, updateUser, deleteUser };
});
```

#### `src/views/UsersView.vue`

Build UI list users + form add/edit + delete button. Validation cơ bản.

Test: log request mỗi action. Verify `response.data` đúng cấu trúc.

### Bài 3 — Thử thách: Search với cancel (optional)

Tạo search input → fetch posts theo title chứa keyword. Mỗi keystroke trigger fetch nhưng cancel request trước đó:

```javascript
let abortController;

async function search(q) {
  abortController?.abort();
  abortController = new AbortController();

  try {
    const response = await client.get('/posts', {
      params: { q },
      signal: abortController.signal,
    });
    results.value = response.data;
  } catch (e) {
    if (e.name === 'CanceledError') return;
    throw e;
  }
}
```

Mở Network tab → gõ liên tục → thấy nhiều request bị cancel (status: `(canceled)`), chỉ request cuối complete.

## Tự kiểm tra

- [ ] Tôi cài và setup axios client với baseURL từ env.
- [ ] Tôi viết được request/response interceptors.
- [ ] Tôi tổ chức `src/api/` với 1 file/domain endpoints.
- [ ] Tôi unwrap `response.data` trong API function.
- [ ] Tôi handle error đúng cách (try/catch + display).
- [ ] Tôi sử dụng AbortController để cancel request.
- [ ] Tôi biết khi nào axios vs fetch.

## Tham khảo

- axios docs: <https://axios-http.com/>
- Interceptors: <https://axios-http.com/docs/interceptors>
- Vite env variables: <https://vitejs.dev/guide/env-and-mode.html>
- JSONPlaceholder: <https://jsonplaceholder.typicode.com/>

---

⬅ [Giai đoạn 9 - Bài 5: Pinia vs inject](../09-state-management-voi-pinia/05-pinia-vs-provide-inject.md) &nbsp;|&nbsp; ➡ [Bài 2: Gọi .NET API và xử lý lỗi](./02-goi-net-api-va-xu-ly-loi.md)
