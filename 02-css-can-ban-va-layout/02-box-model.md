# Giai đoạn 2 - Bài 2: Box model (margin, padding, border)

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **mỗi element HTML là 1 hình chữ nhật** ("box") gồm 4 lớp: content → padding → border → margin.
- Biết phân biệt **margin** (ngoài) vs **padding** (trong).
- Sử dụng được `width`, `height`, `min-width`, `max-width`.
- Hiểu hiện tượng **margin collapsing** (gộp margin) — nguyên nhân nhiều bug layout.
- Biết các đơn vị CSS phổ biến: `px`, `%`, `em`, `rem`, `vw`, `vh`.
- Hiểu sự khác biệt giữa `box-sizing: content-box` (mặc định) và `box-sizing: border-box` — và vì sao mọi project hiện đại dùng `border-box`.

## Lý thuyết

### 1. Box model — Cấu trúc 4 lớp

Mọi element HTML đều là 1 hình chữ nhật. Từ **trong ra ngoài** có 4 lớp:

```
┌─────────────────────────────────────────────┐
│            margin (khoảng cách ngoài)        │
│  ┌───────────────────────────────────────┐  │
│  │           border (đường viền)         │  │
│  │  ┌─────────────────────────────────┐  │  │
│  │  │      padding (đệm trong)        │  │  │
│  │  │  ┌───────────────────────────┐  │  │  │
│  │  │  │       content             │  │  │  │
│  │  │  │   (nội dung thực)         │  │  │  │
│  │  │  └───────────────────────────┘  │  │  │
│  │  └─────────────────────────────────┘  │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

| Lớp | Vai trò |
|---|---|
| **content** | Nội dung thực sự (text, ảnh…). Kích thước = `width` × `height`. |
| **padding** | Đệm bên trong border. Tô nền theo `background-color`. **Không** có nền riêng. |
| **border** | Đường viền. Có thể tô màu, style (solid/dashed/dotted). |
| **margin** | Khoảng cách bên ngoài, đẩy các element khác ra xa. **Trong suốt**. |

### 2. Cú pháp ngắn — shorthand

**`padding`** và **`margin`** đều có 4 cách viết:

```css
.box {
  padding: 10px;                /* 4 cạnh đều 10px */
  padding: 10px 20px;            /* trên-dưới 10px, trái-phải 20px */
  padding: 10px 20px 30px;       /* trên 10, ngang 20, dưới 30 */
  padding: 10px 20px 30px 40px;  /* top, right, bottom, left (theo chiều kim đồng hồ) */

  /* Hoặc viết tách: */
  padding-top: 10px;
  padding-right: 20px;
  padding-bottom: 30px;
  padding-left: 40px;
}
```

Mẹo nhớ thứ tự: **TRBL** = Top, Right, Bottom, Left (theo chiều kim đồng hồ từ 12h).

**`border`** shorthand:

```css
.box {
  border: 2px solid #2563eb;
  /* tương đương:
     border-width: 2px;
     border-style: solid;
     border-color: #2563eb;
  */

  border-top: 1px dashed red;     /* chỉ cạnh trên */
  border-radius: 8px;              /* bo góc */
  border-radius: 50%;              /* tròn */
  border-radius: 8px 0 8px 0;      /* mỗi góc khác nhau */
}
```

`border-style` phổ biến: `solid` (liền), `dashed` (gạch ngang), `dotted` (chấm), `none` (không có).

### 3. Width, Height và "Inner" vs "Outer" size

Mặc định, `width` và `height` chỉ áp cho **content**:

```css
.box {
  width: 200px;
  height: 100px;
  padding: 20px;
  border: 2px solid black;
}
```

**Tổng kích thước thực tế** = content + padding + border:

- Chiều ngang: `200 + 20*2 + 2*2 = 244px`.
- Chiều dọc: `100 + 20*2 + 2*2 = 144px`.

Đây gọi là **`box-sizing: content-box`** (mặc định) — rất gây bug khi tính toán. Vì vậy có giải pháp:

### 4. `box-sizing: border-box` — "Cứu cánh" của thế giới CSS hiện đại

```css
.box {
  box-sizing: border-box;
  width: 200px;
  height: 100px;
  padding: 20px;
  border: 2px solid black;
}
```

Với `border-box`, `width: 200px` = **tổng** kích thước (đã bao gồm padding + border).

→ Content thực sự bên trong sẽ là: `200 - 20*2 - 2*2 = 156px`.

**Best practice**: đặt `border-box` cho **mọi element** ngay đầu file CSS:

```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

Mọi project Vue/React mẫu đều có dòng này. Quy ước, không bàn.

### 5. Margin collapsing — "Lỗi" nhiều dev bỏ cả tuần để debug

Khi 2 element **block** đứng cạnh nhau (theo chiều dọc), margin top/bottom của chúng **gộp lại** thành **margin lớn hơn**, không phải cộng:

```html
<div style="margin-bottom: 30px; background: pink;">Box 1</div>
<div style="margin-top: 20px;  background: lightblue;">Box 2</div>
```

Khoảng cách giữa 2 box **không phải 50px**, mà là **30px** (lấy giá trị lớn hơn).

**Các trường hợp margin collapsing**:

1. **Sibling**: như ví dụ trên — chỉ chiều dọc, block element, không phải inline.
2. **Cha-con**: nếu cha không có `padding`/`border` ngăn cách, margin-top của con "thoát" lên thành margin-top của cha.
3. **Empty block**: 1 `<div>` rỗng có cả margin-top và margin-bottom → 2 cái gộp lại.

**Cách tránh**:

- Dùng `padding` thay `margin` khi có thể.
- Cha thêm `padding: 1px` hoặc `overflow: hidden` để chặn con "thoát" margin.
- Dùng Flexbox/Grid (sẽ học) — Flex/Grid items **không** có margin collapsing.

> Đây là 1 trong những đặc điểm "kỳ dị" nhất của CSS. Biết để khỏi panic. Flex/Grid là cứu cánh.

### 6. Các đơn vị CSS phổ biến

| Đơn vị | Mô tả | Khi nào dùng |
|---|---|---|
| `px` | Pixel tuyệt đối | Border, fixed-size icon |
| `%` | Phần trăm so với cha | Width, height responsive |
| `em` | × font-size của **cha** | Padding nội text, ít dùng |
| `rem` | × font-size của **`<html>`** (mặc định 16px) | **Chuẩn vàng** cho font-size, spacing |
| `vw` | 1% chiều rộng viewport | Hero section, full-screen layout |
| `vh` | 1% chiều cao viewport | Modal, full-height section |
| `auto` | Tự động | `width: auto`, `margin: 0 auto` (canh giữa) |

Ví dụ:

```css
html { font-size: 16px; }

.title {
  font-size: 2rem;      /* = 32px */
  margin-bottom: 1.5rem;/* = 24px */
}
.modal {
  width: 90vw;          /* 90% chiều rộng màn hình */
  max-width: 600px;     /* nhưng không quá 600px */
  height: 80vh;         /* 80% chiều cao */
}
.container {
  width: 80%;           /* 80% chiều rộng cha */
  margin: 0 auto;       /* canh giữa (auto trái+phải) */
}
```

**Mẹo "canh giữa" element block**:

```css
.center {
  width: 600px;     /* phải có width cụ thể */
  margin: 0 auto;   /* trái+phải auto → trình duyệt chia đều */
}
```

### 7. `min-width`, `max-width`, `min-height`, `max-height`

Dùng để giới hạn kích thước co giãn (rất quan trọng cho responsive):

```css
.card {
  width: 100%;        /* fill cha */
  max-width: 400px;   /* nhưng không quá 400px */
  min-height: 200px;  /* tối thiểu 200px cao, sẽ co giãn lên nếu content nhiều */
}
```

### 8. `display: none` vs `visibility: hidden`

| | `display: none` | `visibility: hidden` |
|---|---|---|
| Có chiếm chỗ không? | **Không** — biến mất khỏi layout | **Có** — giữ chỗ, chỉ ẩn nhìn |
| Có click được không? | Không | Không |

```css
.hidden { display: none; }       /* xoá khỏi layout */
.invisible { visibility: hidden; }/* ẩn nhưng giữ khoảng */
```

### 9. `overflow` — khi content tràn ra khỏi box

```css
.box {
  width: 200px;
  height: 100px;
  overflow: visible;  /* mặc định - tràn ra ngoài */
  overflow: hidden;   /* cắt phần tràn */
  overflow: scroll;   /* luôn hiện thanh cuộn */
  overflow: auto;     /* hiện thanh cuộn khi cần */
}
```

## Mô tả & Giải thích

### Tại sao `border-box` quan trọng?

Tưởng tượng bạn muốn 1 layout 3 cột bằng nhau, mỗi cột rộng `33.33%`:

```css
.col {
  width: 33.33%;
  padding: 16px;
  border: 1px solid #ccc;
}
```

Với `content-box`: tổng width thực = 33.33% + 32px + 2px → **tràn**, layout vỡ.

Với `border-box`: tổng width thực = đúng 33.33%. Padding và border ăn vào content.

Đó là lý do mọi framework CSS (Bootstrap, Tailwind, Vuetify…) đều set `border-box` mặc định.

### DevTools — Xem box model trực quan

Mở DevTools tab Elements → click element → bên phải tab Computed → kéo xuống cuối có hình **Box model diagram**:

```
        ┌─── margin ────┐
        │  ┌─ border ─┐ │
        │  │ padding  │ │
        │  │ ┌──────┐ │ │
        │  │ │ 200  │ │ │
        │  │ │ x100 │ │ │
        │  │ └──────┘ │ │
        │  └──────────┘ │
        └───────────────┘
```

Bạn click vào từng vùng để xem giá trị cụ thể. Đây là tool số 1 để debug layout.

### So sánh với .NET / WPF

| CSS | WPF |
|---|---|
| `padding` | `Padding` của Control |
| `margin` | `Margin` của Control |
| `border` | `Border` element bao ngoài |
| `width` / `height` | `Width` / `Height` |
| `min-width` / `max-width` | `MinWidth` / `MaxWidth` |
| `box-sizing: border-box` | WPF mặc định đã giống `border-box` |
| `overflow: hidden` | `ClipToBounds="True"` |
| Margin collapsing | WPF **không có** hiện tượng này — CSS đặc thù |

WPF dev sẽ thấy thuộc tính khá tương tự, chỉ có **margin collapsing** là đặc sản CSS phải làm quen.

## Code mẫu

Tạo `02-box-model.html`:

```html
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <title>Bài 2 — Box Model</title>
    <style>
      /* Best practice: áp border-box cho mọi element */
      *, *::before, *::after {
        box-sizing: border-box;
      }

      body {
        font-family: sans-serif;
        background: #f3f4f6;
        margin: 0;
        padding: 24px;
      }

      h2 { margin-top: 32px; }

      /* ----- Demo box model các lớp ----- */
      .box-demo {
        width: 300px;
        height: 100px;
        padding: 20px;
        border: 4px solid #2563eb;
        margin: 16px;
        background: white;
        color: #1f2937;
      }

      /* ----- content-box vs border-box ----- */
      .compare {
        display: flex;       /* tạm dùng để xếp ngang, sẽ học chi tiết Bài 5 */
        gap: 16px;
        align-items: flex-start;
      }
      .compare > div {
        background: white;
        padding: 8px;
        font-family: monospace;
        font-size: 13px;
      }
      .content-box {
        box-sizing: content-box;
        width: 200px;
        padding: 20px;
        border: 4px solid #ef4444;
      }
      .border-box {
        box-sizing: border-box;
        width: 200px;
        padding: 20px;
        border: 4px solid #16a34a;
      }

      /* ----- Margin collapsing demo ----- */
      .collapse-demo p {
        background: #fef3c7;
        margin: 30px;       /* các <p> dính nhau cách 30px chứ không phải 60px */
        padding: 8px;
      }

      /* ----- Canh giữa với margin auto ----- */
      .centered {
        width: 80%;
        max-width: 500px;
        margin: 0 auto;
        padding: 24px;
        background: white;
        border: 1px dashed #6b7280;
      }

      /* ----- min/max width demo ----- */
      .resize-me {
        width: 100%;
        max-width: 400px;
        min-height: 80px;
        padding: 16px;
        background: #dbeafe;
        border-left: 4px solid #2563eb;
      }

      /* ----- Border-radius ----- */
      .pill {
        display: inline-block;
        background: #2563eb;
        color: white;
        padding: 6px 16px;
        border-radius: 999px;
      }
      .circle {
        width: 80px;
        height: 80px;
        background: #16a34a;
        border-radius: 50%;
        display: inline-block;
      }

      /* ----- Overflow ----- */
      .overflow-box {
        width: 220px;
        height: 80px;
        background: white;
        border: 2px solid #ef4444;
        padding: 8px;
        overflow: auto;       /* đổi thử thành hidden / visible / scroll */
      }
    </style>
  </head>
  <body>
    <h1>Box Model</h1>

    <h2>1. Cấu trúc box (mở DevTools → tab Computed)</h2>
    <div class="box-demo">
      Đây là content. Border xanh, padding 20px, margin 16px.
    </div>

    <h2>2. content-box vs border-box (cùng width: 200px)</h2>
    <div class="compare">
      <div class="content-box">content-box<br>width: 200px<br>thực: 248px</div>
      <div class="border-box">border-box<br>width: 200px<br>thực: 200px</div>
    </div>

    <h2>3. Margin collapsing</h2>
    <div class="collapse-demo">
      <p>Đoạn 1 (margin 30px)</p>
      <p>Đoạn 2 (margin 30px) — khoảng cách với đoạn 1 chỉ 30px, không phải 60px.</p>
      <p>Đoạn 3</p>
    </div>

    <h2>4. Canh giữa với margin: 0 auto</h2>
    <div class="centered">
      <p>Tôi rộng 80% (max 500px) và được margin: 0 auto canh giữa trang.</p>
    </div>

    <h2>5. Responsive nhờ max-width</h2>
    <div class="resize-me">
      Tôi có width: 100% nhưng max-width: 400px. Thử resize cửa sổ trình duyệt nhỏ lại để xem tôi co lại.
    </div>

    <h2>6. Border-radius</h2>
    <p>
      <span class="pill">Pill badge</span>
      <span class="circle"></span>
    </p>

    <h2>7. Overflow</h2>
    <div class="overflow-box">
      Lorem ipsum dolor sit amet consectetur adipisicing elit. Maxime,
      voluptatum natus. Asperiores eos, vero placeat error nulla quidem
      delectus ullam, autem quaerat sequi non quam beatae sapiente quos
      modi soluta!
    </div>
  </body>
</html>
```

Mở file. Với phần demo Box model (mục 1), nhấn F12 → tab Elements → click `<div class="box-demo">` → tab Computed bên phải → kéo xuống → thấy sơ đồ box model với số cụ thể.

## Thực hành

### Bài 1 — Warm-up DevTools box model (~5 phút)

1. Mở `02-box-model.html`, click vào element `.box-demo` trong DevTools.
2. Trong sơ đồ Box model, **click trực tiếp** vào số padding-top → đổi thành `50` → xem element thay đổi ngay.
3. Trong tab Console gõ:
   ```js
   const el = document.querySelector('.box-demo');
   const r = el.getBoundingClientRect();
   console.log('width:', r.width, 'height:', r.height);
   ```

### Bài 2 — Bài chính (~25 phút)

Tạo folder `bai-tap-box/` với 2 file `index.html` và `style.css`. Mục tiêu: tạo 1 trang gồm 3 card sản phẩm.

**HTML** (`index.html`):

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Card sản phẩm</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <main class="container">
    <h1>Sản phẩm nổi bật</h1>

    <article class="card">
      <h2 class="card__title">Laptop Dell XPS 13</h2>
      <p class="card__price">28.990.000đ</p>
      <p class="card__desc">Mỏng nhẹ, hiệu năng cao, pin trâu.</p>
      <button class="card__btn">Thêm vào giỏ</button>
    </article>

    <article class="card">
      <h2 class="card__title">MacBook Air M3</h2>
      <p class="card__price">32.490.000đ</p>
      <p class="card__desc">Chip M3, bền bỉ, hệ sinh thái Apple.</p>
      <button class="card__btn">Thêm vào giỏ</button>
    </article>

    <article class="card">
      <h2 class="card__title">ThinkPad X1 Carbon</h2>
      <p class="card__price">35.000.000đ</p>
      <p class="card__desc">Bàn phím huyền thoại, business-class.</p>
      <button class="card__btn">Thêm vào giỏ</button>
    </article>
  </main>
</body>
</html>
```

**Yêu cầu CSS** (`style.css`):

1. Reset `box-sizing: border-box` cho mọi element.
2. `body`: font sans-serif, nền `#f3f4f6`, không có margin mặc định.
3. `.container`: max-width 800px, margin `0 auto`, padding `24px`.
4. `.card`:
   - Nền trắng, padding `16px`, border-radius `8px`.
   - Border `1px solid #e5e7eb`.
   - Margin-bottom `16px` để cách nhau.
   - Min-height `180px`.
5. `.card__title`:
   - Margin top `0` (loại bỏ margin mặc định của `<h2>`).
   - Margin-bottom `4px`.
   - Color `#1f2937`.
6. `.card__price`:
   - Font-size `1.25rem`, in đậm.
   - Color `#ef4444`.
   - Margin `4px 0 12px 0`.
7. `.card__desc`:
   - Color `#6b7280`.
   - Margin `0 0 16px 0`.
8. `.card__btn`:
   - Padding `8px 16px`.
   - Background `#2563eb`, color trắng.
   - Border `none`, border-radius `4px`, cursor `pointer`.
   - Khi hover: background `#1d4ed8`.

Kiểm tra:
- 3 card xếp dọc, có khoảng cách 16px giữa các card.
- Mỗi card có shadow nội tại (border) và bo góc.
- Card trông gọn gàng, button hover đổi màu.

### Bài 3 — Thử thách (optional)

- Thêm `box-shadow: 0 2px 8px rgba(0,0,0,0.06);` cho `.card` để có "đổ bóng nhẹ".
- Khi hover vào `.card`, đổi `box-shadow` to hơn và translate lên 2px:
  ```css
  .card:hover {
    box-shadow: 0 8px 20px rgba(0,0,0,0.12);
    transform: translateY(-2px);
    transition: 0.2s;
  }
  ```
- Đặt `.container` có border 1px solid đỏ để **debug** xem container đến đâu — rồi xoá border sau khi hiểu.

## Tự kiểm tra

- [ ] Tôi vẽ được sơ đồ 4 lớp của box model.
- [ ] Tôi biết shorthand `padding: 10px 20px 30px 40px` đi theo thứ tự nào (TRBL).
- [ ] Tôi biết tại sao mọi project nên dùng `box-sizing: border-box`.
- [ ] Tôi giải thích được margin collapsing và 1 cách tránh.
- [ ] Tôi biết khi nào dùng `rem` vs `px` vs `%`.
- [ ] Tôi canh giữa được 1 block element bằng `margin: 0 auto`.
- [ ] Tôi đọc được Box model trong DevTools tab Computed.

## Tham khảo

- MDN — Box model: <https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/The_box_model>
- MDN — Mastering margin collapsing: <https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Box_Model/Mastering_margin_collapsing>
- MDN — CSS values and units: <https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Values_and_Units>

---

⬅ [Bài 1: Selector & Cascading](./01-css-la-gi-selector-cascading.md) &nbsp;|&nbsp; ➡ [Bài 3: Color, font, text styling](./03-color-font-text-styling.md)
