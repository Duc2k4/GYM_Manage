# GYM Management System

Hệ thống quản lý phòng tập gym xây dựng trên **ASP.NET Core MVC** (.NET 9), hỗ trợ đăng ký gói tập, thanh toán MoMo, quản lý huấn luyện viên, lịch làm việc, thông báo và yêu cầu đổi lịch.

---

## 📋 Mục lục

- [Công nghệ sử dụng](#-công-nghệ-sử-dụng)
- [Tính năng](#-tính-năng)
- [Cấu trúc dự án](#-cấu-trúc-dự-án)
- [Yêu cầu hệ thống](#-yêu-cầu-hệ-thống)
- [Cài đặt & Chạy dự án](#-cài-đặt--chạy-dự-án)
- [Cấu hình](#-cấu-hình)
- [Phân quyền & Luồng truy cập](#-phân-quyền--luồng-truy-cập)
- [Cơ sở dữ liệu](#-cơ-sở-dữ-liệu)

---

## 🛠 Công nghệ sử dụng

| Thành phần | Công nghệ |
|------------|-----------|
| Framework | ASP.NET Core 9.0 (MVC) |
| ORM | Entity Framework Core 9 |
| Database | SQL Server |
| Thanh toán | MoMo API (RestSharp) |
| Email | SMTP (Gmail) |
| Background job | Hangfire (SQL Server Storage) |
| PDF/QR | iText7, QRCoder |

---

## ✨ Tính năng

### Khách / Thành viên (Member)

- Đăng ký tài khoản, đăng nhập, quên mật khẩu (OTP qua email)
- Xem gói tập, đăng ký gói tập, thanh toán qua MoMo
- Xem lịch tập (thường / VIP), chi tiết huấn luyện viên
- Xem bài viết, trang About, Contact
- Hồ sơ cá nhân, đổi mật khẩu
- Xem thông báo (nhắc lịch tập, đổi lịch…)

### Huấn luyện viên (Trainer – Area HLV)

- Dashboard HLV
- Quản lý ca làm việc cá nhân
- Xem lịch làm việc, chi tiết lịch
- Quản lý lịch tập (học viên theo ca)
- Danh sách học viên
- Gửi / xử lý yêu cầu đổi lịch với HLV khác
- Xem thông báo

### Admin / Staff (Area Admin)

- **Dashboard** thống kê tổng quan
- **QL Thành viên**: CRUD thành viên
- **QL Huấn luyện viên**: CRUD HLV, ca làm việc, lịch làm việc
- **QL Gói tập**: CRUD gói tập
- **QL Thanh toán**: xem danh sách, chi tiết thanh toán
- **QL Thiết bị**: CRUD thiết bị
- **QL Bài viết**: CRUD bài viết
- **QL Ca làm việc**: quản lý ca (sáng/chiều/tối…)
- **QL Lịch làm việc**: phân công lịch cho HLV
- **QL Yêu cầu đổi lịch**: duyệt/từ chối yêu cầu đổi lịch giữa các HLV

### Hệ thống chung

- **Xác thực**: Session, phân quyền theo vai trò (Admin, Staff, Trainer, Member)
- **Thanh toán MoMo**: tạo URL thanh toán, xử lý return URL & IPN
- **Email**: gửi OTP, thông báo (qua `IEmailService`)
- **Hangfire**: job định kỳ (ví dụ 6h sáng) tạo thông báo nhắc lịch tập trong ngày
- **Lỗi HTTP**: trang xử lý lỗi (404, 500…)

---

## 📁 Cấu trúc dự án

```
GYM_Manage---ASP.Net-MVC/
├── GYM_Manage/
│   ├── Controllers/           # Controller MVC
│   │   ├── Admin/             # Area Admin (QL_*, Dashboard)
│   │   ├── HLV/               # Area HLV (Dashboard, CaLamViec, LichLamViec, ...)
│   │   ├── AuthController     # Login, Register, Quên MK, OTP
│   │   ├── GoiTapController   # Gói tập, đăng ký
│   │   ├── PaymentController  # MoMo return/notify
│   │   ├── LichTapController  # Lịch tập thành viên
│   │   ├── ThongBaoController # Thông báo
│   │   └── ...
│   ├── Data/
│   │   └── GYM_DBcontext.cs   # DbContext EF Core
│   ├── Models/                # Entity, DTO (BaiViet, GoiTap, HuanLuyenVien, ...)
│   ├── Views/                 # Razor views (theo Controller/Action)
│   │   ├── Admin/             # View cho Area Admin
│   │   ├── HLV/               # View cho Area HLV
│   │   ├── Shared/            # _Layout, _LayoutAdmin, _LayoutHLV
│   │   └── ...
│   ├── Services/
│   │   ├── MomoService.cs     # Tích hợp MoMo
│   │   ├── EmailService.cs   # Gửi email
│   │   └── ThongBaoService.cs # Tạo thông báo + Hangfire job
│   ├── Helpers/
│   │   └── PasswordHelper.cs  # Hash mật khẩu
│   ├── Migrations/            # EF Core migrations
│   ├── wwwroot/               # CSS, JS, images
│   ├── Program.cs             # Cấu hình DI, middleware, Hangfire, phân quyền
│   └── appsettings.json       # Connection string, MoMo, SMTP
└── README.md
```

---

## 💻 Yêu cầu hệ thống

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- SQL Server (LocalDB / SQL Server Express / full SQL Server)
- Trình duyệt hiện đại (Chrome, Edge, Firefox…)

---

## 🚀 Cài đặt & Chạy dự án

### 1. Clone repository

```bash
git clone <url-repo>
cd GYM_Manage---ASP.Net-MVC
```

### 2. Cấu hình chuỗi kết nối

Mở `GYM_Manage/appsettings.json` (hoặc `appsettings.Development.json`), sửa `ConnectionStrings:DefaultConnection` cho đúng SQL Server của bạn:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=YOUR_SERVER;Database=DB_GYM_Management50;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True"
}
```

### 3. Cập nhật cơ sở dữ liệu (Migration)

```bash
cd GYM_Manage
dotnet ef database update
```

Nếu chưa cài EF tools:

```bash
dotnet tool install --global dotnet-ef
```

### 4. Chạy ứng dụng

```bash
cd GYM_Manage
dotnet run
```

Mở trình duyệt: **https://localhost:7xxx** hoặc **http://localhost:5xxx** (xem URL in trong terminal).

---

## ⚙️ Cấu hình

Các mục cần cấu hình trong `appsettings.json` (nên dùng User Secrets hoặc biến môi trường cho môi trường thật):

| Mục | Mô tả |
|-----|--------|
| **ConnectionStrings:DefaultConnection** | Chuỗi kết nối SQL Server |
| **MoMo** | Endpoint, PartnerCode, AccessKey, SecretKey, RedirectUrl, IpnUrl (MoMo sandbox/production) |
| **Smtp** | Host, Port, Username, Password, From — dùng cho OTP và email thông báo |

**Lưu ý bảo mật:** Không commit `SecretKey`, mật khẩu SMTP, connection string nhạy cảm lên repository. Ưu tiên User Secrets hoặc Azure Key Vault / biến môi trường.

---

## 🔐 Phân quyền & Luồng truy cập

- **`/Admin/*`**: Chỉ **Admin** và **Staff**. Còn lại → chuyển về `/Auth/Login`.
- **`/HLV/*`**: Chỉ **Trainer**. Còn lại → chuyển về `/Auth/Login`.
- **Member**: Trang chủ, gói tập, lịch tập, bài viết, Auth, Profile, Thông báo…

Sau khi đăng nhập, redirect theo vai trò:

- **Admin** → `Admin/Dashboard`
- **Staff** → `Admin/QL_ThanhVien`
- **Trainer** → `HLV/Dashboard` (hoặc trang HLV tương ứng)

---

## 🗄 Cơ sở dữ liệu

- **DbContext**: `GYM_Manage.Data.GYM_DBcontext`
- Các bảng chính: `NguoiDungs`, `ThanhViens`, `HuanLuyenViens`, `CaLamViecs`, `LichLamViecHLVs`, `GoiTaps`, `DangKyGoiTaps`, `ThanhToans`, `HoaDons`, `ThietBis`, `BaiViets`, `YeuCauDoiLichs`, `ThongBaos`, `LichTapThanhViens`, `OtpCodes`…
- Quan hệ: Đăng ký gói tập (Thành viên – Gói tập – HLV – Ca), Thanh toán, Lịch làm việc HLV, Lịch tập thành viên, Thông báo, Yêu cầu đổi lịch (HLV gửi/nhận).

**Hangfire** dùng chung database (SQL Server) để lưu job và dashboard tại `/hangfire`.

---

## 📄 License

Dự án có thể dùng cho mục đích học tập hoặc tham khảo. Nếu sử dụng lại, vui lòng ghi rõ nguồn.

---
