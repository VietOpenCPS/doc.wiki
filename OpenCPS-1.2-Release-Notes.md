# Chức năng:

- Tích hợp chức năng chữ ký số, cho phép cán bộ xử lý xác nhận ký số trên kết quả trả về.
- Module chức năng Quản lý theo dõi nhật kí xử lý hồ sơ (Cán bộ quản lý)
- Module chức năng Thông báo danh sách hồ sơ (Công dân, doanh nghiệp)
- Module chức năng Tiếp nhận hồ sơ qua mạng, hướng dẫn thực hiện dịch vụ công trực tuyến (Công dân, Doanh nghiệp)

# Bugfix:

- Sửa tài khoản cán bộ: Vẫn giữ chức vụ cũ sau khi sửa đổi chức vụ cán bộ (#506)
- Sửa tài khoản cán bộ: Bỏ chức năng popup, chỉnh lại theo thiết kế (#365)
- Tài khoản công dân doanh nghiệp:  Đăng ký mới không có menu Quản lý hồ sơ (#502)
- Quản lý quy trình: sửa quy trình không lưu được cán bộ sử lý trên màn hình cấu hình thao tác (#486)
- Quản lý quy trình: sửa lỗi phân trang danh sách các bước và hành động thuộc quy trình (#469)
- Màn hình xử lý: list danh sách người xử lý theo cấu hình (#472)
- Màn hình xử lý: fix lỗi vẫn hiển thị nút xử lý khi đó là thao tác kết thúc quy trình (#394)
- Màn hình xử lý: fix lỗi Cán bộ thực hiện click thao tác để chuyển bước, hệ thống không quay lại mà hình danh sách hồ sơ (#374)
- Cấu hình dịch vụ công: sửa lỗi không lưu lại thông tin cập nhật cấu hình DVC (theo tk mới) (#467)
- Quy trình sử lý ngầm: fix lỗi hồ sơ không chuyển trạng thái kết thúc (#466)
- Quy trình sử lý ngầm: fix chức năng chạy theo scheduler (#464)
- Lỗi gửi hồ sơ thành công nhưng trên ds vẫn hiển thị trạng thái Mới bug (#465)
- Nội dung email xác nhận, email cấp mật khẩu, email duyệt tài khoản chưa phù hợp (#221)
- Lỗi kế toán xác nhận phiếu thanh toán không hợp lệ, DN không thực hiện upload chứng từ hoặc thanh toán keypay đươc (#510)
- Kế toán xác nhận nộp tiền (TH nộp tiền mặt), phiếu thanh toán không đổi trạng thái (#496)
- Cán bộ xử lý sửa đổi được Đơn nhập trực tuyến của Doanh nghiệp bug (#495)
- Các tài khoản Công dân/Doanh nghiệp/Cán bộ mới tạo trên hệ thống đều không được gắn role mặc định (#493)
- Chưa việt hóa thông báo lỗi chưa nhập đủ thành phần hồ sơ yêu cầu bắt buộc (#490)
- Lỗi: Người không được phân công xử lý, nhưng vẫn vào xử lý được hồ sơ (#489)
- Lỗi create file form nhập trực tuyến nhiều lần (#487)
- Danh sách chọn thủ tục hành chính để thêm mới hồ sơ chưa lấy ra được theo serviceconfig mới (#473)
- Chưa đặt tên bước bắt đầu và kết thúc trong quy trình bug (#463)
- Hiển thị cơ quan và sắp xếp trong danh sách phiếu thanh toán (#453)
- Trạng thái của phiếu thanh toán chưa đúng (#452)
- Không xác nhận thanh toán được (#418)
- Hiển thị sai phương thức thanh toán trên danh sách quản lý yêu cầu thu phí (#417)
- Backend xử lý - Hoàn tiện ích sinh ngày hẹn trả enhancement fixed New feature (#354)
- Hệ thống quay lại màn hình danh sách hồ sơ khi doanh nghiệp thực hiện tải tệp (#346)
- Nội dung ghi chú của thông tin hồ sơ NLTT nhập không hiển thị trên phiếu xử lý hồ sơ (#334)
- Chưa lọc theo bước xử lý tại Màn hình quản lý danh sách các phiếu quy trình chờ xử lý cho người dùng cán bộ (#319)
- NLTT chưa xem được thông báo yêu cầu bổ sung (yêu cầu cần phải xử lý) trên tab Kết quả thực hiện (#306)
- Hiển thị lại tên trạng thái hồ sơ trong phần Phiếu xử lý hồ sơ/Thông tin hồ sơ (#239)
- Bổ sung cột ngày nhận hồ sơ trên danh sách Quản lý hồ sơ của cán bộ (#223)
- Yêu cầu sắp xếp trạng thái hồ sơ doanh nghiệp theo thứ tự (#222)

# Chỉnh sửa giao diện màn hình:
- Không


# Demo
* http://demo.opencps.vn/

# Download
* https://github.com/VietOpenCPS/opencps/releases/tag/1.2

# Report bugs
* https://github.com/VietOpenCPS/opencps/issues