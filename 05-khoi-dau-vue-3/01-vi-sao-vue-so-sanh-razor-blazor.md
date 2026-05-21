# Giai đoạn 5 - Bài 1: Vì sao chọn Vue 3, so sánh với Razor / Blazor

## Mục tiêu

Đây là bài "định hướng tư duy" cho cả phần Vue. Sau bài này bạn sẽ:

- Hiểu **Vue 3 là gì**, vị trí của nó trong hệ sinh thái FE (so với React, Angular).
- Trả lời được câu **"Vì sao chọn Vue cho dev .NET"** một cách thuyết phục.
- So sánh **Vue ↔ Razor Pages ↔ Blazor** — về kiến trúc, render, deployment.
- Có bản đồ rõ ràng giữa các khái niệm Vue và Blazor.
- Hiểu khái niệm **SPA (Single Page Application)** và **reactivity** — hai khái niệm cốt lõi.
- Sẵn sàng tinh thần để cài đặt môi trường ở Bài 2.

## Lý thuyết

### 1. Vue 3 là gì?

**Vue.js** (gọi tắt **Vue**) là 1 framework JavaScript để xây dựng giao diện người dùng (UI). Tạo bởi **Evan You** năm 2014 (cựu Google dev). Hiện là 1 trong 3 framework FE phổ biến nhất thế giới, cùng React và Angular.

**Vue 3** ra mắt 2020, viết lại hoàn toàn từ Vue 2:
- Hỗ trợ TypeScript native.
- API mới: **Composition API** (đẹp hơn Options API cũ).
- Performance gấp đôi.
- Bundle nhỏ hơn 41%.

Khóa này dạy **Vue 3 với Composition API + `<script setup>`** — pattern hiện đại nhất (2026).

### 2. So sánh 3 framework FE chính

| | **Vue 3** | React | Angular |
|---|---|---|---|
| Người tạo | Evan You (cá nhân) | Facebook/Meta | Google |
| Curve học | **Thấp** (dễ) | Trung bình | Cao (steep) |
| Template syntax | Gần HTML, dễ đọc | JSX (HTML trong JS) | HTML + Angular directives |
| State management | Pinia (chính thức) | Redux / Zustand (3rd party) | NgRx (gắn liền) |
| Routing | Vue Router | React Router | Built-in |
| Cộng đồng | Lớn (~250k★) | Rất lớn (~230k★) | Lớn |
| Vacancy market | Tốt | Rất tốt | Trung bình |
| TypeScript | Hỗ trợ tốt | Hỗ trợ tốt | Bắt buộc TS |
| File structure | **Single File Component** (.vue) | JSX/TSX trong 1 file | HTML+TS+CSS riêng 3 file |
| Style | Vue rất "tự nhiên" với HTML truyền thống | Logic JS-heavy | Enterprise-style, opinionated |

### 3. Vì sao Vue cho dev .NET? — 7 lý do

#### ① Template syntax gần Razor/HTML

```vue
<!-- Vue -->
<template>
  <div v-if="isLoggedIn">
    Welcome, {{ user.name }}!
  </div>
  <button @click="logout">Logout</button>
</template>
```

```razor
@* Razor *@
<div>
  @if (isLoggedIn)
  {
    <text>Welcome, @user.Name!</text>
  }
  <button @onclick="Logout">Logout</button>
</div>
```

→ **Cú pháp tương đồng**: dùng `{{ }}` / `@`, có directive thay vì attribute. Dev Razor học Vue cực nhanh.

So với React (JSX):

```jsx
// React - HTML trong JS, syntax JS chiếm chủ đạo
{isLoggedIn && <div>Welcome, {user.name}!</div>}
<button onClick={logout}>Logout</button>
```

→ JSX trộn JS + HTML khiến dev quen Razor thấy lạ. Vue giữ HTML là HTML.

#### ② Composition API giống dependency injection

```javascript
// Vue Composition API
import { ref, computed, onMounted } from 'vue';
import { useUserStore } from '@/stores/user';

const userStore = useUserStore();
const count = ref(0);
const doubled = computed(() => count.value * 2);

onMounted(() => fetchData());
```

```csharp
// Blazor
[Inject] private IUserService UserService { get; set; }

private int count = 0;
private int doubled => count * 2;

protected override async Task OnInitializedAsync()
{
    await FetchData();
}
```

Cả 2 đều dùng **inject service + lifecycle hooks**. Cùng tư duy.

#### ③ Single File Component giống Razor Component

`.vue` file đóng gói 3 phần:

```vue
<script setup>
// Logic (giống @code của Blazor)
import { ref } from 'vue';
const count = ref(0);
</script>

<template>
  <!-- HTML (giống phần markup Razor) -->
  <button @click="count++">{{ count }}</button>
</template>

<style scoped>
/* CSS scoped chỉ ảnh hưởng component này (giống .razor.css) */
button { color: blue; }
</style>
```

```razor
@* Login.razor *@
@code {
    private int count = 0;
}

<button @onclick="() => count++">@count</button>

@* Login.razor.css *@
button { color: blue; }
```

→ Tổ chức tương tự. Vue dùng 1 file thay vì 2 — gọn hơn.

#### ④ Tooling tốt và rõ

| Trong .NET | Trong Vue |
|---|---|
| Visual Studio | VS Code + Volar |
| dotnet new | `npm create vue@latest` |
| dotnet run | `npm run dev` |
| dotnet build | `npm run build` |
| dotnet test | `npm test` (Vitest) |
| MSBuild | Vite |
| NuGet | npm/pnpm |
| Razor compiler | Vite + `@vue/compiler-sfc` |

→ Bạn vẫn dùng terminal commands quen thuộc, chỉ đổi tên.

#### ⑤ Vue ecosystem là 1 family — không lo chọn lib

Vue có **bộ chính thức**:

- **Vue Router** — routing chính thức.
- **Pinia** — state management chính thức.
- **Vite** — build tool chính thức.
- **Vitest** — testing chính thức.
- **VueUse** — composables library official.

→ Không phải đau đầu chọn giữa nhiều options như React (Redux vs Zustand vs Jotai...). Mở project Vue mới: cài Vue + Router + Pinia là **xong**.

#### ⑥ Reactivity tự động — không cần `setState`/`OnPropertyChanged`

```javascript
// Vue
const count = ref(0);
count.value++;       // → UI tự cập nhật
```

```jsx
// React
const [count, setCount] = useState(0);
setCount(count + 1); // phải gọi setter
```

```csharp
// Blazor (cần StateHasChanged trong một số case)
count++;
StateHasChanged();
```

Vue có hệ thống reactivity thông minh nhất hiện nay (sẽ học GĐ6 Bài 5).

#### ⑦ Phù hợp với mô hình .NET API + SPA

Stack phổ biến cho dev fullstack .NET:

```
┌─────────────────┐         ┌─────────────────┐
│  Vue 3 SPA      │   HTTP  │  ASP.NET API   │
│  (port 5173)    │ ←─────→ │  (port 5000)   │
│  - Vite dev     │   JSON  │  - EF Core     │
│  - axios calls  │   JWT   │  - JWT auth    │
└─────────────────┘         └─────────────────┘
```

Đây cũng là project tổng kết khóa học (GĐ10).

### 4. SPA — Single Page Application là gì?

#### Trang web truyền thống (MPA — Multi Page Application)

```
User click link → browser tải HTML mới từ server → render lại toàn trang
```

Mỗi click reload toàn bộ trang. UX chậm, blink trắng giữa trang.

ASP.NET Razor Pages, MVC truyền thống là MPA.

#### SPA

```
Lần đầu: tải 1 HTML + JS bundle.
Sau đó: click link → JS thay đổi DOM, không reload.
        Cần data mới → fetch JSON từ API.
```

Vue (React, Angular) là SPA. UX mượt hơn nhiều — như app native.

Trade-off:
- ✅ UX mượt, không blink.
- ✅ FE - BE tách bạch (cùng API có thể dùng cho web/mobile/...).
- ❌ Initial load chậm hơn (phải tải JS).
- ❌ SEO khó hơn (cần SSR — Nuxt).

#### So với Blazor

Blazor có 2 mode:

- **Blazor Server**: render trên server, gửi DOM diff qua SignalR.
- **Blazor WebAssembly**: compile C# thành WASM, chạy trên browser.

Vue SPA tương tự **Blazor WASM** về kiến trúc: client-side render, gọi API.

### 5. Reactivity — Khái niệm cốt lõi

**Reactivity** = "data đổi → UI tự cập nhật".

Trước reactivity, mỗi khi data đổi phải tự gọi DOM update:

```javascript
// Cách cũ
let count = 0;
const display = document.getElementById('count');

function increment() {
  count++;
  display.textContent = count;   // tự update
}
```

Với Vue:

```vue
<script setup>
import { ref } from 'vue';
const count = ref(0);
</script>

<template>
  <button @click="count++">{{ count }}</button>
</template>
```

Không hề viết DOM update — Vue làm tự động. Khi `count.value` đổi, mọi nơi dùng `count` trong template tự re-render.

Tương tự `INotifyPropertyChanged` trong WPF/MVVM — nhưng tự động không cần code.

### 6. Bản đồ chi tiết: Vue ↔ Blazor

| Khái niệm Vue 3 | Tương đương Blazor |
|---|---|
| `.vue` file | `.razor` + `.razor.cs` + `.razor.css` |
| `<script setup>` block | `@code { ... }` block |
| `<template>` block | Razor markup |
| `<style scoped>` | `.razor.css` (CSS isolation) |
| `ref()` reactive variable | Component field/property |
| `computed()` | Computed property `get => ...` |
| `watch()` | `protected override void OnParametersSet` |
| `props` (component param) | `[Parameter]` attribute |
| `emit` (custom event) | `EventCallback` |
| `slot` | `RenderFragment` |
| `provide` / `inject` | DI: `[Inject]` |
| `onMounted` lifecycle | `OnInitializedAsync` |
| `onUnmounted` | `Dispose()` |
| Vue Router `<router-link>` | `<NavLink>` |
| Vue Router `<router-view>` | `<Router>` + page system |
| Pinia store | Singleton service via DI |
| `useFetch` composable | Inject `HttpClient` service |
| `createApp(App).mount(...)` | `WebApplication.CreateBuilder` + `.MapRazorComponents<App>()` |
| `npm run dev` | `dotnet run` |
| `vite.config.js` | `Program.cs` config |

→ Mọi khái niệm Blazor đều có equivalent trong Vue.

### 7. Khi nào KHÔNG dùng Vue?

- Trang web nhỏ vài file HTML tĩnh (chỉ cần HTML/CSS thuần — đừng over-engineer).
- Cần SEO ưu tiên cao + không muốn Nuxt → dùng MPA truyền thống.
- Team chỉ biết .NET muốn ít công nghệ → Blazor Server có thể đủ.

Khi nào nên dùng Vue?

- App tương tác cao: dashboard, admin panel, social feed.
- Mobile-first / PWA.
- Khi muốn FE/BE tách hẳn, BE chỉ là REST API.
- Khi cần fast iteration UX (Vue Router code-split + Vite HMR cực nhanh).

## Mô tả & Giải thích

### Roadmap khóa Vue (GĐ5-10)

```
GĐ5: Khởi đầu Vue ─────► Cài đặt, tạo project, hiểu cấu trúc, mount app
GĐ6: Vue Core    ─────► Template, directive, reactivity, lifecycle
GĐ7: Components  ─────► Props/emit, slot, composable, validation
GĐ8: Vue Router  ─────► Multi-page, dynamic route, auth guard
GĐ9: Pinia       ─────► State management toàn app
GĐ10: API & Project ─► axios + JWT + Blog App tổng kết
```

Mỗi GĐ build trực tiếp lên cái trước. Đừng nhảy cóc.

### Sự khác biệt tư duy lớn nhất

Khi viết Razor/Blazor, bạn nghĩ:

> "Tôi muốn hiển thị X — viết HTML cho X. Khi user click, tôi gọi method để đổi state, rồi render lại."

Khi viết Vue, bạn nghĩ:

> "State của tôi là ABC. Template **mô tả** UI dựa trên state ABC. Khi ABC đổi, UI tự đồng bộ."

→ Tư duy **declarative** (khai báo) thay vì **imperative** (mệnh lệnh). Mất 1-2 tuần để chuyển. Sau đó không quay lại.

### Pitfall của dev .NET mới học Vue

1. **Hay sửa DOM trực tiếp**: dev quen jQuery/code-behind hay `document.querySelector`. Trong Vue, **đừng sửa DOM**. Đổi state → Vue lo phần còn lại.

2. **Quên `.value` của `ref`**: 99% bug đầu tiên. `const count = ref(0)` → trong JS phải `count.value++`. Sẽ học GĐ6.

3. **Mutate prop**: con không được sửa props của cha (giống Blazor `[Parameter]`).

4. **Để mọi thứ trong 1 file `App.vue`**: phải tách component sớm khi file >200 dòng.

5. **Không tận dụng Composition API**: tạo composable cho logic dùng lại — như extension method/service class.

### Roadmap nghề nghiệp sau khóa này

Hoàn thành khóa = bạn:
- Có thể build SPA Vue 3 full-stack.
- Hiểu nguyên lý — tự học React, Angular cũng dễ.
- Đủ skill để **apply junior FE / fullstack** position.

Sau khóa, để lên mid-level:
- Học **TypeScript** (1-2 tuần — bạn sẽ thấy quen vì giống C#).
- Học **Nuxt 3** (SSR cho Vue — như Next.js cho React).
- Học **Tailwind CSS** (utility-first CSS framework).
- Học **testing** với Vitest + Vue Test Utils.

## Code mẫu

Bài này thuần lý thuyết. Nhưng để cho cảm nhận, hãy đọc đoạn code Vue 3 mẫu sau và để ý sự tương đồng với Blazor:

```vue
<!-- Counter.vue -->
<script setup>
import { ref, computed, onMounted } from 'vue';

// Props (giống [Parameter] của Blazor)
const props = defineProps({
  initial: { type: Number, default: 0 },
});

// Emit event ra cha (giống EventCallback)
const emit = defineEmits(['changed']);

// Reactive state (giống field private)
const count = ref(props.initial);

// Computed (giống get-only property)
const doubled = computed(() => count.value * 2);

// Methods (giống method trong @code)
function increment() {
  count.value++;
  emit('changed', count.value);
}

// Lifecycle (giống OnInitializedAsync)
onMounted(() => {
  console.log('Component đã mount');
});
</script>

<template>
  <div class="counter">
    <h3>Count: {{ count }}</h3>
    <p>Doubled: {{ doubled }}</p>
    <button @click="increment">+</button>
    <button @click="count = 0">Reset</button>
  </div>
</template>

<style scoped>
.counter {
  padding: 16px;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
}
button {
  padding: 8px 16px;
  margin-right: 8px;
}
</style>
```

Component Blazor tương đương:

```razor
@* Counter.razor *@
<div class="counter">
  <h3>Count: @count</h3>
  <p>Doubled: @doubled</p>
  <button @onclick="Increment">+</button>
  <button @onclick="() => count = 0">Reset</button>
</div>

@code {
    [Parameter] public int Initial { get; set; } = 0;
    [Parameter] public EventCallback<int> OnChanged { get; set; }

    private int count;
    private int doubled => count * 2;

    protected override void OnInitialized()
    {
        count = Initial;
        Console.WriteLine("Component đã init");
    }

    private async Task Increment()
    {
        count++;
        await OnChanged.InvokeAsync(count);
    }
}
```

→ Bạn thấy 2 đoạn code này gần như 1-1 ánh xạ nhau. Vue chỉ đổi tên một số khái niệm. Đó là tin tốt: bạn không bắt đầu lại từ con số 0 — bạn đã có kiến thức nền.

## Thực hành

### Bài 1 — Khám phá Vue trên Playground (~15 phút)

Vào **Vue SFC Playground** (online, không cần cài gì):

→ <https://play.vuejs.org/>

Trang này cho phép viết Vue 3 component và xem ngay trong browser.

Thử:

1. Đọc code mẫu sẵn có. Tăng/giảm `count` ở dòng `const count = ref(0)`. Save (Ctrl+S) — xem UI cập nhật.
2. Đổi thành 2 button (`+` và `-`) thay vì 1 button.
3. Thêm 1 `<input v-model="name">` và `<p>Hello, {{ name }}</p>`. Gõ vào ô → text tự đổi.
4. Tạo computed: `const reversed = computed(() => name.split('').reverse().join(''))` — hiển thị `<p>Reversed: {{ reversed }}</p>`.

Đừng lo chưa hiểu mọi thứ — bài tiếp theo sẽ giải thích. Mục đích là **cảm nhận** Vue.

### Bài 2 — Ghi chú so sánh (~20 phút)

Mở 1 file `vue-vs-blazor.md`. Viết:

1. 5 khái niệm Vue tương đương cái nào trong Blazor (theo bảng trên).
2. Trả lời (bằng câu của bạn, không copy):
   - "SPA khác MPA thế nào?"
   - "Reactivity là gì, vì sao quan trọng?"
   - "Vì sao Vue gần Razor hơn React?"
3. Liệt kê 3 điều bạn LO LẮNG khi học Vue. (Sẽ check lại cuối khóa xem có còn lo không.)

### Bài 3 — Đọc Vue docs (optional)

Đọc nhanh trang chủ Vue: <https://vuejs.org/>

- Đọc section "Why Vue?".
- Xem video "What is Vue?" (~5 phút).
- Đọc qua trang Examples → click 2-3 example để xem cách Vue trông như thế nào.

Không cần hiểu hết — chỉ làm quen với "look & feel".

## Tự kiểm tra

- [ ] Tôi giải thích được Vue 3 là gì và vị trí so với React/Angular.
- [ ] Tôi nắm ít nhất 3 lý do dev .NET nên chọn Vue.
- [ ] Tôi phân biệt được MPA và SPA.
- [ ] Tôi hiểu khái niệm reactivity.
- [ ] Tôi có bản đồ Vue ↔ Blazor cơ bản.
- [ ] Tôi đã thử Vue Playground và thấy cú pháp không xa lạ.
- [ ] Tôi biết roadmap GĐ5-10 sẽ học gì.

## Tham khảo

- Vue.js docs (chính thức): <https://vuejs.org/>
- Vue 3 Why: <https://vuejs.org/guide/introduction.html>
- Vue Playground: <https://play.vuejs.org/>
- Evan You — Creator interview (YouTube nhiều): tìm "Evan You Vue.js"
- "Why I use Vue" blogs: search Google
- State of JS 2024 (so sánh framework): <https://stateofjs.com/>

---

⬅ [Giai đoạn 4 - Bài 5: Fetch API](../04-javascript-hien-dai-va-dom/05-fetch-api-goi-http.md) &nbsp;|&nbsp; ➡ [Bài 2: Cài Node, VS Code, extension](./02-cai-dat-node-vscode-extension.md)
