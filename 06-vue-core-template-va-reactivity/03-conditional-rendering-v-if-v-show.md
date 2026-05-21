# Giai đoạn 6 - Bài 3: Conditional rendering — v-if, v-else, v-show

## Mục tiêu

Sau bài này bạn sẽ:

- Sử dụng **`v-if`** / **`v-else-if`** / **`v-else`** để render có điều kiện.
- Phân biệt **`v-if`** vs **`v-show`** — khi nào dùng cái nào.
- Sử dụng **`<template v-if>`** để gom nhiều element.
- Hiểu **lazy mount** — `v-if="false"` không render component nặng.
- Kết hợp `v-if` với `v-else` cho UI loading/error/data.
- Biết các anti-patterns thường gặp.

## Lý thuyết

### 1. `v-if` — Render hoặc không

```vue
<script setup>
import { ref } from 'vue';
const isLoggedIn = ref(false);
</script>

<template>
  <div v-if="isLoggedIn">
    Chào mừng trở lại!
  </div>
</template>
```

Khi `isLoggedIn === false`, element **không tồn tại trong DOM** — như chưa hề có.

### 2. `v-else` và `v-else-if`

```vue
<template>
  <div v-if="status === 'loading'">⏳ Đang tải...</div>
  <div v-else-if="status === 'error'">❌ Có lỗi xảy ra</div>
  <div v-else-if="status === 'empty'">📭 Không có data</div>
  <div v-else>✅ {{ data }}</div>
</template>
```

Hoạt động giống if-else if-else trong C#. Element `v-else` phải **đi liền** sau `v-if` hoặc `v-else-if` — không được chen element khác giữa.

### 3. `<template v-if>` — Group nhiều element

`v-if` đặt trên element thật. Nếu muốn áp cho **nhiều element** mà không tạo wrapper:

```vue
<template>
  <template v-if="isAdmin">
    <h2>Admin panel</h2>
    <p>Bạn có quyền admin</p>
    <button>Settings</button>
  </template>
</template>
```

`<template>` ở đây là **container ảo** — không xuất hiện trong DOM, chỉ giúp nhóm element.

Khác với `<template>` ngoài cùng của SFC (block root) — Vue parse được ngữ cảnh.

### 4. `v-show` — Toggle visibility bằng CSS `display: none`

```vue
<template>
  <div v-show="isVisible">Nội dung</div>
</template>
```

Sau khi render:
- `isVisible === true`: `<div>` xuất hiện bình thường.
- `isVisible === false`: `<div style="display: none">` — **vẫn trong DOM**, chỉ ẩn.

### 5. `v-if` vs `v-show`

| | `v-if` | `v-show` |
|---|---|---|
| Có trong DOM khi false? | ❌ Không có | ✅ Có (display:none) |
| Khởi tạo lại component khi true? | ✅ Có | ❌ Không (chỉ ẩn) |
| Cost khi toggle | Cao hơn (mount/unmount) | Thấp hơn (chỉ CSS) |
| Cost khởi tạo | Lazy (chỉ khi true lần đầu) | Eager (luôn render) |
| Hỗ trợ `v-else` | ✅ | ❌ |
| Hỗ trợ `<template>` | ✅ | ❌ (vì `<template>` không có DOM) |

**Quy tắc thực tế**:

- **Dùng `v-show`** khi: toggle rất thường xuyên (vd: dropdown open/close, tab switching).
- **Dùng `v-if`** khi: hiếm toggle, component nặng, hoặc cần lazy init.

Ví dụ:

```vue
<!-- Tab content - toggle nhiều → v-show -->
<div v-show="activeTab === 'profile'">Profile</div>
<div v-show="activeTab === 'orders'">Orders</div>

<!-- Admin panel - hiếm khi user là admin → v-if -->
<AdminPanel v-if="user.isAdmin" />

<!-- Modal - bật/tắt ít → v-if (đỡ tốn DOM khi đóng) -->
<Modal v-if="showModal" />
```

### 6. Pattern: Loading / Error / Empty / Data

```vue
<script setup>
import { ref, onMounted } from 'vue';

const status = ref('loading');   // 'loading' | 'error' | 'empty' | 'success'
const data = ref([]);
const error = ref('');

onMounted(async () => {
  try {
    const res = await fetch('/api/items');
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const items = await res.json();
    if (items.length === 0) {
      status.value = 'empty';
    } else {
      data.value = items;
      status.value = 'success';
    }
  } catch (e) {
    error.value = e.message;
    status.value = 'error';
  }
});
</script>

<template>
  <div v-if="status === 'loading'" class="state state--loading">
    ⏳ Đang tải...
  </div>

  <div v-else-if="status === 'error'" class="state state--error">
    ❌ {{ error }}
    <button @click="retry">Thử lại</button>
  </div>

  <div v-else-if="status === 'empty'" class="state state--empty">
    📭 Không có dữ liệu
  </div>

  <ul v-else class="data">
    <li v-for="item in data" :key="item.id">{{ item.name }}</li>
  </ul>
</template>
```

Đây là pattern **đứng nhì phổ biến** (sau v-for) — bạn dùng nó hàng ngày khi gọi API.

### 7. Pattern: Toggle button

```vue
<script setup>
import { ref } from 'vue';
const isOpen = ref(false);
</script>

<template>
  <button @click="isOpen = !isOpen">
    {{ isOpen ? 'Đóng' : 'Mở' }} chi tiết
  </button>

  <div v-show="isOpen" class="details">
    <h3>Chi tiết</h3>
    <p>Nội dung mở rộng...</p>
  </div>
</template>
```

Toggle thường xuyên → `v-show` (ít flicker hơn).

### 8. Pattern: Login state

```vue
<template>
  <header>
    <!-- Khi đã đăng nhập -->
    <div v-if="user" class="user-info">
      <img :src="user.avatar" />
      <span>{{ user.name }}</span>
      <button @click="logout">Logout</button>
    </div>

    <!-- Khi chưa đăng nhập -->
    <div v-else>
      <button @click="showLogin = true">Login</button>
      <button @click="showSignup = true">Sign up</button>
    </div>
  </header>
</template>
```

### 9. Anti-pattern thường gặp

#### ❌ `v-if` với `v-for` cùng element

```vue
<!-- Vue cảnh báo, deprecated -->
<li v-for="user in users" v-if="user.active">
  {{ user.name }}
</li>
```

Cách đúng:

```vue
<!-- Cách 1: filter trước -->
<script setup>
const activeUsers = computed(() => users.value.filter(u => u.active));
</script>

<template>
  <li v-for="user in activeUsers" :key="user.id">{{ user.name }}</li>
</template>

<!-- Cách 2: dùng <template> để chứa v-for -->
<template v-for="user in users" :key="user.id">
  <li v-if="user.active">{{ user.name }}</li>
</template>
```

Cách 1 tốt hơn (rõ ràng).

#### ❌ Reset state với v-if

```vue
<!-- Khi switch user, form vẫn giữ data cũ -->
<UserForm :user="selectedUser" />
```

Cách fix: dùng `key` để Vue tạo instance mới:

```vue
<UserForm :user="selectedUser" :key="selectedUser.id" />
```

Khi `key` đổi, Vue **destroy + create** component → reset state.

#### ❌ Dùng `v-show` cho component có lifecycle quan trọng

```vue
<!-- Không tốt - VideoPlayer luôn mount, autoplay luôn chạy -->
<VideoPlayer v-show="isVisible" />

<!-- Tốt - chỉ mount khi cần -->
<VideoPlayer v-if="isVisible" />
```

## Mô tả & Giải thích

### Trick: Force re-render component với `:key`

```vue
<template>
  <button @click="counter++">Reset form</button>
  <UserForm :key="counter" />
</template>
```

Mỗi lần `counter` đổi, Vue thấy `key` đổi → unmount + mount lại UserForm → state reset.

Cực hữu ích cho:
- Reset form sau submit.
- Switch chế độ edit/create.
- Tab content giữ state riêng từng tab.

### `<template>` 3 cách dùng — Đừng nhầm

```vue
<template>                          <!-- 1. Root template của SFC -->
  <template v-if="cond">            <!-- 2. Group v-if -->
    <div>...</div>
  </template>

  <template v-for="item in list">   <!-- 3. Group v-for -->
    <li :key="item.id">...</li>
  </template>
</template>
```

3 cái khác nhau:
- (1): block của SFC.
- (2), (3): wrapper ảo trong template.

### So sánh với Blazor

```razor
@* Blazor *@
@if (status == "loading")
{
    <p>⏳ Loading...</p>
}
else if (status == "error")
{
    <p>❌ Error</p>
}
else
{
    @foreach (var item in data) { <p>@item</p> }
}
```

```vue
<!-- Vue -->
<p v-if="status === 'loading'">⏳ Loading...</p>
<p v-else-if="status === 'error'">❌ Error</p>
<p v-else v-for="item in data" :key="item.id">{{ item }}</p>
```

Cùng concept, syntax khác.

### Performance: Bao giờ dùng `v-if` cho component lớn?

```vue
<!-- Component nặng (load chart, video, big table) -->
<HeavyDashboard v-if="showDashboard" />

<!-- Khi showDashboard = false, HeavyDashboard không tồn tại
     → Không tốn JS, DOM, memory -->
```

Đây là **lazy mount** thủ công. Đặc biệt quan trọng cho tab/section "ít dùng".

## Code mẫu

Tạo `src/components/ConditionalDemo.vue`:

```vue
<script setup>
import { ref } from 'vue';

// 1. Toggle login
const isLoggedIn = ref(false);

// 2. Status với nhiều state
const status = ref('idle');  // 'idle' | 'loading' | 'success' | 'error' | 'empty'
const items = ref([]);

function simulate(targetStatus) {
  status.value = 'loading';
  setTimeout(() => {
    status.value = targetStatus;
    if (targetStatus === 'success') {
      items.value = ['Item 1', 'Item 2', 'Item 3'];
    } else if (targetStatus === 'empty') {
      items.value = [];
    }
  }, 1000);
}

// 3. Tab system
const activeTab = ref('profile');

// 4. Show/hide details (v-show)
const showDetails = ref(false);

// 5. Form key (force re-render)
const formKey = ref(0);
const formData = ref({ name: '', email: '' });

function resetForm() {
  formKey.value++;
  formData.value = { name: '', email: '' };
}
</script>

<template>
  <section>
    <h2>1. v-if với boolean</h2>
    <button @click="isLoggedIn = !isLoggedIn">
      Toggle login ({{ isLoggedIn ? 'logged in' : 'logged out' }})
    </button>
    <div v-if="isLoggedIn" class="alert alert--success">
      ✅ Bạn đã đăng nhập. Chào mừng!
    </div>
    <div v-else class="alert alert--info">
      🔒 Vui lòng đăng nhập để tiếp tục.
    </div>
  </section>

  <section>
    <h2>2. v-if / v-else-if / v-else (status pattern)</h2>
    <div class="btn-group">
      <button @click="simulate('success')">Test success</button>
      <button @click="simulate('error')">Test error</button>
      <button @click="simulate('empty')">Test empty</button>
      <button @click="status = 'idle'">Reset</button>
    </div>

    <div v-if="status === 'idle'" class="state">⚪ Nhấn 1 button để test</div>
    <div v-else-if="status === 'loading'" class="state state--loading">⏳ Đang tải...</div>
    <div v-else-if="status === 'error'" class="state state--error">❌ Có lỗi xảy ra</div>
    <div v-else-if="status === 'empty'" class="state state--empty">📭 Chưa có dữ liệu</div>
    <ul v-else class="state state--success">
      <li v-for="item in items" :key="item">{{ item }}</li>
    </ul>
  </section>

  <section>
    <h2>3. Tab system (v-show cho UX mượt)</h2>
    <div class="tabs">
      <button
        v-for="tab in ['profile', 'orders', 'settings']"
        :key="tab"
        :class="['tab', { active: activeTab === tab }]"
        @click="activeTab = tab"
      >
        {{ tab }}
      </button>
    </div>
    <div v-show="activeTab === 'profile'" class="tab-content">
      <h3>Profile</h3>
      <p>Thông tin user...</p>
    </div>
    <div v-show="activeTab === 'orders'" class="tab-content">
      <h3>Orders</h3>
      <p>Danh sách đơn...</p>
    </div>
    <div v-show="activeTab === 'settings'" class="tab-content">
      <h3>Settings</h3>
      <p>Cài đặt...</p>
    </div>
  </section>

  <section>
    <h2>4. v-show toggle</h2>
    <button @click="showDetails = !showDetails">
      {{ showDetails ? 'Ẩn' : 'Hiện' }} chi tiết
    </button>
    <div v-show="showDetails" class="details">
      <p>Đây là chi tiết. Sử dụng v-show vì có thể toggle nhiều lần.</p>
      <p><small>(Element vẫn ở trong DOM, chỉ display:none khi ẩn.)</small></p>
    </div>
  </section>

  <section>
    <h2>5. Force re-render với :key</h2>
    <button @click="resetForm">🔄 Reset form (force re-mount)</button>

    <form :key="formKey">
      <input
        v-model="formData.name"
        placeholder="Tên..."
      />
      <input
        v-model="formData.email"
        placeholder="Email..."
      />
    </form>
    <p>Form key: {{ formKey }}</p>
    <p><small>Sau reset, form được unmount + remount → state mới.</small></p>
  </section>

  <section>
    <h2>6. &lt;template v-if&gt; - nhóm nhiều element</h2>
    <button @click="isLoggedIn = !isLoggedIn">Toggle</button>
    <template v-if="isLoggedIn">
      <h3>Admin Panel</h3>
      <p>Bạn có quyền truy cập:</p>
      <ul>
        <li>Manage users</li>
        <li>View analytics</li>
        <li>Edit settings</li>
      </ul>
    </template>
  </section>
</template>

<style scoped>
section {
  background: #f9fafb; border: 1px solid #e5e7eb;
  border-radius: 8px; padding: 12px 16px; margin: 8px 0;
}
h2 { color: #2563eb; margin: 0 0 12px; font-size: 1rem; }
button { padding: 6px 12px; margin: 4px; cursor: pointer; }
.btn-group { display: flex; gap: 4px; margin: 8px 0; }

.alert { padding: 10px; border-radius: 4px; margin: 8px 0; }
.alert--success { background: #d1fae5; color: #065f46; }
.alert--info { background: #dbeafe; color: #1e40af; }

.state { padding: 12px; border-radius: 4px; }
.state--loading { background: #fef3c7; }
.state--error { background: #fee2e2; color: #991b1b; }
.state--empty { background: #f3f4f6; color: #6b7280; }
.state--success { background: #d1fae5; list-style: none; padding: 12px; }
.state--success li { padding: 4px 0; }

.tabs { display: flex; gap: 4px; margin-bottom: 8px; border-bottom: 2px solid #e5e7eb; }
.tab {
  padding: 8px 16px; background: none; border: none;
  border-bottom: 2px solid transparent; cursor: pointer;
  margin: 0; margin-bottom: -2px;
}
.tab.active { border-color: #2563eb; color: #2563eb; font-weight: bold; }
.tab-content { padding: 12px; background: white; border-radius: 4px; }

.details { background: white; padding: 12px; border-radius: 4px; margin-top: 8px; }

form { display: flex; gap: 8px; }
input { padding: 6px 10px; border: 1px solid #ccc; border-radius: 4px; }
</style>
```

Thử trong project. Quan sát:

- Click "Toggle login" → div xanh/xám chuyển.
- Click "Test loading/success/error/empty" → state pattern.
- Click tab → đổi nội dung mà mounting state giữ nguyên.
- Reset form → input clear nhờ key đổi.

## Thực hành

### Bài 1 — Warm-up: Toggle dark mode (~10 phút)

```vue
<script setup>
import { ref } from 'vue';
const isDark = ref(false);
</script>

<template>
  <div :class="{ dark: isDark }" class="container">
    <button @click="isDark = !isDark">
      {{ isDark ? '☀️' : '🌙' }}
    </button>
    <h1>Dark mode toggle</h1>

    <p v-if="isDark">Nền tối, chữ sáng.</p>
    <p v-else>Nền sáng, chữ tối.</p>
  </div>
</template>

<style scoped>
.container { padding: 24px; background: white; color: #1f2937; transition: 0.3s; }
.container.dark { background: #1f2937; color: white; }
</style>
```

Click button → đổi theme. Try thêm:
- Thêm `<style scoped>` cho `.dark a`, `.dark input`, etc.
- Sửa thành "Auto" theo system: `window.matchMedia('(prefers-color-scheme: dark)')`.

### Bài 2 — Bài chính: Wizard 3 bước (~30 phút)

Tạo `RegistrationWizard.vue` — form đăng ký 3 bước:

```vue
<script setup>
import { ref, computed } from 'vue';

const step = ref(1);

const form = ref({
  // Step 1: Account
  email: '',
  password: '',
  confirmPassword: '',

  // Step 2: Profile
  fullName: '',
  phone: '',
  birthYear: '',

  // Step 3: Preferences
  newsletter: false,
  notifications: true,
});

const isStep1Valid = computed(() =>
  form.value.email &&
  form.value.password &&
  form.value.password === form.value.confirmPassword
);

const isStep2Valid = computed(() =>
  form.value.fullName && form.value.phone
);

function next() {
  if (step.value < 3) step.value++;
}

function back() {
  if (step.value > 1) step.value--;
}

function submit() {
  alert('Đăng ký xong:\n' + JSON.stringify(form.value, null, 2));
}
</script>

<template>
  <!-- TODO: viết template -->
</template>
```

**Yêu cầu template**:

1. **Progress indicator** ở trên cùng:
   - 3 chấm với số 1, 2, 3.
   - Chấm hiện tại highlight.

2. **Step 1 — Account** (`v-if="step === 1"`):
   - Email input
   - Password input
   - Confirm password input
   - Hiện error "Mật khẩu không khớp" nếu password ≠ confirmPassword.
   - Button "Tiếp" disabled nếu `!isStep1Valid`.

3. **Step 2 — Profile** (`v-if="step === 2"`):
   - Full name
   - Phone
   - Birth year (select 1950-2010)
   - Button "Quay lại" và "Tiếp" (disabled khi `!isStep2Valid`).

4. **Step 3 — Preferences** (`v-if="step === 3"`):
   - Checkbox newsletter
   - Checkbox notifications
   - Tóm tắt: hiện preview các giá trị từ step 1+2.
   - Button "Quay lại" và "Hoàn tất" (gọi `submit`).

5. Dùng `<template v-if>` nếu cần group nhiều element của 1 step.

### Bài 3 — Thử thách: Compose nhiều state hiển thị (optional)

Mở rộng Bài 1:

- Thay vì chỉ light/dark, có **5 theme**: default, dark, sepia, pink, mint.
- Dropdown chọn theme.
- Mỗi theme có set CSS variables khác nhau.
- "Auto" mode → theo system preference.

## Tự kiểm tra

- [ ] Tôi phân biệt được `v-if` (unmount) và `v-show` (display:none).
- [ ] Tôi biết khi nào dùng `v-if` vs `v-show`.
- [ ] Tôi viết được pattern Loading/Error/Empty/Success.
- [ ] Tôi dùng `<template v-if>` để gom nhiều element.
- [ ] Tôi không kết hợp `v-if` + `v-for` cùng element.
- [ ] Tôi biết trick `:key` để force re-render.

## Tham khảo

- v-if / v-show: <https://vuejs.org/guide/essentials/conditional.html>
- v-if với v-for: <https://vuejs.org/guide/essentials/list.html#v-for-with-v-if>
- Re-render with key: <https://vuejs.org/api/built-in-special-attributes.html#key>

---

⬅ [Bài 2: Directives](./02-directives-v-bind-v-on-v-model.md) &nbsp;|&nbsp; ➡ [Bài 4: List rendering v-for](./04-list-rendering-v-for.md)
