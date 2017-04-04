# Chức năng:
* Module thống kê hồ sơ cho phép cán bộ, người làm thủ tục theo dõi tình hình giải quyết thủ tục hành chính

* Module chữ ký số doanh nghiệp, tích hợp chũ ký số doanh nghiệp với các 

* Tài liệu chuẩn hoá API kết nối hệ thống DVC (các API public sẽ được release trong phiên bản 1.9)

* Bổ xung thêm cấu hình tuỳ chọn hiển thị cho màn hình tạo hồ sơ (công dân, cán bộ), màn hình xử lý hồ sơ (cán bộ)

* Thêm chức năng tích hợp với hệ thống chuyển phát VNPost, thông báo thu hồ sơ và trả kết quả thông qua hệ thống chuyển phát.

# Bugfix:

* Lỗi không lưu được thành phần hồ sơ con lớn hơn 10 
* Validate bắt buộc giấy tờ kết quả tại 1 hành động  
* Lỗi khi ô nhập nội dung tìm kiếm null nhưng vẫn cho ra kết quả  
* Thêm chức năng search theo mã số hồ sơ  

* Lỗi search chuyển sang thủ tục thì nó mất text đã nhập trên ô search 

* Trạng thái phiếu yêu cầu thanh toán ở portlet Yêu cầu thanh toán và Quản lý thu phí sai  

* [NF] - Bổ xung chức năng quản lý danh mục 

* [QT] - Bổ xung thêm chức năng tóm tắt hồ sơ tự đông 
* [QT] - Bổ xung trạng thái main, trạng thái sub trong cấu hình hồ sơ  
* [QT] - Cho phép bổ xung hồ sơ ở bước trong quy trình  
* [QT] - Bổ xung thêm quy trình thu hồi hồ sơ  
* Không đổi được mật khẩu tài khoản công dân, tổ chức 
* Thiếu thông tin ngày báo nộp, ngày xác nhận khi NLTT, nội dung xác nhận xem chi tiết phiếu yêu cầu thanh toán  
* Rà soát các từ ngữ trên giao diện enhancement
* Kiểm tra thông tin serviceUrl khi click nút Nộp hồ sơ trực tuyến  
* Chưa có popup xác nhận khi NLTT gửi/bổ sung hồ sơ enhancement 
* Cán bộ nhìn thấy được nội dung hồ sơ đã sửa đổi khi NLTT vào sửa đổi hồ sơ nhưng chưa gửi bổ sung
* Cán bộ Tìm kiếm giấy tờ bị Lỗi  
* Hồ sơ bị quá hạn bổ sung khi y/c bổ sung nhiều lần   
* Yêu cầu hạn xử lý tại từng bước hiển thị "Quá .... ngày .... giờ" / "Còn ... ngày... giờ"   
* Lỗi không hiển thị hết tên doanh nghiệp khi gửi email thông báo có tài khoản đăng ký với tên quá dài  
* Nâng cấp chức năng lấy giấy tờ từ hồ sơ cũ  
* Kiểm tra phải nhập ý kiến mới cho chuyển bước  
* Phân công nhiều hồ sơ cùng lúc  
* Thêm kiểu hiển thị cho phiếu xử lý hồ sơ  
* [NF] Thêm điều kiện hồ sơ đang chờ bổ sung quá n ngày  
* [NF]Thủ tục sửa dổi, bổ sung GCN: NLTT chọn giấy chứng nhận đã được cấp, hệ thống phải lấy ra được các thành phần hồ sơ cũ liên quan đến GCN này, các version của thành phần hs này hiển thị là 1  
* [NF] Xuất báo cáo ra file word (chuyên viên có thể chỉnh sửa lại file này)  
* [NF] Thêm tiện ích sinh số tự động cho giấy tờ kết quả  
* [NF] Lấy giá trị (số hiệu giấy tờ và ngày văn bản) từ form động điền vào dossierFileNo và dossierFileDate  
* [QT] - Hoàn thiện chức năng API tích hợp với các hệ thống   
* [NF] - Chức năng thống kê báo cáo  
* [NF] - Xây dựng chức năng dashbroad  
* [QT] - Ký thành phần hồ sơ phía doanh nghiệp  
* Kho lưu trữ không tìm kiếm được  
* Không xem được màn hình quản lý tìm kiếm giấy tờ lưu trữ (Dossier BackOffice Management)  
* Cột tình trạng hiển thị trắng trên danh sách tra cứu hồ sơ Dossier BackOffice Management  
* Chức năng bổ xung hồ sơ và rút hồ sơ chưa thực hiện được  


Danh sách các bug đã fix thể hiện trên issue

https://github.com/VietOpenCPS/opencps/issues?q=is%3Aissue+milestone%3A%22Release+1.8%22+is%3Aclosed

# Demo
* http://demo.opencps.vn/

# Download
* https://github.com/VietOpenCPS/opencps/releases/tag/1.8

# Report bugs
* https://github.com/VietOpenCPS/opencps/issues