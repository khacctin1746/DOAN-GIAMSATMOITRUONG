# Giải thích: thuật toán, dữ liệu, nền tảng

Tài liệu này trả lời ba câu của đồ án cơ sở ngành cho hệ thống giám sát môi trường phòng học và phòng máy. Chi tiết cài đặt nằm ở các file cùng thư mục: lược đồ và script SQL trong [02-huong-di-database.md](02-huong-di-database.md), mã dịch vụ trong [03-huong-di-backend.md](03-huong-di-backend.md), giao diện trong [04-huong-di-web.md](04-huong-di-web.md), đối chiếu thống kê trong [05-thong-ke-kiem-thu-va-thu-tu-lam.md](05-thong-ke-kiem-thu-va-thu-tu-lam.md).

Bài toán đầu vào là một lần đo của một kênh (nhiệt độ, độ ẩm, CO2 hoặc tiếng ồn) tại một thời điểm, thuộc một thiết bị, thuộc một phòng. Đầu ra là chuỗi theo thời gian, báo cáo giờ/ngày, và cảnh báo khi điều kiện vượt ngưỡng đủ lâu.

## 1. Thiết kế thuật toán

Một mẫu đi qua bốn thuật toán theo thứ tự cố định. Thuật toán sau chỉ đọc kết quả thuật toán trước. Vì vậy chạy lại cùng một file CSV thì ra cùng cờ chất lượng, cùng cảnh báo và cùng số tổng hợp.

```text
Gói đo hoặc dòng CSV
        |
        v
(1) Gắn cờ chất lượng     --> mỗi mẫu một nhãn
        |
        v
(2) Cảnh báo cửa sổ phút  --> mở hoặc đóng CANHBAO, chỉ trên mẫu HOPLE
        |
        v
(3) Tổng hợp giờ / ngày   --> một dòng thống kê cho mỗi phòng, đại lượng, kỳ
        |
        v
(4) Đối chiếu cảm biến    --> độ chệch, MAE, RMSE, kiểm định, chạy khi có phiên so máy
```

Biểu đồ chỉ đọc dữ liệu đã lưu. Trang web không tính lại trung bình.

### 1.1. Gắn cờ chất lượng mẫu

Đây là thuật toán phân loại một số đo thành bốn nhãn, trước khi số đó được dùng cho cảnh báo hay báo cáo.

Đầu vào: giá trị, cờ lỗi cảm biến, miền hợp lệ của đại lượng, và các mẫu hợp lệ của cùng kênh trong 60 phút trước. Đầu ra: một trong `LOI_CAMBIEN`, `NGOAIMIEN`, `NGOAILE`, `HOPLE`.

Các bước:

1. Thiếu số hoặc cảm biến báo lỗi thì gán `LOI_CAMBIEN`.
2. Số nằm ngoài miền của đại lượng thì gán `NGOAIMIEN`. Miền này là hàng trong `LOAIDAILUONG`: nhiệt độ từ −10 đến 60 °C, độ ẩm từ 0 đến 100 %, CO2 từ 0 đến 10.000 ppm, tiếng ồn từ 0 đến 140 dB.
3. Nếu 60 phút trước có ít nhất 30 mẫu `HOPLE`, tính trung bình và độ lệch chuẩn mẫu của cửa sổ đó, rồi tính điểm z của mẫu mới. `|z| > 3` thì gán `NGOAILE`.
4. Các trường hợp còn lại gán `HOPLE`.

Điểm z và mốc 3 lấy từ chương thống kê mô tả và quy tắc thực nghiệm của phân phối chuẩn: khoảng 99,7 % quan sát của một phân phối chuẩn nằm trong ba độ lệch chuẩn. Cỡ 30 mẫu là mốc mẫu lớn trong bài ước lượng, nên cửa sổ ngắn hơn thì chưa dùng z. Nếu độ lệch chuẩn bằng 0, máy đang trả một số cố định, bước z được bỏ qua.

Mẫu `NGOAILE` vẫn được lưu. Báo cáo và cảnh báo mặc định chỉ lấy `HOPLE`, để một xung một giây không kéo trung bình giờ và không làm mở cảnh báo nóng.

Cửa sổ vài chục đến vài trăm điểm được duyệt tuyến tính, độ phức tạp O(n) với n là số mẫu trong một giờ của một kênh. Không cần cấu trúc tìm kiếm phức tạp hơn cho bước này.

### 1.2. Cảnh báo theo cửa sổ phút

Đây là thuật toán quyết định chính của CLO1 và CLO2. Nó không bật cảnh báo ngay khi một mẫu vượt mốc, vì một mẫu nhiễu hoặc một phút thoáng qua sẽ tạo báo động sai.

Đầu vào: một mẫu `HOPLE` của phòng P, đại lượng D, thời điểm t, sai số của kênh vừa đo, và các ngưỡng đang dùng. Đầu ra: không đổi, hoặc một cảnh báo mới, hoặc cập nhật đỉnh, hoặc đóng cảnh báo đang mở.

Ba kiểu so sánh được tách thành ba lớp con của lớp trừu tượng `QuyTacNguong`. Vòng lặp chỉ gọi hai phương thức. Thêm kiểu so sánh sau này là thêm một lớp, không sửa vòng lặp.

| Lớp | Vi phạm | Trở lại vùng an toàn |
| --- | --- | --- |
| `TrenNguong` | giá trị > mốc + sai số | giá trị ≤ mốc − biên độ trở lại |
| `DuoiNguong` | giá trị < mốc − sai số | giá trị ≥ mốc + biên độ trở lại |
| `NgoaiKhoang` | giá trị nằm ngoài đoạn an toàn, mỗi đầu nới thêm sai số | giá trị nằm trong đoạn an toàn đã thu vào theo biên độ |

Cộng sai số vào mốc làm vùng an toàn rộng ra đúng bằng sai số nhà sản xuất ghi trên kênh. Cảm biến nóng hơn thực tế đúng bằng sai số thì chưa bị tính là vi phạm. Đổi lại, sát ngưỡng có thể bỏ sót. Đây là điểm cần nói khi phản biện độ chính xác cảm biến.

Với mỗi ngưỡng còn hiệu lực của phòng (ngưỡng riêng của phòng được lấy trước ngưỡng của loại phòng):

1. Lấy các mẫu `HOPLE` cùng đại lượng, cùng phòng, trong đoạn `[t − số phút duy trì, t]`.
2. Đếm số phút phân biệt có ít nhất một mẫu vi phạm. Bốn mẫu trong cùng một phút chỉ tính một phút.
3. Chưa có cảnh báo mở và số phút vi phạm đủ `SoPhutDuyTri` thì thêm một dòng `DANG_MO`. Lúc bắt đầu là phút vi phạm đầu tiên trong cửa sổ.
4. Đã mở và mẫu hiện tại vẫn vi phạm thì cập nhật giá trị đỉnh theo hướng xấu hơn.
5. Đã mở và mẫu đã trở lại vùng an toàn thì đếm số phút liên tiếp trở lại. Đủ số phút duy trì thì ghi giờ kết thúc và chuyển `DA_DONG`.

Ví dụ phòng máy, mốc nhiệt 30 °C, sai số kênh 0,5 °C, duy trì 5 phút. Mẫu 31,0 °C chưa lớn hơn 30,5 °C nên chưa tính là phút vi phạm. Mẫu 31,2 °C trong năm phút liên tiếp thì mở một cảnh báo. Phút thứ sáu vẫn cao thì cập nhật đỉnh, không tạo cảnh báo thứ hai cho cùng ngưỡng.

Người dùng chỉ được xác nhận đã thấy (`DA_XAC_NHAN`). Việc đóng do thuật toán khi số đo trở lại, để khoảng thời gian “phòng còn nóng” không phụ thuộc lúc bấm nút.

Cửa sổ vài phút có vài chục mẫu, nên duyệt tuyến tính. Khi vẽ biểu đồ 24 giờ, khoảng 1.440 điểm đã sắp theo thời gian, vị trí mẫu đầu tiên có `ThoiDiem` lớn hơn hoặc bằng lúc bắt đầu được tìm bằng tìm kiếm nhị phân, độ phức tạp O(log n).

Hàm nhận thời điểm của mẫu làm tham số. Nó không đọc đồng hồ tường. Nhập lại lịch sử theo thứ tự thời gian cho cùng một trạng thái cảnh báo.

Hàng đợi được dùng ở bước nhập file: mỗi dòng CSV vào queue, ghi ra database theo thứ tự thời gian, để cửa sổ cảnh báo luôn thấy quá khứ trước tương lai.

### 1.3. Tổng hợp giờ và ngày

Đây là thuật toán gom nhóm một lần quét, tương ứng phép gom nhóm của đại số quan hệ và câu `GROUP BY` trong SQL.

Đầu vào: mọi mẫu của một giờ đã trọn, đã cắt phút và giây về đầu giờ. Đầu ra: đúng một dòng `TONGHOPGIO` cho mỗi cặp phòng và đại lượng có mẫu trong giờ đó.

Trên các mẫu `HOPLE`, SQL tính `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` và tổng bình phương. C# nhận danh sách giá trị, sắp tăng dần, rồi lấy trung vị: số phần tử lẻ thì lấy phần tử giữa, số phần tử chẵn thì lấy trung bình hai phần tử giữa. Độ lệch chuẩn mẫu, khi có từ hai mẫu, là

```text
s = sqrt( (tổng bình phương − tổng² / n) / (n − 1) )
```

`SoMau` đếm cả mẫu bị loại, để báo cáo thấy cảm biến rơi bao nhiêu phần trăm. Trung bình, min và max chỉ tính trên mẫu hợp lệ.

Tổng hợp ngày đọc lại `MAUDO` của cả ngày. Không lấy trung bình của các trung bình giờ, vì các giờ có số mẫu khác nhau thì cách đó sai trọng số.

Chạy lại một giờ nằm trong một transaction: xóa dòng tổng hợp cũ của giờ đó rồi chèn dòng mới. Hai lần chốt cùng một giờ cho cùng các số. Mẫu thô không bị xóa.

Một phòng có hai máy đo nhiệt độ thì dòng tổng hợp của phòng là số gộp cả hai kênh. Cảnh báo vẫn xét từng mẫu theo sai số của kênh đó, nên trung bình phòng có thể dưới mốc trong khi một kênh đã mở cảnh báo.

### 1.4. Đối chiếu với thiết bị tham chiếu

Thuật toán này không chạy trên mỗi mẫu vận hành. Nó chạy trên một phiên đo có chủ đích: máy của hệ thống và máy chuẩn đặt cạnh nhau.

Đầu vào: các mẫu chuẩn trong phiên, và mẫu hệ thống cùng đại lượng lệch không quá 60 giây. Nếu một mốc chuẩn khớp hai mẫu hệ thống thì giữ mẫu lệch ít giây hơn. Đầu ra của mỗi cặp là sai số `e = giá trị hệ thống − giá trị máy chuẩn`.

Trên dãy e của từng đại lượng tính độ chệch (trung bình), trung vị, MAE, RMSE và độ lệch chuẩn. Với khoảng tin cậy 95 % và kiểm định t hai đuôi, giả thuyết không là độ chệch trung bình bằng 0. MAE và RMSE lấy từ bài hồi quy. Trung vị được báo cùng trung bình vì trung bình bị kéo bởi cặp lệch lớn.

Kết quả để viết nhận xét: độ chệch có khác 0 về mặt kiểm định hay không, và MAE có còn nằm trong sai số đã khai trên kênh hay không. Hai câu trả lời khác nhau. Một lệch 0,2 °C có thể bác bỏ giả thuyết bằng 0 mà vẫn nhỏ hơn sai số nhà sản xuất 0,5 °C.

### 1.5. Tính chất cần giữ khi cài

Mỗi thuật toán trên có đầu vào, đầu ra và thứ tự bước xác định. Cùng dữ liệu vào thì cùng kết quả. Chúng dừng sau một lần duyệt cửa sổ hoặc một câu gom nhóm, không đệ quy trên từng phút. Phần lặp của tổng hợp nằm ở SQL. Phần quyết định cảnh báo nằm ở C#, vì quy tắc có sai số, số phút duy trì và biên độ trở lại mà `GROUP BY` không diễn hết.

## 2. Tổ chức dữ liệu và thiết kế cơ sở dữ liệu

Dữ liệu được tổ chức theo mô hình quan hệ trên một cơ sở dữ liệu SQL Server tên `GiamSatMoiTruong`. Cách đi từ hiện trường tới bảng đúng trình tự bài cơ sở dữ liệu: thực thể và kết hợp, phụ thuộc hàm, dạng chuẩn 3, rồi lệnh tạo bảng.

### 2.1. Hiện trường được tách thành những nhóm nào

Một lần đo kéo theo nhiều sự vật khác nhau. Nếu ghi tất cả lên một dòng, tên phòng lặp lại theo từng phút, và trung bình giờ phụ thuộc những dòng khác trong cùng giờ. Tách theo sự vật:

| Nhóm | Bảng | Một dòng là gì |
| --- | --- | --- |
| Nơi đo | `TOANHA`, `LOAIPHONG`, `PHONG` | Một tòa, một loại phòng, một phòng |
| Đồ đo | `THIETBI`, `KENHDO`, `LOAIDAILUONG` | Một máy, một kênh của một đại lượng, một định nghĩa đại lượng |
| Việc đã xảy ra | `MAUDO` | Một lần đo của một kênh tại một thời điểm |
| Quy tắc và việc hệ thống kết luận | `NGUONG`, `CANHBAO`, `NHATKYNGUONG` | Một quy tắc, một lần vượt ngưỡng, một lần sửa quy tắc |
| Bản chụp thống kê | `TONGHOPGIO`, `TONGHOPNGAY` | Số đã chốt của một phòng, một đại lượng, một kỳ |
| Buổi so máy | `PHIENDOICHIEU`, `MAUTHAMCHIEU` | Một phiên và một số của máy chuẩn |

Sơ đồ thực thể–kết hợp, khóa và kiểu cột nằm ở mục 1 và mục 3 của file database. Quan hệ là một–nhiều suốt: tòa chứa phòng, phòng lắp thiết bị, thiết bị có kênh, kênh sinh mẫu. Bốn đại lượng của một máy là bốn dòng `KENHDO`, không phải bốn cột lặp trên `THIETBI`, nên mỗi ô là một giá trị nguyên tố.

### 2.2. Vì sao không lưu một bảng dẹt

Lược đồ dễ viết lúc đầu là một bảng `DO` gồm mã phòng, tên phòng, tên tòa, mã thiết bị, thời điểm, bốn số đo và trung bình nhiệt trong giờ. Khóa tự nhiên của một lần đo là thiết bị cộng thời điểm. Tên phòng khi đó phụ thuộc mã phòng, mã phòng phụ thuộc thiết bị, nên tên phòng phụ thuộc bắc cầu vào khóa. Trung bình giờ còn phụ thuộc các bộ khác cùng giờ, không phụ thuộc mỗi bộ đang xét.

Hệ quả khi cập nhật đúng kiểu lỗi của ví dụ đặt hàng trong bài: thêm phòng chưa đo thì chưa có thời điểm để tạo dòng; xóa mẫu cuối thì mất tên phòng; đổi tên phòng phải sửa mọi phút đã đo; sửa một nhiệt độ làm trung bình ghi sẵn trên các dòng khác trở nên sai.

Sau khi tách, mỗi bảng có thuộc tính không khóa phụ thuộc đầy đủ vào khóa và không phụ thuộc bắc cầu. Đó là dạng chuẩn 3. Khóa logic của `MAUDO` là `(MaKenh, ThoiDiem)`. `MaMau` kiểu số tự tăng chỉ để Entity Framework có khóa số. Ràng buộc `UNIQUE (MaKenh, ThoiDiem)` giữ khóa logic: một kênh tại một giây chỉ một giá trị.

### 2.3. Lưu gì và vì sao

`MAUDO` lưu chuỗi thô. Biểu đồ, đối chiếu và việc chạy lại tổng hợp đều cần từng điểm. CLO yêu cầu còn dữ liệu cũ, nên chốt giờ không xóa mẫu.

`KENHDO.SaiSo` lưu sai số tuyệt đối từng kênh, ví dụ 0,5 °C. Thuật toán cảnh báo đọc số này lúc xét mẫu. Không gắn sai số cứng trong code, vì mỗi loại cảm biến một mức.

`LOAIDAILUONG` lưu đơn vị và miền hợp lệ một lần cho cả bốn đại lượng. Mọi kênh, mẫu, ngưỡng và mẫu chuẩn cùng trỏ về mã `TEMP`, `HUMID`, `CO2`, `NOISE`.

`NGUONG` lưu quy tắc có thời hạn: mức cảnh báo hoặc nguy hiểm, kiểu trên / dưới / ngoài khoảng, số phút duy trì, biên độ trở lại. Một quy tắc gắn một loại phòng hoặc một phòng, không gắn cả hai. Ngưỡng riêng của phòng được ưu tiên khi đánh giá. `NHATKYNGUONG` lưu nội dung cũ, nội dung mới và người sửa, để trả lời ai đã đổi mốc nhiệt.

`CANHBAO` lưu một lần vượt đã đủ cửa sổ: lúc bắt đầu, lúc kết thúc, giá trị kích hoạt, giá trị đỉnh, trạng thái. Mức được sao chép lúc mở, nên sửa ngưỡng sau này không viết lại lịch sử.

`TONGHOPGIO` và `TONGHOPNGAY` lưu bản chốt: số mẫu, số mẫu hợp lệ, tổng, tổng bình phương, trung bình, trung vị, min, max, độ lệch chuẩn. Hai mươi phòng, bốn kênh, một mẫu mỗi phút tạo khoảng 115.000 dòng thô mỗi ngày và khoảng 11,5 triệu dòng một học kỳ. Dashboard và báo cáo đọc bảng chốt và mẫu mới nhất, không quét lại toàn bộ `MAUDO`. Tổng và tổng bình phương được giữ để tính lại độ lệch chuẩn mà không cần đọc từng điểm.

`MAUTHAMCHIEU` lưu số của máy chuẩn, tách khỏi `MAUDO`. Trộn hai nguồn vào một bảng sẽ làm trung bình giờ của phòng bị kéo bởi máy cầm tay chỉ có mặt trong buổi đối chiếu.

Chỉ mục `(MaKenh, ThoiDiem)` phục vụ đúng câu hỏi của biểu đồ: một kênh, một khoảng thời gian. Chỉ mục lọc trên cảnh báo chưa đóng bảo đảm một phòng và một ngưỡng chỉ có một cảnh báo đang mở.

### 2.4. Cài thiết kế đó như thế nào

Bước 1 là chạy script `CREATE DATABASE` và `CREATE TABLE` trong mục 5 của file database, trên SQL Server. Script khai báo khóa chính, khóa ngoại `ON DELETE NO ACTION`, `CHECK`, `UNIQUE` và chỉ mục. Xóa phòng đang có mẫu bị khóa ngoại chặn.

Một phần ràng buộc không viết được bằng `CHECK` một dòng. Hai ngưỡng cùng phòng, cùng đại lượng, cùng mức, không được chồng thời gian hiệu lực. Điều kiện này nhìn nhiều dòng, nên service C# kiểm trước khi `SaveChanges`. Bài ràng buộc toàn vẹn cho phép phần việc đó nằm ở chương trình. Bảng tầm ảnh hưởng trong file database ghi phép thêm và phép sửa có thể làm vi phạm.

Bước 2 là các lớp C# trong `Models/Entities`, mỗi lớp một bảng, với `[Table("PHONG")]`, `[Key]`, `[ForeignKey]`. `AppDbContext` khai báo `DbSet` và khóa kép của bảng tổng hợp. Annotation `[Table]` giữ đúng tên đã tạo. Entity Framework không được tự tạo một bộ bảng khác.

Bước 3 là dữ liệu nền: bốn đại lượng, hai loại phòng, một tòa, ít nhất một phòng máy và một phòng học, mỗi phòng một thiết bị bốn kênh, và các ngưỡng làm việc ban đầu trong mục 6 của file database. Các mốc đó dùng để demo. Báo cáo phải nói chúng chưa phải quy định phòng máy của trường cho đến khi có số đối chiếu.

Bước 4 là kiểm bằng ba câu SQL trong mục 7: mẫu hợp lệ của một phòng trong một giờ, `GROUP BY` tổng hợp, và mẫu mới nhất mỗi đại lượng. Đối chiếu `AVG` bằng máy tính trên vài chục dòng gõ tay trước khi viết trang báo cáo.

Thiết bị đã có mẫu thì không đổi phòng. Muốn chuyển máy sang phòng khác thì ngưng thiết bị cũ và tạo thiết bị mới. Mẫu cũ nhờ vậy vẫn thuộc phòng đã đo. Ràng buộc này nằm ở service vì nó cần biết bảng `MAUDO` đã có dòng hay chưa.

## 3. Nền tảng và mô hình

Có bốn mô hình chồng lên nhau. Mỗi mô hình trả lời một câu khác nhau. Chúng cùng được cài trong một solution Visual Studio, một project ASP.NET MVC 5, một database SQL Server.

### 3.1. Nền tảng cài đặt

| Thành phần | Chọn | Học phần |
| --- | --- | --- |
| Ngôn ngữ xử lý | C# | Lập trình hướng đối tượng |
| Ứng dụng web | ASP.NET MVC 5, Entity Framework, Identity | Phát triển ứng dụng web |
| Cơ sở dữ liệu | SQL Server | Cơ sở dữ liệu, và phần môi trường của môn MVC |
| Trang | Razor, HTML, CSS, JavaScript, jQuery, Bootstrap 5 | Thiết kế web và chủ đề Views |
| Chạy demo | IIS Express trên máy lab | Phần triển khai ứng dụng MVC |
| Báo cáo đối chiếu | Python, pandas, numpy, scipy | Thống kê máy tính |

Python không phục vụ trang dashboard. Nó đọc CSV do web xuất ra để tính khoảng tin cậy và vẽ biểu đồ sai số. Trình duyệt nói chuyện với MVC. MVC nói chuyện với SQL Server. Chuỗi kết nối `DefaultConnection` nằm trong `Web.config`.

Mẫu project chọn Individual User Accounts để có sẵn đăng nhập, vai trò và chống giả mạo form. Ba vai trò: `QuanTri` quản lý danh mục và tài khoản, `KyThuat` sửa ngưỡng và nạp mẫu, `Xem` chỉ xem dashboard và báo cáo.

### 3.2. Mô hình kiến trúc: ba tầng

Bài phân tích thiết kế hệ thống chia phần mềm thành giao diện, xử lý và dữ liệu. Trong project, ba tầng là ba nhóm thư mục:

```text
Views, Scripts, Content          giao diện
Controllers gọi Services         xử lý
Data/AppDbContext và SQL Server  dữ liệu
```

Controller nhận request, kiểm quyền, gọi một service, chọn view hoặc JSON. Công thức z, cửa sổ cảnh báo, đọc CSV và câu tổng hợp không viết trong action. Nhờ vậy một action không ôm cả ba việc, đúng hướng gắn kết chức năng: mỗi service một nhiệm vụ.

Luồng một mẫu khi hệ thống chạy:

```text
Thiết bị hoặc trang giả lập
    -> POST /MauDo/Nhan
    -> ThuThapService
         -> ChatLuongMauService
         -> ghi MAUDO
         -> CanhBaoService
         -> TongHopService nếu giờ đó đã từng được chốt
    -> JSON trả về số dòng và mã cảnh báo
Trình duyệt
    -> GET trang phòng hoặc GET JSON số mới mỗi 15 giây
    -> đọc MAUDO, TONGHOPGIO, CANHBAO
```

Thu thập và cảnh báo là xử lý trực tuyến: có mẫu là xử lý. Tổng hợp giờ là xử lý theo lô: chốt khi giờ đã trọn, và chốt lại được nếu mẫu trong giờ đó đổi. Hai kiểu xử lý này đúng bài thiết kế xử lý theo lô.

### 3.3. Mô hình ứng dụng web: MVC

MVC tách một request thành ba phần, đúng năm chủ đề của môn phát triển ứng dụng web.

Model có hai loại. Thực thể ánh xạ bảng và đi với `DbContext`. View model là lớp đưa ra form và ra trang, có annotation kiểm lỗi. Form ngưỡng bind vào view model. Không bind thẳng thực thể, để người dùng không sửa được khóa qua request.

View là Razor trong layout chung: navbar, lưới thẻ phòng, biểu đồ, bảng báo cáo. Dữ liệu sang view bằng model mạnh. Vài số tổng có thể đi qua `ViewBag`. Partial dùng cho thẻ phòng và ô chỉ số.

Controller định tuyến theo `{controller}/{action}/{id}`, cộng route nhận mẫu đo. Action trả `View` cho trang, `Json` cho lần làm mới dashboard, `File` cho CSV, `RedirectToAction` sau khi ghi form. Trang làm mới số bằng `setInterval` 15 giây gọi action JSON. Mỗi màn hình là một view. Không xây ứng dụng một trang.

### 3.4. Mô hình hướng đối tượng

Mỗi bảng là một lớp thực thể, thuộc tính đóng gói, khóa ngoại là quan hệ đối tượng. Quy tắc ngưỡng là chỗ dùng kế thừa và đa hình động: lớp cha `QuyTacNguong`, phương thức `virtual`, ba lớp con `override`. Hàm tạo chọn lớp con theo cột `Kieu` trong bảng `NGUONG`. Phần còn lại của thuật toán cảnh báo không phân nhánh theo kiểu so sánh.

Đọc và ghi CSV dùng `System.IO`, cùng vai trò với bài xử lý file: tập tin văn bản là đường đưa lịch sử vào và đưa báo cáo ra khi không có mạch cảm biến.

### 3.5. Mô hình client–server

Trình duyệt là client. IIS Express là server. URL xác định tài nguyên, ví dụ trang một phòng hoặc báo cáo một ngày. SQL không chạy trên trình duyệt. JavaScript chỉ việc vẽ đường từ mảng điểm server đã tạo, đổi badge, và kiểm tra sơ form ngưỡng. Kiểm tra thật vẫn ở server, vì kiểm phía client có thể bị tắt.

Một máy lab là đủ cho buổi chấm: SQL Server và site cùng máy, đăng nhập, phát chuỗi giả lập cho nhiệt độ phòng máy vượt 30 °C đủ năm phút, rồi mở dashboard và báo cáo giờ. Hướng dẫn từng bước cài nằm ở mục triển khai của file 05.
