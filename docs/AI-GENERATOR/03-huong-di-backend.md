# Hướng đi backend

Backend là một project ASP.NET MVC trên Visual Studio, kết nối SQL Server `GiamSatMoiTruong`. Bài giảng quyết định hình dạng project: thư mục `Controllers`, `Models`, `Views`, `Global.asax`, `App_Start\RouteConfig.cs`, xác thực Individual User Accounts (SOT355). Xử lý nghiệp vụ đặt trong thư mục `Services` để đúng tầng xử lý của INS360 và để action của controller chỉ còn nhận request rồi gọi lớp.

Ngôn ngữ: C#. Đóng gói, kế thừa một lớp, `virtual`/`override` theo SOT331.

## 1. Cây thư mục

```text
GiamSatMoiTruong/
  App_Start/RouteConfig.cs
  Controllers/
    HomeController.cs
    PhongController.cs
    ThietBiController.cs
    NguongController.cs
    MauDoController.cs
    CanhBaoController.cs
    BaoCaoController.cs
    DoiChieuController.cs
    AccountController.cs          -- sinh bởi template Identity
  Models/
    Entities/                     -- ánh xạ bảng
    ViewModels/                   -- dữ liệu đưa ra view
  Services/
    ChatLuongMauService.cs
    ThuThapService.cs
    CanhBaoService.cs
    TongHopService.cs
    DocCsvService.cs
    QuyTac/
      QuyTacNguong.cs             -- lớp trừu tượng
      TrenNguong.cs
      DuoiNguong.cs
      NgoaiKhoang.cs
  Data/AppDbContext.cs
  Views/...
  Content/Site.css
  Scripts/dashboard.js
  App_Data/csv/                   -- file CSV nhập vào
```

`AppDbContext` kế thừa `IdentityDbContext` để vừa có bảng đo vừa có bảng user của chủ đề 5. Chuỗi kết nối tên `DefaultConnection` trong `Web.config`.

Quy ước ánh xạ, đúng annotation trên slide Models:

```csharp
[Table("PHONG")]
public class Phong
{
    [Key]
    public int MaPhong { get; set; }

    [Required]
    [StringLength(20)]
    [Display(Name = "Mã phòng")]
    public string MaPhongHienThi { get; set; }

    [Required]
    [StringLength(120)]
    public string TenPhong { get; set; }

    public int MaToa { get; set; }
    public int MaLoai { get; set; }

    [Range(0, 500)]
    public int? SucChua { get; set; }

    [ForeignKey("MaToa")]
    public virtual ToaNha ToaNha { get; set; }

    [ForeignKey("MaLoai")]
    public virtual LoaiPhong LoaiPhong { get; set; }
}
```

Mỗi thực thể một lớp, thuộc tính trùng cột ở file 02. `DbSet` đặt trong context:

```csharp
public DbSet<Phong> Phongs { get; set; }
public DbSet<ThietBi> ThietBis { get; set; }
public DbSet<KenhDo> KenhDos { get; set; }
public DbSet<MauDo> MauDos { get; set; }
public DbSet<Nguong> Nguongs { get; set; }
public DbSet<CanhBao> CanhBaos { get; set; }
public DbSet<TongHopGio> TongHopGios { get; set; }
public DbSet<TongHopNgay> TongHopNgays { get; set; }
public DbSet<PhienDoiChieu> PhienDoiChieus { get; set; }
public DbSet<MauThamChieu> MauThamChieus { get; set; }
public DbSet<NhatKyNguong> NhatKyNguongs { get; set; }
```

`[Table("PHONG")]` giữ tên bảng đã tạo. Không bật initializer xóa và tạo lại database khi đã có mẫu thật.

Trong `OnModelCreating`, khai báo khóa kép:

```csharp
modelBuilder.Entity<TongHopGio>()
    .HasKey(x => new { x.MaPhong, x.MaDaiLuong, x.Gio });
modelBuilder.Entity<MauThamChieu>()
    .HasKey(x => new { x.MaPhien, x.MaDaiLuong, x.ThoiDiem });
```

## 2. Định tuyến

Trong `RouteConfig`, route cụ thể đứng trước route mặc định `{controller}/{action}/{id}` như ví dụ nhiều tuyến ở chủ đề 5.

| URL | Action | Việc |
| --- | --- | --- |
| `/` | `Home/Index` | Lưới phòng |
| `/Phong/Xem/5` | `PhongController.Xem` | Dashboard một phòng |
| `/BaoCao/Gio` | báo cáo giờ | |
| `/BaoCao/Ngay` | báo cáo ngày | |
| `/BaoCao/XuatCsv` | trả `File` | |
| `/MauDo/Nhan` | POST JSON | thu mẫu từ thiết bị hoặc giả lập |
| `/MauDo/NhapCsv` | POST form file | |
| `/CanhBao/XacNhan/12` | POST | |
| `/Nguong/...` | CRUD ngưỡng | |
| `/Account/Login` | Identity | |

Thiết bị giả lập và người dùng đã đăng nhập đi cùng một site. Action `Nhan` gắn `[Authorize(Roles = "KyThuat, QuanTri")]`. Bản demo trong phòng lab có thể thêm một khóa tĩnh ở header `X-Khoa-Thiet-Bi` đọc từ `Web.config` để bộ giả lập không cần cookie. Khóa đó chỉ dùng trên máy local, ghi vào hướng dẫn triển khai.

## 3. Vai trò

Mở rộng `ApplicationUser` bằng `HoTen` như mục “mở rộng thông tin thành viên” chủ đề 5.

| Vai trò | Được làm |
| --- | --- |
| QuanTri | Danh mục, tài khoản, vai trò, ngưỡng, nhập mẫu, đối chiếu |
| KyThuat | Ngưỡng, nhập mẫu, CSV, xác nhận cảnh báo, đối chiếu |
| Xem | Dashboard, biểu đồ, báo cáo |

`[Authorize(Roles = "QuanTri,KyThuat")]` trên `NguongController` và `MauDoController`. `HomeController` và `BaoCaoController` cho cả ba vai trò. Form có `@Html.AntiForgeryToken()` và action có `[ValidateAntiForgeryToken]`. Razor mã hóa chuỗi khi in bằng `@`, đúng phần chống nhúng script. Không in ghi chú cảnh báo bằng `Html.Raw`.

Seed vai trò và một tài khoản quản trị trong `Migrations\Configuration` hoặc một action chỉ chạy một lần khi bảng role còn trống.

## 4. Hợp đồng gói đo

`MauDoController.Nhan` nhận model:

```csharp
public class GoiDo
{
    [Required]
    public string MaThietBi { get; set; }

    [Required]
    public DateTime ThoiDiem { get; set; }

    [Required]
    public List<MucDo> Muc { get; set; }
}

public class MucDo
{
    [Required]
    public string MaDaiLuong { get; set; }   // TEMP, HUMID, CO2, NOISE

    public decimal? GiaTri { get; set; }     // null = lỗi cảm biến
    public bool LoiCamBien { get; set; }
}
```

Ví dụ thân JSON:

```json
{
  "maThietBi": "PM-A102-01",
  "thoiDiem": "2026-12-14T13:30:00",
  "muc": [
    { "maDaiLuong": "TEMP", "giaTri": 31.2, "loiCamBien": false },
    { "maDaiLuong": "HUMID", "giaTri": 62.0, "loiCamBien": false },
    { "maDaiLuong": "CO2", "giaTri": 980, "loiCamBien": false },
    { "maDaiLuong": "NOISE", "giaTri": 54.3, "loiCamBien": false }
  ]
}
```

`ThoiDiem` hiểu là giờ địa phương của máy chủ lab (UTC+7). Không đổi múi giờ ở nhiều tầng.

Action:

```csharp
[HttpPost]
[Authorize(Roles = "QuanTri,KyThuat")]
public ActionResult Nhan(GoiDo goi)
{
    if (!ModelState.IsValid)
        return new HttpStatusCodeResult(400, "Goi do khong hop le");
    var ketQua = _thuThap.Ghi(goi);
    return Json(ketQua);
}
```

`ketQua` gồm số dòng ghi được, số dòng trùng bị bỏ, mã cảnh báo vừa mở hoặc vừa đóng. Trùng `(MaKenh, ThoiDiem)` thì bỏ qua, không cập nhật giá trị cũ: một thời điểm một lần đo (R3).

## 5. Luồng thu thập

`ThuThapService.Ghi`:

1. Tìm `THIETBI` theo `MaCode`, `TrangThai = HOATDONG`. Không thấy thì trả lỗi, không tạo thiết bị ngầm.
2. Với mỗi mục trong gói, tìm `KENHDO` theo thiết bị và `MaDaiLuong`.
3. Nếu đã có mẫu cùng kênh cùng thời điểm thì bỏ mục đó.
4. `ChatLuongMauService` gán cờ.
5. `DbSet.Add` rồi `SaveChanges`.
6. Gọi `CanhBaoService.DanhGia` cho từng mẫu `HOPLE` vừa ghi.
7. Nếu thời điểm thuộc một giờ đã có trong `TONGHOPGIO`, gọi tổng hợp lại giờ đó. Giờ hiện tại chưa chốt thì dashboard đọc thẳng `MAUDO`; nút “Chốt giờ” và lịch một phút một lần gọi `TongHopService` cho các giờ đã trọn.

Bộ đệm khi nhập file lớn: đọc CSV thành `Queue<GoiDo>` (hàng đợi, INS326), ghi từng gói theo thứ tự thời gian. Thứ tự này giúp cửa sổ cảnh báo thấy quá khứ trước tương lai. Ghi 200 dòng một lần `SaveChanges` để đỡ vòng lặp từng dòng, đúng ý tối ưu ở chủ đề kỹ thuật lập trình mà vẫn giữ mã đọc được.

`DocCsvService` dùng `System.IO` (bài xử lý file C#). Dòng đầu CSV:

```text
MaThietBi,ThoiDiem,TEMP,HUMID,CO2,NOISE
PM-A102-01,2026-12-14 13:30:00,31.2,62,980,54.3
```

Ô trống thành `LoiCamBien = true`. File lưu dưới `App_Data/csv` với tên có ngày giờ, không ghi đè file cũ.

Trang “Giả lập” dành cho buổi demo không có mạch cảm biến: chọn phòng, số phút, nhiệt độ nền, rồi sinh chuỗi tăng dần vượt 30 °C. Nguồn ghi `GIALAP`. Cùng một `ThuThapService`, không có đường ghi thứ hai.

## 6. Chất lượng mẫu

`ChatLuongMauService.Gan(KenhDo kenh, decimal? giaTri, bool loi)`:

```text
nếu loi hoặc giaTri null -> LOI_CAMBIEN
nếu giaTri < MinHopLe hoặc giaTri > MaxHopLe -> NGOAIMIEN
nếu cửa sổ 60 phút trước có n >= 30 mẫu HOPLE:
    trung bình x̄, độ lệch s
    z = (giaTri - x̄) / s   khi s > 0
    nếu |z| > 3 -> NGOAILE
còn lại -> HOPLE
```

z-score và ngưỡng 3 là chương 3 và chương 6 INS335. `s` là độ lệch chuẩn mẫu. Khi `s = 0` (máy trả một số cố định) thì không gán ngoại lệ theo z.

Mẫu `NGOAILE` vẫn nằm trong `MAUDO` để biểu đồ có thể bật lớp “kể cả ngoại lệ”. Tổng hợp và cảnh báo mặc định chỉ lấy `HOPLE`.

## 7. Quy tắc ngưỡng bằng đa hình

Lớp trừu tượng, một hàm `virtual` ghi đè ở lớp con (SOT331 chủ đề 5):

```csharp
public abstract class QuyTacNguong
{
    public decimal SaiSoKenh { get; set; }
    public abstract bool ViPham(decimal giaTri);
    public abstract bool DaTroLaiVungAnToan(decimal giaTri, decimal bienDo);
    public static QuyTacNguong Tao(Nguong n, decimal saiSo) { /* theo n.Kieu */ }
}
```

`TrenNguong`: vi phạm khi `giaTri > moc + saiSo`. Trở lại khi `giaTri <= moc - bienDo`.

`DuoiNguong`: vi phạm khi `giaTri < moc - saiSo`. Trở lại khi `giaTri >= moc + bienDo`.

`NgoaiKhoang`: vùng an toàn là `[canDuoi, canTren]`. Vi phạm khi `giaTri < canDuoi - saiSo` hoặc `giaTri > canTren + saiSo`. Trở lại khi giá trị nằm trong `[canDuoi + bienDo, canTren - bienDo]`.

Cộng trừ sai số làm vùng an toàn rộng hơn sai số nhà sản xuất. Cảm biến nóng hơn thực tế đúng bằng sai số thì chưa bị tính là vi phạm. Hệ quả: sát ngưỡng có thể bỏ sót. Đó là nội dung phản biện CLO4, không phải chi tiết giấu trong code. `SaiSo` lấy từ `KENHDO` của kênh vừa đo. Phòng có hai máy đo cùng đại lượng thì mỗi mẫu xét theo sai số của kênh của nó; mở cảnh báo của phòng khi **một** kênh hợp lệ vượt đủ cửa sổ.

`QuyTacNguong.Tao` là chỗ duy nhất có `if` theo `Kieu`. Vòng đánh giá chỉ gọi `ViPham` và `DaTroLaiVungAnToan`.

## 8. Thuật toán cảnh báo

Đầu vào: một mẫu `HOPLE` vừa ghi, thuộc phòng P, đại lượng D, thời điểm t.

```text
nguongList = ngưỡng DangDung, còn hiệu lực tại t,
             (MaPhong = P) hoặc (MaLoai = loại của P và không có ngưỡng riêng
             cùng Muc + cùng Kieu cho phòng P)

với mỗi ngưỡng n trong nguongList:
    quyTac = QuyTacNguong.Tao(n, saiSo của kênh)
    cuaSo = các mẫu HOPLE của cùng đại lượng, cùng phòng,
            trong [t - SoPhutDuyTri, t], sắp theo thời gian
    soPhutCoMauViPham = số phút phân biệt (cắt giây) có ít nhất một mẫu ViPham
    duDieuKien = soPhutCoMauViPham >= n.SoPhutDuyTri
    mo = cảnh báo chưa đóng của (P, n) nếu có

    nếu mo == null và duDieuKien:
        thêm CANHBAO DANG_MO, BatDau = phút vi phạm đầu tiên trong cửa sổ,
        GiaTriKichHoat = GiaTriDinh = giá trị mẫu hiện tại
    nếu mo != null và quyTac.ViPham(giaTri):
        cập nhật GiaTriDinh theo hướng xấu hơn
    nếu mo != null và quyTac.DaTroLaiVungAnToan(giaTri, n.BienDoTroLai):
        đếm số phút liên tiếp gần t nằm trong vùng trở lại
        nếu đủ SoPhutDuyTri phút trở lại:
            KetThuc = t, TrangThai = DA_DONG
```

Đếm theo phút phân biệt để một phút có bốn mẫu không bị tính thành bốn phút. Cửa sổ vài phút chỉ có vài chục mẫu: duyệt tuyến tính là đủ và khớp độ phức tạp O(n) của tìm kiếm tuần tự khi n nhỏ. Khi vẽ biểu đồ 24 giờ của một kênh (khoảng 1.440 điểm đã sắp), tìm mẫu đầu tiên có `ThoiDiem >= lúc bắt đầu` bằng tìm nhị phân, đúng bài binary search INS326 và chủ đề chia để trị SOT320.

Cùng dãy mẫu, cùng ngưỡng, cùng sai số thì cùng trạng thái cảnh báo. Hàm không dùng giờ tường đồng hồ ngoài tham số `t` của mẫu, nên chạy lại file CSV lịch sử cho kết quả xác định.

Xác nhận: `CanhBaoController.XacNhan` chỉ đổi `DANG_MO` → `DA_XAC_NHAN`, ghi người và thời điểm. Không đóng cảnh báo bằng tay nếu số đo vẫn vi phạm. Đóng chỉ do thuật toán trở lại vùng an toàn, để báo cáo “còn nóng bao lâu” không phụ thuộc người bấm.

Nhiều kênh cùng phòng cùng đại lượng: cửa sổ là hợp các mẫu `HOPLE` của các kênh đó. Một kênh hỏng (`LOI_CAMBIEN`) không kéo theo kênh còn lại.

## 9. Tổng hợp

`TongHopService.ChotGio(DateTime gio)` với `gio` đã cắt phút và giây:

1. Chạy câu `GROUP BY` ở mục 7 file 02 cho đúng giờ.
2. Với mỗi `(MaPhong, MaDaiLuong)` có mẫu hợp lệ, lấy danh sách giá trị, sắp tăng dần, tính trung vị: n lẻ lấy phần tử giữa; n chẵn lấy trung bình hai phần tử giữa (đúng định nghĩa trung vị chương 3).
3. Tính `s` từ `Tong` và `TongBinhPhuong` khi `n >= 2`.
4. Xóa dòng `TONGHOPGIO` cũ của giờ đó rồi chèn lại. Trong một transaction.
5. `ChotNgay` làm tương tự trên cả ngày từ `MAUDO`, không từ trung bình các giờ.

Nút trên web “Chốt các giờ đã trọn trong ngày” gọi vòng lặp từng giờ. Một `System.Timers` hoặc kiểm tra trong action `Nhan`: nếu phút hiện tại là 0 và giờ trước chưa có dòng tổng hợp thì chốt giờ trước. Với đồ án một máy, timer trong tiến trình web là đủ. Ghi trong hướng dẫn triển khai: tắt site là timer dừng; trước buổi demo bấm chốt tay.

`SoMau` đếm cả mẫu không hợp lệ bằng một câu `COUNT` không lọc `ChatLuong`, để báo cáo thấy cảm biến rớt bao nhiêu phần trăm mẫu.

## 10. Controller và view model

View model không phải thực thể. Chủ đề Models dạy kiểm lỗi trên lớp đưa ra form; gắn annotation lên `Phong` rồi bind thẳng dễ sửa nhầm khóa.

| Controller | Action chính | Model đưa ra view |
| --- | --- | --- |
| Home | Index | `List<ThePhongVm>`: tên, loại, 4 số mới nhất, mức cảnh báo cao nhất, số cảnh báo mở |
| Phong | Xem(id, tu, den) | `PhongDashboardVm`: thông tin phòng, 4 chuỗi điểm, ngưỡng đang dùng, cảnh báo mở |
| Phong | Sua | `PhongFormVm` |
| ThietBi | DanhSach, Sua | form thiết bị + danh sách kênh và sai số |
| Nguong | DanhSach, Sua | `NguongFormVm` có kiểm `GiaTri2` khi kiểu ngoài khoảng |
| CanhBao | DanhSach, XacNhan | bảng lọc phòng, trạng thái, khoảng ngày |
| BaoCao | Gio, Ngay, XuatCsv | `BaoCaoVm` gồm các dòng tổng hợp |
| DoiChieu | Tao, Nhap, KetQua | phiên, file mẫu chuẩn, bảng sai số |
| MauDo | GiaLap, NhapCsv, Nhan | form giả lập; `Nhan` trả JSON |

`PhongController.Xem` nhận `tu`, `den` từ query string bằng tham số action (chủ đề Controller, mục Action Arguments). Mặc định `den = now`, `tu = den - 24 giờ`.

Kiểm lỗi server khi lưu ngưỡng, ngoài annotation:

- Đúng một trong hai `MaPhong` / `MaLoaiPhong`.
- `Kieu == NGOAI_KHOANG` thì có `GiaTri2 > GiaTri`.
- Không chồng hiệu lực (R5): truy vấn các ngưỡng cùng đối tượng, cùng đại lượng, cùng mức, `DangDung`, giao khoảng thời gian.
- Viết `NHATKYNGUONG` trong cùng `SaveChanges`.

Sửa thiết bị đã có mẫu: cho sửa tên, vị trí, trạng thái, sai số kênh; chặn sửa `MaPhong`. Sai số mới có hiệu lực với mẫu từ thời điểm sửa, vì thuật toán đọc `SaiSo` lúc đánh giá mẫu mới. Mẫu cũ không đánh giá lại, trừ khi người dùng chạy lại từ CSV trên một phòng thử.

Lỗi: `try/catch` quanh `SaveChanges` ở service, ghi `ChatLuong` hoặc trả thông báo. Không nuốt lỗi rồi vẫn báo thành công. Thiếu quyền thì framework trả về trang đăng nhập nhờ `[Authorize]`.

## 11. Truy vấn EF tương ứng câu SQL

Biểu đồ một kênh trong khoảng thời gian:

```csharp
var diem = db.MauDos
    .Where(m => m.MaKenh == maKenh
             && m.ThoiDiem >= tu && m.ThoiDiem < den
             && m.ChatLuong == "HOPLE")
    .OrderBy(m => m.ThoiDiem)
    .Select(m => new { m.ThoiDiem, m.GiaTri })
    .ToList();
```

`OrderBy` trên cột đã có chỉ mục `(MaKenh, ThoiDiem)`. Danh sách trả về đã sắp, tìm nhị phân dùng được.

Action JSON cho JavaScript poll:

```csharp
public ActionResult SoMoi(int id)
{
    var vm = _phongQuery.LaySoMoiNhat(id);
    return Json(vm, JsonRequestBehavior.AllowGet);
}
```

`AllowGet` chỉ trên action đọc. Ghi mẫu vẫn là POST.

Xuất CSV báo cáo ngày:

```csharp
public ActionResult XuatCsv(DateTime ngay, int? maPhong)
{
    var csv = _baoCao.TaoCsvNgay(ngay, maPhong);
    var bytes = Encoding.UTF8.GetBytes(csv);
    return File(bytes, "text/csv", "bao-cao-ngay.csv");
}
```

`File(...)` là một kiểu trả về của action trên slide chủ đề Controller.

## 12. Nhật ký và chạy lại

Hai thao tác phải chạy lại cho cùng kết quả:

- Nhập cùng file CSV hai lần: lần hai toàn mẫu trùng, không nhân đôi cảnh báo.
- `ChotGio` hai lần: bảng giờ đó bị thay bằng cùng các số.

Cảnh báo sinh trong lúc nhập CSV dùng thời điểm trong file, không dùng `DateTime.Now`. `DateTime.Now` chỉ dùng cho phiên người dùng bấm “xác nhận” và cho mốc “bây giờ” của dashboard trực tiếp.

## 13. Thứ tự code backend

1. Tạo project MVC, chọn Individual User Accounts, khai báo connection string tới database đã tạo ở file 02.
2. Thêm thực thể và `AppDbContext`, chạy được trang danh sách phòng đọc từ SQL.
3. CRUD phòng, thiết bị, kênh, ngưỡng, kèm nhật ký ngưỡng và kiểm R5.
4. `ThuThapService` + action `Nhan` + trang giả lập. Kiểm UNIQUE bằng cách gửi trùng giờ.
5. `ChatLuongMauService` với ba ca: trong miền, ngoài miền, z lớn.
6. `CanhBaoService` với các ca ở file 05 trước khi làm giao diện đẹp.
7. `TongHopService`, đối chiếu số với câu SQL chạy tay.
8. Phân quyền sau khi các action đã chạy bằng tài khoản quản trị.
9. Nhập CSV và xuất CSV.

Giao diện từng màn làm song song ở file 04, nhưng mỗi service phải có số đúng trên một trang tối thiểu trước khi chỉnh Bootstrap.
