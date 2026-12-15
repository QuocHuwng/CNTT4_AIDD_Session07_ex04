# Phân tích và Rà soát Spec `booking-window.md` (Ex04)

Tài liệu đối chiếu:
- Spec gốc: `docs/specs/booking-window.md`
- Điều đã chốt: `docs/team-answers.md`

---

## 1. Bảng tự phân tích ban đầu (trước khi nhờ AI đánh giá)

| Nhóm vấn đề | Vị trí trong spec gốc | Nội dung phát hiện | Lý do / Đối chiếu `team-answers.md` |
|---|---|---|---|
| **Đổi điều đã chốt** | Phạm vi (dòng 7) | Ghi *"chỉ cho đặt trong khoảng một tháng tới"* | Nhóm đã chốt **14 ngày** kể từ hôm nay, không phải 1 tháng. |
| **Đổi điều đã chốt** | Phạm vi (dòng 9) | Ghi *"Nếu muốn, thêm màn quản trị để đổi số ngày"* | Nhóm đã chốt **Không làm màn quản trị**. |
| **Đổi điều đã chốt** | Hành vi (dòng 13) | Ghi lịch đặt trước vượt giới hạn *"sẽ bị hủy hoặc giữ nguyên"* | Nhóm đã chốt **giữ nguyên**, kể cả khi xa hơn 14 ngày. |
| **Đổi điều đã chốt** | Trường hợp biên (dòng 16) | Ghi ngày cuối cùng *"có thể được tính hoặc không"* | Nhóm đã chốt **tính cả ngày thứ 14**. |
| **Đổi điều đã chốt** | Hành vi (dòng 12) & Trường hợp biên (dòng 18) | Chỉ ghi *"web từ chối"* và *"kiểm ở màn Đặt phòng"* | Nhóm đã chốt **máy chủ phải từ chối**, không chỉ chặn trên màn hình. |
| **Bỏ ngỏ** | Phạm vi (dòng 9) | Cụm từ *"Nếu muốn"* | Không chốt rõ có làm hay không. |
| **Bỏ ngỏ** | Hành vi (dòng 12) | Cụm từ *"báo lỗi phù hợp"* | Không chỉ rõ nội dung thông báo lỗi cần hiện gì. |
| **Bỏ ngỏ** | Hành vi (dòng 13) | Cụm từ *"bị hủy hoặc giữ nguyên"* | Để ngỏ hai hành vi trái ngược nhau. |
| **Bỏ ngỏ** | Trường hợp biên (dòng 16) | Cụm từ *"có thể được tính hoặc không"* | Không chốt biên trên là đóng (`<= 14`) hay mở (`< 14`). |
| **Bỏ ngỏ** | Tiêu chí nghiệm thu (dòng 22) | Cụm từ *"hệ thống xử lý hợp lý"* | Mơ hồ, không kiểm thử được. |
| **Tự thêm** | Phạm vi (dòng 9) | Tự thêm ý tưởng *"màn quản trị để đổi số ngày"* | Ngoài phạm vi và trái trực tiếp quyết định của nhóm. |
| **Tự thêm** | Trường hợp biên (dòng 17) | Tự nêu *"Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi"* | Không có trong `team-answers.md`, cần tự quyết định rõ ràng. |
| **Thiếu** | Hành vi / Trường hợp biên | Thiếu quy định rõ **"Hôm nay đặt được"** | Đã chốt trong `team-answers.md`: *"Hôm nay đặt được. Ngày đã qua thì không."* |
| **Thiếu** | Hành vi | Thiếu yêu cầu **"Lời báo ghi rõ ngày xa nhất còn đặt được"** | Đã chốt trong `team-answers.md`. |
| **Thiếu** | Hành vi / Kỹ thuật | Thiếu quy định **máy chủ từ chối** khi gọi API trực tiếp | Đã chốt trong `team-answers.md`. |
| **Thiếu** | Phạm vi (Không làm) | Thiếu ghi **"màn quản trị đổi số ngày"** vào mục Không làm | Cần khóa phạm vi rõ ràng. |
| **Thiếu** | Tiêu chí nghiệm thu | Thiếu các ca kiểm thử cụ thể (Cho trước – Khi – Thì) cho ngày hôm nay, ngày thứ 14, ngày thứ 15, ngày đã qua, lịch cũ > 14 ngày, và gọi API trực tiếp | Spec gốc chỉ có 2 gạch đầu dòng chung chung. |

---

## 2. Kết quả đánh giá độc lập từ hội thoại AI mới

Hội thoại AI độc lập (không nhìn thấy bảng phân tích trên) đã đánh giá `booking-window.md` đối chiếu với `team-answers.md` và trả về:

### 4 nhóm vấn đề AI độc lập phát hiện
- **Đổi điều đã chốt (5 điểm):**
  1. Dòng 7: "một tháng tới" thay vì **14 ngày** kể từ hôm nay.
  2. Dòng 9: Đề xuất thêm màn quản trị đổi số ngày, trái với "Không làm màn quản trị".
  3. Dòng 13: "sẽ bị hủy hoặc giữ nguyên" thay vì **giữ nguyên** lịch đã đặt từ trước.
  4. Dòng 16: "có thể được tính hoặc không" thay vì **tính cả ngày thứ 14**.
  5. Dòng 12 & 18: Chỉ nói "web từ chối" / "kiểm ở màn Đặt phòng", thiếu/trái với yêu cầu **máy chủ phải từ chối**.
- **Bỏ ngỏ (5 điểm):** "Nếu muốn" (dòng 9), "báo lỗi phù hợp" (dòng 12), "bị hủy hoặc giữ nguyên" (dòng 13), "có thể được tính hoặc không" (dòng 16), "hệ thống xử lý hợp lý" (dòng 22).
- **Tự thêm (3 điểm):**
  1. Dòng 9: Màn quản trị đổi số ngày.
  2. Dòng 17: Quy tắc đổi giờ không cần kiểm giới hạn.
  3. Dòng 8: "Không làm: hạn mức theo người; duyệt ngoại lệ" (không có trong `team-answers.md`).
- **Thiếu (6 điểm):**
  1. Kiểm tra phía máy chủ.
  2. Yêu cầu lời báo ghi rõ ngày xa nhất còn đặt được.
  3. Khẳng định ngày hôm nay đặt được.
  4. Mục "Không làm màn quản trị" trong danh sách Không làm.
  5. Tiêu chí nghiệm thu kiểm thử được cho từng kịch bản biên.
  6. Quy định về **múi giờ / cách tính "hôm nay"** và xử lý khi đổi ngày.

### Câu hỏi chưa có câu trả lời mà AI độc lập nêu ra
1. Múi giờ & mốc chuyển ngày ("hôm nay" tính theo UTC+7, giờ máy chủ hay trình duyệt?).
2. Đặt khung giờ đã qua trong ngày hôm nay có bị từ chối không?
3. Đổi ngày / đổi giờ / đổi phòng cho lịch đã có (đặc biệt lịch cũ > 14 ngày) xử lý thế nào?
4. Định dạng ngày xa nhất trong lời báo lỗi, nội dung lời báo ngày đã qua, và mã HTTP trả về (`400` hay `422`)?
5. Đặt lịch lặp (nếu có) áp dụng giới hạn thế nào?
6. Xác nhận phạm vi "Không làm" (`hạn mức theo người`, `duyệt ngoại lệ`).

---

## 3. So sánh kết quả AI độc lập với bảng phân tích ban đầu

- **Điểm trùng khớp:** Cả hai đều phát hiện đầy đủ 5 điểm *Đổi điều đã chốt*, 5 điểm *Bỏ ngỏ*, 2 điểm *Tự thêm* chính (màn quản trị, đổi giờ), và 5 điểm *Thiếu* cốt lõi từ `team-answers.md`.
- **Điểm AI tìm thêm được:**
  - Phát hiện thêm vấn đề tiềm ẩn chưa được trả lời trong `team-answers.md`: **múi giờ tính ngày "hôm nay"**, **định dạng ngày hiển thị trong lời báo lỗi**, **mã HTTP máy chủ trả về**, và **khung giờ đã qua trong ngày hôm nay**.
- **Điểm AI bỏ sót:**
  - Không đối chiếu với bối cảnh thực tế của ứng dụng Đặt phòng họp hiện có (quy ước định dạng ngày hiển thị `Thứ ..., DD/MM`, dữ liệu API `YYYY-MM-DD`, ứng dụng chỉ có tính năng Đổi giờ, không có Đổi ngày hay Đặt lịch lặp).
- **Điểm AI đánh giá chưa chính xác / hơi thừa:**
  - Xếp dòng 8 (`Không làm: hạn mức theo người; duyệt ngoại lệ`) vào nhóm "Tự thêm" theo nghĩa tiêu cực là chưa hợp lý: đây là câu rào phạm vi giúp đội phát triển không làm lan man, nên giữ lại.
  - Câu hỏi về "đổi phòng" và "đặt lịch lặp" nằm ngoài chức năng thực tế của hệ thống hiện tại nên không cần đưa vào spec này.

---

## 4. Quyết định cuối cùng cho các vấn đề chưa có câu trả lời (kèm lý do)

| Vấn đề chưa có câu trả lời | Quyết định chốt | Lý do |
|---|---|---|
| Cách tính "hôm nay" và múi giờ | Tính theo **ngày hiện tại ở múi giờ máy chủ (giờ Việt Nam UTC+7)**, so sánh theo chuỗi ngày `YYYY-MM-DD`. | Đồng nhất giữa máy chủ và giao diện, không bị người dùng lách bằng cách chỉnh đồng hồ trình duyệt. |
| Khung giờ đã qua trong ngày hôm nay | **Không chặn theo giờ** trong ngày hôm nay; chỉ kiểm tra điều kiện ngày `hôm nay <= ngày đặt <= hôm nay + 14 ngày`. | Đúng sát quyết định *"Hôm nay đặt được. Ngày đã qua thì không"* và không tự thêm nghiệp vụ ngoài phạm vi spec. |
| Đổi giờ một lịch đã đặt từ trước (kể cả lịch > 14 ngày) | **Cho phép đổi giờ** mà không kiểm lại giới hạn 14 ngày vì ngày không đổi. | Phù hợp với quyết định giữ nguyên lịch đã đặt từ trước và chức năng hiện có chỉ đổi khung giờ trong cùng ngày. |
| Định dạng ngày trong lời báo lỗi & mã lỗi API | API trả `400` với `{ error: "..." }`; lời báo vượt giới hạn ghi rõ ngày xa nhất theo định dạng dễ đọc `DD/MM/YYYY` (ví dụ: `"Chỉ được đặt phòng trước tối đa 14 ngày (xa nhất đến 29/12/2026)."`). Ngày đã qua báo: `"Không thể đặt phòng cho ngày đã qua."` | Rõ ràng, nhất quán với cấu trúc API hiện tại của dự án (`400` + `{error}`) và người dùng đọc biết ngay mốc cuối cùng đặt được. |
| Giữ mục "Không làm" bổ sung | **Giữ nguyên** `"hạn mức theo người; duyệt ngoại lệ"` và **bổ sung** `"màn quản trị đổi số ngày; kiểm tra khung giờ đã qua trong ngày hôm nay"`. | Khóa chặt phạm vi, tránh hiểu nhầm hoặc phát sinh công việc ngoài kế hoạch. |
