# Nhật ký AI

## 2026-12-15

### Nhiệm vụ

* So sánh `doc/specs/booking-window.md` với `docs/team-answers.md`.
* Sửa tài liệu đặc tả (spec) để thiết lập giới hạn đặt phòng rõ ràng và không mâu thuẫn với quyết định đã chốt.

### Thay đổi

* Giới hạn đặt phòng được sửa thành tối đa 14 ngày kể từ hôm nay, tính cả ngày thứ 14.
* Bỏ yêu cầu thêm màn hình quản trị để thay đổi số ngày.
* Thêm quy tắc: hôm nay đặt được; ngày đã qua không đặt được.
* Yêu cầu máy chủ từ chối đặt phòng, không chỉ chặn trên giao diện.
* Yêu cầu thông báo lỗi "ngày quá xa" phải chỉ rõ ngày xa nhất còn đặt được.
* Giữ nguyên lịch đã đặt từ trước, kể cả lịch xa hơn 14 ngày.
* Loại bỏ quy tắc suy rộng về việc dời lịch sang ngày mới; ghi rõ thao tác này chưa được team chốt.
* Bỏ câu mơ hồ "xử lý hợp lý" và thay bằng các tiêu chí nghiệm thu đo lường được.

### Kiểm tra

* Đã đọc lại `booking-window.md` sau khi sửa.
* Đã kiểm tra lại với các quyết định trong `team-answers.md`.
* Không thấy thay đổi nào tạo ra yêu cầu trái với quyết định đã chốt.