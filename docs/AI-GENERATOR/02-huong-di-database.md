# Hướng đi cơ sở dữ liệu

Học phần bám: INS330 (khái niệm, mô hình quan hệ, ràng buộc toàn vẹn, đại số quan hệ, SQL, phụ thuộc hàm, khóa, chuẩn hóa) và phần ERD của INS360. Hệ quản trị: SQL Server, đúng mục môi trường trong chủ đề 1 SOT355.

Tên CSDL: `GiamSatMoiTruong`.

## 1. Từ ERD sang lược đồ quan hệ

Mô hình thực thể–kết hợp theo bài mô hình hóa logic INS360 (Chen, 1976): thực thể, thuộc tính, khóa, kết hợp. Thuộc tính dẫn xuất (trung bình, min, max) không đặt trên `MAUDO`. Chúng nằm ở bảng tổng hợp do xử lý theo lô ghi ra.

```mermaid
erDiagram
    TOANHA ||--o{ PHONG : chua
    LOAIPHONG ||--o{ PHONG : phan_loai
    PHONG ||--o{ THIETBI : lap
    THIETBI ||--o{ KENHDO : co
    LOAIDAILUONG ||--o{ KENHDO : do
    KENHDO ||--o{ MAUDO : sinh
    LOAIPHONG ||--o{ NGUONG : nguong_mac_dinh
    PHONG ||--o{ NGUONG : nguong_rieng
    LOAIDAILUONG ||--o{ NGUONG : ap_dung
    PHONG ||--o{ CANHBAO : phat_sinh
    NGUONG ||--o{ CANHBAO : kich_hoat
    LOAIDAILUONG ||--o{ CANHBAO : ve_dai_luong
    PHONG ||--o{ TONGHOPGIO : chot_gio
    PHONG ||--o{ TONGHOPNGAY : chot_ngay
    PHONG ||--o{ PHIENDOICHIEU : do_doi_chieu
    THIETBI ||--o{ PHIENDOICHIEU : la_may_can_kiem
    PHIENDOICHIEU ||--o{ MAUTHAMCHIEU : ghi_may_chuan
    LOAIDAILUONG ||--o{ MAUTHAMCHIEU : cung_dai_luong
```

Kết hợp nhiều-nhiều không xuất hiện. Bốn đại lượng của một thiết bị là bốn kênh (bốn thực thể `KENHDO`), không phải thuộc tính lặp của `THIETBI`. Đó là điều kiện thuộc tính nguyên tố của dạng chuẩn 1.

Thứ tự cài bảng: `TOANHA`, `LOAIPHONG`, `LOAIDAILUONG` → `PHONG` → `THIETBI` → `KENHDO` → `NGUONG` → `MAUDO`, `CANHBAO`, `TONGHOPGIO`, `TONGHOPNGAY`, `PHIENDOICHIEU` → `MAUTHAMCHIEU`, `NHATKYNGUONG`.

Bảng thành viên (`AspNetUsers`, `AspNetRoles`, …) do mẫu Individual User Accounts tạo. `CANHBAO.MaNguoiXacNhan` và `PHIENDOICHIEU.NguoiThucHien` lưu `Id` kiểu chuỗi của user, vì Identity trong bài chủ đề 5 dùng khóa chuỗi.

## 2. Phụ thuộc hàm và vì sao không để một bảng dẹt

Lược đồ dẹt dễ viết lúc đầu:

```text
DO(MaPhong, TenPhong, TenToa, LoaiPhong, MaTB, ThoiDiem,
   NhietDo, DoAm, CO2, TiengOn, TBNhietDoGio)
```

Phụ thuộc hàm nhìn thấy ngay:

```text
MaPhong → TenPhong, TenToa, LoaiPhong
MaTB → MaPhong
(MaTB, ThoiDiem) → NhietDo, DoAm, CO2, TiengOn
```

Nếu khóa là `(MaTB, ThoiDiem)` thì `TenPhong` phụ thuộc bắc cầu vào khóa qua `MaPhong`. `TBNhietDoGio` là thuộc tính tổng hợp, phụ thuộc cả các bộ khác trong cùng giờ. Bảng này ở dạng chuẩn 1 (mỗi ô một giá trị) và vẫn lỗi cập nhật đúng ví dụ đặt hàng trong slide:

- Thêm phòng chưa đo: chưa có `ThoiDiem` nên không có bộ.
- Xóa mẫu cuối của phòng: mất luôn tên phòng.
- Đổi tên phòng: sửa mọi dòng của phòng đó.
- Sửa một mẫu nhiệt độ: `TBNhietDoGio` trên các dòng khác trong giờ trở nên sai.

Tách theo phụ thuộc hàm đầy đủ và bỏ phụ thuộc bắc cầu, đúng bước 2NF → 3NF trong chủ đề 4.4:

```text
TOANHA(MaToa, TenToa, Khu)
LOAIPHONG(MaLoai, MaCode, TenLoai, MoTa)
PHONG(MaPhong, MaToa, MaLoai, MaPhongHienThi, TenPhong, SucChua, SoMay, DienTichM2, DangHoatDong)
THIETBI(MaTB, MaCode, MaPhong, TenTB, ViTriLap, NgayLap, TrangThai, GhiChu)
LOAIDAILUONG(MaDaiLuong, Ten, DonVi, MinHopLe, MaxHopLe, SoLe)
KENHDO(MaKenh, MaTB, MaDaiLuong, SaiSo, DoPhanGiai)
MAUDO(MaMau, MaKenh, ThoiDiem, GiaTri, ChatLuong, Nguon)
```

Mỗi lược đồ có một khóa một thuộc tính hoặc khóa gồm đúng các thuộc tính quyết định hàm, thuộc tính không khóa phụ thuộc đầy đủ và không bắc cầu vào khóa. Đó là dạng chuẩn 3 theo định nghĩa trên slide. Khóa của `MAUDO` ở mức logic là `(MaKenh, ThoiDiem)` vì một kênh tại một thời điểm có một giá trị. `MaMau` là khóa thay thế do SQL Server cấp, duy nhất, để Entity Framework có khóa số. Ràng buộc `UNIQUE (MaKenh, ThoiDiem)` giữ khóa logic.

`TONGHOPGIO` có khóa `(MaPhong, MaDaiLuong, Gio)`. Mọi số thống kê trong dòng phụ thuộc đầy đủ vào cả ba thành phần khóa: đổi giờ hoặc đổi đại lượng là đổi trung bình. Không phụ thuộc bắc cầu. Bảng này đạt 3NF. Nó vẫn là dữ liệu dẫn xuất, nên có ràng buộc riêng ở mục 4: nội dung phải tính lại từ `MAUDO`, không gõ từ form.

`NGUONG` khóa `MaNguong`. Các cột còn lại mô tả một quy tắc. `MaLoaiPhong` và `MaPhong` loại trừ nhau (một quy tắc gắn một loại phòng hoặc một phòng). Đó là ràng buộc liên thuộc tính, không phải phụ thuộc hàm.

## 3. Từ điển dữ liệu

Kiểu SQL Server bám slide SQL: số nguyên, số thập phân, chuỗi Unicode, ngày giờ, bit.

### 3.1. Danh mục

`TOANHA`

| Cột | Kiểu | Ràng buộc |
| --- | --- | --- |
| MaToa | INT IDENTITY | Khóa chính |
| TenToa | NVARCHAR(100) | NOT NULL |
| Khu | NVARCHAR(100) | NULL |

`LOAIPHONG`

| Cột | Kiểu | Ràng buộc |
| --- | --- | --- |
| MaLoai | INT IDENTITY | Khóa chính |
| MaCode | NVARCHAR(20) | NOT NULL, UNIQUE. Giá trị dùng: `PHONGMAY`, `PHONGHOC` |
| TenLoai | NVARCHAR(100) | NOT NULL |
| MoTa | NVARCHAR(300) | NULL |

`LOAIDAILUONG`

| MaDaiLuong | Ten | DonVi | MinHopLe | MaxHopLe | SoLe |
| --- | --- | --- | --- | --- | --- |
| TEMP | Nhiệt độ | °C | -10 | 60 | 1 |
| HUMID | Độ ẩm | % | 0 | 100 | 1 |
| CO2 | CO2 | ppm | 0 | 10000 | 0 |
| NOISE | Tiếng ồn | dB | 0 | 140 | 1 |

`MaDaiLuong` là khóa chính kiểu chuỗi ngắn. Bốn dòng này là miền giá trị dùng chung cho kênh, mẫu, ngưỡng và mẫu tham chiếu.

`PHONG`

| Cột | Kiểu | Ý nghĩa |
| --- | --- | --- |
| MaPhong | INT IDENTITY | Khóa chính |
| MaToa | INT | Khóa ngoại `TOANHA` |
| MaLoai | INT | Khóa ngoại `LOAIPHONG` |
| MaPhongHienThi | NVARCHAR(20) | Mã dán ngoài cửa, UNIQUE, ví dụ `A1.02` |
| TenPhong | NVARCHAR(120) | Tên hiển thị |
| SucChua | INT NULL | CHECK >= 0 |
| SoMay | INT NULL | CHECK >= 0, phòng học có thể để trống |
| DienTichM2 | DECIMAL(6,2) NULL | CHECK > 0 |
| DangHoatDong | BIT | Mặc định 1. Phòng ngưng thì dashboard ẩn, mẫu cũ vẫn còn |

`THIETBI`

| Cột | Kiểu | Ý nghĩa |
| --- | --- | --- |
| MaTB | INT IDENTITY | Khóa chính |
| MaCode | NVARCHAR(40) | UNIQUE, mã in trên vỏ, dùng trong gói đo |
| MaPhong | INT | Khóa ngoại, thiết bị đang lắp ở một phòng |
| TenTB | NVARCHAR(120) | |
| ViTriLap | NVARCHAR(120) | Ví dụ “trên giá giữa phòng”, “gần dàn máy” |
| NgayLap | DATE | |
| TrangThai | NVARCHAR(20) | `HOATDONG`, `BAOTRI`, `NGUNG` |
| GhiChu | NVARCHAR(300) | NULL |

Đổi phòng của thiết bị là sửa `MaPhong`. Mẫu cũ vẫn treo vào kênh, kênh treo vào thiết bị. Báo cáo lịch sử theo phòng tại thời điểm đo cần biết phòng lúc đo. Vì một học phần cơ sở chưa bắt buộc mô hình thời gian, chọn cách đơn giản và ghi rõ giới hạn: **trong phạm vi đồ án, thiết bị không đổi phòng khi đã có mẫu**. Muốn đổi phòng thì ngưng thiết bị cũ, tạo thiết bị mới ở phòng mới. Ràng buộc này nằm ở tầng xử lý (không cho sửa `MaPhong` nếu đã có `MAUDO`), vì SQL CHECK không nhìn được bảng khác một cách gọn trong phần trigger mà bài SQL chưa dạy.

`KENHDO`

| Cột | Kiểu | Ý nghĩa |
| --- | --- | --- |
| MaKenh | INT IDENTITY | Khóa chính |
| MaTB | INT | Khóa ngoại |
| MaDaiLuong | NVARCHAR(10) | Khóa ngoại |
| SaiSo | DECIMAL(10,3) | Sai số tuyệt đối nhà sản xuất, ví dụ 0.5 với nhiệt độ |
| DoPhanGiai | DECIMAL(10,3) NULL | Bước nhảy nhỏ nhất của số đo |

`UNIQUE (MaTB, MaDaiLuong)`: một thiết bị một kênh cho mỗi đại lượng.

### 3.2. Chuỗi đo

`MAUDO`

| Cột | Kiểu | Ý nghĩa |
| --- | --- | --- |
| MaMau | BIGINT IDENTITY | Khóa thay thế |
| MaKenh | INT | Khóa ngoại |
| ThoiDiem | DATETIME2(0) | Giờ đo, chính xác tới giây, giờ Việt Nam khi hiển thị |
| GiaTri | DECIMAL(10,3) | Số đo |
| ChatLuong | NVARCHAR(20) | `HOPLE`, `NGOAILE`, `NGOAIMIEN`, `LOI_CAMBIEN` |
| Nguon | NVARCHAR(20) | `THIETBI`, `FILE`, `GIALAP` |

`UNIQUE (MaKenh, ThoiDiem)`.

Chỉ mục cụm đề xuất: `(MaKenh, ThoiDiem)` kèm `MaMau` là khóa chính không cụm, hoặc để khóa chính cụm trên `MaMau` và thêm chỉ mục không cụm `(MaKenh, ThoiDiem) INCLUDE (GiaTri, ChatLuong)`. Cách thứ hai khớp `IDENTITY` và vẫn phục vụ biểu đồ “một kênh, một khoảng thời gian”. Chọn cách thứ hai cho dễ với Entity Framework.

`ChatLuong` do service gán trước khi `INSERT`:

| Cờ | Điều kiện |
| --- | --- |
| NGOAIMIEN | Ngoài `MinHopLe`–`MaxHopLe` của đại lượng |
| LOI_CAMBIEN | Gói báo lỗi cảm biến, hoặc giá trị không phải số |
| NGOAILE | Trong miền, nhưng \|z\| > 3 so với các mẫu hợp lệ của cùng kênh trong 60 phút trước, và cửa sổ đó có ít nhất 30 mẫu |
| HOPLE | Các trường hợp còn lại |

Quy tắc \|z\| > 3 lấy từ phần phân phối chuẩn và quy tắc thực nghiệm (INS335 chương 6). Cửa sổ dưới 30 mẫu thì chưa gán `NGOAILE` theo z, vì bài ước lượng nói mẫu lớn khi n > 30. Mẫu `NGOAIMIEN` và `LOI_CAMBIEN` không đưa vào tổng hợp và không đưa vào cửa sổ cảnh báo. Mẫu `NGOAILE` vẫn lưu để giải thích đỉnh bất thường; tổng hợp mặc định bỏ chúng. Cảnh báo cũng bỏ chúng, để một xung 1 giây không làm nóng giả.

### 3.3. Ngưỡng và cảnh báo

`NGUONG`

| Cột | Kiểu | Ý nghĩa |
| --- | --- | --- |
| MaNguong | INT IDENTITY | Khóa chính |
| MaLoaiPhong | INT NULL | Khóa ngoại, ngưỡng chung của loại phòng |
| MaPhong | INT NULL | Khóa ngoại, ngưỡng riêng một phòng |
| MaDaiLuong | NVARCHAR(10) | |
| Muc | NVARCHAR(20) | `CANH_BAO` hoặc `NGUY_HIEM` |
| Kieu | NVARCHAR(20) | `TREN`, `DUOI`, `NGOAI_KHOANG` |
| GiaTri | DECIMAL(10,3) | Mốc. Với `NGOAI_KHOANG` đây là cận dưới của vùng an toàn |
| GiaTri2 | DECIMAL(10,3) NULL | Cận trên vùng an toàn, bắt buộc khi `NGOAI_KHOANG` |
| SoPhutDuyTri | INT | Số phút điều kiện phải đứng trước khi mở cảnh báo. Mặc định 5 |
| BienDoTroLai | DECIMAL(10,3) | Độ trễ để đóng. Nhiệt độ mở ở 30 thì đóng khi xuống dưới 30 trừ biên độ |
| HieuLucTu | DATETIME2(0) | |
| HieuLucDen | DATETIME2(0) NULL | NULL nghĩa là còn hiệu lực |
| DangDung | BIT | Ngắt nhanh, không xóa lịch sử |

CHECK:

```text
(MaLoaiPhong IS NOT NULL AND MaPhong IS NULL)
OR (MaLoaiPhong IS NULL AND MaPhong IS NOT NULL)

Kieu <> 'NGOAI_KHOANG' OR (GiaTri2 IS NOT NULL AND GiaTri2 > GiaTri)

HieuLucDen IS NULL OR HieuLucDen > HieuLucTu

SoPhutDuyTri >= 1 AND BienDoTroLai >= 0

Muc IN ('CANH_BAO', 'NGUY_HIEM')
Kieu IN ('TREN', 'DUOI', 'NGOAI_KHOANG')
```

Hai ngưỡng cùng đối tượng (cùng phòng hoặc cùng loại), cùng đại lượng, cùng mức, cùng đang dùng, không được chồng khoảng `[HieuLucTu, HieuLucDen)`. Đây là ràng buộc liên bộ. Bài giảng nói một phần RBTV cài trong HQT, phần còn lại cài ở chương trình. Phần chồng khoảng cài trong service vì cần so nhiều bộ. Bảng tầm ảnh hưởng:

| RBTV | Thêm | Sửa | Xóa |
| --- | --- | --- | --- |
| Miền và CHECK một dòng | + | + | |
| Khóa ngoại tới phòng, loại phòng, đại lượng | + | + | + ở bảng cha |
| Không chồng thời gian hiệu lực | + | + | |
| UNIQUE mẫu | + | + | |

Dấu `+` theo slide: phép đó có thể làm vi phạm.

Khi đánh giá, service lấy ngưỡng của đúng phòng nếu có; không có thì lấy ngưỡng của loại phòng. Ngưỡng `NGUY_HIEM` và `CANH_BAO` chạy độc lập. Phòng đang `NGUY_HIEM` thì dòng `CANH_BAO` cùng đại lượng vẫn có thể mở; giao diện chỉ tô màu theo mức cao hơn.

`CANHBAO`

| Cột | Kiểu | Ý nghĩa |
| --- | --- | --- |
| MaCB | BIGINT IDENTITY | |
| MaPhong | INT | |
| MaNguong | INT | Bản ngưỡng đã dùng lúc mở |
| MaDaiLuong | NVARCHAR(10) | |
| Muc | NVARCHAR(20) | Sao chép lúc mở, để đổi ngưỡng sau không viết lại lịch sử |
| BatDau | DATETIME2(0) | Mẫu đầu tiên của cửa sổ đã đủ điều kiện |
| KetThuc | DATETIME2(0) NULL | NULL khi còn mở |
| GiaTriKichHoat | DECIMAL(10,3) | Giá trị tại `BatDau` |
| GiaTriDinh | DECIMAL(10,3) | Đỉnh trong thời gian mở (cao nhất với `TREN`, thấp nhất với `DUOI`) |
| TrangThai | NVARCHAR(20) | `DANG_MO`, `DA_XAC_NHAN`, `DA_DONG` |
| MaNguoiXacNhan | NVARCHAR(128) NULL | |
| ThoiDiemXacNhan | DATETIME2(0) NULL | |
| GhiChu | NVARCHAR(300) NULL | |

CHECK `KetThuc IS NULL OR KetThuc >= BatDau`.

Một phòng, một ngưỡng, chỉ một cảnh báo `DANG_MO` hoặc `DA_XAC_NHAN` (chưa đóng). Cài bằng chỉ mục lọc:

```sql
CREATE UNIQUE INDEX UX_CANHBAO_DANG_MO
ON CANHBAO(MaPhong, MaNguong)
WHERE TrangThai IN (N'DANG_MO', N'DA_XAC_NHAN');
```

`NHATKYNGUONG` lưu mỗi lần thêm/sửa/ngắt ngưỡng: `MaNguong`, `HanhDong`, `NoiDungCu`, `NoiDungMoi`, `MaNguoi`, `ThoiDiem`. Phục vụ phần phản biện CLO4: ai đổi mốc nhiệt độ và đổi lúc nào.

### 3.4. Tổng hợp theo lô

`TONGHOPGIO` — khóa `(MaPhong, MaDaiLuong, Gio)`. `Gio` là mốc đầu giờ, ví dụ `2026-12-14 13:00:00`.

| Cột | Ý nghĩa |
| --- | --- |
| SoMau | Mọi mẫu trong giờ, kể cả ngoại lệ |
| SoMauHopLe | Mẫu `HOPLE` |
| Tong | Tổng giá trị mẫu hợp lệ |
| TongBinhPhuong | Tổng bình phương, để tính lại độ lệch chuẩn |
| TrungBinh | `Tong / SoMauHopLe`, NULL nếu `SoMauHopLe = 0` |
| TrungVi | Trung vị mẫu hợp lệ. Trung bình nhảy theo ngoại lệ; trung vị là số chịu nhiễu hơn (chương 3) |
| Min, Max | Trên mẫu hợp lệ |
| DoLechChuan | Độ lệch chuẩn mẫu `s` với mẫu số `n - 1` khi `n >= 2` |

`TONGHOPNGAY` cùng các cột, khóa `(MaPhong, MaDaiLuong, Ngay)` với `Ngay` kiểu `DATE`. Ngày tính từ mẫu hợp lệ của ngày đó, không cộng trung bình các giờ (trung bình của trung bình sai nếu các giờ có số mẫu khác nhau). Bài trung bình có trọng số chỉ dùng khi cố ý gộp các giờ: trọng số là `SoMauHopLe`.

Công thức độ lệch chuẩn mẫu, ghi trong báo cáo để hội đồng thấy nguồn số:

```text
s = sqrt( (TongBinhPhuong - Tong^2 / n) / (n - 1) )   với n = SoMauHopLe >= 2
```

### 3.5. Đối chiếu

`PHIENDOICHIEU`: `MaPhien`, `MaPhong`, `MaTB` (máy của hệ thống), `TenThietBiThamChieu`, `BatDau`, `KetThuc`, `NguoiThucHien`, `GhiChu`. CHECK `KetThuc > BatDau`.

`MAUTHAMCHIEU`: khóa `(MaPhien, MaDaiLuong, ThoiDiem)`, cột `GiaTri`. Đây là số của máy chuẩn, không trộn vào `MAUDO`.

Ghép để tính sai số làm ở truy vấn: cùng phiên, cùng đại lượng, mẫu hệ thống và mẫu tham chiếu lệch nhau không quá 60 giây. Chi tiết thống kê nằm ở file 05.

## 4. Ràng buộc toàn vẹn cần phát biểu khi bảo vệ

Viết bằng lời, đúng yêu cầu “nội dung RBTV có thể phát biểu bằng ngôn ngữ tự nhiên” trên slide.

| Mã | Nội dung | Bối cảnh | Chỗ cài |
| --- | --- | --- | --- |
| R1 | Nhiệt độ lưu trữ nằm trong [-10, 60] °C; độ ẩm [0, 100]; CO2 [0, 10000] ppm; tiếng ồn [0, 140] dB | `LOAIDAILUONG`, `MAUDO` | Service gán cờ, vẫn lưu để truy vết. CHECK trên `LOAIDAILUONG.MinHopLe < MaxHopLe` |
| R2 | Một thiết bị chỉ một kênh cho một đại lượng | `KENHDO` | UNIQUE |
| R3 | Một kênh tại một thời điểm một giá trị | `MAUDO` | UNIQUE |
| R4 | Ngưỡng gắn đúng một trong hai: loại phòng hoặc phòng | `NGUONG` | CHECK |
| R5 | Khoảng hiệu lực ngưỡng không chồng trên cùng đối tượng, đại lượng và mức | `NGUONG` | Service |
| R6 | Cảnh báo đóng không sớm hơn lúc mở; mỗi ngưỡng mỗi phòng chỉ một cảnh báo chưa đóng | `CANHBAO` | CHECK và chỉ mục lọc |
| R7 | `TONGHOPGIO` của một giờ bằng COUNT/AVG/MIN/MAX các mẫu `HOPLE` của các kênh thuộc phòng trong giờ đó | `TONGHOPGIO`, `MAUDO`, `KENHDO`, `THIETBI` | Thủ tục tổng hợp, chạy lại được |
| R8 | Phiên đối chiếu có lúc kết thúc sau lúc bắt đầu | `PHIENDOICHIEU` | CHECK |
| R9 | Xóa phòng đang có thiết bị hoặc mẫu thì bị chặn | các bảng con | Khóa ngoại `ON DELETE NO ACTION` |

R1 cố ý không dùng CHECK cứng trên `MAUDO.GiaTri` theo từng đại lượng, vì một CHECK không phân biệt nhiệt độ với CO2 nếu không nối bảng. Mẫu ngoài miền vẫn là dữ liệu thật của cảm biến hỏng. Cờ `ChatLuong` tách “đã nhận” khỏi “được đưa vào báo cáo”.

## 5. Script tạo bảng

Chạy trên SQL Server. Annotation `[Table]` bên C# dùng đúng các tên này, tránh quy ước số nhiều tự động của Entity Framework (`Phongs`).

```sql
CREATE DATABASE GiamSatMoiTruong;
GO
USE GiamSatMoiTruong;
GO

CREATE TABLE TOANHA (
    MaToa  INT IDENTITY(1,1) PRIMARY KEY,
    TenToa NVARCHAR(100) NOT NULL,
    Khu    NVARCHAR(100) NULL
);

CREATE TABLE LOAIPHONG (
    MaLoai  INT IDENTITY(1,1) PRIMARY KEY,
    MaCode  NVARCHAR(20)  NOT NULL CONSTRAINT UQ_LOAIPHONG_CODE UNIQUE,
    TenLoai NVARCHAR(100) NOT NULL,
    MoTa    NVARCHAR(300) NULL
);

CREATE TABLE LOAIDAILUONG (
    MaDaiLuong NVARCHAR(10)  NOT NULL PRIMARY KEY,
    Ten        NVARCHAR(50)  NOT NULL,
    DonVi      NVARCHAR(20)  NOT NULL,
    MinHopLe   DECIMAL(10,3) NOT NULL,
    MaxHopLe   DECIMAL(10,3) NOT NULL,
    SoLe       INT           NOT NULL,
    CONSTRAINT CK_LOAIDAILUONG_MIEN CHECK (MinHopLe < MaxHopLe)
);

CREATE TABLE PHONG (
    MaPhong          INT IDENTITY(1,1) PRIMARY KEY,
    MaToa            INT            NOT NULL REFERENCES TOANHA(MaToa),
    MaLoai           INT            NOT NULL REFERENCES LOAIPHONG(MaLoai),
    MaPhongHienThi   NVARCHAR(20)   NOT NULL CONSTRAINT UQ_PHONG_MA UNIQUE,
    TenPhong         NVARCHAR(120)  NOT NULL,
    SucChua          INT            NULL,
    SoMay            INT            NULL,
    DienTichM2       DECIMAL(6,2)   NULL,
    DangHoatDong     BIT            NOT NULL CONSTRAINT DF_PHONG_ON DEFAULT (1),
    CONSTRAINT CK_PHONG_SUCCHUA CHECK (SucChua IS NULL OR SucChua >= 0),
    CONSTRAINT CK_PHONG_SOMAY   CHECK (SoMay IS NULL OR SoMay >= 0),
    CONSTRAINT CK_PHONG_DT      CHECK (DienTichM2 IS NULL OR DienTichM2 > 0)
);

CREATE TABLE THIETBI (
    MaTB       INT IDENTITY(1,1) PRIMARY KEY,
    MaCode     NVARCHAR(40)  NOT NULL CONSTRAINT UQ_THIETBI_CODE UNIQUE,
    MaPhong    INT           NOT NULL REFERENCES PHONG(MaPhong),
    TenTB      NVARCHAR(120) NOT NULL,
    ViTriLap   NVARCHAR(120) NULL,
    NgayLap    DATE          NOT NULL,
    TrangThai  NVARCHAR(20)  NOT NULL,
    GhiChu     NVARCHAR(300) NULL,
    CONSTRAINT CK_THIETBI_TT CHECK (TrangThai IN (N'HOATDONG', N'BAOTRI', N'NGUNG'))
);

CREATE TABLE KENHDO (
    MaKenh      INT IDENTITY(1,1) PRIMARY KEY,
    MaTB        INT            NOT NULL REFERENCES THIETBI(MaTB),
    MaDaiLuong  NVARCHAR(10)   NOT NULL REFERENCES LOAIDAILUONG(MaDaiLuong),
    SaiSo       DECIMAL(10,3)  NOT NULL,
    DoPhanGiai  DECIMAL(10,3)  NULL,
    CONSTRAINT UQ_KENHDO UNIQUE (MaTB, MaDaiLuong),
    CONSTRAINT CK_KENHDO_SAISO CHECK (SaiSo >= 0)
);

CREATE TABLE MAUDO (
    MaMau      BIGINT IDENTITY(1,1) PRIMARY KEY,
    MaKenh     INT            NOT NULL REFERENCES KENHDO(MaKenh),
    ThoiDiem   DATETIME2(0)   NOT NULL,
    GiaTri     DECIMAL(10,3)  NOT NULL,
    ChatLuong  NVARCHAR(20)   NOT NULL,
    Nguon      NVARCHAR(20)   NOT NULL,
    CONSTRAINT UQ_MAUDO UNIQUE (MaKenh, ThoiDiem),
    CONSTRAINT CK_MAUDO_CL CHECK (ChatLuong IN (N'HOPLE', N'NGOAILE', N'NGOAIMIEN', N'LOI_CAMBIEN')),
    CONSTRAINT CK_MAUDO_NGUON CHECK (Nguon IN (N'THIETBI', N'FILE', N'GIALAP'))
);

CREATE INDEX IX_MAUDO_KENH_GIO ON MAUDO(MaKenh, ThoiDiem) INCLUDE (GiaTri, ChatLuong);

CREATE TABLE NGUONG (
    MaNguong      INT IDENTITY(1,1) PRIMARY KEY,
    MaLoaiPhong   INT            NULL REFERENCES LOAIPHONG(MaLoai),
    MaPhong       INT            NULL REFERENCES PHONG(MaPhong),
    MaDaiLuong    NVARCHAR(10)   NOT NULL REFERENCES LOAIDAILUONG(MaDaiLuong),
    Muc           NVARCHAR(20)   NOT NULL,
    Kieu          NVARCHAR(20)   NOT NULL,
    GiaTri        DECIMAL(10,3)  NOT NULL,
    GiaTri2       DECIMAL(10,3)  NULL,
    SoPhutDuyTri  INT            NOT NULL CONSTRAINT DF_NGUONG_PHUT DEFAULT (5),
    BienDoTroLai  DECIMAL(10,3)  NOT NULL CONSTRAINT DF_NGUONG_TRE DEFAULT (0),
    HieuLucTu     DATETIME2(0)   NOT NULL,
    HieuLucDen    DATETIME2(0)   NULL,
    DangDung      BIT            NOT NULL CONSTRAINT DF_NGUONG_ON DEFAULT (1),
    CONSTRAINT CK_NGUONG_DOI_TUONG CHECK (
        (MaLoaiPhong IS NOT NULL AND MaPhong IS NULL) OR
        (MaLoaiPhong IS NULL AND MaPhong IS NOT NULL)
    ),
    CONSTRAINT CK_NGUONG_KIEU CHECK (Kieu IN (N'TREN', N'DUOI', N'NGOAI_KHOANG')),
    CONSTRAINT CK_NGUONG_MUC CHECK (Muc IN (N'CANH_BAO', N'NGUY_HIEM')),
    CONSTRAINT CK_NGUONG_KHOANG CHECK (
        Kieu <> N'NGOAI_KHOANG' OR (GiaTri2 IS NOT NULL AND GiaTri2 > GiaTri)
    ),
    CONSTRAINT CK_NGUONG_HIEU_LUC CHECK (HieuLucDen IS NULL OR HieuLucDen > HieuLucTu),
    CONSTRAINT CK_NGUONG_DUY_TRI CHECK (SoPhutDuyTri >= 1 AND BienDoTroLai >= 0)
);

CREATE TABLE CANHBAO (
    MaCB             BIGINT IDENTITY(1,1) PRIMARY KEY,
    MaPhong          INT            NOT NULL REFERENCES PHONG(MaPhong),
    MaNguong         INT            NOT NULL REFERENCES NGUONG(MaNguong),
    MaDaiLuong       NVARCHAR(10)   NOT NULL REFERENCES LOAIDAILUONG(MaDaiLuong),
    Muc              NVARCHAR(20)   NOT NULL,
    BatDau           DATETIME2(0)   NOT NULL,
    KetThuc          DATETIME2(0)   NULL,
    GiaTriKichHoat   DECIMAL(10,3)  NOT NULL,
    GiaTriDinh       DECIMAL(10,3)  NOT NULL,
    TrangThai        NVARCHAR(20)   NOT NULL,
    MaNguoiXacNhan   NVARCHAR(128)  NULL,
    ThoiDiemXacNhan  DATETIME2(0)   NULL,
    GhiChu           NVARCHAR(300)  NULL,
    CONSTRAINT CK_CANHBAO_TG CHECK (KetThuc IS NULL OR KetThuc >= BatDau),
    CONSTRAINT CK_CANHBAO_TT CHECK (TrangThai IN (N'DANG_MO', N'DA_XAC_NHAN', N'DA_DONG'))
);

CREATE UNIQUE INDEX UX_CANHBAO_DANG_MO
ON CANHBAO(MaPhong, MaNguong)
WHERE TrangThai IN (N'DANG_MO', N'DA_XAC_NHAN');

CREATE TABLE TONGHOPGIO (
    MaPhong         INT            NOT NULL REFERENCES PHONG(MaPhong),
    MaDaiLuong      NVARCHAR(10)   NOT NULL REFERENCES LOAIDAILUONG(MaDaiLuong),
    Gio             DATETIME2(0)   NOT NULL,
    SoMau           INT            NOT NULL,
    SoMauHopLe      INT            NOT NULL,
    Tong            DECIMAL(18,3)  NOT NULL,
    TongBinhPhuong  DECIMAL(18,3)  NOT NULL,
    TrungBinh       DECIMAL(10,3)  NULL,
    TrungVi         DECIMAL(10,3)  NULL,
    Min             DECIMAL(10,3)  NULL,
    Max             DECIMAL(10,3)  NULL,
    DoLechChuan     DECIMAL(10,3)  NULL,
    CONSTRAINT PK_TONGHOPGIO PRIMARY KEY (MaPhong, MaDaiLuong, Gio),
    CONSTRAINT CK_TONGHOPGIO_GIO CHECK (DATEPART(MINUTE, Gio) = 0 AND DATEPART(SECOND, Gio) = 0),
    CONSTRAINT CK_TONGHOPGIO_N CHECK (SoMau >= SoMauHopLe AND SoMauHopLe >= 0)
);

CREATE TABLE TONGHOPNGAY (
    MaPhong         INT            NOT NULL REFERENCES PHONG(MaPhong),
    MaDaiLuong      NVARCHAR(10)   NOT NULL REFERENCES LOAIDAILUONG(MaDaiLuong),
    Ngay            DATE           NOT NULL,
    SoMau           INT            NOT NULL,
    SoMauHopLe      INT            NOT NULL,
    Tong            DECIMAL(18,3)  NOT NULL,
    TongBinhPhuong  DECIMAL(18,3)  NOT NULL,
    TrungBinh       DECIMAL(10,3)  NULL,
    TrungVi         DECIMAL(10,3)  NULL,
    Min             DECIMAL(10,3)  NULL,
    Max             DECIMAL(10,3)  NULL,
    DoLechChuan     DECIMAL(10,3)  NULL,
    CONSTRAINT PK_TONGHOPNGAY PRIMARY KEY (MaPhong, MaDaiLuong, Ngay),
    CONSTRAINT CK_TONGHOPNGAY_N CHECK (SoMau >= SoMauHopLe AND SoMauHopLe >= 0)
);

CREATE TABLE PHIENDOICHIEU (
    MaPhien               INT IDENTITY(1,1) PRIMARY KEY,
    MaPhong               INT            NOT NULL REFERENCES PHONG(MaPhong),
    MaTB                  INT            NOT NULL REFERENCES THIETBI(MaTB),
    TenThietBiThamChieu   NVARCHAR(120)  NOT NULL,
    BatDau                DATETIME2(0)   NOT NULL,
    KetThuc               DATETIME2(0)   NOT NULL,
    NguoiThucHien         NVARCHAR(128)  NOT NULL,
    GhiChu                NVARCHAR(400)  NULL,
    CONSTRAINT CK_PHIEN_TG CHECK (KetThuc > BatDau)
);

CREATE TABLE MAUTHAMCHIEU (
    MaPhien     INT            NOT NULL REFERENCES PHIENDOICHIEU(MaPhien),
    MaDaiLuong  NVARCHAR(10)   NOT NULL REFERENCES LOAIDAILUONG(MaDaiLuong),
    ThoiDiem    DATETIME2(0)   NOT NULL,
    GiaTri      DECIMAL(10,3)  NOT NULL,
    CONSTRAINT PK_MAUTHAMCHIEU PRIMARY KEY (MaPhien, MaDaiLuong, ThoiDiem)
);

CREATE TABLE NHATKYNGUONG (
    MaNK        INT IDENTITY(1,1) PRIMARY KEY,
    MaNguong    INT            NOT NULL REFERENCES NGUONG(MaNguong),
    HanhDong    NVARCHAR(20)   NOT NULL,
    NoiDungCu   NVARCHAR(500)  NULL,
    NoiDungMoi  NVARCHAR(500)  NULL,
    MaNguoi     NVARCHAR(128)  NOT NULL,
    ThoiDiem    DATETIME2(0)   NOT NULL
);
```

## 6. Ngưỡng khởi tạo để chạy demo

Các mốc dưới đây là **giá trị làm việc ban đầu** để có cảnh báo trên dashboard. Báo cáo CLO4 phải nói chúng chưa phải tiêu chuẩn phòng máy của trường cho đến khi có số đối chiếu. Sai số kênh giả định lúc seed: nhiệt độ 0,5 °C, độ ẩm 3 điểm phần trăm, CO2 50 ppm, tiếng ồn 2 dB.

Cách đọc cột: `TREN 30` nghĩa là vi phạm khi giá trị lớn hơn 30. Service còn cộng sai số kênh trước khi quyết định (file 03), nên với sai số 0,5 °C thì nhiệt độ phải vượt 30,5 °C mới tính là một phút vi phạm.

| Đối tượng | Đại lượng | Mức | Kiểu | Mốc | Duy trì | Trở lại |
| --- | --- | --- | --- | --- | --- | --- |
| Phòng máy | TEMP | CANH_BAO | TREN | 30 | 5 phút | 1,0 |
| Phòng máy | TEMP | NGUY_HIEM | TREN | 35 | 3 phút | 1,0 |
| Phòng học | TEMP | CANH_BAO | TREN | 32 | 5 phút | 1,0 |
| Phòng học | TEMP | NGUY_HIEM | TREN | 36 | 3 phút | 1,0 |
| Cả hai loại | HUMID | CANH_BAO | NGOAI_KHOANG | 40 và 70 | 10 phút | 2 |
| Cả hai loại | HUMID | NGUY_HIEM | NGOAI_KHOANG | 30 và 80 | 10 phút | 2 |
| Cả hai loại | CO2 | CANH_BAO | TREN | 1000 ppm | 10 phút | 50 |
| Cả hai loại | CO2 | NGUY_HIEM | TREN | 1500 ppm | 5 phút | 50 |
| Phòng máy | NOISE | CANH_BAO | TREN | 70 dB | 5 phút | 3 |
| Phòng học | NOISE | CANH_BAO | TREN | 75 dB | 5 phút | 3 |

Phòng máy có mốc nhiệt thấp hơn phòng học vì CLO1 nhấn “phòng máy quá nóng”. CO2 1000 ppm lấy làm mốc thông gió cần xem lại, không lấy làm kết luận y tế. Tiếng ồn trong giờ học cao hơn phòng máy vì hoạt động nói chuyện; nếu trường đo lúc trống phòng thì hạ mốc này trên đúng phòng đó bằng một dòng `NGUONG` có `MaPhong`.

`HieuLucTu` của seed là ngày đầu demo. `HieuLucDen` để NULL.

## 7. Câu SQL sẽ dùng ở backend và khi bảo vệ

Đại số quan hệ tương ứng ghi cạnh câu, vì slide 3.3 yêu cầu đọc được phép chọn, chiếu, kết tự nhiên và gom nhóm.

Mẫu hợp lệ của một phòng trong một giờ (chọn + kết + chiếu):

```sql
SELECT k.MaDaiLuong, m.ThoiDiem, m.GiaTri
FROM MAUDO m
JOIN KENHDO k ON k.MaKenh = m.MaKenh
JOIN THIETBI t ON t.MaTB = k.MaTB
WHERE t.MaPhong = @MaPhong
  AND m.ChatLuong = N'HOPLE'
  AND m.ThoiDiem >= @Gio
  AND m.ThoiDiem < DATEADD(HOUR, 1, @Gio);
```

Tổng hợp một giờ, đúng `GROUP BY` / hàm tập hợp trên slide SQL. Trung vị không có hàm sẵn trong phần bài đã học; tính ở C# sau khi đã lấy danh sách giá trị hợp lệ, rồi `UPDATE` cột `TrungVi`.

```sql
SELECT t.MaPhong,
       k.MaDaiLuong,
       COUNT(*) AS SoMauHopLe,
       SUM(m.GiaTri) AS Tong,
       SUM(m.GiaTri * m.GiaTri) AS TongBinhPhuong,
       AVG(m.GiaTri) AS TrungBinh,
       MIN(m.GiaTri) AS MinGiaTri,
       MAX(m.GiaTri) AS MaxGiaTri
FROM MAUDO m
JOIN KENHDO k ON k.MaKenh = m.MaKenh
JOIN THIETBI t ON t.MaTB = k.MaTB
WHERE m.ChatLuong = N'HOPLE'
  AND m.ThoiDiem >= @Gio
  AND m.ThoiDiem < DATEADD(HOUR, 1, @Gio)
GROUP BY t.MaPhong, k.MaDaiLuong;
```

Nếu một phòng có hai thiết bị cùng đo nhiệt độ, `GROUP BY MaPhong, MaDaiLuong` gộp cả hai kênh. Đó là số của **phòng**, đúng đầu ra CLO2. Muốn xem từng máy, nhóm thêm `t.MaTB` trên một câu riêng của màn hình thiết bị, không ghi đè bảng tổng hợp theo phòng.

Báo cáo ngày của những phòng có ít nhất một giờ nhiệt độ trung bình trên 30 (HAVING sau khi đã có bảng tổng hợp):

```sql
SELECT p.MaPhongHienThi, p.TenPhong,
       AVG(g.TrungBinh) AS TbCacGio,
       MAX(g.Max) AS DinhNgay
FROM TONGHOPGIO g
JOIN PHONG p ON p.MaPhong = g.MaPhong
WHERE g.MaDaiLuong = N'TEMP'
  AND g.Gio >= @Ngay
  AND g.Gio < DATEADD(DAY, 1, @Ngay)
  AND g.SoMauHopLe > 0
GROUP BY p.MaPhongHienThi, p.TenPhong
HAVING MAX(g.Max) >= 30
ORDER BY DinhNgay DESC;
```

`AVG(g.TrungBinh)` ở câu này chỉ để xếp nhanh trên giao diện. Số chính thức của ngày lấy từ `TONGHOPNGAY`, nơi trung bình được tính từ tổng mẫu.

Mẫu mới nhất mỗi đại lượng của một phòng (truy vấn lồng tương quan, đúng mục SQL “truy vấn con tham chiếu bảng cha”):

```sql
SELECT k.MaDaiLuong, m.ThoiDiem, m.GiaTri, m.ChatLuong
FROM KENHDO k
JOIN THIETBI t ON t.MaTB = k.MaTB
JOIN MAUDO m ON m.MaKenh = k.MaKenh
WHERE t.MaPhong = @MaPhong
  AND m.ThoiDiem = (
      SELECT MAX(m2.ThoiDiem)
      FROM MAUDO m2
      WHERE m2.MaKenh = k.MaKenh
  );
```

Ghép đối chiếu trong dung sai 60 giây:

```sql
SELECT c.MaDaiLuong,
       c.ThoiDiem AS LucMayChuan,
       c.GiaTri AS GiaTriChuan,
       m.ThoiDiem AS LucHeThong,
       m.GiaTri AS GiaTriHeThong,
       m.GiaTri - c.GiaTri AS SaiSo
FROM MAUTHAMCHIEU c
JOIN PHIENDOICHIEU p ON p.MaPhien = c.MaPhien
JOIN THIETBI t ON t.MaTB = p.MaTB
JOIN KENHDO k ON k.MaTB = t.MaTB AND k.MaDaiLuong = c.MaDaiLuong
JOIN MAUDO m ON m.MaKenh = k.MaKenh
            AND m.ChatLuong = N'HOPLE'
            AND ABS(DATEDIFF(SECOND, m.ThoiDiem, c.ThoiDiem)) <= 60
WHERE c.MaPhien = @MaPhien;
```

Nếu một mốc tham chiếu khớp hai mẫu hệ thống, giữ mẫu có `ABS(DATEDIFF)` nhỏ nhất. Bước lọc đó làm trong C# sau khi đọc kết quả, vì `APPLY` không nằm trong phần SQL của slide.

Xóa dữ liệu: không `DELETE MAUDO` khi người dùng “xóa báo cáo”. Tổng hợp chạy lại bằng `DELETE` đúng giờ trên `TONGHOPGIO` rồi chèn lại. Mẫu thô chỉ xóa khi hết hạn lưu trữ, và việc đó là một lô có chủ đích (ví dụ giữ thô 180 ngày, giữ tổng hợp và cảnh báo lâu hơn). CLO3 yêu cầu còn dữ liệu cũ, nên bản demo không cài job xóa.

## 8. Khung nhìn cho màn hình

Khung nhìn là “đa khung nhìn” trong tính chất CSDL ở chủ đề 1: người xem dashboard không cần thấy khóa kênh.

```sql
CREATE VIEW vw_PhongDangHoatDong AS
SELECT p.MaPhong, p.MaPhongHienThi, p.TenPhong, lp.MaCode AS MaLoai,
       lp.TenLoai, tn.TenToa,
       (SELECT COUNT(*) FROM CANHBAO c
         WHERE c.MaPhong = p.MaPhong AND c.TrangThai <> N'DA_DONG') AS SoCanhBaoMo
FROM PHONG p
JOIN LOAIPHONG lp ON lp.MaLoai = p.MaLoai
JOIN TOANHA tn ON tn.MaToa = p.MaToa
WHERE p.DangHoatDong = 1;
```

## 9. Việc của bước database trước khi viết MVC

1. Chạy script mục 5.
2. `INSERT` bốn đại lượng, hai loại phòng, một tòa, ít nhất một phòng máy và một phòng học, mỗi phòng một thiết bị và bốn kênh, kèm sai số.
3. `INSERT` ngưỡng mục 6.
4. Chạy thử ba câu mục 7 trên dữ liệu ít (vài chục dòng nhập tay) và đối chiếu `AVG` bằng máy tính.
5. Ghi lại ảnh kết quả câu `GROUP BY` để lát nữa so với màn báo cáo.

Sau bước này mới sang file 03. Entity Framework ánh xạ đúng bảng đã tạo (`[Table]`, `[Key]`, `[ForeignKey]`), không để EF tự tạo một lược đồ khác.
