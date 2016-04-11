####Quản lý lưu trữ tài liệu cho dossierfile
Các giấy tờ khi được tạo mới trên backoffice (khi nhận hồ sơ mới hoặc khi tạo mới giấy tờ kết quả) được lưu trữ theo nguyên tắc sau đường dẫn sau
[groupId]/opencps/dossierfiles/[orgid]/YYYY/MM/[dossierid]/[filename]
- [groupId] là thư mục home của site lưu trữ dữ liệu
- [orgid] mã id của tổ chức tiếp nhận xử lý hồ sơ
- [dossierid] là mã id hệ thống của hồ sơ
- [filename] tên tệp lưu trữ


####Xử lý hồ sơ và chuyển dịch trạng thái
Quá trình xử lý chuyển dịch trạng thái được thực hiện thông qua tiến trình ngầm giống như xử lý bên hệ thống frontoffice. Giao diện UI chỉ có chức năng chuyển trạng thái phiếu xử lý sang trạng thái system và gửi thông điệp cho xử lý ngầm bởi backend. Trong quá trình xử lý backend nếu gặp lỗi thì hồ sơ được chuyển về trạng thái error. Nếu không trạng thái mới của hồ sơ sẽ được thiết lập theo đúng cấu hình của quy trình.

