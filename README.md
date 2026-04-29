# AssetTrack - Ứng dụng Quản lý Tài sản Cá nhân

AssetTrack là một ứng dụng desktop mạnh mẽ và dễ sử dụng, được thiết kế để giúp cá nhân quản lý và theo dõi tài sản của mình một cách hiệu quả. Với giao diện trực quan và các tính năng quản lý chi tiết, người dùng có thể dễ dàng kiểm soát tình hình tài chính và tài sản cá nhân.

## 🚀 Tính năng chính

- **Xác thực người dùng:** Hệ thống đăng ký và đăng nhập bảo mật với tính năng mã hóa mật khẩu.
- **Bảng điều khiển (Dashboard):** Hiển thị cái nhìn tổng quan về tổng giá trị tài sản và các hoạt động gần đây.
- **Quản lý tài sản:** Thêm, sửa, xóa và tìm kiếm tài sản một cách linh hoạt.
- **Theo dõi hoạt động:** Ghi lại lịch sử các giao dịch hoặc thay đổi liên quan đến tài sản.
- **Báo cáo chi tiết:** Cung cấp các biểu đồ và báo cáo thống kê giúp người dùng phân tích xu hướng tài sản.
- **Quản lý hồ sơ:** Cập nhật thông tin cá nhân và thay đổi mật khẩu dễ dàng.

## 🛠️ Công nghệ sử dụng

- **Ngôn ngữ:** Java
- **Giao diện người dùng (UI):** Java Swing (AWT)
- **Lưu trữ dữ liệu:** CSV (Comma-Separated Values) - Đảm bảo tính di động và dễ dàng truy xuất mà không cần cài đặt cơ sở dữ liệu phức tạp.
- **Kiến trúc:** Model-View-Controller (MVC) - Giúp mã nguồn rõ ràng, dễ bảo trì và mở rộng.

## 📁 Cấu trúc thư mục dự án

```text
├── .settings/          # Cấu hình IDE (Eclipse)
├── bin/                # File đã biên dịch (.class)
├── data/               # Thư mục lưu trữ dữ liệu CSV
│   ├── profile_data/   # Thông tin hồ sơ người dùng
│   ├── user_data/      # Dữ liệu tài sản riêng của từng user
│   └── user.csv        # Danh sách tài khoản người dùng
├── src/                # Mã nguồn ứng dụng
│   ├── controller/     # Điều phối luồng dữ liệu giữa View và Model
│   ├── exception/      # Định nghĩa các lỗi tùy chỉnh
│   ├── images/         # Các icon và hình ảnh sử dụng trong UI
│   ├── model/          # Các đối tượng dữ liệu (Asset, User, Activity,...)
│   ├── repository/     # Lớp truy xuất dữ liệu từ file CSV
│   ├── service/        # Xử lý logic nghiệp vụ
│   ├── util/           # Các công cụ hỗ trợ (Format, Paths, CsvUtils,...)
│   ├── validator/      # Kiểm tra tính hợp lệ của dữ liệu đầu vào
│   ├── view/           # Giao diện người dùng (JFrame, JPanel, Dialog)
│   └── Main.java       # Điểm khởi đầu của ứng dụng
└── README.md           # Hướng dẫn dự án
```

## ⚙️ Hướng dẫn cài đặt và chạy

### Yêu cầu hệ thống
- **Java Development Kit (JDK):** Phiên bản 8 trở lên.
- **IDE:** Eclipse, IntelliJ IDEA, hoặc Visual Studio Code (đã cài Java Extension).

### Các bước thực hiện
1. **Clone project:**
   ```bash
   git clone https://github.com/duylinhdev/assettrack.git
   ```
2. **Mở dự án:**
   Mở IDE của bạn và Import dự án dưới dạng dự án Java thông thường.
3. **Chạy ứng dụng:**
   Tìm file `src/Main.java`, click chuột phải và chọn **Run As > Java Application**.

*Lưu ý: Ứng dụng sẽ tự động khởi tạo thư mục `data` và các file cần thiết trong lần chạy đầu tiên.*

## 📸 Giao diện ứng dụng
Các icon và tài nguyên hình ảnh được lưu trữ trong thư mục `src/images`. Ứng dụng sử dụng Look & Feel hệ thống để mang lại trải nghiệm mượt mà nhất trên từng hệ điều hành.

---
*Phát triển bởi Duy Linh
