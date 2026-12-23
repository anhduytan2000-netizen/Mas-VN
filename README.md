# Mas-VN (Giao diện Tiếng Việt cho Microsoft Activation Scripts)

Công cụ quản lý và kích hoạt bản quyền Windows & Office giao diện tiếng Việt trực quan, hoạt động **100% trực tiếp trên RAM** (không tạo tệp rác trên ổ cứng), lấy mã nguồn sạch từ [massgrave.dev](https://massgrave.dev).

## 🚀 Cách sử dụng nhanh

1. Mở **Windows Terminal** hoặc **PowerShell** trên Windows.
2. Sao chép chính xác lệnh dưới đây, dán vào màn hình và nhấn **Enter**:

```powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/Mas-VN/main/code?$(Get-Random)" | iex
```

*(Tiện ích sẽ tự động yêu cầu quyền Quản trị viên Administrator và hiển thị menu tiếng Việt có dấu đầy đủ).*

## ✨ Các tính năng chính trong Menu

* **[1] Tự Động Kích Hoạt Windows Vĩnh Viễn:** Chạy tự động phương thức HWID trên RAM.
* **[2] Tự Động Kích Hoạt Office Vĩnh Viễn:** Chạy tự động phương thức Ohook trên RAM.
* **[3] Mở Menu Đầy Đủ Của MAS:** Nạp giao diện gốc của MAS trên RAM để xử lý nâng cao.
* **[4] Kiểm Tra Bản Quyền Windows:** Mở hộp thoại hệ thống kiểm tra trạng thái kích hoạt (`slmgr /xpr`).
* **[5] Tự Động Quét & Kiểm Tra Bản Quyền Office:** Đọc trực tiếp thông tin bản quyền Office qua WMI hệ thống (không cần tìm tệp `ospp.vbs`).
* **[6] Xóa Key Bản Quyền Windows:** Gỡ bỏ key hiện tại và làm sạch dấu vết trong Registry.
* **[7] Tự Động Quét & Xóa Key Bản Quyền Office:** Dò tìm và gỡ bỏ toàn bộ key Office đang cài đặt trên máy.

## ⚠️ Lưu ý và Cảnh báo quan trọng


* **Trình diệt virus:** Do chạy hoàn toàn trên bộ nhớ RAM và không ghi file `.cmd` xuống ổ cứng, công cụ hạn chế tối đa việc bị phần mềm bảo mật (như Bitdefender) chặn nhầm.
* **Miễn trừ trách nhiệm & Bản quyền:** Dự án chỉ phục vụ mục đích học tập, nghiên cứu kỹ thuật quản trị hệ thống cá nhân. Việc sử dụng các công cụ kích hoạt không chính thức có thể vi phạm điều khoản sử dụng dịch vụ của Microsoft.
* **⚠️ Cảnh báo quan trọng:**  Hãy cực kỳ cẩn thận khi chọn số [6] và số [7] (Xóa key Windows/Office). Vui lòng chú ý kỹ thông báo xác nhận trên màn hình trước khi thao tác để tránh làm mất bản quyền đang sử dụng ổn định.
