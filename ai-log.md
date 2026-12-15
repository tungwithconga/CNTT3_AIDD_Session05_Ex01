# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đối chiếu màn "Lịch của tôi" trong `ex01/app` với 5 quyết định thiết kế trong `docs/design-decisions.md` và sửa đúng các chỗ lệch trong `MyBookings.jsx` và `styles.css`. | Agent đã đối chiếu đủ 5 quyết định, sửa `src/MyBookings.jsx` (chuyển bảng thành thẻ, format ngày/giờ, thêm nút xác nhận "Chắc chắn hủy" trên thẻ, thêm trạng thái rỗng kèm nút "Đặt phòng") và xóa CSS `.booking-table`, `.btn-cancel` trong `src/styles.css`. | Chạy `npm run build` (build sạch), chạy `npm run server` và `npm run dev` tại `http://localhost:5190`, kiểm tra code và bấm thử từng chức năng. |

## 2. Bảng đối chiếu năm quyết định thiết kế

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là (theo `docs/design-decisions.md`) | Bằng chứng |
|---|---|---|---|---|
| 1 | Kiểu danh sách | Bảng (`<table className="booking-table">`) | Hiển thị bằng thẻ (`.booking-list`, `.booking-card`), không dùng bảng | `ex01/app/src/MyBookings.jsx` |
| 2 | Định dạng ngày & giờ | Ngày dạng `2026-12-14`, giờ dạng `09:00 - 10:00` | Ngày dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"` | `ex01/app/src/MyBookings.jsx` |
| 3 | Màu chính & bo góc nút | Nút Hủy dùng `.btn-cancel` màu xanh `#1d4ed8`, bo góc `2px` | Màu chính `#b3121b` (`--primary`), nút bo góc `8px` | `ex01/app/src/styles.css` |
| 4 | Xác nhận hủy lịch | Bấm "Hủy" là hủy ngay lập tức, không có bước xác nhận | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()` | `ex01/app/src/MyBookings.jsx` |
| 5 | Trạng thái không có lịch | Chỉ hiện `<p>Không có dữ liệu.</p>` | Hiện lời nhắn `"Bạn chưa có lịch đặt phòng nào."` và nút `"Đặt phòng"` | `ex01/app/src/MyBookings.jsx` |

## 3. Một chỗ agent làm lệch hoặc làm thiếu (Giải thích)

- **Lệch gì:** Agent trước đó dựng màn "Lịch của tôi" không tuân theo `docs/design-decisions.md`: dùng `<table>` thay vì thẻ, hiển thị ngày/giờ thô (`YYYY-MM-DD` và ` - `), ghi đè CSS `.btn-cancel` thành màu xanh `#1d4ed8` bo góc `2px`, bấm Hủy là xóa luôn không có bước xác nhận trên thẻ, và khi rỗng chỉ hiện chữ "Không có dữ liệu." mà thiếu nút "Đặt phòng".
- **Phát hiện bằng cách nào:** Mở `ex01/app/src/MyBookings.jsx` và `ex01/app/src/styles.css` đối chiếu từng dòng với 5 quyết định trong `ex01/app/docs/design-decisions.md`.
- **Đã xử lý và kiểm lại ra sao:** Giao agent sửa `MyBookings.jsx` và `styles.css` theo đúng `docs/design-decisions.md`, chạy `npm run build` thành công, và kiểm tra lại cả 5 quyết định (bao gồm bấm "Hủy" -> hiện "Chắc chắn hủy" / "Không", và trạng thái rỗng -> hiện lời nhắn + nút "Đặt phòng").
