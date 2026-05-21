# Giai đoạn 7 - Bài 2: Emit event — Từ con lên cha

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **emit** — cách con thông báo cho cha khi có sự kiện.
- Sử dụng **`defineEmits`** đúng cú pháp.
- Truyền **payload** kèm event.
- Sử dụng **validate emit** (Vue 3.3+).
- Hiểu **`v-model` trên component** — pattern 2-way binding.
- Tạo **multiple v-model** trên 1 component.
- Sử dụng **`v-model` modifier custom**.
- So sánh với `EventCallback` của Blazor.

## Lý thuyết

### 1. Emit là gì?

**Emit** = con phát ra event, cha lắng nghe.

```
Cha (Parent)
  ├─ truyền data xuống: props (đã học Bài 1)
  └─ lắng nghe event: @event="handler"
              ↑
              │
Con (Child) — emit('event', payload)
```

Đây là **one-way data flow + event-up** — pattern chuẩn của Vue/React.

### 2. Cú pháp `defineEmits`

```vue
<!-- ChildButton.vue (con) -->
<script setup>
const emit = defineEmits(['click', 'close']);

function handleClick() {
  emit('click', { time: Date.now() });   // emit event với payload
}

function handleClose() {
  emit('close');                          // emit không payload
}
</script>

<template>
  <button @click="handleClick">Click me</button>
  <button @click="handleClose">Close</button>
</template>
```

```vue
<!-- App.vue (cha) -->
<script setup>
import ChildButton from './ChildButton.vue';

function onClick(payload) {
  console.log('Child clicked:', payload);
}

function onClose() {
  console.log('Closed');
}
</script>

<template>
  <ChildButton @click="onClick" @close="onClose" />
</template>
```

Cha dùng `@event-name="handler"` y như HTML event nhưng cho custom event của component.

### 3. Truyền payload

```vue
<!-- Con -->
<script setup>
const emit = defineEmits(['save', 'delete', 'edit']);

function saveItem() {
  emit('save', { id: 1, name: 'item' });   // 1 argument
}

function deleteItem(id) {
  emit('delete', id, { reason: 'manual' }); // nhiều argument
}
</script>
```

```vue
<!-- Cha -->
<template>
  <Child
    @save="(payload) => console.log(payload)"
    @delete="(id, meta) => console.log(id, meta)"
  />
</template>
```

Convention: thường chỉ truyền **1 payload** (object nếu nhiều thông tin).

### 4. Validate emit (Vue 3.3+)

```vue
<script setup>
const emit = defineEmits({
  // null = không validate
  click: null,

  // function = validator (trả true nếu hợp lệ)
  submit: (payload) => {
    if (!payload.email) {
      console.warn('Submit event thiếu email');
      return false;
    }
    return true;
  },

  // type validate (TS-style — cần TS)
  // 'update:modelValue': (val: string) => true,
});

function handleSubmit() {
  emit('submit', { email: 'a@b.c' });   // OK
  emit('submit', {});                    // warning: thiếu email
}
</script>
```

Helpful trong dev — tránh quên payload.

### 5. Pattern: List item với emit

```vue
<!-- TodoItem.vue -->
<script setup>
defineProps({ todo: Object });
const emit = defineEmits(['toggle', 'delete']);
</script>

<template>
  <li>
    <input
      type="checkbox"
      :checked="todo.done"
      @change="emit('toggle', todo.id)"
    />
    <span :class="{ done: todo.done }">{{ todo.text }}</span>
    <button @click="emit('delete', todo.id)">×</button>
  </li>
</template>
```

```vue
<!-- TodoList.vue (cha) -->
<script setup>
import { ref } from 'vue';
import TodoItem from './TodoItem.vue';

const todos = ref([
  { id: 1, text: 'Học Vue', done: false },
  { id: 2, text: 'Học Router', done: false },
]);

function toggleTodo(id) {
  const todo = todos.value.find(t => t.id === id);
  if (todo) todo.done = !todo.done;
}

function deleteTodo(id) {
  todos.value = todos.value.filter(t => t.id !== id);
}
</script>

<template>
  <ul>
    <TodoItem
      v-for="todo in todos"
      :key="todo.id"
      :todo="todo"
      @toggle="toggleTodo"
      @delete="deleteTodo"
    />
  </ul>
</template>
```

→ `TodoItem` không tự sửa data — chỉ emit. `TodoList` quản lý state. Sạch sẽ.

### 6. `v-model` trên component — Two-way binding

Đã học GĐ6 Bài 2: `v-model` trên `<input>` là `:value` + `@input`.

Trên **component**:

```vue
<MyInput v-model="text" />
```

Tương đương:

```vue
<MyInput :model-value="text" @update:model-value="(v) => text = v" />
```

Component con cần làm 2 việc:
1. Nhận prop `modelValue`.
2. Emit `update:modelValue` khi đổi.

```vue
<!-- MyInput.vue -->
<script setup>
defineProps({ modelValue: String });
const emit = defineEmits(['update:modelValue']);
</script>

<template>
  <input
    :value="modelValue"
    @input="emit('update:modelValue', $event.target.value)"
  />
</template>
```

Cha:

```vue
<MyInput v-model="text" />
```

→ Code cha gọn như HTML input thuần.

### 7. Defining model với `defineModel` (Vue 3.4+) — Cú pháp gọn

```vue
<!-- MyInput.vue (Vue 3.4+) -->
<script setup>
const model = defineModel();
</script>

<template>
  <input v-model="model" />
</template>
```

`defineModel()` tự tạo prop + emit + return ref. **Cú pháp khuyến nghị từ 3.4+**.

Với options:

```vue
<script setup>
const model = defineModel({
  type: String,
  default: '',
  required: false,
});
</script>
```

Khóa này dùng **`defineModel`** vì gọn nhất.

### 8. Multiple v-model

Cú pháp truyền thống cho phép **1 v-model**/component. Vue 3 hỗ trợ nhiều bằng cách đặt tên:

```vue
<!-- UserForm.vue con -->
<script setup>
const firstName = defineModel('firstName');
const lastName = defineModel('lastName');
const email = defineModel('email');
</script>

<template>
  <input v-model="firstName" placeholder="Họ" />
  <input v-model="lastName" placeholder="Tên" />
  <input v-model="email" placeholder="Email" />
</template>
```

```vue
<!-- App.vue cha -->
<script setup>
import { ref } from 'vue';
const fn = ref('');
const ln = ref('');
const em = ref('');
</script>

<template>
  <UserForm
    v-model:firstName="fn"
    v-model:lastName="ln"
    v-model:email="em"
  />
  <p>{{ fn }} {{ ln }} ({{ em }})</p>
</template>
```

Mỗi prop sync 2 chiều với cha.

### 9. v-model modifier custom

Tạo modifier riêng (vd: `.capitalize`):

```vue
<!-- CapitalizedInput.vue -->
<script setup>
const model = defineModel({
  // Có thể set modifier object
});

const props = defineProps({
  modelModifiers: { default: () => ({}) },
});

function update(value) {
  if (props.modelModifiers.capitalize) {
    value = value.charAt(0).toUpperCase() + value.slice(1);
  }
  model.value = value;
}
</script>

<template>
  <input :value="model" @input="update($event.target.value)" />
</template>
```

Cha:

```vue
<CapitalizedInput v-model.capitalize="text" />
```

Hiếm dùng — chỉ cho component thư viện.

### 10. So sánh với Blazor `EventCallback`

```razor
@* MyButton.razor *@
<button @onclick="HandleClick">Click</button>

@code {
    [Parameter] public EventCallback<int> OnSelect { get; set; }

    private async Task HandleClick() {
        await OnSelect.InvokeAsync(42);
    }
}
```

```razor
@* Cha *@
<MyButton OnSelect="HandleSelect" />

@code {
    private void HandleSelect(int id) { /* ... */ }
}
```

```vue
<!-- MyButton.vue -->
<script setup>
const emit = defineEmits(['select']);
function handleClick() {
  emit('select', 42);
}
</script>

<template>
  <button @click="handleClick">Click</button>
</template>

<!-- Cha -->
<MyButton @select="handleSelect" />
```

Cùng concept. Blazor 1-way callback async, Vue đơn giản hơn — emit chỉ là fire-and-forget event.

## Mô tả & Giải thích

### Naming convention

Vue Style Guide:

- **kebab-case** trong template: `@user-selected`.
- **camelCase** trong defineEmits: `userSelected`.

```vue
<script setup>
const emit = defineEmits(['userSelected', 'closeDialog']);
emit('userSelected', user);
</script>
```

```vue
<template>
  <UserList @user-selected="handleUser" @close-dialog="closeDialog" />
</template>
```

Vue tự convert. Như prop, cách viết JS = camel, HTML = kebab.

### Pattern: Confirm dialog với emit

```vue
<!-- ConfirmDialog.vue -->
<script setup>
defineProps({
  show: Boolean,
  title: String,
  message: String,
});
const emit = defineEmits(['confirm', 'cancel']);
</script>

<template>
  <div v-if="show" class="overlay">
    <div class="dialog">
      <h3>{{ title }}</h3>
      <p>{{ message }}</p>
      <button @click="emit('cancel')">Hủy</button>
      <button @click="emit('confirm')" class="primary">OK</button>
    </div>
  </div>
</template>
```

```vue
<!-- Sử dụng -->
<ConfirmDialog
  :show="showConfirm"
  title="Xóa item?"
  message="Hành động không thể hoàn tác."
  @confirm="doDelete"
  @cancel="showConfirm = false"
/>
```

### Pattern: Form input với v-model

```vue
<!-- FormInput.vue -->
<script setup>
defineProps({
  label: String,
  type: { type: String, default: 'text' },
  required: Boolean,
  error: String,
});
const model = defineModel();
</script>

<template>
  <div class="field">
    <label>{{ label }} <span v-if="required">*</span></label>
    <input
      v-model="model"
      :type="type"
      :class="{ 'is-error': error }"
    />
    <p v-if="error" class="error-msg">{{ error }}</p>
  </div>
</template>
```

```vue
<!-- Cha -->
<script setup>
import { ref } from 'vue';
const email = ref('');
const password = ref('');
</script>

<template>
  <FormInput v-model="email" label="Email" type="email" required />
  <FormInput v-model="password" label="Password" type="password" required />
</template>
```

Cha viết ngắn như dùng input thường. Component con đóng gói layout + error display.

### Khi nào dùng props update vs v-model?

- **v-model** khi prop là **giá trị chính** của component (text input → text).
- **Custom emit** khi có nhiều action không phải data-flow (click, save, delete).

```vue
<!-- v-model: text -->
<MyInput v-model="text" />

<!-- Emit: actions -->
<MyCard
  :user="user"
  @edit="handleEdit"
  @delete="handleDelete"
  @favorite="handleFavorite"
/>
```

## Code mẫu

### `src/components/ConfirmDialog.vue`

```vue
<script setup>
defineProps({
  show: Boolean,
  title: { type: String, default: 'Xác nhận' },
  message: { type: String, required: true },
  confirmText: { type: String, default: 'OK' },
  cancelText: { type: String, default: 'Hủy' },
});

const emit = defineEmits({
  confirm: null,
  cancel: null,
});
</script>

<template>
  <Teleport to="body">
    <div v-if="show" class="overlay" @click.self="emit('cancel')">
      <div class="dialog">
        <h3>{{ title }}</h3>
        <p>{{ message }}</p>
        <div class="actions">
          <button @click="emit('cancel')">{{ cancelText }}</button>
          <button @click="emit('confirm')" class="primary">{{ confirmText }}</button>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<style scoped>
.overlay {
  position: fixed; inset: 0; background: rgba(0,0,0,0.5);
  display: flex; align-items: center; justify-content: center; z-index: 1000;
}
.dialog {
  background: white; padding: 24px; border-radius: 8px;
  max-width: 400px; box-shadow: 0 20px 50px rgba(0,0,0,0.2);
}
.actions { display: flex; justify-content: flex-end; gap: 8px; margin-top: 16px; }
button { padding: 8px 16px; border: 1px solid #ccc; background: white; border-radius: 4px; cursor: pointer; }
button.primary { background: #ef4444; color: white; border: none; }
</style>
```

> **Note**: `<Teleport>` di chuyển element ra ngoài DOM hiện tại (vd: vào `body`) — cần cho modal/dialog tránh z-index hell.

### `src/components/MoneyInput.vue` (v-model)

```vue
<script setup>
const model = defineModel({ type: Number, default: 0 });

function onInput(e) {
  // Parse "1.234.567" → 1234567
  const num = Number(e.target.value.replace(/\D/g, ''));
  model.value = isNaN(num) ? 0 : num;
}

const displayValue = computed(() => model.value?.toLocaleString('vi-VN') ?? '');
</script>

<script>
import { computed } from 'vue';
</script>

<template>
  <input
    type="text"
    :value="displayValue"
    @input="onInput"
    placeholder="0"
  />
</template>

<style scoped>
input { padding: 8px 12px; border: 1px solid #ccc; border-radius: 4px; text-align: right; font-family: monospace; }
</style>
```

### `src/components/TodoItem.vue` + `TodoList.vue`

```vue
<!-- TodoItem.vue -->
<script setup>
defineProps({
  todo: { type: Object, required: true },
});

const emit = defineEmits({
  toggle: (id) => typeof id === 'number',
  delete: (id) => typeof id === 'number',
  edit: (id, newText) => typeof id === 'number' && typeof newText === 'string',
});
</script>

<template>
  <li class="todo-item">
    <input
      type="checkbox"
      :checked="todo.done"
      @change="emit('toggle', todo.id)"
    />
    <span :class="{ done: todo.done }">{{ todo.text }}</span>
    <button @click="emit('edit', todo.id, prompt('New text:') ?? todo.text)">✏</button>
    <button @click="emit('delete', todo.id)" class="del">×</button>
  </li>
</template>

<style scoped>
.todo-item { display: flex; align-items: center; gap: 8px; padding: 8px; border-bottom: 1px solid #e5e7eb; }
.done { text-decoration: line-through; color: #9ca3af; }
button { background: none; border: none; cursor: pointer; padding: 4px 8px; }
button.del { color: #ef4444; }
</style>
```

```vue
<!-- TodoList.vue -->
<script setup>
import { ref } from 'vue';
import TodoItem from './TodoItem.vue';
import ConfirmDialog from './ConfirmDialog.vue';

const todos = ref([
  { id: 1, text: 'Học Vue', done: true },
  { id: 2, text: 'Học Router', done: false },
  { id: 3, text: 'Học Pinia', done: false },
]);

const newTodo = ref('');
const confirmDeleteId = ref(null);

function addTodo() {
  if (newTodo.value.trim()) {
    todos.value.push({ id: Date.now(), text: newTodo.value.trim(), done: false });
    newTodo.value = '';
  }
}

function toggleTodo(id) {
  const t = todos.value.find(t => t.id === id);
  if (t) t.done = !t.done;
}

function editTodo(id, newText) {
  const t = todos.value.find(t => t.id === id);
  if (t) t.text = newText;
}

function requestDelete(id) {
  confirmDeleteId.value = id;
}

function doDelete() {
  todos.value = todos.value.filter(t => t.id !== confirmDeleteId.value);
  confirmDeleteId.value = null;
}
</script>

<template>
  <div>
    <form @submit.prevent="addTodo">
      <input v-model="newTodo" placeholder="Việc cần làm..." />
      <button>Thêm</button>
    </form>

    <ul>
      <TodoItem
        v-for="todo in todos"
        :key="todo.id"
        :todo="todo"
        @toggle="toggleTodo"
        @edit="editTodo"
        @delete="requestDelete"
      />
    </ul>

    <ConfirmDialog
      :show="confirmDeleteId !== null"
      title="Xóa công việc?"
      message="Không thể hoàn tác sau khi xóa."
      confirm-text="Xóa"
      @confirm="doDelete"
      @cancel="confirmDeleteId = null"
    />
  </div>
</template>
```

```vue
<!-- App.vue test -->
<script setup>
import { ref } from 'vue';
import TodoList from './components/TodoList.vue';
import MoneyInput from './components/MoneyInput.vue';

const amount = ref(1_500_000);
</script>

<template>
  <main>
    <h1>Emit & v-model Demo</h1>

    <h2>1. TodoList (emit pattern)</h2>
    <TodoList />

    <h2>2. Money input (v-model component)</h2>
    <MoneyInput v-model="amount" />
    <p>Bind: {{ amount }} VND</p>
  </main>
</template>
```

## Thực hành

### Bài 1 — Warm-up: SearchInput component (~15 phút)

Tạo `SearchInput.vue` với:

- Prop `placeholder`, `debounce` (ms).
- v-model 2-way với keyword.
- Emit `search` event với debounce.
- Có icon kính lúp + nút clear (×) khi có text.

```vue
<SearchInput
  v-model="keyword"
  placeholder="Tìm..."
  :debounce="300"
  @search="handleSearch"
/>
```

### Bài 2 — Bài chính: Comment component với emit (~40 phút)

Tạo cấu trúc:

```
CommentList.vue (cha)
├── CommentForm.vue (form add comment, emit 'submit')
├── CommentItem.vue (1 comment, emit 'like', 'reply', 'delete')
└── ConfirmDialog.vue (reusable)
```

#### `CommentForm.vue`

```vue
<script setup>
import { ref } from 'vue';

const text = ref('');
const emit = defineEmits(['submit']);

function handleSubmit() {
  if (text.value.trim()) {
    emit('submit', text.value.trim());
    text.value = '';
  }
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <textarea v-model="text" placeholder="Viết comment..." rows="3"></textarea>
    <button :disabled="!text.trim()">Gửi</button>
  </form>
</template>
```

#### `CommentItem.vue`

```vue
<script setup>
defineProps({ comment: Object });
const emit = defineEmits(['like', 'reply', 'delete']);
</script>

<template>
  <article class="comment">
    <header>
      <img :src="comment.avatar" />
      <strong>{{ comment.author }}</strong>
      <small>{{ new Date(comment.createdAt).toLocaleString('vi-VN') }}</small>
    </header>
    <p>{{ comment.text }}</p>
    <div class="actions">
      <button @click="emit('like', comment.id)">
        ❤ {{ comment.likes }}
      </button>
      <button @click="emit('reply', comment.id)">↩ Reply</button>
      <button @click="emit('delete', comment.id)" class="danger">Delete</button>
    </div>
  </article>
</template>
```

#### `CommentList.vue`

```vue
<script setup>
import { ref } from 'vue';
import CommentForm from './CommentForm.vue';
import CommentItem from './CommentItem.vue';

const comments = ref([
  {
    id: 1,
    author: 'An',
    avatar: 'https://i.pravatar.cc/40?img=1',
    text: 'Bài viết hay quá!',
    likes: 5,
    createdAt: Date.now() - 3600 * 1000,
  },
]);

function addComment(text) {
  comments.value.unshift({
    id: Date.now(),
    author: 'Bạn',
    avatar: 'https://i.pravatar.cc/40?img=12',
    text,
    likes: 0,
    createdAt: Date.now(),
  });
}

function likeComment(id) {
  const c = comments.value.find(c => c.id === id);
  if (c) c.likes++;
}

function deleteComment(id) {
  if (confirm('Xóa?')) {
    comments.value = comments.value.filter(c => c.id !== id);
  }
}

function replyComment(id) {
  alert(`Reply to ${id} - feature TODO`);
}
</script>

<template>
  <div>
    <CommentForm @submit="addComment" />
    <CommentItem
      v-for="c in comments"
      :key="c.id"
      :comment="c"
      @like="likeComment"
      @reply="replyComment"
      @delete="deleteComment"
    />
  </div>
</template>
```

Yêu cầu tự thêm:
- Style đẹp.
- ConfirmDialog thay vì `confirm()` native.
- Sort newest first / oldest first (dropdown).

### Bài 3 — Thử thách: Compound v-model (optional)

Tạo `DateRangePicker.vue` với 2 v-model:

```vue
<DateRangePicker v-model:from="fromDate" v-model:to="toDate" />
```

Validation:
- `to >= from`.
- Emit `update:from` và `update:to`.

Có 2 button "Last 7 days", "Last 30 days" set cả 2 cùng lúc.

## Tự kiểm tra

- [ ] Tôi định nghĩa emit với `defineEmits` và gọi `emit('name', payload)`.
- [ ] Tôi biết camelCase trong JS, kebab-case `@event-name` trong HTML.
- [ ] Tôi viết được `v-model` trên component với `defineModel()`.
- [ ] Tôi dùng multiple v-model với `v-model:argName`.
- [ ] Tôi không mutate prop, dùng emit yêu cầu cha update.
- [ ] Tôi tổ chức được pattern Container + Presentational.

## Tham khảo

- Events: <https://vuejs.org/guide/components/events.html>
- v-model trên component: <https://vuejs.org/guide/components/v-model.html>
- defineEmits: <https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits>
- defineModel (3.4+): <https://vuejs.org/api/sfc-script-setup.html#definemodel>

---

⬅ [Bài 1: Component & Props](./01-component-co-ban-va-props.md) &nbsp;|&nbsp; ➡ [Bài 3: Slot & Named slot](./03-slot-va-named-slot.md)
