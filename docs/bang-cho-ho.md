# Bảng chỗ hở và kết quả rà soát Spec (`booking-window.md`)

Tài liệu này ghi lại quá trình tự đọc và lập bảng chỗ hở trước khi hỏi agent, đối chiếu kết quả rà soát của agent ở hội thoại mới, và các quyết định tự chốt kèm lý do cá nhân cho những điểm `docs/team-answers.md` chưa nêu rõ.

---

## 1. Bảng chỗ hở tự đọc (trước khi hỏi agent)

Đối chiếu bản spec gốc `docs/specs/booking-window.md` với các điều đã chốt trong `docs/team-answers.md`:

| STT | Câu trong spec (bản gốc) | Loại (bỏ ngỏ / tự thêm / đổi điều đã chốt / thiếu) | Chốt lại thế nào |
|---|---|---|---|
| 1 | `Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.` (Mục Phạm vi) | Đổi điều đã chốt | Sửa thành tối đa **14 ngày** kể từ hôm nay, tính cả hôm nay và ngày thứ 14; ngày đã qua không được đặt. |
| 2 | `Nếu muốn, thêm màn quản trị để đổi số ngày.` (Mục Phạm vi) | Đổi điều đã chốt (kèm tự thêm tùy chọn) | Bỏ hoàn toàn tùy chọn làm màn quản trị; đưa rõ *"Không làm: màn quản trị"* vào danh sách Không làm. |
| 3 | `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` (Mục Hành vi) | Đổi điều đã chốt & Thiếu | Ghi rõ **máy chủ** phải từ chối (không chỉ chặn trên màn hình); khi từ chối ngày quá xa, lời báo phải **ghi rõ ngày xa nhất còn đặt được**. |
| 4 | `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` (Mục Hành vi) | Bỏ ngỏ (nói hai đường) | Chốt một phương án duy nhất theo `team-answers.md`: **giữ nguyên** lịch đã đặt từ trước, không bị hủy kể cả khi xa hơn 14 ngày. |
| 5 | `Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` (Mục Trường hợp biên) | Bỏ ngỏ (nói hai đường) | Chốt rõ: ngày thứ 14 **được tính** (nằm trong khoảng cho phép); từ ngày thứ 15 trở đi nằm ngoài khoảng cho phép. |
| 6 | `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` (Mục Trường hợp biên) | Tự thêm | Loại bỏ quy tắc tự suy diễn này khỏi spec; ghi rõ `team-answers.md` chưa chốt quy tắc cho thao tác đổi lịch/đổi giờ nên spec không tự suy rộng. |
| 7 | `Giới hạn được kiểm ở màn Đặt phòng.` (Mục Trường hợp biên) | Đổi điều đã chốt | Sửa thành máy chủ là nơi bắt buộc thực hiện kiểm tra giới hạn; giao diện chỉ hỗ trợ hiển thị hoặc kiểm tra phụ trợ, không thay thế việc từ chối ở máy chủ. |
| 8 | `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` (Mục Tiêu chí nghiệm thu) | Bỏ ngỏ & Thiếu | Thay cụm mơ hồ `"xử lý hợp lý"` bằng tiêu chí đo lường được; bổ sung đầy đủ tiêu chí cho ngày hôm nay, ngày thứ 14 (ranh giới cho phép), ngày thứ 15 (ranh giới bị từ chối), ngày đã qua (đường sai), nội dung lời báo và giữ nguyên lịch cũ. |

---

## 2. Đối chiếu kết quả nhờ agent duyệt ở hội thoại mới

Sau khi tự lập bảng trên, tôi mở một hội thoại mới (subagent độc lập) và nhờ agent đối chiếu bản spec gốc với `docs/team-answers.md`.

### 2.1. Chỗ agent tìm thêm được
- **Nguy cơ lệch 1 ngày (off-by-one):** Agent chỉ ra cụm *"14 ngày kể từ hôm nay, tính cả ngày thứ 14"* có thể gây hiểu nhầm giữa `today + 14` (tổng 15 ngày lịch) và `today + 13` (14 ngày tính cả hôm nay) nếu không viết rõ mốc ngày thứ 14 được tính và ngày thứ 15 bị từ chối.
- **Múi giờ xác định "hôm nay":** Agent lưu ý spec chưa nói rõ "hôm nay" tính theo múi giờ máy chủ hay trình duyệt.
- **Khung giờ đã qua trong ngày hôm nay & đối tượng áp dụng:** Agent chỉ ra câu *"Hôm nay đặt được"* chưa nói rõ trường hợp đặt hôm nay nhưng chọn giờ đã trôi qua, và chưa nêu rõ giới hạn 14 ngày có áp dụng chung cho mọi vai trò hay không.

### 2.2. Chỗ agent bỏ sót hoặc báo nhầm
- **Báo nhầm chiều đối chiếu (phân loại sai "Tự thêm"):** Agent xếp *"Lời báo ghi rõ ngày xa nhất còn đặt được"* và *"Máy chủ phải từ chối"* vào nhóm *"Tự thêm (có trong `team-answers.md` nhưng Spec gốc chưa đặt ra)"*. Đây là nhận định ngược: `team-answers.md` là tập hợp các điều đã chốt của team (nguồn chuẩn), nên spec gốc thiếu hoặc viết khác đi phải được xếp là **Thiếu** hoặc **Đổi điều đã chốt**, không phải `team-answers.md` "tự thêm".
- **Đề xuất giữ lại nội dung tự thêm của spec gốc:** Agent đề xuất giữ lại câu *"Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi"* từ spec gốc. Tuy nhiên `team-answers.md` không hề chốt quy tắc này; việc giữ lại sẽ vi phạm nguyên tắc spec không được tự thêm quy tắc chưa chốt.
- **Bổ sung ngoài phạm vi:** Agent tự gợi ý thêm quy định cho tính năng đặt lịch lặp (recurring booking) dù bài toán hiện tại không đề cập đến tính năng này.

---

## 3. Các chỗ chưa có câu trả lời trong `team-answers.md` — Tự chốt và lý do

| STT | Tình huống chưa có trong `team-answers.md` | Quyết định tự chốt | Lý do cá nhân vì sao chốt như vậy |
|---|---|---|---|
| 1 | Thao tác đổi lịch / đổi giờ của một lịch đã đặt | Không bổ sung quy tắc miễn kiểm tra hay chặn; ghi rõ trong spec là `team-answers.md` chưa chốt nên không suy rộng. | Trong spec gốc có câu tự thêm *"Đổi giờ một lịch không cần kiểm giới hạn"*. Nếu giữ câu này mà không hỏi lại team, dev có thể cho phép sửa luôn lịch cũ vượt 14 ngày hoặc bỏ qua kiểm tra không mong muốn. Không tự bịa quy tắc khi chưa có xác nhận là an toàn nhất để tránh làm sai nghiệp vụ. |
| 2 | Mốc ranh giới chính xác giữa ngày thứ 14 và ngày thứ 15 | Ghi tách bạch từng mốc trong Trường hợp biên và Tiêu chí nghiệm thu: hôm nay được phép, ngày thứ 14 nằm trong khoảng cho phép, từ ngày thứ 15 trở đi nằm ngoài khoảng cho phép. | `team-answers.md` nhấn mạnh **tính cả** ngày thứ 14. Việc tách rõ hai dòng "ngày thứ 14 được phép" và "ngày thứ 15 bị từ chối" giúp dev và QA không bị nhầm lẫn lệch 1 ngày (off-by-one) khi cài đặt điều kiện `>` hay `>=`. |
| 3 | Lời báo khi người dùng chọn ngày đã qua | Yêu cầu hệ thống từ chối ở máy chủ với lời báo phù hợp, tách riêng với trường hợp ngày quá xa (chỉ trường hợp quá xa mới bắt buộc ghi ngày xa nhất còn được đặt). | Ngày đã qua không thể "chỉ ngày xa nhất còn đặt được" như lỗi vượt quá 14 ngày vì sẽ gây hiểu nhầm cho người dùng. Tách riêng lời báo giúp thông báo đúng ngữ cảnh lỗi mà vẫn bám sát `team-answers.md`. |
| 4 | Đặt lịch lặp (recurring booking) hoặc múi giờ chi tiết | Không đưa thêm quy tắc đặt lịch lặp hay múi giờ phức tạp vào spec hiện tại. | Bài toán chỉ giới hạn phạm vi đặt phòng theo `team-answers.md` và không có yêu cầu về lịch lặp hay đa múi giờ. Đưa thêm vào spec sẽ làm phình phạm vi và tự thêm yêu cầu ngoài điều đã chốt. |
