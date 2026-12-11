# Bàn giao: đổi giờ lịch đặt phòng

## Đã xong
- Giao diện đổi giờ ở màn "Lịch của tôi" (`MyBookings.jsx`): đã có form chọn giờ mới và validate cơ bản (`editEndTime > editStartTime`), nhưng hiện chỉ cập nhật state tạm trên trình duyệt (`setBookings`), chưa gọi API.

## Chưa xong (Cần làm ngay trước khi làm ô tìm kiếm)
- Backend chưa có API đổi giờ (`PATCH /api/bookings/:id/reschedule`).
- Đổi giờ chưa lưu vào cơ sở dữ liệu (tải lại trang bị quay về giờ cũ).
- Chưa thực hiện soft-delete lịch cũ (`cancelled_at`) và tạo dòng lịch mới.
- Chưa kiểm tra trùng giờ cùng phòng, cùng ngày khi đổi giờ.

## Quyết định đã chốt
- Đổi giờ phải được lưu vào cơ sở dữ liệu.
- Không sửa dòng cũ: đánh dấu hủy lịch cũ (`cancelled_at`) và tạo lịch mới.
- Giờ trùng cùng phòng, cùng ngày (với các lịch khác chưa hủy) thì báo lỗi `409`.

## Việc tiếp theo
1. Hoàn thiện API và kết nối frontend cho chức năng đổi giờ theo đúng 3 quy tắc trên.
2. Sau khi kiểm đủ 3 quy tắc mới làm ô tìm kiếm cho danh sách ở màn "Lịch của tôi".
