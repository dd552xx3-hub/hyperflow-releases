# HyperFlow — Trải nghiệm Hyper Island & Live Updates cho Xiaomi HyperOS

[![Latest Release](https://img.shields.io/github/v/release/dd552xx3-hub/hyperflow-releases?label=T%E1%BA%A3i%20b%E1%BA%A3n%20m%E1%BB%9Bi%20nh%E1%BA%A5t&style=for-the-badge&color=10B981)](https://github.com/dd552xx3-hub/hyperflow-releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-15%20%E2%80%93%2017-14171F?style=for-the-badge&logo=android&logoColor=10B981)](#yêu-cầu-hệ-thống)
[![HyperOS](https://img.shields.io/badge/Xiaomi-HyperOS%203%20%2F%204-14171F?style=for-the-badge)](#hướng-dẫn-cài-đặt-nhanh)
[![Bank Safe](https://img.shields.io/badge/An%20to%C3%A0n%20Ng%C3%A2n%20h%C3%A0ng-100%25-10B981?style=for-the-badge)](#%EF%B8%8F-cam-kết-an-toàn-ngân-hàng--riêng-tư)

**HyperFlow** là ứng dụng miễn phí dành cho điện thoại **Xiaomi HyperOS**, mang lại trải nghiệm **Dynamic Island / Hyper Island** mượt mà dựa trên chuẩn gốc **Android 16 / 17 Live Updates** (`POST_PROMOTED_NOTIFICATIONS` + `ProgressStyle`) — siêu nhẹ (~560 KB), không quảng cáo, không cần Root/Shizuku và an toàn tuyệt đối với app ngân hàng.

👉 **[Tải file APK mới nhất tại đây (Releases)](https://github.com/dd552xx3-hub/hyperflow-releases/releases/latest)**

---

## 🛡️ Cam kết An toàn Ngân hàng & Riêng tư

HyperFlow được thiết kế sạch 100% để **không bao giờ xung đột** với VCB Digibank, MB Bank, Techcombank, BIDV, MoMo, VNeID:

- **KHÔNG** Root · **KHÔNG** Shizuku · **KHÔNG** LSPosed
- **KHÔNG** `AccessibilityService` (Trợ năng)
- **KHÔNG** `SYSTEM_ALERT_WINDOW` (Vẽ đè màn hình / Overlay)
- **KHÔNG** `REQUEST_INSTALL_PACKAGES` (Tải OTA sạch qua trình duyệt hệ thống)
- **KHÔNG** `READ_SMS`, **KHÔNG** `QUERY_ALL_PACKAGES`, **KHÔNG** GPS, **KHÔNG** máy chủ thu thập dữ liệu
- Luôn ở dạng **thu gọn mặc định**, không tự bung che màn hình, **mọi tính năng đều có công tắc Bật/Tắt riêng**

---

## ✨ Điểm mới nổi bật trên `v2.9.0`

- **Mã Preset (`HF2:`) & Xuất ảnh Flex Card PNG:** Chia sẻ toàn bộ cấu hình đảo (icon, màu nhấn, kiểu đồng hồ, hình động) chỉ bằng một đoạn mã ngắn `HF2:...` hoặc ảnh **Flex Card 1080×1350 OLED** lưu thẳng vào `Pictures/HyperFlow` để đăng TikTok / Facebook / Telegram. Khi nhập có thể dán nguyên bình luận chứa mã — không bao giờ đụng tới danh sách app riêng tư.
- **Đảo OTP 1 chạm & Biến động số dư ngân hàng *(tùy chọn, mặc định TẮT)*:** Tự nhận diện mã OTP & biến động số dư (`+500k` / `-120k`) hoàn toàn trong RAM, không lưu ổ cứng, tự ẩn sau `15s / 20s / 30s`, hỗ trợ chế độ che số tiền (`+***`) và ẩn clipboard (`EXTRA_IS_SENSITIVE`) khi bấm Sao chép.
- **Nâng cấp Đảo Sạc HyperCharge:** Thanh tiến trình `ProgressStyle` gốc Android 16/17 đổi màu theo ngưỡng nhiệt độ pin, chấm đánh dấu mốc bảo vệ `80% / 85% / 90%`, ước tính thời gian đầy pin, công tắc **trễ 4 giây khi cắm sạc** để không chồng lên hiệu ứng sạc gốc Xiaomi, kèm dòng đo trực tiếp `V · mA → W` để kiểm chứng hệ số `1x / 2x` cho máy pin kép.
- **Cập nhật OTA qua GitHub Releases:** Tự động kiểm tra bản mới (12 giờ/lần, có công tắc bật/tắt), xem danh sách thay đổi và tải APK trực tiếp qua trình duyệt.

---

## 🚀 Các tính năng chính

| Nhóm tính năng | Chi tiết |
|---|---|
| **Tin nhắn & Trả lời nhanh** | Hỗ trợ Zalo, Messenger, TikTok, Telegram, WhatsApp, Discord… Hiện avatar bo tròn, số tin chưa đọc và trả lời nhanh trực tiếp từ đảo. |
| **Cuộc gọi VoIP** | Hiển thị đồng hồ đếm thời gian gọi + nút Loa ngoài / Tắt mic / Kết thúc cho Zalo, Messenger, Telegram… (tự bỏ qua gọi SIM gốc để không trùng HyperIsland hệ thống). |
| **Đặt xe & Giao hàng** | Theo dõi trực tiếp Grab, Xanh SM, Be, TADA, ShopeeFood, Ahamove với thanh lộ trình màu hãng, biển số và thời gian dự kiến. |
| **Thông số & Bảo vệ Pin/Nhiệt** | Hiện `% Pin`, công suất sạc `W` (1x/2x), nhiệt độ `°C`, tốc độ mạng, RAM trống, thời tiết Open-Meteo (không cần GPS), cảnh báo đầy pin `80–100%` & quá nhiệt `41–45°C`. |
| **Studio tùy biến OLED** | 4 kiểu đồng hồ Canvas `144×144`, 20 icon vector + chữ tùy chỉnh + ảnh PNG, bảng màu nhấn + mã `#HEX`, 3 kiểu hình động trên viên thuốc (*Sóng âm*, *Nhịp thở*, *Vòng xoay*). |
| **Quay màn hình HEVC** | Ghi hình H.265/HEVC `60 / 90 / 120 fps` trực tiếp từ Đảo hoặc ô Cài đặt nhanh (QS Tile), hỗ trợ thu âm hệ thống / micro, lưu vào `Movies/HyperFlow`. |

---

## 📱 Yêu cầu hệ thống

- Điện thoại **Xiaomi / Redmi / POCO** chạy **HyperOS 3 / 4**
- **Android 15 – 17** *(khuyến nghị Android 16+ để sử dụng đầy đủ Live Updates gốc trên Hyper Island)*

---

## ⚙️ Hướng dẫn cài đặt nhanh

1. Tải file `HyperFlow-vX.Y.Z.apk` mới nhất trong mục **[Releases](https://github.com/dd552xx3-hub/hyperflow-releases/releases/latest)** và cài đặt.
2. Mở **HyperFlow** → bấm cấp các quyền chuẩn trong thẻ **Kiểm tra quyền & kết nối**:
   - **Quyền Thông báo** (`POST_NOTIFICATIONS`)
   - **Live Updates / Thông báo trực tiếp** (`POST_PROMOTED_NOTIFICATIONS`)
   - **Quyền đọc thông báo** *(chỉ cần khi dùng Đảo Tin nhắn, Cuộc gọi, Đặt xe hoặc OTP)*
3. Vào **Thông tin ứng dụng → Tiết kiệm pin** chọn **Không hạn chế** (và khóa app trong Đa nhiệm nếu HyperOS tự đóng nền).
4. Gạt **Bật nguồn HyperFlow** ở tab **Tổng quan** — hoặc thêm ô **HyperFlow** vào Trung tâm điều khiển để bật/tắt 1 chạm.

---

## ❓ Câu hỏi thường gặp

- **Có tốn pin không?**  
  Không. Mọi cảm biến và hình động tự dừng 100% khi tắt màn hình (`0%` đánh thức CPU qua đêm); tắt **Đảo Thông số máy** thì bình thường app chạy ở mức 0 thông báo nền, chỉ hiện khi cắm sạc hoặc có sự kiện.
- **Làm sao nhập Preset của người khác?**  
  Copy mã `HF2:...` (hoặc copy cả bình luận TikTok có chứa mã) → mở **HyperFlow → Studio → Nhập mã HF2:** → xem trước và bấm **Áp dụng Preset**.
- **Làm sao cập nhật bản mới?**  
  Mở tab **Tổng quan → Cập nhật OTA → Kiểm tra ngay**, hoặc theo dõi trực tiếp mục **[Releases](https://github.com/dd552xx3-hub/hyperflow-releases/releases)** tại đây.

---

*Đây là kho phát hành (Releases) chính thức của **HyperFlow**. Ứng dụng hoàn toàn miễn phí và không quảng cáo.*
