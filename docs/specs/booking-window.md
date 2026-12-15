# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- **Làm:**
  - Chỉ cho phép đặt phòng từ **hôm nay** đến **tối đa 14 ngày kể từ hôm nay (tính cả ngày thứ 14)**.
  - Kiểm tra và từ chối ở **cả máy chủ (API `POST /api/bookings`) lẫn giao diện màn Đặt phòng**.
  - Hiển thị lời báo lỗi tiếng Việt rõ ràng; khi vượt quá 14 ngày, lời báo phải **ghi rõ ngày xa nhất còn đặt được** (định dạng `DD/MM/YYYY`).
- **Không làm:**
  - Không làm màn quản trị để đổi số ngày giới hạn.
  - Không làm hạn mức đặt phòng theo người.
  - Không làm quy trình duyệt ngoại lệ.
  - Không kiểm tra/chặn theo khung giờ đã qua trong cùng ngày hôm nay.

## Hành vi
1. Ngày **"hôm nay"** được xác định theo ngày hiện tại ở múi giờ máy chủ (giờ Việt Nam UTC+7), so sánh theo ngày lịch (`YYYY-MM-DD`).
2. Khoảng ngày hợp lệ khi tạo lịch đặt phòng mới: `hôm nay <= ngày đặt <= hôm nay + 14 ngày` (tính cả ngày hôm nay và ngày thứ 14).
3. Nếu người dùng chọn ngày nhỏ hơn hôm nay (ngày đã qua):
   - Máy chủ từ chối với mã `400` và thông báo: `"Không thể đặt phòng cho ngày đã qua."`
   - Giao diện hiển thị lời báo lỗi tương ứng và không tạo lịch mới.
4. Nếu người dùng chọn ngày lớn hơn `hôm nay + 14 ngày`:
   - Máy chủ từ chối với mã `400` và thông báo ghi rõ ngày xa nhất còn đặt được, ví dụ (khi hôm nay là `15/12/2026`, ngày xa nhất là `29/12/2026`):
     `"Chỉ được đặt phòng trước tối đa 14 ngày (xa nhất đến 29/12/2026)."`
   - Giao diện hiển thị nguyên văn lời báo lỗi này và không tạo lịch mới.
5. **Lịch đã đặt từ trước** (có sẵn trong cơ sở dữ liệu trước khi áp dụng quy tắc, kể cả khi ngày đặt xa hơn 14 ngày): **giữ nguyên**, không bị hủy và vẫn hiển thị bình thường ở "Lịch của tôi".

## Trường hợp biên
- **Biên dưới hợp lệ (ngày hôm nay):** `ngày đặt = hôm nay` → hợp lệ, cho phép đặt phòng.
- **Biên dưới không hợp lệ (hôm qua):** `ngày đặt = hôm nay - 1 ngày` → máy chủ và giao diện từ chối, không lưu bản ghi mới.
- **Biên trên hợp lệ (đúng ngày thứ 14):** `ngày đặt = hôm nay + 14 ngày` → hợp lệ (tính cả ngày thứ 14), cho phép đặt phòng.
- **Biên trên không hợp lệ (ngày thứ 15):** `ngày đặt = hôm nay + 15 ngày` → máy chủ và giao diện từ chối, lời báo ghi rõ ngày `hôm nay + 14 ngày`.
- **Gọi API trực tiếp bỏ qua giao diện:** Gửi `POST /api/bookings` với ngày đã qua hoặc ngày thứ 15 → máy chủ vẫn trả `400` kèm thông báo lỗi tương ứng và không thêm bản ghi vào cơ sở dữ liệu.
- **Đổi giờ lịch hiện có:** Thao tác đổi giờ (`PATCH /api/bookings/:id/reschedule`) không làm thay đổi ngày nên không bị chặn bởi giới hạn 14 ngày, kể cả với lịch đặt từ trước có ngày xa hơn 14 ngày.

## Tiêu chí nghiệm thu
*(Giả sử ngày hiện tại của máy chủ là `2026-12-15`, nên ngày xa nhất còn đặt được là `2026-12-29`.)*

1. **TC1 – Đặt phòng vào ngày hôm nay (hợp lệ biên dưới)**
   - **Cho trước:** Hôm nay là `2026-12-15`; phòng `"Phòng Sen"` trống khung `10:00–11:00` ngày `2026-12-15`.
   - **Khi:** Người dùng mở màn "Đặt phòng", chọn `Phòng Sen`, ngày `2026-12-15`, giờ `10:00–11:00`, nhập tiêu đề `"Họp nhanh"` và bấm đặt phòng.
   - **Thì:** Máy chủ trả `201`, lịch `"Họp nhanh"` được lưu vào cơ sở dữ liệu và xuất hiện trên màn "Lịch của tôi".

2. **TC2 – Đặt phòng vào ngày đã qua (không hợp lệ biên dưới)**
   - **Cho trước:** Hôm nay là `2026-12-15`.
   - **Khi:** Người dùng gửi yêu cầu đặt phòng cho ngày `2026-12-14` (`hôm nay - 1 ngày`) trên màn "Đặt phòng".
   - **Thì:** Hệ thống từ chối, hiển thị lời báo `"Không thể đặt phòng cho ngày đã qua."`, không có bản ghi mới trong cơ sở dữ liệu.

3. **TC3 – Đặt phòng đúng ngày thứ 14 (hợp lệ biên trên)**
   - **Cho trước:** Hôm nay là `2026-12-15`; phòng `"Phòng Trúc"` trống khung `09:00–10:00` ngày `2026-12-29` (`hôm nay + 14 ngày`).
   - **Khi:** Người dùng đặt `Phòng Trúc` ngày `2026-12-29`, giờ `09:00–10:00`, tiêu đề `"Tổng kết năm"`.
   - **Thì:** Máy chủ trả `201`, lịch được lưu thành công và hiển thị ở "Lịch của tôi".

4. **TC4 – Đặt phòng ngày thứ 15 (không hợp lệ biên trên)**
   - **Cho trước:** Hôm nay là `2026-12-15`.
   - **Khi:** Người dùng đặt phòng cho ngày `2026-12-30` (`hôm nay + 15 ngày`) trên màn "Đặt phòng".
   - **Thì:** Hệ thống từ chối, hiển thị lời báo ghi rõ ngày xa nhất `29/12/2026` (`"Chỉ được đặt phòng trước tối đa 14 ngày (xa nhất đến 29/12/2026)."`), không có bản ghi mới trong cơ sở dữ liệu.

5. **TC5 – Gọi API trực tiếp vượt giới hạn 14 ngày hoặc ngày đã qua (kiểm tra phía máy chủ)**
   - **Cho trước:** Hôm nay là `2026-12-15`.
   - **Khi:** Gửi trực tiếp `POST /api/bookings` với `date: "2026-12-30"` (và một lần khác với `date: "2026-12-14"`), không qua giao diện web.
   - **Thì:** Máy chủ trả mã `400` với thông báo lỗi tương ứng (lần `2026-12-30` có chứa `29/12/2026`), và số lượng bản ghi trong bảng `bookings` không tăng.

6. **TC6 – Lịch đã đặt từ trước vượt quá 14 ngày vẫn giữ nguyên**
   - **Cho trước:** Trong cơ sở dữ liệu đã có sẵn một lịch chưa hủy của `Nam` với ngày `2027-01-20` (xa hơn 14 ngày so với `2026-12-15`).
   - **Khi:** Mở màn "Lịch của tôi" và kiểm tra dữ liệu trong bảng `bookings`.
   - **Thì:** Lịch ngày `2027-01-20` vẫn giữ nguyên (`cancelled_at = null`), hiển thị bình thường và không bị tự động hủy.
