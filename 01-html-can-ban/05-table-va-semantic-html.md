# Giai đoạn 1 - Bài 5: Table và semantic HTML

## Mục tiêu

Sau bài này bạn sẽ:

- Viết được **table** dữ liệu chuẩn với `<table>`, `<thead>`, `<tbody>`, `<tfoot>`, `<tr>`, `<th>`, `<td>`.
- Biết khi nào **nên** dùng `<table>` (data) và khi nào **không** nên (layout).
- Hiểu khái niệm **semantic HTML** và lý do nó quan trọng.
- Sử dụng được các thẻ semantic: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<figure>`, `<figcaption>`, `<time>`.
- Biết cấu trúc layout 1 trang web hiện đại.

## Lý thuyết

### 1. `<table>` — bảng dữ liệu

Cấu trúc đầy đủ:

```html
<table>
  <caption>Bảng điểm học sinh</caption>

  <thead>                <!-- phần đầu bảng (heading row) -->
    <tr>
      <th>Họ tên</th>    <!-- th = table header cell -->
      <th>Toán</th>
      <th>Văn</th>
      <th>Trung bình</th>
    </tr>
  </thead>

  <tbody>                <!-- phần thân bảng (data rows) -->
    <tr>                  <!-- tr = table row -->
      <td>An</td>        <!-- td = table data cell -->
      <td>9</td>
      <td>7</td>
      <td>8.0</td>
    </tr>
    <tr>
      <td>Bình</td>
      <td>8</td>
      <td>8</td>
      <td>8.0</td>
    </tr>
  </tbody>

  <tfoot>                <!-- phần chân bảng (summary) -->
    <tr>
      <td>Trung bình lớp</td>
      <td>8.5</td>
      <td>7.5</td>
      <td>8.0</td>
    </tr>
  </tfoot>
</table>
```

Các thẻ:

| Thẻ | Vai trò |
|---|---|
| `<table>` | Khung bảng. |
| `<caption>` | Tiêu đề bảng (nên có cho accessibility). |
| `<thead>` / `<tbody>` / `<tfoot>` | Chia 3 vùng: đầu / thân / chân. |
| `<tr>` | Table Row — 1 hàng. |
| `<th>` | Table Header — ô tiêu đề. Trình duyệt mặc định in đậm + canh giữa. |
| `<td>` | Table Data — ô dữ liệu. |

### 2. `colspan` và `rowspan` — gộp ô

```html
<table border="1">
  <tr>
    <th>Tên</th>
    <th colspan="2">Điểm</th>       <!-- ô này chiếm 2 cột -->
  </tr>
  <tr>
    <td>An</td>
    <td>Toán: 9</td>
    <td>Văn: 7</td>
  </tr>
  <tr>
    <td rowspan="2">Tổ 1</td>       <!-- ô này chiếm 2 hàng -->
    <td>An</td>
    <td>9</td>
  </tr>
  <tr>
    <td>Bình</td>
    <td>8</td>
  </tr>
</table>
```

### 3. ⚠ **KHÔNG dùng table cho layout**

Hồi xưa người ta dùng `<table>` để chia trang thành các cột (vì CSS chưa mạnh). **Ngày nay tuyệt đối không làm vậy** vì:

- Phá vỡ ngữ nghĩa: screen reader đọc "table 3 rows 4 columns" cho 1 trang chủ → vô lý.
- Khó responsive trên mobile.
- SEO yếu.

Layout: **dùng Flexbox / Grid** (sẽ học ở GĐ2).

`<table>` **chỉ dành cho data** dạng hàng-cột thực sự.

### 4. Semantic HTML là gì?

**Semantic** = "có ý nghĩa". Semantic HTML = dùng thẻ mô tả đúng **vai trò ngữ nghĩa** của nội dung, thay vì chỉ dùng `<div>` cho tất cả.

So sánh:

```html
<!-- ❌ Không semantic - mọi thứ là div -->
<div class="header">
  <div class="nav">
    <div class="nav-item"><a href="/">Trang chủ</a></div>
    <div class="nav-item"><a href="/about">Giới thiệu</a></div>
  </div>
</div>
<div class="main">
  <div class="article">
    <div class="title">Tiêu đề bài viết</div>
    <div class="content">...</div>
  </div>
</div>
<div class="footer">© 2026</div>
```

```html
<!-- ✅ Semantic - dùng thẻ có nghĩa -->
<header>
  <nav>
    <ul>
      <li><a href="/">Trang chủ</a></li>
      <li><a href="/about">Giới thiệu</a></li>
    </ul>
  </nav>
</header>
<main>
  <article>
    <h1>Tiêu đề bài viết</h1>
    <p>...</p>
  </article>
</main>
<footer>© 2026</footer>
```

Trên trình duyệt **trông giống hệt nhau**. Nhưng:

- Screen reader hiểu "đây là header / navigation / main content / footer" → đọc đúng cấu trúc cho người khiếm thị.
- Google SEO hiểu tốt hơn.
- Code dễ đọc hơn cho dev khác.

### 5. Các thẻ semantic của HTML5

| Thẻ | Khi nào dùng |
|---|---|
| `<header>` | Phần đầu (logo, menu, banner). Mỗi trang có 1 header chính; mỗi `<article>`/`<section>` cũng có thể có header riêng. |
| `<nav>` | Khu vực **điều hướng** (menu chính, breadcrumb). |
| `<main>` | Nội dung **chính** của trang. Mỗi trang **chỉ 1** `<main>`. |
| `<section>` | Một **mục** logic của trang (vd: "Sản phẩm", "Đánh giá"). Thường có heading. |
| `<article>` | Nội dung **độc lập** có thể đứng riêng (bài viết, comment, product card). |
| `<aside>` | Nội dung **phụ** bên cạnh (sidebar, related articles). |
| `<footer>` | Phần chân (copyright, link). |
| `<figure>` + `<figcaption>` | Ảnh/biểu đồ kèm chú thích. |
| `<time datetime="...">` | Mốc thời gian, máy đọc được. |
| `<address>` | Thông tin liên hệ. |

Sơ đồ trực quan của một trang điển hình:

```
┌────────────────────────────────────────────────┐
│  <header>                                      │
│    Logo  +  <nav> Menu </nav>                  │
├────────────────────────────────────────────────┤
│                       │                        │
│  <main>               │  <aside>               │
│    <article>          │    Sidebar:            │
│      <h1>Tiêu đề</h1> │    - Related articles  │
│      <p>...</p>       │    - Ads               │
│    </article>         │    - Newsletter        │
│                       │                        │
├────────────────────────────────────────────────┤
│  <footer>                                      │
│    © 2026  +  Social links                     │
└────────────────────────────────────────────────┘
```

### 6. `<figure>` và `<figcaption>` — ảnh có chú thích

```html
<figure>
  <img src="bieu-do-doanh-thu.png" alt="Biểu đồ doanh thu quý 1" />
  <figcaption>Hình 1: Doanh thu quý 1/2026 tăng 12% so với cùng kỳ.</figcaption>
</figure>
```

### 7. `<time>` — thời gian semantic

```html
Đăng vào <time datetime="2026-05-21">21/05/2026</time>
Hẹn lúc <time datetime="2026-05-21T14:30">14:30 hôm nay</time>
```

`datetime` ở định dạng ISO 8601 — máy đọc được; phần text bên trong là cái user thấy.

## Mô tả & Giải thích

### Quy tắc chọn thẻ semantic

Tự hỏi 3 câu khi gặp 1 vùng nội dung:

1. **Đây là phần đầu/chân?** → `<header>` / `<footer>`.
2. **Đây có phải menu/điều hướng không?** → `<nav>`.
3. **Đây là một mục độc lập có thể đứng riêng?** → `<article>`. Nếu là 1 phần trong tổng thể → `<section>`. Nếu chỉ là gom CSS thôi → `<div>`.

Mẹo cho `<article>` vs `<section>`:

- `<article>` = đem ra khỏi trang cũng vẫn có nghĩa (vd: 1 post Facebook, 1 comment, 1 sản phẩm).
- `<section>` = 1 nhóm content **trong** trang, không độc lập (vd: "Phần FAQ", "Phần khách hàng").

### Vì sao chuyện này quan trọng với dev .NET?

Khi sau này bạn build Vue + API .NET, accessibility (`a11y`) là yêu cầu thường xuyên của khách hàng — đặc biệt B2G, B2B. **HTML semantic giúp đạt WCAG dễ hơn nhiều**. Nếu dùng `<div>` khắp nơi, sẽ phải bù lại bằng ARIA attributes phức tạp.

Trong Vue, ta vẫn dùng thẻ HTML này y nguyên — Vue không thay thế HTML, chỉ thêm reactivity. Học semantic kỹ từ giờ là khoản đầu tư cho cả khoá.

### So sánh với .NET / Razor / Blazor

| HTML semantic | Razor / Blazor |
|---|---|
| `<header>`, `<footer>` | Phần `_Layout.cshtml` cố định |
| `<nav>` | Có thể tách thành 1 partial `_Navigation.cshtml` |
| `<main>` + `@RenderBody()` | `<main>@RenderBody()</main>` — y hệt |
| `<article>` | Có thể là 1 Razor component (vd: `<PostCard>`) |
| `<table>` data | `@foreach` render row trong `<tbody>` — y hệt |

## Code mẫu

Tạo file `05-semantic.html`:

```html
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <title>Bài 5 — Table & Semantic HTML</title>
    <style>
      body {
        font-family: sans-serif;
        margin: 0;
        line-height: 1.6;
      }
      header, footer {
        background: #1f2937;
        color: white;
        padding: 16px 24px;
      }
      header nav ul {
        list-style: none;
        padding: 0;
        margin: 8px 0 0;
        display: flex;
        gap: 16px;
      }
      header nav a {
        color: #93c5fd;
        text-decoration: none;
      }
      main {
        display: grid;
        grid-template-columns: 1fr 280px;
        gap: 24px;
        padding: 24px;
      }
      aside {
        background: #f3f4f6;
        padding: 16px;
        border-radius: 8px;
        height: fit-content;
      }
      article {
        background: white;
        padding: 16px;
        border: 1px solid #e5e7eb;
        border-radius: 8px;
        margin-bottom: 16px;
      }
      table {
        width: 100%;
        border-collapse: collapse;
        margin-top: 12px;
      }
      th, td {
        border: 1px solid #d1d5db;
        padding: 8px;
        text-align: left;
      }
      thead {
        background: #e0e7ff;
      }
      tfoot {
        background: #fef3c7;
        font-weight: bold;
      }
      figure {
        margin: 16px 0;
      }
      figcaption {
        font-size: 14px;
        color: #6b7280;
        text-align: center;
      }
      @media (max-width: 768px) {
        main { grid-template-columns: 1fr; }
      }
    </style>
  </head>
  <body>
    <header>
      <h1>VHEC Blog</h1>
      <nav>
        <ul>
          <li><a href="#">Trang chủ</a></li>
          <li><a href="#">Bài viết</a></li>
          <li><a href="#">Giới thiệu</a></li>
          <li><a href="#">Liên hệ</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <!-- Cột chính -->
      <div>
        <article>
          <header>
            <h2>Học Vue 3 cho dev .NET</h2>
            <p>
              <small>
                Đăng bởi <strong>Claude</strong> vào
                <time datetime="2026-05-21">21/05/2026</time>
              </small>
            </p>
          </header>

          <section>
            <h3>Tại sao chọn Vue?</h3>
            <p>Vue có cú pháp gần gũi với Razor...</p>
          </section>

          <section>
            <h3>Bảng so sánh framework</h3>
            <table>
              <caption>So sánh các framework FE phổ biến (2026)</caption>
              <thead>
                <tr>
                  <th>Framework</th>
                  <th>Curve học</th>
                  <th>Cộng đồng</th>
                  <th>Đánh giá</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>Vue 3</td>
                  <td>Dễ</td>
                  <td>Lớn</td>
                  <td>9/10</td>
                </tr>
                <tr>
                  <td>React</td>
                  <td>Trung bình</td>
                  <td>Rất lớn</td>
                  <td>8/10</td>
                </tr>
                <tr>
                  <td>Angular</td>
                  <td>Khó</td>
                  <td>Lớn</td>
                  <td>7/10</td>
                </tr>
              </tbody>
              <tfoot>
                <tr>
                  <td colspan="3">Khuyến nghị cho dev .NET</td>
                  <td>Vue 3</td>
                </tr>
              </tfoot>
            </table>
          </section>

          <figure>
            <img
              src="https://vuejs.org/images/logo.png"
              alt="Logo Vue.js"
              width="120"
            />
            <figcaption>Logo chính thức của Vue.js</figcaption>
          </figure>

          <footer>
            <p><small>Tags: vue, dotnet, frontend</small></p>
          </footer>
        </article>
      </div>

      <!-- Sidebar -->
      <aside>
        <h3>Bài viết liên quan</h3>
        <ul>
          <li><a href="#">Cài Vite trong 5 phút</a></li>
          <li><a href="#">Composition API là gì?</a></li>
          <li><a href="#">Pinia vs Vuex</a></li>
        </ul>

        <h3>Đăng ký nhận bài mới</h3>
        <form>
          <input type="email" placeholder="email@vhec.vn" />
          <button>Đăng ký</button>
        </form>
      </aside>
    </main>

    <footer>
      <p>© 2026 VHEC. Made with HTML.</p>
      <address>
        Email: <a href="mailto:hello@vhec.vn" style="color:#93c5fd">hello@vhec.vn</a>
      </address>
    </footer>
  </body>
</html>
```

Mở file rồi nhấn F12 → tab Elements → bạn sẽ thấy DOM tree với các thẻ semantic phân nhóm rõ ràng.

## Thực hành

### Bài 1 — Warm-up (~5 phút)

Mở `05-semantic.html`:

1. Trong DevTools → tab Elements, dùng phím Tab/mũi tên duyệt qua từng thẻ semantic, đọc tên thẻ ra to (`header`, `nav`, `main`, `article`, `aside`, `footer`).
2. Trong Console, gõ:
   ```js
   document.querySelectorAll('section').length
   document.querySelector('main aside h3').textContent
   ```

### Bài 2 — Bài chính (~25 phút)

Tạo file `bao-cao-thang.html` — 1 trang báo cáo nội bộ gồm:

1. **Cấu trúc semantic**:
   - `<header>` chứa tên công ty + `<nav>` (4 link).
   - `<main>` chứa 2 `<section>` ("Tổng quan", "Chi tiết doanh thu").
   - `<aside>` chứa "Ghi chú" và "Liên hệ phòng kế toán".
   - `<footer>` chứa copyright + `<address>`.
2. **Trong section "Chi tiết doanh thu"**, viết 1 `<table>` đầy đủ:
   - `<caption>` "Doanh thu Quý 1/2026 (triệu VND)".
   - `<thead>` với 4 cột: Tháng / Doanh thu / Chi phí / Lợi nhuận.
   - `<tbody>` với 3 hàng (T1, T2, T3 — tự nhập số).
   - `<tfoot>` với hàng tổng kết (dùng `colspan` cho ô "Tổng").
3. **Trong section "Tổng quan"**, dùng `<figure>` + `<figcaption>` cho 1 ảnh (có thể URL bất kỳ).
4. Sử dụng `<time datetime="...">` cho ngày báo cáo.
5. Đảm bảo mỗi `<img>` đều có `alt` mô tả.

### Bài 3 — Thử thách (optional)

- Dùng `colspan` và `rowspan` để gộp ô đặc biệt trong bảng.
- Thêm 1 `<article>` riêng giả lập "Lời nhận xét của CEO" — có `<header>` và `<footer>` riêng bên trong article.
- Audit accessibility: mở DevTools → tab **Lighthouse** (Chrome) → chạy audit Accessibility → xem score.

## Tự kiểm tra

- [ ] Tôi biết khi nào dùng `<table>` (data thật) và khi nào không (layout).
- [ ] Tôi biết cấu trúc đầy đủ: `<table><thead><tbody><tfoot><tr><th><td>`.
- [ ] Tôi giải thích được semantic HTML và lý do nó quan trọng.
- [ ] Tôi biết khi nào dùng `<section>` vs `<article>` vs `<div>`.
- [ ] Tôi viết được layout 1 trang chuẩn: header / nav / main / aside / footer.
- [ ] Tôi dùng `<figure>` + `<figcaption>` đúng chỗ.

## Tham khảo

- MDN — Document and website structure: <https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Document_and_website_structure>
- MDN — `<table>`: <https://developer.mozilla.org/en-US/docs/Web/HTML/Element/table>
- MDN — Semantic HTML cheat sheet: <https://developer.mozilla.org/en-US/docs/Glossary/Semantics>
- W3C — Accessibility: <https://www.w3.org/WAI/fundamentals/accessibility-intro/>

---

⬅ [Bài 4: Form và input](./04-form-va-input.md) &nbsp;|&nbsp; ➡ [Bài 6: Thực hành — Trang CV cá nhân](./06-thuc-hanh-trang-cv-ca-nhan.md)
