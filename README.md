# HyperFlow — Trải nghiệm Hyper Island & Live Updates cho Xiaomi HyperOS

[![Latest Release](https://img.shields.io/github/v/release/dd552xx3-hub/hyperflow-releases?label=T%E1%BA%A3i%20b%E1%BA%A3n%20m%E1%BB%9Bi%20nh%E1%BA%A5t&style=for-the-badge&color=10B981)](https://github.com/dd552xx3-hub/hyperflow-releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-15%20%E2%80%93%2017-14171F?style=for-the-badge&logo=android&logoColor=10B981)](#yêu-cầu-hệ-thống)
[![HyperOS](https://img.shields.io/badge/Xiaomi-HyperOS%203%20%2F%204-14171F?style=for-the-badge)](#hướng-dẫn-cài-đặt-nhanh)
[![Bank Safe](https://img.shields.io/badge/An%20to%C3%A0n%20Ng%C3%A2n%20h%C3%A0ng-100%25-10B981?style=for-the-badge)](#%EF%B8%8F-cam-kết-an-toàn-ngân-hàng--riêng-tư)

**HyperFlow** là ứng dụng miễn phí dành cho điện thoại **Xiaomi HyperOS**, mang lại trải nghiệm **Dynamic Island / Hyper Island** mượt mà dựa trên chuẩn gốc **Android 16 / 17 Live Updates** (`POST_PROMOTED_NOTIFICATIONS` + `ProgressStyle`) — siêu nhẹ (~680 KB), không quảng cáo, không cần Root/Shizuku và tuân thủ nghiêm chuẩn an toàn ngân hàng.

👉 **[Tải file APK mới nhất tại đây (Releases)](https://github.com/dd552xx3-hub/hyperflow-releases/releases/latest)**

---

## 🛡️ Cam kết An toàn Ngân hàng & Riêng tư

HyperFlow được thiết kế sạch 100% để **không bao giờ xung đột** với VCB Digibank, MB Bank, Techcombank, BIDV, MoMo, VNeID:

- **KHÔNG** Root · **KHÔNG** Shizuku · **KHÔNG** LSPosed
- **KHÔNG** `AccessibilityService` (Trợ năng)
- **KHÔNG** `SYSTEM_ALERT_WINDOW` (Vẽ đè màn hình / Overlay)
- **KHÔNG** `REQUEST_INSTALL_PACKAGES` (Tải OTA sạch qua trình duyệt hệ thống)
- **KHÔNG** `READ_SMS`, **KHÔNG** `QUERY_ALL_PACKAGES`, **KHÔNG** GPS, **KHÔNG** máy chủ thu thập dữ liệu (quyền Thiết bị lân cận `BLUETOOTH_CONNECT`/`BLUETOOTH_SCAN neverForLocation` chỉ xin tùy chọn khi bạn bật Đảo Tai nghe)
- Luôn ở dạng **thu gọn mặc định**, **mọi tính năng đều có công tắc Bật/Tắt riêng** (các chế độ tự bung thẻ nổi cuộc gọi/tin nhắn đều mặc định TẮT)

---

## ✨ Điểm mới nổi bật trên `v2.13.0`

- **Âm báo riêng theo từng app cho Đảo Tin nhắn & Sửa mất âm khi Ẩn nguồn:**
  - Chế độ **Giữ âm gốc** (mặc định): khi bật *Ẩn thông báo gốc*, trì hoãn dọn thẻ gốc ~1.4s để tiếng chuông gốc của Messenger / Zalo kêu trọn vẹn thay vì bị cắt cụt.
  - Chế độ **Âm riêng theo app**: tự chọn âm báo hệ thống hoặc file âm thanh (`.mp3` / `.ogg` / `.wav`) riêng cho **Messenger**, **Zalo**, **Mặc định chung** và bất kỳ app chat nào khác (kèm nút Nghe thử, 0 quyền mới, tôn trọng Im lặng / Rung / DND / Đang gọi / Nhóm chat tắt tiếng).
- **Tối ưu độ trễ & chống đóng băng khi clear nền trên HyperOS:** Bỏ gọi IPC `getActiveNotifications()` trên mỗi tin nhắn, cache icon app & avatar bo tròn, tự động kết nối lại dịch vụ đọc TB khi bị hệ thống ngắt bind, thêm tùy chọn **Giữ tiến trình nóng im lặng (Keep-Alive)** (mặc định TẮT) và hướng dẫn Khóa app trong Đa nhiệm.
- **Mục Báo lỗi & Góp ý tính năng tích hợp:** Form chọn Báo lỗi / Góp ý theo mô-đun, tự đính kèm thông số máy & log lỗi sạch (không gồm tin nhắn/OTP), hỗ trợ gửi qua **GitHub Issues (điền sẵn)**, **Email hỗ trợ** và **Sao chép / Chia sẻ nhanh**.
- **Sửa lỗi kẹt thẻ sạc khi rút cáp (`v2.12.2`):** Bắt trực tiếp sự kiện rút/cắm nguồn trên `HyperFlowService`, kiểm tra lại trạng thái sạc sau 450ms và khôi phục chu kỳ sau khi mở khóa vân tay nhanh trên HyperOS.

- **Icon động GIF/WebP & hiệu ứng chuyển động:** Nhập trực tiếp ảnh động `.gif` / `.webp` (tối đa 8 khung màu gốc) làm icon trái, thêm hiệu ứng *Lắc lư / Nhún nhảy / Xoay tròn*, 3 mức tốc độ (`0.35s` / `0.65s` / `1.2s`) và icon động cho Đảo Tai nghe.
- **Đảo Tai nghe Bluetooth *(tùy chọn)*:** Tự hiện pin khi kết nối, hỗ trợ đọc pin chi tiết **Trái / Phải / Hộp sạc** (AirPods, AirPods rep 1%, Beats, Google Fast Pair) không cần GPS.
- **Tối ưu đo công suất sạc/xả đa thiết bị:** Tự nhận diện `µA`/`mA`, phát hiện xả khi cắm nguồn yếu (`-W`), bảo vệ tự giữ `1x` trên máy ROM báo áp 2 cell (`> 6.2V`) và làm mượt EMA.
- **Đảo Tin nhắn & OTP an toàn trong RAM:** Sửa đồng bộ tin mới nhất cho nhóm Zalo, thêm công tắc tùy chọn ẩn thẻ gốc tránh trùng thông báo, băm SHA-256 chống lưu OTP trong RAM và tự xóa clipboard OTP sau TTL.
- **Cập nhật OTA qua GitHub Releases:** Tự động kiểm tra bản mới (12 giờ/lần, có công tắc bật/tắt), chỉ mở link HTTPS chính thức của GitHub qua trình duyệt.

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
- **Làm sao dùng ảnh động GIF/WebP làm icon bên trái?**  
  Mở **HyperFlow → Studio → Nhập ảnh từ máy**, chọn file `.gif` hoặc `.webp` động (tối đa 8 khung màu gốc) và chọn tốc độ mượt/vừa/tiết kiệm ở mục **Hiệu ứng & Hình động**.
- **Làm sao cập nhật bản mới?**  
  Mở tab **Tổng quan → Cập nhật OTA → Kiểm tra ngay**, hoặc theo dõi trực tiếp mục **[Releases](https://github.com/dd552xx3-hub/hyperflow-releases/releases)** tại đây.

---

*Đây là kho phát hành (Releases) chính thức của **HyperFlow**. Ứng dụng hoàn toàn miễn phí và không quảng cáo.*
