###Các entity dữ liệu

Entity - serviceprocess quản lý các quy trình giải quyết thủ tục hành chính
* processNo: Số hiệu quy trình
* processName: Tên quy trình tạo ra
* description: Mô tả hướng dẫn áp dụng quy trình
* organizationId: Cơ quan áp dụng quy trình. Lựa chọn từ danh mục các org được ánh xạ với workingunit (có isEmployer là 1)

Quan hệ 1-n với serviceconfig trong định nghĩa dịch vụ công cấp 3.

Entity - processstep định nghĩa các bước xử lý trong quy trình 
* serviceProcessId: Tham chiếu quy trình chứa bước xử lý        
* stepName: Tên bước trong quy trình          
* sequenceNo: Số thứ tự bước trong quy trình
* daysDuration: Số ngày cần thiết để xử lý trong quy trình 
* inputForm: Form động xử lý riêng của bước trong quy trình

Entity - steppermission định nghĩa các vai trò được xử lý trên hồ sơ 
* processStepId: Tham chiếu bước xử lý        
* roleId: Tham chiếu role được phép xử lý bước. Các role này phải tương ứng với các chức vụ trong cơ quan thực hiện.

Entity - stepflow định nghĩa luồng dịch chuyển giữa các bước
* serviceProcessId: Tham chiếu quy trình xử lý          
* preProcessStepId: Trạng thái nguồn = 0 là trạng thái bắt đầu của quy trình (khi hồ sơ chưa có)      
* postProcessStepId: Trạng thái đích = 0 là trạng thái kết thúc của quy trình xử lý (khi hồ sơ đã đóng, không còn xử lý nữa)
* autoCondition: Mã điều kiện để tự động chuyển dịch bước sang bước tiếp theo.
   * delay mm: dịch chuyển tự động sau một thời gian mm phút
   * abc
* actionName: Tên mô tả hành động xử lý hồ sơ (đươc hiển thị trên nút của form xử lý)     
* dossierStatus: Kết thúc một bước hồ sơ được phân trạng thái mới
* userAssignment: Đánh dấu bước này phải được phân công cụ thể người xử lý.
* newProcessOrder: Chuyển dịch tạo phiếu xử lý (con) mới để thực hiện //
* rollbackable: Cờ đánh dấu luồng chuyển dịch có thể thực hiện rollback hay không
          
Entity - processorder quản lý các phiếu xử lý hồ sơ
* govAgencyId: Tham chiếu tổ chức thực hiện xử lý thủ tục
* dossierId: Tham chiếu hồ sơ được thực hiện xử lý
* serviceProcessId: Tham chiếu quy trình xử lý hồ sơ
* parentProcessOrderId: Tham chiếu phiếu xử lý cha. Một hồ sơ luôn có một phiếu xử lý gốc và có thể có nhiều phiếu phụ
* processStepId: Tham chiếu bước xử lý hiện tại của phiếu
* dossierStatus: Trạng thái hiện tại của phiếu xử lý
* lastDatetime: Ngày cập nhật phiếu xử lý lần cuối
* lastStepFlowId: Bước xử lý cuối cùng của phiếu xử lý
* orderNote: Ghi chú xử lý hồ sơ
* assignToUserId: Cán bộ được phân công xử lý hồ sơ



