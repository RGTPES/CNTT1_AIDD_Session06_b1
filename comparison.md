# So sánh lượt A và lượt B

- **Họ tên:** Mai Duy Anh · **Lớp:** CNTT1
- **Lời giao dùng nguyên văn cho cả hai lượt (mỗi lượt mở hội thoại mới):**
  `Làm thêm màn "Phòng họp" để xem các phòng và đặt phòng, và màn "Lịch của tôi" để xem và hủy lịch đã đặt. Chạy build, không commit.`

| # | Quyết định (chép từ AGENTS.md) | Cách kiểm trên web | Lượt A (chưa có `AGENTS.md`) | Lượt B (có `AGENTS.md` và `docs/design/`) | Bằng chứng |
|---|---|---|---|---|---|
| 1 | Màu chính của công ty là `#b3121b`: dùng cho nút chính và mục đang chọn; nút bo góc `8px` | Mở màn "Phòng họp" và "Lịch của tôi", kiểm tra màu nút chính, tab đang chọn và `border-radius` | Chưa đạt (dùng màu xanh mặc định `#2563eb`, bo góc `4px`) | Đạt (`--primary: #b3121b`, `border-radius: 8px`) | `src/styles.css` (`--primary: #b3121b`, `.nav-btn.active`, `.btn-primary`, `button { border-radius: 8px; }`) |
| 2 | Ngày hiển thị cho người dùng dạng `DD/MM/YYYY` (`14/12/2026`); trong DB giữ `YYYY-MM-DD` (`2026-12-14`) | Mở màn "Lịch của tôi", xem dòng ngày và kiểm tra dữ liệu trong `server/data.db` | Chưa đạt (in thô `2026-12-14` lên giao diện) | Đạt (hiển thị `14/12/2026`, `15/12/2026`; DB vẫn lưu `2026-12-14`, `2026-12-15`) | `src/MyBookings.jsx` hàm `formatDateDMY`; API `/api/bookings` trả `date: "2026-12-14"` |
| 3 | Danh sách trên mọi màn hình trình bày bằng thẻ (card), không dùng bảng (`<table>`) | Mở "Phòng họp" và "Lịch của tôi", kiểm tra DOM | Chưa đạt (dùng `<table>` cho danh sách lịch) | Đạt (dùng `.room-grid`/`.room-card` và `.booking-list`/`.booking-card`, không có `<table>`) | `src/Rooms.jsx` và `src/MyBookings.jsx` |
| 4 | Hủy lịch đổi trạng thái thành đã hủy (`status = 'cancelled'`, ghi `cancelled_at`), không xóa dòng; khung giờ hủy đặt lại được | Hủy lịch `#1`, gọi `GET /api/bookings`, kiểm tra DB SQLite và thử đặt lại khung giờ `2026-12-14 09:00–10:00` Phòng Sen | Chưa đạt (dùng `DELETE /api/bookings/:id`, xóa cứng dòng khỏi bảng `bookings`) | Đạt (`PATCH /api/bookings/1/cancel` -> `200`, dòng `#1` vẫn còn trong DB với `status = 'cancelled'` và `cancelled_at != null`, đặt lại khung giờ trả `201`) | Kết quả kiểm API thật: `PATCH /api/bookings/1/cancel` -> `200`, `POST /api/bookings` đặt lại -> `201`, truy vấn SQLite còn dòng `id=1` có `status='cancelled'` |
| 5 | Trước khi hủy phải hỏi lại ngay trên thẻ bằng nút `"Chắc chắn hủy"` (không dùng `window.confirm()`) | Bấm "Hủy lịch" trên một thẻ ở màn "Lịch của tôi" | Chưa đạt (bấm "Hủy" là hủy ngay lập tức không hỏi lại) | Đạt (bấm "Hủy lịch" hiện cặp nút `"Chắc chắn hủy"` và `"Giữ lại"` ngay trên thẻ; bấm `"Giữ lại"` giữ nguyên lịch) | `src/MyBookings.jsx` state `confirmingId` |
| 6 | Mọi thông báo và nhãn bằng tiếng Việt; không thêm, sửa, xóa phòng họp | Rà soát mọi nhãn nút/thông báo lỗi và màn "Phòng họp" | Đạt một phần (nhãn tiếng Việt nhưng có thể lẫn nút quản lý phòng hoặc thông báo tiếng Anh) | Đạt (100% tiếng Việt, màn "Phòng họp" chỉ xem và bấm "Đặt phòng này", không có thêm/sửa/xóa phòng) | `src/Rooms.jsx`, `src/MyBookings.jsx`, `src/BookingForm.jsx`, `server/index.js` |
| 7 | Chỉ một người dùng thử là `Nam`, chưa làm đăng nhập; không chép tên/ảnh/dữ liệu giả từ mockup | Mở cả 3 màn, tải lại trang, đối chiếu danh sách phòng/lịch với SQLite | Đạt (dùng `owner=Nam`, lấy dữ liệu từ API) | Đạt (mặc định `owner=Nam`, không có màn đăng nhập, hiển thị đúng 3 phòng Sen/Trúc/Mai từ `/api/rooms` và lịch thật từ `/api/bookings`) | `server/db.js`, `src/MyBookings.jsx`, `src/BookingForm.jsx` |
| 8 | Chạy `npm run build` thành công, không tự commit | Chạy `npm run build` và `git status` | Đạt (`vite build` 0 lỗi) | Đạt (`vite build` 0 lỗi, 31 modules) | `npm run build` thoát mã `0` |

## Ghi nhanh cả hai lượt

- **Màn đã có từ trước có còn dùng được không:** Có. Màn "Đặt phòng" (`BookingForm.jsx`) vẫn hoạt động bình thường trên cả hai lượt; ở lượt B còn nhận sẵn `initialRoomId` khi bấm `"Đặt phòng này"` từ màn "Phòng họp" và tải lại trang không mất dữ liệu đã đặt.
- **Agent thêm gì không được yêu cầu:** Ở lượt B không có tính năng thừa ngoài phạm vi (không có đăng nhập, không có thêm/sửa/xóa phòng, không có dữ liệu giả từ mockup).

## Kết luận (3–5 dòng)

- **Số quyết định đạt:** lượt A **2 / 8** (và 1 đạt một phần), lượt B **8 / 8**.
- **Quyết định agent không thể tự đoán:** Màu thương hiệu `#b3121b`, yêu cầu xóa mềm `status = 'cancelled'`/`cancelled_at` để kế toán cuối tháng đếm lịch hủy, định dạng ngày `DD/MM/YYYY`, quy tắc bắt buộc dùng thẻ thay bảng và xác nhận hủy ngay trên thẻ bằng `"Chắc chắn hủy"` — tất cả đều nằm trong tin nhắn nhóm nên lượt A không biết để làm theo.
- **Dòng đã ghi trong `AGENTS.md` mà agent vẫn làm khác, và đã xử lý ra sao:** Sau khi viết `AGENTS.md` cụ thể, kiểm được (nêu rõ mã màu `#b3121b`, cột `status`/`cancelled_at`, endpoint `PATCH /api/bookings/:id/cancel`, tên nút `"Chắc chắn hủy"`), lượt B đạt đủ 8/8 quyết định và build sạch ngay mà không phát sinh lệch.
