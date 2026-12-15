# Nhật ký sử dụng AI – Ex04 (Spec còn bỏ ngỏ quyết định)

## 1. Công cụ AI đã sử dụng
- Antigravity AI Agent (mô hình Gemini) cho phiên làm việc chính và **một phiên hội thoại AI độc lập mới** (`research` subagent, tách biệt hoàn toàn ngữ cảnh) để đánh giá chéo `docs/specs/booking-window.md`.

## 2. Mục tiêu từng lần sử dụng AI
1. **Lần 1 – Đánh giá độc lập spec ở hội thoại AI mới:** Đưa hai tệp `docs/specs/booking-window.md` và `docs/team-answers.md` cho một phiên AI độc lập phân loại các vấn đề theo 4 nhóm (*Bỏ ngỏ*, *Tự thêm*, *Đổi điều đã chốt*, *Thiếu*) và liệt kê các điểm chưa có câu trả lời.
2. **Lần 2 – So sánh kết quả AI với bảng tự phân tích ban đầu:** Tổng hợp điểm AI tìm thêm được, điểm AI bỏ sót và điểm AI đánh giá chưa sát bối cảnh hệ thống, ghi vào `docs/spec-review.md`.
3. **Lần 3 – Chỉnh sửa `docs/specs/booking-window.md` theo quyết định cuối cùng:** Loại bỏ toàn bộ từ ngữ nước đôi, khôi phục đủ 6 điều đã chốt trong `team-answers.md`, chốt các điểm chưa có câu trả lời và viết lại tiêu chí nghiệm thu kiểm thử được.
4. **Lần 4 – Đối chiếu lại và xuất minh chứng:** Kiểm tra `git diff` và đối chiếu từng dòng với `docs/team-answers.md` để xác nhận không viết code và không làm sai lệch bất kỳ quyết định nào.

## 3. Prompt quan trọng đã sử dụng
- **Prompt cho hội thoại AI độc lập:** *"Hãy đọc `ex04/docs/specs/booking-window.md` và `ex04/docs/team-answers.md`. Đánh giá độc lập bản spec và phân loại tất cả các vấn đề phát hiện được thành đúng 4 nhóm: Bỏ ngỏ, Tự thêm, Đổi điều đã chốt, Thiếu; kèm danh sách câu hỏi chưa có câu trả lời trong `team-answers.md`. Không chỉnh sửa bất kỳ tệp nào."*
- **Prompt chỉnh sửa spec:** *"Chỉnh sửa `docs/specs/booking-window.md` theo đúng 6 điều đã chốt trong `docs/team-answers.md` và các quyết định cuối cùng trong `docs/spec-review.md`. Không viết code, không thay đổi chức năng dự án."*

## 4. Kết quả AI trả về
- Phiên AI độc lập trả về bảng 4 nhóm gồm 5 lỗi *Đổi điều đã chốt*, 5 lỗi *Bỏ ngỏ*, 3 lỗi *Tự thêm*, 6 lỗi *Thiếu*, cùng 6 câu hỏi mở (múi giờ, khung giờ đã qua trong ngày hôm nay, đổi ngày/giờ/phòng, định dạng ngày báo lỗi & mã HTTP, lịch lặp, phạm vi Không làm).
- Phiên làm việc chính đã cập nhật `docs/specs/booking-window.md` với 6 tiêu chí nghiệm thu theo mẫu Cho trước – Khi – Thì rõ ràng.

## 5. Những nội dung AI đề xuất đúng, sai hoặc cần điều chỉnh
- **Đúng:** Bắt trọn toàn bộ 5 mâu thuẫn trực tiếp với `team-answers.md`, toàn bộ từ ngữ nước đôi ("Nếu muốn", "phù hợp", "hợp lý", "có thể được tính hoặc không", "bị hủy hoặc giữ nguyên"), và chỉ ra thêm vấn đề múi giờ / định dạng ngày lỗi / mã HTTP.
- **Sai / Chưa sát thực tế cần điều chỉnh:**
  - AI độc lập xếp mục `"Không làm: hạn mức theo người; duyệt ngoại lệ"` vào nhóm *Tự thêm* theo hướng nghi ngờ, nhưng thực tế đây là câu rào phạm vi hữu ích nên cần giữ lại.
  - AI độc lập nêu câu hỏi về *"đổi phòng"* và *"đặt lịch lặp"*, vốn không tồn tại trong hệ thống Đặt phòng họp hiện có nên đã lược bỏ khi chốt spec.

## 6. Những file đã được AI tạo hoặc chỉnh sửa
- Tạo mới: `.gitignore`
- Tạo mới: `docs/spec-review.md`
- Chỉnh sửa: `docs/specs/booking-window.md`
- Tạo mới: `evidence/01-spec-diff.png`, `evidence/02-spec-vs-team-answers.png`
- Tạo mới: `ai-log.md`
- *(Không tạo hay chỉnh sửa bất kỳ tệp mã nguồn nào.)*

## 7. Các quyết định do người thực hiện đưa ra
- Mốc **"hôm nay"** tính theo múi giờ máy chủ (UTC+7), so sánh theo ngày `YYYY-MM-DD`.
- **Không chặn khung giờ đã qua** trong ngày hôm nay để bám sát quyết định *"Hôm nay đặt được. Ngày đã qua thì không"*.
- **Cho phép đổi giờ** trên lịch đã có (kể cả lịch đặt từ trước > 14 ngày) vì ngày không đổi.
- Máy chủ trả mã **`400`** với `{ error: "..." }`; lỗi vượt 14 ngày ghi rõ ngày xa nhất dạng `DD/MM/YYYY`; lỗi ngày đã qua ghi `"Không thể đặt phòng cho ngày đã qua."`.
- Giữ `"hạn mức theo người; duyệt ngoại lệ"` và bổ sung `"màn quản trị đổi số ngày; kiểm tra khung giờ đã qua trong ngày hôm nay"` vào mục **Không làm**.

## 8. Kết quả kiểm thử / đối chiếu thực tế
- Đã đọc lại toàn bộ `docs/specs/booking-window.md` sau chỉnh sửa và đối chiếu từng mục với `docs/team-answers.md`:
  1. Xa nhất 14 ngày, tính cả ngày thứ 14 → **Khớp**.
  2. Hôm nay đặt được, ngày đã qua thì không → **Khớp**.
  3. Lịch đặt từ trước > 14 ngày giữ nguyên → **Khớp**.
  4. Máy chủ phải từ chối, không chỉ chặn trên màn hình → **Khớp**.
  5. Lời báo ghi rõ ngày xa nhất còn đặt được → **Khớp**.
  6. Không làm màn quản trị → **Khớp**.
- Xác nhận không có từ ngữ bỏ ngỏ nào còn sót lại và không có mã nguồn nào bị thay đổi.

## 9. Các lỗi phát hiện và cách xử lý
- **Lỗi trong spec gốc:** 5 điểm đổi điều đã chốt, 5 điểm bỏ ngỏ, 2 điểm tự thêm (1 điểm trái quyết định là màn quản trị), 6 điểm thiếu.
- **Cách xử lý:** Lập bảng phân tích, đối chiếu chéo với hội thoại AI độc lập, chốt mọi quyết định còn mở và viết lại hoàn chỉnh `docs/specs/booking-window.md`.

## 10. Kết quả cuối cùng
- Hoàn tất bản spec `docs/specs/booking-window.md` rõ ràng, nhất quán 100% với `docs/team-answers.md`, không còn quyết định bỏ ngỏ, kèm đầy đủ tài liệu phân tích `docs/spec-review.md`, `ai-log.md` và ảnh minh chứng trong `evidence/`.
