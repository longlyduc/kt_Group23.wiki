# GIỚI THIỆU INSPECTION TRONG KIỂM THỬ PHẦN MỀM.
Thanh tra mã nguồn là 1 tập hợp các thủ tục và các kỹ thuật dò lỗi cho việc đọc các nhóm mã lệnh. Một nhóm kiểm duyệt thường gồm 4 người. Một trong số đó đóng vai trò là người điều tiết – một lập trình viên lão luyện và không được là tác giả của chương trình và phải không quen với các chi tiết của chương trình. Người điều tiết có nhiệm vụ: phân phối nguyên liệu và lập lịch cho các buổi kiểm duyệt, chỉ đạo phiên làm việc, ghi lại tất cả các lỗi được tìm thấy và đảm bảo là các lỗi sau đó được sửa. Thành viên thứ hai là một lập trình viên. Các thành viên còn lại trong nhóm thường là nhà thiết kế của chương trình ( nếu nhà thiết kế khác lập trình viên) và một chuyên viên kiểm thử.

# **TẠI SAO LẠI PHẢI SỬ DỤNG INSPECTION**
* Có thể tìm ra những lỗi mà quá trình test bỏ qua.
* Làm tăng chất lượng của phần mềm.
* Giảm thời gian code, test.
* Giảm chi phí test phần mềm.
* Giảm chi phí bảo trì phần mềm.
* Được yêu cầu bởi 1 số tiêu chuẩn như ISO, IEEE,…

# CÁC PHA TRONG QUÁ TRÌNH INSPECTION
* Planning (Lên kế hoạch):
Lập kế hoạch thanh tra mã nguồn là cần thiết để tối ưu hóa chi phí:
Nếu thanh tra quá sớm : các lỗi được phát hiện có khả năng bị lặp lại.
Nếu thanh tra quá trễ : các lỗi có thể trở nên nghiêm trọng  mất nhiều chi phí sửa lỗi.

* Overview (Xem xét tổng quan):
Do moderator và author tiến hành. Pha này có mục đích đảm bảo các inspector có được đầy đủ thông tin về các thành phần trong chương trình. Các inspector phải sử dụng được các tài liệu, đặc tả, checklist, …

* Preparation (Chuẩn bị):
Các inspector sẽ kiểm tra sự sẵn sàng của các phần sẽ được kiểm tra. Các thông tin hỗ trợ cần thiết đã thu thập được. Kiểm tra vai trò của các hoạt động của từng inspector.

* Examinate (Kiểm tra):
Pha này thường được kiểm tra bằng Checklist. Checklist nên bao gồm: Nhiều câu hỏi đơn giản để đánh giá cú pháp đồng thời cần ít câu hỏi phức tạp để đánh giá ngữ nghĩa.
1 checklist thông thướng sẽ có cấu trúc như sau: Mở đầu sẽ là phân loại các phần cần được kiểm tra, loại hình kiểm tra có thể thực hiện được dựa vào Checklist và yêu cầu trình độ chuyện môn. Tiếp theo sẽ là danh sách các tính năng của phần được kiểm tra và danh sách các mục cần được kiểm tra ( đối với từng tính năng ).


* Rework (Sửa chữa vấn đề):
Pha này sẽ sửa chữa các vấn đề được phát hiện trong bước kiểm tra. Việc sửa chữa sẽ được thực hiện bởi: Tác giả, người thiết kế và lập trình viên.


* Follow-up (Theo sát):
Kết quả của phần Rework sẽ được xác nhận lại và kiểm tra việc sửa chữa có gây ra vấn đề khác hay không. Sau đó tổng kết các báo cáo của quá trình thanh tra mã nguồn. Các báo cáo sẽ được gửi đến nhóm Developers.

# **CÁC LỖI CẦN PHẢI DÙNG PHƯƠNG PHÁP INSPECTION**
Checklist liệt kê các lỗi mà người lập trình thường phạm phải. Đây là kết quả của 1 lịch sử thanh tra mã nguồn bởi nhiều người, và ta có thể bỏ bớt/thêm mới các lỗi nếu thấy cần thiết. Các lỗi mà người lập trình thường phạm phải ₫ược phân loại thành các nhóm chính :
*  Các lỗi truy xuất dữ liệu (Data Reference Errors)
*  Các lỗi ₫ịnh nghĩa/khai báo dữ liệu (Data-Declaration Errors)
*  Các lỗi tính toán (Computation Errors)
*  Các lỗi so sánh (Comparison Errors)
*  Các lỗi luồng ₫iều khiển (Control-Flow Errors)
*  Các lỗi giao tiếp (Interface Errors)
*  Các lỗi nhập/xuất (Input/Output Errors)
*  Các lỗi khác (Other Checks)


# **MỘT SỐ LỜI KHUYÊN KHI THANH TRA MÃ NGUỒN**
* Tránh kiểm tra việc tuân thủ coding standard cho đến khi Testing (kiểm tra coding standard sau khi Test – khi mà hầu hết code đã hoàn thiện).
* Kiểm tra sự phù hợp về ngữ nghĩa của code sau khi Testing, nhằm tránh việc làm mất tập trung do các lỗi đơn giản.
