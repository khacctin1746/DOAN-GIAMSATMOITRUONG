# Thống kê, kiểm thử và thứ tự làm

File này chốt CLO3 (đối chiếu thiết bị tham chiếu, cảnh báo đúng/sai, lưu dữ liệu cũ, hướng dẫn triển khai) và CLO4 (độ chính xác cảm biến, ngưỡng). Công thức lấy từ INS335. Dữ liệu lấy từ các bảng ở file 02, do web xuất CSV hoặc truy vấn SQL.

## 1. Đối chiếu cảm biến

### 1.1. Cách thu mẫu

Một phiên `PHIENDOICHIEU` trong một phòng, một thiết bị của hệ thống, một máy tham chiếu đặt cạnh nhau, cùng độ cao, tránh cửa gió và tránh sát vỏ máy tính. Ghi ít nhất 30 cặp cho mỗi đại lượng để được cỡ mẫu mà bài ước lượng gọi là mẫu lớn (n > 30). Mỗi cặp lệch thời gian không quá 60 giây, đúng câu SQL mục 7 file 02.

Sai số của một cặp:

```text
e = giá trị hệ thống − giá trị máy tham chiếu
```

`e > 0`: máy của hệ thống đo cao hơn máy chuẩn.

### 1.2. Số mô tả (chương 3)

Với dãy `e` của một đại lượng trong một phiên:

| Số | Công thức trên dãy e | Câu nên viết trong báo cáo |
| --- | --- | --- |
| Sai số trung bình (độ chệch) | mean | Máy hệ thống lệch về phía nào |
| Trung vị sai số | median | Dùng khi có vài cặp lệch rất lớn |
| MAE | trung bình của \|e\| | Độ lớn sai số điển hình, bài hồi quy chương 9 |
| RMSE | căn trung bình e² | Phạt mạnh cặp lệch lớn, cùng chương 9 |
| Độ lệch chuẩn s | mẫu số n − 1 | Độ tản của sai số |
| Min, max | | Cặp xấu nhất |

Nếu mean và median khác nhau nhiều, nêu ngoại lệ và tính lại median. Chương 3 nói trung bình bị kéo bởi ngoại lệ; trung vị thì không.

Vẽ cho mỗi đại lượng: histogram hoặc boxplot sai số (matplotlib/seaborn, đúng thư viện trong bài Python), và scatter máy chuẩn (trục X) với máy hệ thống (trục Y) kèm đường y = x. Điểm nằm trên đường là khớp.

### 1.3. Khoảng tin cậy và kiểm định (chương 7 và 8)

Ước lượng độ chệch trung bình μ của quần thể cặp. Với n > 30 dùng z; nếu muốn chặt theo bài phân phối t thì dùng t với bậc tự do n − 1 dù n đã lớn. Báo cáo chọn một và nói vì sao. Khoảng 95%:

```text
ē ± t_(1-α/2, n-1) * s / sqrt(n)
```

Diễn giải đúng slide: phương pháp này tạo khoảng mà khoảng 95% các mẫu lặp lại sẽ chứa độ chệch trung bình. Không viết “xác suất độ chệch nằm trong khoảng này là 95%” sau khi khoảng đã tính xong.

Kiểm định hai đuôi:

```text
H0: μ = 0
H1: μ ≠ 0
```

Thống kê `t = ē / (s / sqrt(n))`, so p-value với α = 0,05. Bác bỏ H0 nghĩa là có bằng chứng độ chệch khác 0, chưa nghĩa là máy hỏng: sai số 0,2 °C có thể có ý nghĩa thống kê mà vẫn nhỏ hơn sai số nhà sản xuất 0,5 °C. Báo cáo phải nêu cả p-value lẫn MAE so với `KENHDO.SaiSo`.

Giới hạn chương 9: các cặp liên tiếp trên chuỗi thời gian có thể tương quan sai số (phần “correlation of error terms” với ví dụ time series). Kiểm định t giả định các quan sát độc lập. Khi bảo vệ, nói rõ mẫu lấy mỗi phút trong cùng một phòng chưa độc lập hoàn toàn; khoảng tin cậy vì thế có thể hẹp hơn thực tế. Cách làm trong đồ án: vẫn tính, và ghi giới hạn này vào một đoạn riêng, không giấu.

Hồi quy `Y_heThong = β0 + β1 X_chuan` chỉ để xem hệ số góc có gần 1 và tung độ gốc có gần 0. Không dùng phương trình này để sửa số trên dashboard trong bản nộp, trừ khi hội đồng yêu cầu hiệu chỉnh. Nếu hiệu chỉnh, phải lưu hệ số trong một bảng mới và nói rõ số trên biểu đồ là số đã chỉnh.

### 1.4. Python đọc CSV web đã xuất

Cột file: `MaDaiLuong, GiaTriChuan, GiaTriHeThong`.

```python
import pandas as pd
import numpy as np
from scipy import stats

df = pd.read_csv("doi-chieu.csv")
df["e"] = df["GiaTriHeThong"] - df["GiaTriChuan"]

def tom_tat(nhom):
    e = nhom["e"].to_numpy()
    n = len(e)
    tb = e.mean()
    s = e.std(ddof=1)
    t, p = stats.ttest_1samp(e, 0.0)
    return pd.Series({
        "n": n,
        "lech_tb": tb,
        "trung_vi": np.median(e),
        "MAE": np.mean(np.abs(e)),
        "RMSE": np.sqrt(np.mean(e**2)),
        "s": s,
        "p": p,
    })

print(df.groupby("MaDaiLuong").apply(tom_tat))
```

`pandas`, `numpy`, `scipy.stats` đúng bảng chọn thư viện trong bài Python phục vụ thống kê. Hình lưu vào thư mục báo cáo, không cần đưa lên web.

## 2. Đọc ngưỡng sau khi có sai số

Ngưỡng seed ở file 02 là mốc làm việc. Sau đối chiếu, viết một đoạn phản biện theo cấu trúc:

1. MAE của nhiệt độ là bao nhiêu so với 0,5 °C đã nhập ở kênh.
2. Vùng mù do cộng sai số: nhiệt độ thực đã qua 30 °C nhưng máy đo thấp hơn, hoặc máy đo vừa vượt 30 nhưng sau khi cộng sai số thì thuật toán chưa tính vi phạm. Nêu một số cụ thể từ dữ liệu.
3. `SoPhutDuyTri = 5` làm mất cảnh báo xung ngắn. Nếu bài toán cần bắt cả xung, hạ số phút và chấp nhận nhiều cảnh báo sai khi có ngoại lệ lọt lưới z-score.
4. `BienDoTroLai` chống cảnh báo đóng/mở liên tục khi số đo dao động quanh mốc. Tăng biên độ thì cảnh báo đóng muộn hơn.
5. Hai máy trong một phòng cho hai nhiệt độ khác nhau: bảng tổng hợp lấy trung bình phòng; cảnh báo mở khi một kênh vượt. Nêu rõ để khỏi bị hỏi “vì sao trung bình 29 mà vẫn có cảnh báo”.

Tỉ lệ trên dữ liệu giả lập có nhãn (biết trước phút nào thật sự quá nhiệt), tính thêm:

```text
Cảnh báo đúng: phút quá ngưỡng thực và hệ thống đang mở cảnh báo
Bỏ sót: phút quá ngưỡng thực nhưng không mở
Báo động nhầm: phút không quá ngưỡng nhưng đang mở
```

Ba tỉ lệ này không có trong đề như một công thức bắt buộc, nhưng chúng trả lời đúng câu “kiểm tra cảnh báo đúng/sai” của CLO3. Mẫu thử ở mục 3 tạo ra các phút đã biết trước, không cần dán nhãn thủ công cả ngày.

Z-score ngoại lệ dùng quy tắc thực nghiệm \|z\| > 3. Với phân phối không chuẩn (tiếng ồn lúc tan học thường lệch), quy tắc này chỉ là bộ lọc thô. Trung vị trong bảng giờ là số để nhìn khi nghi ngờ trung bình bị kéo.

## 3. Ca kiểm thử trước khi chỉnh giao diện

Mỗi ca ghi: dữ liệu đưa vào, bảng bị đụng, kết quả thấy trên web.

| Mã | Việc làm | Kết quả cần thấy |
| --- | --- | --- |
| T1 | Gửi một gói đủ 4 đại lượng | 4 dòng `MAUDO` `HOPLE`, dashboard có số |
| T2 | Gửi lại đúng `MaThietBi` và `ThoiDiem` | Không thêm dòng, thông báo trùng |
| T3 | Nhiệt độ 80 °C | `NGOAIMIEN`, không vào trung bình giờ, không mở cảnh báo |
| T4 | 30 mẫu quanh 27 °C rồi một mẫu 40 °C | Mẫu 40 °C thành `NGOAILE` nếu s đủ nhỏ và \|z\| > 3 |
| T5 | Phòng máy, nhiệt độ 31,0 trong 5 phút liên tiếp, sai số kênh 0,5, mốc 30 | Chưa mở, vì 31,0 chưa lớn hơn 30 + 0,5 |
| T6 | Nhiệt độ 31,2 trong đúng 5 phút | Một `CANHBAO` `DANG_MO` mức cảnh báo, `BatDau` là phút đầu |
| T7 | Cùng chuỗi, phút thứ 6 vẫn cao | Không thêm cảnh báo thứ hai cho cùng ngưỡng |
| T8 | Hạ còn 28,5 và giữ đủ số phút trở lại, biên độ 1,0 | `DA_DONG`, `KetThuc` điền, chỉ mục cho phép mở phiên sau |
| T9 | Vượt 35 + sai số đủ 3 phút | Thêm cảnh báo nguy hiểm, thẻ phòng màu nguy hiểm dù cảnh báo mức thấp vẫn mở |
| T10 | Một phút có 4 mẫu cùng vượt | Vẫn tính là một phút duy trì |
| T11 | Xung 1 phút rồi tụt | Không mở nếu `SoPhutDuyTri` là 5 |
| T12 | Chốt giờ có 3 mẫu 30, 31, 32 hợp lệ và 1 mẫu ngoài miền | `SoMau = 4`, `SoMauHopLe = 3`, trung bình 31, min 30, max 32 |
| T13 | Bấm chốt giờ lần hai | Các số không đổi, không có hai dòng cùng khóa |
| T14 | Ngày có các giờ số mẫu khác nhau | `TONGHOPNGAY.TrungBinh` khớp tổng/số mẫu cả ngày, khác trung bình cộng của các trung bình giờ |
| T15 | Tài khoản Xem mở trang ngưỡng | Bị chuyển đăng nhập hoặc từ chối, không thấy form |
| T16 | Lưu hai ngưỡng cùng phòng, cùng đại lượng, cùng mức, giao thời gian | Ở lại form, có nhật ký không ghi nhận lần sai |
| T17 | CSV thiếu cột | Không ghi dòng nào |
| T18 | Phiên đối chiếu 30 cặp lệch nhau dưới 60 giây | Trang đối chiếu ra n, độ chệch, MAE, RMSE |
| T19 | Xóa phòng đã có mẫu bằng SQL | Khóa ngoại chặn |
| T20 | Thu nhỏ 390px và in báo cáo | Một cột thẻ; bản in không còn navbar |

T5–T11 là phần “cảnh báo đúng/sai”. Chạy trên phòng demo và dữ liệu `GIALAP` hoặc CSV, chụp bảng `CANHBAO` và màn hình.

## 4. Thứ tự làm từ database tới web

Làm đúng thứ tự này. Mỗi bước có một việc nhìn thấy được trước khi sang bước sau.

| Bước | Xong khi |
| --- | --- |
| 1. Script file 02 trên SQL Server, seed danh mục, hai phòng, hai thiết bị, tám kênh, ngưỡng | Ba câu SELECT mục 7 chạy được trên dữ liệu gõ tay |
| 2. Project MVC, connection string, thực thể, trang danh sách phòng | Thấy đúng tên phòng trong database |
| 3. Form phòng, thiết bị, kênh, ngưỡng, nhật ký, chặn chồng hiệu lực | T16 qua |
| 4. Nhận gói và trang giả lập | T1, T2, T3 qua |
| 5. Cờ chất lượng | T4 qua |
| 6. Cảnh báo | T5–T11 qua, rồi mới tô màu |
| 7. Chốt giờ, chốt ngày | T12–T14 khớp máy tính tay |
| 8. Layout, lưới phòng, dashboard, Chart.js, poll 15 giây | Đổi số không cần F5 |
| 9. Báo cáo, in, xuất CSV | T20 qua |
| 10. Identity và ba vai trò | T15 qua |
| 11. Phiên đối chiếu + notebook Python | T18 và một đoạn nhận xét độ chệch |
| 12. Viết hướng dẫn triển khai một trang, nằm cuối báo cáo | Người khác chạy lại được các bước dưới |

Chủ đề kỹ thuật lập trình nhắc xử lý lỗi ngay trong lúc viết, không để đến bước 12. Mỗi service trả thông báo khi thiếu thiết bị hoặc trùng mẫu.

## 5. Triển khai trên máy lab

Đúng phần “Triển khai ứng dụng ASP.NET MVC” và SQL Server trong chủ đề 1 SOT355.

1. Cài SQL Server và Visual Studio bản có web và .NET Framework dùng cho MVC 5.
2. Chạy script tạo database. Không đính kèm file `.mdf` lạ máy.
3. Sửa `Web.config` → `connectionStrings` → `DefaultConnection` trỏ `Server=.;Database=GiamSatMoiTruong;Integrated Security=True`.
4. Mở solution, Restore NuGet (Entity Framework, Identity đã có trong template).
5. Tạo tài khoản quản trị lần đầu theo seed, hoặc đăng ký rồi gán role trong bảng `AspNetUserRoles` nếu seed chưa chạy.
6. Run bằng IIS Express. URL dạng `http://localhost:xxxxx/`.
7. Đăng nhập quản trị, mở Giả lập, phát chuỗi nhiệt phòng máy, mở Dashboard.
8. Muốn máy khác trong phòng xem: bật site qua IIS local, mở cổng, chuỗi kết nối giữ nguyên nếu SQL nằm cùng máy. Ghi rõ bản demo một máy là đủ cho đồ án.

Dữ liệu cũ: backup bằng `BACKUP DATABASE GiamSatMoiTruong TO DISK = '...'` trước buổi chấm. Tổng hợp không xóa `MAUDO`.

Tài khoản mẫu ghi trong hướng dẫn, mật khẩu đổi sau buổi demo. Không commit mật khẩu vào git công khai.

## 6. Slide nên có

1. Bài toán và bốn CLO, đầu vào, đầu ra.
2. Sơ đồ phân hệ H1–H7 và ba tầng.
3. ERD rút gọn và một phụ thuộc hàm cho thấy vì sao không dùng bảng dẹt.
4. Luồng một mẫu: nhận → cờ chất lượng → lưu → cửa sổ ngưỡng → cảnh báo.
5. Ảnh dashboard và ảnh báo cáo giờ.
6. Bảng đối chiếu: n, độ chệch, khoảng tin cậy, MAE, RMSE, so với sai số kênh.
7. Giới hạn: ngưỡng seed chưa phải quy định nhà trường; sai số chuỗi thời gian tương quan; thiết bị không chuyển phòng khi đã có mẫu; làm mới bằng poll 15 giây.

## 7. Phạm vi dừng

Trong bản nộp có đủ: nhiều phòng, bốn đại lượng, ngưỡng theo loại và theo phòng, chuỗi thời gian, báo cáo giờ/ngày, cảnh báo có duy trì và trở lại, lưu mẫu thô, đối chiếu, phân quyền, hướng dẫn chạy.

Để sang đợt sau nếu còn thời gian, không chặn bản nộp: tầng/dãy phòng dạng cây, hiệu chỉnh hồi quy trên số hiển thị, job xóa mẫu thô quá hạn, thông báo ra email. Các mục đó chưa có trong CLO.
