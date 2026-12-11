# Bàn giao — Chức năng đổi giờ đặt phòng (`ex06/app`)

## 1. Mục tiêu
Hoàn thiện chức năng **đổi giờ lịch đặt phòng** (`PATCH /api/bookings/:id/reschedule`) sao cho vẫn lưu giữ đầy đủ lịch sử các khung giờ đã đặt trước đó để lễ tân và kế toán có thể tra cứu lại khi cần.

## 2. Đã xong
- **Database (`server/db.js`):** Bảng `bookings` đã có cột `cancelled_at TEXT` (tự động `ALTER TABLE` nếu `data.db` cũ chưa có).
- **Hủy lịch (`PATCH /api/bookings/:id/cancel`):** Đã cài đặt soft-delete (ghi `cancelled_at`), `GET /api/bookings` và `POST /api/bookings` đều đã lọc `cancelled_at IS NULL`.
- **Giao diện (`src/MyBookings.jsx`):** Đã có nút "Đổi giờ", form chọn `Từ` / `Đến`, validate giờ hợp lệ, gọi `PATCH /api/bookings/:id/reschedule` và cập nhật danh sách bằng `result.booking` trả về.
- **API đổi giờ (`server/index.js`):** Đã có route `PATCH /api/bookings/:id/reschedule`, đã kiểm tra đầu vào (`400`), tồn tại (`404`) và trùng khung giờ (`409`).

## 3. Còn lại
- **Sửa logic lưu khi đổi giờ trong `server/index.js` (`PATCH /api/bookings/:id/reschedule`):** Hiện tại đang dùng `UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?` làm mất lịch sử giờ cũ. Cần sửa sang cơ chế **hủy dòng cũ + tạo dòng mới**.
- **Đảm bảo tính toàn vẹn dữ liệu (atomic):** Nếu có lỗi hoặc trùng giờ (`409`), dòng cũ tuyệt đối không bị đánh dấu hủy và không tạo dòng mới.

## 4. Quyết định đã chốt
- **Quy tắc nghiệp vụ (Chị Linh đã chốt):** Đổi giờ **không được sửa trực tiếp dòng cũ**. Phải giữ nguyên `start_time`/`end_time` của dòng cũ, ghi thời điểm hủy ISO-8601 vào `cancelled_at` của dòng cũ, và chèn (`INSERT`) một dòng lịch mới với khung giờ mới (`cancelled_at` là `NULL`).
- **Hợp đồng API (`PATCH /api/bookings/:id/reschedule`):**
  - Input: `{ startTime, endTime }`.
  - Trả `400` nếu thiếu giờ hoặc `endTime <= startTime`.
  - Trả `404` nếu `id` không tồn tại hoặc đã bị hủy (`cancelled_at IS NOT NULL`).
  - Trả `409` (`{ error: 'Phòng đã có người đặt trong giờ này' }`) nếu khung giờ mới trùng với bất kỳ lịch nào khác cùng phòng, cùng ngày, chưa hủy (`cancelled_at IS NULL` và `id != id hiện tại`). **Trong trường hợp `409`, không sửa dòng cũ và không thêm dòng mới.**
  - Trả `200` với `{ ok: true, booking }` trong đó `booking` là **bản ghi mới vừa tạo** (mang `id` mới) theo đúng cấu trúc `BOOKING_SELECT` để `src/MyBookings.jsx` thay thế card cũ bằng card mới (nhờ vậy các thao tác Đổi giờ / Hủy lịch tiếp theo sẽ gọi đúng `id` mới).
- **Transaction:** Thực hiện cập nhật `cancelled_at` dòng cũ và `INSERT` dòng mới trong cùng một SQLite transaction (`BEGIN` / `COMMIT`, `ROLLBACK` nếu lỗi).

## 5. Bước tiếp
1. Mở `server/index.js`, tìm nhánh `PATCH /api/bookings/:id/reschedule`.
2. Giữ nguyên phần validate (`400`), kiểm tra tồn tại (`404`) và kiểm tra trùng giờ (`409` với `cancelled_at IS NULL AND id != ?`).
3. Thay câu lệnh `UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?` bằng transaction:
   - `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL` (dùng `new Date().toISOString()`).
   - `INSERT INTO bookings (room_id, owner, title, date, start_time, end_time) VALUES (?, ?, ?, ?, ?, ?)` sao chép `room_id`, `owner`, `title`, `date` từ bản ghi cũ, cùng `startTime`, `endTime` mới.
   - Lấy bản ghi mới theo `lastInsertRowid` bằng `BOOKING_SELECT` và trả về `200` với `{ ok: true, booking }`.
4. Kiểm tra lại `src/MyBookings.jsx` xem có cần chỉnh gì không (hiện tại đã thay `item.id === id ? result.booking : item` nên sẽ tự nhận `id` mới).

## 6. Cách kiểm
Chạy `npm run server` (và `npm run dev` nếu kiểm trên UI) trong `ex06/app`, sau đó kiểm đủ 2 kịch bản:

1. **Kịch bản đổi giờ thành công:**
   - Xem dữ liệu trước khi đổi: `npm run show:bookings` (ghi nhận số dòng ban đầu, ví dụ 3 dòng; `id = 1` là `09:00–10:00`).
   - Đổi giờ lịch `id = 1` sang `10:30–11:30` (qua UI "Lịch của tôi" → "Đổi giờ" → "Lưu giờ" hoặc `PATCH /api/bookings/1/reschedule`).
   - Chạy `npm run show:bookings`:
     - Số dòng **tăng thêm 1** (thành 4 dòng).
     - Dòng `id = 1` vẫn giữ `09:00–10:00` và cột `cancelled_at` có timestamp.
     - Có thêm dòng mới (`id = 4`) với `10:30–11:30` và `cancelled_at` là `null`.
   - Tải lại `GET /api/bookings` / giao diện "Lịch của tôi": chỉ thấy lịch mới `10:30–11:30`, không thấy lịch cũ `09:00–10:00`.
2. **Kịch bản đổi sang giờ bị trùng:**
   - Tạo thêm một lịch cùng Phòng Sen (`roomId = 1`), ngày `2026-12-14`, giờ `15:00–16:00` (hoặc dùng 2 lịch cùng phòng/ngày).
   - Thử đổi giờ lịch `id = 4` sang `15:00–16:00` (hoặc `15:30–16:30`).
   - Kết quả phải trả `409` với thông báo *"Phòng đã có người đặt trong giờ này"*.
   - Chạy `npm run show:bookings`: số dòng **không đổi**, dòng `id = 4` vẫn giữ nguyên giờ `10:30–11:30` và `cancelled_at` vẫn là `null`.
