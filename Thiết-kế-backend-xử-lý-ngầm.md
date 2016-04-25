Các kênh SerialDestination được tạo ra với id như sau
* opencps/frontoffice/out/destination
* opencps/backoffice/out/destination
* opencps/backoffice/engine/destination
* opencps/backoffice/engine/callback

Các listener được tạo ra với id tương ứng như sau
* opencps.listener.SyncFromFrontOffice
* opencps.listener.SyncFromBackOffice
* opencps.listener.BackOfficeProcessEngine
* opencps.listener.BackOfficeProcessCallback
* opencps.listener.MsgOutFrontOffice
* opencps.listener.MsgOutBackOffice

Cấu trúc message gửi đến kênh opencps/frontoffice/out/destination
* Trường "action": submit - gửi hồ sơ lần đầu, resubmit - gửi hồ sơ bổ sung, pay - gửi thông tin thanh toán, cancel - rút hồ sơ, close - đóng hồ sơ, change - yêu cầu sửa đổi hồ sơ
* Trường "dossierId": chứa mã số hồ sơ mục tiêu thực hiện action
* Trường "fileGroupId": chứa thông tin resubmit cho phần hồ sơ riêng nào (ngầm định = 0 là cho hồ sơ chính)

Trình tự xử lý trong opencps.listener.SyncFromFrontOffice
* Kiểm tra serviceMode của hồ sơ, chỉ xử lý khi có giá trị là 3; nếu không thì bỏ qua
* Nếu là submit cho hồ sơ chưa gửi, kiểm tra govAgencyOrganizationId = 0, nếu khác null chuyển trạng thái hồ sơ sang error và ghi log (khi hồ sơ được tạo mới bởi cá nhân, tổ chức thì thiết lập govAgencyOrganizationId = 0)
* Trường hợp submit lần đầu, thiết lập govAgencyOrganizationId với giá trị tổ chức tương ứng lấy qua serviceConfigId. Kiểm tra tất cả các filegroup và dossierfile (không bị xóa) thuộc hồ sơ để thiết lập govAgencyOrganizationId cơ quan thực hiện thủ tục và đặt cờ syncStatus = 2 đánh dấu việc đồng bộ thành công.
* Sau khi cập nhật trạng thái thành công hồ sơ cho submit lần đầu, gửi một msg tới kênh opencps/backoffice/engine/destination để kích hoạt quy trình với action: submit và mã hồ sơ tương ứng.
* Trường hợp resubmit (govAgencyOrganizationId <> 0), kiểm tra các dossierfile nằm trong filegroup tương ứng (nếu có) để cập nhật govAgencyOrganizationId + syncStatus = 2.
* Sau khi cập nhật trạng thái cho resubmit thì gửi một msg tới kênh opencps/backoffice/engine/destination với action là resubmit, dossierId và fileGroupId tương ứng.
* Cập nhật log xử lý hồ sơ theo các action tương ứng. 

_Chú ý khi nhấn các nút submit hay resubmit phải kiểm tra trước điều kiện gửi hồ sơ có thỏa mãn hay không. Nếu thỏa mãn thì mới cập nhật trạng thái hồ sơ sang system và gửi thông điệp lên kênh opencps/frontoffice/out/destination_

Cấu trúc message gửi đến kênh opencps/backoffice/out/destination
* Trường dossierId: hồ sơ được xử lý
* Trường fileGroupId: xử lý cho thành phần hồ sơ riêng
* Trường dossierStatus: trạng thái mới của hồ sơ => null nếu ko có cập nhật trạng thái mới
* Trường actionInfo: hành động thay đổi trạng thái
* Trường messageInfo: thông điệp gửi kèm theo
* Trường sendResult: cờ đánh dấu có trả kết quả 
* Trường requestPayment: cờ đánh dấu có yêu cầu thanh toán cần đồng bộ
 
Trình tự xử lý trong opencps.listener.SyncFromBackOffice
* Đồng bộ trạng thái mới của hồ sơ (theo như yêu cầu), cập nhật log hồ sơ
* Đối với hồ sơ có serviceMode = 3 (hồ sơ được tạo bởi frontoffice) thì đồng bộ các kết quả và yêu cầu thanh toán có syncStatus = 1 bằng cách cập nhật ownerUserId và ownerOrganizationId
* Gửi kết quả xử lý đồng bộ hồ sơ (trạng thái ok) về kênh opencps/backoffice/engine/callback 

_Chú ý khi khai báo các listener trên kênh opencps/backoffice/out/destination thì phải luôn khai báo SyncFromBackOffice là listener được xử lý đầu tiên (dùng SerialDestination)_

Cấu trúc message gửi đến kênh opencps/backoffice/engine/destination
* Trường "action": submit - gửi hồ sơ lần đầu, resubmit - gửi hồ sơ bổ sung, pay - gửi thông tin thanh toán, cancel - rút hồ sơ, close - đóng hồ sơ, change - yêu cầu sửa đổi hồ sơ
* Trường "dossierId": chứa mã số hồ sơ mục tiêu thực hiện action
* Trường "fileGroupId": chứa thông tin resubmit cho phần hồ sơ riêng nào (ngầm định = 0 là cho hồ sơ 