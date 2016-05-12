# Các tính năng mới trong phiên bản 0.2:

* **Cấu hình hồ sơ thủ tục hành chính**
 * Chức năng quản lý danh sách mẫu hồ sơ
 * Chức năng xem,thêm mới, sửa mẫu hồ sơ
 * Chức năng xem danh sách các thủ tục liên quan đến mẫu hồ sơ
 * Chức năng cập nhật danh sách các thành phần trong mẫu hồ sơ
 * Chức năng cập nhật một thành phần trong mẫu hồ sơ
 * Chức năng quản lý danh sách cấu hình các dịch vụ công
 * Chức năng cập nhật cấu hình một dịch vụ công
 * Chức năng quản lý danh sách hồ sơ

* **Chuẩn bị Chức năng nộp hồ sơ**
 * Chức năng tạo mới hồ sơ "
 * Chức năng sửa đổi thông tin hồ sơ
 * Chức năng chuẩn bị giấy tờ trong thành phần hồ sơ
 * Chức năng nhập dữ liệu trên form động
 * Chức năng tải và nạp giấy tờ trong hồ sơ
 * Chức năng xem kết quả hồ sơ
 * Chức năng xem lịch sử giao dịch
 * Chức năng các thao tác trên hồ sơ
 * Chức năng tra cứu giấy tờ

* **Cấu hình quy trình, cấu hình bước thực hiện, cấu hình hành động thực hiện**
 * Chức năng quản lý danh sách các quy trình
 * Chức năng cập nhật thông tin một quy trình
 * Chức năng quản lý danh sách các bước xử lý trong một quy trình
 * Chức năng cập nhật thông tin một bước xử lý
 * Chức năng quản lý danh sách các thao tác (chuyển dịch) trong một quy trình
 * Chức năng cập nhật thông tin một thao tác xử lý
 * Chức năng quản lý danh sách các dịch vụ công được gắn với quy trình
 * Chức năng quản lý danh sách các phiếu quy trình chờ xử lý cho người dùng cán bộ
 * Chức năng thông tin chung hồ sơ chờ xử lý
 * Chức năng liệt kê danh sách giấy tờ có trong hồ sơ xử lý
 * Chức năng xử lý cho hồ sơ
 * Chức năng khẳng định lại cho các thao tác xử lý hồ sơ
 * Chức năng theo dõi diễn biến lịch sử xử lý hồ sơ
 * Chức năng theo dõi các hồ sơ mới được xử lý bởi người dùng cán bộ
 * Chức năng menu các bước của hồ sơ chờ xử lý
 * Chức năng quản lý tra cứu hồ sơ lưu trữ (backoffice)
 * Chức năng tra cứu thông tin chung hồ sơ (backoffice)
 * Chức năng liệt kê danh sách giấy tờ có trong hồ sơ (backoffice)
 * Chức năng xem lịch sử xử lý hồ sơ (backoffice)
 * Chức năng quản lý tìm kiếm giấy tờ lưu trữ (backoffice)

# Bug fix:
* Trường mô tả không bắt buộc nhập
* Trùng tên thành phần hồ sơ vẫn lưu thành công"
* Cập nhật hồ sơ-thành phần hồ sơ-thủ tục hành chính "" Ô mô tả để kích thước quá bé
* Mã kí hiệu mẫu đơn chỉ bắt buộc nhập khi là thành phần hồ sơ loại 1 giấy nộp vào
* Xóa thành phần hồ sơ: Khi xóa xong thì lại focus vào trang Danh sách mẫu hồ sơ, phải về trang ds thành phần hồ sơ
* "Đồng ý"" lưu thành phần hồ sơ: phải focus về trang ds thành phần hồ sơ (đang focus về trang cập nhật hồ sơ)
* Độ dài ô Tên thành phần hs và ô mô tả quá ngắn (ô mô tả đã nhập được nhiều ký tự nhưng khi lưu lại bị lỗi)
* Không sửa được tphs: Sửa tphs tự thì bị báo số thứ tự trùng (sửa gì cũng báo trùng), không lưu lại được
* Chọn nhóm giấy tờ khác vẫn hiện khung mã tạo form
* Chưa có chức năng quay ra màn hình danh sách các thành phần trong mẫu hs
* Giữ lại các dữ liệu đã nhập khi nhập trùng mã hoặc nhập sai dữ liệu
* Form thiết kế chưa có chức năng tích form nộp trực tuyến với thành phần hồ sơ là một số giấy tờ hoặc giấy tờ kết quả, thiếu chức năng xem trước, tên form mẫu form in, mẫu dữ liệu sai (Xem lại mẫu thiết kế)
* Sửa STT hiển thị laị báo trùng số thứ tự
* NHóm giấy tờ khác không thêm con (chỉ có kiểu nhóm tùy chọn và nhóm tp hs riêng mới thêm con)
* Không hiển thị thành phần hồ sơ cha khi thêm mới
* Thêm mới trùng số thứ tự được"
* STT đang hiển thị lung tung
* Chưa tìm kiếm được theo từ khóa "
* Chọn lọc theo Lĩnh vực thủ tục, Danh sách thủ tục hành chính không hiển thị ra các thủ tục thuộc lĩnh vực (đang list ra tất cả)
* Chưa chọn được Chế độ Thành phần cán bộ xử lý hoặc Thành phần phía công dân và cán bộ xử lý
* Chưa có chú thích bắt buộc chọn trường lĩnh vực thủ tục"
* Hiển thị domain-code, Không (phải là STT) trên cột danh sách;
* Cột STT hiển thị theo số 1,2,3,4...;
* Danh sách hiển thị không sắp sếp theo ngày tạo mới-cũ (đang hiển thị cũ-mới)
* Tìm kiếm theo trạng thái hồ sơ: trạng thái hs không lấy trong danh mục
* Danh sách hiển thị sai trường Thủ tục
* Nhấn nút Gửi, hồ sơ biến mất, không còn trên danh sách"
* Chưa việt hóa city, district, ward
* Chưa có chức năng xem lại file đã tải
* Ghi lại thành công không hiển thị màn hình hồ sơ đã nhập (đang hiển thị màn hình thêm mới)
* Hiển thị mã no-servicexp-were-found
* Nhấn nút ghi lại không quay lại danh sách hồ sơ"
* Chưa việt hóa city, district, ward"
* TPHS thuộc nhóm giấy tờ khác:
* Chưa có trạng thái báo đã tải bao nhiêu hồ sơ
* Chưa lấy từ kho được
* Đã tải file lên -> kích Tải tệp không hiện thông báo gì cả
* Chưa xem lại được file đã tải
* TPHS con chưa sắp xếp theo thứ tự hiển thị
* Đã upload đầy đủ thành phần các hs con nhưng cột trạng thái hồ sơ cha không được check
* Thành phần hs là kiểu nộp vào, không nhập ký hiệu mã đơn, nhưng vẫn hiện nút Khai trực tuyến"
* Chưa việt hóa hết display-name
* Tên hiển thị chưa lấy được tên tphs, đang để người dùng nhập (Trừ TH là HS riêng và giấy tờ khác)"

# Demo
* http://qa.opencps.vn/

# Download
* https://github.com/VietOpenCPS/opencps/releases/tag/0.2

# Report bugs
* https://github.com/VietOpenCPS/opencps/issues