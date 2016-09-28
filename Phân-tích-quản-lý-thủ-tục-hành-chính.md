####Các entity dữ liệu

Entity - serviceinfo quản lý danh sách các thủ tục hành chính (dịch vụ công cấp độ 2)
* serviceNo: Số hiệu thủ tục
* serviceName: Tên thủ tục (viết dưới dạng ngắn gọn)
* fullName: Tên đầy đủ của thủ tục (mô tả đầy đủ) 
* serviceProcess: Mô tả trình tự thực hiện
* serviceMethod: Mô tả cách thức thực hiện
* serviceDossier: Mô tả thành phần, số lượng hồ sơ
* serviceCondition: Mô tả điều kiện thực hiện
* serviceDuration: Mô tả thời hạn giải quyết hồ sơ
* serviceActors: Mô tả đối tượng thực hiện
* serviceResults: Mô tả kết quả thực hiện
* serviceRecords: Mô tả văn bản pháp lý
* serviceFee: Mô tả lệ phí thủ tục
* _serviceInstruction (deprecated): Mô tả hướng dẫn thực hiện_
* administrationCode: Phân nhóm cơ quan quản lý thủ tục hành chính, tham chiếu danh mục SERVICE_ADMINISTRATION
* administrationIndex: Mã index tương ứng với adminstrationCode được chọn
* administrationLevel: Cấp quản lý thủ tục hành chính: 1=cấp tw, 2=cấp tỉnh, 3=cấp huyện, 4=cấp xã
* domainCode: Phân nhóm nghiệp vụ thủ tục hành chính, tham chiếu danh mục SERVICE_DOMAIN
* domainIndex: Mã index tương ứng với domainCode được chọn 
* activeStatus: 0: private (đang biên soạn), 1: public (đang có hiệu lực), 2: outdate (hết hiệu lực thi hành)
* hasTemplateFiles: Các mẫu đơn, tờ khai của thủ tục hành chính
* _onlineUrl (deprecated): Đường dẫn URL thực hiện dịch vụ công cấp 3,4 => chuyển sang serviceconfig_ 
 
Entity - templatefile quản lý các mẫu đơn, tờ khai trong thủ tục hành chính
* fileName: Tên mẫu đơn, tờ khai
* fileNo: Kí hiệu mẫu đơn, tờ khai
* fileEntryId: tham chiếu tệp dữ liệu lưu trong thư viện tài liệu

Tham khảo yêu cầu SRS [tại đây](https://github.com/VietOpenCPS/doc/tree/master/SRS/servicemgt)

####Portlet - ID 9: Quản lý danh mục thủ tục hành chính (trang backoffice)
* Xem/thêm/sửa/xóa phân nhóm tổ chức hành chính trong bảng danh mục
* Xem/thêm/sửa/xóa phân nhóm nghiệp vụ trong bảng danh mục
* Xem/thêm/sửa/xóa thủ tục hành chính
* Lọc thủ tục hành chính theo các theo phân nhóm tổ chức và phân nhóm nghiệp vụ 
* Tìm kiếm thủ tục hành chính theo từ khóa fulltext
* Xem/thêm/sửa/xóa mẫu đơn, tờ khai (upload file)

Danh sách màn hình:
* Màn hình quản lý danh sách thủ tục hành chính
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/servicemgt/9servicemgtserviceinfolist.png) 
* Màn hình xem chi tiết một thủ tục hành chính
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/servicemgt/9servicemgtserviceinfoview.png) 
* Màn hình thêm/sửa một thủ tục hành chính
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/servicemgt/9servicemgtserviceinfooverview.png) 
* Màn hình sửa mô tả chi tiết một thủ tục hành chính
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/servicemgt/9servicemgtserviceinfodetail.png) 
* Màn hình lựa chọn biểu mẫu của một thủ tục hành chính
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/servicemgt/9servicemgtserviceinfotemplates.png) 
* Màn hình quản lý danh sách các biểu mẫu hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/servicemgt/9servicemgttemplatefilelist.png) 
* Màn hình xem sửa biểu mẫu hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/servicemgt/9servicemgttemplatefileedit.png) 
* Màn hình lựa chọn thủ tục của biểu mẫu hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/servicemgt/9servicemgttemplatefileserviceinfo.png)
* Màn hình biên tập danh mục lĩnh vực thủ tục hoặc cấp hành chính
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/servicemgt/9servicemgtservicedomain.png)
 
####Portlet - ID 10: Tra cứu thủ tục hành chính (trang frontoffice)
* Hiển thị danh sách thủ tục hành chính
* Lọc thủ tục hành chính theo các theo phân nhóm tổ chức và phân nhóm nghiệp vụ 
* Tìm kiếm thủ tục hành chính theo từ khóa fulltext
* Download mẫu đơn, tờ khai hoặc truy cập thực hiện dịch vụ công cấp 3 qua đường dẫn

Danh sách màn hình:
* Màn hình tra cứu danh bạ thủ tục 
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/servicemgt/10servicemgtserviceinfodirectorylist.png) 
* Màn hình tra cứu chi tiết thủ tục hành chính
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/servicemgt/10servicemgtserviceinfodirectorydetail.png) 

####Portlet - ID 11: Menu hiển thị phân loại hồ sơ (trang frontoffice)
* Hiển thị danh mục cấp 1 nhóm cấp hành chính (menu phải - tên với số thủ tục)
* Hiển thị danh mục cấp 1 nhóm lĩnh vực nghiệp vụ (menu phải - tên với số thủ tục)

Danh sách màn hình:
* Màn hình menu phân nhóm thủ tục hành chính 
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/servicemgt/11servicemgtserviceinfodirectorymenu.png) 
