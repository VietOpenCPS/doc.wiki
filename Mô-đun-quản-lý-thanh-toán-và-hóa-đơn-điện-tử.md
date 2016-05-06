####Quản lý thanh toán

Phần mềm backoffice gửi phiếu yêu cầu thanh toán đến cổng. Phiếu thanh toán phải có các thông tin sau:
* Mô tả cụ thể số tiền, lí do thực hiện thanh toán
* Các lựa chọn thanh toán 
   * Đường link thanh toán qua keypay (nếu có), được tính toán với secure_key lưu tại hệ thống backoffice 
   * Hướng dẫn thanh toán qua phương thức chuyển khoản ngân hàng (nếu có)
   * Thanh toán tiền mặt tại bộ phận trả hồ sơ (nếu có)
* Phiếu yêu cầu thanh toán có các trạng thái sau: mới khởi tạo, đã xác nhận, đã hoàn thành (cấp hóa đơn hoặc biên lai)

Phần mềm frontoffice tạo giao diện xem phiếu yêu cầu thanh toán và kết quả thanh toán. Khi hệ thống nhận được hóa đơn cho một yêu cầu thanh toán thì phải cập nhật lại trạng thái của yêu cầu thanh toán.
 
####Quản lý hóa đơn điện tử

Khi thanh toán đã được xác nhận thì hệ thống phải gửi một hóa đơn hoặc biên lại xác nhận thanh toán. Hóa đơn này được tự động lập khi:
* Nhận được thông báo thanh toán keypay qua IPN
* Xác nhận thanh toán dưới hình thức chuyển khoản của kế toán
* Kế toán thu tiền mặt tại bộ phận một cửa 

Hóa đơn điện tử có thông tin gì? 
