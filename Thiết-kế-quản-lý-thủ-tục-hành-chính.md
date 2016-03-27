####Các điểm cần lưu ý khi thiết kế dữ liệu
* ServiceInfo phải là một lớp con của Asset. Khi đó trong tương lai có thể cho phép tạo comment, like trên các tra cứu thông tin thủ tục hành chính
* ServiceInfo phải được đặt chế độ fulltext indexing để hỗ trợ tìm kiếm theo từ khóa

####Quản lý lưu trữ tài liệu cho templatefile
Các tệp được lưu trữ theo đường dẫn [groupId]/OpenCPS/templatefiles/[YYYYMMDD]/[filename]
- [groupId] là thư mục home của site lưu trữ dữ liệu
- [YYYYMMDD] là tên thư mục theo định dạng ngày upload tệp dữ liệu
- [filename] là tên tệp được upload lên hệ thống 

   