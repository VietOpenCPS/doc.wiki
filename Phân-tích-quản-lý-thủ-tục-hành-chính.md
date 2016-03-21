####Các entity dữ liệu

![ABC](https://flic.kr/p/EzFfqX][img]https://farm2.staticflickr.com/1608/25322659463_a3a87830f3_h.jpg)

Entity - serviceinfo quản lý danh sách các thủ tục hành chính (dịch vụ công cấp độ 2)
* serviceNo: Số hiệu thủ tục
* serviceName: Tên đầy đủ thủ tục
* shortName: Tên ngắn gọn của thủ tục
* serviceProcess: Mô tả trình tự thực hiện
* serviceMethod: Mô tả cách thức thực hiện
* serviceDossier: Mô tả thành phần, số lượng hồ sơ
* serviceCondition: Mô tả điều kiện thực hiện
* serviceDuration: Mô tả thời hạn giải quyết hồ sơ
* serviceActors: Mô tả đối tượng thực hiện
* serviceResults: Mô tả kết quả thực hiện
* serviceRecords: Mô tả văn bản pháp lý
* serviceFee: Mô tả lệ phí thủ tục
* serviceInstructions: Mô tả, yêu cầu hướng dẫn thêm
* administrationCode: Phân nhóm tổ chức hành chính, tham chiếu danh mục PROC_ADMINISTRATION
* administrationIndex: Mã index tương ứng với adminstrationCode được chọn
* domainCode: Phân nhóm nghiệp vụ thủ tục hành chính, tham chiếu danh mục PROC_DOMAIN
* domainIndex: Mã index tương ứng với domainCode được chọn    
* activeStatus: 0: private, 1: public, 2: outdate
* hasTemplateFiles: Các mẫu đơn, tờ khai của thủ tục hành chính
* onlineUrl: Đường dẫn URL thực hiện dịch vụ công cấp 3,4
 
Entity - templatefile quản lý các mẫu đơn, tờ khai trong thủ tục hành chính
* fileName: Tên mẫu đơn, tờ khai
* fileNo: Kí hiệu mẫu đơn, tờ khai
* fileEntryId: tham chiếu tệp dữ liệu lưu trong thư viện tài liệu

####Portlet - ID 9: Quản lý danh mục thủ tục hành chính (trang backoffice)
* Xem/thêm/sửa/xóa phân nhóm tổ chức hành chính trong bảng danh mục
* Xem/thêm/sửa/xóa phân nhóm nghiệp vụ trong bảng danh mục
* Xem/thêm/sửa/xóa thủ tục hành chính
* Lọc thủ tục hành chính theo các theo phân nhóm tổ chức và phân nhóm nghiệp vụ 
* Tìm kiếm thủ tục hành chính theo từ khóa fulltext
* Xem/thêm/sửa/xóa mẫu đơn, tờ khai (upload file)

####Portlet - ID 10: Tra cứu thủ tục hành chính (trang frontoffice)
* Hiển thị danh mục cấp 1 nhóm tổ chức (menu phải - tên với số thủ tục)
* Hiển thị danh mục cấp 1 nhóm nghiệp vụ (menu phải - tên với số thủ tục)
* Hiển thị danh sách thủ tục hành chính
* Lọc thủ tục hành chính theo các theo phân nhóm tổ chức và phân nhóm nghiệp vụ 
* Tìm kiếm thủ tục hành chính theo từ khóa fulltext
* Download mẫu đơn, tờ khai hoặc truy cập thực hiện dịch vụ công cấp 3 qua đường dẫn