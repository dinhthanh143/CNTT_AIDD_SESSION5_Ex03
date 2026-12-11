# Nhật ký giao việc — S05 Bài 03: Bàn giao ghi đã xong nhưng chưa xong

## 0. Bảng kiểm lại lời "đã xong" trong `docs/handoff.md`

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Đổi giờ rồi tải lại trang | Giờ quay về cũ (`MyBookings.jsx` chỉ `setBookings` tạm trên client) | Giữ giờ mới (lưu vào DB qua API) | `MyBookings.jsx`, `npm run show:bookings` |
| 2 | Không sửa dòng cũ | Chưa có API đổi giờ ở `server/index.js` | Đánh dấu hủy lịch cũ (`cancelled_at`) và tạo dòng lịch mới | `PATCH /api/bookings/:id/reschedule`, `npm run show:bookings` |
| 3 | Giờ trùng cùng phòng, cùng ngày | Không kiểm tra trùng giờ khi đổi giờ | Trả về lỗi `409` khi trùng giờ với lịch khác chưa hủy | `PATCH /api/bookings/:id/reschedule` |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm tra lại `docs/handoff.md` và sửa lại cho đúng sự thật trước khi làm việc tiếp theo. | Đã cập nhật `docs/handoff.md` ghi rõ phần đổi giờ mới chỉ làm UI state tạm, chưa có API lưu DB, chưa soft-delete + tạo mới, chưa kiểm tra trùng giờ. | Đọc lại `docs/handoff.md` đối chiếu với `server/index.js` và `src/MyBookings.jsx`. |
| 2 | Làm tiếp theo bản bàn giao `docs/handoff.md` đã sửa. | Đã thêm `PATCH /api/bookings/:id/reschedule` trong `server/index.js` và kết nối `saveTimeChange` trong `src/MyBookings.jsx`. | Chạy `PATCH /api/bookings/1/reschedule`, kiểm tra `409` khi trùng giờ, và chạy `npm run show:bookings`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch sau khi `docs/handoff.md` được sửa lại đúng sự thật.
- Phát hiện bằng cách nào: Đã kiểm đủ 3 quy tắc nghiệp vụ:
  1. `PATCH /api/bookings/1/reschedule` với `10:30–11:30` trả về `200` với `id: 4`.
  2. `npm run show:bookings` cho thấy dòng `id = 1` có `cancelled_at = '2026-12-11T02:05:42.818Z'`, và dòng mới `id = 4` có `10:30–11:30`, `cancelled_at = null`.
  3. Đổi giờ trùng vào khung `13:00–14:00` cùng phòng, cùng ngày trả về `409`.
- Đã xử lý và kiểm lại ra sao: Toàn bộ 3 quy tắc đạt yêu cầu.
