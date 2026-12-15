# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho đặt trong tối đa 14 ngày kể từ hôm nay; hôm nay được đặt và ngày thứ 14 được tính; ngày đã qua không được đặt.
- Không làm: hạn mức theo người; duyệt ngoại lệ.
- Không làm: màn quản trị.

## Hành vi
- Khi đặt phòng với ngày quá xa hoặc ngày đã qua, máy chủ từ chối.
- Khi từ chối một ngày quá xa, lời báo phải ghi rõ ngày xa nhất còn được đặt.
- Khi ngày đã qua, hệ thống cũng phải từ chối bằng lời báo phù hợp.
- Lịch đã đặt từ trước giữ nguyên, kể cả khi ngày đặt thuộc khoảng xa hơn 14 ngày.
- Các lịch đã đặt trước đó không bị hủy do giới hạn hiện tại.

## Trường hợp biên
- Ngày hiện tại nằm trong khoảng cho phép.
- Ngày thứ 14 kể từ hôm nay nằm trong khoảng cho phép.
- Ngày thứ 15 trở đi nằm ngoài khoảng cho phép.
- Mọi ngày trước hôm nay nằm ngoài khoảng cho phép.
- Máy chủ là nơi bắt buộc thực hiện kiểm tra giới hạn; giao diện có thể hiển thị hoặc hỗ trợ kiểm tra nhưng không thay thế việc từ chối ở máy chủ.
- Đổi lịch sang một ngày mới không được bổ sung quy tắc trong spec này; team-answers.md chưa chốt cách xử lý thay đổi ngày. Spec không suy rộng quy tắc đặt phòng mới sang thao tác này.

## Tiêu chí nghiệm thu
1. Với một ngày từ hôm nay đến ngày thứ 14, tính cả hai đầu mút, đặt phòng thành công.
2. Với một ngày trước hôm nay hoặc từ ngày thứ 15 trở đi, máy chủ từ chối đặt phòng.
3. Khi từ chối ngày quá xa, lời báo chứa ngày xa nhất còn được đặt.
4. Một lịch đã đặt từ trước vẫn giữ nguyên dù ngày đặt nằm xa hơn 14 ngày kể từ hôm nay.
