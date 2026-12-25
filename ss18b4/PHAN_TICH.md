# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu vào | Kết quả bình thường | Trường hợp bẫy |
|---|---|---|---|
| Xem bưu cục | Danh sách tên và bưu phẩm | Tên từng bưu cục cùng số bưu phẩm | Không sửa dữ liệu |
| Nhận bưu phẩm | Số bưu cục, mã và giờ dạng chuỗi | Mã chuẩn hóa và tên bưu cục | Kiểm tra lần lượt bưu cục, mã, trùng mã, giờ hợp lệ, giờ không sớm hơn bưu phẩm cuối |
| Xem bảng kê | Danh sách các bưu cục đã xếp | Bảng kê mới tăng theo giờ và tổng phép so sánh | Rỗng trả list rỗng và 0; giờ bằng nhau giữ bưu cục trước; dữ liệu nguồn không đổi |
| Lọc khung giờ | Giờ bắt đầu và kết thúc HH:MM | Bưu phẩm trong khoảng đóng | Giờ ngược báo Giờ bắt đầu không được muộn hơn giờ kết thúc; không có kết quả thì menu báo rõ |
| Thoát | Lựa chọn menu | In lời tạm biệt | Lựa chọn khác 1 đến 5 báo lỗi và tiếp tục |

## 2. Luồng chương trình

Mã giả

Tạo danh sách bưu cục mẫu
Lặp menu đến khi chọn thoát
Khi nhận bưu phẩm, kiểm tra từng trường theo thứ tự đề bài rồi mới thêm vào cuối bưu cục
Khi xem bảng kê, gọi merge_all và in các dòng cùng số phép so sánh
Khi lọc, kiểm tra hai giờ, trộn bảng kê rồi giữ các dòng trong khoảng kể cả hai đầu
Bắt lỗi dữ liệu, in thông báo và quay lại menu

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

merge_all bắt đầu bằng bảng kê rỗng. Với từng bưu cục theo thứ tự danh sách, gọi merge_two giữa kết quả hiện tại và danh sách bưu cục đó. merge_two dùng hai chỉ số; so giờ, lấy bên trái khi giờ bằng nhau, rồi nối phần còn lại.

Lưu đồ dạng chữ

Bắt đầu với kết quả rỗng và số so sánh bằng 0
Còn bưu cục thì trộn kết quả hiện tại với bưu cục đó
Cộng số so sánh của lần trộn
Còn bưu cục thì lặp lại
Hết bưu cục thì trả bảng kê và tổng so sánh

Chạy tay trên dữ liệu mẫu

| Bưu cục vừa trộn | Kết quả sau lần trộn | So sánh lần này | Tổng so sánh |
|---|---|---:|---:|
| Cầu Giấy | VP1001 07:10, VP1004 08:40, VP1007 10:05 | 0 | 0 |
| Hà Đông | VP1001 07:10, VP1002 07:10, VP1004 08:40, VP1005 09:00, VP1007 10:05 | 4 | 4 |
| Long Biên | VP1003 06:55, VP1001 07:10, VP1002 07:10, VP1004 08:40, VP1006 08:40, VP1005 09:00, VP1007 10:05, VP1008 11:30 | 7 | 11 |

## 4. Quy định cùng giờ

Trong merge_two, điều kiện left[i][0] <= right[j][0] chỉ so giờ. Dấu bằng lấy bên trái. merge_all trộn bưu cục theo thứ tự đầu vào, nên kết quả bên trái đã chứa các bưu cục đứng trước. Vì thế cùng giờ, bưu cục có thứ tự nhỏ hơn luôn được giữ trước.

## 5. Chi phí khi có k bưu cục

Với k bưu cục, mỗi bưu cục có m bưu phẩm, trộn tuần tự phải đưa qua kết quả lần lượt có kích thước 2m, 3m, đến km. Tổng số phần tử được chép cỡ m nhân tổng từ 2 đến k, tức xấp xỉ k bình phương nhân m chia 2. Tổng dữ liệu là N bằng km, nên cách tuần tự có thể chép cỡ N nhân k phần tử.

Một cách giảm chi phí là trộn theo cặp cân bằng như merge sort: ở mỗi tầng, mỗi bưu phẩm chỉ được chép một lần, có khoảng log k tầng, tổng cỡ N log k. Có thể mô tả thêm cách dùng heap lấy phần tử nhỏ nhất trong k bưu cục.
