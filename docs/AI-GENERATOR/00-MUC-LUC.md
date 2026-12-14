# Hướng đi dự án cơ sở ngành — Giám sát môi trường phòng học / phòng máy

Bộ tài liệu này biến nội dung CLO và bài giảng tám học phần thành một đường làm việc thống nhất: **cơ sở dữ liệu → backend → web**. Đọc theo thứ tự file, rồi triển khai theo thứ tự ở file 05.

| File | Việc của file |
| --- | --- |
| [README.md](README.md) | Giải thích ba phần: thiết kế thuật toán, tổ chức dữ liệu và cơ sở dữ liệu, nền tảng và mô hình |
| [01-phan-tich-clo-va-bai-giang.md](01-phan-tich-clo-va-bai-giang.md) | Đọc CLO thành yêu cầu hệ thống, ánh xạ từng học phần vào đúng lớp của dự án |
| [02-huong-di-database.md](02-huong-di-database.md) | Mô hình thực thể–kết hợp, phụ thuộc hàm, chuẩn 3, ràng buộc toàn vẹn, script SQL Server, tổng hợp giờ/ngày |
| [03-huong-di-backend.md](03-huong-di-backend.md) | Một project ASP.NET MVC: mô hình, DbContext, dịch vụ thu thập / chất lượng mẫu / cảnh báo / tổng hợp, phân quyền |
| [04-huong-di-web.md](04-huong-di-web.md) | Layout, dashboard, biểu đồ, báo cáo, form ngưỡng, Bootstrap 5 và JavaScript đúng phần đã học |
| [05-thong-ke-kiem-thu-va-thu-tu-lam.md](05-thong-ke-kiem-thu-va-thu-tu-lam.md) | Đối chiếu cảm biến, kiểm định ngưỡng, ca kiểm thử cảnh báo đúng/sai, thứ tự code và triển khai |

## Bài toán

Theo `docs/NOIDUNG-CLO/giamsatmoitruong.txt`:

- Theo dõi điều kiện phòng, cảnh báo phòng máy quá nóng.
- Đầu vào: nhiệt độ, độ ẩm, CO2, tiếng ồn.
- Đầu ra: biểu đồ theo thời gian, báo cáo giờ/ngày, cảnh báo.
- Ràng buộc: sai số cảm biến, nhiều phòng và nhiều thiết bị.
- Phải chạy được cả chuỗi thu thập → lưu trữ → hiển thị, lưu dữ liệu cũ, có hướng dẫn triển khai, và có báo cáo đối chiếu với thiết bị tham chiếu.

## Stack bám bài giảng

| Lớp | Công cụ trong bài giảng | Học phần |
| --- | --- | --- |
| Phân tích | Khảo sát yêu cầu, FDD/DFD, ERD, phân hệ, kiến trúc 3 tầng, màn hình và báo biểu | INS360 |
| CSDL | SQL Server, mô hình quan hệ, SQL, phụ thuộc hàm, dạng chuẩn 3 | INS330, SOT355 |
| Backend | C#, ASP.NET MVC 5, Entity Framework, Identity, Razor | SOT355, SOT331 |
| Web | HTML, CSS, JavaScript, jQuery, Bootstrap 5, layout Razor | SOT347, SOT355 |
| Số liệu | Trung bình, trung vị, độ lệch, khoảng tin cậy, kiểm định, MAE/RMSE | INS335 |
| Giải thuật dùng trong code | Hàng đợi cho bộ đệm mẫu, duyệt tuyến tính cửa sổ cảnh báo, tìm nhị phân trên mẫu đã sắp theo thời gian | INS326, SOT320 |

Giữ một solution Visual Studio, một project MVC, một database SQL Server. Ba tầng của INS360 nằm trong cùng project bằng thư mục `Models`, `Services`, `Data`, `Controllers`, `Views`. Tách microservice hoặc đổi sang framework khác nằm ngoài các học phần này.

## Sản phẩm nộp bám CLO

1. Dashboard chạy được trên trình duyệt.
2. Mã nguồn MVC + script tạo CSDL.
3. Báo cáo đối chiếu cảm biến (số liệu Python/pandas từ dữ liệu đã lưu).
4. Slide: bài toán, ERD, lược đồ 3NF, luồng cảnh báo, kết quả đối chiếu, giới hạn của ngưỡng.
