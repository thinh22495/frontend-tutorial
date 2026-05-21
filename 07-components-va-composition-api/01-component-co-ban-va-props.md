# Giai đoạn 7 - Bài 1: Component cơ bản và Props

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu khái niệm **component** — building block của Vue app.
- Tạo và đăng ký (import) component đúng cách.
- Sử dụng **`defineProps`** với cú pháp object và TypeScript-style.
- Hiểu các kiểu **prop validation**: type, required, default, validator.
- Tuân theo **one-way data flow** — không mutate prop trong con.
- Sử dụng `defineOptions`, `defineExpose`.
- Phân biệt **camelCase props (JS) ↔ kebab-case (template)**.
- So sánh với `[Parameter]` của Blazor.

## Lý thuyết

### 1. Component là gì?

**Component** = đơn vị tái sử dụng UI + logic + style. Mỗi `.vue` file = 1 component.

Vue app là cây component:

```
App.vue
├── AppHeader.vue
├── ProductList.vue
│   ├── ProductCard.vue
│   ├── ProductCard.vue
│   └── ProductCard.vue
└── AppFooter.vue
```

Lợi ích:
- **Reusability** — viết 1 lần, dùng nhiều nơi.
- **Encapsulation** — logic + style nội bộ, không leak ra ngoài.
- **Testability** — test 1 component dễ hơn test cả app.
- **Team work** — chia task component cho nhiều dev.

> **Liên tưởng**: Vue component ≈ Razor Component / Blazor Component.

### 2. Import và sử dụng component

```vue
<!-- App.vue -->
<script setup>
import UserCard from './components/UserCard.vue';
</script>

<template>
  <UserCard />
</template>
```

3 bước:
1. Tạo file `.vue` (đã học GĐ5).
2. **Import** trong cha.
3. Dùng như HTML tag với **PascalCase**.

Khác Vue 2, không cần `components: { UserCard }` — `<script setup>` tự register khi import.

### 3. Truyền data — `props`

Cha truyền data xuống con qua **props**:

```vue
<!-- App.vue (cha) -->
<UserCard name="Nguyễn An" age="25" />

<!-- UserCard.vue (con) -->
<script setup>
const props = defineProps(['name', 'age']);
console.log(props.name);   // 'Nguyễn An'
</script>

<template>
  <p>{{ name }} - {{ age }} tuổi</p>
</template>
```

> **Liên tưởng Blazor**: `defineProps` ≈ `[Parameter] public string Name { get; set; }`.

### 4. Cú pháp `defineProps`

#### Cú pháp 1: Array of strings (đơn giản nhất)

```vue
<script setup>
defineProps(['name', 'age', 'email']);
</script>
```

Không có validation. Chỉ dùng cho prototype nhanh.

#### Cú pháp 2: Object (chi tiết - RECOMMENDED)

```vue
<script setup>
defineProps({
  name: String,
  age: Number,
  isActive: Boolean,
  tags: Array,
  user: Object,
  createdAt: Date,
  callback: Function,
});
</script>
```

#### Cú pháp 3: Object với validation đầy đủ

```vue
<script setup>
defineProps({
  name: {
    type: String,
    required: true,
  },
  age: {
    type: Number,
    default: 0,
    validator: (value) => value >= 0 && value <= 120,
  },
  variant: {
    type: String,
    default: 'primary',
    validator: (value) => ['primary', 'secondary', 'danger'].includes(value),
  },
  tags: {
    type: Array,
    default: () => [],   // dùng factory cho object/array
  },
  user: {
    type: Object,
    default: () => ({ name: 'Anonymous' }),
  },
});
</script>
```

Lưu ý: **`default` cho object/array** phải là **factory function** (`() => ({})`), không phải object trực tiếp.

#### Cú pháp 4: TypeScript-style (cho project TS)

```vue
<script setup lang="ts">
interface Props {
  name: string;
  age?: number;          // optional
  tags?: string[];
}

const props = withDefaults(defineProps<Props>(), {
  age: 0,
  tags: () => [],
});
</script>
```

Khóa này dùng JS → dùng cú pháp 3.

### 5. Sử dụng props

#### Trong template (auto unwrap, không cần `props.`)

```vue
<template>
  <p>Tên: {{ name }}</p>     <!-- ✅ tự access props.name -->
  <p>Tuổi: {{ age }}</p>
</template>
```

#### Trong script — cần `props.xxx`

```vue
<script setup>
const props = defineProps({ name: String });

console.log(props.name);   // ✅
// console.log(name);      // ❌ undefined
</script>
```

#### Khi destructure (CẨN THẬN mất reactivity)

```vue
<script setup>
const { name } = defineProps({ name: String });
console.log(name);   // OK lần đầu

// ❌ Khi cha update prop → name vẫn giá trị cũ
</script>
```

Vue 3.5+ có **Reactive Props Destructure** stable — destructure giữ reactivity:

```javascript
const { name = 'Default' } = defineProps(['name']);
// Vue compile lại thành props.name khi cần
```

Nếu Vue chưa support hoặc bạn không chắc:

```javascript
import { toRefs } from 'vue';
const props = defineProps({ name: String });
const { name } = toRefs(props);   // mỗi cái là ref
console.log(name.value);
```

### 6. Bind props — `:`

Đã học bài 2 GĐ6, nhắc lại trong context component:

```vue
<script setup>
import { ref } from 'vue';
const userName = ref('An');
const userAge = ref(25);
</script>

<template>
  <!-- Static (string literal) -->
  <UserCard name="An" age="25" />     <!-- age là string "25"! -->

  <!-- Dynamic - bind từ reactive -->
  <UserCard :name="userName" :age="userAge" />     <!-- age là number -->

  <!-- Cùng tên biến và prop - shorthand v-bind (Vue 3.4+) -->
  <UserCard :name :age />
  <!-- Tương đương: <UserCard :name="name" :age="age" /> -->
</template>
```

**Cẩn thận**: `age="25"` (không có `:`) là string `"25"`. Validation `type: Number` sẽ fail. Luôn dùng `:age="25"` khi muốn number.

### 7. Boolean prop shorthand

```vue
<!-- Cả 2 đều set isActive = true -->
<Button isActive />
<Button :is-active="true" />

<!-- isActive = false: phải tường minh -->
<Button :is-active="false" />
```

Giống HTML `<input disabled>` — sự có mặt = true.

### 8. Bind tất cả props từ object

```vue
<script setup>
const user = {
  name: 'An',
  age: 25,
  email: 'an@vhec.vn',
};
</script>

<template>
  <UserCard v-bind="user" />
  <!-- Tương đương: <UserCard :name="user.name" :age="user.age" :email="user.email" /> -->
</template>
```

Tiện khi forward object lớn xuống component.

### 9. camelCase vs kebab-case

```vue
<!-- Trong template HTML, dùng kebab-case khi viết -->
<UserCard user-name="An" max-age="100" />

<!-- Trong script JS, dùng camelCase -->
<script setup>
defineProps({
  userName: String,   // ✅
  maxAge: Number,
});
</script>
```

HTML không phân biệt hoa thường → phải dùng kebab. JS phân biệt → dùng camel. Vue tự convert.

Trong `<template>` của `<script setup>`, **cả camelCase và kebab-case đều OK**:

```vue
<UserCard userName="An" />     <!-- OK -->
<UserCard user-name="An" />    <!-- OK -->
```

Nhưng quy ước **HTML kebab-case, JS camelCase** vẫn được Vue Style Guide khuyến nghị.

### 10. One-way data flow — Đừng mutate prop

```vue
<!-- ❌ TUYỆT ĐỐI KHÔNG -->
<script setup>
const props = defineProps({ count: Number });

function increment() {
  props.count++;   // ❌ Warning: Avoid mutating a prop directly
}
</script>
```

Lý do: data flow phải **đơn hướng** — cha → con. Nếu con đổi prop, cha không biết → bug khó debug.

**Cách đúng**:

#### Cách 1: emit event yêu cầu cha update (Bài 2)

```vue
<script setup>
const props = defineProps({ count: Number });
const emit = defineEmits(['update:count']);

function increment() {
  emit('update:count', props.count + 1);
}
</script>
```

#### Cách 2: dùng prop làm **initial value** cho state nội bộ

```vue
<script setup>
import { ref } from 'vue';
const props = defineProps({ initialCount: Number });
const count = ref(props.initialCount);
</script>
```

Lưu ý: nếu `initialCount` từ cha đổi sau, `count` không tự đổi. Phải `watch` thêm:

```vue
<script setup>
import { ref, watch } from 'vue';
const props = defineProps({ initialCount: Number });
const count = ref(props.initialCount);

watch(() => props.initialCount, (newVal) => {
  count.value = newVal;
});
</script>
```

#### Cách 3: computed từ prop

```vue
<script setup>
const props = defineProps({ price: Number, discount: Number });

const finalPrice = computed(() => props.price * (1 - props.discount));
</script>
```

### 11. `defineOptions` — Đặt option khác

```vue
<script setup>
defineOptions({
  name: 'UserCard',           // tên hiện trong DevTools
  inheritAttrs: false,         // không tự forward $attrs xuống root
});
</script>
```

`name` tự inferred từ filename, nhưng đặt rõ ràng tốt hơn cho debug.

### 12. `defineExpose` — Cho cha truy cập method/data của con (qua ref)

```vue
<!-- Modal.vue -->
<script setup>
import { ref } from 'vue';
const isOpen = ref(false);

function open() { isOpen.value = true; }
function close() { isOpen.value = false; }

defineExpose({ open, close });
</script>
```

```vue
<!-- App.vue -->
<script setup>
import { ref } from 'vue';
import Modal from './Modal.vue';

const modalRef = ref(null);

function showModal() {
  modalRef.value.open();   // gọi method của con
}
</script>

<template>
  <button @click="showModal">Mở modal</button>
  <Modal ref="modalRef" />
</template>
```

Pattern này phá vỡ one-way data flow → **dùng tiết kiệm**. Ưu tiên props/emit khi có thể.

## Mô tả & Giải thích

### Khi nào tách thành component?

**Tiêu chí**:

- **Tái sử dụng**: code lặp ≥ 2 nơi.
- **Cohesion**: nhóm logic + UI tách biệt được.
- **Size**: file `.vue` > 200-300 dòng → cân nhắc tách.
- **Independence**: phần này có thể test/dev riêng.

Đừng tách quá nhỏ — `<UserName>` chỉ để render `<span>{{ name }}</span>` là over-engineering.

### Pattern: Container + Presentational

```
ContainerComponent (smart)
├── Fetch data
├── Manage state
└── PresentationalComponent (dumb)
    ├── Nhận props
    ├── Emit event
    └── Render UI thuần
```

```vue
<!-- UserListContainer.vue (smart) -->
<script setup>
import { ref, onMounted } from 'vue';
import UserList from './UserList.vue';

const users = ref([]);
onMounted(async () => {
  users.value = await fetchUsers();
});

function handleDelete(id) {
  users.value = users.value.filter(u => u.id !== id);
}
</script>

<template>
  <UserList :users="users" @delete="handleDelete" />
</template>
```

```vue
<!-- UserList.vue (dumb) -->
<script setup>
defineProps({ users: Array });
const emit = defineEmits(['delete']);
</script>

<template>
  <ul>
    <li v-for="u in users" :key="u.id">
      {{ u.name }}
      <button @click="emit('delete', u.id)">×</button>
    </li>
  </ul>
</template>
```

Pattern này:
- `UserList` không quan tâm data từ đâu → reusable, dễ test.
- `UserListContainer` quản lý logic API → tách biệt concerns.

### Prop type validation — Tại sao quan trọng?

```vue
<script setup>
defineProps({
  age: { type: Number, required: true },
});
</script>

<!-- Khi cha dùng sai: -->
<!-- <UserCard /> -->                          → Warning: required prop missing
<!-- <UserCard age="25" /> -->                  → Warning: expected Number got String
<!-- <UserCard :age="-5" /> -->                 → OK nếu không validator
```

Dev mode: Vue log warning trong Console.
Prod mode: warning bị strip → không cảnh báo.

→ Validation là **document hợp đồng** prop. Đọc `defineProps` của 1 component = hiểu cách dùng nó.

### So sánh với Blazor

```razor
@* MyButton.razor *@
<button class="@CssClass" @onclick="HandleClick">@ChildContent</button>

@code {
    [Parameter, EditorRequired] public string Variant { get; set; }
    [Parameter] public bool Disabled { get; set; } = false;
    [Parameter] public RenderFragment ChildContent { get; set; }
    [Parameter] public EventCallback OnClick { get; set; }
}
```

```vue
<!-- MyButton.vue -->
<script setup>
defineProps({
  variant: { type: String, required: true },
  disabled: { type: Boolean, default: false },
});
const emit = defineEmits(['click']);
</script>

<template>
  <button :class="variant" :disabled="disabled" @click="emit('click')">
    <slot />
  </button>
</template>
```

Cùng concept:
- `[Parameter]` ↔ `defineProps`.
- `EditorRequired` ↔ `required: true`.
- `RenderFragment` ↔ `<slot>` (Bài 3).
- `EventCallback` ↔ `defineEmits` (Bài 2).

## Code mẫu

Tạo các component sau trong project `vue-tutorial`:

### `src/components/BaseBadge.vue`

```vue
<script setup>
defineProps({
  variant: {
    type: String,
    default: 'default',
    validator: (v) => ['default', 'success', 'warning', 'danger', 'info'].includes(v),
  },
  size: {
    type: String,
    default: 'md',
    validator: (s) => ['sm', 'md', 'lg'].includes(s),
  },
  rounded: { type: Boolean, default: false },
  label: { type: String, required: true },
});
</script>

<template>
  <span :class="['badge', `badge--${variant}`, `badge--${size}`, { 'badge--rounded': rounded }]">
    {{ label }}
  </span>
</template>

<style scoped>
.badge {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 4px;
  font-weight: 500;
}
.badge--rounded { border-radius: 999px; }

.badge--default { background: #e5e7eb; color: #1f2937; }
.badge--success { background: #d1fae5; color: #065f46; }
.badge--warning { background: #fef3c7; color: #92400e; }
.badge--danger  { background: #fee2e2; color: #991b1b; }
.badge--info    { background: #dbeafe; color: #1e40af; }

.badge--sm { font-size: 11px; padding: 1px 6px; }
.badge--md { font-size: 13px; }
.badge--lg { font-size: 15px; padding: 4px 12px; }
</style>
```

### `src/components/UserCard.vue`

```vue
<script setup>
defineProps({
  user: {
    type: Object,
    required: true,
  },
  showEmail: {
    type: Boolean,
    default: true,
  },
  variant: {
    type: String,
    default: 'normal',
    validator: (v) => ['normal', 'compact', 'detailed'].includes(v),
  },
});
</script>

<template>
  <article :class="['user-card', `user-card--${variant}`]">
    <img
      v-if="user.avatar"
      :src="user.avatar"
      :alt="user.name"
      class="avatar"
    />
    <div class="info">
      <h3 class="name">{{ user.name }}</h3>
      <p v-if="showEmail && user.email" class="email">{{ user.email }}</p>
      <p v-if="variant === 'detailed' && user.bio" class="bio">{{ user.bio }}</p>
    </div>
  </article>
</template>

<style scoped>
.user-card {
  display: flex; align-items: center; gap: 12px;
  padding: 12px; border: 1px solid #e5e7eb;
  border-radius: 8px; background: white;
}
.avatar { border-radius: 50%; object-fit: cover; }
.user-card--compact .avatar { width: 32px; height: 32px; }
.user-card--normal .avatar  { width: 48px; height: 48px; }
.user-card--detailed .avatar { width: 80px; height: 80px; }

.name { margin: 0 0 4px; }
.email { margin: 0; color: #6b7280; font-size: 14px; }
.bio { margin: 6px 0 0; color: #4b5563; font-size: 14px; }
</style>
```

### `src/App.vue` (demo)

```vue
<script setup>
import { ref } from 'vue';
import BaseBadge from './components/BaseBadge.vue';
import UserCard from './components/UserCard.vue';

const users = ref([
  {
    id: 1, name: 'Nguyễn An', email: 'an@vhec.vn', role: 'admin',
    avatar: 'https://i.pravatar.cc/100?img=1',
    bio: 'Backend developer 5+ năm kinh nghiệm.',
    status: 'active',
  },
  {
    id: 2, name: 'Trần Bình', email: 'binh@vhec.vn', role: 'user',
    avatar: 'https://i.pravatar.cc/100?img=2',
    bio: 'Frontend dev đang học Vue.',
    status: 'pending',
  },
  {
    id: 3, name: 'Lê Cường', email: 'cuong@vhec.vn', role: 'user',
    avatar: 'https://i.pravatar.cc/100?img=3',
    bio: '',
    status: 'inactive',
  },
]);

const variantMap = {
  active: 'success',
  pending: 'warning',
  inactive: 'danger',
};
</script>

<template>
  <main>
    <h1>Component Props Demo</h1>

    <h2>Badge variants</h2>
    <BaseBadge label="Default" />
    <BaseBadge label="Success" variant="success" />
    <BaseBadge label="Warning" variant="warning" size="lg" />
    <BaseBadge label="Danger" variant="danger" rounded />
    <BaseBadge label="Info" variant="info" size="sm" />

    <h2>User cards (variant prop)</h2>

    <h3>Compact</h3>
    <UserCard
      v-for="user in users"
      :key="user.id"
      :user="user"
      variant="compact"
      :show-email="false"
    />

    <h3>Normal (default)</h3>
    <UserCard
      v-for="user in users"
      :key="user.id"
      :user="user"
    />

    <h3>Detailed - với badge status</h3>
    <div v-for="user in users" :key="user.id" class="row">
      <UserCard :user="user" variant="detailed" />
      <BaseBadge
        :label="user.status"
        :variant="variantMap[user.status]"
        rounded
      />
    </div>
  </main>
</template>

<style scoped>
main {
  max-width: 700px;
  margin: 0 auto;
  padding: 24px;
  font-family: system-ui, sans-serif;
}
.row {
  display: flex; align-items: center; gap: 12px; margin: 8px 0;
}
</style>
```

Chạy `npm run dev`. Quan sát:
- 5 badge khác nhau hiển thị.
- 3 user cards ở 3 variant.
- Mỗi card có badge status tương ứng.

## Thực hành

### Bài 1 — Warm-up: PriceTag component (~15 phút)

Tạo `PriceTag.vue` nhận props:

```vue
<script setup>
defineProps({
  price: { type: Number, required: true },
  originalPrice: Number,
  currency: { type: String, default: 'đ' },
  size: {
    type: String,
    default: 'md',
    validator: (s) => ['sm', 'md', 'lg'].includes(s),
  },
});
</script>
```

Hiển thị:
- Giá hiện tại format vi-VN.
- Nếu có `originalPrice` và > price → hiển thị gạch ngang, nhỏ hơn.
- Tính % discount, hiển thị badge `-15%`.
- Size khác → font-size khác.

Dùng trong App.vue:

```vue
<PriceTag :price="1_250_000" />
<PriceTag :price="850_000" :original-price="1_000_000" size="lg" />
<PriceTag :price="500_000" :original-price="500_000" size="sm" />   <!-- 0% -->
```

### Bài 2 — Bài chính: Card components family (~40 phút)

Tách `App.vue` shopping cart (đã làm GĐ6) thành nhiều component.

Tạo:

#### `BaseButton.vue` (đã có từ GĐ5)

```vue
<script setup>
defineProps({
  variant: { type: String, default: 'primary' },
  size: { type: String, default: 'md' },
  block: Boolean,
  disabled: Boolean,
  loading: Boolean,
});
</script>

<template>
  <button
    :class="['btn', `btn--${variant}`, `btn--${size}`, { 'btn--block': block, 'btn--loading': loading }]"
    :disabled="disabled || loading"
  >
    <span v-if="loading" class="spinner"></span>
    <slot />
  </button>
</template>
```

#### `ProductCard.vue`

```vue
<script setup>
defineProps({
  product: {
    type: Object,
    required: true,
    validator: (p) => 'id' in p && 'name' in p && 'price' in p,
  },
});
</script>

<template>
  <article class="product">
    <img :src="product.image" :alt="product.name" />
    <h3>{{ product.name }}</h3>
    <p class="price">{{ product.price.toLocaleString('vi-VN') }}đ</p>
    <p :class="['stock', stockClass]">
      {{ stockText }}
    </p>
  </article>
</template>
```

**Yêu cầu**: thêm các computed cho stockClass và stockText (xem GĐ6 Bài 4). Style đẹp.

#### `PriceTag.vue` từ Bài 1 — reuse.

#### `App.vue` lắp ghép

Render 6-8 sản phẩm:

```vue
<div class="grid">
  <ProductCard v-for="p in products" :key="p.id" :product="p" />
</div>
```

### Bài 3 — Thử thách: Prop polymorphism (optional)

Tạo `IconButton.vue` chấp nhận **prop `icon` linh hoạt**:

- String: tên icon (vd: "save", "delete").
- Function: render function trả về SVG.
- Component: 1 Vue component.

Sử dụng `defineExpose` để cha có thể `iconBtnRef.value.focus()`.

## Tự kiểm tra

- [ ] Tôi tạo và import component thoải mái với `<script setup>`.
- [ ] Tôi định nghĩa props với object syntax + validation.
- [ ] Tôi luôn dùng `default: () => [/* */]` cho array/object prop.
- [ ] Tôi không mutate prop trong con.
- [ ] Tôi biết `:prop-name="value"` bind dynamic vs `prop-name="value"` static string.
- [ ] Tôi nhớ camelCase trong JS, kebab-case OK trong HTML.
- [ ] Tôi dùng `defineExpose` khi (hiếm) cần cha access con.

## Tham khảo

- Component basics: <https://vuejs.org/guide/essentials/component-basics.html>
- Props: <https://vuejs.org/guide/components/props.html>
- defineProps: <https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits>

---

⬅ [Giai đoạn 6 - Bài 7: Lifecycle](../06-vue-core-template-va-reactivity/07-lifecycle-hooks.md) &nbsp;|&nbsp; ➡ [Bài 2: Emit event từ con lên cha](./02-emit-event-tu-con-len-cha.md)
