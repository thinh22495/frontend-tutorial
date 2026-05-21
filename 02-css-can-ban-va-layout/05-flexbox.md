# Giai đoạn 2 - Bài 5: Flexbox — layout 1 chiều

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **Flexbox là gì** và khi nào dùng (layout 1 chiều — hàng hoặc cột).
- Phân biệt vai trò **flex container** (cha) và **flex item** (con).
- Sử dụng thành thạo các thuộc tính container: `display`, `flex-direction`, `justify-content`, `align-items`, `flex-wrap`, `gap`.
- Sử dụng các thuộc tính item: `flex-grow`, `flex-shrink`, `flex-basis`, shorthand `flex`, `align-self`, `order`.
- Giải quyết được các bài toán layout kinh điển: navbar 2 đầu, card grid responsive, sidebar + main, centering tuyệt đối.

## Lý thuyết

### 1. Flexbox là gì?

**Flexbox** (Flexible Box Layout) là 1 hệ thống layout **1 chiều** của CSS:

- "1 chiều" = các con xếp theo **1 hàng** (row) hoặc **1 cột** (column) duy nhất.
- Tự động tính kích thước, khoảng cách, căn lề cho các con.
- Đặc biệt mạnh cho **navbar, toolbar, danh sách card** — bất kỳ thứ gì "xếp 1 chiều".

Trước khi có Flexbox (2013), người ta dùng `float` và `inline-block` đầy bug. Flexbox là cách hiện đại, chuẩn.

> **Nguyên tắc vàng**: chỉ cần thêm `display: flex` cho **cha**, các **con** lập tức xếp ngang.

### 2. Container vs Item

Flexbox có 2 vai trò:

```html
<div class="container">       <!-- FLEX CONTAINER (cha) -->
  <div>Item 1</div>           <!-- FLEX ITEM (con) -->
  <div>Item 2</div>
  <div>Item 3</div>
</div>
```

```css
.container {
  display: flex;              /* ← KHAI BÁO container */
}
```

- Thuộc tính có **chữ "flex-"** đặt cho **container** (cha) thường ảnh hưởng đến **bố cục chung**: hướng, căn lề, wrap.
- Thuộc tính `flex-grow`/`flex-shrink`/`flex-basis`/`align-self`/`order` đặt cho **item** (con) — kiểm soát từng con cụ thể.

### 3. Thuộc tính của CONTAINER

#### `display: flex` vs `display: inline-flex`

```css
.container { display: flex; }         /* container block-level */
.container { display: inline-flex; }  /* container inline-level */
```

Khi nào dùng `inline-flex`? Hiếm — khi bạn muốn container nằm cùng dòng với text khác. 99% trường hợp dùng `flex`.

#### `flex-direction` — hướng chính (main axis)

```css
.container { flex-direction: row; }            /* mặc định - trái sang phải */
.container { flex-direction: row-reverse; }    /* phải sang trái */
.container { flex-direction: column; }         /* trên xuống dưới */
.container { flex-direction: column-reverse; } /* dưới lên trên */
```

Khi `flex-direction: row` (mặc định):
- **Main axis** = trục ngang.
- **Cross axis** = trục dọc.

Khi `flex-direction: column`:
- **Main axis** = trục dọc.
- **Cross axis** = trục ngang.

**Tất cả thuộc tính `justify-*` áp lên main axis. Tất cả thuộc tính `align-*` áp lên cross axis.**

Đây là điểm rối nhất khi mới học — nhớ kỹ.

#### `justify-content` — căn theo MAIN axis

Với `flex-direction: row` (mặc định) — căn ngang:

```css
.container { justify-content: flex-start; }    /* dồn về đầu (mặc định) */
.container { justify-content: flex-end; }      /* dồn về cuối */
.container { justify-content: center; }        /* căn giữa */
.container { justify-content: space-between; } /* phân tán, đầu-cuối sát cạnh */
.container { justify-content: space-around; }  /* phân tán, có gap đều */
.container { justify-content: space-evenly; }  /* phân tán, gap thật sự đều */
```

Trực quan với 3 items:

```
flex-start:    [1][2][3]_______________
flex-end:      _______________[1][2][3]
center:        _______[1][2][3]_______
space-between: [1]_____[2]_____[3]
space-around:  __[1]___[2]___[3]__
space-evenly:  ___[1]___[2]___[3]___
```

#### `align-items` — căn theo CROSS axis

Với `flex-direction: row`, đây là căn dọc:

```css
.container { align-items: stretch; }     /* mặc định - kéo dài full chiều cao */
.container { align-items: flex-start; }  /* dồn lên trên */
.container { align-items: flex-end; }    /* dồn xuống dưới */
.container { align-items: center; }      /* căn giữa dọc */
.container { align-items: baseline; }    /* căn theo baseline của text */
```

#### `flex-wrap` — cho phép xuống dòng

```css
.container { flex-wrap: nowrap; }    /* mặc định - KHÔNG xuống dòng, items có thể bị nén */
.container { flex-wrap: wrap; }      /* xuống dòng khi hết chỗ */
.container { flex-wrap: wrap-reverse;}/* xuống dòng nhưng từ dưới lên */
```

Rất quan trọng cho responsive — khi màn hình hẹp, items tự xuống hàng mới.

#### `align-content` — căn nhiều hàng (chỉ áp khi có `flex-wrap: wrap`)

```css
.container {
  flex-wrap: wrap;
  align-content: flex-start;     /* các hàng dồn lên trên */
  align-content: center;
  align-content: space-between;
  align-content: stretch;        /* mặc định */
}
```

Phân biệt với `align-items`:
- `align-items`: căn **từng item** trong 1 hàng theo cross axis.
- `align-content`: căn **các hàng** trong toàn container (khi đã wrap).

#### `gap` — khoảng cách giữa items (TUYỆT VỜI)

```css
.container {
  display: flex;
  gap: 16px;                /* khoảng cách đều giữa items */
  gap: 16px 8px;            /* row-gap column-gap */
  row-gap: 16px;
  column-gap: 8px;
}
```

Không cần dùng `margin` để tạo khoảng cách nữa — `gap` đơn giản, không gây margin collapsing.

#### Shorthand `flex-flow`

```css
.container { flex-flow: row wrap; }      /* flex-direction + flex-wrap */
.container { flex-flow: column nowrap; }
```

### 4. Thuộc tính của ITEM

#### `flex-grow` — chia phần dư

```css
.item { flex-grow: 1; }   /* item này được "nở rộng" để lấp khoảng trống */
.item { flex-grow: 0; }   /* mặc định - không nở */
.item { flex-grow: 2; }   /* nở gấp đôi item có flex-grow: 1 */
```

Ví dụ:

```html
<div class="row" style="display:flex">
  <div>A</div>                                <!-- flex-grow: 0 (mặc định) -->
  <div style="flex-grow: 1">B</div>           <!-- chiếm hết phần còn lại -->
  <div>C</div>
</div>
```

#### `flex-shrink` — thu nhỏ khi thiếu chỗ

```css
.item { flex-shrink: 1; }   /* mặc định - cho phép co lại */
.item { flex-shrink: 0; }   /* KHÔNG co - giữ nguyên kích thước, dù tràn */
```

`flex-shrink: 0` rất hữu ích cho icon/button không muốn bị bóp lại.

#### `flex-basis` — kích thước ban đầu trước khi grow/shrink

```css
.item { flex-basis: 200px; }
.item { flex-basis: 30%; }
.item { flex-basis: auto; }    /* mặc định - lấy theo width/content */
```

Đây là "starting size" của item, từ đó mới tính grow/shrink.

#### Shorthand `flex` — dùng đầy nhất

```css
.item { flex: 1; }              /* = flex: 1 1 0% - chia đều phần còn lại */
.item { flex: 0 0 200px; }      /* = grow:0 shrink:0 basis:200px - kích thước cố định */
.item { flex: 1 1 200px; }      /* basis 200px nhưng có thể co giãn */
.item { flex: auto; }           /* = 1 1 auto */
.item { flex: none; }           /* = 0 0 auto - không co giãn */
```

**Hiểu rõ `flex: 1`** — đây là pattern dùng nhiều nhất:

```html
<div style="display: flex">
  <aside style="width: 200px">Sidebar</aside>
  <main style="flex: 1">Main lấp đầy phần còn lại</main>
</div>
```

#### `align-self` — override `align-items` cho 1 item riêng

```css
.special-item { align-self: flex-end; }
```

Container có `align-items: center` nhưng riêng item này lùi xuống dưới.

#### `order` — đổi thứ tự hiển thị

```css
.first  { order: -1; }   /* nhỏ hơn → ra trước */
.last   { order: 1; }    /* lớn hơn → ra sau */
```

Mặc định mọi item `order: 0`. Hữu ích cho responsive — đổi thứ tự trên mobile mà không sửa HTML.

### 5. Bảng tra cứu nhanh

| Bài toán | Code |
|---|---|
| Xếp items ngang | `display: flex` |
| Xếp items dọc | `display: flex; flex-direction: column` |
| Căn giữa hoàn toàn 1 item | `display: flex; justify-content: center; align-items: center` |
| Navbar: logo trái, menu phải | `display: flex; justify-content: space-between` |
| Sidebar + main fill | sidebar `width: 240px`, main `flex: 1` |
| Items wrap khi nhỏ | `display: flex; flex-wrap: wrap; gap: 16px` |
| Card 3 cột bằng nhau | mỗi card `flex: 1 1 calc(33.333% - 16px)` |
| Item không bị co | `flex-shrink: 0` |

## Mô tả & Giải thích

### Nguyên tắc tư duy Flexbox

3 câu hỏi cần trả lời mỗi khi gặp 1 layout:

1. **Cha cần `display: flex`?** Có items cần xếp theo 1 hàng/cột → Có.
2. **Hướng nào?** Ngang = `row` (mặc định), dọc = `column`.
3. **Items căn thế nào trên 2 trục?**
   - Trục chính (main): `justify-content`.
   - Trục phụ (cross): `align-items`.

### Cấu trúc: cha chỉ care về items, không care về cháu

```html
<div class="row">      <!-- display: flex -->
  <div class="item">
    <h3>Title</h3>     <!-- KHÔNG bị flex ảnh hưởng -->
    <p>Description</p>
  </div>
  <div class="item">...</div>
</div>
```

Chỉ items **trực tiếp** trong container chịu ảnh hưởng. Cháu chắt bên trong item vẫn cư xử theo flow bình thường.

Muốn cháu cũng "flex"? → Cho `.item { display: flex; }`. Có thể lồng flexbox vô tận.

### So sánh với .NET / WPF

| Flexbox | WPF |
|---|---|
| `display: flex; flex-direction: row` | `<StackPanel Orientation="Horizontal">` |
| `display: flex; flex-direction: column` | `<StackPanel Orientation="Vertical">` |
| `justify-content: space-between` | DockPanel hoặc Grid + ColumnDefinition |
| `flex: 1` (item) | `Grid.Column` với `Width="*"` |
| `align-items: center` | `VerticalAlignment="Center"` |
| `gap: 16px` | Spacing trong StackPanel (WPF) hoặc Margin |
| `flex-wrap: wrap` | `WrapPanel` |
| `order` | Đổi thứ tự XAML thủ công, không có equivalent |

Nếu bạn đã quen `StackPanel` + `DockPanel` của WPF, Flexbox sẽ rất tự nhiên.

### Bài toán "Holy Grail layout"

Layout cổ điển: header full top, footer full bottom, ở giữa là sidebar trái + main + sidebar phải. Trước Flexbox, làm cái này phức tạp khủng khiếp. Với Flexbox:

```html
<div class="page">
  <header>Header</header>
  <div class="middle">
    <aside class="left">Left sidebar</aside>
    <main>Main content</main>
    <aside class="right">Right sidebar</aside>
  </div>
  <footer>Footer</footer>
</div>
```

```css
.page { display: flex; flex-direction: column; min-height: 100vh; }
.middle { display: flex; flex: 1; }   /* lấp đầy chiều cao còn lại */
.left, .right { width: 200px; }
main { flex: 1; }
```

Chỉ vài dòng — đó là sức mạnh Flexbox.

## Code mẫu

Tạo `05-flexbox.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 5 — Flexbox</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; }
    body {
      font-family: sans-serif;
      max-width: 1000px;
      margin: 0 auto;
      padding: 24px;
      line-height: 1.5;
    }
    h2 { margin-top: 40px; color: #2563eb; }
    .demo-box {
      background: #f3f4f6;
      padding: 12px;
      border-radius: 8px;
      margin: 8px 0;
      border: 2px dashed #cbd5e1;
    }
    .item {
      background: #bfdbfe;
      padding: 16px;
      border-radius: 4px;
      text-align: center;
      font-weight: bold;
      min-width: 60px;
    }
    .item:nth-child(2) { background: #fecaca; }
    .item:nth-child(3) { background: #bbf7d0; }

    /* ----- 1. Container cơ bản ----- */
    .row {
      display: flex;
      gap: 12px;
    }

    /* ----- 2. justify-content ----- */
    .jc-start    { display: flex; gap: 8px; justify-content: flex-start; }
    .jc-center   { display: flex; gap: 8px; justify-content: center; }
    .jc-end      { display: flex; gap: 8px; justify-content: flex-end; }
    .jc-between  { display: flex; gap: 8px; justify-content: space-between; }
    .jc-around   { display: flex; gap: 8px; justify-content: space-around; }
    .jc-evenly   { display: flex; gap: 8px; justify-content: space-evenly; }

    /* ----- 3. align-items ----- */
    .ai-demo {
      display: flex;
      gap: 8px;
      height: 100px;
      background: #f3f4f6;
    }
    .ai-start  { align-items: flex-start; }
    .ai-center { align-items: center; }
    .ai-end    { align-items: flex-end; }
    .ai-stretch{ align-items: stretch; }
    .ai-demo .item { padding: 8px 12px; }
    .small { padding: 4px 12px !important; }

    /* ----- 4. flex-direction: column ----- */
    .col {
      display: flex;
      flex-direction: column;
      gap: 8px;
      height: 200px;
    }

    /* ----- 5. flex-wrap ----- */
    .wrap-demo {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }
    .wrap-demo .item { min-width: 100px; flex: 1 1 200px; }

    /* ----- 6. flex-grow / flex item ----- */
    .grow-demo { display: flex; gap: 8px; }
    .grow-1 { flex: 1; }
    .grow-2 { flex: 2; }
    .fixed  { flex: 0 0 100px; background: #fde68a; }

    /* ----- 7. Real-world: Navbar ----- */
    .navbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 20px;
      background: #1f2937;
      color: white;
      border-radius: 8px;
    }
    .navbar .brand { font-weight: bold; font-size: 1.25rem; }
    .navbar nav { display: flex; gap: 20px; }
    .navbar nav a { color: #93c5fd; text-decoration: none; }
    .navbar nav a:hover { color: white; }

    /* ----- 8. Real-world: Card grid responsive ----- */
    .card-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
    }
    .card {
      flex: 1 1 250px;
      background: white;
      border: 1px solid #e5e7eb;
      border-radius: 8px;
      padding: 16px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.04);
    }
    .card h3 { margin: 0 0 8px; color: #2563eb; }

    /* ----- 9. Real-world: Sidebar + Main ----- */
    .layout {
      display: flex;
      gap: 16px;
      min-height: 200px;
    }
    .layout aside {
      flex: 0 0 200px;
      background: #f3f4f6;
      padding: 16px;
      border-radius: 8px;
    }
    .layout main {
      flex: 1;
      background: white;
      padding: 16px;
      border: 1px solid #e5e7eb;
      border-radius: 8px;
    }

    /* ----- 10. Centering tuyệt đối ----- */
    .center-box {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 200px;
      background: linear-gradient(135deg, #2563eb, #7c3aed);
      border-radius: 8px;
    }
    .center-box .badge {
      background: white;
      color: #2563eb;
      padding: 12px 24px;
      border-radius: 999px;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <h1>Flexbox</h1>

  <h2>1. Container cơ bản</h2>
  <div class="demo-box">
    <div class="row">
      <div class="item">1</div>
      <div class="item">2</div>
      <div class="item">3</div>
    </div>
  </div>

  <h2>2. justify-content</h2>
  <p>flex-start:</p>
  <div class="demo-box"><div class="jc-start"><div class="item">1</div><div class="item">2</div><div class="item">3</div></div></div>
  <p>center:</p>
  <div class="demo-box"><div class="jc-center"><div class="item">1</div><div class="item">2</div><div class="item">3</div></div></div>
  <p>space-between:</p>
  <div class="demo-box"><div class="jc-between"><div class="item">1</div><div class="item">2</div><div class="item">3</div></div></div>
  <p>space-around:</p>
  <div class="demo-box"><div class="jc-around"><div class="item">1</div><div class="item">2</div><div class="item">3</div></div></div>
  <p>space-evenly:</p>
  <div class="demo-box"><div class="jc-evenly"><div class="item">1</div><div class="item">2</div><div class="item">3</div></div></div>

  <h2>3. align-items (container có height)</h2>
  <p>flex-start:</p>
  <div class="ai-demo ai-start">
    <div class="item small">1</div><div class="item">2</div><div class="item small">3</div>
  </div>
  <p>center:</p>
  <div class="ai-demo ai-center">
    <div class="item small">1</div><div class="item">2</div><div class="item small">3</div>
  </div>
  <p>flex-end:</p>
  <div class="ai-demo ai-end">
    <div class="item small">1</div><div class="item">2</div><div class="item small">3</div>
  </div>
  <p>stretch (mặc định — items kéo full height):</p>
  <div class="ai-demo ai-stretch">
    <div class="item">1</div><div class="item">2</div><div class="item">3</div>
  </div>

  <h2>4. flex-direction: column</h2>
  <div class="demo-box">
    <div class="col">
      <div class="item">1</div>
      <div class="item">2</div>
      <div class="item">3</div>
    </div>
  </div>

  <h2>5. flex-wrap</h2>
  <div class="demo-box">
    <div class="wrap-demo">
      <div class="item">1</div>
      <div class="item">2</div>
      <div class="item">3</div>
      <div class="item">4</div>
      <div class="item">5</div>
      <div class="item">6</div>
    </div>
  </div>
  <p><small>Resize cửa sổ trình duyệt nhỏ lại để thấy items tự xuống dòng.</small></p>

  <h2>6. flex-grow</h2>
  <p>3 items: grow:1, grow:2, grow:1</p>
  <div class="demo-box">
    <div class="grow-demo">
      <div class="item grow-1">flex: 1</div>
      <div class="item grow-2">flex: 2 (gấp đôi)</div>
      <div class="item grow-1">flex: 1</div>
    </div>
  </div>
  <p>Sidebar cố định + main fill:</p>
  <div class="demo-box">
    <div class="grow-demo">
      <div class="item fixed">200px fixed</div>
      <div class="item grow-1">flex: 1 (lấp đầy)</div>
    </div>
  </div>

  <h2>7. 💼 Real: Navbar 2 đầu</h2>
  <div class="navbar">
    <div class="brand">🚀 VHEC</div>
    <nav>
      <a href="#">Trang chủ</a>
      <a href="#">Sản phẩm</a>
      <a href="#">Liên hệ</a>
      <a href="#">Đăng nhập</a>
    </nav>
  </div>

  <h2>8. 💼 Real: Card grid responsive</h2>
  <div class="card-grid">
    <article class="card"><h3>Card 1</h3><p>flex: 1 1 250px</p></article>
    <article class="card"><h3>Card 2</h3><p>Tự co dãn khi cửa sổ thay đổi</p></article>
    <article class="card"><h3>Card 3</h3><p>flex-wrap: wrap → tự xuống dòng</p></article>
    <article class="card"><h3>Card 4</h3><p>Thử resize cửa sổ</p></article>
  </div>

  <h2>9. 💼 Real: Sidebar + Main</h2>
  <div class="layout">
    <aside>
      Sidebar<br>
      width: 200px<br>
      flex: 0 0 200px
    </aside>
    <main>
      Main content<br>
      flex: 1<br>
      Tự lấp đầy phần còn lại.
    </main>
  </div>

  <h2>10. 💼 Real: Centering tuyệt đối</h2>
  <div class="center-box">
    <div class="badge">Tôi ở chính giữa</div>
  </div>
</body>
</html>
```

## Thực hành

### Bài 1 — Flexbox Froggy (~10 phút)

Chơi tutorial game **Flexbox Froggy** — cách nhanh nhất để nội hóa Flexbox:

→ <https://flexboxfroggy.com/#vi> (có tiếng Việt)

Hoàn thành 24 level. Sau game này, bạn sẽ tự tin với Flexbox.

### Bài 2 — Bài chính: Layout dashboard (~30-40 phút)

Tạo file `dashboard.html` thay cho dashboard tạm bằng inline-block ở Bài 4 trước. Dùng Flexbox để code gọn hơn.

Yêu cầu layout:

```
┌────────────────────────────────────────────────┐
│ HEADER: Brand ─── Search ─── User              │  (flex space-between)
├────────────────────────────────────────────────┤
│       │                                        │
│ NAV   │  ┌───────┬───────┬───────┐             │
│       │  │ Card  │ Card  │ Card  │  (3 stats)  │
│       │  └───────┴───────┴───────┘             │
│       │                                        │
│       │  ┌──────────────────────┐              │
│       │  │  Big chart area      │              │
│       │  └──────────────────────┘              │
└───────┴────────────────────────────────────────┘
```

Chi tiết:

1. **Page wrapper**: `display: flex; flex-direction: column; min-height: 100vh`.
2. **Header**: `display: flex; justify-content: space-between; align-items: center; padding: 12px 20px`.
   - Brand trái (chữ "Dashboard").
   - Search ô input ở giữa (dùng `flex: 1; max-width: 500px`).
   - User info phải.
3. **Body** dưới header: `display: flex; flex: 1`.
   - **Sidebar trái**: `flex: 0 0 220px`, chứa `<nav>` với 5 link xếp dọc (`flex-direction: column; gap: 8px`).
   - **Main**: `flex: 1; padding: 20px`, chứa:
     - 1 row 3 stat card: `display: flex; gap: 16px; flex-wrap: wrap`. Mỗi card `flex: 1 1 200px`. Card hiển thị icon + số + label (vd: "1,234 users").
     - 1 "Chart area" lớn bên dưới: `min-height: 300px` với placeholder text/ảnh.
4. **Footer**: 1 dòng `padding: 12px`, `text-align: center`, `border-top`.

Khi cửa sổ nhỏ lại, 3 stat card tự xuống dòng (do `flex-wrap: wrap`).

### Bài 3 — Thử thách (optional)

- Trong sidebar, có 1 mục "Settings" được **pin xuống dưới cùng** (sidebar dùng `flex-direction: column`, Settings có `margin-top: auto` → đẩy xuống cuối).
- Stat card thứ 2 có badge "+12% ↑" — căn phải bên trong card bằng `justify-content: space-between`.
- Search ô input có icon kính lúp ở bên trái — dùng flex để xếp icon + input trong 1 wrapper.

## Tự kiểm tra

- [ ] Tôi giải thích được sự khác biệt main axis vs cross axis khi `flex-direction` thay đổi.
- [ ] Tôi viết được layout 3 cột bằng nhau với `flex: 1`.
- [ ] Tôi biết khi nào dùng `space-between` vs `space-around` vs `space-evenly`.
- [ ] Tôi căn giữa được 1 element trên cả 2 trục bằng 3 dòng CSS.
- [ ] Tôi cố định được width sidebar và cho main `flex: 1` để lấp phần còn lại.
- [ ] Tôi dùng `flex-wrap: wrap` + `gap` để làm grid card responsive cơ bản.
- [ ] Tôi đã hoàn thành Flexbox Froggy.

## Tham khảo

- MDN — Flexbox basic concepts: <https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Basic_Concepts_of_Flexbox>
- CSS Tricks — A Complete Guide to Flexbox: <https://css-tricks.com/snippets/css/a-guide-to-flexbox/>
- Flexbox Froggy (game): <https://flexboxfroggy.com/>
- Flexbox Defense (game): <http://www.flexboxdefense.com/>

---

⬅ [Bài 4: Display & Position](./04-display-block-inline.md) &nbsp;|&nbsp; ➡ [Bài 6: Grid](./06-grid.md)
