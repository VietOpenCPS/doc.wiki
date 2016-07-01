# Chức năng
- Bổ xung chức năng thanh toán(Trực tuyến, Ngân hàng, Nộp trực tiếp).
- Hoàn thiện module chuẩn hồ sơ theo thiết kế mới. Bổ xung thành phần hồ sơ nhiều kết quả (Kiểu số 6).
- Bổ xung chức năng trả nhiều giấy tờ kết quả trên phiếu xử lý.
- Thêm chức năng chọn thành phần hồ sơ từ kho.
- Bổ sung tiện ích phía backend: sinh mã số tiếp nhận theo cấu hình pattern, cấu hình thanh toán theo pattern, sinh ngày hẹn trả, tự động chuyển dữ liệu mẫu cho các form động.
- Phân tách & tổng quát hóa module ký số:
  - Tích hợp token Ban Cơ Yếu: https://github.com/VietOpenCPS/pki
  - Tiến tới bổ sung hỗ trợ các loại token ký số dân sự khác.

# Bugfix

- Fix lỗi Doanh nghiệp luôn nhận được giấy tờ kết quả sau khi cán bộ upload file kết quả
- Fix lỗi Chưa check những thành phần hồ sơ được cấu hình bắt buộc khi nộp hồ sơ
- Cập nhật lại cấu hình ServiceConfig theo thiết kế mới
- Fix lỗi hiển thị nut khi kết thúc quy trình
- Fix lỗi Cán bộ thực hiện click thao tác để chuyển bước, hệ thống không quay lại mà hình danh sách hồ sơ
- Không xem lại được file đính kèm biểu mẫu thủ tục
- Fix lỗi Không xem được lịch sử xử lý hồ sơ ở tài khoản cán bộ
- Fix lỗi Hiển thị lại tên trạng thái hồ sơ trong phần Phiếu xử lý hồ sơ/Thông tin hồ sơ
- Hệ thống luôn báo trùng số thành phần hồ sơ khi nhập số TP hồ sơ này trùng với số TP hồ sơ khác bug fixed
- Tài khoản admin không view được thông tin của doanh nghiệp và công dân bug fixed
- Chưa lấy được tên Chủ hồ sơ trên màn hình chuẩn bị hồ sơ bug fixed
- Không thanh toán trực tuyến được treen danh sách yêu cầu thanh toán bug fixe-d
- Không hiển thị chủ hồ sơ trên danh sách Quản lý yêu cầu thu phí bug fixed
- Tên lệ phí trên danh yêu cầu thanh toán/quản lý thu phí hiển thị sai bug fixed
- Bổ xung thêm cột keypayRedirectUrl vào trong bảng dossier fixed New feature
- Không thêm được tài khoản cán bộ bug fixed
- Sửa giao diện màn hình thành phần hồ sơ khi người làm thủ tục tạo mới hồ sơ enhancement
- Xóa tệp đính kèm thành phần hồ sơ mẫu trực tuyến thì nội dung khi khai đơn trực tuyến cũng bị xóa bug fixed
- Không hiển thị danh sách thủ tục hành chính khi thêm mới hồ sơ bug fixed
- Chọn chế độ "Thành phần phía công dân và cán bộ xử lý" khi cấu hình dịch vụ công bị lỗi bug
- Không lưu vết thông tin cán bộ fixed
- Nhấn nút Ghi lại khi thêm mới 1 thao tác, hệ thống quay ra màn hình danh sách quy trình bug fixed
- Không hiển thị giấy tờ kết quả khi hồ sơ ở trạng thái kết thúc bug invalid
- Lỗi không xem được lại được tài liệu đính kèm bug fixed
- Trường nhập "Địa chỉ thực hiện DVC cấp 3" trong màn hình quản lý thủ tục hành chính có độ dài quá ngắn bug fixed
- NLTT nhìn thấy được file kết qủa khi cán bộ xử lý mới upload file kết quả enhancement invalid
- Mã tiếp nhận của hồ sơ thay đổi khác nhau sau mỗi bước xử lý bug fixed
- Hệ thống luôn sinh 1 số tiếp nhận khi gửi hồ sơ mà chưa cần đến bước Tiếp nhận hồ sơ của cán bộ 

# Chỉnh sửa giao diện màn hình:
- Màn hình danh sách hồ sơ
- Thông tin hồ sơ
- Thành phần hồ sơ
- Chọn thủ tục nộp hồ sơ
- Màn hình quản trị cán bộ

# Demo
* http://demo.opencps.vn/

# Download
* https://github.com/VietOpenCPS/opencps/releases/tag/1.1

# Report bugs
* https://github.com/VietOpenCPS/opencps/issues