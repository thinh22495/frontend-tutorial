# Giai đoạn 1 - Bài 2: Cấu trúc trang HTML và các thẻ cơ bản

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu được **anatomy** (cấu trúc giải phẫu) của 1 file HTML chuẩn: `<!DOCTYPE>`, `<html>`, `<head>`, `<body>`.
- Biết khái niệm **element**, **tag**, **attribute** — ba từ bạn sẽ nghe hàng ngày.
- Biết cách **comment** trong HTML.
- Phân biệt được **block element** và **inline element**.
- Biết thẻ `<div>`, `<span>` — hai "container" vạn năng.

## Lý thuyết

### 1. Anatomy của 1 file HTML

```html
<!DOCTYPE html>                  <!-- 1: khai báo phiên bản HTML -->
<html lang="vi">                 <!-- 2: thẻ gốc, lang giúp SEO & screen reader -->
  <head>                         <!-- 3: thông tin meta, KHÔNG hiển thị trên trang -->
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Tiêu đề tab</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>                         <!-- 4: phần HIỂN THỊ trên trang -->
    <h1>Nội dung</h1>
  </body>
</html>
```

Bốn vùng cốt lõi:

| Phần | Vai trò |
|---|---|
| `<!DOCTYPE html>` | Báo trình duyệt: đây là HTML5. Bắt buộc phải có. |
| `<html>` | Thẻ gốc, bao toàn bộ. Thuộc tính `lang` rất quan trọng (vd: `vi`, `en`). |
| `<head>` | Chứa **metadata**: tiêu đề tab, encoding, link CSS, link icon, script… Không hiển thị. |
| `<body>` | Chứa **nội dung thực sự** hiển thị trên trang. |

> **Liên tưởng với .NET**: `<head>` giống `_Host.cshtml` / `_Layout.cshtml` head section — khai báo những thứ chung. `<body>` giống `RenderBody()` — nơi nội dung trang thực sự xuất hiện.

### 2. Element, Tag, Attribute — 3 từ vựng quan trọng

```html
<a href="https://vuejs.org" target="_blank">Vue.js</a>
```

Phân tích:

- **Tag** (thẻ): `<a>` là tag mở, `</a>` là tag đóng.
- **Element** (phần tử): toàn bộ `<a ...>Vue.js</a>` — gồm tag mở + nội dung + tag đóng.
- **Attribute** (thuộc tính): `href="https://vuejs.org"` và `target="_blank"` — các "tham số" bổ sung cho element. Cú pháp luôn là `tên="giá trị"`.
- **Content** (nội dung): chữ "Vue.js" nằm giữa hai tag.

**Self-closing tag** (thẻ tự đóng): một số thẻ không có nội dung, không cần tag đóng:

```html
<img src="logo.png" alt="Logo" />
<br />
<input type="text" />
<meta charset="UTF-8" />
```

Dấu `/` cuối không bắt buộc trong HTML5, nhưng viết cho rõ ràng vẫn hơn.

> **So sánh với XAML/Razor**: attribute trong HTML hệt như attribute trong XAML — `<Button Content="OK" Width="100" />`. Self-closing tag cũng hệt vậy.

### 3. Comment

```html
<!-- Đây là comment, không hiển thị trên trang -->
<!-- Comment có thể
     trải dài nhiều dòng -->
```

Trong HTML không có `//` hay `/* */`. Chỉ có 1 dạng comment duy nhất.

### 4. Block vs Inline — khái niệm bạn sẽ gặp suốt đời

Mỗi element thuộc 1 trong 2 nhóm chính:

| Nhóm | Đặc điểm | Ví dụ |
|---|---|---|
| **Block** | Chiếm **trọn 1 dòng** (full width), tự xuống dòng. | `<h1>`, `<p>`, `<div>`, `<form>`, `<section>` |
| **Inline** | Chỉ chiếm **vừa đủ nội dung**, nằm cùng dòng với chữ. | `<a>`, `<span>`, `<strong>`, `<em>`, `<img>` |

Mẹo trực quan: nếu element là **paragraph** (đoạn văn) → thường block. Nếu là **highlight 1 đoạn chữ** → thường inline.

Hãy thử trong DevTools để cảm nhận:

```html
<div style="background:#fee">tôi là DIV (block)</div>
<div style="background:#efe">tôi là DIV khác</div>

<span style="background:#fee">tôi là SPAN (inline)</span>
<span style="background:#efe">tôi là SPAN khác</span>
```

Hai `<div>` xếp **dọc**, hai `<span>` xếp **ngang**.

### 5. `<div>` và `<span>` — hai container "vô nghĩa"

- `<div>` — **block container**. Dùng để gom 1 vùng nội dung, áp CSS hoặc gắn ID.
- `<span>` — **inline container**. Dùng để gom 1 đoạn chữ ngắn để áp style riêng.

Chúng "vô nghĩa" theo nghĩa **không mang ý nghĩa ngữ nghĩa** — chỉ là cái túi đựng. Khi không có thẻ chuyên dụng nào phù hợp, dùng `<div>`/`<span>`.

> **Cảnh báo**: đừng lạm dụng `<div>` cho mọi thứ. HTML5 có nhiều thẻ semantic (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>`) — sẽ học ở Bài 5.

### 6. Thuộc tính chung mà mọi element đều có

- `id="..."` — định danh **duy nhất** trên trang. JS dùng để tìm element (`getElementById`).
- `class="..."` — gắn 1 hoặc nhiều "lớp", CSS dùng để chọn. Một element có thể có nhiều class cách nhau bởi dấu cách: `class="btn btn-primary large"`.
- `style="..."` — CSS inline (nên hạn chế, dùng file CSS riêng tốt hơn).
- `title="..."` — tooltip hiện khi hover chuột.

```html
<div id="user-profile" class="card highlighted" title="Hồ sơ người dùng">
  ...
</div>
```

> **Liên tưởng .NET**: `id` ↔ `x:Name` trong XAML hoặc `@ref` trong Blazor. `class` ↔ Style key. `style` ↔ inline style trong XAML.

## Mô tả & Giải thích

### Tag được lồng nhau — luôn phải đóng đúng thứ tự

HTML là cấu trúc cây. Tag mở sau phải đóng trước (giống ngăn xếp LIFO):

```html
<!-- ĐÚNG -->
<div>
  <p>Xin chào <strong>thế giới</strong></p>
</div>

<!-- SAI: <strong> mở sau <p> nhưng đóng trước <p> mà tag <p> chưa đóng -->
<p>Xin chào <strong>thế giới</p></strong>
```

Trình duyệt khá "tha thứ" — vẫn cố render khi sai cú pháp — nhưng bạn sẽ gặp bug khó hiểu. Luôn viết đúng.

### `<head>` chứa gì ngoài `<title>`?

Ba thẻ meta hầu như luôn xuất hiện:

```html
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<meta name="description" content="Mô tả ngắn cho SEO" />
```

- `charset="UTF-8"`: đảm bảo tiếng Việt hiển thị đúng (nếu thiếu sẽ thành "ti?ng Vi?t").
- `viewport`: cần thiết để trang hiển thị đúng trên mobile (sẽ học chi tiết ở GĐ2 — responsive).
- `description`: Google đọc để hiển thị snippet trong kết quả search.

### So sánh với .NET / Razor / Blazor

| Khái niệm HTML | Tương ứng phía .NET |
|---|---|
| `<!DOCTYPE html>` + `<html>` | `_Layout.cshtml` hoặc `App.razor` |
| `<head>` chứa link CSS, meta | `<head>` của `_Layout.cshtml` (giống y hệt) |
| `<body>` chứa nội dung | `@RenderBody()` trong layout |
| `id` attribute | `x:Name` (WPF) / `@ref` (Blazor) |
| `class` attribute | CSS class — giống hệt |
| Self-closing tag `<img />` | Self-closing XAML `<Image />` |

Tin tốt: bạn đã quen XAML/Razor rồi thì khái niệm element-attribute không lạ. Cái cần làm là **học từ vựng** — tên các thẻ HTML cụ thể (sẽ ở bài kế tiếp).

## Code mẫu

Tạo file `02-cau-truc.html`:

```html
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Bài 2 — Cấu trúc HTML</title>
    <style>
      body { font-family: sans-serif; padding: 24px; line-height: 1.5; }
      .block-demo { background: #fee; margin: 4px 0; padding: 4px; }
      .inline-demo { background: #efe; padding: 2px 6px; }
      #card {
        border: 1px solid #ccc;
        border-radius: 8px;
        padding: 16px;
        max-width: 400px;
      }
      .badge {
        display: inline-block;
        background: #2563eb;
        color: white;
        padding: 2px 8px;
        border-radius: 12px;
        font-size: 12px;
      }
    </style>
  </head>
  <body>
    <!-- Tiêu đề trang -->
    <h1>Cấu trúc HTML cơ bản</h1>

    <!-- Demo block vs inline -->
    <h2>Block vs Inline</h2>
    <div class="block-demo">DIV block 1 — chiếm cả dòng</div>
    <div class="block-demo">DIV block 2 — xuống dòng tự động</div>

    <p>
      Trong đoạn này có
      <span class="inline-demo">SPAN inline 1</span>
      và
      <span class="inline-demo">SPAN inline 2</span>
      — chúng nằm cùng dòng với chữ.
    </p>

    <!-- Demo id, class, attribute lồng nhau -->
    <h2>Card mẫu</h2>
    <div id="card" class="card highlighted" title="Đây là một thẻ card">
      <h3>Nguyễn Văn A <span class="badge">Pro</span></h3>
      <p>
        Lập trình viên <strong>.NET</strong> đang học
        <strong>Vue.js</strong>.
      </p>
    </div>
  </body>
</html>
```

Mở file bằng trình duyệt, sau đó nhấn F12 → tab Elements → click chuột vào từng phần tử để xem cây HTML.

## Thực hành

### Bài 1 — Warm-up (~5 phút)

Mở `02-cau-truc.html` trong trình duyệt, mở DevTools tab Elements:

1. Click vào element `<div id="card">` — bên phải tab "Styles" xem được CSS đang áp dụng.
2. Tìm element có `class="badge"` — thử **double-click** để đổi chữ "Pro" thành "Senior".
3. Trong tab Console gõ:
   ```js
   document.getElementById('card').style.background = '#eef';
   ```
   → Card đổi nền tím nhạt.

### Bài 2 — Bài chính (~15-20 phút)

Tự viết file `name-card.html` (KHÔNG copy từ code mẫu) với yêu cầu:

1. Có đầy đủ `<!DOCTYPE>`, `<html lang="vi">`, `<head>` với `<meta charset>`, `<title>`.
2. Trong `<body>` có 1 `<div>` với `id="my-card"` và `class="card"`.
3. Bên trong card có:
   - 1 `<h2>` chứa tên thật của bạn.
   - 1 `<p>` mô tả công việc, trong đó từ ".NET" được bọc trong `<strong>`.
   - 1 `<span>` chứa email của bạn, với `class="email"`.
4. Thêm `<style>` đơn giản: card có border, padding, max-width 400px.
5. Mở file bằng trình duyệt, kiểm tra hiển thị đúng tiếng Việt (test viết "Nguyễn Văn A").

### Bài 3 — Thử thách mở rộng (optional)

- Thêm thuộc tính `title` cho `<span class="email">` với nội dung "Click để copy" (chỉ là tooltip, chưa cần code thật).
- Thêm comment HTML giải thích từng phần.
- Đặt `lang="vi"` và `lang="en"` xem có khác gì không (gợi ý: ảnh hưởng spell-check của trình duyệt).

## Tự kiểm tra

- [ ] Tôi viết được khung HTML5 cơ bản mà không cần xem mẫu.
- [ ] Tôi phân biệt được element / tag / attribute.
- [ ] Tôi biết khi nào dùng `<div>` (block) và khi nào dùng `<span>` (inline).
- [ ] Tôi biết viết comment HTML.
- [ ] Tôi nhớ `<head>` chứa metadata, `<body>` chứa nội dung hiển thị.
- [ ] Tôi giải thích được vai trò của `<meta charset="UTF-8">`.

## Tham khảo

- MDN — Anatomy of an HTML document: <https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Getting_started>
- MDN — HTML elements reference: <https://developer.mozilla.org/en-US/docs/Web/HTML/Element>
- MDN — Block vs Inline: <https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Getting_started#block_versus_inline_elements>

---

⬅ [Bài 1: Web hoạt động thế nào](./01-web-hoat-dong-the-nao.md) &nbsp;|&nbsp; ➡ [Bài 3: Text, list, link, image](./03-text-list-link-image.md)
