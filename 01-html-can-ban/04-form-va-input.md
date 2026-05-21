# Giai đoạn 1 - Bài 4: Form và input

## Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **vai trò của `<form>`** và cách nó "submit" dữ liệu.
- Biết các loại `<input>` phổ biến: `text`, `password`, `email`, `number`, `date`, `checkbox`, `radio`, `file`, `hidden`…
- Biết dùng `<label>`, `<textarea>`, `<select><option>`, `<button>`.
- Hiểu validation **client-side** cơ bản với attribute (`required`, `min`, `max`, `pattern`).
- Biết khái niệm `name` và `value` — chính là JSON sẽ gửi về backend.
- Hiểu vì sao **mọi bài học BE đều bắt đầu từ form** — đây là cách user gửi data lên server.

## Lý thuyết

### 1. `<form>` — vỏ bọc của input

```html
<form action="/api/login" method="POST">
  <input type="text" name="username" />
  <input type="password" name="password" />
  <button type="submit">Đăng nhập</button>
</form>
```

Hai thuộc tính cốt lõi:

- `action` — URL nhận dữ liệu (vd: `/api/login` của BE .NET).
- `method` — `GET` hoặc `POST`. `GET` đưa data lên URL (`?username=...`); `POST` đưa data trong body.

Khi user nhấn nút `submit`, trình duyệt **tự động**:

1. Thu thập tất cả `<input>`, `<textarea>`, `<select>` có thuộc tính `name` bên trong form.
2. Gửi HTTP request đến `action` với data.
3. Trang sẽ **reload** sang URL phản hồi.

> **Quan trọng**: trong SPA Vue, ta thường **không cho form reload trang** — sẽ chặn `submit` bằng JS và gọi API qua `fetch`/`axios`. Nhưng nguyên lý dưới hood vẫn là form HTML này. Hiểu vững cơ chế gốc trước khi sang Vue.

> **Liên tưởng .NET**: `<form action="/api/login" method="POST">` y hệt `[HttpPost("/api/login")]` action trong ASP.NET Controller. `name` của input ↔ tên thuộc tính trong DTO mà bạn `[FromForm]` bind.

### 2. `<input>` — element vạn năng nhờ thuộc tính `type`

```html
<input type="text" />         <!-- text 1 dòng -->
<input type="password" />     <!-- ẩn ký tự -->
<input type="email" />        <!-- bàn phím mobile hiện @ -->
<input type="number" />       <!-- chỉ nhận số -->
<input type="tel" />          <!-- số điện thoại -->
<input type="url" />          <!-- URL, validate http(s):// -->
<input type="search" />       <!-- ô tìm kiếm -->

<input type="date" />         <!-- chọn ngày, có date picker -->
<input type="time" />         <!-- chọn giờ -->
<input type="datetime-local" /><!-- ngày + giờ -->

<input type="checkbox" />     <!-- ô tick (true/false) -->
<input type="radio" />        <!-- nút tròn, chọn 1 trong nhiều -->

<input type="color" />        <!-- color picker -->
<input type="range" />        <!-- thanh trượt -->
<input type="file" />         <!-- upload file -->
<input type="hidden" />       <!-- không hiển thị, gửi data ngầm -->

<input type="submit" value="Gửi" />  <!-- nút submit -->
<input type="reset" value="Reset" /> <!-- nút reset -->
```

Một số thuộc tính chung quan trọng:

| Attribute | Ý nghĩa |
|---|---|
| `name` | Tên trường khi gửi BE. **Không có `name` → không gửi đi**. |
| `value` | Giá trị mặc định. |
| `placeholder` | Chữ gợi ý hiện mờ khi rỗng. |
| `required` | Bắt buộc nhập. |
| `disabled` | Không tương tác, không gửi BE. |
| `readonly` | Không sửa nhưng vẫn gửi BE. |
| `autofocus` | Focus tự động khi tải trang. |
| `autocomplete` | `on`/`off` — gợi ý của trình duyệt. |
| `min` / `max` | Cho `number`, `date`, `range`. |
| `minlength` / `maxlength` | Cho text. |
| `pattern` | Regex validate. |
| `step` | Bước nhảy cho `number`/`range` (vd: `step="0.01"`). |

### 3. `<label>` — đừng quên!

```html
<!-- Cách 1: bọc input bên trong label -->
<label>
  Tên đăng nhập:
  <input type="text" name="username" />
</label>

<!-- Cách 2: dùng for + id (phổ biến hơn) -->
<label for="username">Tên đăng nhập:</label>
<input type="text" id="username" name="username" />
```

Vai trò của `<label>`:

1. **Accessibility**: screen reader đọc nhãn khi focus vào input.
2. **UX**: click vào label sẽ focus vào input liên kết. Đặc biệt quan trọng cho `checkbox`/`radio` — click vào chữ cũng tick.

### 4. `<textarea>` — text nhiều dòng

```html
<textarea name="bio" rows="5" cols="40" placeholder="Giới thiệu bản thân...">
</textarea>
```

Khác `<input>`: textarea **có tag đóng** và giá trị mặc định nằm **giữa hai tag**, không phải trong `value`.

### 5. `<select>` — dropdown

```html
<label for="city">Thành phố:</label>
<select id="city" name="city">
  <option value="">-- Chọn --</option>
  <option value="hn">Hà Nội</option>
  <option value="hcm" selected>TP. Hồ Chí Minh</option>
  <option value="dn">Đà Nẵng</option>
</select>
```

- `value` của `<option>` là cái **gửi về BE**.
- Text giữa hai tag là cái **user thấy**.
- `selected` → mặc định chọn.

**Group option** với `<optgroup>`:

```html
<select name="ngon-ngu">
  <optgroup label="Backend">
    <option value="csharp">C#</option>
    <option value="java">Java</option>
  </optgroup>
  <optgroup label="Frontend">
    <option value="js">JavaScript</option>
    <option value="ts">TypeScript</option>
  </optgroup>
</select>
```

**Cho phép chọn nhiều** (`multiple`):

```html
<select name="ky-nang" multiple size="5">
  <option value="html">HTML</option>
  <option value="css">CSS</option>
  <option value="js">JavaScript</option>
</select>
```

### 6. Checkbox và Radio — khác nhau ở đâu?

**Checkbox** — nhiều lựa chọn, độc lập:

```html
<label><input type="checkbox" name="hobbies" value="reading" /> Đọc sách</label>
<label><input type="checkbox" name="hobbies" value="coding" /> Code</label>
<label><input type="checkbox" name="hobbies" value="gaming" /> Game</label>
```

Nhiều checkbox **cùng `name`** → có thể tick được nhiều.

**Radio** — 1 lựa chọn trong nhóm:

```html
<label><input type="radio" name="gender" value="male" /> Nam</label>
<label><input type="radio" name="gender" value="female" /> Nữ</label>
<label><input type="radio" name="gender" value="other" /> Khác</label>
```

Nhiều radio **cùng `name`** → chỉ tick được **1**. Bí quyết: muốn group radio thì cho chúng cùng `name`.

### 7. `<button>` — nút bấm

Ba `type` quan trọng (bên trong `<form>`):

```html
<button type="submit">Gửi form</button>   <!-- submit form, MẶC ĐỊNH -->
<button type="reset">Xoá hết</button>     <!-- reset toàn bộ field -->
<button type="button">Việc khác</button>  <!-- không submit, chỉ chạy JS -->
```

**Lưu ý quan trọng**: trong `<form>`, `<button>` mà không ghi `type` → mặc định là `submit`. Nếu bạn để 1 nút trong form mà không muốn submit (vd: nút "Hiện mật khẩu"), **phải** ghi `type="button"`.

### 8. Validation client-side

HTML5 có sẵn validation đơn giản:

```html
<input type="email" name="email" required />
<input type="text" name="username" required minlength="3" maxlength="20" />
<input type="number" name="age" min="18" max="100" />
<input
  type="text"
  name="phone"
  pattern="0[0-9]{9}"
  title="Số điện thoại 10 chữ số bắt đầu bằng 0"
/>
```

Khi user nhấn submit mà field không hợp lệ → trình duyệt **chặn** và hiện tooltip cảnh báo. Không cần JS.

> **Cảnh báo**: client validation chỉ là UX. BE **vẫn phải validate lại** vì attacker bypass dễ dàng. Bạn đã quen `[Required]`/`[StringLength]` của ModelState — đừng bỏ ở BE.

### 9. `<fieldset>` và `<legend>` — gom nhóm

```html
<form>
  <fieldset>
    <legend>Thông tin cá nhân</legend>
    <label>Tên: <input type="text" name="name" /></label>
    <label>Email: <input type="email" name="email" /></label>
  </fieldset>

  <fieldset>
    <legend>Địa chỉ</legend>
    <label>Đường: <input type="text" name="street" /></label>
    <label>Thành phố: <input type="text" name="city" /></label>
  </fieldset>

  <button>Đăng ký</button>
</form>
```

Tạo khung viền & nhãn nhóm — vừa UX, vừa accessibility.

## Mô tả & Giải thích

### Form gửi data như thế nào?

Khi submit, trình duyệt **gói** tất cả `<input>`, `<textarea>`, `<select>` (có `name`) thành key/value rồi gửi đi.

Với `method="GET"`:

```
GET /search?keyword=vue&page=2 HTTP/1.1
```

Với `method="POST"` (mặc định `enctype="application/x-www-form-urlencoded"`):

```
POST /api/login HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=alice&password=123
```

Với file upload, bắt buộc `enctype="multipart/form-data"`:

```html
<form action="/upload" method="POST" enctype="multipart/form-data">
  <input type="file" name="avatar" />
  <button>Upload</button>
</form>
```

> **Liên tưởng .NET**: BE bạn quen rồi — `[FromForm] LoginDto dto` với `LoginDto { Username, Password }` tự động bind các trường `name="username"`, `name="password"`. File upload đi với `IFormFile`.

### Vì sao SPA Vue **chặn** submit mặc định?

Vì form HTML mặc định **reload trang** sang URL `action`. SPA không muốn reload (giao diện đang mượt). Code Vue/JS sẽ làm:

```js
form.addEventListener('submit', function (e) {
  e.preventDefault();   // chặn reload
  // tự gọi fetch/axios gửi JSON
});
```

Sẽ học chi tiết ở Bài 04 GĐ4 (DOM event) và GĐ7 (Vue form).

### So sánh với .NET / Razor / Blazor

| HTML form | Tương ứng .NET |
|---|---|
| `<form action="/api/x" method="POST">` | `[HttpPost("/api/x")]` |
| `<input name="username">` | Trường `Username` trong DTO + `[FromForm]` |
| `required` | `[Required]` attribute |
| `type="email"` | `[EmailAddress]` |
| `min/max` | `[Range]` |
| `pattern` | `[RegularExpression]` |
| `<form asp-action="...">` (Razor TagHelper) | Tự động sinh `action` |

## Code mẫu

Tạo file `04-form.html`:

```html
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <title>Bài 4 — Form & Input</title>
    <style>
      body { font-family: sans-serif; padding: 24px; max-width: 600px; }
      fieldset { margin-bottom: 16px; padding: 16px; }
      label { display: block; margin: 8px 0 4px; font-weight: 500; }
      input[type=text], input[type=email], input[type=password],
      input[type=number], input[type=tel], input[type=date],
      textarea, select {
        width: 100%; padding: 8px; border: 1px solid #ccc;
        border-radius: 4px; box-sizing: border-box;
      }
      .inline-label {
        display: inline-flex; align-items: center; gap: 4px;
        margin-right: 12px; font-weight: normal;
      }
      button {
        padding: 10px 20px; background: #2563eb; color: white;
        border: none; border-radius: 4px; cursor: pointer; font-size: 16px;
      }
      button[type=reset] { background: #6b7280; margin-right: 8px; }
    </style>
  </head>
  <body>
    <h1>Form đăng ký</h1>

    <!--
      action="#" + method="POST" cho phép test mà không cần BE.
      Khi submit, URL sẽ có '?...' nếu method=GET; với POST thì page reload nhưng data không hiện trên URL.
    -->
    <form action="#" method="POST">
      <fieldset>
        <legend>Thông tin tài khoản</legend>

        <label for="username">Tên đăng nhập *</label>
        <input
          type="text"
          id="username"
          name="username"
          required
          minlength="3"
          maxlength="20"
          placeholder="vd: nguyenvana"
          autofocus
        />

        <label for="email">Email *</label>
        <input type="email" id="email" name="email" required placeholder="ban@vhec.vn" />

        <label for="password">Mật khẩu *</label>
        <input type="password" id="password" name="password" required minlength="6" />
      </fieldset>

      <fieldset>
        <legend>Thông tin cá nhân</legend>

        <label for="fullname">Họ và tên</label>
        <input type="text" id="fullname" name="fullname" />

        <label for="dob">Ngày sinh</label>
        <input type="date" id="dob" name="dob" />

        <label for="age">Tuổi</label>
        <input type="number" id="age" name="age" min="0" max="120" />

        <label for="phone">Số điện thoại</label>
        <input
          type="tel"
          id="phone"
          name="phone"
          pattern="0[0-9]{9}"
          title="10 chữ số, bắt đầu bằng 0"
          placeholder="0901234567"
        />

        <label>Giới tính</label>
        <label class="inline-label"><input type="radio" name="gender" value="male" /> Nam</label>
        <label class="inline-label"><input type="radio" name="gender" value="female" /> Nữ</label>
        <label class="inline-label"><input type="radio" name="gender" value="other" /> Khác</label>

        <label for="city">Thành phố</label>
        <select id="city" name="city">
          <option value="">-- Chọn --</option>
          <option value="hn">Hà Nội</option>
          <option value="hcm">TP. Hồ Chí Minh</option>
          <option value="dn">Đà Nẵng</option>
        </select>
      </fieldset>

      <fieldset>
        <legend>Sở thích</legend>
        <label class="inline-label"><input type="checkbox" name="hobbies" value="reading" /> Đọc sách</label>
        <label class="inline-label"><input type="checkbox" name="hobbies" value="coding" /> Code</label>
        <label class="inline-label"><input type="checkbox" name="hobbies" value="gaming" /> Game</label>
        <label class="inline-label"><input type="checkbox" name="hobbies" value="travel" /> Du lịch</label>
      </fieldset>

      <fieldset>
        <legend>Giới thiệu</legend>
        <label for="bio">Vài dòng về bạn</label>
        <textarea id="bio" name="bio" rows="4" placeholder="Tôi là dev .NET đang học Vue..."></textarea>

        <label class="inline-label">
          <input type="checkbox" name="agree" required /> Tôi đồng ý với điều khoản
        </label>
      </fieldset>

      <button type="reset">Xoá hết</button>
      <button type="submit">Đăng ký</button>
    </form>
  </body>
</html>
```

## Thực hành

### Bài 1 — Warm-up (~5 phút)

Mở `04-form.html`:

1. Bỏ trống "Tên đăng nhập" → nhấn "Đăng ký" → trình duyệt hiện cảnh báo "Please fill out this field".
2. Nhập "ab" vào "Tên đăng nhập" → submit → cảnh báo "minimum 3 characters".
3. Nhập số điện thoại "abc" → submit → cảnh báo theo `title` (pattern).
4. Mở DevTools → tab Network → check checkbox "preserve log" → submit thử với method `GET` (đổi tạm `method="GET"` trong code) → xem URL có `?username=...` không.

### Bài 2 — Bài chính (~20 phút)

Tạo file `lien-he.html` — form **Contact Us**:

1. Field bắt buộc: Họ tên, Email, Chủ đề (dropdown 4 lựa chọn), Nội dung (textarea 6 dòng).
2. Field tuỳ chọn: Số điện thoại (validate `pattern` 10 số), Cách liên hệ ưa thích (radio: Email / Phone / Cả hai).
3. Checkbox "Đăng ký nhận newsletter" — KHÔNG bắt buộc.
4. Checkbox "Tôi đồng ý chính sách bảo mật" — BẮT BUỘC.
5. Mỗi field có `<label>` đúng cách (gắn `for`/`id`).
6. Có 2 nút: "Reset" và "Gửi liên hệ".
7. Nhóm các field bằng `<fieldset>` + `<legend>`.

### Bài 3 — Thử thách (optional)

- Thêm 1 nút "Hiện/Ẩn mật khẩu" cạnh field password — yêu cầu là `<button type="button">` để không submit form. Logic JS chưa cần làm (sẽ học GĐ4), chỉ cần có HTML đúng.
- Thêm `<input type="file" accept="image/*" />` để upload avatar.
- Đổi `method` thành `GET`, submit, xem URL.
- Submit với DevTools tab Network → click vào request → xem **Form Data** ở phần Headers/Payload.

## Tự kiểm tra

- [ ] Tôi biết `name` quan trọng thế nào (không có `name` → không gửi BE).
- [ ] Tôi biết group radio bằng cách đặt cùng `name`.
- [ ] Tôi biết khi nào dùng `<button type="button">` thay vì `submit`.
- [ ] Tôi luôn nhớ liên kết `<label>` với input qua `for`/`id`.
- [ ] Tôi viết được form với validation cơ bản (`required`, `min`, `max`, `pattern`).
- [ ] Tôi giải thích được vì sao SPA Vue phải `preventDefault` form submit.

## Tham khảo

- MDN — Forms guide: <https://developer.mozilla.org/en-US/docs/Learn/Forms>
- MDN — `<input>` types: <https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input>
- MDN — Client-side validation: <https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation>

---

⬅ [Bài 3: Text, list, link, image](./03-text-list-link-image.md) &nbsp;|&nbsp; ➡ [Bài 5: Table và semantic HTML](./05-table-va-semantic-html.md)
