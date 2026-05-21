# Giai đoạn 6 - Bài 2: Directives — v-bind, v-on, v-model

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **directive** là gì trong Vue.
- Sử dụng **`v-bind`** (shortcut `:`) để bind attribute động.
- Sử dụng **`v-on`** (shortcut `@`) để đăng ký event.
- Sử dụng **modifier** của event: `.prevent`, `.stop`, `.once`, `.self`, key modifier.
- Sử dụng **`v-model`** để 2-way binding form input — viết form ngắn gọn cực kỳ.
- Bind **class** và **style** động.
- Hiểu sự khác biệt `v-bind` 1 chiều và `v-model` 2 chiều.

## Lý thuyết

### 1. Directive là gì?

**Directive** = thuộc tính HTML đặc biệt bắt đầu bằng `v-`, do Vue xử lý:

```vue
<template>
  <p v-if="visible">Hello</p>          <!-- v-if -->
  <button v-on:click="handler">OK</button>  <!-- v-on -->
  <img v-bind:src="url" />              <!-- v-bind -->
  <input v-model="value" />             <!-- v-model -->
</template>
```

Đa số directive có **argument** (sau dấu `:`) và **modifier** (sau dấu `.`):

```
v-on:click.prevent.stop="handler"
│   │     │       │
│   │     │       └─ modifier 2: stop
│   │     └─ modifier 1: prevent
│   └─ argument: click event
└─ directive
```

### 2. `v-bind` — Bind attribute động

Đã thấy ở Bài 1. Cú pháp đầy đủ và shortcut:

```vue
<template>
  <a v-bind:href="url">Link</a>     <!-- đầy đủ -->
  <a :href="url">Link</a>            <!-- shortcut (PHỔ BIẾN) -->

  <!-- Nhiều attribute -->
  <img :src="imgUrl" :alt="title" :width="200" />

  <!-- Boolean attribute - true thì có, false/null/undefined thì xóa -->
  <button :disabled="isLoading">Submit</button>
  <input :readonly="isLocked" />

  <!-- Expression bất kỳ -->
  <a :href="`/users/${user.id}`">{{ user.name }}</a>
  <div :title="`Tạo ${formatDate(createdAt)}`">...</div>
</template>
```

#### Bind nhiều attribute cùng lúc

```vue
<script setup>
const attrs = ref({
  id: 'btn-1',
  class: 'primary',
  'data-action': 'save',
});
</script>

<template>
  <!-- Spread object thành attribute -->
  <button v-bind="attrs">Click</button>
  <!-- Tương đương: <button id="btn-1" class="primary" data-action="save"> -->
</template>
```

Hữu ích khi forward props từ component cha xuống wrapper element.

#### Dynamic argument

```vue
<script setup>
const attrName = ref('href');
</script>

<template>
  <a :[attrName]="url">Link</a>
  <!-- = <a :href="url"> -->
</template>
```

Ít dùng. Để biết.

### 3. Bind class — Đặc biệt mạnh

#### Cách 1: object syntax

```vue
<script setup>
const isActive = ref(true);
const hasError = ref(false);
</script>

<template>
  <!-- Mỗi key là class, value là boolean -->
  <div :class="{ active: isActive, error: hasError }">
    Class tự thêm/bớt theo state
  </div>
  <!-- Render: <div class="active"> -->
</template>
```

Có thể kết hợp với static class:

```vue
<div class="card" :class="{ active: isActive }">
  <!-- Render: <div class="card active"> -->
</div>
```

#### Cách 2: array syntax

```vue
<script setup>
const activeClass = ref('active');
const errorClass = ref('text-red');
</script>

<template>
  <div :class="[activeClass, errorClass]">...</div>
  <!-- <div class="active text-red"> -->

  <!-- Conditional trong array -->
  <div :class="['btn', isActive && 'active', size === 'lg' ? 'btn-lg' : 'btn-md']">
    ...
  </div>
</template>
```

#### Cách 3: kết hợp

```vue
<div :class="['btn', { active: isActive, disabled: isLoading }]">
```

#### Pattern thực tế: variant button

```vue
<script setup>
defineProps({ variant: String, size: String });
</script>

<template>
  <button :class="[
    'btn',
    `btn--${variant}`,
    `btn--${size}`,
  ]">
    <slot />
  </button>
</template>

<!-- Sử dụng: -->
<!-- <Button variant="primary" size="lg" /> -->
<!-- → <button class="btn btn--primary btn--lg"> -->
```

### 4. Bind style

#### Object syntax (CSS property → value)

```vue
<script setup>
const color = ref('red');
const fontSize = ref(20);
</script>

<template>
  <p :style="{ color: color, fontSize: fontSize + 'px' }">Hello</p>
  <!-- camelCase trong JS, kebab-case sẽ là 'font-size' nếu dùng quote -->
</template>
```

Auto-prefix browser quirks (vd: `transform`).

#### Array syntax

```vue
<template>
  <p :style="[baseStyle, overrideStyle]">...</p>
</template>
```

#### Khi nào dùng `:style` vs `:class`?

- **`:class`** — gần như luôn dùng. Style đặt trong CSS.
- **`:style`** — chỉ khi giá trị **dynamic từ data** (vd: progress bar `width: ${percent}%`).

```vue
<!-- ✅ Progress bar - cần inline -->
<div class="progress">
  <div class="bar" :style="{ width: `${percent}%` }"></div>
</div>

<!-- ❌ Không cần inline - tách CSS -->
<p :style="{ color: 'red' }">Bad</p>
<!-- Tốt hơn: <p class="error">Bad</p> -->
```

### 5. `v-on` — Đăng ký event

Cú pháp đầy đủ và shortcut:

```vue
<template>
  <button v-on:click="handler">Click</button>     <!-- đầy đủ -->
  <button @click="handler">Click</button>          <!-- shortcut (PHỔ BIẾN) -->
</template>
```

3 dạng handler:

```vue
<script setup>
import { ref } from 'vue';
const count = ref(0);

function greet() {
  alert('Hello!');
}

function increment(amount) {
  count.value += amount;
}
</script>

<template>
  <!-- 1. Tên method -->
  <button @click="greet">Greet</button>

  <!-- 2. Inline expression -->
  <button @click="count++">+1</button>

  <!-- 3. Inline arrow function -->
  <button @click="() => increment(5)">+5</button>

  <!-- 4. Truyền argument cụ thể -->
  <button @click="increment(10)">+10</button>
</template>
```

#### Truy cập event object

Khi handler là **method name**, Vue tự truyền `event` làm argument:

```vue
<script setup>
function handleClick(event) {
  console.log(event.target);  // element bị click
}
</script>

<template>
  <button @click="handleClick">Click</button>
</template>
```

Khi dùng **inline với arg**, cần `$event` tường minh:

```vue
<button @click="increment($event, 5)">+5</button>

<script setup>
function increment(event, amount) {
  console.log(event);
  count.value += amount;
}
</script>
```

### 6. Event modifiers

Thay vì viết `event.preventDefault()` trong code, Vue cho phép modifier:

```vue
<!-- .prevent = event.preventDefault() -->
<form @submit.prevent="onSubmit">...</form>

<!-- .stop = event.stopPropagation() -->
<button @click.stop="onClick">Click</button>

<!-- .once = chỉ chạy 1 lần -->
<button @click.once="onClick">Click once</button>

<!-- .self = chỉ chạy khi event.target === currentTarget -->
<div @click.self="onContainerClick">
  <button>Click button không trigger container</button>
</div>

<!-- .capture = capture phase thay vì bubble -->
<div @click.capture="onCapture">...</div>

<!-- .passive = optimize scroll performance -->
<div @scroll.passive="onScroll">...</div>

<!-- Chain modifier -->
<a @click.prevent.stop="onClick">Link</a>
```

Modifier rất tiện — giữ code logic sạch.

### 7. Key modifiers

```vue
<!-- Chỉ chạy khi nhấn Enter -->
<input @keyup.enter="onSubmit" />

<!-- Specific keys -->
<input @keyup.esc="onCancel" />
<input @keyup.space="onSpace" />
<input @keyup.tab="onTab" />
<input @keyup.delete="onDelete" />
<input @keyup.up="onArrowUp" />
<input @keyup.down="onArrowDown" />

<!-- System modifier -->
<input @keydown.ctrl.s="onSave" />            <!-- Ctrl+S -->
<input @keydown.shift.enter="onShiftEnter" /> <!-- Shift+Enter -->
<input @keydown.meta.k="onCommandK" />        <!-- Cmd+K / Win+K -->

<!-- Mouse modifier -->
<button @click.left="onLeftClick">...</button>
<button @click.right="onRightClick">...</button>
<button @click.middle="onMiddleClick">...</button>
```

Đối với key tùy ý:

```vue
<input @keyup.page-down="onPageDown" />
<!-- Vue chuyển 'page-down' → key 'PageDown' -->
```

### 8. `v-model` — Two-way binding (CỰC QUAN TRỌNG cho form)

`v-model` = `:value` + `@input` cho text input:

```vue
<script setup>
import { ref } from 'vue';
const message = ref('');
</script>

<template>
  <!-- Không có v-model - phải tự handle 2 chiều -->
  <input :value="message" @input="message = $event.target.value" />

  <!-- Có v-model - GỌN -->
  <input v-model="message" />

  <p>You typed: {{ message }}</p>
</template>
```

Đó là lý do `v-model` được dùng rất phổ biến.

#### Với các input type khác

```vue
<script setup>
import { ref } from 'vue';
const text = ref('');
const checked = ref(false);
const selected = ref('hcm');
const hobbies = ref([]);
const radio = ref('male');
const description = ref('');
</script>

<template>
  <!-- text, email, password, tel, ... -->
  <input v-model="text" />

  <!-- textarea -->
  <textarea v-model="description"></textarea>

  <!-- checkbox đơn -->
  <input type="checkbox" v-model="checked" />
  <p>{{ checked }}</p>   <!-- true/false -->

  <!-- multiple checkbox - array -->
  <label><input type="checkbox" v-model="hobbies" value="reading" /> Đọc</label>
  <label><input type="checkbox" v-model="hobbies" value="coding" /> Code</label>
  <p>{{ hobbies }}</p>   <!-- ['reading', 'coding'] -->

  <!-- radio - 1 trong nhóm -->
  <label><input type="radio" v-model="radio" value="male" /> Nam</label>
  <label><input type="radio" v-model="radio" value="female" /> Nữ</label>

  <!-- select -->
  <select v-model="selected">
    <option value="hn">Hà Nội</option>
    <option value="hcm">TP HCM</option>
    <option value="dn">Đà Nẵng</option>
  </select>
</template>
```

#### `v-model` modifier

```vue
<!-- .lazy = sync khi blur thay vì mỗi keystroke -->
<input v-model.lazy="message" />

<!-- .number = tự cast sang Number -->
<input type="number" v-model.number="age" />

<!-- .trim = tự trim() -->
<input v-model.trim="username" />

<!-- Chain -->
<input v-model.trim.lazy="email" />
```

#### v-model với component (sẽ học GĐ7)

```vue
<MyInput v-model="value" />
<!-- Tự động bind :modelValue và @update:modelValue -->
```

### 9. Tổng kết shortcuts

| Đầy đủ | Shortcut |
|---|---|
| `v-bind:href="url"` | `:href="url"` |
| `v-on:click="handler"` | `@click="handler"` |
| `v-on:click.prevent="..."` | `@click.prevent="..."` |
| `v-model` không có shortcut | — |

**Quy ước**: luôn dùng shortcut trừ khi không thể (rare cases).

## Mô tả & Giải thích

### Pattern: Toggle với `v-model`

```vue
<script setup>
import { ref } from 'vue';
const showMenu = ref(false);
</script>

<template>
  <!-- Cách 1: checkbox ẩn (CSS-only pattern xưa) -->
  <input type="checkbox" v-model="showMenu" id="menu-toggle" />
  <label for="menu-toggle">Menu</label>

  <!-- Cách 2: button toggle (phổ biến) -->
  <button @click="showMenu = !showMenu">
    {{ showMenu ? 'Đóng' : 'Mở' }} menu
  </button>

  <nav v-if="showMenu">...</nav>
</template>
```

### Pattern: Form submission

```vue
<script setup>
import { ref } from 'vue';

const form = ref({
  name: '',
  email: '',
  message: '',
  agree: false,
});

async function onSubmit() {
  // Gọi API
  console.log('Submit:', form.value);
}
</script>

<template>
  <form @submit.prevent="onSubmit">
    <input v-model="form.name" required placeholder="Tên" />
    <input v-model="form.email" type="email" required />
    <textarea v-model="form.message" rows="4"></textarea>
    <label>
      <input type="checkbox" v-model="form.agree" required />
      Tôi đồng ý
    </label>
    <button type="submit" :disabled="!form.agree">Gửi</button>
  </form>
</template>
```

Nhìn vào form này — nó ngắn hơn nhiều so với JS thuần / DOM manipulation. Đó là sức mạnh Vue.

### Quy tắc nhỏ — Tên handler

- Method tên `handle*` hoặc `on*`: `handleClick`, `onSubmit`, `onItemChange`.
- Ngắn gọn nhưng đủ rõ.

### Tránh inline phức tạp

```vue
<!-- ❌ Quá nhiều logic trong attribute -->
<button @click="form.items.push({ id: Date.now(), name: input, qty: 1 })">
  Add
</button>

<!-- ✅ Tách method -->
<button @click="addItem">Add</button>

<script setup>
function addItem() {
  form.value.items.push({ id: Date.now(), name: input.value, qty: 1 });
}
</script>
```

### So sánh với Blazor event handler

```razor
@* Blazor *@
<button @onclick="HandleClick">Click</button>
<button @onclick='() => HandleClickWithParam(item.Id)'>Click</button>
<input @onchange="HandleChange" @bind="value" />
<form @onsubmit="HandleSubmit" @onsubmit:preventDefault>
```

```vue
<!-- Vue -->
<button @click="handleClick">Click</button>
<button @click="() => handleClick(item.id)">Click</button>
<input @change="handleChange" v-model="value" />
<form @submit.prevent="handleSubmit">
```

Cú pháp Vue ngắn hơn (shortcut + modifier).

## Code mẫu

Tạo `src/components/DirectivesDemo.vue`:

```vue
<script setup>
import { ref } from 'vue';

// Bind demo
const url = ref('https://vuejs.org');
const isLoading = ref(false);
const variant = ref('primary');

// Class binding
const isActive = ref(true);
const hasError = ref(false);

// Style binding
const color = ref('#2563eb');
const fontSize = ref(16);
const progress = ref(45);

// Event demo
const clickCount = ref(0);
const lastKey = ref('');

// v-model demo
const text = ref('');
const checked = ref(false);
const radio = ref('vi');
const hobbies = ref([]);
const city = ref('');
const description = ref('');
const age = ref(null);

function handleClick(event) {
  clickCount.value++;
  console.log('Clicked:', event.target.tagName);
}

function onKeyEnter() {
  alert('You pressed Enter!');
}

function onCtrlS(event) {
  alert('Save shortcut!');
}
</script>

<template>
  <section>
    <h2>1. v-bind / : (attribute binding)</h2>
    <a :href="url" target="_blank">{{ url }}</a>
    <br>
    <button :disabled="isLoading">
      {{ isLoading ? 'Đang tải...' : 'Submit' }}
    </button>
    <button @click="isLoading = !isLoading">Toggle loading</button>
  </section>

  <section>
    <h2>2. Class binding</h2>
    <div :class="{ active: isActive, error: hasError }">
      Box (active={{ isActive }}, error={{ hasError }})
    </div>
    <button @click="isActive = !isActive">Toggle active</button>
    <button @click="hasError = !hasError">Toggle error</button>
  </section>

  <section>
    <h2>3. Style binding</h2>
    <p :style="{ color, fontSize: fontSize + 'px' }">
      Sample text (color: {{ color }}, size: {{ fontSize }}px)
    </p>
    <input v-model="color" />
    <input type="range" min="10" max="40" v-model.number="fontSize" />

    <h3>Progress bar:</h3>
    <div class="progress-track">
      <div class="progress-bar" :style="{ width: progress + '%' }"></div>
    </div>
    <input type="range" min="0" max="100" v-model.number="progress" />
  </section>

  <section>
    <h2>4. v-on / @ (event binding)</h2>
    <button @click="handleClick">Click me ({{ clickCount }})</button>
    <button @click="clickCount = 0">Reset</button>
    <button @click.once="alert('Chỉ chạy 1 lần')">Click once</button>
  </section>

  <section>
    <h2>5. Event modifiers</h2>
    <a href="https://vuejs.org" @click.prevent="alert('Đã chặn navigate')">
      Link chặn navigate (.prevent)
    </a>

    <form @submit.prevent="alert('Form submitted - không reload')">
      <input placeholder="Type and submit..." />
      <button>Submit</button>
    </form>
  </section>

  <section>
    <h2>6. Key modifiers</h2>
    <input
      placeholder="Nhấn Enter để alert"
      @keyup.enter="onKeyEnter"
      @keydown.ctrl.s.prevent="onCtrlS"
    />
    <p>Gõ vào input, thử Enter hoặc Ctrl+S</p>
  </section>

  <section>
    <h2>7. v-model trên text input</h2>
    <input v-model="text" placeholder="Gõ gì đó..." />
    <p>You typed: <strong>{{ text }}</strong></p>
    <p>Độ dài: {{ text.length }}</p>
  </section>

  <section>
    <h2>8. v-model trên checkbox / radio / select</h2>
    <label>
      <input type="checkbox" v-model="checked" />
      Agree ({{ checked }})
    </label>

    <h3>Radio</h3>
    <label><input type="radio" v-model="radio" value="vi" /> Tiếng Việt</label>
    <label><input type="radio" v-model="radio" value="en" /> English</label>
    <p>Chọn: {{ radio }}</p>

    <h3>Multiple checkbox (array)</h3>
    <label><input type="checkbox" v-model="hobbies" value="reading" /> Đọc</label>
    <label><input type="checkbox" v-model="hobbies" value="coding" /> Code</label>
    <label><input type="checkbox" v-model="hobbies" value="gaming" /> Game</label>
    <p>{{ hobbies }}</p>

    <h3>Select</h3>
    <select v-model="city">
      <option value="">-- Chọn --</option>
      <option value="hn">Hà Nội</option>
      <option value="hcm">TP HCM</option>
      <option value="dn">Đà Nẵng</option>
    </select>
    <p>City: {{ city || '(chưa chọn)' }}</p>
  </section>

  <section>
    <h2>9. v-model modifiers</h2>
    <input type="number" v-model.number="age" placeholder="Tuổi (auto cast number)" />
    <p>Type: {{ typeof age }} - Value: {{ age }}</p>

    <textarea v-model.lazy="description" placeholder="Lazy sync (chỉ khi blur)"></textarea>
    <p>Description: {{ description }}</p>
  </section>
</template>

<style scoped>
section {
  background: #f9fafb;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 12px 16px;
  margin: 8px 0;
}
h2 { color: #2563eb; margin: 0 0 12px; }
h3 { margin: 12px 0 4px; color: #4b5563; }

button { padding: 6px 12px; margin: 4px; cursor: pointer; }
button:disabled { opacity: 0.5; cursor: not-allowed; }
input[type="text"], input[type="number"], input:not([type]),
textarea, select {
  padding: 6px 10px; border: 1px solid #d1d5db; border-radius: 4px;
}
label { display: inline-block; margin-right: 12px; }

.active { background: #dbeafe; padding: 8px; border-radius: 4px; }
.error  { color: #ef4444; border: 2px solid #ef4444; }

.progress-track {
  width: 100%; height: 20px; background: #e5e7eb;
  border-radius: 10px; overflow: hidden;
}
.progress-bar {
  height: 100%; background: linear-gradient(90deg, #2563eb, #7c3aed);
  transition: width 0.3s;
}
</style>
```

Thêm vào `App.vue`:

```vue
<script setup>
import DirectivesDemo from './components/DirectivesDemo.vue';
</script>

<template>
  <main>
    <h1>Directives Demo</h1>
    <DirectivesDemo />
  </main>
</template>

<style scoped>
main { max-width: 700px; margin: 0 auto; padding: 24px; font-family: system-ui, sans-serif; }
</style>
```

## Thực hành

### Bài 1 — Warm-up: Click counter (~10 phút)

Tạo `Counter.vue`:

```vue
<script setup>
import { ref } from 'vue';
const count = ref(0);
const step = ref(1);
</script>

<template>
  <div>
    <h2>Count: {{ count }}</h2>
    <p>Step: <input type="number" v-model.number="step" /></p>
    <button @click="count += step">+{{ step }}</button>
    <button @click="count -= step">-{{ step }}</button>
    <button @click="count = 0">Reset</button>
    <p :style="{ color: count > 0 ? 'green' : count < 0 ? 'red' : 'gray' }">
      Status: {{ count > 0 ? 'Positive' : count < 0 ? 'Negative' : 'Zero' }}
    </p>
  </div>
</template>
```

Thử: step = 5 → click + thì +5. Đổi color theo dấu.

### Bài 2 — Bài chính: Login Form (~30 phút)

Tạo `LoginForm.vue` — form đăng nhập đầy đủ:

```vue
<script setup>
import { ref } from 'vue';

const form = ref({
  email: '',
  password: '',
  rememberMe: false,
});

const showPassword = ref(false);
const isSubmitting = ref(false);
const error = ref('');

async function onSubmit() {
  error.value = '';
  isSubmitting.value = true;

  // Giả lập API call
  await new Promise(r => setTimeout(r, 1500));

  if (form.value.email === 'admin@vhec.vn' && form.value.password === 'password') {
    alert('Đăng nhập thành công!');
  } else {
    error.value = 'Email hoặc mật khẩu sai';
  }
  isSubmitting.value = false;
}
</script>

<template>
  <form @submit.prevent="onSubmit" class="login-form">
    <h2>Đăng nhập</h2>

    <div class="field">
      <label for="email">Email</label>
      <input
        id="email"
        type="email"
        v-model.trim="form.email"
        required
        :disabled="isSubmitting"
        autofocus
      />
    </div>

    <div class="field">
      <label for="password">Mật khẩu</label>
      <div class="password-wrap">
        <input
          id="password"
          :type="showPassword ? 'text' : 'password'"
          v-model="form.password"
          required
          :disabled="isSubmitting"
        />
        <button type="button" @click="showPassword = !showPassword" class="toggle">
          {{ showPassword ? '🙈' : '👁' }}
        </button>
      </div>
    </div>

    <label class="checkbox">
      <input type="checkbox" v-model="form.rememberMe" />
      Ghi nhớ đăng nhập
    </label>

    <p v-if="error" class="error">{{ error }}</p>

    <button
      type="submit"
      :disabled="isSubmitting || !form.email || !form.password"
      :class="{ loading: isSubmitting }"
    >
      {{ isSubmitting ? 'Đang đăng nhập...' : 'Đăng nhập' }}
    </button>

    <p class="debug">
      Form state: <code>{{ JSON.stringify(form) }}</code>
    </p>
  </form>
</template>

<style scoped>
/* TODO: style form đẹp với CSS từ GĐ2 */
.login-form { max-width: 400px; padding: 24px; border: 1px solid #e5e7eb; border-radius: 8px; }
.field { margin-bottom: 12px; }
label { display: block; margin-bottom: 4px; font-weight: 500; }
input { width: 100%; padding: 8px; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
.password-wrap { position: relative; }
.password-wrap input { padding-right: 40px; }
.toggle {
  position: absolute; right: 8px; top: 50%; transform: translateY(-50%);
  background: none; border: none; cursor: pointer;
}
.checkbox { display: flex; align-items: center; gap: 8px; }
.checkbox input { width: auto; margin: 0; }
.error { color: #ef4444; background: #fef2f2; padding: 8px; border-radius: 4px; }
button[type="submit"] {
  width: 100%; padding: 10px; background: #2563eb; color: white; border: none;
  border-radius: 4px; font-size: 1rem; cursor: pointer;
}
button[type="submit"]:disabled { opacity: 0.5; cursor: not-allowed; }
.debug { font-size: 12px; color: #6b7280; }
</style>
```

**Yêu cầu thực hành**:

1. Type vào email/password → form state tự update.
2. Click "👁" → toggle password visibility.
3. Submit không điền gì → button disabled.
4. Submit với email `admin@vhec.vn`, password `password` → alert success.
5. Submit với credential sai → error message.
6. Khi submitting → button disabled, hiện "Đang...".

### Bài 3 — Thử thách: Theme switcher với :style (optional)

Tạo `ThemeSwitcher.vue`:

```vue
<script setup>
import { ref, computed } from 'vue';

const primaryColor = ref('#2563eb');
const bgColor = ref('#ffffff');
const fontSize = ref(16);
const borderRadius = ref(8);

const themeStyles = computed(() => ({
  '--primary': primaryColor.value,
  '--bg': bgColor.value,
  '--font-size': fontSize.value + 'px',
  '--radius': borderRadius.value + 'px',
}));
</script>

<template>
  <div :style="themeStyles" class="preview">
    <h3>Preview</h3>
    <button class="btn">Sample button</button>
    <input type="text" placeholder="Sample input" />
    <p>Text với font-size {{ fontSize }}px</p>
  </div>

  <div class="controls">
    <label>Primary: <input type="color" v-model="primaryColor" /></label>
    <label>Background: <input type="color" v-model="bgColor" /></label>
    <label>Font size: <input type="range" min="12" max="32" v-model.number="fontSize" /> {{ fontSize }}px</label>
    <label>Border radius: <input type="range" min="0" max="32" v-model.number="borderRadius" /> {{ borderRadius }}px</label>
  </div>
</template>

<style scoped>
.preview {
  background: var(--bg);
  font-size: var(--font-size);
  padding: 20px;
  border: 1px solid #e5e7eb;
  border-radius: var(--radius);
}
.btn {
  background: var(--primary);
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: var(--radius);
}
input[type="text"] {
  border: 1px solid #ccc;
  padding: 8px;
  border-radius: var(--radius);
}
</style>
```

Khi user thay đổi color picker / slider → preview tự update theo CSS variables.

## Tự kiểm tra

- [ ] Tôi dùng `:attr="value"` (shortcut của `v-bind`) cho attribute động.
- [ ] Tôi bind class với object syntax `:class="{ active: isActive }"`.
- [ ] Tôi bind style động cho progress bar / chart.
- [ ] Tôi dùng `@event` shortcut cho v-on.
- [ ] Tôi dùng `@submit.prevent` chặn reload form.
- [ ] Tôi dùng `@keyup.enter` cho submit nhanh.
- [ ] Tôi viết được form với `v-model` đầy đủ (text, checkbox, radio, select).
- [ ] Tôi biết `v-model.trim`, `.number`, `.lazy` modifier.

## Tham khảo

- v-bind: <https://vuejs.org/api/built-in-directives.html#v-bind>
- v-on: <https://vuejs.org/api/built-in-directives.html#v-on>
- v-model: <https://vuejs.org/guide/essentials/forms.html>
- Class & Style: <https://vuejs.org/guide/essentials/class-and-style.html>
- Event Handling: <https://vuejs.org/guide/essentials/event-handling.html>

---

⬅ [Bài 1: Template syntax](./01-template-syntax-va-interpolation.md) &nbsp;|&nbsp; ➡ [Bài 3: v-if & v-show](./03-conditional-rendering-v-if-v-show.md)
