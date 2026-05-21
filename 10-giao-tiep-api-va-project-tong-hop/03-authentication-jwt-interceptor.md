# Giai đoạn 10 - Bài 3: Authentication JWT — Token Interceptor

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **JWT** (JSON Web Token) và cách hoạt động.
- Implement **login flow** với .NET API trả JWT.
- Lưu token an toàn (tradeoff: localStorage vs httpOnly cookie).
- Thêm token vào mỗi request qua **axios interceptor**.
- Pattern **token refresh** khi hết hạn.
- Decode JWT để đọc claims (role, exp).
- Auto-logout khi token expired.
- Route guards tích hợp với auth store.

## Lý thuyết

### 1. JWT là gì?

**JWT** = chuỗi text dạng:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjMiLCJuYW1lIjoiQW4iLCJyb2xlIjoiYWRtaW4iLCJleHAiOjE3MzU1MDAwMDB9.signature
```

3 phần ngăn cách `.`:

1. **Header**: thuật toán (HS256), type (JWT).
2. **Payload**: claims (sub, name, role, exp...).
3. **Signature**: chữ ký HMAC, BE verify được.

Decode được phần 1+2 (base64), **không decode được phần 3**. Đó là cách BE biết token này do nó cấp, không bị giả mạo.

### 2. Flow JWT login

```
User → FE: Login (email, password)
       FE → BE: POST /auth/login
       BE → FE: { token: "eyJ...", user: {...} }
       FE: Lưu token vào localStorage/cookie

User click "Get my posts" → FE: GET /api/posts với Authorization: Bearer eyJ...
                            BE: verify signature + exp → trả posts
                            FE: hiển thị

Token hết hạn → BE trả 401 → FE: redirect /login
```

### 3. Lưu token ở đâu?

| Cách | An toàn | Tự gửi với request? |
|---|---|---|
| `localStorage` | XSS có thể đọc | Không (phải thêm header tay) |
| `sessionStorage` | XSS đọc được, mất khi đóng tab | Không |
| Cookie httpOnly | JS không đọc → an toàn hơn | Có (browser tự gửi) |
| Memory only (ref) | An toàn nhất, mất khi reload | Không |

**Best practice production**:
- Token trong **httpOnly cookie** (BE set).
- Refresh token cũng cookie.
- localStorage chỉ chứa user info không nhạy cảm.

**Tradeoff khóa này**: dùng `localStorage` cho đơn giản. Production nên httpOnly cookie.

### 4. .NET API JWT setup (ngắn gọn)

```csharp
// Program.cs
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options => {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = "vhec",
            ValidateAudience = true,
            ValidAudience = "vhec-users",
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes("SUPER-SECRET-KEY-CHANGE-IN-PROD-MIN-32-CHARS")
            ),
            ValidateLifetime = true,
            ClockSkew = TimeSpan.Zero,
        };
    });

builder.Services.AddAuthorization();

// ... app setup
app.UseAuthentication();   // TRƯỚC UseAuthorization
app.UseAuthorization();
```

Login controller:

```csharp
[ApiController]
[Route("api/auth")]
public class AuthController : ControllerBase
{
    [HttpPost("login")]
    public IActionResult Login([FromBody] LoginDto dto)
    {
        // Validate credentials (giả lập)
        if (dto.Email == "admin@vhec.vn" && dto.Password == "admin123")
        {
            var token = GenerateJwt(dto.Email, "admin");
            return Ok(new {
                token,
                user = new { email = dto.Email, name = "Admin", role = "admin" }
            });
        }
        return Unauthorized(new { message = "Sai thông tin đăng nhập" });
    }

    [HttpGet("me")]
    [Authorize]
    public IActionResult Me()
    {
        var email = User.FindFirstValue(ClaimTypes.Email);
        var role = User.FindFirstValue(ClaimTypes.Role);
        return Ok(new { email, role });
    }

    private string GenerateJwt(string email, string role)
    {
        var claims = new[] {
            new Claim(ClaimTypes.Email, email),
            new Claim(ClaimTypes.Role, role),
        };

        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("SUPER-SECRET-KEY-CHANGE-IN-PROD-MIN-32-CHARS"));
        var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var token = new JwtSecurityToken(
            issuer: "vhec",
            audience: "vhec-users",
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(60),
            signingCredentials: creds
        );

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

Protected endpoint:

```csharp
[ApiController]
[Route("api/posts")]
[Authorize]   // ← cần JWT hợp lệ
public class PostsController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll() { /* ... */ }

    [HttpPost]
    [Authorize(Roles = "admin")]   // ← chỉ admin
    public IActionResult Create() { /* ... */ }
}
```

### 5. FE: Auth Store với Pinia

```javascript
// src/stores/auth.js
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import { authApi } from '@/api/auth';

export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const token = ref(null);
  const loading = ref(false);

  const isLoggedIn = computed(() => !!token.value);
  const isAdmin = computed(() => user.value?.role === 'admin');

  async function login(email, password) {
    loading.value = true;
    try {
      const result = await authApi.login({ email, password });
      user.value = result.user;
      token.value = result.token;
    } finally {
      loading.value = false;
    }
  }

  function logout() {
    user.value = null;
    token.value = null;
    // Optional: call BE /auth/logout
  }

  async function fetchMe() {
    if (!token.value) return;
    try {
      user.value = await authApi.me();
    } catch (e) {
      // Token invalid/expired
      logout();
    }
  }

  return { user, token, loading, isLoggedIn, isAdmin, login, logout, fetchMe };
}, {
  persist: {
    paths: ['user', 'token'],   // persist qua reload
  },
});
```

### 6. Axios interceptor — Auto attach token

```javascript
// src/api/client.js
import axios from 'axios';
import { useAuthStore } from '@/stores/auth';

const client = axios.create({ /* ... */ });

client.interceptors.request.use((config) => {
  const auth = useAuthStore();
  if (auth.token) {
    config.headers.Authorization = `Bearer ${auth.token}`;
  }
  return config;
});

export default client;
```

Mỗi request **tự động** có token. Component không cần biết.

### 7. Handle 401 — Logout + redirect

```javascript
client.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      const auth = useAuthStore();
      auth.logout();

      // Save current location để quay lại sau login
      const currentRoute = router.currentRoute.value.fullPath;
      router.push({
        name: 'login',
        query: { redirect: currentRoute },
      });
    }
    return Promise.reject(error);
  }
);
```

### 8. Decode JWT — Đọc claims local

```javascript
// src/utils/jwt.js
export function decodeJwt(token) {
  try {
    const payload = token.split('.')[1];
    const decoded = atob(payload.replace(/-/g, '+').replace(/_/g, '/'));
    return JSON.parse(decoded);
  } catch {
    return null;
  }
}

export function isTokenExpired(token) {
  const payload = decodeJwt(token);
  if (!payload?.exp) return true;
  return Date.now() >= payload.exp * 1000;
}

export function getTokenExpiry(token) {
  const payload = decodeJwt(token);
  return payload?.exp ? new Date(payload.exp * 1000) : null;
}
```

Sử dụng để pre-check trước khi gọi API:

```javascript
async function fetchData() {
  if (isTokenExpired(auth.token)) {
    auth.logout();
    router.push('/login');
    return;
  }
  await api.fetchData();
}
```

### 9. Pattern: Token refresh

JWT có hạn (vd: 1h). Khi hết hạn:
- **Option A**: ép user login lại.
- **Option B**: dùng **refresh token** (TTL dài hơn) để lấy access token mới.

#### Setup refresh token (đơn giản)

BE trả 2 token khi login:

```json
{
  "accessToken": "eyJ...",   // 15 phút
  "refreshToken": "rfr_xxx", // 7 ngày
  "user": { ... }
}
```

Endpoint `/auth/refresh` nhận refreshToken → trả accessToken mới.

#### FE: Auto refresh khi 401

```javascript
// src/api/client.js
let isRefreshing = false;
let refreshPromise = null;

client.interceptors.response.use(
  (response) => response,
  async (error) => {
    const original = error.config;
    const auth = useAuthStore();

    // Nếu 401 và CHƯA retry
    if (error.response?.status === 401 && !original._retry) {
      original._retry = true;

      // Đảm bảo chỉ refresh 1 lần kể cả khi nhiều request fail cùng lúc
      if (!isRefreshing) {
        isRefreshing = true;
        refreshPromise = auth.refreshAccessToken()
          .finally(() => {
            isRefreshing = false;
            refreshPromise = null;
          });
      }

      try {
        await refreshPromise;
        // Retry request với token mới (interceptor sẽ attach mới)
        original.headers.Authorization = `Bearer ${auth.token}`;
        return client(original);
      } catch (refreshError) {
        auth.logout();
        router.push('/login');
        return Promise.reject(refreshError);
      }
    }

    return Promise.reject(error);
  }
);
```

```javascript
// src/stores/auth.js
async function refreshAccessToken() {
  if (!refreshToken.value) throw new Error('No refresh token');

  const result = await authApi.refresh(refreshToken.value);
  token.value = result.accessToken;
  refreshToken.value = result.refreshToken;
}
```

Người dùng không nhận ra token hết hạn — auto refresh ngầm.

### 10. Auto-logout khi expired

```javascript
// src/composables/useAutoLogout.js
import { watchEffect, onUnmounted } from 'vue';
import { useAuthStore } from '@/stores/auth';
import { isTokenExpired, getTokenExpiry } from '@/utils/jwt';

export function useAutoLogout() {
  const auth = useAuthStore();
  let timeoutId;

  function scheduleLogout() {
    clearTimeout(timeoutId);
    if (!auth.token) return;

    const expiry = getTokenExpiry(auth.token);
    if (!expiry) return;

    const ms = expiry.getTime() - Date.now();
    if (ms <= 0) {
      auth.logout();
      return;
    }

    timeoutId = setTimeout(() => auth.logout(), ms);
  }

  watchEffect(scheduleLogout);
  onUnmounted(() => clearTimeout(timeoutId));
}
```

Trong `App.vue`:

```vue
<script setup>
import { useAutoLogout } from '@/composables/useAutoLogout';
useAutoLogout();
</script>
```

Khi token sắp hết → tự logout chính xác lúc đó.

### 11. Route guards với auth

```javascript
// src/router/index.js
import { useAuthStore } from '@/stores/auth';

router.beforeEach((to) => {
  const auth = useAuthStore();

  // Require auth
  if (to.meta.requiresAuth && !auth.isLoggedIn) {
    return { name: 'login', query: { redirect: to.fullPath } };
  }

  // Already logged in but visiting login
  if (to.name === 'login' && auth.isLoggedIn) {
    return { name: 'home' };
  }

  // Role-based
  if (to.meta.role && auth.user?.role !== to.meta.role) {
    return { name: 'forbidden' };
  }
});
```

### 12. Init từ persisted token

App reload → `pinia-plugin-persistedstate` restore `user` + `token` từ localStorage. Nhưng token có thể đã expired hoặc invalid.

Verify khi app khởi động:

```javascript
// main.js
import { useAuthStore } from '@/stores/auth';

const app = createApp(App);
app.use(pinia);
app.use(router);

const auth = useAuthStore();
if (auth.token) {
  await auth.fetchMe().catch(() => {
    // Token invalid → logout silent
    auth.logout();
  });
}

app.mount('#app');
```

Hoặc trong `App.vue` `onMounted`:

```vue
<script setup>
import { onMounted } from 'vue';
import { useAuthStore } from '@/stores/auth';

const auth = useAuthStore();

onMounted(() => {
  if (auth.token) auth.fetchMe();
});
</script>
```

## Mô tả & Giải thích

### XSS — Lý do dùng httpOnly cookie

```javascript
// localStorage - XSS đọc được
const token = localStorage.getItem('token');
// Attacker inject script đọc localStorage → gửi token đến server của họ.

// httpOnly cookie - JS KHÔNG đọc được
// Attacker không đọc được token. Nhưng vẫn cần CSRF protection.
```

httpOnly cookie an toàn hơn nhưng cần BE setup:
- Set-Cookie header với `HttpOnly; Secure; SameSite=Strict`.
- BE đọc cookie thay vì header Authorization.
- Cần CSRF token (anti-forgery).

Đa số tutorial dùng localStorage cho đơn giản. Production critical app dùng cookie.

### Race condition khi nhiều request 401 cùng lúc

User F5 → 5 request fire cùng lúc → tất cả nhận 401 cùng lúc. Nếu mỗi cái trigger refresh → 5 refresh requests song song → server confused.

Pattern fix (đã có ở trên):

```javascript
let refreshPromise = null;

if (!refreshPromise) {
  refreshPromise = auth.refreshAccessToken();
}
await refreshPromise;
```

Chỉ 1 refresh chạy, các request khác queue chờ.

### Logout — Có cần gọi BE?

```javascript
function logout() {
  // FE
  user.value = null;
  token.value = null;

  // BE (optional)
  authApi.logout().catch(() => {});   // best effort
}
```

BE `/auth/logout` thường để **invalidate refresh token** trong DB. Access token (JWT) không revoke được sau khi cấp — chỉ chờ expired.

### So sánh với Blazor Auth

```csharp
// Blazor - AuthenticationStateProvider
public class JwtAuthStateProvider : AuthenticationStateProvider
{
    public override async Task<AuthenticationState> GetAuthenticationStateAsync()
    {
        var token = await _storage.GetAsync<string>("token");
        if (string.IsNullOrEmpty(token))
            return new AuthenticationState(new ClaimsPrincipal());

        var claims = ParseClaims(token);
        var identity = new ClaimsIdentity(claims, "jwt");
        return new AuthenticationState(new ClaimsPrincipal(identity));
    }
}
```

```javascript
// Vue + Pinia
const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const token = ref(localStorage.getItem('token'));

  const isLoggedIn = computed(() => !!token.value);
  // ...
});
```

Cùng concept: state provider giữ token + claims. Cú pháp Vue gọn hơn nhờ Composition API.

## Code mẫu

### `src/api/auth.js`

```javascript
import client from './client';

export const authApi = {
  async login(credentials) {
    const response = await client.post('/api/auth/login', credentials);
    return response.data;   // { token, user }
  },

  async logout() {
    await client.post('/api/auth/logout').catch(() => {});
  },

  async me() {
    const response = await client.get('/api/auth/me');
    return response.data;
  },

  async refresh(refreshToken) {
    const response = await client.post('/api/auth/refresh', { refreshToken });
    return response.data;
  },
};
```

### `src/utils/jwt.js`

```javascript
export function decodeJwt(token) {
  try {
    const payload = token.split('.')[1];
    const decoded = atob(payload.replace(/-/g, '+').replace(/_/g, '/'));
    return JSON.parse(decoded);
  } catch {
    return null;
  }
}

export function isTokenExpired(token) {
  if (!token) return true;
  const payload = decodeJwt(token);
  if (!payload?.exp) return true;
  return Date.now() >= payload.exp * 1000;
}

export function getTokenTtl(token) {
  if (!token) return 0;
  const payload = decodeJwt(token);
  if (!payload?.exp) return 0;
  return Math.max(0, payload.exp * 1000 - Date.now());
}
```

### `src/stores/auth.js`

```javascript
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import { authApi } from '@/api/auth';
import { isTokenExpired } from '@/utils/jwt';

export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const token = ref(null);
  const loading = ref(false);
  const error = ref(null);

  const isLoggedIn = computed(() =>
    !!token.value && !isTokenExpired(token.value)
  );
  const isAdmin = computed(() => user.value?.role === 'admin');
  const userName = computed(() => user.value?.name ?? 'Guest');

  async function login(email, password) {
    loading.value = true;
    error.value = null;
    try {
      const result = await authApi.login({ email, password });
      token.value = result.token;
      user.value = result.user;
    } catch (e) {
      error.value = e.response?.data?.message || 'Đăng nhập thất bại';
      throw e;
    } finally {
      loading.value = false;
    }
  }

  function logout() {
    authApi.logout().catch(() => {});
    user.value = null;
    token.value = null;
    error.value = null;
  }

  async function fetchMe() {
    if (!token.value) return;
    try {
      user.value = await authApi.me();
    } catch {
      logout();
    }
  }

  function checkAndCleanExpired() {
    if (token.value && isTokenExpired(token.value)) {
      logout();
    }
  }

  return {
    user, token, loading, error,
    isLoggedIn, isAdmin, userName,
    login, logout, fetchMe, checkAndCleanExpired,
  };
}, {
  persist: {
    paths: ['user', 'token'],
  },
});
```

### `src/views/LoginView.vue`

```vue
<script setup>
import { ref } from 'vue';
import { storeToRefs } from 'pinia';
import { useRouter, useRoute } from 'vue-router';
import { useAuthStore } from '@/stores/auth';
import { useNotificationStore } from '@/stores/notifications';

const router = useRouter();
const route = useRoute();
const authStore = useAuthStore();
const notify = useNotificationStore();

const { loading, error } = storeToRefs(authStore);

const email = ref('admin@vhec.vn');
const password = ref('admin123');

async function submit() {
  try {
    await authStore.login(email.value, password.value);
    notify.success(`Welcome ${authStore.userName}!`);
    const redirect = route.query.redirect || '/';
    router.replace(redirect);
  } catch {
    // error đã set trong store
  }
}
</script>

<template>
  <main class="login-page">
    <form @submit.prevent="submit">
      <h1>🔐 Login</h1>

      <input v-model="email" type="email" required placeholder="Email" />
      <input v-model="password" type="password" required placeholder="Password" />

      <p v-if="error" class="error">{{ error }}</p>

      <button :disabled="loading">
        {{ loading ? 'Loading...' : 'Login' }}
      </button>

      <p class="hint">
        Demo: <code>admin@vhec.vn</code> / <code>admin123</code>
      </p>
    </form>
  </main>
</template>

<style scoped>
.login-page { min-height: 100vh; display: flex; align-items: center; justify-content: center; background: linear-gradient(135deg, #2563eb, #7c3aed); }
form { background: white; padding: 32px; border-radius: 8px; width: 100%; max-width: 400px; box-shadow: 0 20px 50px rgba(0,0,0,0.2); }
h1 { text-align: center; margin: 0 0 24px; }
input { width: 100%; padding: 10px; margin: 8px 0; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
button { width: 100%; padding: 10px; background: #2563eb; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 1rem; }
button:disabled { opacity: 0.5; }
.error { color: #ef4444; font-size: 14px; padding: 8px; background: #fef2f2; border-radius: 4px; }
.hint { font-size: 12px; color: #6b7280; margin-top: 16px; text-align: center; }
.hint code { background: #f3f4f6; padding: 2px 6px; border-radius: 2px; }
</style>
```

### `src/components/AuthGuard.vue`

```vue
<script setup>
import { onMounted } from 'vue';
import { useAuthStore } from '@/stores/auth';
import { useRouter, useRoute } from 'vue-router';
import { useAutoLogout } from '@/composables/useAutoLogout';

const auth = useAuthStore();
const router = useRouter();
const route = useRoute();

useAutoLogout();

onMounted(() => {
  // Verify token với BE khi app load
  if (auth.token) {
    auth.fetchMe().then(() => {
      if (!auth.isLoggedIn && route.meta.requiresAuth) {
        router.push({ name: 'login' });
      }
    });
  }
});
</script>

<template>
  <slot />
</template>
```

### `src/composables/useAutoLogout.js`

```javascript
import { watchEffect, onUnmounted } from 'vue';
import { useAuthStore } from '@/stores/auth';
import { useNotificationStore } from '@/stores/notifications';
import { useRouter } from 'vue-router';
import { getTokenTtl } from '@/utils/jwt';

export function useAutoLogout() {
  const auth = useAuthStore();
  const notify = useNotificationStore();
  const router = useRouter();
  let timeoutId;
  let warningId;

  function schedule() {
    clearTimeout(timeoutId);
    clearTimeout(warningId);

    if (!auth.token) return;

    const ttl = getTokenTtl(auth.token);
    if (ttl <= 0) {
      auth.logout();
      return;
    }

    // Cảnh báo 1 phút trước khi expired
    const warningMs = Math.max(0, ttl - 60_000);
    warningId = setTimeout(() => {
      notify.warning('Phiên đăng nhập sắp hết hạn (1 phút)', 0);
    }, warningMs);

    // Logout đúng lúc expired
    timeoutId = setTimeout(() => {
      auth.logout();
      notify.error('Phiên đăng nhập đã hết hạn');
      router.push({ name: 'login' });
    }, ttl);
  }

  watchEffect(schedule);
  onUnmounted(() => {
    clearTimeout(timeoutId);
    clearTimeout(warningId);
  });
}
```

### `src/App.vue`

```vue
<script setup>
import { storeToRefs } from 'pinia';
import { useAuthStore } from '@/stores/auth';
import { useRouter } from 'vue-router';
import AuthGuard from '@/components/AuthGuard.vue';
import NotificationContainer from '@/components/NotificationContainer.vue';

const authStore = useAuthStore();
const router = useRouter();
const { user, isLoggedIn, isAdmin } = storeToRefs(authStore);

function handleLogout() {
  authStore.logout();
  router.push('/');
}
</script>

<template>
  <AuthGuard>
    <header>
      <RouterLink to="/">🚀 VHEC</RouterLink>
      <nav>
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/posts">Posts</RouterLink>
        <RouterLink v-if="isAdmin" to="/admin">Admin</RouterLink>
      </nav>
      <div>
        <template v-if="isLoggedIn">
          <span>👤 {{ user.name }} ({{ user.role }})</span>
          <button @click="handleLogout">Logout</button>
        </template>
        <RouterLink v-else to="/login">Login</RouterLink>
      </div>
    </header>

    <main>
      <RouterView />
    </main>

    <NotificationContainer />
  </AuthGuard>
</template>

<style scoped>
header { display: flex; align-items: center; gap: 16px; padding: 12px 24px; background: #1f2937; color: white; }
header > a { color: white; text-decoration: none; font-weight: bold; }
nav { display: flex; gap: 8px; flex: 1; }
nav a { color: #d1d5db; text-decoration: none; padding: 4px 12px; border-radius: 4px; }
nav a.router-link-active { background: #2563eb; color: white; }
button { padding: 4px 12px; cursor: pointer; }
main { padding: 24px; max-width: 1000px; margin: 0 auto; }
</style>
```

Test full flow:
1. Vào `/posts` (protected) chưa login → redirect `/login?redirect=/posts`.
2. Login `admin@vhec.vn` / `admin123` → quay lại `/posts`.
3. Request `/api/posts` có Authorization header (xem Network).
4. F5 reload → vẫn login (token từ localStorage).
5. Token expired (vd: chỉnh BE 30s) → auto logout + notify.
6. Logout → user info biến mất ở header.

## Thực hành

### Bài 1 — Warm-up: Verify JWT structure (~10 phút)

Trong console:

```javascript
const token = 'eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMjMiLCJuYW1lIjoiQW4iLCJyb2xlIjoiYWRtaW4iLCJleHAiOjE3MzU1MDAwMDB9.signature';

// Decode header
JSON.parse(atob(token.split('.')[0]));   // { alg: 'HS256' }

// Decode payload
const payload = JSON.parse(atob(token.split('.')[1]));
console.log(payload);   // { sub, name, role, exp }

// Check expired
const isExpired = Date.now() >= payload.exp * 1000;
console.log('Expired?', isExpired);
```

### Bài 2 — Bài chính: Complete auth flow (~50 phút)

Xây flow đăng nhập đầy đủ:

1. .NET API với JWT (hoặc mock với MSW/json-server).
2. `useAuthStore` Pinia với persist user + token.
3. `LoginView` + form validation.
4. `axios interceptor` attach token + handle 401.
5. Route guards `requiresAuth` + `role`.
6. `useAutoLogout` composable.
7. Component `<UserBadge>` ở header (inject auth).

Test cases:
- Login đúng → redirect.
- Login sai → error hiện.
- F5 → vẫn login.
- Request protected endpoint không có token → 401 → logout + redirect.
- Token sắp expired → warning toast.
- Token expired → auto logout.

### Bài 3 — Thử thách: Refresh token (optional)

Implement refresh token flow:

1. BE trả 2 token khi login.
2. `auth.refreshAccessToken()` action.
3. Interceptor: khi 401 → refresh → retry original request.
4. Race condition: queue requests khi đang refresh.

Test: set access token TTL = 30s. Sử dụng app > 30s → token tự refresh, user không bị logout.

## Tự kiểm tra

- [ ] Tôi hiểu JWT structure (header.payload.signature).
- [ ] Tôi implement login flow với .NET API.
- [ ] Tôi attach token vào mỗi request qua interceptor.
- [ ] Tôi handle 401 với redirect login.
- [ ] Tôi decode JWT để check expired client-side.
- [ ] Tôi viết auto-logout khi token expired.
- [ ] Tôi tích hợp auth với route guards.

## Tham khảo

- JWT.io decoder: <https://jwt.io/>
- ASP.NET Core JWT: <https://learn.microsoft.com/aspnet/core/security/authentication/configure-jwt-bearer-authentication>
- OWASP JWT Best Practices: <https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html>
- Auth0 docs: <https://auth0.com/docs>

---

⬅ [Bài 2: Gọi .NET API](./02-goi-net-api-va-xu-ly-loi.md) &nbsp;|&nbsp; ➡ [Bài 4: Blog App — Phần 1 Setup](./04-project-blog-app-phan-1-setup.md)
