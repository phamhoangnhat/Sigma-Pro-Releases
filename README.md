# Sigma Pro — Bộ gõ tiếng Việt thế hệ mới cho Windows

> **Engine âm vị chuẩn xác · Kiến trúc lai TSF-Hybrid · Giao diện kính mờ 5 màu · Tích hợp Tác vụ AI**

[![Phiên bản](https://img.shields.io/badge/Version-1.1.5-22676B?style=flat-square)](#tai-ve)
[![Nền tảng](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-18AFB4?style=flat-square)](#tai-ve)
[![Giấy phép](https://img.shields.io/badge/Mi%E1%BB%85n%20ph%C3%AD-Kh%C3%B4ng%20qu%E1%BA%A3ng%20c%C3%A1o-5CD693?style=flat-square)](#tai-ve)

- **Trang chủ & Hướng dẫn tương tác trực quan:** https://phamhoangnhat.github.io/Sigma-Pro-Releases/
- **Tải trực tiếp bộ cài (v1.1.5 — 29.0 MB):** [SigmaSetup.msi](https://github.com/phamhoangnhat/Sigma-Pro-Releases/releases/latest/download/SigmaSetup.msi)
- **Tất cả các bản phát hành:** [GitHub Releases](https://github.com/phamhoangnhat/Sigma-Pro-Releases/releases)

---

## Điểm nổi bật khác biệt

### 1. Engine âm vị thông minh — Không phải kiểu xóa lùi truyền thống
- Phân tích cấu trúc vần tiếng Việt theo thời gian thực ngay từng nhịp phím.
- **Khôi phục từ sai tức thì:** Gõ xen tiếng Anh, mã lệnh hay thuật ngữ mà không bị nhảy dấu khó chịu; chỉ cần nháy `Ctrl trái` để trả chữ gốc riêng 1 từ.
- Hỗ trợ đầy đủ **Telex - VNI**, **Telex**, **Telex giản lược**, **VNI** và **Tùy chỉnh kiểu gõ** linh hoạt.

### 2. Kiến trúc lai TSF-Hybrid (Một bộ não trung tâm — Hai kênh xuất chữ)
- **Ưu tiên Kênh TSF (Windows Text Services Framework):** Ghi chữ trực tiếp vào ô nhập, mượt mà và không nhấp nháy, cho phép kích chuột quay lại sửa dấu ngay trong từ.
- **Tự động chuyển sang Gửi phím / Dán chuỗi:** Khi gặp ứng dụng cũ, game hoặc ô nhập hạn chế TSF, bộ não trung tâm tự tiếp quản liền mạch mà không ngắt nhịp gõ.

### 3. Ghi nhớ thông minh 3 cấp & Giao diện kính mờ 5 màu
- **Nhớ riêng từng ô nhập:** Tự nhớ trạng thái **E | V** và **Bảng mã** cho từng khung chữ ngay trong cùng một phần mềm *(vd Word: trang viết ở V, ô chọn Font ở E; AutoCAD: dòng lệnh ở E)*.
- **Nhớ riêng từng ứng dụng:** Tách biệt cấu hình Kiểu xuất chữ, Gõ tắt, Gợi ý từ, Viết hoa đầu câu, Gõ teen code cho từng phần mềm.
- **Nút nổi E | V đổi 5 sắc độ trực quan:** Nhìn màu biết ngay trạng thái (`#22676B` TSF • Gửi phím · `#18AFB4` TSF • Dán chuỗi · `#AF5A66` Gửi phím · `#EE8C9B` Dán chuỗi · `#3498DB` Tiếng Anh E).

### 4. Tiện ích tăng tốc soạn thảo & Tác vụ AI tích hợp
- **Phím tuần tự nhẹ tay:** Nhấn thả từng phím thay vì phải giữ đè tổ hợp (`Shift trái → H` xoay 4 kiểu chữ HOA/thường, `Shift trái → M` đổi 3 bảng mã Unicode/TCVN3/VNI ngay trên từ đang gõ để dò font).
- **Gõ tắt đa phương án & Gợi ý từ tự học:** Gom nhiều cụm từ vào chung 1 mã ngắn rồi nhấn `Tab` chọn; từ điển tự học mã hóa cục bộ 100% trên máy.
- **Tác vụ AI tại chỗ (`Shift trái → A` / `Shift trái → W`):** Sửa chính tả, viết lại văn phong, dịch thuật và chuyển mã phông chữ cũ ngay tại con trỏ bằng API Key Gemini miễn phí cá nhân.

---

## Tải về & Cài đặt nhanh

1. Tải file cài đặt chuẩn Windows Installer: **[SigmaSetup.msi (v1.1.5 · 29.0 MB)](https://github.com/phamhoangnhat/Sigma-Pro-Releases/releases/latest/download/SigmaSetup.msi)**
2. Mở file `SigmaSetup.msi` để cài đặt nhanh *(tự động đăng ký layout bàn phím **VIE · Sigma IME** và tự động cập nhật cho các phiên bản sau)*.
3. Chọn **VIE · Sigma IME** ở góc phải Taskbar *(hoặc nhấn `Win + Space`)* để bắt đầu gõ.

> **Mã kiểm tra toàn vẹn (SHA-256 — v1.1.5):**
> `1D3CE73F94299A6B9D121A0E8C694F7348426ADE9B8575C2FAF08A623327A65B`

---

## Phím tắt mặc định hay dùng

| Chức năng | Phím tắt mặc định |
| :--- | :--- |
| Đổi chế độ gõ `E \| V` (biến đổi luôn từ đang gõ) | `Ctrl trái + Alt trái` |
| Đổi tạm `E \| V` cho 1 từ tiếng Anh | `Ctrl trái` |
| Xoay 4 kiểu chữ (HOA / Đầu Từ / Đầu câu / thường) | `Shift trái → H` |
| Đổi nhanh 3 bảng mã (`Unicode \| TCVN3 \| VNI`) | `Shift trái → M` |
| Tác vụ AI (Dán đè trực tiếp) | `Shift trái → A` |
| Tác vụ AI (Cửa sổ kết quả kính mờ) | `Shift trái → W` |
| Ẩn / Hiện nút nổi bảng điều khiển | `Shift trái → I` |

---

## Riêng tư & Bảo mật

- **Không thu thập dữ liệu gõ chữ:** Mọi thao tác gõ và từ điển tự học đều lưu và mã hóa cục bộ trên máy người dùng.
- **Tác vụ AI chủ động:** Chỉ đoạn văn bạn bôi đen và chủ động gọi AI mới được gửi đi qua API Key cá nhân của chính bạn.

---

© 2025–2027 **Phạm Hoàng Nhật** · [Hướng dẫn sử dụng trực tuyến](https://phamhoangnhat.github.io/Sigma-Pro-Releases/)
