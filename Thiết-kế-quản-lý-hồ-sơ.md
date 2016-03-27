####Các điểm cần lưu ý khi thiết kế dữ liệu
- Dossier phải là một lớp con của Asset. Khi đó trong tương lai có thể bổ sung các trường thông tin đặc biệt cho nó
- ServiceConfig, Dossier, DossierFile phải được đặt chế độ fulltext indexing để hỗ trợ tìm kiếm theo từ khóa

####Quản lý lưu trữ tài liệu cho dossierfile
Các giấy tờ của công dân được lưu trữ theo đường dẫn [groupId]/OpenCPS/dossierfiles/citizen/[userid]/[dossierNo]/[filename]
- [groupId] là thư mục home của site lưu trữ dữ liệu
- [userid] mã id của tài khoản công dân
- [dossierNo] số thứ tự của hồ sơ
- [filename] tên tệp lưu trữ

Các giấy tờ của tổ chức được lưu trữ theo đường dẫn [groupId]/OpenCPS/dossierfiles/bussiness/[orgid]/[dossierNo]/[filename]
- [groupId] là thư mục home của site lưu trữ dữ liệu
- [orgid] mã id của tài khoản tổ chức
- [dossierNo] số thứ tự của hồ sơ
- [filename] tên tệp lưu trữ
