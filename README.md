# ⚡ Power Plan Manager

> Một công cụ tối ưu hóa hệ thống Windows siêu nhẹ viết bằng **C++17**, giúp tăng cường hiệu năng chơi game, chuyển đổi chế độ điện năng (Power Plan) và dọn dẹp file tạm an toàn mà không làm ảnh hưởng đến hệ thống.

![C++17](https://img.shields.io/badge/C%2B%2B-17-blue?style=flat-square&logo=cplusplus)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square&logo=windows)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## 📑 Mục lục
- [Tính năng chính](#-tính-năng-chính)
- [Cơ chế hoạt động & An toàn](#-cơ-chế-hoạt-động--an-toàn)
- [Yêu cầu hệ thống](#-yêu-cầu-hệ-thống)

---

## 🚀 Tính năng chính

| Tính năng | Mô tả chi tiết |
| :--- | :--- |
| **1. Show Current Plan** | Kiểm tra nhanh chế độ điện năng đang được kích hoạt trên hệ thống Windows. |
| **2. High Performance** | Kích hoạt chế độ hiệu năng cao, ép xung nhịp CPU tối đa để giảm giật lag khi chơi game. |
| **3. Ultimate Performance** | Mở khóa chế độ hiệu năng cực đại dành riêng cho các dòng máy cấu hình cao. |
| **4. Restore Balanced** | Khôi phục lại chế độ điện năng Cân bằng (Balanced) mặc định khi không chơi game. |
| **5. Clean User Temp** | Dọn dẹp thư mục file tạm cá nhân (`%TEMP%`), tự động bỏ qua file đang bị ứng dụng chiếm dụng. |
| **6. Clean Windows Temp** | Dọn dẹp thư mục file tạm hệ thống (yêu cầu quyền Administrator). |

---

## 🛡️ Cơ chế hoạt động & An toàn

- **Chống giả mạo lệnh (`powercfg`):** Sử dụng đường dẫn hệ thống tuyệt đối (`%SystemRoot%\System32\powercfg.exe`) để ngăn chặn tuyệt đối rủi ro chạy nhầm các file thực thi giả mạo đặt tại thư mục tải về (Downloads).
- **Bảo vệ thư mục cá nhân:** Tool kiểm tra kỹ biến môi trường `TEMP/TMP`. Nếu không tồn tại, chương trình sẽ **từ chối dọn dẹp** thay vì xóa nhầm sang thư mục người dùng (`Documents`, `Desktop`,...).
- **Không ép buộc xóa:** Các tệp tin đang mở hoặc bị khóa bởi ứng dụng khác sẽ được bỏ qua an toàn (`skipped`), không làm treo hay crash ứng dụng.

---

## 💻 Yêu cầu hệ thống

- **Hệ điều hành:** Windows 10 / 11 (64-bit)
- **Chuẩn ngôn ngữ:** C++17 trở lên
- **Quyền hạn:** Khuyến nghị chạy dưới quyền **Administrator** (Run as Administrator) để công cụ có đầy đủ quyền áp dụng Power Plan và xóa file tạm hệ thống.