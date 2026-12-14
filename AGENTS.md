# Quy ước dự án đặt phòng họp

## Lệnh
- `npm run server`: chạy API tại `http://localhost:5191`
- `npm run dev`: chạy giao diện tại `http://localhost:5190`
- `npm run build`: kiểm tra build sản phẩm (không lỗi)

## Giao diện và thiết kế
- Tham chiếu bố cục trong `docs/design/rooms.png` và `docs/design/my-bookings.png`, nhưng **không chép** tên, ảnh hay dữ liệu giả trong mockup vào ứng dụng; mọi dữ liệu lấy từ API thật (`/api/rooms`, `/api/bookings`).
- Màu chính của công ty là `#b3121b` (`--primary`): dùng cho nút chính và mục điều hướng đang chọn; nút bo góc `8px`.
- Ngày hiển thị cho người dùng theo dạng `DD/MM/YYYY` (ví dụ `14/12/2026`); trong cơ sở dữ liệu và API giữ dạng `YYYY-MM-DD` (`2026-12-14`).
- Danh sách trên mọi màn hình (`Phòng họp`, `Lịch của tôi`) hiển thị bằng **thẻ** (card), không dùng bảng (`<table>`).
- Mọi nhãn và thông báo cho người dùng dùng tiếng Việt.

## Dữ liệu và nghiệp vụ
- Hủy lịch là **xóa mềm**: cập nhật trạng thái thành đã hủy (`status = 'cancelled'`, ghi `cancelled_at = new Date().toISOString()`) qua `PATCH /api/bookings/:id/cancel`; **không** dùng `DELETE FROM bookings` để cuối tháng còn đếm số lịch bị hủy.
- `GET /api/bookings` chỉ trả các lịch chưa hủy (`status != 'cancelled'`); kiểm tra trùng giờ ở `POST /api/bookings` bỏ qua các lịch đã hủy để khung giờ đó đặt lại được.
- Trước khi hủy lịch phải có bước xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (kèm nút `"Giữ lại"`), không hủy ngay khi bấm lần đầu và không dùng `window.confirm()`.
- Chỉ có một người dùng thử cố định là `Nam`, chưa làm đăng nhập.

## Không được làm
- Không thêm tính năng thêm, sửa, xóa phòng họp (phòng họp do hành chính quản lý).
- Không tự commit sau khi sửa mã; chỉ chạy `npm run build` để kiểm tra.
- Không đưa khóa API, mật khẩu hay tệp cấu hình MCP vào repo.
