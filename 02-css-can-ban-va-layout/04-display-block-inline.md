# Giai đoạn 2 - Bài 4: Display: block / inline / inline-block

## Mục tiêu

Sau bài này bạn sẽ:

- Phân biệt 3 giá trị `display` nền tảng: **`block`**, **`inline`**, **`inline-block`**.
- Hiểu ưu/nhược điểm và khi nào dùng cái nào.
- Biết `display: none` để ẩn element khỏi layout.
- Hiểu khái niệm `position`: `static`, `relative`, `absolute`, `fixed`, `sticky` — đặt vị trí element.
- Biết `z-index` để xếp tầng element chồng lên nhau.
- Nắm sơ về `display: flex` và `display: grid` (sẽ học chi tiết Bài 5, 6).

## Lý thuyết

### 1. Ba giá trị display nền tảng

Mỗi element HTML mặc định thuộc về 1 trong các loại display. Có thể override bằng CSS.

#### `display: block`

- Chiếm **trọn 1 dòng** (full width của cha).
- Tự xuống dòng — element kế tiếp luôn ở dòng mới.
- **Tôn trọng** `width`, `height`, `margin` (cả top/bottom/left/right), `padding`.

Element mặc định block: `<div>`, `<p>`, `<h1>` → `<h6>`, `<section>`, `<article>`, `<header>`, `<footer>`, `<form>`, `<ul>`, `<ol>`, `<li>`, `<table>`…

#### `display: inline`

- Chỉ chiếm **vừa đủ nội dung**.
- Nằm trên cùng dòng với element inline khác.
- **KHÔNG nhận** `width`, `height` (bỏ qua, không ảnh hưởng).
- **Margin top/bottom KHÔNG hoạt động**. Chỉ margin left/right có tác dụng.
- Padding có hoạt động nhưng không "đẩy" các dòng trên/dưới — chỉ vẽ background.

Element mặc định inline: `<a>`, `<span>`, `<strong>`, `<em>`, `<img>`, `<input>`, `<button>` (gần inline-block), `<label>`…

#### `display: inline-block` — "Lai" của 2 loại

- Nằm trên cùng dòng như inline.
- **Nhưng tôn trọng** `width`, `height`, `margin`, `padding` đầy đủ như block.

Đây là cách tốt khi muốn xếp ngang nhiều element và vẫn áp được kích thước cố định.

### 2. Bảng so sánh

| Tính chất | block | inline | inline-block |
|---|---|---|---|
| Chiếm cả dòng | ✅ | ❌ | ❌ |
| Có thể đặt `width`/`height` | ✅ | ❌ | ✅ |
| `margin-top`/`margin-bottom` | ✅ | ❌ | ✅ |
| `padding` đầy đủ | ✅ | ⚠ (có nhưng không đẩy dòng) | ✅ |
| Xếp ngang được | ❌ (xếp dọc) | ✅ | ✅ |

### 3. Đổi display bằng CSS

```css
/* Cho <span> trở thành block để chiếm cả dòng */
span.title { display: block; }

/* Cho <div> trở thành inline */
div.tag { display: inline; }

/* Cho <a> nhận width/height */
a.btn { display: inline-block; width: 120px; padding: 8px 16px; }

/* Ẩn hoàn toàn */
.modal { display: none; }
```

### 4. `display: none` vs `visibility: hidden` vs `opacity: 0`

| | `display: none` | `visibility: hidden` | `opacity: 0` |
|---|---|---|---|
| Chiếm chỗ trong layout? | ❌ Không | ✅ Có | ✅ Có |
| Tương tác (click) được? | ❌ | ❌ | ✅ (vẫn click được!) |
| Transition mượt được? | ❌ | ❌ | ✅ |

Tóm tắt:

- Cần ẩn **hoàn toàn** (kể cả không chiếm chỗ): `display: none`.
- Muốn ẩn nhưng giữ layout: `visibility: hidden`.
- Muốn fade-in/fade-out animation: `opacity: 0` + `transition`.

### 5. `position` — đặt vị trí element

Mặc định `position: static` — element nằm theo flow tự nhiên. Đổi giá trị để "thoát" khỏi flow.

#### `position: static` (mặc định)

```css
.x { position: static; }
```

Không có gì đặc biệt. `top`/`left`/`right`/`bottom` **không có tác dụng**.

#### `position: relative` — dời chỗ tương đối

```css
.x {
  position: relative;
  top: 10px;        /* dịch xuống 10px so với vị trí ban đầu */
  left: 20px;       /* dịch phải 20px */
}
```

Element vẫn **chiếm chỗ ban đầu** (chỗ cũ vẫn để trống), chỉ "vẽ lệch" đi. Hiếm khi dùng để dời thật — thường dùng làm **anchor cho element con `position: absolute`**.

#### `position: absolute` — "thoát" khỏi flow

```css
.parent {
  position: relative;   /* QUAN TRỌNG: làm anchor */
}
.badge {
  position: absolute;
  top: 8px;
  right: 8px;
}
```

- Element bị "nhấc khỏi" flow → các element khác **bỏ qua** nó.
- Định vị theo **ancestor gần nhất có `position` khác `static`**. Nếu không có ai → định vị theo viewport (cửa sổ trình duyệt).
- Cú pháp: `top`, `right`, `bottom`, `left` là khoảng cách từ cạnh của anchor.

**Cách dùng phổ biến**: gắn badge "NEW" ở góc card.

```html
<article class="card">    <!-- position: relative -->
  <span class="badge">NEW</span>  <!-- position: absolute → bay vào góc card -->
  <h3>...</h3>
</article>
```

#### `position: fixed` — dán theo viewport

```css
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;          /* chiếm full width */
  background: white;
}
```

Element **dán theo cửa sổ trình duyệt**, không cuộn theo trang. Dùng cho:

- Header dính trên cùng khi scroll.
- Nút "scroll to top" góc phải dưới.
- Modal overlay.

#### `position: sticky` — "lai" giữa relative và fixed

```css
.section-header {
  position: sticky;
  top: 0;            /* dính khi cuộn tới đỉnh viewport */
  background: white;
}
```

- Cuộn trang chưa tới ngưỡng `top: 0` → cư xử như `relative`.
- Cuộn qua ngưỡng → **dán** lại như `fixed`.
- Tự thả ra khi container cha kết thúc.

Tuyệt vời cho header table, navigation phụ.

### 6. `z-index` — Xếp tầng

Khi element chồng lên nhau (do `position: absolute/fixed`), `z-index` quyết định cái nào nằm trên:

```css
.modal-overlay { position: fixed; z-index: 100; }
.modal-content { position: fixed; z-index: 101; }
.tooltip       { position: absolute; z-index: 200; }
```

- Số lớn hơn → ở trên.
- **Chỉ có tác dụng** khi element có `position` khác `static`.
- Mặc định `z-index: auto` (= 0).

Best practice: định nghĩa thang z-index có nghĩa:

```css
:root {
  --z-dropdown: 100;
  --z-sticky:   200;
  --z-modal:    1000;
  --z-toast:    2000;
}
```

### 7. Giới thiệu `display: flex` và `display: grid` (sẽ chi tiết bài sau)

```css
.row { display: flex; gap: 16px; }       /* xếp ngang dễ dàng */
.grid { display: grid; grid-template-columns: 1fr 1fr 1fr; }
```

Đây là **layout system hiện đại**. Học `inline-block` để hiểu lịch sử và edge case; layout chính sẽ dùng Flex/Grid.

## Mô tả & Giải thích

### Vì sao `<button>` nhận được `width: 100%` mà `<span>` thì không?

Vì `<button>` mặc định là `inline-block`-ish (thực ra là `inline-block` với hành vi đặc biệt cho form), còn `<span>` thuần `inline`.

Test thử:

```html
<span style="width: 200px; height: 50px; background: pink;">SPAN</span>
<button style="width: 200px; height: 50px;">BUTTON</button>
```

→ SPAN bỏ qua width/height; BUTTON tuân theo.

Muốn SPAN nhận width: `display: inline-block`.

### Khoảng trắng "bí hiểm" giữa inline-block

Khi xếp nhiều `inline-block` cạnh nhau:

```html
<div style="display:inline-block; width: 50px; background: red;">A</div>
<div style="display:inline-block; width: 50px; background: blue;">B</div>
```

Giữa A và B có **1 khoảng trắng** (~4px) — vì xuống dòng trong HTML cũng tính là khoảng trắng. Để khử:

1. Viết liền không xuống dòng (xấu).
2. Set `font-size: 0` cho cha (hack cũ).
3. **Dùng Flexbox** thay vì inline-block (chuẩn hiện đại).

Lý do nữa để chuyển sang Flexbox — không còn quirk này.

### Centering — bài toán "thần thánh" của CSS

Cách canh giữa 1 element:

**Theo chiều ngang**:

```css
/* Cách 1: block với margin auto */
.box { width: 200px; margin: 0 auto; }

/* Cách 2: text-align trên cha (cho inline/inline-block) */
.parent { text-align: center; }

/* Cách 3: flexbox (sẽ học) */
.parent { display: flex; justify-content: center; }
```

**Theo cả 2 chiều (giữa màn hình)** — bài toán huyền thoại:

```css
/* Trước đây phải dùng absolute + transform */
.box {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

/* Hiện nay đơn giản với flexbox */
.parent {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
```

Đây là 1 trong những lý do Flexbox được yêu thích.

### So sánh với .NET / WPF

| CSS | WPF |
|---|---|
| `display: block` | StackPanel chiều dọc (mặc định) |
| `display: inline` | Run trong TextBlock |
| `display: inline-block` | InlineUIContainer + element bên trong |
| `position: relative` | `RelativePanel` hoặc `Canvas` với offset |
| `position: absolute` | `Canvas` với `Canvas.Left`, `Canvas.Top` |
| `position: fixed` | Lớp popup nổi trên toàn window |
| `position: sticky` | Không có sẵn — phải tự code |
| `z-index` | `Panel.ZIndex` |
| `display: flex` | `DockPanel` / `StackPanel` (gần) |
| `display: grid` | `Grid` của WPF (rất giống) |

## Code mẫu

Tạo `04-display-position.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 4 — Display & Position</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; }
    body {
      font-family: sans-serif;
      max-width: 900px;
      margin: 0 auto;
      padding: 24px;
      line-height: 1.6;
    }
    h2 { margin-top: 40px; color: #2563eb; }
    .demo {
      background: #f3f4f6;
      padding: 12px;
      border-radius: 8px;
      margin: 8px 0;
    }

    /* ----- 1. Block vs Inline vs Inline-block ----- */
    .block-item {
      display: block;
      width: 150px;
      height: 40px;
      background: #fecaca;
      margin: 4px;
      padding: 8px;
    }
    .inline-item {
      display: inline;
      width: 150px;          /* sẽ bị BỎ QUA */
      height: 40px;          /* sẽ bị BỎ QUA */
      background: #bbf7d0;
      margin: 4px;
      padding: 8px;
    }
    .ib-item {
      display: inline-block;
      width: 150px;
      height: 40px;
      background: #bfdbfe;
      margin: 4px;
      padding: 8px;
      text-align: center;
    }

    /* ----- 2. position: relative + absolute ----- */
    .card {
      position: relative;
      background: white;
      border: 1px solid #e5e7eb;
      border-radius: 8px;
      padding: 16px;
      max-width: 320px;
    }
    .badge {
      position: absolute;
      top: 8px;
      right: 8px;
      background: #ef4444;
      color: white;
      font-size: 12px;
      font-weight: bold;
      padding: 4px 8px;
      border-radius: 4px;
    }

    /* ----- 3. position: fixed (nút Scroll to top) ----- */
    .to-top {
      position: fixed;
      bottom: 24px;
      right: 24px;
      width: 48px;
      height: 48px;
      background: #2563eb;
      color: white;
      border: none;
      border-radius: 50%;
      cursor: pointer;
      font-size: 20px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
      z-index: 100;
    }

    /* ----- 4. position: sticky ----- */
    .sticky-header {
      position: sticky;
      top: 0;
      background: white;
      border-bottom: 2px solid #2563eb;
      padding: 8px;
      z-index: 50;
      font-weight: bold;
    }

    /* ----- 5. Modal demo ----- */
    .modal-overlay {
      position: fixed;
      inset: 0;                       /* top:0; right:0; bottom:0; left:0 */
      background: rgba(0,0,0,0.5);
      display: none;                  /* ẩn mặc định */
      align-items: center;
      justify-content: center;
      z-index: 1000;
    }
    .modal-overlay:target {
      display: flex;                  /* hiện khi URL có #demo-modal */
    }
    .modal-content {
      background: white;
      padding: 24px;
      border-radius: 12px;
      max-width: 400px;
      box-shadow: 0 20px 50px rgba(0,0,0,0.3);
    }

    /* ----- 6. z-index stacking ----- */
    .layer { position: absolute; width: 100px; height: 100px; padding: 8px; color: white; font-weight: bold; }
    .l1 { background: #2563eb; top: 0;  left: 0;  z-index: 1; }
    .l2 { background: #16a34a; top: 30; left: 30; z-index: 2; }
    .l3 { background: #ef4444; top: 60; left: 60; z-index: 3; }
    .stack-demo { position: relative; height: 180px; background: #f3f4f6; border-radius: 8px; }

    /* để trang đủ cao test sticky */
    .spacer { height: 600px; background: linear-gradient(#fff, #f3f4f6); }
  </style>
</head>
<body>
  <a id="trang-dau"></a>
  <h1>Display & Position</h1>

  <h2>1. Block</h2>
  <div class="demo">
    <div class="block-item">Block A</div>
    <div class="block-item">Block B</div>
    <div class="block-item">Block C</div>
    <p><small>3 box xếp dọc, mỗi cái 1 dòng riêng.</small></p>
  </div>

  <h2>2. Inline (width/height bị bỏ qua)</h2>
  <div class="demo">
    <span class="inline-item">Inline A</span>
    <span class="inline-item">Inline B</span>
    <span class="inline-item">Inline C</span>
    <p><small>Cùng dòng, kích thước tự theo nội dung.</small></p>
  </div>

  <h2>3. Inline-block (xếp ngang + có kích thước)</h2>
  <div class="demo">
    <div class="ib-item">IB A</div>
    <div class="ib-item">IB B</div>
    <div class="ib-item">IB C</div>
    <p><small>Xếp ngang nhưng vẫn có width/height như block.</small></p>
  </div>

  <h2>4. Position relative + absolute</h2>
  <article class="card">
    <span class="badge">NEW</span>
    <h3>Product card</h3>
    <p>Badge "NEW" được position:absolute và pin vào góc phải trên của card.</p>
  </article>

  <h2>5. Position sticky</h2>
  <div class="sticky-header">📌 Sticky header — cuộn xuống xem!</div>
  <div class="spacer"></div>
  <div class="spacer"></div>

  <h2>6. z-index stacking</h2>
  <div class="stack-demo">
    <div class="layer l1">Z=1</div>
    <div class="layer l2">Z=2</div>
    <div class="layer l3">Z=3</div>
  </div>

  <h2>7. Modal demo (click để mở)</h2>
  <p><a href="#demo-modal">Mở modal →</a></p>

  <div class="modal-overlay" id="demo-modal">
    <div class="modal-content">
      <h3>Đây là modal</h3>
      <p>Overlay dùng position:fixed, modal nằm giữa nhờ display:flex.</p>
      <p><a href="#trang-dau">Đóng (về đầu trang)</a></p>
    </div>
  </div>

  <!-- Nút Scroll to top luôn dính góc dưới phải -->
  <a href="#trang-dau" class="to-top" title="Lên đầu">↑</a>
</body>
</html>
```

## Thực hành

### Bài 1 — Warm-up (~5 phút)

1. Mở file vừa tạo, scroll xuống — bạn sẽ thấy "Sticky header" dính trên cùng khi cuộn.
2. Click "Mở modal" → modal hiện. Click "Đóng" → modal đi.
3. Quan sát nút "↑" góc phải dưới — luôn ở đó dù scroll.

### Bài 2 — Bài chính (~30 phút)

**Layout dashboard đơn giản** — tạo file `dashboard.html` mô phỏng layout admin dashboard:

```
┌──────────────────────────────────────────┐
│ HEADER (sticky)                          │
├────────┬─────────────────────────────────┤
│        │                                 │
│ NAV    │ MAIN CONTENT                    │
│ (sticky│  ┌──────────────┐               │
│ -side) │  │ Card 1       │               │
│        │  └──────────────┘               │
│        │  ┌──────────────┐               │
│        │  │ Card 2       │               │
│        │  └──────────────┘               │
└────────┴─────────────────────────────────┘
                                  [↑ to top]
```

Yêu cầu:

1. `<header>`: `position: sticky; top: 0;` background trắng, border-bottom, z-index 100.
2. `<aside>` (sidebar nav): width 200px, `position: sticky; top: 60px;` (sau header). Đứng bên trái.
3. `<main>`: bên phải, chiếm phần còn lại. Chứa nhiều card (mỗi card 1 `<article>`).
4. Mỗi `<article>` card có 1 badge `<span class="badge">NEW</span>` position absolute góc phải trên.
5. Nút "↑ to top" position fixed góc phải dưới, có shadow.
6. Đủ content (vd: 8-10 card) để có thể scroll thấy sticky hoạt động.

Gợi ý: dùng `display: inline-block` hoặc `float: left` để xếp aside cạnh main. (Bài 5 Flexbox sẽ làm gọn hơn — nhưng tạm dùng inline-block để luyện.)

### Bài 3 — Thử thách (optional)

- Thêm 1 dropdown menu: hover vào "Tài khoản" hiện dropdown bên dưới (position absolute, z-index cao).
- Tạo "toast notification" position fixed góc phải dưới (cách nút to-top).
- Thử thay đổi `position: sticky` của header thành `fixed` — quan sát điểm khác (fixed sẽ "đè" lên content, sticky thì không).

## Tự kiểm tra

- [ ] Tôi giải thích được sự khác biệt block / inline / inline-block.
- [ ] Tôi biết `<a>`, `<span>` mặc định inline, `<div>`, `<p>` mặc định block.
- [ ] Tôi biết 4 cách ẩn element (display:none, visibility:hidden, opacity:0, off-screen positioning) và khi nào dùng cái nào.
- [ ] Tôi nắm được 5 giá trị `position`: static, relative, absolute, fixed, sticky.
- [ ] Tôi biết `position: absolute` định vị theo ancestor gần nhất có `position` khác `static`.
- [ ] Tôi viết được sticky header / sidebar.
- [ ] Tôi hiểu `z-index` chỉ có tác dụng khi `position` khác `static`.

## Tham khảo

- MDN — display: <https://developer.mozilla.org/en-US/docs/Web/CSS/display>
- MDN — position: <https://developer.mozilla.org/en-US/docs/Web/CSS/position>
- MDN — z-index: <https://developer.mozilla.org/en-US/docs/Web/CSS/z-index>
- CSS Tricks — Sticky positioning: <https://css-tricks.com/position-sticky-2/>

---

⬅ [Bài 3: Color, font, text styling](./03-color-font-text-styling.md) &nbsp;|&nbsp; ➡ [Bài 5: Flexbox](./05-flexbox.md)
