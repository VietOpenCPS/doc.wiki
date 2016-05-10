Các entity dữ liệu

Entity - paymentfile quản lý các thông tin thanh toán

* uuid: mã duy nhất của tài liệu được dùng trong trao đổi
* dossierId: Tham chiếu hồ sơ chứa giấy tờ
* ownerUserId: Tham chiếu người sở hữu hồ sơ (kho cá nhân)
* ownerOrganizationId: Tham chiếu tổ chức/doanh nghiệp sở hữu hồ sơ (kho tổ chức)
* govAgencyOrganizationId: Mã Id của cơ quan thực hiện thủ tục
* paymentStatus: 0 - on processing; 1 - requested; 1 - confirmed; 2 - approved
* requestDatetime: ngày giờ lập yêu cầu
* requestNote: nội dung yêu cầu thanh toán
* amount: tổng số tiền thanh toán
* keypayUrl: địa chỉ trả qua keypay (null nếu không có)
* bankInfo: thông tin trả qua chuyển khoản (null nếu không có)
* cashInfo: thông tin hướng dẫn trả tiền bằng tiền mặt (null nếu không có)
* confirmDatetime: ngày giờ được phản hồi (từ cổng dịch vụ)
* keypayResponse: thông tin được trả về thành công bởi keypay
* bankTransfer: thông tin đã được chuyển khoản
* approveDatetime: ngày giờ xác nhận thanh toán
* accountUserId: người xác nhận thanh toán (null nếu xác nhận tự động bởi hệ thống)

Entity - hóa đơn điện tử 


####Portlet ID 20 - Quản lý thanh toán cho cá nhân và tổ chức

* Xem danh sách các yêu cầu thanh toán và trạng thái thanh toán
* Thực hiện thanh toán qua keypay
* Khẳng định thông tin thanh toán bằng chuyển khoản


