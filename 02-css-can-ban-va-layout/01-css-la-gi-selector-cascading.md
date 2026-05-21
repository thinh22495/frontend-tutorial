# Giai đoạn 2 - Bài 1: CSS là gì, selector, cascading, specificity

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **CSS là gì**, 3 cách nhúng CSS vào HTML (inline, internal, external).
- Biết cú pháp 1 **CSS rule**: `selector { property: value; }`.
- Sử dụng được các **selector** cơ bản: tag, class, id, descendant, attribute, pseudo-class, pseudo-element.
- Hiểu khái niệm **cascading** (xếp tầng) và **specificity** (độ ưu tiên) — hai khái niệm cốt lõi để debug "Sao style không vào?".
- Biết khi nào dùng `!important` và tại sao **không nên lạm dụng**.
- Hiểu **inheritance** — thuộc tính nào được kế thừa từ cha.

## Lý thuyết

### 1. CSS là gì?

**CSS** (Cascading Style Sheets) là ngôn ngữ mô tả **cách hiển thị** của HTML: màu, font, kích thước, vị trí, animation.

3 cách nhúng CSS vào HTML:

**① Inline (trên chính element)** — Dùng cho test nhanh, KHÔNG khuyến khích:

```html
<h1 style="color: red; font-size: 32px;">Tiêu đề</h1>
```

**② Internal (trong `<style>` của `<head>`)** — Dùng khi style chỉ áp cho 1 trang:

```html
<head>
  <style>
    h1 { color: red; }
  </style>
</head>
```

**③ External (file `.css` riêng + `<link>`)** — Cách chuẩn cho project thật:

```html
<head>
  <link rel="stylesheet" href="style.css" />
</head>
```

File `style.css`:

```css
h1 { color: red; }
```

**Thứ tự ưu tiên** (cao → thấp): Inline > Internal/External (theo thứ tự xuất hiện sau) > Browser default.

> **Liên tưởng .NET**: External CSS giống file `Resources.xaml` chung; Internal giống `<Window.Resources>` cho 1 window; Inline giống đặt `Foreground="Red"` ngay trên element.

### 2. Cú pháp một CSS rule

```css
selector {
  property: value;
  property2: value2;
}
```

Ví dụ:

```css
h1 {
  color: #2563eb;
  font-size: 32px;
  margin-bottom: 16px;
}
```

- **selector** (bộ chọn): chọn element nào sẽ bị áp style.
- **declaration block** (khối khai báo): trong `{ }`, gồm các cặp `property: value;`.
- Mỗi dòng kết thúc bằng `;` (dòng cuối có thể bỏ — nhưng nên giữ thói quen viết).
- Comment: `/* đây là comment */`.

### 3. Các selector cơ bản

#### Selector theo tag (element)

```css
p     { color: gray; }       /* tất cả <p> */
h1    { font-size: 32px; }   /* tất cả <h1> */
input { border: 1px solid; } /* tất cả <input> */
```

#### Selector theo class

```css
.btn      { padding: 8px 16px; }   /* element có class="btn" */
.btn-large { font-size: 18px; }
```

```html
<button class="btn btn-large">OK</button>
```

#### Selector theo id

```css
#header { background: #1f2937; }
```

```html
<header id="header">...</header>
```

> **Quy tắc thực tế**: dùng **class** cho 99% trường hợp. Chỉ dùng **id** khi thực sự cần định danh duy nhất (vd: anchor `#section-1`).

#### Selector kết hợp

```css
/* Tất cả <p> bên trong <article> (con cháu bất kỳ cấp nào) */
article p { color: gray; }

/* Chỉ <p> là con TRỰC TIẾP của <article> */
article > p { color: gray; }

/* <p> ngay sau <h2> (sibling kế tiếp) */
h2 + p { font-weight: bold; }

/* Mọi <p> sibling sau <h2> (cùng cha) */
h2 ~ p { color: blue; }

/* Element vừa có class "btn" vừa có class "primary" */
.btn.primary { background: blue; }

/* <a> hoặc <button> đều áp - dùng dấu phẩy */
a, button { cursor: pointer; }

/* Element có class "card" mà bên trong là <img> */
.card img { width: 100%; }
```

#### Selector theo attribute

```css
input[type="text"]   { border: 1px solid #ccc; }
input[type="email"]  { color: navy; }
a[target="_blank"]   { color: green; }
a[href^="https"]     { /* href bắt đầu bằng https */ }
a[href$=".pdf"]      { /* href kết thúc bằng .pdf */ }
img[alt*="logo"]     { /* alt chứa "logo" */ }
```

#### Universal selector

```css
* { box-sizing: border-box; }  /* áp cho TẤT CẢ element */
```

Dùng nhiều ở phần "reset CSS" đầu file.

### 4. Pseudo-class — chọn theo trạng thái

Cú pháp: `selector:pseudo-class`. Dùng 1 dấu `:`.

```css
a:hover    { color: red; }              /* khi hover chuột */
a:visited  { color: purple; }           /* link đã thăm */
button:focus { outline: 2px solid blue; }/* khi focus (tab vào) */
button:disabled { opacity: 0.5; }       /* khi bị disabled */
input:checked { background: green; }    /* checkbox/radio đang tick */

li:first-child  { font-weight: bold; }  /* <li> đầu tiên trong cha */
li:last-child   { border-bottom: none; }/* <li> cuối cùng */
li:nth-child(odd)  { background: #eee; }/* hàng lẻ */
li:nth-child(2n)   { background: #fff; }/* hàng chẵn */
li:nth-child(3)    { color: red; }      /* <li> thứ 3 */
```

#### Pseudo-element — chọn 1 phần ảo của element

Cú pháp: `selector::pseudo-element`. Dùng 2 dấu `::` (mới); 1 dấu `:` cũng OK nhưng cũ.

```css
p::first-line  { font-weight: bold; }   /* dòng đầu của đoạn */
p::first-letter{ font-size: 200%; }     /* chữ cái đầu */
p::before      { content: "👉 "; }      /* chèn ảo trước nội dung */
p::after       { content: " (hết)"; }   /* chèn ảo sau */
::placeholder  { color: #999; }         /* placeholder của input */
::selection    { background: yellow; }  /* đoạn text user đang bôi đen */
```

### 5. Cascading — luật xếp tầng

Khi **nhiều rule** cùng áp cho 1 element, ai thắng? Trình duyệt quyết định theo thứ tự:

1. **Origin & Importance**: User agent (browser default) < Author (bạn viết) < `!important` của author.
2. **Specificity**: rule cụ thể hơn thắng (chi tiết phía dưới).
3. **Source order**: cùng specificity → rule **viết sau** thắng.

### 6. Specificity — độ ưu tiên (CỰC QUAN TRỌNG)

Mỗi selector có "điểm" theo công thức `(a, b, c, d)`:

| a | b | c | d |
|---|---|---|---|
| Inline style (`style="..."`) | id | class, attribute, pseudo-class | tag, pseudo-element |

So sánh từ trái sang phải — `a` lớn hơn thì thắng luôn, ngang nhau mới so `b`, v.v.

Ví dụ:

| Selector | Điểm |
|---|---|
| `p` | (0,0,0,1) |
| `.text` | (0,0,1,0) |
| `#main` | (0,1,0,0) |
| `p.text` | (0,0,1,1) |
| `#main p` | (0,1,0,1) |
| `#main .text` | (0,1,1,0) |
| `style="..."` | (1,0,0,0) |
| `!important` | thắng tất cả (trừ `!important` cao hơn) |

**Cách đếm nhanh**: đếm bao nhiêu `#`, bao nhiêu `.` và `[attr]` và `:hover`, bao nhiêu tag.

Ví dụ debug "Sao style không vào?":

```css
#main p { color: blue; }    /* (0,1,0,1) */
.text   { color: red; }      /* (0,0,1,0) - THUA */
```

Element `<p class="text">` trong `<div id="main">` sẽ ra **xanh** dù `.text` viết sau.

> **Quy tắc thực tế cho dev mới**: cố gắng dùng **class only** trong CSS. Đừng dùng id selector. Đừng nest quá sâu (vd: `.header .nav .item .link`). Selectors **flat** → specificity thấp → dễ override.

### 7. `!important` — vũ khí hạt nhân, dùng cẩn thận

```css
.btn { color: red !important; }
```

Override mọi thứ (trừ `!important` ở rule khác có specificity cao hơn). Lạm dụng `!important` → sau này bạn phải dùng `!important` để chống `!important` → đại loạn.

**Khi nào hợp lệ dùng `!important`**:

- Override CSS của thư viện 3rd party không sửa được.
- Utility class hệ thống design system (vd: `.hidden { display: none !important; }`).

### 8. Inheritance — kế thừa từ cha

Một số thuộc tính tự động kế thừa từ element cha xuống con:

| **Có** kế thừa | **Không** kế thừa |
|---|---|
| `color` | `margin`, `padding`, `border` |
| `font-family`, `font-size` | `width`, `height` |
| `line-height` | `background` |
| `text-align` | `display` |

Ví dụ:

```html
<style>
  body { color: #333; font-family: sans-serif; }
</style>
<body>
  <h1>Tiêu đề</h1>    <!-- tự động color: #333, font: sans-serif -->
  <p>Đoạn văn</p>     <!-- tự động color: #333, font: sans-serif -->
</body>
```

Nhờ vậy bạn chỉ cần đặt font ở `body`, mọi nơi trong trang đều áp dụng.

Ép kế thừa thủ công:

```css
.something { background-color: inherit; } /* lấy từ cha */
.something { background-color: initial; } /* về mặc định trình duyệt */
.something { background-color: unset;   } /* reset về initial/inherit tuỳ thuộc tính */
```

## Mô tả & Giải thích

### Vì sao tên là "Cascading"?

Vì style "**chảy xuống**" theo nhiều nguồn — browser default → external CSS → internal `<style>` → inline `style=` — và ở mỗi tầng có thể ghi đè tầng trước. Thêm specificity và source order quyết định ai thắng cuối cùng. Toàn bộ cơ chế đó gọi là **cascade**.

### Quy ước đặt tên class — BEM (giới thiệu nhẹ)

Khi class nhiều lên, dễ trùng. Một quy ước phổ biến: **BEM** (Block — Element — Modifier):

```css
.card               { /* Block */ }
.card__title        { /* Element trong Block */ }
.card__image        { /* Element trong Block */ }
.card--featured     { /* Modifier - biến thể */ }
.card__title--large { /* Modifier cho Element */ }
```

```html
<article class="card card--featured">
  <img class="card__image" />
  <h2 class="card__title card__title--large">...</h2>
</article>
```

BEM dài nhưng tránh được xung đột. Sau này dùng Vue, mỗi component có `<style scoped>` thì BEM không cần thiết bằng. Biết là đủ.

### So sánh với .NET / WPF / Razor

| Khái niệm CSS | Tương ứng .NET |
|---|---|
| External `.css` | Resource Dictionary chia sẻ |
| Internal `<style>` | `<Window.Resources>` / `<Page.Resources>` |
| Inline `style=""` | Đặt thuộc tính trực tiếp lên element |
| Class selector | `Style x:Key="..."` rồi tham chiếu `Style="{StaticResource ...}"` |
| Tag selector | `Style TargetType="Button"` (implicit style) |
| Cascade/specificity | Resource lookup theo thứ tự: element → ancestor → window → app |
| Inheritance (`color`, `font`) | Dependency property với `Inherits=true` (Foreground, FontFamily…) |

### Vì sao chuyện này quan trọng?

90% lúc bạn "sao style của tôi không vào trang?" là do 1 trong 3 nguyên nhân:

1. **Selector sai** — chọn nhầm element.
2. **Specificity thấp** — rule khác đã ghi đè.
3. **Property không kế thừa** — bạn đặt ở cha mà thuộc tính không xuống được con.

DevTools tab **Styles** cho thấy **rule nào thắng** và **rule nào bị gạch ngang** (bị override) — học cách đọc nó là kỹ năng số 1.

## Code mẫu

Tạo folder `01-css-co-ban/` rồi tạo 2 file: `index.html` và `style.css`.

**`index.html`**:

```html
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <title>Bài 1 — CSS căn bản</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <header id="top">
      <h1>Học CSS</h1>
      <p class="subtitle">Bài 1 — Selector & Cascading</p>
    </header>

    <main>
      <section>
        <h2>Selector cơ bản</h2>
        <p>Đoạn văn thường.</p>
        <p class="highlight">Đoạn văn có class <code>.highlight</code>.</p>
        <p id="special">Đoạn văn có id <code>#special</code>.</p>
      </section>

      <section>
        <h2>Pseudo-class</h2>
        <p>
          Di chuột vào
          <a href="#top">link này</a>
          để thấy đổi màu.
        </p>
        <button>Hover tôi đi</button>
        <button disabled>Tôi đang disabled</button>
      </section>

      <section>
        <h2>Danh sách với :nth-child</h2>
        <ul class="zebra">
          <li>Hàng 1</li>
          <li>Hàng 2</li>
          <li>Hàng 3</li>
          <li>Hàng 4</li>
          <li>Hàng 5</li>
        </ul>
      </section>

      <section>
        <h2>Specificity demo</h2>
        <p class="warn" id="msg">
          Tôi sẽ ra màu gì? (xem CSS để biết, mở DevTools để verify)
        </p>
      </section>
    </main>
  </body>
</html>
```

**`style.css`**:

```css
/* Reset nhẹ */
* { box-sizing: border-box; }

body {
  font-family: sans-serif;
  line-height: 1.6;
  max-width: 720px;
  margin: 0 auto;
  padding: 24px;
  color: #1f2937;      /* màu kế thừa xuống mọi text */
}

/* ----- Selector theo tag ----- */
h1 { color: #2563eb; }
h2 { color: #16a34a; border-bottom: 1px solid #e5e7eb; padding-bottom: 4px; }
code { background: #f3f4f6; padding: 2px 6px; border-radius: 4px; }

/* ----- Selector theo class ----- */
.subtitle { color: #6b7280; font-style: italic; }
.highlight {
  background: #fef3c7;
  padding: 4px 8px;
  border-left: 4px solid #f59e0b;
}

/* ----- Selector theo id ----- */
#special {
  background: #dbeafe;
  padding: 4px 8px;
  border-left: 4px solid #2563eb;
}

/* ----- Pseudo-class ----- */
a          { color: #2563eb; text-decoration: none; }
a:hover    { color: #ef4444; text-decoration: underline; }
a:visited  { color: #7c3aed; }

button {
  padding: 6px 14px;
  border: 1px solid #2563eb;
  background: white;
  color: #2563eb;
  border-radius: 4px;
  cursor: pointer;
}
button:hover    { background: #2563eb; color: white; }
button:disabled { opacity: 0.5; cursor: not-allowed; }

/* ----- :nth-child cho hàng lẻ/chẵn ----- */
.zebra { list-style: none; padding: 0; border: 1px solid #ddd; }
.zebra li { padding: 8px 12px; border-bottom: 1px solid #ddd; }
.zebra li:last-child { border-bottom: none; }
.zebra li:nth-child(odd)  { background: #f9fafb; }

/* ----- SPECIFICITY DEMO -----
   Element <p class="warn" id="msg">
   3 rule cùng áp cho nó, ai thắng?
*/
p          { color: black; }   /* (0,0,0,1) */
.warn      { color: orange; }  /* (0,0,1,0) */
#msg       { color: red;    }  /* (0,1,0,0) - THẮNG */

/* Nếu bạn thêm: p { color: green !important; }
   → green thắng tất cả vì có !important */
```

Mở `index.html`, mở DevTools tab **Styles**, click vào `<p id="msg" class="warn">`:

- Bạn sẽ thấy 3 rule liệt kê: `p`, `.warn`, `#msg`.
- Rule `p` và `.warn` bị **gạch ngang** — bị override bởi `#msg` (specificity cao hơn).

Đó chính là cascade + specificity đang hoạt động.

## Thực hành

### Bài 1 — Warm-up (~5 phút)

1. Mở `index.html` → mở DevTools tab Elements → click `<p id="msg">` → tab Styles bên phải.
2. Tích/bỏ tích các rule (checkbox cạnh selector) để thấy `<p>` đổi màu theo specificity.
3. Trong tab Console gõ:
   ```js
   document.querySelectorAll('section h2').length
   document.querySelectorAll('.zebra li:nth-child(odd)').length
   ```

### Bài 2 — Bài chính (~25 phút)

Tạo folder `bai-tap-selector/` với 2 file: `practice.html` và `practice.css`.

**`practice.html`**: viết HTML có các phần:

1. `<header>` chứa `<h1>` "Bài tập CSS" và `<nav>` với 4 link (`<a>`).
2. `<main>` chứa:
   - 1 `<section>` "Sản phẩm" có `<ul class="products">` với 5 `<li>`. Mỗi `<li>` có cấu trúc:
     ```html
     <li class="product">
       <h3 class="product__name">Tên</h3>
       <p class="product__price">100.000đ</p>
     </li>
     ```
   - 1 `<section>` "Form đăng ký" có form với input email, password, button submit.

**`practice.css`**: viết CSS sao cho:

1. Font chung cho `body`: sans-serif, padding 24px.
2. `h1` màu xanh dương `#2563eb`.
3. `nav a`: bỏ underline, có khoảng cách 16px giữa các link (gợi ý dùng `margin-right`).
4. `nav a:hover`: chuyển thành màu đỏ + có underline.
5. `.product`: có border `1px solid #ddd`, padding 12px, margin-bottom 8px.
6. `.product:nth-child(odd)`: nền `#f9fafb`.
7. `.product__name`: màu `#16a34a`, không có margin trên.
8. `.product__price`: in đậm, màu `#ef4444`.
9. `input[type="email"]`, `input[type="password"]`: full width, padding 8px, border `1px solid #ccc`.
10. `input:focus`: border-color đổi thành xanh `#2563eb`.
11. `button[type="submit"]`: padding 10px 20px, nền xanh `#2563eb`, chữ trắng, không border.
12. `button:hover`: nền `#1d4ed8`.

### Bài 3 — Thử thách specificity (optional)

Trong `practice.css`, viết thêm 3 rule tạo "trận đấu specificity":

```css
section p           { color: black; }
.product__price     { color: red; }
section .product__price { color: blue; }
#san-pham .product__price { color: purple; }
```

Đoán xem `.product__price` cuối cùng ra màu gì, **trước khi** mở DevTools verify. Sau đó thử thêm `!important` ở rule `.product__price` xem có thay đổi không.

## Tự kiểm tra

- [ ] Tôi biết 3 cách nhúng CSS và khi nào dùng cách nào.
- [ ] Tôi viết được CSS rule với selector tag, class, id.
- [ ] Tôi biết `:hover`, `:focus`, `:nth-child`, `:first-child`, `:last-child`.
- [ ] Tôi giải thích được specificity và cách đếm điểm `(a,b,c,d)`.
- [ ] Tôi biết khi nào dùng `!important` (và biết khi nào KHÔNG nên).
- [ ] Tôi biết thuộc tính nào kế thừa (color, font) và thuộc tính nào không (margin, width).
- [ ] Tôi đọc được tab Styles của DevTools, hiểu vì sao rule bị gạch ngang.

## Tham khảo

- MDN — CSS Selectors: <https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors>
- MDN — Specificity: <https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity>
- MDN — Cascade and inheritance: <https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Cascade_and_inheritance>
- CSS Specificity calculator: <https://specificity.keegan.st/>

---

⬅ [Giai đoạn 1 — Bài 6: CV cá nhân](../01-html-can-ban/06-thuc-hanh-trang-cv-ca-nhan.md) &nbsp;|&nbsp; ➡ [Bài 2: Box model](./02-box-model.md)
