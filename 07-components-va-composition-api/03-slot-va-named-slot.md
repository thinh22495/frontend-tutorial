# Giai đoạn 7 - Bài 3: Slot và Named Slot

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **slot** — cho phép cha "tiêm" HTML/component vào con.
- Sử dụng **default slot** với cú pháp `<slot />`.
- Sử dụng **named slot** với `<slot name="...">`.
- Sử dụng **scoped slot** — con truyền data ngược lên cha.
- Hiểu **fallback content** trong slot.
- Tạo các pattern phổ biến: Card layout, Modal, Table với render flexibility.
- So sánh với **RenderFragment** của Blazor.

## Lý thuyết

### 1. Slot là gì?

**Slot** = "lỗ trống" trong component, cho phép cha truyền HTML/component vào.

```vue
<!-- Card.vue (con) -->
<template>
  <article class="card">
    <slot />        <!-- ← lỗ trống -->
  </article>
</template>
```

```vue
<!-- App.vue (cha) -->
<Card>
  <h2>Tiêu đề</h2>
  <p>Nội dung bất kỳ</p>
</Card>
```

Render thành:

```html
<article class="card">
  <h2>Tiêu đề</h2>
  <p>Nội dung bất kỳ</p>
</article>
```

→ Card cung cấp **layout** (border, padding), cha cung cấp **content**.

Đây là khác biệt với props:
- **Props** = truyền **data** (string, number, object).
- **Slot** = truyền **HTML/component**.

### 2. Vì sao cần slot?

Tưởng tượng không có slot:

```vue
<!-- Card với props -->
<Card
  :title="..."
  :description="..."
  :button-text="..."
  :button-icon="..."
  :footer-text="..."
/>
```

Quá nhiều prop, không linh hoạt. Với slot:

```vue
<Card>
  <h2>Title</h2>
  <p>Description với <strong>bold</strong></p>
  <button>Custom button</button>
  <YourOwnComponent />
</Card>
```

→ Cha **tự do hoàn toàn** với content.

### 3. Default slot

```vue
<!-- Button.vue -->
<template>
  <button class="btn">
    <slot />
  </button>
</template>
```

```vue
<!-- App.vue -->
<Button>Click me</Button>
<Button>
  <span class="icon">🚀</span>
  Send
</Button>
```

Mọi thứ giữa `<Button>` và `</Button>` đi vào slot.

### 4. Fallback content — Content mặc định

```vue
<!-- Button.vue -->
<template>
  <button class="btn">
    <slot>Default Text</slot>
  </button>
</template>
```

```vue
<Button />                  <!-- Hiện "Default Text" -->
<Button>Custom</Button>     <!-- Hiện "Custom" -->
```

### 5. Named Slot — Nhiều slot

Khi cần nhiều "lỗ" — vd: Card có header, body, footer:

```vue
<!-- Card.vue -->
<template>
  <article class="card">
    <header>
      <slot name="header" />
    </header>
    <main>
      <slot />                       <!-- default slot -->
    </main>
    <footer>
      <slot name="footer" />
    </footer>
  </article>
</template>
```

Cha dùng `<template v-slot:name>` (hoặc shortcut `#name`):

```vue
<Card>
  <template #header>
    <h2>Sản phẩm</h2>
    <span class="badge">NEW</span>
  </template>

  <p>Mô tả sản phẩm trong default slot.</p>

  <template #footer>
    <button>Mua ngay</button>
    <button>Xem thêm</button>
  </template>
</Card>
```

`#header` = shortcut của `v-slot:header`.

### 6. Cú pháp v-slot

```vue
<!-- Đầy đủ -->
<template v-slot:header>...</template>

<!-- Shortcut -->
<template #header>...</template>

<!-- Default slot KHÔNG cần template wrapper -->
<MyComp>
  <p>Đây vào default slot</p>
</MyComp>

<!-- Default slot có template -->
<MyComp>
  <template #default>
    <p>Đây cũng vào default slot</p>
  </template>
</MyComp>
```

`#default` = default slot.

### 7. Scoped Slot — Con truyền data ngược lên cha

Khi con muốn render flexibility nhưng **vẫn cung cấp data** cho cha:

```vue
<!-- UserList.vue (con) -->
<script setup>
const users = ref([
  { id: 1, name: 'An', email: 'an@vhec.vn' },
  { id: 2, name: 'Bình', email: 'binh@vhec.vn' },
]);
</script>

<template>
  <ul>
    <li v-for="user in users" :key="user.id">
      <slot :user="user" :index="users.indexOf(user)" />
    </li>
  </ul>
</template>
```

```vue
<!-- App.vue (cha) -->
<UserList>
  <template #default="{ user, index }">
    <span>#{{ index + 1 }}: <strong>{{ user.name }}</strong> ({{ user.email }})</span>
  </template>
</UserList>
```

Con cung cấp **data** (users) và **layout chung** (`<ul>` + `<li>`). Cha quyết định **cách render** mỗi item bằng cách destructure.

#### Pattern Renderless Component

```vue
<!-- FetchData.vue - không render UI, chỉ cung cấp data + states -->
<script setup>
import { ref, onMounted } from 'vue';
defineProps({ url: String });

const data = ref(null);
const loading = ref(true);
const error = ref(null);

onMounted(async () => {
  try {
    const res = await fetch(props.url);
    data.value = await res.json();
  } catch (e) {
    error.value = e.message;
  } finally {
    loading.value = false;
  }
});
</script>

<template>
  <slot :data="data" :loading="loading" :error="error" />
</template>
```

Sử dụng:

```vue
<FetchData url="/api/users">
  <template #default="{ data, loading, error }">
    <p v-if="loading">⏳ Loading...</p>
    <p v-else-if="error" class="error">{{ error }}</p>
    <ul v-else>
      <li v-for="u in data" :key="u.id">{{ u.name }}</li>
    </ul>
  </template>
</FetchData>
```

Component `FetchData` reuse được cho mọi endpoint — chỉ logic, không UI cụ thể.

> Pattern này hay dùng trong React (render props). Vue làm cũng được nhưng ít phổ biến vì có composable (Bài 5) thường gọn hơn.

### 8. Named scoped slot

Kết hợp named + scoped:

```vue
<!-- DataTable.vue -->
<script setup>
defineProps({ items: Array });
</script>

<template>
  <table>
    <thead>
      <tr>
        <slot name="header" />
      </tr>
    </thead>
    <tbody>
      <tr v-for="item in items" :key="item.id">
        <slot name="row" :item="item" />
      </tr>
    </tbody>
  </table>
</template>
```

```vue
<DataTable :items="users">
  <template #header>
    <th>ID</th>
    <th>Tên</th>
    <th>Email</th>
  </template>

  <template #row="{ item }">
    <td>{{ item.id }}</td>
    <td>{{ item.name }}</td>
    <td>{{ item.email }}</td>
  </template>
</DataTable>
```

### 9. Dynamic slot names

```vue
<template>
  <Card>
    <template #[slotName]>
      Content
    </template>
  </Card>
</template>

<script setup>
const slotName = ref('header');
</script>
```

`#[slotName]` — slot name động từ biến.

### 10. Check slot tồn tại

```vue
<script setup>
import { useSlots } from 'vue';

const slots = useSlots();
const hasFooter = computed(() => !!slots.footer);
</script>

<template>
  <article class="card">
    <slot />
    <footer v-if="hasFooter" class="card-footer">
      <slot name="footer" />
    </footer>
  </article>
</template>
```

Render footer chỉ khi cha cung cấp slot `footer`. Tránh footer rỗng vô nghĩa.

### 11. Truyền nhiều thứ qua scoped slot

```vue
<!-- Con -->
<slot
  :user="user"
  :index="index"
  :loading="loading"
  :selectUser="selectUser"
/>
```

```vue
<!-- Cha -->
<template #default="slotProps">
  <p>{{ slotProps.user.name }} - {{ slotProps.index }}</p>
  <button @click="slotProps.selectUser(slotProps.user)">Select</button>
</template>
```

Có thể destructure:

```vue
<template #default="{ user, index, selectUser }">
  ...
</template>
```

## Mô tả & Giải thích

### Khi nào dùng slot vs prop?

| Cần | Dùng |
|---|---|
| Truyền text/string đơn giản | **prop** |
| Truyền data (số, object, array) | **prop** |
| Truyền HTML/component flexible | **slot** |
| Cho cha tùy biến render mỗi item | **scoped slot** |
| Layout component (Card, Modal, Drawer) | **named slot** |

### Pattern: Modal với slot

```vue
<!-- Modal.vue -->
<script setup>
defineProps({ show: Boolean });
const emit = defineEmits(['close']);
</script>

<template>
  <Teleport to="body">
    <div v-if="show" class="overlay" @click.self="emit('close')">
      <div class="modal">
        <header class="modal-header">
          <slot name="header">
            <h3>Default Title</h3>
          </slot>
          <button @click="emit('close')" class="close">×</button>
        </header>

        <main class="modal-body">
          <slot />
        </main>

        <footer class="modal-footer">
          <slot name="footer">
            <button @click="emit('close')">Đóng</button>
          </slot>
        </footer>
      </div>
    </div>
  </Teleport>
</template>
```

Sử dụng linh hoạt:

```vue
<!-- Simple usage -->
<Modal :show="showModal" @close="showModal = false">
  <p>Nội dung modal</p>
</Modal>

<!-- Custom header + footer -->
<Modal :show="showModal" @close="showModal = false">
  <template #header>
    <h3>🚀 Tiêu đề riêng</h3>
  </template>

  <p>Nội dung modal phức tạp...</p>
  <input v-model="something" />

  <template #footer>
    <button @click="cancel">Hủy</button>
    <button @click="confirm" class="primary">Lưu</button>
  </template>
</Modal>
```

Đây là pattern bạn dùng **mọi ngày** khi build UI library.

### Pattern: Layout wrapper

```vue
<!-- PageLayout.vue -->
<template>
  <div class="page">
    <header>
      <slot name="header">
        <h1>Default page title</h1>
      </slot>
    </header>

    <nav v-if="$slots.sidebar" class="sidebar">
      <slot name="sidebar" />
    </nav>

    <main>
      <slot />
    </main>

    <footer>
      <slot name="footer">
        <p>© 2026</p>
      </slot>
    </footer>
  </div>
</template>
```

Mỗi page dùng layout này, customize từng phần qua slot.

### So sánh với Blazor RenderFragment

```razor
@* MyCard.razor *@
<article class="card">
  <header>@HeaderContent</header>
  <main>@ChildContent</main>
  <footer>@FooterContent</footer>
</article>

@code {
    [Parameter] public RenderFragment HeaderContent { get; set; }
    [Parameter] public RenderFragment ChildContent { get; set; }
    [Parameter] public RenderFragment FooterContent { get; set; }
}
```

```razor
<MyCard>
  <HeaderContent>
    <h3>Title</h3>
  </HeaderContent>
  <ChildContent>
    <p>Body</p>
  </ChildContent>
  <FooterContent>
    <button>OK</button>
  </FooterContent>
</MyCard>
```

```vue
<MyCard>
  <template #header><h3>Title</h3></template>
  <p>Body</p>
  <template #footer><button>OK</button></template>
</MyCard>
```

Cùng concept. Scoped slot ≈ `RenderFragment<T>`.

## Code mẫu

### `src/components/BaseModal.vue`

```vue
<script setup>
import { useSlots } from 'vue';

defineProps({
  show: Boolean,
  closeOnOverlay: { type: Boolean, default: true },
  size: { type: String, default: 'md' },
});

const emit = defineEmits(['close']);
const slots = useSlots();
</script>

<template>
  <Teleport to="body">
    <Transition name="fade">
      <div
        v-if="show"
        class="overlay"
        @click="closeOnOverlay && emit('close')"
      >
        <div
          :class="['modal', `modal--${size}`]"
          @click.stop
        >
          <header v-if="slots.header || $attrs.title" class="modal-header">
            <slot name="header">
              <h3>{{ $attrs.title || 'Dialog' }}</h3>
            </slot>
            <button @click="emit('close')" class="close-btn">×</button>
          </header>

          <main class="modal-body">
            <slot />
          </main>

          <footer v-if="slots.footer" class="modal-footer">
            <slot name="footer" />
          </footer>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<style scoped>
.overlay {
  position: fixed; inset: 0; background: rgba(0,0,0,0.5);
  display: flex; align-items: center; justify-content: center; z-index: 1000;
}
.modal {
  background: white; border-radius: 8px; max-height: 90vh; overflow: auto;
  box-shadow: 0 20px 50px rgba(0,0,0,0.2);
}
.modal--sm { width: 90%; max-width: 320px; }
.modal--md { width: 90%; max-width: 500px; }
.modal--lg { width: 90%; max-width: 800px; }

.modal-header {
  display: flex; justify-content: space-between; align-items: center;
  padding: 16px; border-bottom: 1px solid #e5e7eb;
}
.modal-header h3 { margin: 0; }
.close-btn { background: none; border: none; font-size: 24px; cursor: pointer; color: #9ca3af; }

.modal-body { padding: 16px; }
.modal-footer {
  display: flex; justify-content: flex-end; gap: 8px;
  padding: 16px; border-top: 1px solid #e5e7eb;
}

.fade-enter-active, .fade-leave-active { transition: opacity 0.2s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>
```

### `src/components/DataTable.vue` (scoped slot)

```vue
<script setup>
defineProps({
  columns: {
    type: Array,
    required: true,
    // [{ key: 'name', label: 'Tên', width: '200px' }, ...]
  },
  items: { type: Array, required: true },
  rowKey: { type: String, default: 'id' },
});
</script>

<template>
  <table class="data-table">
    <thead>
      <tr>
        <th v-for="col in columns" :key="col.key" :style="{ width: col.width }">
          <slot :name="`header-${col.key}`" :column="col">
            {{ col.label }}
          </slot>
        </th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(item, i) in items" :key="item[rowKey]">
        <td v-for="col in columns" :key="col.key">
          <!-- Slot cho cột này, hoặc default render -->
          <slot
            :name="`cell-${col.key}`"
            :item="item"
            :value="item[col.key]"
            :index="i"
          >
            {{ item[col.key] }}
          </slot>
        </td>
      </tr>
      <tr v-if="items.length === 0">
        <td :colspan="columns.length" class="empty">
          <slot name="empty">Không có dữ liệu</slot>
        </td>
      </tr>
    </tbody>
  </table>
</template>

<style scoped>
.data-table { width: 100%; border-collapse: collapse; }
.data-table th, .data-table td { padding: 8px 12px; text-align: left; border-bottom: 1px solid #e5e7eb; }
.data-table thead { background: #f3f4f6; }
.empty { text-align: center; color: #9ca3af; padding: 24px; }
</style>
```

### `App.vue` demo

```vue
<script setup>
import { ref } from 'vue';
import BaseModal from './components/BaseModal.vue';
import DataTable from './components/DataTable.vue';

// Modal demos
const showSimple = ref(false);
const showCustom = ref(false);
const showConfirm = ref(false);

// DataTable demo
const userColumns = [
  { key: 'id', label: '#', width: '60px' },
  { key: 'name', label: 'Tên' },
  { key: 'email', label: 'Email' },
  { key: 'status', label: 'Trạng thái', width: '120px' },
  { key: 'actions', label: 'Thao tác', width: '120px' },
];

const users = ref([
  { id: 1, name: 'Nguyễn An', email: 'an@vhec.vn', status: 'active' },
  { id: 2, name: 'Trần Bình', email: 'binh@vhec.vn', status: 'pending' },
  { id: 3, name: 'Lê Cường', email: 'cuong@vhec.vn', status: 'inactive' },
]);

const statusVariants = {
  active: { label: '✅ Active', color: '#16a34a' },
  pending: { label: '⏳ Pending', color: '#f59e0b' },
  inactive: { label: '❌ Inactive', color: '#ef4444' },
};
</script>

<template>
  <main>
    <h1>Slot Demo</h1>

    <h2>1. Simple modal (chỉ default slot)</h2>
    <button @click="showSimple = true">Mở simple modal</button>
    <BaseModal :show="showSimple" title="Đơn giản" @close="showSimple = false">
      <p>Đây là modal với chỉ default slot. Header được auto từ attribute title.</p>
    </BaseModal>

    <h2>2. Custom modal (named slots)</h2>
    <button @click="showCustom = true">Mở custom modal</button>
    <BaseModal :show="showCustom" size="lg" @close="showCustom = false">
      <template #header>
        <div>
          <h3>🚀 Welcome</h3>
          <small>Modal với header và footer custom</small>
        </div>
      </template>

      <div>
        <p>Phần body có thể chứa bất kỳ content nào:</p>
        <input type="text" placeholder="Nhập gì đó..." />
        <ul>
          <li>Item 1</li>
          <li>Item 2</li>
        </ul>
      </div>

      <template #footer>
        <button @click="showCustom = false">Cancel</button>
        <button @click="showCustom = false" class="primary">Save</button>
      </template>
    </BaseModal>

    <h2>3. Confirm dialog</h2>
    <button @click="showConfirm = true">Xóa item</button>
    <BaseModal :show="showConfirm" size="sm" @close="showConfirm = false">
      <template #header>
        <h3 style="color: #ef4444">⚠ Xác nhận xóa</h3>
      </template>

      <p>Bạn chắc chắn muốn xóa? Hành động này không thể hoàn tác.</p>

      <template #footer>
        <button @click="showConfirm = false">Hủy</button>
        <button @click="alert('Đã xóa!'); showConfirm = false" class="danger">
          Xóa
        </button>
      </template>
    </BaseModal>

    <h2>4. Data table với scoped slot</h2>
    <DataTable :columns="userColumns" :items="users">
      <!-- Custom render cho cột status -->
      <template #cell-status="{ value }">
        <span :style="{ color: statusVariants[value]?.color }">
          {{ statusVariants[value]?.label || value }}
        </span>
      </template>

      <!-- Custom render cho cột actions -->
      <template #cell-actions="{ item }">
        <button @click="alert(`Edit ${item.name}`)">✏</button>
        <button @click="alert(`Delete ${item.name}`)">🗑</button>
      </template>

      <!-- Custom empty state -->
      <template #empty>
        <p>📭 Chưa có user nào. <a href="#">Tạo user mới</a></p>
      </template>
    </DataTable>
  </main>
</template>

<style scoped>
main { max-width: 800px; margin: 0 auto; padding: 24px; font-family: system-ui, sans-serif; }
h2 { color: #2563eb; margin-top: 24px; }
button { padding: 8px 16px; margin: 4px; cursor: pointer; }
button.primary { background: #2563eb; color: white; border: none; border-radius: 4px; }
button.danger { background: #ef4444; color: white; border: none; border-radius: 4px; }
</style>
```

Chạy → bạn có 3 modal khác nhau (cùng component, content khác hẳn) + 1 table render flexibility.

## Thực hành

### Bài 1 — Warm-up: Card với 3 slot (~15 phút)

Tạo `Card.vue` với 3 slot: `image` (top), default (body), `actions` (bottom). Test với 2 use case khác nhau.

### Bài 2 — Bài chính: Reusable List component (~40 phút)

Tạo `ItemList.vue` với scoped slot:

```vue
<script setup>
defineProps({
  items: { type: Array, required: true },
  keyField: { type: String, default: 'id' },
  loading: Boolean,
  error: String,
});
</script>

<template>
  <div class="item-list">
    <div v-if="loading" class="state state--loading">
      <slot name="loading">⏳ Loading...</slot>
    </div>

    <div v-else-if="error" class="state state--error">
      <slot name="error" :error="error">❌ {{ error }}</slot>
    </div>

    <div v-else-if="items.length === 0" class="state state--empty">
      <slot name="empty">📭 Không có dữ liệu</slot>
    </div>

    <ul v-else>
      <li v-for="(item, index) in items" :key="item[keyField]">
        <slot :item="item" :index="index" />
      </li>
    </ul>
  </div>
</template>
```

Sử dụng với data khác nhau:

```vue
<!-- Use case 1: User list -->
<ItemList :items="users" :loading="usersLoading">
  <template #default="{ item }">
    <img :src="item.avatar" />
    <strong>{{ item.name }}</strong>
    <small>{{ item.email }}</small>
  </template>

  <template #empty>
    <p>Không có user. <button @click="addUser">Thêm</button></p>
  </template>
</ItemList>

<!-- Use case 2: Product list (cùng component) -->
<ItemList :items="products" :error="productsError">
  <template #default="{ item, index }">
    <span>#{{ index + 1 }}</span>
    <h4>{{ item.name }}</h4>
    <p class="price">{{ item.price }}đ</p>
  </template>

  <template #error="{ error }">
    <p style="color: red">Lỗi: {{ error }}</p>
    <button @click="retry">Thử lại</button>
  </template>
</ItemList>
```

→ Cùng `ItemList`, hiển thị 2 loại data hoàn toàn khác. Đó là sức mạnh scoped slot.

### Bài 3 — Thử thách: Tab system (optional)

Tạo `TabContainer.vue` và `TabPanel.vue`:

```vue
<TabContainer v-model:active="currentTab">
  <TabPanel name="profile" label="Profile">
    <UserProfile />
  </TabPanel>
  <TabPanel name="orders" label="Đơn hàng">
    <OrderList />
  </TabPanel>
  <TabPanel name="settings" label="Cài đặt">
    <SettingsForm />
  </TabPanel>
</TabContainer>
```

Yêu cầu:
- `TabContainer` render tabs header + body từ children TabPanels.
- Active panel hiển thị, others ẩn.
- Click tab header → đổi active.

Gợi ý: dùng `useSlots()` để lấy thông tin các TabPanel con.

## Tự kiểm tra

- [ ] Tôi dùng `<slot />` cho default slot.
- [ ] Tôi dùng `<slot name="x" />` cho named slot và `#x` trong cha.
- [ ] Tôi viết được scoped slot với `<slot :data="..." />` và `#default="{ data }"`.
- [ ] Tôi dùng fallback content cho slot mặc định.
- [ ] Tôi kiểm tra slot tồn tại với `useSlots()`.
- [ ] Tôi thiết kế được Modal/Card với named slot.
- [ ] Tôi hiểu khi nào prop, khi nào slot.

## Tham khảo

- Slots: <https://vuejs.org/guide/components/slots.html>
- Scoped slots: <https://vuejs.org/guide/components/slots.html#scoped-slots>
- useSlots: <https://vuejs.org/api/composition-api-helpers.html#useslots-useattrs>

---

⬅ [Bài 2: Emit event](./02-emit-event-tu-con-len-cha.md) &nbsp;|&nbsp; ➡ [Bài 4: provide/inject — Dependency Injection](./04-provide-inject-dependency-injection.md)
