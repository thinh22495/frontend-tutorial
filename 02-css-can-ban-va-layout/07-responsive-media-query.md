# Giai đoạn 2 - Bài 7: Responsive design với media query

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **Responsive Web Design** là gì và vì sao bắt buộc trong web hiện đại.
- Biết tầm quan trọng của `<meta name="viewport">`.
- Sử dụng **media query** `@media` để áp CSS khác nhau theo kích thước màn hình.
- Phân biệt cách tiếp cận **Mobile-first** và Desktop-first.
- Biết các **breakpoint** phổ biến (320, 640, 768, 1024, 1280, 1536px).
- Áp dụng kỹ thuật **fluid typography** với `clamp()`.
- Hiểu `prefers-color-scheme` (dark mode) và `prefers-reduced-motion` (accessibility).
- Hoàn thiện trang **CV cá nhân** từ GĐ1/Bài 3 thành responsive hoàn chỉnh.

## Lý thuyết

### 1. Responsive là gì?

**Responsive Web Design (RWD)**: 1 trang web duy nhất, tự thay đổi layout/hình thức để hiển thị **tối ưu trên mọi kích thước màn hình** — từ điện thoại 320px đến TV 4K 3840px.

3 nguyên lý cốt lõi của RWD:

1. **Fluid grids** — dùng `%`, `fr` thay vì `px` cố định.
2. **Flexible images** — `max-width: 100%` để ảnh không tràn.
3. **Media queries** — áp CSS theo điều kiện màn hình.

**Hiện trạng 2026**: ~60% traffic web đến từ mobile. Bạn KHÔNG được phép bỏ qua responsive.

### 2. `<meta name="viewport">` — Bắt buộc số 1

```html
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
</head>
```

Không có dòng này, trang trên mobile sẽ bị **zoom out** rất nhỏ (như xem desktop trên màn 5 inch). Mọi trang HTML hiện đại đều có nó.

- `width=device-width`: chiều rộng = chiều rộng thiết bị thật.
- `initial-scale=1`: zoom mặc định 100%.

### 3. Media Query — Cú pháp

```css
/* CSS áp khi viewport >= 768px (tablet trở lên) */
@media (min-width: 768px) {
  .container { padding: 32px; }
  .nav { display: flex; }
}

/* CSS áp khi viewport <= 640px (mobile) */
@media (max-width: 640px) {
  .sidebar { display: none; }
}

/* Kết hợp điều kiện */
@media (min-width: 768px) and (max-width: 1024px) {
  /* tablet only */
}

/* Hoặc nhiều điều kiện (như OR) */
@media (max-width: 480px), (orientation: landscape) {
  /* ... */
}
```

### 4. Breakpoint phổ biến

Không có chuẩn cố định, nhưng các framework lớn (Bootstrap, Tailwind) đồng thuận:

| Tên | Min-width | Thiết bị |
|---|---|---|
| `xs` (mobile) | 0px | điện thoại nhỏ |
| `sm` | 640px | điện thoại lớn / phablet |
| `md` | 768px | tablet dọc |
| `lg` | 1024px | tablet ngang / laptop nhỏ |
| `xl` | 1280px | desktop |
| `2xl` | 1536px | màn lớn |

```css
/* Mobile-first ví dụ */
.container { padding: 16px; }                     /* mobile */
@media (min-width: 640px)  { .container { padding: 24px; } }
@media (min-width: 768px)  { .container { padding: 32px; max-width: 720px; margin: 0 auto; } }
@media (min-width: 1024px) { .container { max-width: 960px; } }
@media (min-width: 1280px) { .container { max-width: 1200px; } }
```

### 5. Mobile-first vs Desktop-first

#### Mobile-first (KHUYÊN DÙNG)

Viết CSS cho mobile **trước**, rồi dùng `min-width` để **mở rộng** cho màn lớn:

```css
/* Mobile - mặc định */
.layout {
  display: block;
}

/* Tablet trở lên: chuyển grid */
@media (min-width: 768px) {
  .layout {
    display: grid;
    grid-template-columns: 200px 1fr;
  }
}
```

Lý do:
- 60% user dùng mobile → ưu tiên trải nghiệm mobile.
- CSS mobile thường đơn giản (xếp dọc); CSS desktop thường phức tạp hơn → viết simple trước, complex sau, dễ debug.

#### Desktop-first (cũ hơn)

Viết CSS cho desktop, dùng `max-width` để thu gọn:

```css
.layout { display: grid; grid-template-columns: 200px 1fr; }
@media (max-width: 767px) { .layout { display: block; } }
```

Hợp lý khi sản phẩm chính là dashboard desktop ít dùng mobile. Nhưng hiếm.

### 6. Đơn vị responsive

| Đơn vị | Mô tả | Khi nào |
|---|---|---|
| `%` | % của cha | width của container |
| `vw` | % chiều rộng viewport | full-screen hero |
| `vh` | % chiều cao viewport | full-screen section |
| `rem` | × font-size của `<html>` | font, spacing |
| `em` | × font-size của cha | padding nội text |
| `ch` | width của ký tự "0" | width của input |
| `clamp(min, preferred, max)` | giá trị "co dãn" giới hạn | font-size fluid |

### 7. `clamp()` — Fluid Typography (siêu hữu ích)

```css
h1 {
  /* Tối thiểu 1.5rem, lý tưởng 5vw, tối đa 3rem */
  font-size: clamp(1.5rem, 5vw, 3rem);
}
```

Trên màn rất hẹp: font 1.5rem. Trên màn rộng: font 3rem. Ở giữa: font tỷ lệ với 5vw.

**Không cần media query** cho font-size nữa.

Pattern thông dụng:

```css
:root { font-size: clamp(15px, 1vw + 0.5rem, 18px); }   /* base */
h1    { font-size: clamp(2rem, 5vw, 3.5rem); }
.hero { padding: clamp(2rem, 8vw, 6rem) 1rem; }
```

### 8. Hình ảnh responsive

```css
img {
  max-width: 100%;   /* không bao giờ tràn ra ngoài cha */
  height: auto;      /* giữ tỷ lệ */
  display: block;    /* loại khoảng trắng dưới ảnh (do inline) */
}
```

Đặt 3 dòng này trong reset CSS — quy ước.

Nâng cao — `srcset` cho ảnh nhiều kích thước:

```html
<img
  src="photo-medium.jpg"
  srcset="
    photo-small.jpg 480w,
    photo-medium.jpg 800w,
    photo-large.jpg 1200w
  "
  sizes="(max-width: 600px) 100vw, 50vw"
  alt="..."
/>
```

Trình duyệt tự chọn ảnh phù hợp → tiết kiệm data.

### 9. Media query đặc biệt

#### `prefers-color-scheme` — Dark mode tự động

```css
:root {
  --bg: #ffffff;
  --text: #1f2937;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #111827;
    --text: #f9fafb;
  }
}

body { background: var(--bg); color: var(--text); }
```

Khi user bật dark mode trên OS → trang tự đổi.

#### `prefers-reduced-motion` — Accessibility

Có user bị say khi xem animation:

```css
.button { transition: transform 0.2s; }

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

#### `orientation`

```css
@media (orientation: landscape) { /* ngang */ }
@media (orientation: portrait)  { /* dọc */ }
```

### 10. DevTools Device Mode

Trong Chrome/Edge DevTools, nhấn icon "Toggle Device Toolbar" (Ctrl+Shift+M) — chế độ giả lập thiết bị:

- Dropdown phía trên chọn iPhone, iPad, Galaxy...
- Slider chiều rộng tùy chỉnh.
- Throttling (giả lập 3G để test).
- Print emulator để test in.

**Mọi developer responsive đều sống trong chế độ này.**

## Mô tả & Giải thích

### Quy trình thiết kế Responsive

1. **Bắt đầu từ mobile**: viết HTML theo thứ tự đọc tự nhiên (top → bottom).
2. **CSS mobile mặc định**: layout dọc, font nhỏ, padding nhỏ.
3. **Thêm breakpoint khi cần**: tăng dần từ 640px → 768px → 1024px. Mỗi breakpoint, hỏi: "Có chỗ thừa không tận dụng? Có thể chuyển sang multi-column?"
4. **Đừng quá nhiều breakpoint**: 2-3 là đủ cho hầu hết project (sm, md, lg).
5. **Test thật trên thiết bị**: DevTools tốt nhưng không thay được đt thật.

### Khi nào dùng media query? Khi nào không?

**Cố gắng không dùng** trước. Dùng:

- `flex-wrap: wrap` + `gap` → items tự xuống dòng.
- `grid-template-columns: repeat(auto-fit, minmax(...))` → grid tự responsive.
- `width: 100%; max-width: 1200px; margin: 0 auto` → container tự co.
- `clamp()` → font tự co dãn.

Chỉ dùng media query khi cần **đổi structure** thật sự, ví dụ:
- Sidebar trở thành burger menu trên mobile.
- Grid 3 cột thành 1 cột.
- Show/hide phần tử khác nhau.

### Anti-pattern: media query mỗi 50px

```css
/* ❌ KHÔNG NÊN */
@media (min-width: 400px) { ... }
@media (min-width: 450px) { ... }
@media (min-width: 500px) { ... }
@media (min-width: 550px) { ... }
```

Quá nhiều breakpoint → CSS rối, khó maintain. Dùng `clamp()`, `auto-fit` cho phần co dãn liên tục.

### So sánh với .NET / WPF

| CSS Responsive | WPF |
|---|---|
| `@media (min-width: 768px)` | `VisualStateManager` với `AdaptiveTrigger` |
| `max-width: 1200px` | `MaxWidth="1200"` |
| `clamp()` | Không có equivalent (phải code thủ công) |
| `vw`/`vh` | `Window.ActualWidth * 0.5` (qua binding) |
| Mobile-first | Không phổ biến (WPF chủ yếu desktop) |
| `prefers-color-scheme: dark` | Light/Dark theme qua ResourceDictionary |

WPF có VisualStateManager + AdaptiveTrigger gần ý tưởng media query. Nhưng CSS thoải mái hơn nhiều.

## Code mẫu

Tạo `07-responsive.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Bài 7 — Responsive</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; }

    :root {
      /* Light theme variables */
      --bg: #ffffff;
      --text: #1f2937;
      --muted: #6b7280;
      --primary: #2563eb;
      --card-bg: #ffffff;
      --border: #e5e7eb;
    }

    /* Dark mode tự động theo OS */
    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #111827;
        --text: #f9fafb;
        --muted: #9ca3af;
        --primary: #60a5fa;
        --card-bg: #1f2937;
        --border: #374151;
      }
    }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    /* ===== Fluid typography ===== */
    h1 {
      font-size: clamp(1.75rem, 5vw, 3rem);
      line-height: 1.2;
      margin: 0 0 0.5em;
    }
    h2 { font-size: clamp(1.25rem, 3vw, 1.875rem); margin-top: 2em; color: var(--primary); }

    img { max-width: 100%; height: auto; display: block; }

    /* ===== Container responsive ===== */
    .container {
      width: 100%;
      max-width: 1200px;
      margin: 0 auto;
      padding: clamp(1rem, 3vw, 2rem);
    }

    /* ===== Header responsive ===== */
    .navbar {
      display: flex;
      flex-direction: column;
      gap: 12px;
      padding: 16px;
      background: var(--card-bg);
      border-bottom: 1px solid var(--border);
    }
    .navbar .brand { font-weight: bold; font-size: 1.25rem; color: var(--primary); }
    .navbar nav { display: flex; flex-wrap: wrap; gap: 16px; }
    .navbar nav a { color: var(--text); text-decoration: none; }
    .navbar nav a:hover { color: var(--primary); }

    /* Trên tablet trở lên: navbar 1 hàng ngang */
    @media (min-width: 768px) {
      .navbar {
        flex-direction: row;
        justify-content: space-between;
        align-items: center;
      }
    }

    /* ===== Grid sản phẩm (responsive bằng auto-fit, không cần MQ) ===== */
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
    }
    .product {
      background: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 12px;
    }
    .product h3 { margin: 8px 0 4px; font-size: 1rem; }
    .product .price { color: #ef4444; font-weight: bold; }

    /* ===== Two-column layout (sidebar + main) ===== */
    .layout {
      display: grid;
      grid-template-columns: 1fr;     /* mobile: 1 cột */
      gap: 16px;
      margin-top: 24px;
    }
    @media (min-width: 1024px) {
      .layout {
        grid-template-columns: 220px 1fr;  /* desktop: 2 cột */
      }
    }
    .layout aside, .layout main {
      background: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 16px;
    }

    /* ===== Helpful utilities ===== */
    .hide-on-mobile { display: none; }
    @media (min-width: 768px) {
      .hide-on-mobile { display: block; }
      .hide-on-desktop { display: none; }
    }

    /* Reduced motion */
    @media (prefers-reduced-motion: reduce) {
      * { animation: none !important; transition: none !important; }
    }

    .footer {
      text-align: center;
      padding: 24px;
      color: var(--muted);
      font-size: 0.875rem;
      margin-top: 40px;
    }
  </style>
</head>
<body>
  <header class="navbar">
    <div class="brand">🚀 VHEC Shop</div>
    <nav>
      <a href="#">Home</a>
      <a href="#">Products</a>
      <a href="#">Blog</a>
      <a href="#">Contact</a>
      <a href="#">Login</a>
    </nav>
  </header>

  <div class="container">
    <h1>Trang Responsive Demo</h1>
    <p>
      Resize cửa sổ (hoặc dùng <kbd>Ctrl+Shift+M</kbd> để vào Device Mode) để xem layout thay đổi.
    </p>
    <p class="hide-on-mobile">📺 Bạn đang xem trên màn rộng (≥768px).</p>
    <p class="hide-on-desktop">📱 Bạn đang xem trên mobile (&lt;768px).</p>

    <h2>Grid sản phẩm (auto-fit responsive)</h2>
    <div class="products">
      <article class="product">
        <img src="https://picsum.photos/seed/p1/300/200" alt="P1">
        <h3>Sản phẩm A</h3>
        <p class="price">100.000đ</p>
      </article>
      <article class="product">
        <img src="https://picsum.photos/seed/p2/300/200" alt="P2">
        <h3>Sản phẩm B</h3>
        <p class="price">200.000đ</p>
      </article>
      <article class="product">
        <img src="https://picsum.photos/seed/p3/300/200" alt="P3">
        <h3>Sản phẩm C</h3>
        <p class="price">300.000đ</p>
      </article>
      <article class="product">
        <img src="https://picsum.photos/seed/p4/300/200" alt="P4">
        <h3>Sản phẩm D</h3>
        <p class="price">400.000đ</p>
      </article>
      <article class="product">
        <img src="https://picsum.photos/seed/p5/300/200" alt="P5">
        <h3>Sản phẩm E</h3>
        <p class="price">500.000đ</p>
      </article>
    </div>

    <h2>Layout sidebar (đổi cấu trúc ở ≥1024px)</h2>
    <div class="layout">
      <aside>
        <h3>Bộ lọc</h3>
        <p>Giá, danh mục…</p>
      </aside>
      <main>
        <h3>Kết quả</h3>
        <p>
          Trên mobile, sidebar xếp dọc phía trên. Trên desktop (≥1024px),
          sidebar nằm bên trái, main bên phải.
        </p>
      </main>
    </div>
  </div>

  <footer class="footer">
    © 2026 VHEC — Trang dùng dark mode tự động và responsive đầy đủ.
  </footer>
</body>
</html>
```

Mở file, mở Device Mode (Ctrl+Shift+M), thử các kích thước iPhone SE / iPad / Desktop để cảm nhận.

## Thực hành

### Bài 1 — Warm-up DevTools Device Mode (~5 phút)

1. Mở `07-responsive.html`. Nhấn F12 → Ctrl+Shift+M để vào Device Mode.
2. Thử các preset: iPhone SE (375px), iPad (768px), Desktop (1440px).
3. Trong Console gõ `window.innerWidth` để xem chiều rộng hiện tại.
4. Đổi OS sang Dark mode (Windows Settings → Personalization → Colors → Dark) → trang tự đổi.

### Bài 2 — Bài chính: Làm responsive trang CV (~45 phút)

Đây là **bài tổng kết cả Giai đoạn 2**. Mở lại trang `cv.html` của bạn (đã áp typography ở Bài 3). Giờ làm responsive hoàn chỉnh.

**Yêu cầu**:

1. **Thêm `<meta name="viewport">`** vào `<head>` (nếu chưa có).

2. **Mobile-first layout** — viết CSS mặc định cho mobile:
   - Header CV: ảnh + tên xếp **dọc** (`flex-direction: column`), text căn giữa.
   - Navigation mục lục: links xếp **dọc**, mỗi link 1 hàng.
   - Section "Kỹ năng": table giữ nguyên (table responsive sẽ học sau, tạm `overflow-x: auto` cho phép cuộn ngang).
   - Section "Dự án": ảnh + nội dung xếp **dọc**.
   - Form contact: 1 cột, input full width.

3. **Tablet (≥768px)**:
   - Header: ảnh bên trái, text bên phải (`flex-direction: row`).
   - Mục lục: links xếp ngang (`flex-direction: row; gap: 16px`).
   - Form contact: 2 cột (`grid-template-columns: 1fr 1fr`), một số field span full width.

4. **Desktop (≥1024px)**:
   - Container max-width 900px, margin auto.
   - Thêm `<aside>` bên cạnh `<main>` chứa "Liên hệ nhanh" + "Tải PDF" — dùng grid 2 cột `1fr 280px`.
   - Tăng font-size H1 lên 3rem.

5. **Fluid typography** với `clamp()` cho H1 và H2.

6. **Dark mode tự động** với `prefers-color-scheme`:
   - Background đổi sang `#0b0b0c`.
   - Text đổi sang `#e5e7eb`.
   - Border đổi sang `#27272a`.
   - Tất cả qua CSS variables.

7. **Hình ảnh responsive**: `img { max-width: 100%; height: auto; }`.

8. **Print stylesheet** (bonus — chỉ áp khi in giấy):
   ```css
   @media print {
     nav, aside, .to-top, button { display: none; }
     body { font-size: 11pt; }
     a::after { content: " (" attr(href) ")"; font-size: 9pt; }
   }
   ```
   Nhấn Ctrl+P để xem CV trông như thế nào khi in.

**Kiểm tra**:
- Test trên 3 kích thước: iPhone SE (375px), iPad (768px), Desktop (1440px).
- Tất cả nội dung đọc được, không có scroll ngang.
- Dark mode hoạt động khi đổi OS theme.
- Lighthouse score Mobile ≥ 90 cả 4 mục (Performance, Accessibility, Best Practices, SEO).

### Bài 3 — Thử thách (optional)

- Tạo **burger menu** cho mobile: nút 3 gạch ☰ ở góc phải header; click hiện menu fullscreen (dùng `display: none` mặc định, `display: block` khi check checkbox hidden — hack CSS-only sẽ dùng `:checked`). Trên desktop, ẩn nút burger.
- Dùng `prefers-reduced-motion` để tắt hết animation cho user nhạy cảm.
- Lưu CSS variable trong `localStorage` để cho phép user **toggle dark mode thủ công** (cái này cần JS, sẽ học GĐ4).

## Tự kiểm tra

- [ ] Tôi luôn nhớ đặt `<meta name="viewport">` trong mọi file HTML.
- [ ] Tôi viết được media query mobile-first với `@media (min-width: ...)`.
- [ ] Tôi biết các breakpoint phổ biến: 640, 768, 1024, 1280px.
- [ ] Tôi dùng `clamp()` cho fluid typography.
- [ ] Tôi dùng `grid auto-fit + minmax` để làm responsive grid không cần MQ.
- [ ] Tôi viết được dark mode tự động với `prefers-color-scheme`.
- [ ] Tôi test được responsive bằng DevTools Device Mode.

## Kết thúc Giai đoạn 2 🎉

Bạn vừa hoàn thành **CSS căn bản & Layout**. Giờ bạn có thể:

- Áp style cho mọi HTML element.
- Dùng Flexbox/Grid xây dựng mọi layout phức tạp.
- Tạo trang responsive trên đt → desktop.
- Đọc và debug CSS của thư viện khác.

Trang CV của bạn giờ trông như 1 sản phẩm thật — có thể đem khoe.

**Bước kế**: [Giai đoạn 3 — JavaScript căn bản](../03-javascript-can-ban/) — học ngôn ngữ lập trình của trình duyệt. Đây là cầu nối để sau này dùng được Vue.

## Tham khảo

- MDN — Responsive design: <https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design>
- MDN — `@media`: <https://developer.mozilla.org/en-US/docs/Web/CSS/@media>
- web.dev — Learn Responsive Design: <https://web.dev/learn/design/>
- Smashing Magazine — Modern CSS techniques: <https://www.smashingmagazine.com/2023/05/modern-css-responsive-design/>

---

⬅ [Bài 6: Grid](./06-grid.md) &nbsp;|&nbsp; ➡ [Giai đoạn 3 — JavaScript căn bản](../03-javascript-can-ban/01-js-la-gi-so-sanh-voi-csharp.md)
