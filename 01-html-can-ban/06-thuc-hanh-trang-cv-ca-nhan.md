# Giai đoạn 1 - Bài 6: Thực hành — Trang CV cá nhân

## Mục tiêu

Bài này là **bài thực hành tổng kết Giai đoạn 1**. Bạn sẽ tự tay xây dựng trang CV cá nhân **chỉ với HTML thuần** (không CSS phức tạp — sẽ học ở GĐ2). Mục đích:

- Áp dụng tất cả kiến thức Bài 1–5: cấu trúc HTML, text, list, link, image, form, table, semantic.
- Có 1 sản phẩm cụ thể để khoe sau buổi học đầu tiên.
- Đây cũng là file bạn sẽ **mở lại ở GĐ2** để áp CSS biến từ "trang xấu" thành "trang đẹp".

## Lý thuyết

Không có lý thuyết mới — bài này tổng hợp. Trước khi bắt đầu, dò lại nhanh checklist:

### Checklist ôn lại Giai đoạn 1

- ☐ Khung HTML5: `<!DOCTYPE>`, `<html lang>`, `<head>`, `<body>`.
- ☐ Meta: `<meta charset="UTF-8">`, `<meta name="viewport">`, `<title>`.
- ☐ Heading: `<h1>` → `<h6>` (mỗi trang chỉ 1 `<h1>`).
- ☐ Text: `<p>`, `<strong>`, `<em>`, `<br>`, `<hr>`, `<small>`.
- ☐ List: `<ul>`, `<ol>`, `<li>`, lồng nhau được.
- ☐ Link: `<a href>`, kèm `target="_blank" rel="noopener noreferrer"` khi mở tab mới.
- ☐ Image: `<img src alt>`, đường dẫn tương đối.
- ☐ Form: `<form>`, `<input>`, `<label>`, `<textarea>`, `<select>`, `<button>`.
- ☐ Table: `<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`, `<caption>`.
- ☐ Semantic: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<figure>`, `<figcaption>`, `<time>`, `<address>`.

Nếu bạn gặp item lạ → quay lại bài tương ứng trước khi làm tiếp.

## Mô tả & Giải thích

### Vì sao làm CV chứ không phải gì khác?

- CV có **đủ kiểu nội dung** trên 1 trang: heading nhiều cấp, danh sách, bảng kỹ năng, ảnh đại diện, link mạng xã hội, form liên hệ.
- Bạn có thể **dùng ngay** sau khi học xong cả khoá (host lên GitHub Pages, deploy như project nhỏ).
- Đây cũng là **phép thử khả năng tổ chức thông tin** — kỹ năng cốt lõi của FE.

### Cấu trúc đề xuất

```
┌──────────────────────────────────────────────────────┐
│  <header>                                            │
│    [Ảnh đại diện]  Họ và tên (h1)                    │
│                    Vị trí (vd: BE Developer)         │
│                    Liên hệ inline: email, SĐT, link  │
├──────────────────────────────────────────────────────┤
│  <main>                                              │
│    <section id="gioi-thieu">                         │
│      Giới thiệu bản thân (2-3 đoạn)                  │
│                                                      │
│    <section id="kinh-nghiem">                        │
│      Danh sách kinh nghiệm — mỗi cái là <article>    │
│                                                      │
│    <section id="ky-nang">                            │
│      Bảng kỹ năng (table)                            │
│                                                      │
│    <section id="hoc-van">                            │
│      Danh sách bằng cấp                              │
│                                                      │
│    <section id="du-an">                              │
│      Danh sách project (figure + caption)            │
│                                                      │
│    <section id="lien-he">                            │
│      Form contact                                    │
│  </main>                                             │
├──────────────────────────────────────────────────────┤
│  <footer>                                            │
│    © 2026 + address                                  │
└──────────────────────────────────────────────────────┘
```

## Code mẫu

Đây là **bộ khung tham khảo**. Bạn cần **thay nội dung bằng thông tin thật của mình** chứ không copy nguyên xi.

```html
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>CV — Nguyễn Văn A</title>
    <meta
      name="description"
      content="CV của Nguyễn Văn A — Backend Developer .NET / C#"
    />
    <!--
      CSS rất tối giản, chỉ để trang không quá xấu.
      Toàn bộ trang trí "thật sự" sẽ học ở Giai đoạn 2 (CSS).
    -->
    <style>
      body {
        font-family: sans-serif;
        line-height: 1.6;
        max-width: 800px;
        margin: 0 auto;
        padding: 24px;
        color: #1f2937;
      }
      header {
        display: flex;
        gap: 20px;
        align-items: center;
        border-bottom: 2px solid #e5e7eb;
        padding-bottom: 16px;
      }
      header img {
        width: 96px;
        height: 96px;
        border-radius: 50%;
        object-fit: cover;
      }
      h1 { margin: 0; }
      h2 {
        color: #2563eb;
        border-bottom: 1px solid #e5e7eb;
        padding-bottom: 4px;
      }
      section { margin: 24px 0; }
      table { width: 100%; border-collapse: collapse; }
      th, td { border: 1px solid #d1d5db; padding: 6px 10px; text-align: left; }
      thead { background: #f3f4f6; }
      label { display: block; margin-top: 8px; }
      input, textarea {
        width: 100%; padding: 6px; border: 1px solid #ccc;
        border-radius: 4px; box-sizing: border-box;
      }
      button {
        margin-top: 12px; padding: 8px 16px;
        background: #2563eb; color: white; border: none;
        border-radius: 4px; cursor: pointer;
      }
      footer {
        margin-top: 32px;
        border-top: 1px solid #e5e7eb;
        padding-top: 12px;
        color: #6b7280;
        font-size: 14px;
      }
    </style>
  </head>
  <body>
    <!-- ====================== HEADER ====================== -->
    <header>
      <img
        src="https://i.pravatar.cc/120?img=12"
        alt="Ảnh đại diện của Nguyễn Văn A"
      />
      <div>
        <h1>Nguyễn Văn A</h1>
        <p>
          <strong>Backend Developer</strong> | .NET / C#
        </p>
        <p>
          📧 <a href="mailto:nguyenvana@vhec.vn">nguyenvana@vhec.vn</a>
          &nbsp;·&nbsp; 📞 <a href="tel:+84901234567">0901 234 567</a>
          &nbsp;·&nbsp;
          <a href="https://github.com/your-username" target="_blank" rel="noopener noreferrer">GitHub</a>
          &nbsp;·&nbsp;
          <a href="https://linkedin.com/in/your-name" target="_blank" rel="noopener noreferrer">LinkedIn</a>
        </p>
      </div>
    </header>

    <!-- ====================== NAV (mục lục nội bộ) ====================== -->
    <nav aria-label="Mục lục">
      <ul>
        <li><a href="#gioi-thieu">Giới thiệu</a></li>
        <li><a href="#kinh-nghiem">Kinh nghiệm</a></li>
        <li><a href="#ky-nang">Kỹ năng</a></li>
        <li><a href="#hoc-van">Học vấn</a></li>
        <li><a href="#du-an">Dự án</a></li>
        <li><a href="#lien-he">Liên hệ</a></li>
      </ul>
    </nav>

    <main>
      <!-- ====================== GIỚI THIỆU ====================== -->
      <section id="gioi-thieu">
        <h2>Giới thiệu</h2>
        <p>
          Lập trình viên Backend với <strong>5+ năm</strong> kinh nghiệm
          .NET / C#, đang mở rộng kỹ năng sang Frontend với <strong>Vue 3</strong>.
          Có kinh nghiệm xây dựng REST API, microservice, và làm việc với
          SQL Server, PostgreSQL.
        </p>
        <p>
          Hứng thú với clean code, DDD, và DevOps. Hiện đang tự học để
          trở thành full-stack developer.
        </p>
      </section>

      <!-- ====================== KINH NGHIỆM ====================== -->
      <section id="kinh-nghiem">
        <h2>Kinh nghiệm</h2>

        <article>
          <h3>Senior Backend Developer — Công ty ABC</h3>
          <p>
            <small>
              <time datetime="2023-06">06/2023</time> – <time datetime="2026-05">nay</time>
            </small>
          </p>
          <ul>
            <li>Thiết kế và triển khai REST API cho hệ thống bán hàng B2B (~50K users).</li>
            <li>Migration từ .NET Framework 4.8 sang .NET 8.</li>
            <li>Tối ưu query EF Core, giảm thời gian load trang 60%.</li>
          </ul>
        </article>

        <article>
          <h3>Backend Developer — Công ty XYZ</h3>
          <p>
            <small>
              <time datetime="2020-08">08/2020</time> – <time datetime="2023-05">05/2023</time>
            </small>
          </p>
          <ul>
            <li>Phát triển module thanh toán tích hợp VNPay, Momo.</li>
            <li>Viết unit test với xUnit, đạt coverage 80%.</li>
          </ul>
        </article>
      </section>

      <!-- ====================== KỸ NĂNG (table) ====================== -->
      <section id="ky-nang">
        <h2>Kỹ năng</h2>
        <table>
          <caption>Mức độ thành thạo (1 = mới biết, 5 = rất thành thạo)</caption>
          <thead>
            <tr>
              <th>Nhóm</th>
              <th>Công nghệ</th>
              <th>Mức độ</th>
            </tr>
          </thead>
          <tbody>
            <tr><td>Backend</td><td>C# / .NET</td><td>5</td></tr>
            <tr><td>Backend</td><td>EF Core</td><td>4</td></tr>
            <tr><td>Backend</td><td>SQL Server</td><td>4</td></tr>
            <tr><td>Frontend</td><td>HTML / CSS</td><td>2</td></tr>
            <tr><td>Frontend</td><td>JavaScript / Vue 3</td><td>1</td></tr>
            <tr><td>Tools</td><td>Git, Docker, Azure DevOps</td><td>4</td></tr>
          </tbody>
        </table>
      </section>

      <!-- ====================== HỌC VẤN ====================== -->
      <section id="hoc-van">
        <h2>Học vấn</h2>
        <ul>
          <li>
            <strong>Đại học Bách Khoa Hà Nội</strong> — Kỹ sư CNTT
            <br>
            <small><time datetime="2014-09">09/2014</time> – <time datetime="2019-06">06/2019</time></small>
          </li>
        </ul>
      </section>

      <!-- ====================== DỰ ÁN ====================== -->
      <section id="du-an">
        <h2>Dự án nổi bật</h2>

        <figure>
          <img
            src="https://placehold.co/600x300?text=Project+Screenshot"
            alt="Ảnh chụp giao diện hệ thống bán hàng B2B"
          />
          <figcaption>
            Hình 1: Dashboard hệ thống bán hàng B2B (built with .NET 8 + Vue 3).
          </figcaption>
        </figure>

        <article>
          <h3>Hệ thống quản lý đơn hàng</h3>
          <p>
            REST API .NET 8 + Vue 3 SPA. Hỗ trợ multi-tenant, role-based access.
            Tech: ASP.NET Core, EF Core, PostgreSQL, Vue 3, Pinia.
          </p>
          <p>
            <a href="https://github.com/your-username/order-system" target="_blank" rel="noopener noreferrer">
              Xem mã nguồn
            </a>
          </p>
        </article>
      </section>

      <!-- ====================== LIÊN HỆ (form) ====================== -->
      <section id="lien-he">
        <h2>Liên hệ tôi</h2>
        <p>Để lại lời nhắn, tôi sẽ phản hồi trong vòng 24 giờ.</p>
        <form action="#" method="POST">
          <label for="ten">Họ và tên *</label>
          <input id="ten" name="ten" type="text" required />

          <label for="email">Email *</label>
          <input id="email" name="email" type="email" required />

          <label for="chu-de">Chủ đề</label>
          <input id="chu-de" name="chu-de" type="text" />

          <label for="noi-dung">Nội dung *</label>
          <textarea id="noi-dung" name="noi-dung" rows="5" required></textarea>

          <button type="submit">Gửi liên hệ</button>
        </form>
      </section>
    </main>

    <!-- ====================== FOOTER ====================== -->
    <footer>
      <p>© <time datetime="2026">2026</time> Nguyễn Văn A. Trang CV làm bằng HTML thuần.</p>
      <address>
        Hà Nội, Việt Nam ·
        <a href="mailto:nguyenvana@vhec.vn">nguyenvana@vhec.vn</a>
      </address>
    </footer>
  </body>
</html>
```

> **Lưu ý**: code mẫu này dùng URL ảnh placeholder (`pravatar.cc`, `placehold.co`). Khi làm thật, bạn có thể:
>
> - Để URL ảnh online như trên (đơn giản).
> - Hoặc tải ảnh về thư mục local, đặt cạnh file HTML, rồi dùng `src="avatar.jpg"`.

## Thực hành

### Bài chính — Trang CV của bạn (~60-90 phút)

**Yêu cầu bắt buộc**:

1. Tạo file `cv.html` ở thư mục riêng (vd: `01-html-can-ban/cv-cua-toi/cv.html`). Lý do có thư mục riêng: để sau này bỏ thêm ảnh, CSS riêng vào cùng folder.
2. File **dùng cấu trúc semantic đầy đủ**: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`. Hạn chế `<div>` — chỉ dùng khi không có thẻ semantic phù hợp.
3. **Mỗi section** phải có `id` để link nội bộ tới được. Có 1 `<nav>` mục lục bấm tới từng section.
4. **Có ít nhất**:
   - 1 ảnh đại diện (`<img>` với `alt`).
   - 1 `<table>` cho kỹ năng (đầy đủ `<thead>` + `<tbody>` + `<caption>`).
   - 1 danh sách `<ul>` hoặc `<ol>` cho kinh nghiệm.
   - 1 `<figure>` + `<figcaption>` cho ảnh dự án.
   - 1 form `<form>` Contact với tối thiểu 3 field (Họ tên, Email, Nội dung), có `<label>` đúng và `required`.
   - 3 link mạng xã hội mở tab mới đúng (`target="_blank" rel="noopener noreferrer"`).
5. **Thay tất cả nội dung** trong code mẫu bằng thông tin **thật của bạn**. Phần kỹ năng có thể tự đánh giá thật.
6. Có `<meta name="description">` mô tả CV cho SEO.
7. Tiếng Việt **hiển thị đúng** (không bị "?Vi?t").

**Yêu cầu mềm**:

- Khi mở trang trong DevTools tab Lighthouse → chạy audit **Accessibility** → mục tiêu ≥ 90 điểm.
- Click vào các link mục lục → trang nhảy đúng section.
- Click vào email/phone trong header → mở app mail/phone mặc định.

### Bài tự đánh giá — Cross-check

Sau khi xong, mở DevTools tab Elements, mở rộng toàn bộ cây HTML, và tự kiểm:

- [ ] Có đúng 1 `<h1>`.
- [ ] Thứ tự heading đi tuần tự `h1 → h2 → h3` (không nhảy bậc).
- [ ] Mọi `<img>` đều có `alt` (không bỏ trống tuỳ tiện).
- [ ] Mọi `<a target="_blank">` đều có `rel="noopener noreferrer"`.
- [ ] Form: mọi input có `<label>` đi kèm (qua `for`/`id`).
- [ ] Không có `<div>` lồng nhau quá 3 cấp khi có thẻ semantic thay thế được.

### Bài 3 — Thử thách (optional)

- Tạo file thứ hai `cv-en.html` — bản tiếng Anh, có `<a href="cv.html">VI</a>` và `<a href="cv-en.html">EN</a>` ở header để chuyển ngôn ngữ.
- Thêm 1 `<aside>` bên cạnh `<main>` chứa "Quick contact" với QR code (có thể dùng ảnh QR sẵn có).
- In thử trang ra giấy: nhấn Ctrl+P → xem CV trông thế nào khi in. Có thể thêm media query `@media print` để ẩn nav khi in (sẽ học chi tiết ở GĐ2).

## Tự kiểm tra

- [ ] Tôi tự build được trang CV không cần xem lại code mẫu.
- [ ] Tôi giải thích được vai trò từng section semantic trong CV.
- [ ] Trang CV của tôi pass Lighthouse Accessibility ≥ 90.
- [ ] Tôi link nội bộ giữa các section bằng anchor `#id` được.
- [ ] Tôi đặt được `meta description` cho SEO.
- [ ] Form trong CV submit thử thấy URL có data (khi đổi method=GET).

## Kết thúc Giai đoạn 1 🎉

Bạn đã hoàn thành **HTML căn bản**. Đến lúc này bạn đã có:

- 6 file `.html` thực hành (bao gồm 1 trang CV thực thụ).
- Hiểu vững cấu trúc 1 trang web.
- Nắm được semantic HTML — kỹ năng nhiều dev FE 2-3 năm còn yếu.

**Cảnh báo nhỏ**: trang CV bây giờ đang khá xấu vì chưa có CSS bài bản. Đừng vội đẹp nó — ở [Giai đoạn 2](../02-css-can-ban-va-layout/) chúng ta sẽ quay lại đúng file này, áp CSS, và biến nó thành 1 trang đẹp thực sự. Hãy giữ file `cv.html` lại để dùng tiếp.

## Tham khảo

- Toàn bộ MDN Learn HTML: <https://developer.mozilla.org/en-US/docs/Learn/HTML>
- HTML5 Doctor (semantic): <http://html5doctor.com/>
- WCAG quick reference: <https://www.w3.org/WAI/WCAG21/quickref/>

---

⬅ [Bài 5: Table và semantic HTML](./05-table-va-semantic-html.md) &nbsp;|&nbsp; ➡ [Giai đoạn 2: CSS căn bản & Layout](../02-css-can-ban-va-layout/01-css-la-gi-selector-cascading.md)
