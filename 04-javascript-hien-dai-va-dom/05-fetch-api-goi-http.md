# Giai đoạn 4 - Bài 5: Fetch API — Gọi HTTP request

## Mục tiêu

Đây là **bài cuối GĐ4 — cầu nối quan trọng nhất đến Vue + .NET API**. Sau bài bạn sẽ:

- Hiểu cách trình duyệt gửi HTTP request và nhận response.
- Sử dụng **`fetch()`** để gọi GET, POST, PUT, DELETE.
- Xử lý **request body** (JSON, FormData) và **response** (json, text, blob).
- Set **headers** (Content-Type, Authorization).
- Xử lý lỗi (network error, HTTP error status 4xx/5xx).
- Hiểu **CORS** — vì sao request đến API khác domain hay fail.
- Sử dụng **`AbortController`** để cancel request.
- Tạo được **API client wrapper** chuyên nghiệp — code này sẽ dùng lại trong Vue.

## Lý thuyết

### 1. HTTP cơ bản nhắc lại (cho dev BE đã quen)

Bạn đã biết cấu trúc HTTP:

```
Request:
  GET /api/users HTTP/1.1
  Host: example.com
  Authorization: Bearer xxx

Response:
  HTTP/1.1 200 OK
  Content-Type: application/json
  Content-Length: 142

  { "users": [...] }
```

Trong frontend, ta dùng JS để **gửi** request và **đọc** response. Browser cũ dùng `XMLHttpRequest` (XHR). Hiện nay dùng **`fetch()`** — API hiện đại, dựa trên Promise.

### 2. `fetch()` cơ bản

```javascript
// GET đơn giản
fetch('https://jsonplaceholder.typicode.com/users')
  .then(response => response.json())
  .then(data => console.log(data));

// Với async/await (sạch hơn)
async function loadUsers() {
  const response = await fetch('https://jsonplaceholder.typicode.com/users');
  const data = await response.json();
  console.log(data);
}
```

**Quy trình 2 bước**:

1. `fetch(url)` trả về Promise<**Response**>.
2. `response.json()` (hoặc `.text()`, `.blob()`...) đọc body — cũng trả Promise.

### 3. Response object

```javascript
const response = await fetch('/api/users');

response.status;          // 200, 404, 500...
response.statusText;      // "OK", "Not Found"
response.ok;              // true nếu status 200-299
response.headers.get('Content-Type');
response.url;

// Đọc body (chỉ đọc được 1 lần)
const data = await response.json();        // JSON → object
const text = await response.text();        // string
const blob = await response.blob();        // binary
const formData = await response.formData();
const arrayBuf = await response.arrayBuffer();
```

### 4. ⚠ Quan trọng: `fetch` KHÔNG throw khi 4xx/5xx

Khác với axios và `HttpClient` của .NET, fetch chỉ **reject** khi:
- Network error (mất mạng).
- CORS bị chặn.
- DNS lỗi.

Status 404, 500, 401 → vẫn **resolved** với `response.ok === false`. Phải tự check:

```javascript
async function loadUser(id) {
  const response = await fetch(`/api/users/${id}`);

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${response.statusText}`);
  }

  return response.json();
}
```

Đây là pattern **bắt buộc** cho mọi fetch call.

### 5. POST với JSON body

```javascript
async function createUser(userData) {
  const response = await fetch('/api/users', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(userData),
  });

  if (!response.ok) {
    const error = await response.json().catch(() => ({}));
    throw new Error(error.message ?? `HTTP ${response.status}`);
  }

  return response.json();
}

// Sử dụng
const newUser = await createUser({
  name: 'An',
  email: 'an@example.com',
});
```

**Lưu ý**: `body` phải là **string** (hoặc FormData, Blob...). Khi gửi JSON, **bắt buộc** `JSON.stringify` + header `Content-Type: application/json`.

### 6. PUT / PATCH / DELETE

```javascript
// PUT - thay thế toàn bộ
async function updateUser(id, data) {
  const response = await fetch(`/api/users/${id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data),
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}

// PATCH - update partial
async function patchUser(id, partial) {
  const response = await fetch(`/api/users/${id}`, {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(partial),
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}

// DELETE
async function deleteUser(id) {
  const response = await fetch(`/api/users/${id}`, { method: 'DELETE' });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  // Thường không có body
}
```

### 7. Query string

```javascript
// Cách thủ công
const url = `/api/products?category=tech&sort=price&limit=20`;

// Cách clean với URLSearchParams
const params = new URLSearchParams({
  category: 'tech',
  sort: 'price',
  limit: 20,
});
const url = `/api/products?${params.toString()}`;
// hoặc dùng URL object
const u = new URL('/api/products', 'https://api.example.com');
u.searchParams.set('category', 'tech');
u.searchParams.set('limit', 20);
fetch(u);
```

### 8. Headers — Authorization

```javascript
const token = localStorage.getItem('token');

const response = await fetch('/api/me', {
  headers: {
    'Authorization': `Bearer ${token}`,
    'Accept': 'application/json',
  },
});
```

Trong Vue, sẽ tạo **axios interceptor** hoặc fetch wrapper để tự động thêm token (sẽ học GĐ10).

### 9. Upload file

```javascript
// FormData - tự set Content-Type: multipart/form-data
async function uploadAvatar(file) {
  const formData = new FormData();
  formData.append('avatar', file);
  formData.append('userId', '42');

  const response = await fetch('/api/upload', {
    method: 'POST',
    body: formData,         // KHÔNG set Content-Type, để browser tự
  });
  return response.json();
}

// Gọi từ input file
fileInput.addEventListener('change', (e) => {
  const file = e.target.files[0];
  uploadAvatar(file);
});
```

### 10. CORS — Vấn đề kinh điển

**CORS** (Cross-Origin Resource Sharing): browser **chặn** request đến domain khác trừ khi server cho phép.

Ví dụ: trang `http://localhost:5173` (Vue) gọi `http://localhost:5000/api` (.NET API) → có thể bị chặn nếu .NET không config CORS.

**Cách fix** — phía .NET API:

```csharp
// Program.cs (.NET 8)
builder.Services.AddCors(options => {
    options.AddDefaultPolicy(policy => {
        policy.WithOrigins("http://localhost:5173")
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials();
    });
});

app.UseCors();
```

→ Cors là **chuyện server**, không phải client. Frontend chỉ cần biết để nhận diện lỗi.

### 11. AbortController — Cancel request

Khi user thay đổi search query nhanh, request cũ vẫn pending. Cancel nó:

```javascript
let currentController;

async function search(keyword) {
  // Hủy request cũ
  currentController?.abort();
  currentController = new AbortController();

  try {
    const response = await fetch(`/api/search?q=${keyword}`, {
      signal: currentController.signal,
    });
    return response.json();
  } catch (err) {
    if (err.name === 'AbortError') {
      console.log('Request bị hủy');
      return;
    }
    throw err;
  }
}

// User gõ liên tiếp
search('a');
search('ab');
search('abc');   // chỉ request này chạy đến cuối
```

Cực kỳ phổ biến cho search-as-you-type.

### 12. Timeout với AbortController

```javascript
async function fetchWithTimeout(url, ms = 5000) {
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), ms);

  try {
    const response = await fetch(url, { signal: controller.signal });
    return response;
  } finally {
    clearTimeout(timer);
  }
}

// Hoặc dùng AbortSignal.timeout (ES2022)
const response = await fetch(url, { signal: AbortSignal.timeout(5000) });
```

### 13. API client wrapper — Reusable pattern

Tạo 1 module dùng chung cho mọi request:

```javascript
// api.js
const BASE_URL = 'https://api.example.com';

async function request(path, options = {}) {
  const url = `${BASE_URL}${path}`;
  const token = localStorage.getItem('token');

  const headers = {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
    ...(token && { 'Authorization': `Bearer ${token}` }),
    ...options.headers,
  };

  // Tự stringify body nếu là object
  if (options.body && typeof options.body === 'object' && !(options.body instanceof FormData)) {
    options.body = JSON.stringify(options.body);
  }

  const response = await fetch(url, { ...options, headers });

  if (!response.ok) {
    const error = await response.json().catch(() => ({}));
    throw new Error(error.message ?? `HTTP ${response.status}`);
  }

  // 204 No Content
  if (response.status === 204) return null;

  return response.json();
}

export const api = {
  get:    (path, opts) => request(path, { ...opts, method: 'GET' }),
  post:   (path, body, opts) => request(path, { ...opts, method: 'POST', body }),
  put:    (path, body, opts) => request(path, { ...opts, method: 'PUT', body }),
  patch:  (path, body, opts) => request(path, { ...opts, method: 'PATCH', body }),
  delete: (path, opts) => request(path, { ...opts, method: 'DELETE' }),
};
```

Sử dụng:

```javascript
import { api } from './api.js';

const users = await api.get('/users');
const newUser = await api.post('/users', { name: 'An' });
await api.delete(`/users/${id}`);
```

Pattern này là tiền thân của những gì axios làm sẵn — bạn sẽ thay axios vào ở GĐ10.

### 14. Public API để luyện tập

Khi học, không có sẵn BE? Dùng các API public free:

| API | Endpoint | Mô tả |
|---|---|---|
| **JSONPlaceholder** | `https://jsonplaceholder.typicode.com/` | Fake REST API (users, posts, todos, comments) |
| **DummyJSON** | `https://dummyjson.com/` | Mock products, carts, users với search/filter |
| **REST Countries** | `https://restcountries.com/v3.1/` | Data quốc gia |
| **GitHub API** | `https://api.github.com/` | Repos, users (public) |
| **OpenWeather** | `https://api.openweathermap.org/` | Cần API key free |
| **PokéAPI** | `https://pokeapi.co/api/v2/` | Pokémon data |

Trong khóa này sẽ dùng nhiều **JSONPlaceholder** và **DummyJSON**.

## Mô tả & Giải thích

### `fetch` vs `axios` — Khi nào dùng cái nào?

| | `fetch` | `axios` |
|---|---|---|
| Built-in | ✅ trình duyệt có sẵn | ❌ phải npm install |
| Auto JSON parse | ❌ phải `.json()` | ✅ tự động |
| Auto throw 4xx/5xx | ❌ phải check `response.ok` | ✅ |
| Request/Response interceptor | ❌ tự code | ✅ built-in |
| Timeout | Cần AbortController | ✅ `timeout: ms` |
| Progress tracking | Khó | ✅ |
| Browser support | Modern only | Tốt hơn (cũ hơn) |

**Quyết định**:
- Project nhỏ, ít request → `fetch` + wrapper đơn giản.
- Project lớn, nhiều API call, cần interceptor → `axios`.

Vue project tiêu chuẩn dùng axios (sẽ học GĐ10). Hiện tại biết `fetch` thuần để hiểu nền tảng.

### Tổ chức API calls trong Vue project

Quy ước: tách API call vào module riêng, không gọi `fetch` trực tiếp trong component:

```
src/
  api/
    client.js          # axios/fetch instance
    users.js           # API calls cho users
    products.js
    orders.js
  components/
    UserList.vue       # gọi từ api/users.js
```

→ Component không biết về URL hay fetch — chỉ gọi function `getUsers()`. Dễ test, dễ thay implementation.

## Code mẫu

Tạo folder `05-fetch/` với 2 file:

**`api.js`** — wrapper:

```javascript
const BASE = 'https://jsonplaceholder.typicode.com';

async function request(path, options = {}) {
  const headers = {
    'Content-Type': 'application/json',
    ...options.headers,
  };

  if (options.body && typeof options.body === 'object' && !(options.body instanceof FormData)) {
    options.body = JSON.stringify(options.body);
  }

  const response = await fetch(`${BASE}${path}`, { ...options, headers });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  if (response.status === 204) return null;
  return response.json();
}

export const api = {
  getUsers:  () => request('/users'),
  getUser:   (id) => request(`/users/${id}`),
  getPosts:  () => request('/posts'),
  getPostsByUser: (userId) => request(`/posts?userId=${userId}`),
  createPost:(post) => request('/posts', { method: 'POST', body: post }),
  updatePost:(id, post) => request(`/posts/${id}`, { method: 'PUT', body: post }),
  deletePost:(id) => request(`/posts/${id}`, { method: 'DELETE' }),
};
```

**`index.html`**:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 5 — Fetch API</title>
  <style>
    body { font-family: sans-serif; padding: 24px; max-width: 900px; margin: 0 auto; line-height: 1.6; }
    button { padding: 8px 16px; margin: 4px; cursor: pointer; }
    pre { background: #f3f4f6; padding: 12px; border-radius: 4px; overflow: auto; max-height: 400px; }
    .error { color: #ef4444; background: #fef2f2; padding: 8px; }
    .loading { opacity: 0.5; }
    h2 { color: #2563eb; }
  </style>
</head>
<body>
  <h1>Fetch API Demo</h1>

  <h2>Users</h2>
  <button id="load-users">Tải users</button>
  <button id="load-user-1">Tải user 1</button>
  <button id="create-user">POST tạo user mới</button>
  <button id="delete-post">DELETE post 1</button>
  <pre id="output"></pre>

  <h2>Search (debounced + abort)</h2>
  <input id="search" placeholder="Gõ để search post..." style="padding:8px;width:300px" />
  <pre id="search-result"></pre>

  <script type="module">
    import { api } from './api.js';

    const out = document.getElementById('output');

    function render(label, data) {
      out.textContent = `[${label}]\n${JSON.stringify(data, null, 2)}`;
    }

    function renderError(label, err) {
      out.innerHTML = `<span class="error">[${label}] ${err.message}</span>`;
    }

    async function run(label, fn) {
      out.textContent = `[${label}] Đang tải...`;
      try {
        const data = await fn();
        render(label, data);
      } catch (e) {
        renderError(label, e);
      }
    }

    document.getElementById('load-users').addEventListener('click', () => {
      run('GET /users', () => api.getUsers());
    });

    document.getElementById('load-user-1').addEventListener('click', () => {
      run('GET /users/1', () => api.getUser(1));
    });

    document.getElementById('create-user').addEventListener('click', () => {
      run('POST /posts', () => api.createPost({
        title: 'Bài viết mới',
        body: 'Nội dung từ fetch',
        userId: 1,
      }));
    });

    document.getElementById('delete-post').addEventListener('click', () => {
      run('DELETE /posts/1', () => api.deletePost(1));
    });

    // ===== Search với debounce + abort =====
    const searchInput = document.getElementById('search');
    const searchResult = document.getElementById('search-result');
    let timer;
    let currentCtrl;

    searchInput.addEventListener('input', (e) => {
      const q = e.target.value.trim();
      clearTimeout(timer);
      timer = setTimeout(async () => {
        if (!q) {
          searchResult.textContent = '';
          return;
        }

        // Hủy request cũ
        currentCtrl?.abort();
        currentCtrl = new AbortController();

        searchResult.textContent = 'Đang search...';
        try {
          const response = await fetch(
            `https://jsonplaceholder.typicode.com/posts?title_like=${encodeURIComponent(q)}`,
            { signal: currentCtrl.signal }
          );
          if (!response.ok) throw new Error(`HTTP ${response.status}`);
          const posts = await response.json();
          searchResult.textContent =
            posts.length === 0
              ? `Không có post nào chứa "${q}"`
              : posts.slice(0, 5).map(p => `- ${p.title}`).join('\n');
        } catch (err) {
          if (err.name === 'AbortError') return;
          searchResult.innerHTML = `<span class="error">${err.message}</span>`;
        }
      }, 300);   // debounce 300ms
    });
  </script>
</body>
</html>
```

Mở bằng Live Server. Click các button, gõ vào ô search.

## Thực hành

### Bài 1 — Warm-up: Console fetching (~10 phút)

Trong Console của bất kỳ trang:

```javascript
// 1. Lấy danh sách users
const r = await fetch('https://jsonplaceholder.typicode.com/users');
const users = await r.json();
console.log(users.length, users[0]);

// 2. Lấy user 5
const u = await (await fetch('https://jsonplaceholder.typicode.com/users/5')).json();
console.log(u);

// 3. POST tạo post mới (fake - không persist)
const newPost = await (await fetch('https://jsonplaceholder.typicode.com/posts', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ title: 'Hi', body: 'World', userId: 1 }),
})).json();
console.log(newPost);

// 4. Test lỗi 404
const bad = await fetch('https://jsonplaceholder.typicode.com/users/99999');
console.log('ok?', bad.ok, 'status:', bad.status);

// 5. Đếm posts của mỗi user
const posts = await (await fetch('https://jsonplaceholder.typicode.com/posts')).json();
const byUser = posts.reduce((acc, p) => {
  acc[p.userId] = (acc[p.userId] || 0) + 1;
  return acc;
}, {});
console.table(byUser);
```

### Bài 2 — Bài chính: GitHub Repo Explorer (~50 phút)

Tạo `github-explorer.html` — app tìm repo trên GitHub.

**Giao diện**:

```html
<input id="username" placeholder="GitHub username (vd: vuejs)" />
<button id="load">Tải repos</button>
<div id="profile"></div>
<input id="filter" placeholder="Lọc theo tên repo..." />
<select id="sort">
  <option value="stars">Stars cao nhất</option>
  <option value="updated">Cập nhật gần nhất</option>
  <option value="name">Tên A-Z</option>
</select>
<ul id="repos"></ul>
<button id="load-more" hidden>Tải thêm</button>
```

**Yêu cầu**:

1. Module `api/github.js` với 2 function:
   ```javascript
   export async function getUser(username) {
     const r = await fetch(`https://api.github.com/users/${username}`);
     if (!r.ok) throw new Error(`Không tìm thấy ${username}`);
     return r.json();
   }

   export async function getRepos(username, page = 1) {
     const r = await fetch(`https://api.github.com/users/${username}/repos?per_page=10&page=${page}&sort=updated`);
     if (!r.ok) throw new Error(`HTTP ${r.status}`);
     return r.json();
   }
   ```

2. Click "Tải repos":
   - Disable button, hiện "Loading...".
   - Gọi cả 2 API song song bằng `Promise.all`.
   - Hiển thị profile (avatar, name, bio, follower) và list 10 repos đầu.
   - Mỗi repo hiển thị: name, description, stars, language, link.

3. Filter input — filter list **client-side** mà không gọi API lại:
   - Lọc theo `name.includes(keyword)`.
   - Debounce 200ms.

4. Sort dropdown — sort client-side theo `stars` (desc), `updated_at` (desc), `name` (asc).

5. Pagination với button "Tải thêm":
   - Hiện sau khi load page 1.
   - Click → fetch page tiếp theo, append vào list.
   - Ẩn khi `repos.length < 10` (hết).

6. **Error handling**:
   - User không tồn tại → "Không tìm thấy user X".
   - Rate limit (429) → "Quá nhiều request, chờ 1 phút".
   - Network error → "Kiểm tra kết nối".

7. Lưu username vào `localStorage`, restore khi load trang.

### Bài 3 — Thử thách: Optimistic Update (optional)

Pattern UX cao cấp: cập nhật UI ngay TRƯỚC khi nhận response từ API. Nếu fail thì rollback.

Tạo "Star repo" toggle:

```javascript
async function toggleStar(repo) {
  // 1. Cập nhật UI ngay (optimistic)
  repo.starred = !repo.starred;
  renderRepo(repo);

  try {
    // 2. Gọi API
    if (repo.starred) {
      await api.put(`/user/starred/${repo.full_name}`);
    } else {
      await api.delete(`/user/starred/${repo.full_name}`);
    }
  } catch (e) {
    // 3. Rollback nếu fail
    repo.starred = !repo.starred;
    renderRepo(repo);
    showError('Không thể đổi trạng thái');
  }
}
```

(Lưu ý: GitHub API thật cần token. Có thể fake API bằng wait + random fail).

## Tự kiểm tra

- [ ] Tôi viết được fetch GET, POST, PUT, DELETE với async/await.
- [ ] Tôi LUÔN check `response.ok` sau fetch.
- [ ] Tôi biết JSON.stringify body và set Content-Type cho POST.
- [ ] Tôi dùng `URLSearchParams` cho query string.
- [ ] Tôi biết khái niệm CORS và biết đó là vấn đề server.
- [ ] Tôi dùng được AbortController để cancel request.
- [ ] Tôi viết được API client wrapper với `try/catch`.

## Kết thúc Giai đoạn 4 🎉

Hoàn thành GĐ4 nghĩa là bạn đã có:

- **ES6+ syntax** thành thạo.
- **Module system** — tổ chức code tốt.
- **Async/await** — xử lý bất đồng bộ.
- **DOM manipulation** — thao tác trang.
- **Fetch API** — gọi REST API.

→ Bạn đã **đủ skill JS để học Vue**. Mọi thứ ở các GĐ tiếp theo (Vue 3, Router, Pinia, axios) sẽ là cách **đóng gói** các kỹ năng này thành framework dễ dùng.

**Bước kế** — [Giai đoạn 5: Khởi đầu Vue 3](../05-khoi-dau-vue-3/). Lần đầu cài Node.js, Vite, tạo project Vue thật.

## Tham khảo

- MDN — Fetch API: <https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API>
- MDN — Using Fetch: <https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch>
- MDN — CORS: <https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS>
- JavaScript.info — Network requests: <https://javascript.info/network>
- JSONPlaceholder: <https://jsonplaceholder.typicode.com/>
- Public APIs list: <https://github.com/public-apis/public-apis>

---

⬅ [Bài 4: DOM](./04-dom-querySelector-event.md) &nbsp;|&nbsp; ➡ [Giai đoạn 5 — Khởi đầu Vue 3](../05-khoi-dau-vue-3/01-vi-sao-vue-so-sanh-razor-blazor.md)
