Tạo form động bằng alpacajs: http://www.alpacajs.org/  
Dữ liệu form được lưu theo định dạng của json

####Các entity dữ liệu

Entity - dossiertemplate quản lý các mẫu hồ sơ dùng cho thủ tục hành chính
* templateNo: Số hiệu quản lý mẫu hồ sơ
* templateName: Tên mẫu hồ sơ tạo ra
* description: Mô tả hướng dẫn sử dụng mẫu hồ sơ

Entity - dossierpart quản lý cấu trúc thành phần của mẫu hồ sơ
* dossierTemplateId: Tham chiếu mẫu hồ sơ chứa thành phần
* partName: Tên hiển thị của thành phần hồ sơ
* partTip: Mô tả hướng dẫn cho thành phần hồ sơ
* partType: Kiểu thành phần 1: một loại giấy, 2: giấy tờ khác, 3: danh sách tùy chọn, 4: hồ sơ con  
* parentId: Thành phần hồ sơ cha. 
* sibling: Số thứ tự sắp xếp thành phần
* treeIndex: Mã index sắp xếp thành phần hồ sơ trong cây thư mục
* formScript: Mã nguồn tạo form trực tuyến theo alpacajs để khai báo đơn (chỉ áp dụng thành phần kiểu 1)
* required: Cờ đánh dấu thành phần phải được kiểm tra có dữ liệu hợp lệ khi submit hồ sơ
* templateFileId: Mẫu đơn, tờ khai cho thành phân hồ sơ loại 1 (mẫu download về được)

Entity - serviceconfig quản lý cấu hình dịch vụ công thực hiện trong cơ quan nhà nước
* serviceInfoId: Tham chiếu thủ tục hành chính
* dossierTemplateId: Tham chiếu mẫu hồ sơ 
* govAgencyCode: Mã cơ quan thực hiện thủ tục hành chính
* govAgencyName: Tên cơ quan thực hiện thủ tục

Entity - dossier quản lý thông tin hồ sơ thực hiện thủ tục
* organizationId: Ánh xạ tới tổ chức tạo ra hồ sơ (trường audit)
* serviceInfoId: Tham chiếu thủ tục hành chính           
* dossierTemplateId: Tham chiếu mẫu hồ sơ sử dụng
* govAgencyCode: Mã cơ quan thực hiện thủ tục hành chính    
* govAgencyName: Tên cơ quan thực hiện thủ tục
* govAgencyId: Mã organizationId trong Liferay ánh xạ tổ chức thực hiện thủ tục   
* subjectId: Id của cá nhân, tổ chức đứng tên    
* subjectName: Tên của cá nhân, tổ chức đứng tên        
* address: Địa chỉ liên lạc
* cityCode: Mã thành phố 
* cityName: Tên thành phố
* districtCode: Mã quận
* districtName: Tên quận
* wardCode: Mã phường
* wardName: Tên phường
* contactName: Tên người liên lạc
* contactTelNo: Số điện thoại liên lạc
* contactEmail: Địa chỉ email
* note: Ghi chú hồ sơ  
* autoResume: Tóm tắt nội dung hồ sơ (được trích tự động bởi phần mềm)
* submitDatetime: Ngày hồ sơ đã gửi thành công trên hệ thống online
* receiveDatetime: Ngày tiếp nhận hồ sơ lần đầu
* receptionNo: Số được tiếp nhận 
* renewDatetime: Ngày đã bổ sung hồ sơ cuối cùng
* estimateDatetime: Ngày hẹn trả hồ sơ mới nhất
* processDatetime: Ngày chuyển giao cho bộ phận xử lý
* finishDatetime: Ngày hoàn thành chuyển bộ phận tiếp nhận
* returnDatetime: Ngày đã trả kết quả xử lý hồ sơ
* archiveDatetime: Ngày chuyển kho lưu trữ hồ sơ (hệ thống online sẽ trùng với khi trả kết quả cuối cùng)
* statusInfo: Thông báo tình trạng xử lý hồ sơ hiện tại
* requestInfo: Thông báo yêu cầu của cán bộ xử lý hồ sơ
* updateDatetime: Ngày cập nhật thông tin cuối cùng
* currentStatus: Trạng thái hiện tại của hồ sơ, tham chiếu danh mục DOSSIER_STATUS
* daysDelay: Số ngày xử lý trễ (được tính tự động)

Entity dossierfile quản lý các giấy tờ trong một hồ sơ
* dossierId: Tham chiếu hồ sơ chứa giấy tờ
* dossierPartId: Tham chiếu thành phần của hồ sơ
* displayName: Tên hiển thị kèm theo (áp dụng cho giấy tờ khác)
* formData: Dữ liệu form online (chỉ áp dụng giấy tờ đơn)
* fileEntryId: attach file lưu trong CSDL (áp dụng cho giấy đơn và giấy khác)
* dossierFileType: 0: bản điện tử, 1: bản chính, 2: bản sao, 3 bản photo 
* removed: Cờ đánh dấu giấy tờ này đã bị xóa, không còn sử dụng (lưu lại để xem vết sửa đổi)

####Portlet - ID 11: Quản lý cấu hình dịch vụ công
* Xem/thêm/sửa/xóa thành phần hồ sơ (giao diện tương tự quản lý cây thư mục)
* Cấu hình thủ tục hành chính cho các thành phần hồ sơ 

####Portlet - ID 12: Quản lý hồ sơ cho công dân và doanh nghiệp
* Thống kê phân loại hồ sơ theo trạng thái hiện tại (sử dụng một menu bên phải của portlet) 
* Xem danh sách hồ sơ của cá nhân/doanh nghiệp (có lọc theo trạng thái xử lý)
* Thêm mới hồ sơ với thủ tục lựa chọn
* Xem/sửa nội dung một hồ sơ, gửi hồ sơ để xử lý
* Xem kết quả xử lý mới nhất của các hồ sơ 




 
 