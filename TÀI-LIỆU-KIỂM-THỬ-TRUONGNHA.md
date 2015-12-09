# I.	Kế hoạch
## 1.	Giới thiệu qua về đối tượng kiểm thử 

Ứng dụng web truongnha.com là một cổng thông tin điện tử để trao đổi, giao lưu, thông báo và quản lý học sinh sinh viên, cũng như các thông tin về trường học một cách đồng nhất. Website đang trong quá trình hoàn thiện dần các tính năng

Các đối tượng sử dụng website:


Quản trị trường học:

- Đối tượng này quản lý toàn bộ các thông tin của website.


Hiệu trường:

- Đối tượng này quản lý thông tin giáo viên, phụ huynh, học sinh.


Giáo viên:

- Trực tiếp cho điểm, nhận xét, quản lý học sinh


Phụ huynh:

- Đối tượng này theo dõi, trao đổi với giáo viên về kết quả học tập của con em mình.

## 2.	Kế hoạch chung
Nhóm sẽ kiểm thử bằng cách chạy thử các tính năng của trang web, đồng thời dùng checklist để kiểm tra giáo diện cũng như đánh giá bằng cảm nhận cũng như kinh nghiêm kiến thức để phát hiện ra các bug. 

## 3.	Phân công
Tạo checklist: Lưu Đức Trung.

Viết tài liệu: Lý Đức Long.

Kiểm thử: Tất cả các thành viên

# II.	Thiết kế kiểm thử
## 1.	Cơ sở để kiểm thử
### Kiến thức sử dụng: 

Chú trọng tới kiểm thử hộp đen


Đánh giá cá nhân:

- Quan điểm cá nhân về: thẩm mĩ, tính đúng đắn, tính hợp lí…

### Checklist về kiểm thử :

Với vùng chữ:

1 . Kiểm tra maxlength

2 . Phân biệt chữ hoa / chữ thường

3 . Cho phép null hay không

4 . Cho phép nhập ký tự đặc biệt hay không?

Kiểm tra ngày hợp lệ

5 . Có cho phép nhập chữ hay không?

6 . Có cho phép nhập ký tự đặc biệt hay không?

7 . Có cho phép nhập ký tự số 2 byte hay không?

8 . Kiểm tra format theo kiểu nào?

9 . Kiểm tra đối với trường hợp năm nhuận có được tính đúng không?

10 . Kiểm tra giá trị 00 và 13 đối với tháng

11 . Kiểm tra giá trị 00 và 32 đối với ngày

12 . Kiểm tra giá trị 28 , 29, 30 -Feb có được tính đúng không?

13 . Năm sinh có vượt quá số năm hiện tại?

Kiểm tra tính ràng buộc dữ liệu

Với các dữ liệu khác:

14 . Data có được lưu khi đóng cửa sổ hay không?

15 . Mail có cần đúng tiêu chuẩn x@x.com hay không?

16 . Các dữ liệu được lưu khi hiển thị ra web có bình thường không?

17 . SĐT, các số đó có bắt buộc gõ chữ số hay không?

## 2.	Cách tạo test case :
•	Nhập vào các dữ liệu đặc biệt: 
Kích thước quá lớn dễ gây tràn, sai kiểu,…..
•	Kiểm tra tính đúng đắn/hợp lí của các tính năng

## 3.	Các tính năng, nội dung cần kiểm thử
Tất cả các tính năng có trong trang web theo các tài khoản dùng thử mà web cung cấp sẵn

# III.	Thực hiện:
Quy trình thực như sau:
- vào trang web truongnha.com, chọn tài khoản dùng thử để bắt đầu
- Chọn tính năng để kiểm thử theo check list.
- Sau khi tìm ra bug, tập hợp lại với nhau và đăng lên repo chung của nhóm.

# IV.	Kết quả:
Kết quả kiểm thử được đăng trên repo chung của nhóm.
