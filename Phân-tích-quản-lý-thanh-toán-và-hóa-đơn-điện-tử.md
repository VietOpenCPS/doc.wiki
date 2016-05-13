Các entity dữ liệu

Entity - paymentfile quản lý các thông tin thanh toán

* uuid: mã duy nhất của tài liệu được dùng trong trao đổi
* dossierId: Tham chiếu hồ sơ chứa giấy tờ
* ownerUserId: Tham chiếu người sở hữu hồ sơ (kho cá nhân)
* ownerOrganizationId: Tham chiếu tổ chức/doanh nghiệp sở hữu hồ sơ (kho tổ chức)
* govAgencyOrganizationId: Mã Id của cơ quan thực hiện thủ tục
* paymentName: tên phí thanh toán
* requestDatetime: ngày giờ lập yêu cầu
* amount: tổng số tiền thanh toán
* requestNote: nội dung yêu cầu thanh toán
* payMethods: hình thức thanh toán &1: cash; &2:keypay; &4:bank 
* keypayUrl: địa chỉ trả qua keypay (null nếu không có)
* bankInfo: thông tin tài khoản ngân hàng (null nếu không có)
* placeInfo: thông tin địa điểm thanh toán (tiền mặt)
* paymentStatus: 0 - on processing; 1 - requested; 1 - confirmed; 2 - approved
* confirmDatetime: ngày giờ được phản hồi (từ cổng dịch vụ)
* confirmNote: thông tin báo nộp đã được thực hiện (đã thanh toán trực tuyến, đã thực hiện chuyển khoản ngày ....)
* confirmFileEntryId: file chứa thông tin chứng từ nộp (quét hoặc file text chứa thông tin trả về bởi keypay 
* approveDatetime: ngày giờ xác nhận thanh toán
* accountUserId: người xác nhận thanh toán (null nếu xác nhận tự động bởi hệ thống)
* approveNote: thông tin xác nhận nộp thanh toán

Entity - paymentconfig cấu hình thanh toán cho dịch vụ công cho dịch vụ công của một cơ quan
* govAgencyOrganizationId: id cơ quan thực hiện thủ tục, id này được lấy từ danh sách cấu hình các dịch vụ công
* invoiceTemplateNo: mẫu số hóa đơn
* invoiceIssueNo: ký hiệu hóa đơn
* invoiceLastNo: số hóa đơn tạo ra cuối cùng (7 kí tự)
* bankInfo: thông tin tài khoản ngân hàng
* placeInfo: thông tin địa điểm thanh toán tiền mặt
* keypayDomain: tên miền thanh toán
* keypayVersion: phiên bản
* keypayMerchantCode: mã đại lí
* keypaySecureKey: mã khóa bảo mật băm dữ liệu 

Entity - paymentinvoice hóa đơn tự in/điện tử được tạo ra
* 
* 
* 
 


####Portlet ID 20 - Quản lý thanh toán cho cá nhân và tổ chức

* Xem danh sách các yêu cầu thanh toán và trạng thái thanh toán
* Thực hiện thanh toán qua keypay
* Báo nộp thanh toán bằng chuyển khoản


####Portlet ID 21 - Quản lý thu phí cho cán bộ

* Xem danh sách các yêu cầu thanh toán cần thu phí
* Xác nhận các yêu cầu thanh toán đã báo nộp và xuất hóa đơn (tự in/điện tử)
* Thực hiện thu phí bằng tiền mặt
* Quản lý hóa đơn tự in/điện tử


