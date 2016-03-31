####Các entity dữ liệu

Entity - serviceprocess quản lý các quy trình giải quyết thủ tục hành chính
* processNo: Số hiệu quy trình
* processName: Tên quy trình tạo ra
* description: Mô tả hướng dẫn áp dụng quy trình

Quan hệ 1-n với serviceconfig trong định nghĩa dịch vụ công cấp 3.

Entity - processstep định nghĩa các bước xử lý trong quy trình 
* serviceProcessId: Tham chiếu quy trình chứa bước xử lý        
* stepName: Tên bước trong quy trình
* sequenceNo: Số thứ tự bước trong quy trình
* daysDuration: Số ngày cần thiết để xử lý bước trong quy trình 
* referenceDossierPartId: Tham chiếu thành phần hồ sơ riêng được xử lý tại bước (null nếu là bước xử lý chung cho hồ sơ)
* updateDossierPartId: Tham chiếu thành phần hồ sơ (giấy tờ ra) được cập nhật xử lý tại bước 
* dossierStatus: Tham chiếu trạng thái của hồ sơ theo danh mục DOSSIER_STATUS

_Cần phân biệt trạng thái hồ sơ là góc nhìn của công dân và tổ chức; bước xử lý là góc nhìn quy trình của cán bộ xử lý hồ sơ. Có thể có rất nhiều bước xử lý trong quy trình nhưng số trạng thái hồ sơ là hữu hạn đối với người làm thủ tục_

Entity - stepallowance định nghĩa các vai trò được xử lý trên hồ sơ 
* processStepId: Tham chiếu bước xử lý        
* roleId: Tham chiếu role được phân quyền. Các role này phải tương ứng với các chức vụ trong cơ quan thực hiện.
* readOnly: Chỉ được xem không được thực hiện các thao tác 

Entity - processworkflow định nghĩa luồng dịch chuyển giữa các bước
* serviceProcessId: Tham chiếu quy trình xử lý          
* preProcessStepId: Trạng thái nguồn = 0 là trạng thái bắt đầu của quy trình (khi hồ sơ chưa có)      
* postProcessStepId: Trạng thái đích = 0 là trạng thái kết thúc của quy trình xử lý (khi hồ sơ đã đóng, không còn xử lý nữa)
* autoCondition: Mã điều kiện để tự động chuyển dịch bước sang bước tiếp theo (xử lý ngầm bởi hệ thống). Bằng null nếu thao tác phải được thực hiện thủ công bởi cán bộ xử lý.
   * new: hồ sơ được tạo mới bằng hệ thống một cửa
   * send: hồ sơ được nhận mới bằng hệ thống online 
   * renew: hồ sơ bổ sung mới trên hệ thống một cửa
   * resend: hồ sơ bổ sung mới trên hệ thống online
   * delay mm: dịch chuyển tự động sau một thời gian mm phút
   * newpay: hồ sơ có phiếu thanh toán gửi tới hê thống
   * payok: hồ sơ được xác nhận đã thanh toán hợp lệ
   * cancel: hồ sơ có yêu cầu rút gửi tới hệ thống
   * tag label: hồ sơ được đánh tag với giá trị label
* actionName: Tên mô tả hành động xử lý hồ sơ (đươc hiển thị trên nút của form xử lý)     
* userAssignment: Đánh dấu bước này phải có phân công cụ thể người xử lý cho bước tiếp theo. Chỉ dùng cho trường hợp thao tác thủ 
* dataValidation: Cờ đánh dấu chỉ cho phép chuyển dịch sau khi đã có dữ liệu mới sinh ra tại bước xử lý (có nhập form hoặc attach file kết quả). Chỉ dùng cho trường hợp thao tác thủ công
          
Entity - processorder quản lý các phiếu xử lý hồ sơ
* serviceInfoId: Tham chiếu thủ tục hành chính của hồ sơ
* dossierTemplateId: Tham chiếu mẫu hồ sơ thủ tục hành chính
* govAgencyCode: Mã cơ quan thực hiện thủ tục hành chính
* govAgencyName: Tên cơ quan thực hiện thủ tục
* govAgencyId: Mã organizationId trong Liferay của cơ quan thực hiện
* serviceProcessId: Tham chiếu quy trình thực hiện thủ tục 
* dossierId: Tham chiếu hồ sơ được thực hiện xử lý
* fileGroupId: Tham chiếu thành phần hồ sơ riêng được xử lý (null nếu là phiếu xử lý cho hồ sơ chính)
* processStepId: Tham chiếu bước xử lý hiện tại của phiếu (=0 kết thúc xử lý phiếu)
* dossierFileId: Tham chiếu tài liệu được tạo ra hoặc tham chiếu tại bước xử lý. (Chú ý một tài liệu tạo ra thì chắc chắn phải có dữ liệu form hoặc file attach kèm theo)
* actionUserId: Người xử lý hồ sơ cuối cùng
* actionDatetime: Thời điểm xử lý hồ sơ cuối cùng
* actionNote: Ghi chú xử lý hồ sơ kèm theo
* assignToUserId: Cán bộ được phân công xử lý hồ sơ hiện tại
* processWorkflowId: Tham chiếu luồng xử lý đã lựa chọn thực hiện tại bước (null nếu bước đang chờ xử lý)
* dossierStatus: Trạng thái xử lý hồ sơ hiện tại. Bình thường trạng thái của phiếu phải trùng với trạng thái của bước xử lý (bước đang chờ xử lý). Nếu ở trạng thái system tức là đang chờ hệ thống xử lý ngầm. Trạng thái error là xử lý bị lỗi. Khi đó người dùng không thể tác động xử lý trên hồ sơ. 
* errorInfo: Thông báo lỗi xử lý của hệ thống

Entity - actionhistory quản lý lịch sử của các phiếu xử lý hồ sơ (được sinh ra khi có chuyển dịch giữa các bước)
* processOrderId: Tham chiếu phiếu xử lý  
* processWorkflowId: Tham chiếu luồng xử lý trong quy trình 
* actionDatetime: Ngày thực hiện xử lý 
* stepName: Tên bước xử lý
* actionName: Tên thao tác xử lý
* actionNote: Ghi chú của người xử lý hồ sơ
* actionUserId: Người xử lý hồ sơ
* daysDoing: Số ngày đã thực hiện xử lý 
* daysDelay: Số ngày bị trễ hẹn so với quy định 

_Khi các action được thực hiện trong quy trình thì có thể tạo ra các log chuyển dịch trạng thái của hồ sơ tương ứng. Log này sẽ được đồng bộ với hệ thống frontoffice để công dân và tổ chức biết quá trình xử lý hồ sơ_

####Portlet ID 15 - Quản lý quy trình xử lý hồ sơ
* Định nghĩa quy trình
* Cấu hình các bước xử lý
* Cấu hình thao tác chuyển dịch giữa các bước xử lý trong quy trình
* Gắn quy trình cho các dịch vụ công đã được thiết lập

Danh sách màn hình:

####Portlet ID 16 - Quản lý việc xử lý hồ sơ của cán bộ
* Xem các phiếu hồ sơ chờ thực hiện xử lý
* Xem nội dung hồ sơ với các thành phần kèm theo
* Thực hiện xử lý hồ sơ theo phân công, xử lý các dữ liệu tại bước xử lý
* Xem lịch sử xử lý hồ sơ
* Xem danh sách hồ sơ vừa mới được cán bộ xử lý

####Portlet ID 17 - Tra cứu, tìm kiếm kho lưu trữ hồ sơ, giấy tờ (backoffice)
* Tìm kiếm và lọc hồ sơ theo trạng thái, lĩnh vực thủ tục
* Xem chi tiết nội dung một hồ sơ 
* Xem chi tiết toàn bộ quá trình xử lý hồ sơ 
* Tra cứu, tìm kiếm các loại giấy tờ trong kho hồ sơ 



