Tạo form động bằng alpacajs: http://www.alpacajs.org/  
Dữ liệu form được lưu theo định dạng của json

####Các entity dữ liệu

Entity - dossiertemplate quản lý các mẫu hồ sơ dùng cho thủ tục hành chính
* templateNo: Số hiệu quản lý mẫu hồ sơ, phải tương đồng giữa 2 hệ thống
* templateName: Tên mẫu hồ sơ tạo ra
* description: Mô tả hướng dẫn sử dụng mẫu hồ sơ

Entity - dossierpart quản lý cấu trúc thành phần của mẫu hồ sơ
* dossierTemplateId: Tham chiếu mẫu hồ sơ chứa thành phần
* partNo: Mã số thành phần, phải tương đồng giữa 2 hệ thống để trao đổi hồ sơ
* partName: Tên hiển thị của thành phần hồ sơ
* partTip: Mô tả hướng dẫn cho thành phần hồ sơ
* partType: Kiểu thành phần 1: giấy nộp vào, 2: nhóm giấy tờ khác, 3: nhóm tùy chọn, 4: hồ sơ riêng, 5: giấy xử lý trung gian, 6: giấy tờ kết quả.
* parentId: Thành phần hồ sơ cha. 
* sibling: Số thứ tự sắp xếp thành phần
* treeIndex: Mã index sắp xếp thành phần hồ sơ trong cây thư mục
* formScript: Mã nguồn tạo form trực tuyến theo alpacajs để khai báo đơn (chỉ áp dụng thành phần kiểu 1)
* formData: Dữ liệu mẫu ngầm định cho form. Dùng để điền sẵn một số dữ liệu vào form khi tạo mới.
* required: Cờ đánh dấu thành phần phải được kiểm tra có dữ liệu hợp lệ khi submit hồ sơ
* templateFileId: Mẫu đơn, tờ khai cho thành phân hồ sơ loại 1 (mẫu download về được)

_Khi đánh số các thành phần hồ sơ, luôn luôn đặt các loại giấy nộp lên trước các loại giấy trung gian và kết quả để thể hiện thứ tự sinh ra trong quá trình xử lý hồ sơ_

Entity - serviceconfig quản lý cấu hình dịch vụ công thực hiện trong cơ quan nhà nước
* serviceInfoId: Tham chiếu thủ tục hành chính
* dossierTemplateId: Tham chiếu mẫu hồ sơ thủ tục hành chính 
* govAgencyCode: Mã cơ quan thực hiện thủ tục hành chính
* govAgencyName: Tên cơ quan thực hiện thủ tục
* govAgencyId: Mã organizationId trong Liferay (nếu cơ quan thực hiện là local)
* serviceMode: 0-inactive, 1-local, 2-remote (trường hợp local thì phải chọn cơ quan từ workingunit)
* serviceProcessId: để dành tham chiếu quan hệ n-1 với quy trình xử lý thủ tục (serviceprocess)

Việc cấu hình thành phần hồ sơ và cấu hình dịch vụ công phải giống nhau về dữ liệu giữa hệ thống backoffice và frontoffice

Entity - dossier quản lý thông tin hồ sơ thực hiện thủ tục
* uuid: mã duy nhất của hồ sơ được dùng trong trao đổi
* organizationId: Ánh xạ tới tổ chức tạo ra hồ sơ (trường audit)
* serviceInfoId: Tham chiếu thủ tục hành chính
* serviceDomainIndex: Chuỗi tham chiếu lĩnh vực dùng để tìm kiếm theo cây danh mục           
* dossierTemplateId: Tham chiếu mẫu hồ sơ sử dụng
* govAgencyCode: Mã cơ quan thực hiện thủ tục hành chính    
* govAgencyName: Tên cơ quan thực hiện thủ tục
* govAgencyId: Mã organizationId trong Liferay ánh xạ tổ chức thực hiện thủ tục
* counter: Số đếm hồ sơ của cá nhân, tổ chức  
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
* submitDatetime: Ngày hồ sơ đã gửi thành công trên hệ thống online
* receiveDatetime: Ngày tiếp nhận hồ sơ lần đầu
* receptionNo: Số được tiếp nhận 
* renewDatetime: Ngày đã bổ sung hồ sơ cuối cùng
* estimateDatetime: Ngày hẹn trả hồ sơ mới nhất
* processDatetime: Ngày chuyển giao cho bộ phận xử lý
* finishDatetime: Ngày hoàn thành chuyển bộ phận tiếp nhận
* returnDatetime: Ngày đã trả kết quả xử lý hồ sơ
* archiveDatetime: Ngày chuyển kho lưu trữ hồ sơ (hệ thống online sẽ trùng với khi trả kết quả cuối cùng)
* statusInfo: Thông báo tình trạng mới nhất xử lý hồ sơ
* messageInfo: Thông tin trao đổi xử lý hồ sơ
* updateDatetime: Ngày cập nhật thông tin cuối cùng
* dossierStatus: Trạng thái hiện tại của hồ sơ, tham chiếu danh mục DOSSIER_STATUS.Các trạng thái cơ bản của hồ sơ gồm:
   * new: hồ sơ được tạo mới bởi cá nhân, tổ chức trên hệ thống DVCTT
   * receiving: hồ sơ đang chờ được tiếp nhân trên hệ thống DVCTT
   * received: hồ sơ đã được tiếp nhận
   * processing: hồ sơ đang được xử lý
   * denied: hồ sơ bị từ chối tiếp nhận
   * waiting: hồ sơ đang được chờ bổ sung giấy tờ
   * canceled: hồ sơ đã được rút bởi cá nhân, tổ chức
   * done: hồ sơ đã hoàn thành xử lý (nằm ở bộ phận một cửa)
   * returned: hồ sơ đã trả kết quả
   * archived: hồ sơ đã được cất vào kho lưu trữ (kết thúc hoàn toàn thủ tục)
   * system: hồ sơ đang được hệ thống xử lý (khi trao đổi giữa frontoffice và backoffice)
   * error: hồ sơ đang có lỗi xử lí trong hệ thống
* daysDelay: Số ngày xử lý trễ (được tính tự động) dựa trên estimateDatetime và finishDatetime

Entity - subdossierstatus quản lý trạng thái xử lý đối với các thành phần hồ sơ riêng
* dossierId: Tham chiếu hồ sơ
* fileGroupId: Tham chiếu thành phần hồ sơ riêng
* statusInfo: Thông báo tình trạng mới nhất xử lý hồ sơ
* messageInfo: Thông tin trao đổi xử lý hồ sơ
* updateDatetime: Ngày cập nhật thông tin cuối cùng
* dossierStatus: Trạng thái xử lý đối với thành phần hồ sơ riêng

_Như vậy một hồ sơ có thể có nhiều trạng thái khác nhau phụ thuộc vào quá trình xử lý đối với thành phần hồ sơ riêng của nó._

Entity - dossierlog ghi log toàn bộ quá trình xử lý hồ sơ
* dossierId: Tham chiếu hồ sơ
* dossierStatus: Trạng thái hồ sơ, tham chiếu danh mục DOSSIER_STATUS
* statusInfo: Tình trạng mới nhất xử lý hồ sơ
* messageInfo: Thông tin trao đổi xử lý hồ sơ
* updateDatetime: Ngày cập nhật thông tin xử lý trạng thái hồ sơ
* syncDatetime: Ngày giờ đã đồng bộ thành công trạng thái từ backoffice tới frontoffice

_Khi backoffice và frontoffice nằm cùng hệ thống thì syncDatetime luôn là updateDatetime thể hiện việc đồng bộ luôn thành công ngay tức khắc._
 
Entity filegroup quản lý nhóm giấy tờ trong một hồ sơ
* uuid: mã duy nhất của nhóm hồ sơ được dùng trong trao đổi
* dossierId: Tham chiếu hồ sơ chứa giấy tờ
* dossierPartId: Tham chiếu thành phần của hồ sơ của nhóm (chỉ áp dụng cho thành phần hồ sơ con)
* displayName: Tên hiển thị nhóm
* removed: Cờ đánh dấu nhóm hồ sơ bị xóa
* syncDatetime: Ngày giờ đã gửi đồng bộ dữ liệu giữa frontoffice và backoffice

Entity dossierfile quản lý các giấy tờ trong một hồ sơ
* uuid: mã duy nhất của tài liệu được dùng trong trao đổi
* dossierId: Tham chiếu hồ sơ chứa giấy tờ
* dossierPartId: Tham chiếu thành phần của hồ sơ
* templateFileId: Tham chiếu biểu mẫu của giấy tờ (lấy theo thành phần hồ sơ)
* groupFileId: Tham chiếu nhóm giấy tờ trong hồ sơ
* ownerUserId: Tham chiếu người sở hữu hồ sơ (kho cá nhân)
* ownerOrganizationId: Tham chiếu tổ chức/doanh nghiệp sở hữu hồ sơ (kho tổ chức)
* displayName: Tên hiển thị kèm theo (áp dụng cho giấy tờ khác)
* formData: Dữ liệu form online (chỉ áp dụng giấy tờ loại đơn)
* fileEntryId: attach file lưu trong CSDL (áp dụng cho giấy đơn và giấy khác)
* dossierFileMark: 1-bản chính, 2-bản công chứng, 3-bản chụp. Bản điện tử có chữ kí được coi là bản chính, không có chữ kí được coi là bản chụp. Giá trị 0 là không rõ (không đánh dấu)
* dossierFileType: 1-input (giấy tờ nộp); 2-output (giấy kết quả); 3-reference (giấy tham chiếu)
* dossierFileNo: số hiệu giấy tờ dùng trong quản lý (ví dụ số biên bản, số giấy phép,...) 
* removed: Cờ đánh dấu giấy tờ này đã bị xóa, không còn sử dụng (lưu lại để xem vết sửa đổi)
* original: Cờ đánh dấu giấy tờ là giấy tờ gốc được tải lên hệ thống hoặc được trả về từ kết quả thủ tục
* syncDatetime: Ngày giờ đã gửi đồng bộ dữ liệu giữa frontoffice và backoffice

Tham khảo yêu cầu SRS [tại đây](https://github.com/VietOpenCPS/doc/tree/master/SRS/dossiermgt)

####Portlet - ID 12: Quản lý cấu hình dịch vụ công trực tuyến (cấp 3)
* Xem/thêm/sửa/xóa thành phần hồ sơ (giao diện tương tự quản lý cây thư mục)
* Cấu hình thủ tục hành chính cho các thành phần hồ sơ 

Danh mục hình vẽ:
* Hình giao diện quản lý danh sách mẫu hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/12dossiermgtdossiertemplatelist.png)
* Hình giao diện xem sửa mẫu hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/12dossiermgtdossiertemplateedit.png)
* Hình giao diện xem danh sách các thủ tục liên quan đến mẫu hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/12dossiermgtdossiertemplateserviceinfo.png)
* Hình giao diện cập nhật danh sách các thành phần trong mẫu hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/12dossiermgtdossierpartlist.png)
* Hình giao diện cập nhật một thành phần trong mẫu hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/12dossiermgtdossierpartedit.png)
* Hình giao diện quản lý danh sách cấu hình các dịch vụ công
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/12dossiermgtserviceconfiglist.png)
* Hình giao diện cập nhật cấu hình một dịch vụ công
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/12dossiermgtserviceconfigedit.png)

####Portlet - ID 13: Quản lý hồ sơ/giấy tờ của công dân và tổ chức
* Xem danh sách hồ sơ của cá nhân/tổ chức (có lọc theo trạng thái xử lý)
* Thêm mới hồ sơ với thủ tục lựa chọn 
* Xem/sửa nội dung một hồ sơ, gửi hồ sơ để xử lý 
* Xem kết quả xử lý mới nhất của các hồ sơ
* Tra cứu lịch sử các giao dịch xử lý của hồ sơ 
* Tra cứu giấy tờ của cá nhân/tổ chức

Danh mục hình vẽ:
* Hình giao diện quản lý danh sách hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/13dossiermgtfrontofficedossierlist.png)
* Hình giao diện tạo mới hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/13dossiermgtfrontofficedossiernew.png)
* Hình giao diện sửa đổi thông tin hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/13dossiermgtfrontofficedossierinfo.png)
* Hình giao diện chuẩn bị giấy tờ trong thành phần hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/13dossiermgtfrontofficedossierpart.png)
* Hình giao diện tải và nạp giấy tờ trong hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/13dossiermgtfrontofficedossierfile.png)
* Hình giao diện xem kết quả hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/13dossiermgtfrontofficedossierresult.png)
* Hình giao diện xem lịch sử giao dịch
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/13dossiermgtfrontofficedossierhistory.png)
* Hình giao diện các thao tác trên hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/13dossiermgtfrontofficedossieraction.png)
* Hình giao diện tra cứu giấy tờ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/13dossiermgtfrontofficedossierfilelist.png)

####Portlet - ID 14: Menu phân loại trạng thái hồ sơ
* Thống kê phân loại số hồ sơ theo trạng thái hồ sơ

Danh mục hình vẽ:
* Hình menu danh mục trạng thái hồ sơ
![](https://github.com/VietOpenCPS/doc/blob/master/SRS/dossiermgt/14dossiermgtdossiermenu.png)
  