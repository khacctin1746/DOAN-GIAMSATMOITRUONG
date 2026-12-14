# Hướng đi web

Tầng giao diện bám SOT347 (HTML, CSS, JavaScript, jQuery, Bootstrap 5) và chủ đề Views của SOT355 (Razor, layout, partial, helper, WebGrid hoặc bảng). Trình duyệt là client, IIS Express là server, đúng mô hình client–server chương 1 thiết kế web. Mọi số trên trang đến từ action đã viết ở file 03. Trang không tự tính trung bình bằng JavaScript.

## 1. Khung trang

`Views/Shared/_Layout.cshtml` là layout Razor (bài giảng gọi layout là master page của MVC). Nhúng Bootstrap 5 và Bootstrap Icons bằng CDN, đúng cách nhúng CDN trong chương Bootstrap. File `Content/Site.css` chỉ chứa phần riêng của đồ án: màu thẻ phòng, chiều cao vùng biểu đồ.

Cấu trúc, mobile-first:

```text
navbar cố định
  Tên hệ thống | Dashboard | Báo cáo | Danh mục (dropdown) | Cảnh báo | tên user | Đăng xuất
container-fluid
  @RenderBody()
footer một dòng: giờ máy chủ, “số trên trang là số đã lưu”
```

Navbar dùng `navbar`, `navbar-expand-lg`, `navbar-nav`. Mục Danh mục (Phòng, Thiết bị, Ngưỡng, Đối chiếu, Nhập CSV, Giả lập) chỉ render khi `User.IsInRole("QuanTri")` hoặc `KyThuat`. Người vai trò Xem vẫn thấy Dashboard, Báo cáo, Cảnh báo.

`_ViewStart.cshtml` trỏ layout này. Trang đăng nhập dùng cùng layout để khỏi có một giao diện thứ hai.

Màu theo mức, dùng class có sẵn:

| Mức | Class |
| --- | --- |
| Không cảnh báo | `text-bg-success` hoặc badge `bg-success` |
| CANH_BAO | `bg-warning text-dark` |
| NGUY_HIEM | `bg-danger` |
| Cảm biến lỗi / ngoài miền | `bg-secondary` |
| Thông báo trống dữ liệu | `alert alert-secondary` |

Không dựa vào mỗi màu. Badge ghi chữ “Nguy hiểm”, “Cảnh báo”, “Ổn”. Bài chất lượng giao diện INS360 yêu cầu màn hình nghiệp vụ rõ việc cần làm; người trực phòng đọc chữ trước.

## 2. Các màn hình

| Màn | View | Việc của người dùng |
| --- | --- | --- |
| Lưới phòng | `Home/Index` | Thấy mọi phòng đang hoạt động, số mới nhất, mức nóng |
| Một phòng | `Phong/Xem` | Biểu đồ 24 giờ, bốn chỉ số, ngưỡng, cảnh báo đang mở |
| Báo cáo giờ | `BaoCao/Gio` | Lọc ngày + phòng, bảng trung bình/min/max |
| Báo cáo ngày | `BaoCao/Ngay` | Cùng cấu trúc theo ngày, nút tải CSV |
| Danh sách cảnh báo | `CanhBao/DanhSach` | Lọc, xác nhận bằng modal |
| Ngưỡng | `Nguong/DanhSach`, `Nguong/Sua` | Bảng quy tắc, form thêm/sửa |
| Phòng và thiết bị | CRUD | Form có nhãn, kiểm lỗi cạnh ô |
| Nhập CSV / giả lập | `MauDo/NhapCsv`, `MauDo/GiaLap` | Đưa dữ liệu khi không có mạch |
| Đối chiếu | `DoiChieu/KetQua` | Bảng sai số từng cặp, link sang phần thống kê file 05 |
| Đăng nhập | Account | Template Identity, thêm họ tên trên hồ sơ |

### 2.1. Lưới phòng

Lưới Bootstrap: mỗi thẻ `col-12 col-md-6 col-xl-4`. Bên trong `card`.

```text
card-header: mã phòng + badge mức
card-body:
  Nhiệt độ 31,4 °C
  Độ ẩm 62 %
  CO2 980 ppm
  Tiếng ồn 54 dB
  “Mẫu lúc 13:30, nguồn giả lập”
card-footer: nút Xem phòng, nút Báo cáo hôm nay
```

Partial `Views/Shared/_ThePhong.cshtml` nhận `ThePhongVm`. Vòng Razor `@foreach` trong `Index`, đúng phần vòng lặp Razor. Phòng không có mẫu: alert “Chưa có số đo”, không để số 0 giả.

Trang tự gọi lại số mới. Cuối view:

```html
<script src="~/Scripts/dashboard.js"></script>
```

`dashboard.js` dùng `setInterval` 15 giây (bài JavaScript có `setInterval`). Hàm gọi `fetch('/Phong/SoMoi?id=' + id)` với từng thẻ có `data-phong`. JSON trả về bốn giá trị và mức. Hàm DOM ghi `textContent` vào ô, đổi class badge. `textContent` không parse HTML, tránh nhúng script nếu ghi chú lọt vào JSON.

Khi `fetch` lỗi, hiện một dòng “Mất kết nối lúc …” và giữ số cũ. Không xóa thẻ.

### 2.2. Dashboard một phòng

Hàng KPI: `row` bốn `col-6 col-lg-3`, mỗi ô một partial `_OKpi.cshtml` (nhãn, số, đơn vị, badge so với ngưỡng).

Dưới đó bộ lọc khoảng thời gian là `form method="get"` gồm `input type="datetime-local"` tên `tu`, `den` và nút Lọc. Action nhận đúng tên tham số. Khoảng mặc định 24 giờ.

Biểu đồ: một `canvas` cho mỗi đại lượng, xếp `col-lg-6`. Thư viện vẽ là Chart.js, nhúng bằng thẻ `script` cùng cách bài giảng nhúng jQuery. Bài JavaScript dạy canvas, mảng, `Date`, DOM; Chart.js chỉ lo trục và đường. Số liệu là mảng Razor in ra JSON an toàn:

```html
<canvas id="bieuNhiet" height="120"></canvas>
<script>
  window.duLieuPhong = @Html.Raw(Model.JsonDiem);
</script>
```

`Model.JsonDiem` do server tạo bằng `JavaScriptSerializer` hoặc `JsonConvert` từ danh sách điểm đã kiểm, không từ chuỗi người dùng gõ. Vì chỗ này cần JSON thật trong script, ngoại lệ `Html.Raw` chỉ áp dụng cho chuỗi do server sinh từ số và ngày. Ghi chú, tên phòng in bằng `@` bình thường.

Mỗi đường có:

- trục thời gian từ `tu` đến `den`;
- đường giá trị;
- đường ngang ngưỡng cảnh báo và ngưỡng nguy hiểm nếu kiểu `TREN` hoặc `DUOI`;
- với độ ẩm, hai đường cận của vùng an toàn.

Nút “Hiện cả mẫu ngoại lệ” là checkbox. Khi bật, trang tải thêm `/Phong/Chuoi?id=&chatLuong=NGOAILE` và thêm một dataset màu xám. Mặc định tắt, vì CLO2 muốn chuỗi dùng cho theo dõi điều kiện, còn ngoại lệ là công cụ giải thích.

Bảng dưới biểu đồ: cảnh báo giao với khoảng đang xem. Cột bắt đầu, kết thúc, mức, giá trị kích hoạt, đỉnh, trạng thái. Dùng `table table-striped table-hover`.

Khối “Ngưỡng đang áp dụng” liệt kê quy tắc hiệu lực: nguồn (loại phòng hay riêng phòng), mốc, số phút duy trì, sai số kênh. Người chấm nhìn một màn là thấy vì sao 30,4 °C chưa thành cảnh báo nếu sai số 0,5 và mốc 30.

### 2.3. Báo cáo giờ và ngày

Đúng mục thiết kế báo biểu INS360: có tiêu đề kỳ, đơn vị, thời điểm in.

```text
Báo cáo giờ — Giám sát môi trường
Kỳ: 14/12/2026
Phòng: tất cả hoặc một phòng
Cột: Phòng | Đại lượng | Giờ | Số mẫu | Số mẫu hợp lệ | TB | Trung vị | Min | Max | Độ lệch chuẩn
```

Form lọc phía trên: `select` phòng (có mục Tất cả), `input type="date"`, nút Xem, nút Tải CSV. `select` xây bằng `@Html.DropDownList` hoặc thẻ select thường, cả hai đều có trong bài helper và bài HTML form.

Dòng có `SoMauHopLe = 0` vẫn hiện, trung bình để trống, để thấy giờ mất tín hiệu. Giờ có `Max` nhiệt độ chạm ngưỡng thì thêm badge trên ô Max, lấy từ việc so với ngưỡng ở server, không so lại bằng JS.

In: CSS `@media print` ẩn navbar và nút, hiện bảng. Nằm trong `Site.css`.

WebGrid trong chủ đề Views làm được bảng này. Bootstrap `table` dễ tô badge hơn. Chọn Bootstrap table vì báo cáo cần màu mức. Nếu muốn bám đúng một slide WebGrid, dùng WebGrid cho trang nhật ký ngưỡng (ít màu, nhiều cột, có phân trang).

Phân trang báo cáo: 24 giờ × 4 đại lượng × số phòng. Với demo vài phòng, một trang là đủ. Khi danh sách cảnh báo dài, dùng `pagination` của Bootstrap, mỗi trang 20 dòng, tham số `trang` trên URL.

### 2.4. Cảnh báo

Bảng lọc: phòng, mức, trạng thái, từ ngày, đến ngày.

Nút Xác nhận mở `modal`. Modal nêu câu: xác nhận là ghi nhận đã thấy, hệ thống chỉ đóng khi số đo trở lại vùng an toàn. Nút trong modal submit form POST có anti-forgery. Sau khi thành công, `RedirectToAction` về danh sách (mẫu Post/Redirect/Get, tránh gửi lại form khi bấm F5).

Dòng `DANG_MO` mức nguy hiểm đứng trên cùng: `ORDER BY` mức rồi `BatDau`.

### 2.5. Form danh mục và ngưỡng

Bài màn hình nhập liệu INS360: có nhãn, nhóm trường, báo lỗi cạnh trường, nút ghi và nút hủy.

- `label for` khớp `id` input (HTML form và HTML5).
- `EditorFor` sinh input từ view model; validation message từ `@Html.ValidationMessageFor`.
- Bật `jquery.validate` và `jquery.validate.unobtrusive` của template MVC để kiểm client, đồng thời action vẫn kiểm server khi client bị tắt. Đúng slide “kiểm lỗi cả hai phía”.
- Ngưỡng kiểu ngoài khoảng: hai ô cận. JavaScript `addEventListener('change')` trên ô kiểu ẩn/hiện ô cận trên. Server vẫn là chỗ quyết định lưu.
- `fieldset` nhóm “Áp dụng cho” gồm radio loại phòng hoặc một phòng.
- Sai thì `alert alert-danger` trên đầu form, cộng thông báo từng ô.

Trang thiết bị có bảng kênh: đại lượng, đơn vị, sai số, độ phân giải. Sửa sai số là một form nhỏ từng dòng, không sửa cả thiết bị.

### 2.6. Giả lập và nhập file

Giả lập: chọn thiết bị đang hoạt động, nhiệt độ bắt đầu, bước tăng mỗi phút, số phút, độ ẩm/CO2/ồn nền. Nút “Phát” POST một lần, server ghi cả chuỗi qua `ThuThapService` theo thứ tự thời gian. Trang kết quả nói số mẫu ghi, số cảnh báo mở, và có link sang phòng. Một nút là đủ cho buổi chấm: phát 20 phút nhiệt độ từ 28 lên 36 để thấy cảnh báo 30 °C và 35 °C.

Nhập CSV: `input type="file" accept=".csv"`, ghi rõ dòng tiêu đề bắt buộc. Sau khi xong, liệt kê số dòng lỗi (không đúng mã thiết bị, thời điểm sai) trong `alert`, không im lặng bỏ.

### 2.7. Đối chiếu trên web

Màn này nhập phiên và file máy chuẩn. Bảng kết quả từng cặp trong dung sai 60 giây: lúc chuẩn, lúc hệ thống, hai giá trị, hiệu. Phía trên bảng là bốn số server đã tính sẵn cho từng đại lượng: số cặp, sai số trung bình, MAE, RMSE. Công thức và câu chữ diễn giải nằm ở file 05; trang chỉ hiển thị và có nút tải CSV để đưa sang Python/Colab nếu cần vẽ boxplot đẹp hơn.

Không nhúng cả notebook vào site.

## 3. JavaScript cần có và phần không viết thêm

`Scripts/dashboard.js`:

- `setInterval` làm mới thẻ phòng và bốn KPI nếu đang ở trang phòng.
- Dừng khi `document.hidden` bằng cách bỏ qua nhịp, để tab khuất không gọi server liên tục.
- Vẽ Chart.js từ `window.duLieuPhong`.
- Đổi dataset khi bật hộp ngoại lệ.
- `beforeunload` không cần.

`Scripts/nguong.js`:

- Ẩn hiện cận trên.
- `submit` form: nếu kiểu ngoài khoảng mà thiếu cận thì `return false` kèm chữ cạnh form, đúng ví dụ validate bằng return trong bài sự kiện.

jQuery có trong template MVC và trong chương JavaScript. Dùng jQuery cho validate unobtrusive vì script của Microsoft đi theo jQuery. Code tự viết trên dashboard dùng `fetch` và DOM thuần để thấy rõ phần đã học, không bắt buộc thêm một lớp nữa.

Không viết framework SPA. Mỗi màn là một view Razor. Làm mới số là poll JSON, vì chủ đề MVC không dạy SignalR.

## 4. CSS riêng

`Site.css` ngắn:

```css
.the-phong .gia-tri { font-size: 1.4rem; font-weight: 600; }
.vung-bieu { min-height: 220px; }
@media print {
  nav, .btn, form.loc, footer { display: none !important; }
  .container-fluid { width: 100%; }
}
```

Phần còn lại để class Bootstrap: `mb-3`, `gap-2`, `d-flex`, `table-responsive`. `table-responsive` cho điện thoại khi xoay bảng báo cáo.

Kiểm tra hai bề rộng đúng bài responsive: cửa sổ rộng (lưới 3 thẻ) và khoảng 390px (một thẻ, navbar thu vào nút menu). Bootstrap 5 ưu tiên thiết bị nhỏ nên thứ tự này là cách làm trên slide.

## 5. Thông báo trống, lỗi, quyền

| Tình huống | Trang hiện |
| --- | --- |
| Chưa có phòng | Alert “Chưa có phòng nào đang hoạt động” và nút Thêm phòng nếu có quyền |
| Phòng chưa có mẫu | KPI gạch ngang, biểu đồ ẩn, chữ “Chưa có mẫu trong khoảng đã chọn” |
| Hết quyền | Trang đăng nhập của Identity |
| Lưu ngưỡng chồng hiệu lực | Ở lại form, alert nội dung R5 |
| CSV sai tiêu đề | Không ghi dòng nào, liệt kê lý do |
| Giờ không có mẫu hợp lệ | Dòng báo cáo vẫn có, các ô thống kê trống |

Hộp thoại `alert()` của JavaScript chỉ dùng khi cần chặn một thao tác hiếm. Thông báo nghiệp vụ đặt trong `alert` Bootstrap để khớp style trang.

## 6. Việc hoàn thành tầng web

Một người chấm mở được các đường sau mà không cần sửa code:

1. Đăng nhập bằng tài khoản xem, thấy lưới phòng, không thấy menu ngưỡng.
2. Đăng nhập kỹ thuật, phát giả lập phòng máy cho nhiệt độ vượt 30 °C đủ 5 phút, thấy badge cảnh báo trên thẻ và trên biểu đồ có đường ngưỡng.
3. Mở báo cáo giờ của ngày đó, thấy trung bình, min, max.
4. Tải CSV báo cáo.
5. Thu nhỏ trình duyệt, navbar và thẻ không tràn ngang.
6. In báo cáo, navbar biến mất.

Ảnh năm bước này là phần demo trên slide, bên cạnh ERD và bảng đối chiếu.
