# Nhật ký giao việc — S05 Bài 06 (Bàn giao sơ sài làm mất lịch sử)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Đề bài / Yêu cầu [Cơ bản] Bàn giao sơ sài làm mất lịch sử ...` (gửi đề Bài 06 yêu cầu kiểm tra `ex06/app`, lập bảng kiểm và viết lại `docs/handoff.md` đủ 6 mục) | Phân tích hiện trạng `ex06/app` (chỉ ra `PATCH /api/bookings/:id/reschedule` đang `UPDATE` đè dòng cũ), lập bảng kiểm tra 5 mục và đề xuất bản viết lại `docs/handoff.md` đủ 6 mục (Mục tiêu, Đã xong, Còn lại, Quyết định đã chốt, Bước tiếp, Cách kiểm). | Đối chiếu với `server/index.js`, `src/MyBookings.jsx` và quy tắc của chị Linh trong đề bài, sau đó xác nhận `bắt đầu`. |
| 2 | `bắt đầu` | Kiểm tra dữ liệu ban đầu bằng `npm run show:bookings` (3 dòng, `id = 1` là `09:00–10:00`) và cập nhật `ex06/app/docs/handoff.md` đủ 6 mục. | Đọc lại toàn bộ 50 dòng trong `ex06/app/docs/handoff.md`, xác nhận đầy đủ quyết định nghiệp vụ, hợp đồng API và 2 kịch bản kiểm. |
| 3 | `https://github.com/nguyenbabie1/CNTT4_AIDD_Session05_Ex06.git đẩy lên đây` -> `xác nhận` | Khởi tạo Git trong `ex06/` và push mốc mới chỉ cập nhật `docs/handoff.md` (commit `205ee63`) lên GitHub. | Khi chấm lần 1 đạt 28/100 do mới push bản bàn giao, chưa thực hiện bước sửa `server/index.js` theo bản bàn giao và thiếu `ai-log.md`, `evidence/`, `README.md`. |
| 4 | Gửi nhận xét chấm lần 1 -> `BẮT ĐẦU` | Tái hiện và lưu bằng chứng lỗi ghi đè trước khi sửa (`evidence/01-before-fix-reschedule.txt`); sửa `PATCH /api/bookings/:id/reschedule` trong `server/index.js` sang SQLite transaction (`BEGIN`/`COMMIT`/`ROLLBACK`) đánh dấu `cancelled_at` dòng cũ + `INSERT` dòng mới và trả `booking` mới (`id` mới); chạy kiểm chứng đủ cả 2 kịch bản (thành công + trùng giờ `409`) kèm `npm run show:bookings`; lưu `evidence/02-after-fix-verification.txt`, viết `ai-log.md` và `README.md`. | Kiểm tra output 2 kịch bản trong `evidence/02-after-fix-verification.txt` và bảng `npm run show:bookings`: `id = 1` giữ nguyên `09:00–10:00` với `cancelled_at`, `id = 4` có `10:30–11:30` và sau khi thử đổi sang giờ trùng (`409`) thì `id = 4` vẫn giữ nguyên `cancelled_at = null`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Ở lần nộp đầu tiên (commit `205ee63`), mới hoàn thành phần viết lại `docs/handoff.md` mà chưa thực hiện phần sửa `server/index.js` theo bản bàn giao, đồng thời chưa bổ sung `ai-log.md`, `evidence/` và `README.md`. Ngoài ra, khi chạy tái hiện lỗi lần đầu ở cổng mặc định `5191`, API trả `404` vì cổng `5191` đang bị tiến trình server của `ex02/app` chiếm dụng.
- **Phát hiện bằng cách nào:** Phát hiện qua nhận xét chấm lần 1 (28/100) và qua kết quả kiểm tra tiến trình cổng `5191` (`Get-NetTCPConnection -LocalPort 5191`).
- **Đã xử lý và kiểm lại ra sao:**
  1. Cho phép `server/index.js` đọc `process.env.PORT || 5191` (vẫn mặc định `5191` khi chạy bình thường) để kiểm thử độc lập trên cổng `5198` mà không xung đột tiến trình khác.
  2. Tái hiện lỗi `UPDATE` ghi đè trước khi sửa và lưu log vào `evidence/01-before-fix-reschedule.txt`.
  3. Sửa `PATCH /api/bookings/:id/reschedule` trong `server/index.js` đúng theo `docs/handoff.md` (transaction hủy dòng cũ + tạo dòng mới, giữ nguyên dòng cũ khi gặp trùng giờ `409`).
  4. Chạy kiểm chứng cả 2 kịch bản (đổi giờ thành công & đổi sang giờ bị trùng), đối chiếu `npm run show:bookings` và lưu toàn bộ bằng chứng vào `evidence/02-after-fix-verification.txt`.
