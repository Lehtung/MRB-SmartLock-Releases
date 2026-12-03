# MRB-SmartLock – Bản cài đặt

Trang phát hành ứng dụng **MRB-SmartLock**: phần mềm quản lý khóa thông minh và kiểm soát truy cập của MRB (Ban Quản lý Đường sắt Đô thị Hà Nội). Phát triển bởi: tunglh.

Repo này **chỉ chứa file cài đặt (APK)**, không chứa mã nguồn. Ứng dụng tự kiểm tra bản mới tại đây.

> ⚠ Chỉ dùng nội bộ. Không chia sẻ liên kết này ra ngoài.

---

## Cài đặt lần đầu (trên điện thoại Android 6.0 trở lên)

1. Trên điện thoại, mở trình duyệt và vào trang **Releases** của repo này:
   `https://github.com/Lehtung/MRB-SmartLock-Releases/releases/latest`
2. Ở mục **Assets**, bấm vào file `MRB-SmartLock-x.y.z.apk` để tải về.
3. Mở file vừa tải (thanh thông báo hoặc ứng dụng **Tệp / File**).
4. Nếu điện thoại hỏi *"Cài đặt ứng dụng không rõ nguồn gốc"*: bấm **Cài đặt** → bật **Cho phép từ nguồn này** → quay lại → **Cài đặt**.
5. Mở **MRB-SmartLock** → đăng nhập, hoặc bấm **Create a new account** để tạo tài khoản.
6. Khi ứng dụng xin quyền **Thiết bị ở gần / Vị trí**: bấm **Cho phép** (cần để mở khóa bằng Bluetooth).

Ngôn ngữ mặc định là tiếng Anh. Đổi sang tiếng Việt: **⚙ Settings → Languages → Tiếng Việt**.

## Cập nhật

Ứng dụng tự báo khi có bản mới (kiểm tra mỗi ngày một lần), hoặc vào **⚙ Cài đặt → Kiểm tra cập nhật**. Bấm **Cập nhật** → **Cài đặt**.

Nếu điện thoại báo *"Ứng dụng chưa được cài đặt"* / *"xung đột gói"*: bản đang cài được ký khác (bản thử nghiệm). Gỡ ứng dụng cũ rồi cài lại theo mục trên.

---

## Dành cho người phát hành

Mỗi bản phát hành:
- **Tên file APK**: `MRB-SmartLock-<phiên bản>.apk` (VD `MRB-SmartLock-2.4.0.apk`), giữ nguyên tên Android Studio xuất ra. Ứng dụng đọc số phiên bản trong tên file để so sánh và tự cập nhật.
- **Tag**: `v` + số phiên bản đó (VD `v2.4.0`). Số cuối tự tăng mỗi lần build bản phát hành.
- **Đính kèm đúng 1 file `.apk`** đã ký bằng khóa phát hành chung (`mrb-smartlock-key.jks`).
- **Mô tả** ngắn gọn nội dung mới – người dùng thấy đoạn này trong hộp "Có bản cập nhật mới".

Hướng dẫn chi tiết: mục 6c trong `HUONG_DAN.md` của repo mã nguồn (riêng tư).
