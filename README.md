# S05 Bài 06 — Bàn giao sơ sài làm mất lịch sử

## 1. Phân tích vấn đề
Tệp bàn giao ban đầu `app/docs/handoff.md` chỉ có một dòng (*"Đang làm dở chức năng đổi giờ, giao diện ổn rồi. Làm tiếp nhé."*), hoàn toàn thiếu quyết định nghiệp vụ mà chị Linh đã chốt (không sửa dòng cũ, phải đánh dấu `cancelled_at` cho lịch cũ và tạo lịch mới). Do đó hội thoại sau đã viết `UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?` trong `app/server/index.js` — giao diện nhìn vẫn đúng nhưng khung giờ `09:00–10:00` cũ bị ghi đè và biến mất khỏi lịch sử.

## 2. Bảng kiểm tra trước & sau khi sửa

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là (sau khi sửa) | Bằng chứng |
|---|---|---|---|---|
| 1 | Số dòng sau khi đổi giờ | Không tăng (vẫn 3 dòng) | Tăng thêm 1 dòng (từ 3 lên 4 dòng) | `evidence/01-before-fix-reschedule.txt` & `evidence/02-after-fix-verification.txt` (`npm run show:bookings`) |
| 2 | Dòng lịch cũ (`09:00–10:00`) | Bị ghi đè thành `10:30–11:30`, `cancelled_at = null`, mất dấu lịch 09:00 | Giữ nguyên `09:00–10:00` và có timestamp ISO-8601 ở cột `cancelled_at` | `evidence/02-after-fix-verification.txt` (`id = 1`) |
| 3 | Dòng lịch mới | Không được tạo mới, giữ nguyên `id = 1` | Tạo dòng mới (`id = 4`) với `10:30–11:30`, `cancelled_at = null`, trả về trong `{ok: true, booking}` | `evidence/02-after-fix-verification.txt` (mục 2 & mục 6) |
| 4 | Danh sách hiển thị (`GET /api/bookings`) | Chỉ hiện giờ mới (do ghi đè) | Chỉ hiện dòng mới (`id = 4`), ẩn dòng cũ đã hủy (`id = 1`) | `evidence/02-after-fix-verification.txt` (mục 3) |
| 5 | Đổi sang khung giờ bị trùng | Trả `409`, không đổi dòng cũ | Trả `409` (`Phòng đã có người đặt trong giờ này`), **không hủy dòng cũ** (`cancelled_at` vẫn `null`) và **không tạo dòng mới** | `evidence/02-after-fix-verification.txt` (mục 5 & mục 6) |

## 3. Các thay đổi đã thực hiện
- **[`app/docs/handoff.md`](./app/docs/handoff.md):** Viết lại đầy đủ 6 mục bắt buộc: *Mục tiêu, Đã xong, Còn lại, Quyết định đã chốt (quy tắc của chị Linh + hợp đồng API + transaction), Bước tiếp, Cách kiểm*.
- **[`app/server/index.js`](./app/server/index.js):** Sửa nhánh `PATCH /api/bookings/:id/reschedule` theo đúng bản bàn giao:
  - Giữ nguyên kiểm tra đầu vào (`400`), tồn tại (`404`) và kiểm tra trùng giờ trên các lịch `cancelled_at IS NULL AND id != ?` (`409`).
  - Thực hiện trong SQLite transaction (`BEGIN` / `COMMIT` / `ROLLBACK`): cập nhật `cancelled_at = new Date().toISOString()` cho dòng cũ và `INSERT` dòng mới với `startTime`, `endTime` mới.
  - Truy vấn bản ghi mới theo `lastInsertRowid` và trả `200` `{ok: true, booking}` để `app/src/MyBookings.jsx` tự động cập nhật state sang `id` mới.

## 4. Bằng chứng kiểm thử & Nhật ký
- [`evidence/01-before-fix-reschedule.txt`](./evidence/01-before-fix-reschedule.txt) — Trước khi sửa: `id = 1` bị ghi đè mất lịch `09:00–10:00`, số dòng giữ nguyên 3.
- [`evidence/02-after-fix-verification.txt`](./evidence/02-after-fix-verification.txt) — Sau khi sửa: kiểm đủ cả 2 kịch bản (đổi giờ thành công `id = 1 -> id = 4` giữ nguyên lịch sử; đổi sang giờ trùng trả `409` không hủy nhầm `id = 4`).
- [`ai-log.md`](./ai-log.md) — Nhật ký giao việc và xử lý sai lệch.

## 5. Hướng dẫn chạy và kiểm tra lại
```powershell
cd app
npm install
npm run server
# Mở cửa sổ terminal thứ 2 tại thư mục app:
npm run dev
# Xem dữ liệu SQLite:
npm run show:bookings
```
Web chạy tại `http://localhost:5190`, API chạy tại `http://localhost:5191`.
