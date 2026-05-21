# Giai đoạn 2 - Bài 3: Color, font, text styling

## Mục tiêu

Sau bài này bạn sẽ:

- Biết các cách viết **màu** trong CSS: tên màu, hex, `rgb()`, `rgba()`, `hsl()`.
- Hiểu khái niệm **alpha channel** (độ trong suốt).
- Sử dụng được các thuộc tính **font**: `font-family`, `font-size`, `font-weight`, `font-style`.
- Hiểu khái niệm **font fallback stack** và **web-safe fonts**.
- Biết cách dùng **Google Fonts** để nhúng font tùy ý.
- Sử dụng các thuộc tính **text**: `text-align`, `text-decoration`, `text-transform`, `line-height`, `letter-spacing`, `word-spacing`.
- Biết các thuộc tính bổ sung: `background`, `box-shadow`, `opacity`.

## Lý thuyết

### 1. Màu sắc trong CSS

CSS hỗ trợ nhiều cách viết màu. Chọn cách nào tùy thói quen, nhưng nên **nhất quán** trong project.

#### Tên màu (named colors)

```css
.x { color: red; }
.x { color: blue; }
.x { color: tomato; }      /* hơn 140 tên màu CSS hỗ trợ */
.x { color: transparent; }
.x { color: currentColor;} /* "kế thừa" từ color hiện tại */
```

Tên màu dễ nhớ nhưng giới hạn — không đủ cho design tinh tế. Chủ yếu dùng cho test nhanh.

#### Hex — phổ biến nhất

```css
.x { color: #ff0000; }     /* đỏ - 6 ký tự */
.x { color: #f00; }        /* viết tắt 3 ký tự (chỉ khi mỗi cặp giống nhau) */
.x { color: #2563eb; }     /* xanh dương đẹp */
.x { color: #ff000080; }   /* 8 ký tự = RGB + alpha (mới) */
```

Mỗi cặp 2 ký tự = 1 màu (Red, Green, Blue), giá trị 00→FF (0→255):

- `#000000` = đen
- `#FFFFFF` = trắng
- `#FF0000` = đỏ thuần
- `#808080` = xám 50%

Mẹo: nhìn vào cặp đầu (R) — nếu lớn hơn 2 cặp kia → ngả đỏ.

#### `rgb()` và `rgba()`

```css
.x { color: rgb(255, 0, 0); }            /* đỏ */
.x { color: rgb(37, 99, 235); }          /* tương đương #2563eb */
.x { color: rgba(255, 0, 0, 0.5); }      /* đỏ trong suốt 50% */
.x { color: rgb(255 0 0 / 50%); }        /* cú pháp mới: dấu / cho alpha */
```

`rgba` thêm 1 tham số **alpha** (`0` = trong suốt hoàn toàn → `1` = đặc).

#### `hsl()` và `hsla()` — trực quan với designer

```css
.x { color: hsl(0,   100%, 50%); }       /* đỏ */
.x { color: hsl(120, 100%, 50%); }       /* xanh lá */
.x { color: hsl(240, 100%, 50%); }       /* xanh dương */
.x { color: hsla(0, 100%, 50%, 0.5); }   /* đỏ trong suốt */
```

`HSL` = Hue (màu, 0–360°) / Saturation (độ bão hòa, 0–100%) / Lightness (độ sáng, 0–100%).

Ưu điểm: dễ tạo biến thể "đậm hơn / nhạt hơn" cùng tone (giảm L), hoặc đổi tone (đổi H).

### 2. Bảng cheat — các màu thường dùng

```css
/* Xám trung tính (Tailwind palette) */
--gray-50:  #f9fafb;
--gray-100: #f3f4f6;
--gray-200: #e5e7eb;
--gray-500: #6b7280;
--gray-900: #111827;

/* Màu chính */
--blue:   #2563eb;
--green:  #16a34a;
--red:    #ef4444;
--yellow: #f59e0b;
--purple: #7c3aed;
```

(Cú pháp `--name` là **CSS variable**, sẽ giới thiệu ở phần "Bonus" cuối bài.)

### 3. Font — chữ

#### `font-family`

```css
body {
  font-family: "Inter", "Segoe UI", Arial, sans-serif;
}
```

- Liệt kê **chuỗi font** theo thứ tự ưu tiên. Trình duyệt thử font đầu, không có thì dùng font kế tiếp.
- Font 1 từ thì không cần ngoặc kép. Font có dấu cách hoặc ký tự đặc biệt → ngoặc kép.
- **Cuối stack luôn là 1 generic family**: `serif`, `sans-serif`, `monospace`, `cursive`, `fantasy`, `system-ui` — để fallback khi máy người dùng không có font nào trong list.

#### Web-safe fonts (gần như mọi OS đều có)

| Sans-serif | Serif | Monospace |
|---|---|---|
| Arial | Times New Roman | Courier New |
| Helvetica | Georgia | Consolas |
| Verdana | Palatino | Menlo |
| Tahoma | Garamond | Monaco |
| Segoe UI | | |

Stack an toàn cho UI hiện đại:

```css
body {
  font-family:
    -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue",
    Arial, sans-serif;
}
```

Stack này dùng **font hệ thống** — load nhanh, đẹp trên mọi OS.

#### `font-size`

```css
.x { font-size: 16px; }
.x { font-size: 1rem; }     /* 1rem = font-size của <html>, mặc định 16px */
.x { font-size: 1.25rem; }  /* 20px */
.x { font-size: 2em; }      /* 2 lần font-size cha */
.x { font-size: 100%; }     /* = font-size cha */
```

**Best practice**: dùng `rem` cho font-size để dễ tăng/giảm toàn trang (chỉnh ở `html { font-size: ... }`).

Thang font-size phổ biến:

| Vai trò | rem | px |
|---|---|---|
| Tiny | 0.75rem | 12px |
| Small | 0.875rem | 14px |
| Base (body) | 1rem | 16px |
| Large | 1.125rem | 18px |
| H4 | 1.25rem | 20px |
| H3 | 1.5rem | 24px |
| H2 | 1.875rem | 30px |
| H1 | 2.25rem | 36px |

#### `font-weight`

```css
.x { font-weight: 400; }   /* normal */
.x { font-weight: 700; }   /* bold */
.x { font-weight: bold; }  /* = 700 */
.x { font-weight: 300; }   /* light */
.x { font-weight: 900; }   /* extra bold */
```

Giá trị 100–900 (chia hệ 100). 400 = thường, 700 = đậm. Font phải hỗ trợ weight đó mới hiển thị đúng (mặc định Arial có 400 và 700; muốn 300 phải load font hỗ trợ).

#### `font-style`

```css
.x { font-style: normal; }
.x { font-style: italic; }
```

#### Shorthand `font`

```css
.x {
  font: italic 700 16px/1.5 "Inter", sans-serif;
  /*    style  weight size/line-height  family */
}
```

Ít dùng vì hay quên thứ tự. Cứ viết tách cho rõ.

### 4. Google Fonts — nhúng font tùy ý

Mở <https://fonts.google.com/>, chọn font (vd: "Inter"), copy thẻ link, dán vào `<head>` HTML:

```html
<head>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap"
    rel="stylesheet"
  >
</head>
```

Trong CSS:

```css
body { font-family: "Inter", sans-serif; }
```

Lưu ý: chọn càng ít weight càng tốt (file load nhỏ). `display=swap` giúp text hiển thị tạm bằng font fallback trong khi font đang tải.

### 5. Text properties

#### `text-align`

```css
.x { text-align: left; }     /* mặc định */
.x { text-align: center; }
.x { text-align: right; }
.x { text-align: justify; }  /* căn đều 2 lề */
```

#### `text-decoration`

```css
.x { text-decoration: none; }              /* bỏ gạch chân của link */
.x { text-decoration: underline; }
.x { text-decoration: line-through; }      /* gạch ngang */
.x { text-decoration: underline wavy red; }/* gạch chân lượn sóng đỏ */
```

#### `text-transform`

```css
.x { text-transform: uppercase; }   /* THÀNH HOA */
.x { text-transform: lowercase; }   /* thành thường */
.x { text-transform: capitalize; }  /* Viết Hoa Đầu Mỗi Từ */
.x { text-transform: none; }
```

#### `line-height` — chiều cao dòng

Cực kỳ quan trọng cho readability:

```css
body { line-height: 1.5; }     /* hệ số nhân với font-size — khuyến nghị 1.4–1.6 */
.title { line-height: 1.2; }   /* tiêu đề ít dòng → siết chặt */
```

#### `letter-spacing` & `word-spacing`

```css
.x {
  letter-spacing: 0.05em;  /* giãn ký tự */
  word-spacing: 4px;       /* giãn khoảng giữa các từ */
}
```

Heading viết HOA thường đẹp hơn khi tăng nhẹ `letter-spacing`.

### 6. Background

```css
.x {
  background-color: #f3f4f6;
  background-image: url("photo.jpg");
  background-size: cover;             /* phủ kín, có thể crop */
  background-size: contain;           /* chứa vừa, có thể có khoảng trống */
  background-position: center;
  background-repeat: no-repeat;
}

/* Shorthand */
.x {
  background: #f3f4f6 url("photo.jpg") center / cover no-repeat;
}

/* Gradient */
.x { background: linear-gradient(135deg, #2563eb, #7c3aed); }
.x { background: radial-gradient(circle, yellow, red); }
```

### 7. `box-shadow` — đổ bóng

```css
.x {
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);                /* shadow nhẹ */
  box-shadow: 0 8px 24px rgba(0,0,0,0.15);              /* shadow vừa */
  box-shadow: 0 0 0 3px #2563eb;                        /* outline ring */
  box-shadow: inset 0 2px 4px rgba(0,0,0,0.1);          /* shadow trong */
}
```

Cú pháp: `offset-x offset-y blur spread color`.

### 8. `opacity` — độ trong suốt cả element

```css
.x { opacity: 0.5; }   /* trong suốt 50% — áp cả children */
.x { opacity: 0; }     /* hoàn toàn trong suốt nhưng VẪN chiếm chỗ */
```

Khác `rgba`: `opacity` ảnh hưởng **toàn bộ element và con cháu**. `rgba` chỉ ảnh hưởng 1 thuộc tính cụ thể (vd: chỉ riêng `background-color`).

### 9. Bonus — CSS Variables

```css
:root {
  --primary: #2563eb;
  --gap: 16px;
}

.btn {
  background: var(--primary);
  padding: var(--gap);
}
```

Define ở `:root` (= `<html>`) để dùng toàn trang. Khi muốn đổi theme, chỉ cần đổi ở 1 chỗ.

Rất hữu ích sau này khi làm Vue + theme.

## Mô tả & Giải thích

### Contrast — Khi nào font đen, khi nào font trắng?

Quy tắc đơn giản: **nền sáng → chữ tối; nền tối → chữ sáng**.

Đừng dùng `#000` (đen tuyệt đối) cho chữ — quá đối lập, mỏi mắt. Dùng `#1f2937` hoặc `#111827`.
Đừng dùng `#fff` thuần cho nền — hơi chói. `#f9fafb` mềm hơn.

WCAG (Web Content Accessibility Guidelines) yêu cầu contrast ratio:
- Text thường: **≥ 4.5:1**.
- Text lớn (≥ 18pt): **≥ 3:1**.

DevTools có công cụ check contrast: tab Styles → click vào ô màu trong `color: ...` → có hiển thị contrast ratio so với background.

### Font system stack — Apple, Windows, Android

Cách font đẹp nhất + load nhanh nhất: dùng font **hệ thống** của mỗi OS. Stack chuẩn:

```css
font-family:
  -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue",
  Arial, "Noto Sans", sans-serif;
```

- macOS/iOS: `-apple-system` (San Francisco).
- Windows: `Segoe UI`.
- Android: `Roboto`.

Trên các OS khác lần lượt fallback. Không cần tải font → page load nhanh hơn 200ms–500ms so với Google Fonts.

### So sánh với .NET / WPF

| CSS | WPF / XAML |
|---|---|
| `color: #2563eb` | `Foreground="#2563EB"` |
| `background-color` | `Background` |
| `font-family` | `FontFamily` |
| `font-size: 16px` | `FontSize="16"` |
| `font-weight: 700` | `FontWeight="Bold"` |
| `font-style: italic` | `FontStyle="Italic"` |
| `text-align: center` | `TextAlignment="Center"` |
| `text-decoration: underline` | `TextDecorations="Underline"` |
| `line-height` | `LineHeight` |
| `box-shadow` | `DropShadowEffect` |
| `opacity: 0.5` | `Opacity="0.5"` |
| CSS variables `--primary` | DynamicResource trong XAML |

Rất song ánh. Phần mới so với WPF: gradient và Google Fonts.

## Code mẫu

Tạo folder `03-typography/` với 2 file:

**`index.html`**:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 3 — Typography & Color</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <main class="container">
    <h1 class="hero-title">Học CSS Typography</h1>
    <p class="lead">
      Tạo trang đẹp bằng cách kết hợp <strong>màu sắc</strong>,
      <em>font chữ</em>, và spacing hợp lý.
    </p>

    <section>
      <h2>Bảng màu chính</h2>
      <div class="swatches">
        <div class="swatch swatch--blue">#2563eb</div>
        <div class="swatch swatch--green">#16a34a</div>
        <div class="swatch swatch--red">#ef4444</div>
        <div class="swatch swatch--gray">#6b7280</div>
      </div>
    </section>

    <section>
      <h2>Heading hierarchy</h2>
      <h1>Heading 1 — 2.25rem</h1>
      <h2>Heading 2 — 1.875rem</h2>
      <h3>Heading 3 — 1.5rem</h3>
      <h4>Heading 4 — 1.25rem</h4>
      <p>Body text — 1rem (16px). Đây là size text mặc định cho đoạn văn.</p>
      <p class="small">Small text — 0.875rem (14px). Dùng cho caption, note.</p>
    </section>

    <section>
      <h2>Text styling</h2>
      <p class="uppercase tracking-wide">UPPERCASE WITH LETTER-SPACING</p>
      <p class="capitalize">capitalize first letter of each word</p>
      <p class="italic">Italic text</p>
      <p class="strike">Đường gạch ngang trên text</p>
      <p><a href="#">Link mặc định</a> vs <a href="#" class="no-underline">Link bỏ gạch chân</a></p>
    </section>

    <section>
      <h2>Card với shadow & opacity</h2>
      <div class="card">
        <h3>Card title</h3>
        <p>Đây là card có shadow nhẹ và border-radius.</p>
        <span class="badge">NEW</span>
      </div>
    </section>

    <section>
      <h2>Background gradient</h2>
      <div class="hero">
        <h2>Vue 3 cho dev .NET</h2>
        <p>Lộ trình 60 bài, từ con số 0.</p>
      </div>
    </section>
  </main>
</body>
</html>
```

**`style.css`**:

```css
*, *::before, *::after { box-sizing: border-box; }

:root {
  /* CSS variables — dùng toàn trang */
  --primary: #2563eb;
  --primary-dark: #1d4ed8;
  --green: #16a34a;
  --red: #ef4444;
  --gray-50: #f9fafb;
  --gray-200: #e5e7eb;
  --gray-500: #6b7280;
  --gray-900: #111827;
}

body {
  margin: 0;
  font-family: "Inter", -apple-system, "Segoe UI", Roboto, sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  color: var(--gray-900);
  background: var(--gray-50);
}

.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 32px 24px;
}

section { margin-top: 40px; }

h1 { font-size: 2.25rem; line-height: 1.2; font-weight: 700; }
h2 { font-size: 1.875rem; line-height: 1.3; font-weight: 700; color: var(--primary); }
h3 { font-size: 1.5rem; font-weight: 600; }
h4 { font-size: 1.25rem; font-weight: 600; }

.hero-title { letter-spacing: -0.02em; }   /* siết nhẹ cho heading lớn */

.lead {
  font-size: 1.125rem;
  color: var(--gray-500);
}

.small { font-size: 0.875rem; color: var(--gray-500); }

/* Text utilities */
.uppercase     { text-transform: uppercase; }
.capitalize    { text-transform: capitalize; }
.italic        { font-style: italic; }
.strike        { text-decoration: line-through; }
.tracking-wide { letter-spacing: 0.1em; }
.no-underline  { text-decoration: none; }

/* Color swatches demo */
.swatches { display: flex; gap: 12px; flex-wrap: wrap; }
.swatch {
  width: 120px;
  height: 80px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-family: monospace;
  font-size: 0.875rem;
  box-shadow: 0 2px 4px rgba(0,0,0,0.06);
}
.swatch--blue  { background: var(--primary); }
.swatch--green { background: var(--green); }
.swatch--red   { background: var(--red); }
.swatch--gray  { background: var(--gray-500); }

/* Card */
.card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.06);
  position: relative;
}
.badge {
  position: absolute;
  top: 16px;
  right: 16px;
  background: var(--red);
  color: white;
  font-size: 0.75rem;
  font-weight: 700;
  padding: 4px 10px;
  border-radius: 999px;
  letter-spacing: 0.05em;
}

/* Hero gradient */
.hero {
  background: linear-gradient(135deg, var(--primary), #7c3aed);
  color: white;
  padding: 40px 24px;
  border-radius: 12px;
  text-align: center;
}
.hero h2 { color: white; margin: 0 0 8px; }
.hero p  { margin: 0; opacity: 0.9; }

/* Links */
a { color: var(--primary); }
a:hover { color: var(--primary-dark); }
```

Mở file: bạn sẽ thấy trang đã có "look" hiện đại, không còn "xấu" như HTML thuần.

## Thực hành

### Bài 1 — Warm-up (~5 phút)

1. Trong DevTools, click vào `.swatch--blue` → tab Styles → click vào ô màu cạnh `background:` → hiện picker → đổi sang màu khác.
2. Thử đổi `--primary: #2563eb;` trong `:root` → mọi nơi dùng `var(--primary)` đổi cùng lúc.
3. Console gõ:
   ```js
   getComputedStyle(document.documentElement).getPropertyValue('--primary')
   ```

### Bài 2 — Bài chính (~30 phút)

**Áp typography vào trang CV** (file `cv.html` đã viết ở GĐ1 Bài 6):

1. Mở lại file `cv.html` từ thư mục `01-html-can-ban/cv-cua-toi/`.
2. **Tách CSS** ra file riêng `cv.css` (gỡ phần `<style>` trong `<head>`, thay bằng `<link rel="stylesheet" href="cv.css">`).
3. Áp dụng vào `cv.css`:
   - Nhúng Google Font "Inter" (weight 400, 600, 700).
   - Đặt CSS variables ở `:root`: `--primary`, `--text`, `--muted`, `--border`.
   - `body` dùng Inter, font-size 1rem, line-height 1.6, color `--text`.
   - `h1` font-size 2.25rem, weight 700, letter-spacing -0.02em.
   - `h2` font-size 1.5rem, weight 600, color `--primary`, border-bottom 2px solid `--border`.
   - `h3` font-size 1.25rem, weight 600.
   - Mọi `<a>` không gạch chân, color `--primary`, khi hover thì gạch chân.
   - Section "Kỹ năng" table: header in HOA + `letter-spacing: 0.05em`.
   - Header CV (ảnh + tên) có background gradient nhẹ và `border-radius: 12px`.
   - Mọi card-like (`<article>`) có shadow `0 2px 8px rgba(0,0,0,0.06)`.
4. Kiểm tra:
   - Trang trông gọn gàng, font dễ đọc.
   - Khi resize trình duyệt, layout vẫn hợp lý (mặc dù chưa làm responsive — chỉ test).

### Bài 3 — Thử thách (optional)

- Thêm "dark mode" bằng cách viết:
  ```css
  @media (prefers-color-scheme: dark) {
    :root {
      --text: #f9fafb;
      --muted: #9ca3af;
      --border: #374151;
      /* body background đổi sang #111827 */
    }
    body { background: #111827; }
  }
  ```
  Bật dark mode trong Windows Settings → trang tự đổi.
- Dùng `linear-gradient` cho 1 button `Hire Me` to.
- Dùng `text-shadow` cho heading hero của CV.

## Tự kiểm tra

- [ ] Tôi biết 4 cách viết màu trong CSS và khi nào dùng cách nào.
- [ ] Tôi hiểu alpha channel — biết `rgba` khác `opacity` thế nào.
- [ ] Tôi biết viết stack `font-family` có fallback.
- [ ] Tôi nhúng được Google Fonts vào trang.
- [ ] Tôi biết `line-height` lý tưởng cho body là 1.4–1.6.
- [ ] Tôi định nghĩa và sử dụng được CSS variables.
- [ ] Tôi biết check contrast trong DevTools cho accessibility.

## Tham khảo

- MDN — Colors: <https://developer.mozilla.org/en-US/docs/Web/CSS/color_value>
- MDN — Fonts: <https://developer.mozilla.org/en-US/docs/Learn/CSS/Styling_text>
- Google Fonts: <https://fonts.google.com/>
- Tailwind color palette (tham khảo bảng màu chất lượng): <https://tailwindcss.com/docs/customizing-colors>
- WebAIM contrast checker: <https://webaim.org/resources/contrastchecker/>

---

⬅ [Bài 2: Box model](./02-box-model.md) &nbsp;|&nbsp; ➡ [Bài 4: Display block/inline/inline-block](./04-display-block-inline.md)
