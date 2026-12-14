# Phân tích CLO và bài giảng

Nguồn CLO: `docs/NOIDUNG-CLO/giamsatmoitruong.txt`. Nguồn bài giảng: `docs/TAILIEU`, tám học phần năm 2026–2027.

## 1. CLO thành yêu cầu có thể kiểm tra

| CLO | Việc hệ thống phải làm | Bằng chứng khi bảo vệ |
| --- | --- | --- |
| CLO1 | Theo dõi nhiều phòng, nhiều thiết bị; đầu vào nhiệt độ, độ ẩm, CO2, tiếng ồn; đầu ra biểu đồ thời gian, báo cáo giờ/ngày, cảnh báo nóng | Dashboard đổi số khi có mẫu mới; báo cáo lọc theo phòng và theo giờ/ngày |
| CLO2 | Trung bình, lớn nhất, nhỏ nhất theo giờ và theo ngày; quy tắc cảnh báo; chuỗi thời gian theo phòng; bảng ngưỡng | Bảng `TONGHOPGIO`, `TONGHOPNGAY` khớp câu `GROUP BY`; màn hình sửa ngưỡng |
| CLO3 | Cả chuỗi thu thập, lưu trữ, hiển thị; so với thiết bị tham chiếu; thử cảnh báo đúng và sai; giữ dữ liệu cũ; có hướng dẫn triển khai | Ca kiểm thử mục 3 của file 05; script CSDL không xóa mẫu cũ khi tổng hợp |
| CLO4 | Khung dùng chung; phản biện độ chính xác cảm biến và ngưỡng | Sai số lưu trên kênh đo; cảnh báo chỉ bật khi vượt ngưỡng sau khi trừ sai số; báo cáo sai số trung bình, MAE, RMSE |

Ba việc thủ công vẫn ở ngoài phần mềm, đúng cách chia “hoạt động thủ công / hoạt động máy” trong chủ đề thiết kế INS360:

- Lắp cảm biến và ghi mã thiết bị lên phòng.
- Mang thiết bị tham chiếu vào phòng, ghi phiên đối chiếu.
- Người quản lý xác nhận cảnh báo và chỉnh ngưỡng sau khi xem báo cáo.

## 2. Hệ thống theo cách làm của INS360

Học phần Phân tích thiết kế hệ thống thông tin (INS360) đi theo chuỗi: khảo sát hiện trạng → đặc tả yêu cầu → FDD/DFD → ERD → tách phân hệ → vai trò → xử lý trực tuyến và xử lý theo lô → kiến trúc 3 tầng → màn hình và báo biểu.

### 2.1. Hiện trạng và mục tiêu

Phòng học và phòng máy đang được theo dõi bằng cảm giác hoặc bằng một máy đo cầm tay. Dữ liệu không thành chuỗi, không so được giữa các phòng, và không có mốc để biết phòng máy đã nóng bao lâu. Hệ thống mới lưu mỗi lần đo, tính lại theo giờ/ngày, và mở cảnh báo khi điều kiện vượt ngưỡng đủ lâu.

Đơn vị quan sát của thống kê (chương 2, INS335) là **một lần đo của một kênh tại một thời điểm**. Hàng trong `MAUDO` là một observation. Cột là đại lượng đo.

### 2.2. Tác nhân

| Tác nhân | Việc |
| --- | --- |
| Thiết bị đo / bộ giả lập | Đẩy mẫu nhiệt độ, độ ẩm, CO2, tiếng ồn |
| Quản trị | Phòng, thiết bị, kênh đo, tài khoản, vai trò |
| Kỹ thuật viên | Ngưỡng, phiên đối chiếu, xác nhận cảnh báo, nhập file CSV |
| Giảng viên / người xem | Dashboard, biểu đồ, báo cáo giờ/ngày |
| Thiết bị tham chiếu | Nguồn số để đối chiếu, nhập tay hoặc bằng file |

### 2.3. Phân hệ

Tiêu chí tách phân hệ trong bài giảng: gắn theo chức năng, dữ liệu dùng chung đi qua kho, mỗi phân hệ có một việc chính (hướng tới cohesion chức năng, hạn chế coupling nội dung).

| Mã | Phân hệ | Vào | Ra |
| --- | --- | --- | --- |
| H1 | Danh mục không gian và thiết bị | Tòa nhà, phòng, loại phòng, thiết bị, kênh | Danh sách phòng đang đo |
| H2 | Thu thập mẫu | Gói đo hoặc file CSV | Dòng `MAUDO` |
| H3 | Chất lượng mẫu | Mẫu thô, miền giá trị, sai số | Cờ `ChatLuong` |
| H4 | Tổng hợp theo lô | Mẫu hợp lệ trong một giờ hoặc một ngày | `TONGHOPGIO`, `TONGHOPNGAY` |
| H5 | Ngưỡng và cảnh báo | Mẫu mới, bảng ngưỡng | `CANHBAO` mở / đóng |
| H6 | Tra cứu | Kho tổng hợp và cảnh báo | Dashboard, biểu đồ, báo cáo |
| H7 | Đối chiếu | Phiên đo và số của máy tham chiếu | Bảng sai số cho báo cáo CLO3 |

H2 và H5 là xử lý trực tuyến (có mẫu là xử lý). H4 là xử lý theo lô đúng bài “Thiết kế xử lý theo lô”: chốt số theo từng giờ, chạy lại được nếu mẫu trong giờ đó đổi.

### 2.4. DFD mức khung

```text
Thiết bị --> [P1 Tiếp nhận và ghi mẫu] --> D1 MAUDO
D1 --> [P2 Gắn cờ chất lượng]
D2 KENHDO, D3 LOAIDAILUONG --> P2
P2 --> [P3 Đánh giá ngưỡng] --> D4 CANHBAO
D5 NGUONG --> P3
D1 --> [P4 Tổng hợp giờ/ngày] --> D6 TONGHOPGIO / TONGHOPNGAY
D6, D4 --> [P5 Hiển thị dashboard và báo cáo] --> Người xem
Người đo --> [P6 Nhập phiên đối chiếu] --> D7 PHIENDOICHIEU / MAUTHAMCHIEU
```

Mức 1 của P1: nhận gói JSON hoặc đọc CSV → tách 4 đại lượng → tìm kênh theo mã thiết bị → từ chối mẫu trùng `(MaKenh, ThoiDiem)` → ghi.

Mức 1 của P3: lấy ngưỡng hiệu lực của phòng (ưu tiên ngưỡng riêng của phòng, sau đó ngưỡng của loại phòng) → nới ngưỡng theo sai số kênh → đếm mẫu trong cửa sổ duy trì → mở, cập nhật đỉnh, hoặc đóng cảnh báo.

### 2.5. Ba tầng khi cài đặt

Bài thiết kế hệ thống nêu ba lớp: giao diện, xử lý, dữ liệu.

| Tầng | Trong project MVC | Bài giảng |
| --- | --- | --- |
| Giao diện | `Views`, Bootstrap, JavaScript | SOT347, chủ đề Views SOT355 |
| Xử lý | `Controllers` gọi `Services` | Controller/Action SOT355; lớp và đa hình SOT331 |
| Dữ liệu | `DbContext`, SQL Server | Models/Entity Framework SOT355; SQL INS330 |

Controller giữ vai trò điều phối. Công thức trung bình, cửa sổ cảnh báo và đọc file nằm trong service để một action không ôm cả ba việc.

## 3. Tám học phần dùng vào chỗ nào

### 3.1. INS330 — Cơ sở dữ liệu

Bài giảng đi từ hệ thống tập tin (trùng lặp, phụ thuộc chương trình–dữ liệu) sang một kho dùng chung, rồi mô hình quan hệ của Codd: thuộc tính, miền, bộ, lược đồ, thể hiện, siêu khóa, khóa, khóa chính, khóa ngoại.

Phần này quyết định cấu trúc `MAUDO`. Nếu nhét tên phòng, tên tòa, cả bốn đại lượng và luôn cả trung bình giờ vào một bảng, sẽ lặp lại đúng lỗi thêm/xóa/sửa của ví dụ đặt hàng trong slide: thêm phòng chưa có mẫu thì không có khóa, xóa mẫu cuối thì mất tên phòng, sửa tên phòng phải sửa nhiều dòng. File 02 tách đến dạng chuẩn 3 và giữ phụ thuộc hàm.

Ràng buộc toàn vẹn dùng đủ loại trong chủ đề 3.2:

- Miền giá trị (nhiệt độ, độ ẩm, CO2, tiếng ồn).
- Khóa và khóa ngoại.
- Liên thuộc tính (kết thúc phiên sau lúc bắt đầu; ngưỡng ngoài khoảng phải có hai mốc).
- Liên bộ (không hai mẫu cùng kênh, cùng thời điểm; hai ngưỡng cùng phòng, cùng đại lượng, cùng mức không chồng thời gian hiệu lực).
- Thuộc tính tổng hợp: trung bình/min/max không gõ tay; bảng tổng hợp là bản chụp do lô tính lại.

SQL dùng đúng phần đã học: `CREATE TABLE`, `CONSTRAINT`, `INSERT`, `SELECT`, `JOIN`, `GROUP BY`, `HAVING`, `ORDER BY`, truy vấn lồng, so sánh `NULL`. Hàm tập hợp trên slide là năm hàm thống kê; dự án dùng `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`.

Phủ tối thiểu và thuật toán tìm khóa dùng khi giải thích phụ thuộc hàm của lược đồ đo, trong phần chuẩn hóa của file 02. Không cần thuật toán Bernstein cho một bài đã tách sẵn bằng ERD.

### 3.2. SOT355 — Phát triển ứng dụng web ASP.NET MVC

Năm chủ đề ăn khớp với ba tầng:

| Chủ đề | Mang vào dự án |
| --- | --- |
| Tổng quan | Project MVC, thư mục `Controllers` / `Models` / `Views`, `Global.asax`, SQL Server, tài khoản Individual User Accounts |
| Controllers | Action trả `View`, `PartialView`, `Json`, `File`, `RedirectToAction`; nhận dữ liệu bằng tham số action và bằng model |
| Views | `ViewBag` cho vài số tổng; model mạnh cho màn hình có form; Razor; helper; layout; `Partial`; WebGrid hoặc bảng Bootstrap cho báo cáo |
| Models | Lớp thực thể, `DbContext`, `DbSet`, `Add` / `Find` / `Remove` / `ToList`, Data Annotation, kiểm lỗi client và server |
| Bảo mật và định tuyến | Chống script nhúng (Razor mã hóa HTML), `ValidateAntiForgeryToken`, Identity, vai trò, `[Authorize]`, route mặc định và route nhận mẫu đo |

`Javascript()` trong chủ đề Controller là kiểu trả về có trên slide; biểu đồ dùng file `.js` tĩnh và một action `Json` thì rõ hơn.

### 3.3. SOT331 — Lập trình hướng đối tượng C#

Chủ đề 1 và 4: lớp, đối tượng, thuộc tính, constructor, `this`, đóng gói, mảng đối tượng. Mỗi bảng là một lớp thực thể. Form không nhận thẳng thực thể EF; dùng lớp view model.

Chủ đề 5: kế thừa một lớp, `virtual` / `override`, lớp trừu tượng, đa hình động. Dùng một lớp trừu tượng `QuyTacNguong` với ba lớp con `TrenNguong`, `DuoiNguong`, `NgoaiKhoang`. Thêm kiểu so sánh mới thì thêm lớp, không sửa vòng lặp cảnh báo.

Chủ đề file C#: `File`, `FileStream`, `System.IO` để nhập CSV lịch sử và xuất báo cáo. Chủ đề Windows Forms không đưa vào sản phẩm nộp; dashboard là web.

### 3.4. SOT347 — Thiết kế web

Quy trình trên slide chương 1 (đặt vấn đề → phân tích → thiết kế → cài đặt → hỗ trợ) trùng SDLC của INS360. Mô hình client–server và URL giải thích vì sao trình duyệt chỉ thấy HTML, còn SQL nằm ở server.

Trang dùng HTML5 (`DOCTYPE`, form, `label`, bảng, liên kết nội bộ), CSS để chỉnh phần Bootstrap chưa phủ, Bootstrap 5 theo bài chương 6: container, lưới 12 cột flexbox, navbar, card, badge, alert, table-striped, button, modal, form, dropdown. Mobile-first của Bootstrap 5 dùng cho điện thoại khi đi kiểm tra phòng.

JavaScript trên slide đủ cho trang dashboard: biến, mảng, `Date`, hàm, `setInterval`, sự kiện, `addEventListener`, DOM, `fetch` hoặc jQuery `$.getJSON`. Kiểm tra form trả `false` để chặn submit khi ngưỡng sai, song song với validation server.

### 3.5. INS335 — Thống kê máy tính

| Phần bài | Việc trong dự án |
| --- | --- |
| Chương 2 | Observation = một mẫu; nhiệt độ °C là thang khoảng (interval), đúng ví dụ trên slide: hiệu 2 độ có nghĩa, tỉ số hai giá trị °C thì không. Độ ẩm, CO2, tiếng ồn dùng như thang tỉ lệ vì mốc 0 là “không có” |
| Chương 3 | Trung bình, trung bình có trọng số, trung vị, yếu vị, độ lệch chuẩn, z-score, tứ phân vị, boxplot; trung vị khi có ngoại lệ |
| Chương 6 | Quy tắc thực nghiệm của phân phối chuẩn: \|z\| > 3 là ngoại lệ hiếm (~0,3%) |
| Chương 7 | Khoảng tin cậy cho sai số trung bình giữa cảm biến và máy tham chiếu |
| Chương 8 | Kiểm định H0: sai số trung bình bằng 0 |
| Chương 9 | MAE, RMSE; hồi quy giữa giá trị máy mình và máy tham chiếu; sai số chuỗi thời gian có thể tương quan, nên nói rõ giới hạn của kiểm định |

Python trong bài (Colab hoặc máy local, pandas, matplotlib, seaborn, scipy) chỉ để viết báo cáo đối chiếu. Ứng dụng web vẫn là C# và SQL Server.

### 3.6. SOT320 — Kỹ thuật lập trình

Chủ đề 1: chia việc, tổ chức mã, xử lý lỗi. Service bắt lỗi mẫu hỏng và ghi `ChatLuong`, không để một dòng hỏng làm chết cả gói.

Chủ đề 2–3: hàm một việc; tập tin văn bản cho CSV. Bài file dùng C (`stdio.h`); khi viết web thì chuyển cùng ý đó sang `System.IO`.

Chủ đề 4–5: đệ quy và chia để trị. Tìm nhị phân trên mảng mẫu đã sắp theo thời gian là đúng ví dụ trong chủ đề 5. Tổng hợp giờ là một vòng lặp hoặc một `GROUP BY`, không viết đệ quy trên từng phút.

Chủ đề 6–7: tham lam và quy hoạch động không phải lõi của bài này. Không ép vào cho đủ tên thuật toán.

### 3.7. INS326 — Cấu trúc dữ liệu và giải thuật

| Cấu trúc / thuật toán | Chỗ dùng |
| --- | --- |
| Hàng đợi | Bộ đệm mẫu trước khi ghi một loạt `INSERT`. Vào trước, ghi trước |
| Danh sách đặc (mảng) đã sắp theo thời gian | Cửa sổ biểu đồ và cửa sổ duy trì cảnh báo |
| Tìm kiếm tuyến tính | Cửa sổ vài chục mẫu trong vài phút |
| Tìm kiếm nhị phân | Mốc đầu của một khoảng thời gian trên mảng đã sắp, độ phức tạp O(log n) như slide Searching |
| Sắp xếp | Mẫu mới đã gần đúng thứ tự thời gian; thứ tự bền nằm ở chỉ mục SQL `(MaKenh, ThoiDiem)`. Không cài quicksort trong web |
| Cây | Menu tòa nhà → phòng là quan hệ một-nhiều, đủ hai bảng. Cây tổng quát chỉ cần nếu sau này có tầng, dãy, phòng sâu hơn hai mức |
| Ngăn xếp | Ngăn xếp lời gọi của đệ quy. Không dùng ngăn xếp để chứa chuỗi đo |

Đặc trưng thuật toán trên slide chương 1 (kết thúc, xác định, có vào/ra, phổ dụng, hiệu quả) áp vào hàm đánh giá ngưỡng: cùng một dãy mẫu và cùng bộ ngưỡng thì cùng một trạng thái cảnh báo.

## 4. Việc cố ý không lấy từ bài giảng

- Windows Forms (chủ đề 8 SOT331): sản phẩm nộp là dashboard web.
- Mô hình mạng, phân cấp, hướng đối tượng trong slide CSDL: bài dùng mô hình quan hệ và SQL Server.
- Thuật toán vun đống, quay lui, nhánh cận: không có bài toán tổ hợp trong chuỗi đo.
- Hồi quy để “dự báo nhiệt độ giờ sau”: CLO yêu cầu giám sát và cảnh báo ngưỡng, không yêu cầu dự báo. Hồi quy chỉ dùng khi đối chiếu hai máy đo.

## 5. Khối lượng dữ liệu để chọn cách lưu

Một phòng, bốn kênh, một mẫu mỗi phút: 5.760 dòng/ngày. Hai mươi phòng: khoảng 115.000 dòng/ngày. Một học kỳ 100 ngày: khoảng 11,5 triệu dòng `MAUDO`.

Dashboard đọc bảng tổng hợp và mẫu mới nhất. Biểu đồ đọc một cửa sổ (ví dụ 24 giờ của một phòng) qua chỉ mục. Báo cáo giờ/ngày đọc `TONGHOPGIO` / `TONGHOPNGAY`. Mẫu thô vẫn giữ để đối chiếu và để chạy lại tổng hợp, đúng CLO3.
