# Giai đoạn 1 - Bài 1: Web hoạt động thế nào & vai trò HTML/CSS/JS

## Mục tiêu

Sau bài này bạn sẽ:

- Mô tả được luồng đi của một request web từ khi gõ URL đến khi thấy giao diện.
- Phân biệt được **HTML / CSS / JavaScript** đảm nhận vai trò gì.
- Biết **DevTools** của Chrome/Edge là gì và mở bằng phím nào.
- Hiểu khái niệm **frontend vs backend** trong sơ đồ pipeline mà bạn đã quen từ ASP.NET.

## Lý thuyết

### 1. Web hoạt động thế nào (rất ngắn gọn)

Khi bạn gõ `https://example.com` rồi nhấn Enter:

1. **Trình duyệt** (Chrome/Edge/Firefox…) gửi 1 **HTTP request** đến server.
2. **Server** (vd: ASP.NET API, Node, nginx…) trả về 1 **HTTP response** — thường là 1 file **HTML**.
3. Trình duyệt **đọc HTML**, thấy có liên kết tới các file CSS, JS, ảnh → tiếp tục **request** từng file đó.
4. Khi đủ HTML + CSS + JS, trình duyệt **render** thành giao diện bạn nhìn thấy và chạy JS để xử lý tương tác.

Bước 1–2 chính là cái pipeline `Request → Controller → Response` mà bạn đã rành ở ASP.NET. Bước 3–4 là phần **frontend** — diễn ra trong **trình duyệt**, ở máy người dùng, không phải ở server.

### 2. Bộ ba HTML / CSS / JS

Mỗi cái phụ trách 1 việc:

| Công nghệ | Vai trò | Analogy với một dev .NET |
|---|---|---|
| **HTML** (HyperText Markup Language) | **Nội dung & cấu trúc** trang: tiêu đề, đoạn văn, ảnh, form, bảng… | Như XAML của WPF/MAUI hoặc `.cshtml` của Razor: định nghĩa "có gì trên màn hình". |
| **CSS** (Cascading Style Sheets) | **Hình thức**: màu sắc, font, layout, kích thước, responsive. | Như `<Style>` trong XAML hoặc file CSS isolation `.razor.css` trong Blazor. |
| **JavaScript** | **Tương tác & logic**: click, gọi API, thay đổi DOM, validate form. | Như code-behind C# trong WPF/Blazor: xử lý event, gọi service. |

> Quy tắc kinh nghiệm: **HTML là "có gì", CSS là "trông thế nào", JS là "làm gì khi tương tác"**. Càng tách bạch 3 vai trò này, code càng dễ bảo trì.

### 3. Frontend vs Backend trong sơ đồ quen thuộc

```
       ┌──────────────────────────┐                    ┌──────────────────┐
       │  Trình duyệt (browser)   │   HTTP request →   │   .NET API/      │
       │  ───────────────────     │ ←── HTTP response  │   Server         │
       │  HTML + CSS + JS         │                    │   Database       │
       │  ↑ FRONTEND ↑            │                    │  ↑ BACKEND ↑     │
       └──────────────────────────┘                    └──────────────────┘
```

- **Backend** (bạn đang quen): chạy trên server, đọc database, trả JSON/HTML.
- **Frontend** (bạn sắp học): chạy trên trình duyệt, nhận data từ backend, hiển thị cho user.

Trong khoá này, sau khi học xong Vue, bạn sẽ kết nối FE Vue ↔ BE .NET API qua HTTP/JSON.

### 4. DevTools — "Visual Studio" của trình duyệt

Mỗi trình duyệt hiện đại có **Developer Tools** tích hợp sẵn. Mở bằng phím **F12** (hoặc chuột phải → **Inspect**).

Các tab quan trọng cho dev FE:

- **Elements**: xem cây HTML hiện tại của trang (DOM) và CSS đang áp dụng.
- **Console**: log của JavaScript, gõ lệnh JS thử nghiệm trực tiếp (giống Immediate Window của VS).
- **Network**: xem mọi request gửi đi và response trả về (rất giống Fiddler / Postman tab Network).
- **Sources**: debug JavaScript, đặt breakpoint (giống VS debugger nhưng cho JS).

## Mô tả & Giải thích

### Vì sao HTML phải đứng riêng khỏi CSS và JS?

Hồi xưa người ta nhét cả style và logic vào trong HTML (kiểu `<font color="red">` hay `onclick="alert(1)"`). Hệ quả: mỗi lần đổi màu phải sửa hàng trăm chỗ; mỗi lần đổi logic phải copy-paste khắp file.

Tương tự bên .NET, bạn từng có `aspx` trộn HTML + C# inline lẫn lộn. Sau đó MVC / Razor / Blazor tách `View` ra khỏi `Controller`. Triết lý FE cũng vậy: **HTML cho cấu trúc, CSS cho style, JS cho hành vi** — tách rõ giúp đội nhiều người làm song song.

Vue mà bạn sẽ học sau này đẩy việc này thêm 1 bước nữa: **Single File Component (`.vue`)** gói cả 3 trong 1 file *nhưng tách thành 3 block riêng* (`<template>` / `<style>` / `<script>`) — vừa gần nhau cho dễ tìm, vừa tách bạch về vai trò.

### So sánh trực tiếp với .NET / Razor / Blazor

| Khía cạnh | ASP.NET Razor | Frontend thuần |
|---|---|---|
| Render HTML ở đâu? | **Server** trả HTML hoàn chỉnh | Trình duyệt tải JS rồi **client tự render** (với SPA như Vue) |
| Logic chạy ở đâu? | C# trên server | JavaScript trên trình duyệt |
| Style | CSS file | CSS file (giống hệt) |
| Routing | `@page "/path"` hoặc `MapControllerRoute` | Vue Router (sẽ học GĐ8) |
| Component | Razor Component / Partial View | Vue Component (sẽ học GĐ7) |

> **Điểm quan trọng cần nhớ**: với một SPA Vue, backend `.NET API` của bạn **chỉ trả JSON**, không trả HTML. Toàn bộ HTML sẽ do JS sinh ra bên trình duyệt. Tư duy này khác hẳn với Razor Pages truyền thống.

### "Hello world" thực sự là một file HTML đơn giản

File HTML tối giản nhất hợp lệ:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Trang đầu tiên</title>
  </head>
  <body>
    <h1>Xin chào</h1>
  </body>
</html>
```

Lưu file này tên `index.html`, mở bằng trình duyệt — bạn sẽ thấy chữ "Xin chào" lớn. Đó là toàn bộ frontend ở mức nguyên thuỷ nhất. Mọi thứ chúng ta học sau (CSS, JS, Vue) đều là **mở rộng** từ điểm xuất phát này.

## Code mẫu

Tạo file `hello.html`, dán đoạn dưới đây vào, mở bằng trình duyệt (kéo thả file vào Chrome cũng được):

```html
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <title>Bài 1 — Web hoạt động thế nào</title>

    <!-- CSS: thay đổi cách trang hiển thị -->
    <style>
      body { font-family: sans-serif; padding: 24px; }
      h1   { color: #2563eb; }
      .box { padding: 12px; background: #eef; border-radius: 6px; }
    </style>
  </head>

  <body>
    <!-- HTML: cấu trúc & nội dung -->
    <h1>Xin chào, frontend!</h1>
    <div class="box">
      <p>Đây là một đoạn văn bản trong khung xanh.</p>
      <button id="btn">Nhấn vào tôi</button>
    </div>

    <!-- JS: xử lý tương tác -->
    <script>
      document.getElementById('btn').addEventListener('click', function () {
        alert('Bạn vừa kích hoạt JavaScript!');
      });
    </script>
  </body>
</html>
```

Giải thích nhanh từng phần:

- `<!DOCTYPE html>` — báo cho trình duyệt: đây là HTML phiên bản 5 (hiện đại). Luôn có dòng này.
- `<style>` — chứa CSS. Ở đây style đặt **inline trong HTML** cho gọn; thực tế tách ra file `.css` riêng.
- `<script>` — chứa JS. Cũng có thể tách ra file `.js` riêng (sẽ học sau).
- `document.getElementById('btn').addEventListener(...)` — đây là **DOM API**: tìm phần tử có id `btn` rồi gắn 1 hàm chạy khi click. Giống `Button.Click += ...` trong WPF.

## Thực hành

### Bài 1 — Warm-up (~5 phút)

1. Tạo file `hello.html` với nội dung code mẫu phía trên.
2. Mở file bằng trình duyệt (double-click hoặc kéo thả vào tab Chrome).
3. Click nút "Nhấn vào tôi" → bạn sẽ thấy popup alert.

### Bài 2 — Khám phá DevTools (~15 phút)

1. Vẫn ở file `hello.html`, nhấn **F12** để mở DevTools.
2. Sang tab **Elements**: nhìn cây HTML, thử **double-click** vào chữ "Xin chào, frontend!" để sửa thành tên bạn → trang trên cùng đổi ngay (chỉ tạm thời, không sửa file).
3. Sang tab **Console**: gõ `2 + 2` rồi Enter → ra `4`. Gõ tiếp:
   ```js
   document.body.style.background = 'lightyellow';
   ```
   → toàn trang đổi nền vàng nhạt.
4. Sang tab **Network**, **refresh** lại trang (Ctrl+R) → thấy danh sách request. Click vào dòng `hello.html` để xem header.

### Bài 3 — Thử thách mở rộng (optional)

Sửa `hello.html` để:

- Đổi tiêu đề thành tên bạn.
- Đổi nền `.box` thành màu hồng nhạt (gợi ý: `#fee`).
- Thêm 1 nút thứ 2 tên "Reset" mà khi click sẽ `alert('Đã reset!')`.

## Tự kiểm tra

- [ ] Tôi giải thích được vì sao trình duyệt phải tải nhiều file (HTML, CSS, JS, ảnh…) cho 1 trang.
- [ ] Tôi phân biệt được vai trò của HTML, CSS, JS.
- [ ] Tôi biết FE chạy ở đâu (trình duyệt) và BE chạy ở đâu (server).
- [ ] Tôi mở được DevTools, xem được tab Elements, Console, Network.
- [ ] Tôi liên hệ được FE với Razor/Blazor: cái gì giống, cái gì khác cốt lõi.

## Tham khảo

- MDN — How the web works: <https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/How_the_Web_works>
- MDN — What is HTML: <https://developer.mozilla.org/en-US/docs/Web/HTML>
- Chrome DevTools docs: <https://developer.chrome.com/docs/devtools/>

---

⬅ [Quay lại README](../README.md) &nbsp;|&nbsp; ➡ [Bài 2: Cấu trúc HTML và thẻ cơ bản](./02-cau-truc-html-va-the-co-ban.md)
