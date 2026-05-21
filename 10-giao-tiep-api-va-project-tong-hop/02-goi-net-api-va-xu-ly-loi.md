# Giai đoạn 10 - Bài 2: Gọi .NET API và xử lý lỗi

## Mục tiêu

Sau bài này bạn sẽ:

- Kết nối Vue project với **ASP.NET Core API** thực tế.
- Cấu hình **CORS** ở phía .NET.
- Xử lý các loại **error status** từ .NET API: 400, 401, 403, 404, 409, 422, 500.
- Hiểu **ProblemDetails** format (RFC 7807) — chuẩn error response .NET.
- Parse **validation errors** (ModelState) sang form errors.
- Build pattern xử lý lỗi nhất quán cho toàn app.
- Dùng **Vite proxy** để bypass CORS trong dev.

## Lý thuyết

### 1. Setup .NET API minimal

Để có endpoint test, bạn cần 1 .NET API. Dùng `dotnet` CLI:

```powershell
mkdir VHEC.Api
cd VHEC.Api
dotnet new webapi
dotnet run
```

Mặc định chạy ở `https://localhost:7000` (HTTPS) hoặc `http://localhost:5000`.

Hoặc dùng project có sẵn (nếu bạn đã có .NET API).

### 2. Bật CORS ở .NET API

Vue dev chạy `http://localhost:5173`. .NET API chạy `http://localhost:5000`. Khác origin → **CORS chặn**.

Bật CORS trong `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add CORS
builder.Services.AddCors(options =>
{
    options.AddPolicy("VueDev", policy =>
    {
        policy.WithOrigins("http://localhost:5173")
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials();
    });
});

builder.Services.AddControllers();
var app = builder.Build();

app.UseCors("VueDev");   // ← TRƯỚC UseAuthorization
app.UseAuthorization();
app.MapControllers();
app.Run();
```

**Quan trọng**:
- `UseCors` phải đặt **trước** `UseAuthorization` / `UseRouting` (sau).
- `WithOrigins` cụ thể (không `AllowAnyOrigin` cho production).
- Production: chỉ allow domain thật.

### 3. Vite proxy — Alternative bypass CORS

Thay vì config CORS, có thể dùng **Vite proxy**: Vite dev server forward request `/api/*` đến .NET API:

```javascript
// vite.config.js
export default defineConfig({
  plugins: [vue()],
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:5000',
        changeOrigin: true,
        // rewrite: (path) => path.replace(/^\/api/, ''),  // nếu BE không có prefix /api
      },
    },
  },
});
```

Lúc này từ Vue:

```javascript
client.get('/api/users');   // Vite proxy → http://localhost:5000/api/users
```

Trình duyệt thấy same origin (cùng `localhost:5173`) → không CORS.

**Khi nào dùng cái nào?**

| Cách | Pros | Cons |
|---|---|---|
| CORS ở .NET | Production-ready | Cần BE cấu hình |
| Vite proxy | Không sửa BE | Chỉ dev, production cần CORS hoặc reverse proxy |

→ **Dev**: dùng proxy cho tiện. **Production**: cần CORS đúng.

### 4. HTTP Status codes của .NET API

| Status | Ý nghĩa | Khi nào |
|---|---|---|
| **200 OK** | Success | GET thành công |
| **201 Created** | Tạo mới | POST thành công |
| **204 No Content** | Success không body | DELETE thành công |
| **400 Bad Request** | Client error | Body sai format |
| **401 Unauthorized** | Chưa login | Token thiếu/sai |
| **403 Forbidden** | Không có quyền | Token đúng nhưng không có role |
| **404 Not Found** | Không tìm thấy | Resource không tồn tại |
| **409 Conflict** | Xung đột | Username đã tồn tại |
| **422 Unprocessable** | Validation fail | ModelState invalid |
| **500 Internal Server Error** | Lỗi BE | Exception, DB down |

axios throw error cho mọi status >= 400. Bắt và xử lý theo status.

### 5. ProblemDetails — Chuẩn error response .NET

ASP.NET Core 8+ trả lỗi theo **RFC 7807 Problem Details**:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Not Found",
  "status": 404,
  "detail": "User với id 42 không tồn tại",
  "instance": "/api/users/42"
}
```

Hoặc cho validation (422):

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.21",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "email": ["Email is required", "Invalid email format"],
    "password": ["Password must be at least 8 characters"]
  }
}
```

Parse format này:

```javascript
function parseError(error) {
  const data = error.response?.data;

  // ProblemDetails
  if (data?.title) {
    return {
      title: data.title,
      detail: data.detail,
      status: data.status,
      errors: data.errors,   // validation errors
    };
  }

  return {
    title: 'Unknown error',
    detail: error.message,
    status: error.response?.status,
  };
}
```

### 6. Pattern: Global error handler với interceptor

```javascript
// src/api/client.js
import { useAuthStore } from '@/stores/auth';
import { useNotificationStore } from '@/stores/notifications';
import router from '@/router';

client.interceptors.response.use(
  (response) => response,
  (error) => {
    const status = error.response?.status;
    const data = error.response?.data;
    const notify = useNotificationStore();

    // Network error
    if (!error.response) {
      notify.error('Không có kết nối mạng');
      return Promise.reject(error);
    }

    // 401 - Unauthorized
    if (status === 401) {
      const auth = useAuthStore();
      auth.logout();
      notify.warning('Phiên đăng nhập hết hạn');
      router.push({ name: 'login' });
      return Promise.reject(error);
    }

    // 403 - Forbidden
    if (status === 403) {
      notify.error('Bạn không có quyền thực hiện hành động này');
      return Promise.reject(error);
    }

    // 404 - Not found
    if (status === 404) {
      // Để component handle (vì có thể là expected)
      return Promise.reject(error);
    }

    // 422/400 - Validation
    if (status === 422 || status === 400) {
      // Để component handle với form
      return Promise.reject(error);
    }

    // 500 - Server error
    if (status >= 500) {
      notify.error('Lỗi server. Vui lòng thử lại sau.');
      return Promise.reject(error);
    }

    // Other
    notify.error(data?.detail || data?.title || 'Có lỗi xảy ra');
    return Promise.reject(error);
  }
);
```

### 7. Pattern: Form validation từ API errors

```vue
<script setup>
import { ref, reactive } from 'vue';
import { usersApi } from '@/api/users';

const form = reactive({
  email: '',
  password: '',
});

const errors = ref({});       // { email: 'message', password: 'message' }
const loading = ref(false);

async function submit() {
  errors.value = {};
  loading.value = true;

  try {
    await usersApi.create(form);
  } catch (e) {
    const status = e.response?.status;
    const data = e.response?.data;

    if (status === 422 || status === 400) {
      // ASP.NET validation errors
      if (data?.errors) {
        for (const [field, messages] of Object.entries(data.errors)) {
          errors.value[field.toLowerCase()] = messages[0];   // first error
        }
      }
    } else if (status === 409) {
      errors.value.email = 'Email đã được sử dụng';
    } else {
      throw e;   // re-throw cho global handler
    }
  } finally {
    loading.value = false;
  }
}
</script>

<template>
  <form @submit.prevent="submit">
    <div>
      <input v-model="form.email" placeholder="Email" />
      <p v-if="errors.email" class="error">{{ errors.email }}</p>
    </div>
    <div>
      <input v-model="form.password" type="password" placeholder="Password" />
      <p v-if="errors.password" class="error">{{ errors.password }}</p>
    </div>
    <button :disabled="loading">{{ loading ? 'Saving...' : 'Save' }}</button>
  </form>
</template>
```

### 8. Pattern: Loading states

3 trạng thái UI khi gọi API:

```
idle → loading → success / error
```

```javascript
const state = ref({
  status: 'idle',   // 'idle' | 'loading' | 'success' | 'error'
  data: null,
  error: null,
});

async function fetchData() {
  state.value.status = 'loading';
  try {
    state.value.data = await api.fetch();
    state.value.status = 'success';
  } catch (e) {
    state.value.error = parseError(e);
    state.value.status = 'error';
  }
}
```

Composable wrapper:

```javascript
// src/composables/useApi.js
import { ref } from 'vue';

export function useApi(fn) {
  const data = ref(null);
  const loading = ref(false);
  const error = ref(null);

  async function execute(...args) {
    loading.value = true;
    error.value = null;
    try {
      data.value = await fn(...args);
      return data.value;
    } catch (e) {
      error.value = e;
      throw e;
    } finally {
      loading.value = false;
    }
  }

  return { data, loading, error, execute };
}

// Component
const { data: users, loading, error, execute: loadUsers } = useApi(usersApi.list);

onMounted(loadUsers);
```

### 9. Error boundaries (recap GĐ7)

```vue
<!-- ErrorBoundary.vue -->
<script setup>
import { ref, onErrorCaptured } from 'vue';

const err = ref(null);

onErrorCaptured((error) => {
  err.value = error;
  return false;   // prevent propagation
});
</script>

<template>
  <div v-if="err" class="error-page">
    <h2>❌ Có lỗi xảy ra</h2>
    <p>{{ err.message }}</p>
    <button @click="err = null">Retry</button>
  </div>
  <slot v-else />
</template>
```

### 10. Pattern: Retry với exponential backoff

```javascript
async function retryApi(fn, { maxRetries = 3, baseDelay = 1000 } = {}) {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await fn();
    } catch (e) {
      const isRetryable = !e.response || e.response.status >= 500;
      const isLast = attempt === maxRetries - 1;

      if (!isRetryable || isLast) throw e;

      const delay = baseDelay * Math.pow(2, attempt);
      console.log(`Retry ${attempt + 1} sau ${delay}ms`);
      await new Promise(r => setTimeout(r, delay));
    }
  }
}

// Usage
const users = await retryApi(() => usersApi.list());
```

## Mô tả & Giải thích

### .NET API ví dụ — Posts Controller

```csharp
// VHEC.Api/Controllers/PostsController.cs
using Microsoft.AspNetCore.Mvc;

namespace VHEC.Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class PostsController : ControllerBase
{
    private static List<Post> _posts = new()
    {
        new Post { Id = 1, Title = "Hello Vue", Body = "Bài đầu tiên" },
        new Post { Id = 2, Title = "Tutorial Pinia", Body = "..." },
    };

    [HttpGet]
    public IActionResult GetAll()
    {
        return Ok(_posts);
    }

    [HttpGet("{id:int}")]
    public IActionResult Get(int id)
    {
        var post = _posts.FirstOrDefault(p => p.Id == id);
        if (post == null) return NotFound();
        return Ok(post);
    }

    [HttpPost]
    public IActionResult Create([FromBody] CreatePostDto dto)
    {
        if (!ModelState.IsValid) return ValidationProblem(ModelState);

        var post = new Post
        {
            Id = _posts.Max(p => p.Id) + 1,
            Title = dto.Title,
            Body = dto.Body,
        };
        _posts.Add(post);
        return CreatedAtAction(nameof(Get), new { id = post.Id }, post);
    }

    [HttpPut("{id:int}")]
    public IActionResult Update(int id, [FromBody] UpdatePostDto dto)
    {
        var post = _posts.FirstOrDefault(p => p.Id == id);
        if (post == null) return NotFound();

        post.Title = dto.Title;
        post.Body = dto.Body;
        return Ok(post);
    }

    [HttpDelete("{id:int}")]
    public IActionResult Delete(int id)
    {
        var post = _posts.FirstOrDefault(p => p.Id == id);
        if (post == null) return NotFound();

        _posts.Remove(post);
        return NoContent();
    }
}

public record Post { public int Id { get; set; } public string Title { get; set; } public string Body { get; set; } }

public record CreatePostDto(
    [System.ComponentModel.DataAnnotations.Required, System.ComponentModel.DataAnnotations.MinLength(3)] string Title,
    [System.ComponentModel.DataAnnotations.Required] string Body
);

public record UpdatePostDto(string Title, string Body);
```

Test:

```powershell
# Trong VHEC.Api/
dotnet run

# Test endpoint
curl http://localhost:5000/api/posts
```

### Vue gọi .NET API

```javascript
// src/api/posts.js
import client from './client';

export const postsApi = {
  list: () => client.get('/api/posts').then(r => r.data),
  get: (id) => client.get(`/api/posts/${id}`).then(r => r.data),
  create: (data) => client.post('/api/posts', data).then(r => r.data),
  update: (id, data) => client.put(`/api/posts/${id}`, data).then(r => r.data),
  delete: (id) => client.delete(`/api/posts/${id}`),
};
```

```javascript
// vite.config.js — proxy
export default defineConfig({
  plugins: [vue()],
  server: {
    proxy: {
      '/api': { target: 'http://localhost:5000', changeOrigin: true },
    },
  },
});
```

Restart Vite. Bây giờ `client.get('/api/posts')` → Vite forward → .NET API → response.

### .NET vs Node.js BE — Khác biệt

| | .NET API | Node.js (Express) |
|---|---|---|
| Validation | DataAnnotations / FluentValidation | express-validator / Zod |
| Error format | ProblemDetails (RFC 7807) | Tùy |
| Status code | Built-in helpers (Ok, NotFound, BadRequest) | `res.status(404).json(...)` |
| Auth | JWT Bearer, Cookie | jsonwebtoken middleware |
| ORM | Entity Framework Core | Prisma / TypeORM |

Vue FE giao tiếp như nhau — chỉ là HTTP + JSON. BE platform không quan trọng.

### Tips debug khi Vue ↔ .NET API

1. **Network tab**: xem request thật. Status, headers, body.
2. **Chrome console**: error log từ interceptor.
3. **.NET output** (terminal): server-side log.
4. **CORS preflight**: OPTIONS request gửi trước POST/PUT. Nếu 405 → CORS không config.
5. **HTTPS dev**: .NET mặc định HTTPS. Vue gọi `http://` → mixed content. Hoặc tắt HTTPS BE, hoặc accept cert.

### Pattern handling: Anti-pattern

```javascript
// ❌ Try/catch ở mọi component
async function load() {
  try { /* */ } catch { /* */ }
}
async function save() {
  try { /* */ } catch { /* */ }
}
async function update() {
  try { /* */ } catch { /* */ }
}

// ✅ Global handler trong interceptor + local handler khi cần
```

Đặt logic lặp lại vào interceptor. Component chỉ handle case đặc biệt.

## Code mẫu

### `src/api/client.js` (đầy đủ)

```javascript
import axios from 'axios';
import { useNotificationStore } from '@/stores/notifications';
import { useAuthStore } from '@/stores/auth';
import router from '@/router';

const client = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || '',
  timeout: 15_000,
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
  },
});

client.interceptors.request.use((config) => {
  const auth = useAuthStore();
  if (auth.token) {
    config.headers.Authorization = `Bearer ${auth.token}`;
  }
  return config;
});

client.interceptors.response.use(
  (response) => response,
  (error) => {
    const status = error.response?.status;
    const data = error.response?.data;
    const notify = useNotificationStore();

    // Network error
    if (!error.response) {
      notify.error('Không có kết nối mạng', 5000);
      return Promise.reject(error);
    }

    switch (status) {
      case 401: {
        const auth = useAuthStore();
        auth.logout();
        notify.warning('Vui lòng đăng nhập lại');
        router.push({ name: 'login' });
        break;
      }
      case 403:
        notify.error('Bạn không có quyền');
        break;
      case 500:
      case 502:
      case 503:
      case 504:
        notify.error('Lỗi server, thử lại sau');
        break;
      // 400, 404, 422 → để component handle
    }

    return Promise.reject(error);
  }
);

export default client;

// Helper: parse error consistent
export function parseApiError(error) {
  if (!error.response) {
    return { type: 'network', message: 'Không có kết nối' };
  }

  const data = error.response.data;
  const status = error.response.status;

  // ProblemDetails (.NET 8)
  if (data?.title) {
    return {
      type: 'api',
      status,
      title: data.title,
      detail: data.detail,
      errors: data.errors,   // validation errors
    };
  }

  return {
    type: 'unknown',
    status,
    message: data?.message || error.message,
  };
}
```

### `src/composables/useApi.js`

```javascript
import { ref } from 'vue';
import { parseApiError } from '@/api/client';

export function useApi(fn) {
  const data = ref(null);
  const loading = ref(false);
  const error = ref(null);

  async function execute(...args) {
    loading.value = true;
    error.value = null;
    try {
      data.value = await fn(...args);
      return data.value;
    } catch (e) {
      error.value = parseApiError(e);
      throw e;
    } finally {
      loading.value = false;
    }
  }

  function reset() {
    data.value = null;
    error.value = null;
  }

  return { data, loading, error, execute, reset };
}
```

### `src/views/PostsView.vue`

```vue
<script setup>
import { ref, onMounted } from 'vue';
import { useApi } from '@/composables/useApi';
import { postsApi } from '@/api/posts';

const { data: posts, loading, error, execute: loadPosts } = useApi(() => postsApi.list());

const form = ref({ title: '', body: '' });
const formErrors = ref({});
const saving = ref(false);

async function createPost() {
  formErrors.value = {};
  saving.value = true;
  try {
    const created = await postsApi.create(form.value);
    posts.value.unshift(created);
    form.value = { title: '', body: '' };
  } catch (e) {
    const data = e.response?.data;
    if (data?.errors) {
      // .NET validation
      for (const [field, msgs] of Object.entries(data.errors)) {
        formErrors.value[field.toLowerCase()] = msgs[0];
      }
    }
  } finally {
    saving.value = false;
  }
}

async function deletePost(id) {
  if (!confirm('Xóa?')) return;
  try {
    await postsApi.delete(id);
    posts.value = posts.value.filter(p => p.id !== id);
  } catch (e) {
    // 404 - notification handler đã hiện
  }
}

onMounted(loadPosts);
</script>

<template>
  <main>
    <h1>📝 Posts ({{ posts?.length ?? 0 }})</h1>

    <p v-if="loading">⏳ Loading...</p>
    <p v-else-if="error" class="error">
      ❌ {{ error.title }}: {{ error.detail }}
      <button @click="loadPosts">Retry</button>
    </p>

    <form @submit.prevent="createPost" class="form">
      <h2>Tạo bài mới</h2>
      <div>
        <input v-model="form.title" placeholder="Title (>= 3 ký tự)" :class="{ 'is-error': formErrors.title }" />
        <p v-if="formErrors.title" class="error">{{ formErrors.title }}</p>
      </div>
      <div>
        <textarea v-model="form.body" placeholder="Body" rows="3" :class="{ 'is-error': formErrors.body }" />
        <p v-if="formErrors.body" class="error">{{ formErrors.body }}</p>
      </div>
      <button :disabled="saving">
        {{ saving ? 'Saving...' : '+ Tạo' }}
      </button>
    </form>

    <article v-for="p in posts" :key="p.id">
      <h3>{{ p.title }}</h3>
      <p>{{ p.body }}</p>
      <button @click="deletePost(p.id)" class="del">Delete</button>
    </article>
  </main>
</template>

<style scoped>
main { max-width: 700px; margin: 0 auto; padding: 24px; }
.form { background: #f9fafb; padding: 16px; border-radius: 8px; margin-bottom: 16px; }
.form div { margin-bottom: 8px; }
input, textarea { width: 100%; padding: 8px; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
input.is-error, textarea.is-error { border-color: #ef4444; background: #fef2f2; }
article { padding: 12px; margin: 8px 0; border: 1px solid #e5e7eb; border-radius: 4px; }
.error { color: #ef4444; font-size: 14px; }
.del { background: #ef4444; color: white; border: none; padding: 4px 12px; border-radius: 4px; cursor: pointer; }
button[type="submit"] { padding: 8px 16px; background: #2563eb; color: white; border: none; border-radius: 4px; cursor: pointer; }
</style>
```

Test:
1. Start .NET API: `dotnet run`.
2. Start Vue: `npm run dev`.
3. Trang Posts: load + create + delete.
4. Submit form với title rỗng → 400 → form errors hiện.
5. Stop .NET API → reload trang → notification "Không có kết nối mạng".

## Thực hành

### Bài 1 — Warm-up: Setup .NET API mock (~20 phút)

Nếu chưa có .NET API:

1. Cài .NET SDK (nếu chưa): <https://dotnet.microsoft.com/download>.
2. `dotnet new webapi -n VHEC.Api`.
3. Sửa Program.cs thêm CORS.
4. Tạo PostsController (copy mẫu trên).
5. `dotnet run`.
6. Mở `http://localhost:5000/swagger` → test endpoints.

### Bài 2 — Bài chính: Posts CRUD với .NET API (~50 phút)

Yêu cầu:

1. Vite proxy config `/api` → .NET API.
2. axios client với interceptors handle 401/403/500.
3. `src/api/posts.js` 5 endpoints.
4. `src/stores/posts.js` Pinia.
5. `src/views/PostsView.vue`:
   - List với loading/error states.
   - Form create với validation từ API errors.
   - Edit inline hoặc modal.
   - Delete với confirm.
   - Search by title (client-side hoặc query API).

Test các edge case:
- API down → notification.
- Title rỗng → form error từ API.
- Delete post không tồn tại → 404 toast.
- Token sai → 401 → redirect login (sẽ làm Bài 3).

### Bài 3 — Thử thách: Optimistic update (optional)

Pattern UX: cập nhật UI **trước** khi API response. Rollback nếu fail.

```javascript
async function toggleLike(post) {
  // 1. Optimistic
  const oldLiked = post.liked;
  const oldLikes = post.likes;
  post.liked = !post.liked;
  post.likes += post.liked ? 1 : -1;

  try {
    await postsApi.toggleLike(post.id);
  } catch (e) {
    // 2. Rollback
    post.liked = oldLiked;
    post.likes = oldLikes;
    notify.error('Không thể like');
  }
}
```

User experience instant. Failure rate < 1% chấp nhận được.

## Tự kiểm tra

- [ ] Tôi cấu hình CORS ở .NET API hoặc Vite proxy.
- [ ] Tôi parse error theo format ProblemDetails.
- [ ] Tôi handle status codes khác nhau: 400, 401, 403, 404, 422, 500.
- [ ] Tôi hiển thị validation errors từ .NET vào form.
- [ ] Tôi viết global interceptor cho lỗi chung (401, 500).
- [ ] Tôi tạo composable `useApi` để bọc loading/error/data.
- [ ] Tôi nắm pattern optimistic update.

## Tham khảo

- ASP.NET Core CORS: <https://learn.microsoft.com/aspnet/core/security/cors>
- ProblemDetails: <https://datatracker.ietf.org/doc/html/rfc7807>
- Vite Server Proxy: <https://vitejs.dev/config/server-options.html#server-proxy>
- axios Error Handling: <https://axios-http.com/docs/handling_errors>

---

⬅ [Bài 1: axios setup](./01-axios-vs-fetch-setup-base.md) &nbsp;|&nbsp; ➡ [Bài 3: JWT Authentication](./03-authentication-jwt-interceptor.md)
