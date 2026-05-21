# Giai đoạn 1 - Bài 3: Text, list, link, image

## Mục tiêu

Sau bài này bạn sẽ:

- Dùng đúng các thẻ tiêu đề `<h1>` → `<h6>` và đoạn văn `<p>`.
- Biết các thẻ format chữ: `<strong>`, `<em>`, `<br>`, `<hr>`, `<code>`, `<pre>`.
- Tạo được **danh sách** có thứ tự (`<ol>`) và không thứ tự (`<ul>`).
- Tạo được **liên kết** (`<a>`) — link nội bộ, link ngoài, link mở tab mới.
- Chèn được **hình ảnh** (`<img>`) đúng cách, bao gồm `alt` để accessibility.
- Hiểu **đường dẫn tương đối vs tuyệt đối**.

## Lý thuyết

### 1. Tiêu đề: `<h1>` → `<h6>`

HTML có 6 cấp tiêu đề:

```html
<h1>Tiêu đề lớn nhất (thường chỉ có 1 cho mỗi trang)</h1>
<h2>Tiêu đề mục lớn</h2>
<h3>Tiêu đề mục con</h3>
<h4>...</h4>
<h5>...</h5>
<h6>Tiêu đề nhỏ nhất</h6>
```

**Quy tắc**:

- Mỗi trang nên có **đúng 1 `<h1>`** — tiêu đề chính của trang.
- Đừng nhảy cấp (vd: `<h1>` → `<h4>`). Đi tuần tự để screen reader hiểu cấu trúc.
- `<h1>` đến `<h6>` mang **ý nghĩa ngữ nghĩa** (outline của trang), không chỉ là "chữ to". Nếu chỉ cần chữ to thì dùng CSS — không dùng heading.

> **Liên tưởng .NET**: giống `<TextBlock FontSize="32">` trong WPF nhưng kèm semantic. Hoặc giống Heading 1/2/3 trong Word — outline tài liệu.

### 2. Đoạn văn: `<p>`

```html
<p>Đây là một đoạn văn. Trình duyệt tự động thêm khoảng cách trên/dưới.</p>
<p>Đây là đoạn thứ hai.</p>
```

**Lưu ý**: HTML **không** giữ nhiều khoảng trắng hay xuống dòng trong code:

```html
<p>
  Dù tôi viết
            nhiều khoảng trắng

  và xuống dòng,
  trình duyệt vẫn hiển thị 1 dòng liền nhau.
</p>
```

Muốn xuống dòng giữa câu, dùng `<br>`:

```html
<p>Dòng 1<br>Dòng 2</p>
```

Muốn vạch ngang ngắt section, dùng `<hr>`:

```html
<hr>
```

### 3. Format chữ inline

| Thẻ | Tác dụng | Khi nào dùng |
|---|---|---|
| `<strong>` | **In đậm** + ý nghĩa "quan trọng" | Nhấn mạnh từ khoá |
| `<b>` | In đậm thuần (không ngữ nghĩa) | Ít dùng, ưu tiên `<strong>` |
| `<em>` | *In nghiêng* + "nhấn giọng" | Khi đọc cần đổi giọng |
| `<i>` | In nghiêng thuần | Tên sách, tên tàu, từ ngoại |
| `<u>` | Gạch chân | Hiếm — dễ nhầm với link |
| `<mark>` | Highlight vàng | Đánh dấu kết quả tìm kiếm |
| `<small>` | Chữ nhỏ | Note, disclaimer |
| `<del>` | ~~Gạch ngang~~ | Nội dung đã xoá |
| `<code>` | `font monospace` | Tên biến, lệnh ngắn inline |
| `<pre>` | Giữ nguyên khoảng trắng & xuống dòng | Code block nhiều dòng |

Code block thường dùng `<pre>` + `<code>`:

```html
<pre><code>const x = 1;
const y = 2;
console.log(x + y);</code></pre>
```

### 4. Danh sách: `<ul>`, `<ol>`, `<li>`

**Không thứ tự** (Unordered List — bullet):

```html
<ul>
  <li>Cà phê</li>
  <li>Trà</li>
  <li>Sữa</li>
</ul>
```

**Có thứ tự** (Ordered List — 1, 2, 3):

```html
<ol>
  <li>Bật máy</li>
  <li>Mở VS Code</li>
  <li>Code thôi</li>
</ol>
```

Mỗi mục dùng `<li>` (List Item). Danh sách lồng nhau cũng OK:

```html
<ul>
  <li>Frontend
    <ul>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
    </ul>
  </li>
  <li>Backend
    <ul>
      <li>.NET</li>
      <li>Node.js</li>
    </ul>
  </li>
</ul>
```

**Description List** (ít gặp hơn nhưng có ích):

```html
<dl>
  <dt>HTML</dt>
  <dd>Cấu trúc nội dung</dd>
  <dt>CSS</dt>
  <dd>Hình thức trang</dd>
</dl>
```

### 5. Liên kết: `<a>`

Anchor element — element quan trọng nhất của web (cái khiến nó là *hyper*text).

```html
<a href="https://vuejs.org">Trang chủ Vue</a>
```

**Các kiểu link**:

```html
<!-- Link tới trang ngoài, mở tab mới -->
<a href="https://vuejs.org" target="_blank" rel="noopener noreferrer">Vue.js</a>

<!-- Link tới file HTML khác trong cùng project -->
<a href="about.html">Giới thiệu</a>

<!-- Link tới folder con -->
<a href="../README.md">Quay lại</a>

<!-- Link tới một phần tử trên trang (anchor) -->
<a href="#section-2">Đến mục 2</a>
...
<h2 id="section-2">Mục 2</h2>

<!-- Link gọi email / điện thoại -->
<a href="mailto:abc@vhec.vn">Gửi mail</a>
<a href="tel:+84901234567">Gọi điện</a>
```

**Lưu ý bảo mật quan trọng**: khi dùng `target="_blank"`, luôn kèm `rel="noopener noreferrer"` để tránh lỗi bảo mật **tabnabbing** (trang đích có thể kiểm soát ngược tab cũ).

### 6. Hình ảnh: `<img>`

```html
<img src="logo.png" alt="Logo công ty" width="200" height="100" />
```

- `src` — đường dẫn tới ảnh (bắt buộc).
- `alt` — text mô tả ảnh (bắt buộc về mặt accessibility!). Hiển thị khi ảnh lỗi, và screen reader đọc cho người khiếm thị.
- `width`, `height` — kích thước (nên đặt để tránh layout shift khi tải).

Ảnh là **self-closing tag** — không có `</img>`.

**Đường dẫn**:

```html
<!-- Tuyệt đối: URL đầy đủ -->
<img src="https://vuejs.org/logo.svg" alt="Vue logo" />

<!-- Tương đối: tính từ vị trí file HTML hiện tại -->
<img src="images/avatar.jpg" alt="Avatar" />     <!-- file trong subfolder -->
<img src="../shared/banner.png" alt="Banner" />  <!-- file ở folder cha -->
<img src="./logo.png" alt="Logo" />              <!-- file cùng folder -->
```

> **Liên tưởng .NET**: `src` của `<img>` ↔ `Source` của `<Image>` trong XAML. `alt` ↔ `AutomationProperties.HelpText` (giúp accessibility).

### 7. Định dạng ảnh phổ biến

| Định dạng | Khi nào dùng |
|---|---|
| `.jpg` / `.jpeg` | Ảnh chụp, ảnh nhiều màu — dung lượng nhỏ |
| `.png` | Ảnh cần **nền trong suốt** (logo, icon) |
| `.svg` | Icon vector — phóng to không vỡ |
| `.webp` | Hiện đại, nén tốt hơn JPG — dùng được trên trình duyệt mới |
| `.gif` | Ảnh động đơn giản |

## Mô tả & Giải thích

### Vì sao phải có `alt` cho ảnh?

3 lý do:

1. **Accessibility**: người khiếm thị dùng screen reader sẽ nghe đọc `alt`.
2. **Fallback khi lỗi**: ảnh không tải được thì hiển thị `alt`.
3. **SEO**: Google index `alt` để hiểu nội dung ảnh.

Nếu ảnh chỉ trang trí (không mang thông tin), vẫn phải có `alt=""` (chuỗi rỗng) — không bỏ luôn attribute.

### Đường dẫn tương đối — quy tắc đơn giản

Đứng từ vị trí **file HTML hiện tại**, suy ra:

- `./tên-file` hoặc `tên-file` → cùng folder.
- `folder-con/tên-file` → vào folder con.
- `../tên-file` → lên 1 cấp folder.
- `../../tên-file` → lên 2 cấp folder.

Ví dụ với cấu trúc:

```
project/
  index.html
  about.html
  images/
    avatar.jpg
  pages/
    contact.html
```

Từ `index.html`:
- Link tới `about.html`: `<a href="about.html">`
- Link tới `images/avatar.jpg`: `<img src="images/avatar.jpg">`
- Link tới `pages/contact.html`: `<a href="pages/contact.html">`

Từ `pages/contact.html`:
- Quay về `index.html`: `<a href="../index.html">`
- Tới ảnh: `<img src="../images/avatar.jpg">`

### So sánh với .NET / Razor / Blazor

| HTML | Tương ứng .NET |
|---|---|
| `<a href="/page">` | `<a asp-page="/Page">` (TagHelper) / `NavLink` của Blazor |
| `<img src="/logo.png">` | `<Image Source="/logo.png">` trong XAML |
| `<ul><li>` | `<StackPanel>` chứa `<TextBlock>` (về mặt list) |
| `<h1>` → `<h6>` | TextBlock với style Heading 1/2/3 |
| `<strong>` | `<Run FontWeight="Bold">` trong WPF |

## Code mẫu

Tạo file `03-text-list-link-image.html`. Trước đó, **tải 1 ảnh** bất kỳ (đặt tên `avatar.jpg`) hoặc dùng URL ảnh trên mạng:

```html
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <title>Bài 3 — Text, list, link, image</title>
    <style>
      body { font-family: sans-serif; padding: 24px; line-height: 1.6; max-width: 720px; }
      img { border-radius: 8px; }
      code { background: #f3f4f6; padding: 2px 6px; border-radius: 4px; }
      pre { background: #1f2937; color: #f9fafb; padding: 12px; border-radius: 6px; overflow:auto; }
    </style>
  </head>
  <body>
    <h1>Học HTML cơ bản</h1>

    <p>
      Đây là <strong>đoạn văn quan trọng</strong> với một từ
      <em>được nhấn giọng</em>. Bạn cũng có thể viết code inline như
      <code>const x = 1;</code>.
    </p>

    <hr>

    <h2>Lộ trình học</h2>
    <ol>
      <li>HTML cơ bản</li>
      <li>CSS &amp; Layout</li>
      <li>JavaScript</li>
      <li>Vue 3</li>
    </ol>

    <h2>Công cụ cần cài</h2>
    <ul>
      <li>VS Code
        <ul>
          <li>Extension Live Server</li>
          <li>Extension Volar (cho Vue)</li>
        </ul>
      </li>
      <li>Node.js LTS</li>
      <li>Chrome / Edge mới nhất</li>
    </ul>

    <h2>Code block</h2>
    <pre><code>function chao(ten) {
  return `Xin chào ${ten}`;
}
console.log(chao('Vue'));</code></pre>

    <h2>Liên kết</h2>
    <p>
      Đọc thêm tại
      <a href="https://developer.mozilla.org" target="_blank" rel="noopener noreferrer">MDN</a>
      hoặc xem
      <a href="#hinh-anh">phần ảnh phía dưới</a>.
    </p>

    <h2 id="hinh-anh">Hình ảnh</h2>
    <img
      src="https://vuejs.org/images/logo.png"
      alt="Logo Vue.js"
      width="120"
    />
    <p><small>Logo chính thức của Vue.js.</small></p>
  </body>
</html>
```

> **Chú ý**: `&amp;` là cách viết ký tự `&` trong HTML. Tương tự có `&lt;` (`<`), `&gt;` (`>`), `&quot;` (`"`). Vì các ký tự này có ý nghĩa đặc biệt trong HTML, muốn hiển thị nguyên văn phải "escape".

## Thực hành

### Bài 1 — Warm-up (~5 phút)

Mở `03-text-list-link-image.html`:

1. Trong DevTools tab Elements, sửa thẻ `<h1>` thành tên bạn.
2. Bấm vào link "phần ảnh phía dưới" — trang nhảy xuống mục Hình ảnh (nhờ `id="hinh-anh"`).
3. Trong Console gõ `document.querySelectorAll('li').length` → ra số `<li>` trên trang.

### Bài 2 — Bài chính (~20 phút)

Tạo file `huong-dan-pha-ca-phe.html` mô tả cách pha cà phê phin (hoặc trà — tùy bạn):

1. Có `<h1>` là tiêu đề trang.
2. Có 1 đoạn `<p>` giới thiệu.
3. Có `<h2>` "Nguyên liệu" với 1 danh sách `<ul>` ít nhất 4 mục.
4. Có `<h2>` "Các bước" với danh sách `<ol>` ít nhất 5 bước. Trong các bước, dùng `<strong>` để nhấn mạnh thời gian (vd: "đợi **3 phút**").
5. Có ít nhất 1 `<img>` minh hoạ (có thể lấy URL từ Google) — bắt buộc có `alt` mô tả ý nghĩa.
6. Có 1 link `<a>` ra MDN hoặc Wikipedia, mở tab mới với `target="_blank" rel="noopener noreferrer"`.
7. Có 1 `<hr>` ngăn cách giữa phần "Nguyên liệu" và "Các bước".

### Bài 3 — Thử thách (optional)

- Thêm **mục lục** ở đầu trang: `<ul>` các link `<a href="#...">` trỏ tới các `<h2>` có `id`.
- Dùng `<pre><code>` để hiển thị 1 đoạn pseudo-code hoặc công thức.
- Tạo thêm file `gioi-thieu.html` cùng folder, rồi từ `huong-dan-pha-ca-phe.html` link sang nó.

## Tự kiểm tra

- [ ] Tôi biết khi nào dùng `<ul>` vs `<ol>`.
- [ ] Tôi biết viết link nội bộ trên cùng trang (anchor `#id`) và link ra trang ngoài.
- [ ] Tôi luôn nhớ đặt `alt` cho `<img>`.
- [ ] Tôi giải thích được tại sao `target="_blank"` cần kèm `rel="noopener noreferrer"`.
- [ ] Tôi viết được đường dẫn tương đối (`./`, `../`, folder con).
- [ ] Tôi phân biệt được `<strong>` và `<b>`, `<em>` và `<i>` về ngữ nghĩa.

## Tham khảo

- MDN — Text fundamentals: <https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/HTML_text_fundamentals>
- MDN — `<a>`: <https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a>
- MDN — `<img>`: <https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img>
- MDN — HTML entity reference: <https://developer.mozilla.org/en-US/docs/Glossary/Entity>

---

⬅ [Bài 2: Cấu trúc HTML](./02-cau-truc-html-va-the-co-ban.md) &nbsp;|&nbsp; ➡ [Bài 4: Form và input](./04-form-va-input.md)
