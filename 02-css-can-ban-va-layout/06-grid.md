# Giai đoạn 2 - Bài 6: Grid — layout 2 chiều

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **CSS Grid là gì** và khác Flexbox ra sao (Grid = layout **2 chiều**).
- Khai báo grid và chia cột/hàng với `grid-template-columns`, `grid-template-rows`.
- Hiểu đơn vị **`fr`** (fraction) — đơn vị quan trọng nhất của Grid.
- Sử dụng `repeat()`, `minmax()`, `auto-fit`/`auto-fill` để làm grid responsive.
- Đặt item vào ô cụ thể với `grid-column`, `grid-row`, `grid-area`.
- Phân biệt khi nào dùng Grid, khi nào dùng Flexbox.

## Lý thuyết

### 1. Grid khác Flexbox như thế nào?

| | Flexbox | Grid |
|---|---|---|
| Chiều | **1 chiều** (hàng hoặc cột) | **2 chiều** (hàng VÀ cột) |
| Khai báo ở đâu | Container quyết định, items tự đặt | Container định sẵn lưới, items "rơi" vào ô |
| Phù hợp với | Toolbar, menu, danh sách item 1 chiều | Layout cả trang, dashboard, gallery, magazine |
| Tư duy | "Items xếp 1 chiều, tự co dãn" | "Có sẵn cái bàn cờ, ta đặt item vào ô X-Y" |

**Quy tắc thực hành**: Grid cho **layout tổng thể** + lưới sản phẩm. Flexbox cho **các thành phần con** bên trong (navbar, button group, card body).

### 2. Khai báo Grid

```html
<div class="grid-container">
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
  <div>5</div>
  <div>6</div>
</div>
```

```css
.grid-container {
  display: grid;
  grid-template-columns: 200px 200px 200px;  /* 3 cột, mỗi cột 200px */
  gap: 16px;
}
```

Items tự "rớt" vào ô từ trái sang phải, hết hàng thì xuống hàng mới.

### 3. Đơn vị `fr` — chia phần còn lại

`fr` = **fraction** (phần phân số) — giống `flex-grow` của Flexbox.

```css
.grid {
  grid-template-columns: 1fr 1fr 1fr;        /* 3 cột bằng nhau */
  grid-template-columns: 1fr 2fr 1fr;        /* cột giữa gấp đôi */
  grid-template-columns: 200px 1fr 200px;    /* trái phải cố định, giữa lấp đầy */
  grid-template-columns: 1fr 1fr 1fr 1fr;    /* 4 cột đều */
}
```

→ **Đơn vị bạn sẽ dùng 90% thời gian.**

### 4. `repeat()` — viết gọn

Thay vì `1fr 1fr 1fr 1fr 1fr 1fr`:

```css
.grid {
  grid-template-columns: repeat(6, 1fr);          /* 6 cột bằng nhau */
  grid-template-columns: repeat(4, 100px);        /* 4 cột 100px */
  grid-template-columns: repeat(3, 1fr 2fr);      /* lặp pattern 1fr 2fr 3 lần = 6 cột */
}
```

### 5. `minmax()` — giới hạn min/max

```css
.grid {
  /* mỗi cột tối thiểu 200px, tối đa 1fr (chia đều) */
  grid-template-columns: repeat(3, minmax(200px, 1fr));
}
```

### 6. `auto-fit` / `auto-fill` — Responsive grid không cần media query

**Đây là kỹ thuật quan trọng nhất của Grid.**

```css
.grid {
  display: grid;
  gap: 16px;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
}
```

Ý nghĩa: "tạo bao nhiêu cột tùy thuộc kích thước viewport, **mỗi cột tối thiểu 250px**".

- Viewport rộng → nhiều cột (vd: 4 cột × 300px).
- Viewport hẹp → ít cột (vd: 2 cột × 250px).
- Viewport rất hẹp → 1 cột.

**Tất cả tự động — không cần media query.** Cực kỳ phổ biến cho product grid.

`auto-fit` vs `auto-fill`:
- `auto-fit`: cột rỗng (khi đủ chỗ nhưng ít item) sẽ **biến mất** và items kéo dài lấp đầy.
- `auto-fill`: cột rỗng vẫn **giữ chỗ** (items giữ kích thước tối thiểu).

Hầu hết dùng `auto-fit`.

### 7. `grid-template-rows` — chia hàng

Hiếm khi cần vì Grid tự tạo hàng theo content. Nhưng có thể:

```css
.grid {
  grid-template-rows: 100px 200px 100px;
  grid-template-rows: 80px 1fr 60px;   /* header / main / footer */
  grid-auto-rows: 150px;               /* mọi hàng tự tạo đều 150px */
}
```

### 8. `gap` — khoảng cách

```css
.grid {
  gap: 16px;              /* cả hàng và cột */
  gap: 24px 16px;         /* row-gap col-gap */
  row-gap: 24px;
  column-gap: 16px;
}
```

### 9. Đặt item vào ô cụ thể

#### Bằng đường lưới (line) — bắt đầu từ 1

```
   1     2     3     4
1  ┌─────┬─────┬─────┐
   │     │     │     │
2  ├─────┼─────┼─────┤
   │     │     │     │
3  └─────┴─────┴─────┘
```

Cú pháp `grid-column: start / end` và `grid-row: start / end`:

```css
.item-1 {
  grid-column: 1 / 3;     /* từ line 1 đến line 3 → chiếm 2 cột */
  grid-row: 1 / 2;        /* từ line 1 đến line 2 → 1 hàng */
}

.item-2 {
  grid-column: 1 / -1;    /* từ đầu đến cuối → chiếm full width */
}

.item-3 {
  grid-column: span 2;    /* chiếm 2 cột từ vị trí hiện tại */
  grid-row: span 3;
}
```

`-1` = đường lưới cuối cùng. `span N` = chiếm N ô.

#### Bằng named area — đặt tên vùng

Cách trực quan nhất:

```css
.layout {
  display: grid;
  grid-template-columns: 200px 1fr 200px;
  grid-template-rows: 80px 1fr 60px;
  grid-template-areas:
    "header header header"
    "sidebar main   aside"
    "footer  footer footer";
  gap: 8px;
  min-height: 100vh;
}

.layout > header   { grid-area: header; }
.layout > nav      { grid-area: sidebar; }
.layout > main     { grid-area: main; }
.layout > aside    { grid-area: aside; }
.layout > footer   { grid-area: footer; }
```

Bạn "vẽ" layout bằng chữ — vô cùng dễ đọc và sửa.

### 10. Căn item bên trong ô

Tương tự Flexbox, nhưng có thêm cấp:

```css
.grid {
  display: grid;
  /* Mặc định: items stretch lấp đầy ô */

  justify-items: start | center | end | stretch;  /* căn ngang trong ô */
  align-items:   start | center | end | stretch;  /* căn dọc trong ô */

  /* Override cho 1 item: */
}
.special { justify-self: end; align-self: center; }

/* Căn TOÀN BỘ grid trong container (khi grid nhỏ hơn container): */
.grid {
  justify-content: start | center | space-between | ...;
  align-content:   start | center | ...;

  /* Shorthand */
  place-content: center;
}
```

## Mô tả & Giải thích

### Khi nào Grid, khi nào Flexbox?

Câu hỏi đơn giản: **"Tôi cần kiểm soát theo 2 chiều cùng lúc không?"**

- **Có** → Grid (layout tổng thể, magazine, dashboard, gallery).
- **Không, chỉ 1 chiều** → Flexbox (navbar, button row, card body).

Trong thực tế, 1 trang có thể dùng **cả 2**:

```css
.page         { display: grid; grid-template-columns: 200px 1fr; }  /* layout cha */
.navbar       { display: flex; justify-content: space-between; }    /* navbar dùng flex */
.product-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); }
.product-card { display: flex; flex-direction: column; }            /* card dùng flex */
```

Không có quy tắc cứng — chọn cái nào tự nhiên hơn cho từng phần.

### Grid auto-fit responsive — "Magic"

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 16px;
}
```

Đoạn 3 dòng này tự động:
- Trên màn 1920px → 8 cột.
- Trên màn 1280px → 5 cột.
- Trên tablet → 3 cột.
- Trên mobile → 1-2 cột.

Không cần `@media`. Đây là "siêu năng lực" của Grid.

### Pattern thông dụng — "Hero / Feature grid"

```css
.layout {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
}
.layout .featured {
  grid-column: span 2;   /* card nổi bật chiếm 2 cột */
  grid-row: span 2;      /* và 2 hàng */
}
```

Magazine layout dễ dàng trong 5 dòng CSS.

### So sánh với .NET / WPF

| CSS Grid | WPF Grid |
|---|---|
| `display: grid` | `<Grid>` element |
| `grid-template-columns: 1fr 2fr 1fr` | `ColumnDefinitions: 1*,2*,1*` |
| `grid-template-rows: auto 1fr auto` | `RowDefinitions: Auto,*,Auto` |
| `grid-column: 1 / 3` | `Grid.Column="0" Grid.ColumnSpan="2"` |
| `grid-row: span 2` | `Grid.RowSpan="2"` |
| `grid-template-areas` | Không có sẵn — phải tự đặt Column/Row |
| `auto-fit` | Không có equivalent native |
| `gap` | Không có (phải dùng Margin) |

WPF Grid là tiền thân tinh thần của CSS Grid. Bạn đã quen `<Grid>` của WPF → CSS Grid rất gần. Khác là CSS Grid mạnh hơn với `auto-fit`, `template-areas`.

## Code mẫu

Tạo `06-grid.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Bài 6 — CSS Grid</title>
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
    .demo {
      background: #f3f4f6;
      padding: 12px;
      border-radius: 8px;
      margin: 8px 0;
    }
    .cell {
      background: #bfdbfe;
      padding: 16px;
      text-align: center;
      font-weight: bold;
      border-radius: 4px;
    }
    .cell:nth-child(odd) { background: #fecaca; }

    /* ----- 1. Grid cơ bản ----- */
    .basic {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 12px;
    }

    /* ----- 2. repeat + fr ----- */
    .four-col {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }
    .mixed {
      display: grid;
      grid-template-columns: 200px 1fr 100px;   /* fixed - flex - fixed */
      gap: 12px;
    }

    /* ----- 3. auto-fit responsive (MAGIC) ----- */
    .auto-fit {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 12px;
    }

    /* ----- 4. Đặt item vào ô cụ thể ----- */
    .magazine {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      grid-auto-rows: 100px;
      gap: 12px;
    }
    .magazine .featured {
      grid-column: span 2;
      grid-row: span 2;
      background: #2563eb;
      color: white;
    }
    .magazine .wide {
      grid-column: span 2;
      background: #16a34a;
      color: white;
    }
    .magazine .tall {
      grid-row: span 2;
      background: #f59e0b;
      color: white;
    }

    /* ----- 5. grid-template-areas ----- */
    .holy-grail {
      display: grid;
      grid-template-columns: 200px 1fr 200px;
      grid-template-rows: 60px 1fr 50px;
      grid-template-areas:
        "header  header header"
        "sidebar main   aside"
        "footer  footer footer";
      gap: 8px;
      min-height: 400px;
    }
    .holy-grail > * {
      background: #bfdbfe;
      padding: 12px;
      border-radius: 4px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: bold;
    }
    .holy-grail > header   { grid-area: header;  background: #1f2937; color: white; }
    .holy-grail > nav      { grid-area: sidebar; background: #fef3c7; }
    .holy-grail > main     { grid-area: main;    background: white; }
    .holy-grail > aside    { grid-area: aside;   background: #fce7f3; }
    .holy-grail > footer   { grid-area: footer;  background: #1f2937; color: white; }

    /* ----- 6. Real: Photo gallery ----- */
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 12px;
    }
    .gallery img {
      width: 100%;
      aspect-ratio: 4 / 3;
      object-fit: cover;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.08);
    }

    /* ----- 7. Real: Form 2 cột ----- */
    .form-2col {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      max-width: 600px;
    }
    .form-2col .full {
      grid-column: 1 / -1;       /* span full width */
    }
    .form-2col label { display: block; margin-bottom: 4px; font-weight: 500; }
    .form-2col input, .form-2col textarea {
      width: 100%; padding: 8px; border: 1px solid #ccc; border-radius: 4px;
    }
  </style>
</head>
<body>
  <h1>CSS Grid</h1>

  <h2>1. Grid cơ bản (3 cột 1fr)</h2>
  <div class="demo">
    <div class="basic">
      <div class="cell">1</div>
      <div class="cell">2</div>
      <div class="cell">3</div>
      <div class="cell">4</div>
      <div class="cell">5</div>
      <div class="cell">6</div>
    </div>
  </div>

  <h2>2. repeat() và mixed unit</h2>
  <p>4 cột bằng nhau với repeat(4, 1fr):</p>
  <div class="demo">
    <div class="four-col">
      <div class="cell">1</div>
      <div class="cell">2</div>
      <div class="cell">3</div>
      <div class="cell">4</div>
    </div>
  </div>

  <p>Sidebar 200px - Main 1fr - Aside 100px:</p>
  <div class="demo">
    <div class="mixed">
      <div class="cell">200px</div>
      <div class="cell">1fr — flex lấp đầy</div>
      <div class="cell">100px</div>
    </div>
  </div>

  <h2>3. ✨ auto-fit responsive (resize cửa sổ để xem)</h2>
  <div class="demo">
    <div class="auto-fit">
      <div class="cell">A</div>
      <div class="cell">B</div>
      <div class="cell">C</div>
      <div class="cell">D</div>
      <div class="cell">E</div>
      <div class="cell">F</div>
      <div class="cell">G</div>
      <div class="cell">H</div>
    </div>
  </div>

  <h2>4. Magazine layout (grid-column/row span)</h2>
  <div class="demo">
    <div class="magazine">
      <div class="cell featured">FEATURED<br>span 2×2</div>
      <div class="cell">B</div>
      <div class="cell">C</div>
      <div class="cell">D</div>
      <div class="cell">E</div>
      <div class="cell wide">WIDE — span 2</div>
      <div class="cell tall">TALL<br>row span 2</div>
      <div class="cell">G</div>
      <div class="cell">H</div>
      <div class="cell">I</div>
    </div>
  </div>

  <h2>5. Holy Grail layout với grid-template-areas</h2>
  <div class="holy-grail">
    <header>HEADER</header>
    <nav>SIDEBAR</nav>
    <main>MAIN CONTENT</main>
    <aside>ASIDE</aside>
    <footer>FOOTER</footer>
  </div>

  <h2>6. 💼 Real: Photo gallery responsive</h2>
  <div class="gallery">
    <img src="https://picsum.photos/seed/1/400/300" alt="Photo 1">
    <img src="https://picsum.photos/seed/2/400/300" alt="Photo 2">
    <img src="https://picsum.photos/seed/3/400/300" alt="Photo 3">
    <img src="https://picsum.photos/seed/4/400/300" alt="Photo 4">
    <img src="https://picsum.photos/seed/5/400/300" alt="Photo 5">
    <img src="https://picsum.photos/seed/6/400/300" alt="Photo 6">
  </div>

  <h2>7. 💼 Real: Form 2 cột</h2>
  <form class="form-2col">
    <div>
      <label>Họ</label>
      <input type="text">
    </div>
    <div>
      <label>Tên</label>
      <input type="text">
    </div>
    <div class="full">
      <label>Email</label>
      <input type="email">
    </div>
    <div class="full">
      <label>Lời nhắn</label>
      <textarea rows="4"></textarea>
    </div>
  </form>
</body>
</html>
```

## Thực hành

### Bài 1 — Grid Garden (~10 phút)

Chơi game tutorial **Grid Garden** — phương pháp tốt nhất để nắm Grid nhanh:

→ <https://cssgridgarden.com/#vi> (có tiếng Việt)

28 level. Sau game này bạn sẽ hiểu sâu Grid line, span, area.

### Bài 2 — Bài chính: Trang sản phẩm e-commerce (~40 phút)

Tạo file `shop.html` mô phỏng trang e-commerce với Grid.

Yêu cầu layout:

```
┌─────────────────────────────────────────────────────┐
│ HEADER: Logo ── Search ── Cart Icon                 │
├──────────┬──────────────────────────────────────────┤
│          │   Filters Bar (price, sort)              │
│ CATEGORY ├──────────────────────────────────────────┤
│ Sidebar  │                                          │
│          │   ┌────┬────┬────┬────┐                  │
│ - Cat 1  │   │ P1 │ P2 │ P3 │ P4 │                  │
│ - Cat 2  │   ├────┼────┼────┼────┤                  │
│ - Cat 3  │   │ P5 │ P6 │ P7 │ P8 │                  │
│ - Cat 4  │   ├────┼────┼────┼────┤                  │
│          │   │ P9 │P10 │P11 │P12 │                  │
│          │   └────┴────┴────┴────┘                  │
├──────────┴──────────────────────────────────────────┤
│ FOOTER                                              │
└─────────────────────────────────────────────────────┘
```

Chi tiết:

1. **Toàn trang** dùng `grid-template-areas`:
   ```
   "header header"
   "sidebar main"
   "footer footer"
   ```
   với cột `220px 1fr` và row `auto 1fr auto`.
2. **Header**: dùng **Flexbox** bên trong (logo — search — cart), `justify-content: space-between`.
3. **Sidebar**: chứa heading "Danh mục" và list `<ul>` 5-6 category. Mỗi item có badge số sản phẩm bên phải (dùng flex).
4. **Main** chia 2 phần dọc bằng grid:
   - Top: Filter bar (1 row, flexbox bên trong: dropdown "Sắp xếp", dropdown "Giá").
   - Bottom: Product grid dùng `grid-template-columns: repeat(auto-fit, minmax(220px, 1fr))`, gap 16px. Mỗi sản phẩm có:
     - Ảnh (dùng `picsum.photos` random).
     - Tên.
     - Giá (in đậm, màu đỏ).
     - Button "Thêm vào giỏ".
5. **Footer**: 1 dòng đơn giản.
6. Sản phẩm thứ 1 (featured) dùng `grid-column: span 2; grid-row: span 2;` — to gấp 4 lần.

### Bài 3 — Thử thách (optional)

- Tạo trang **Dashboard analytics** với grid:
  - Hàng đầu 4 stat card cùng `grid-template-columns: repeat(4, 1fr)`.
  - Hàng 2: chart lớn (span 3) + activity feed (span 1).
  - Hàng 3: table full width (`grid-column: 1 / -1`).
- Tạo trang **Pinterest-like masonry** giả lập (Grid không native hỗ trợ masonry — nhưng có thể fake bằng `grid-auto-flow: dense` + items có chiều cao khác nhau).

## Tự kiểm tra

- [ ] Tôi giải thích được sự khác biệt Grid và Flexbox, biết khi nào dùng cái nào.
- [ ] Tôi viết được lưới 4 cột bằng nhau với `repeat(4, 1fr)`.
- [ ] Tôi hiểu `fr` là gì và khác `%`/`px`.
- [ ] Tôi dùng được `repeat(auto-fit, minmax(...))` để làm grid responsive không cần media query.
- [ ] Tôi dùng `grid-column: span 2` để cho 1 item chiếm nhiều cột.
- [ ] Tôi viết được layout với `grid-template-areas` (named areas).
- [ ] Tôi đã hoàn thành Grid Garden.

## Tham khảo

- MDN — Grid: <https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout>
- CSS Tricks — A Complete Guide to Grid: <https://css-tricks.com/snippets/css/complete-guide-grid/>
- Grid Garden (game): <https://cssgridgarden.com/>
- Grid by Example: <https://gridbyexample.com/>

---

⬅ [Bài 5: Flexbox](./05-flexbox.md) &nbsp;|&nbsp; ➡ [Bài 7: Responsive & media query](./07-responsive-media-query.md)
