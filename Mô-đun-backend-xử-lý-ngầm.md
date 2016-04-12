Mô đun backend quản lý tất cả các tác vụ ngầm được xử lý trong hệ thống. Nó được sử dụng để liên kết việc xử lý giữa các mô đun và thực hiện các công việc dạng cronjob. Mô đun backend được phân tách nhỏ thành các nhiệm vụ xử lý khác nhau như sau:
* Tiếp nhận yêu cầu xử lý hồ sơ của công dân/doanh nghiệp, gửi hồ sơ sang hệ thống backoffice
* Tiếp nhận thông tin trạng thái và kết quả xử lý hồ sơ từ backoffice để cập nhật thông tin trên frontoffice
* Tiếp nhận thông tin hồ sơ và yêu cầu từ frontoffice và cập nhật vào hệ thống backoffice
* Theo dõi xử lý các tác vụ trên hồ sơ theo yêu cầu của người dùng dựa trên luồng công việc
* Kiểm tra để kích hoạt các tác vụ được xử lý tự động trên hồ sơ theo thời gian định kì
* Trả kết quả, thông báo trạng thái xử lý hồ sơ từ hệ thống backoffice sang hệ thống frontoffice 

Tất cả các công việc xử lý ngầm luôn được cấu hình để có thể thực hiện ở 2 chế độ trao đổi thông tin khác nhau remote (backoffice tách khỏi hệ thống frontoffice) và local (backoffice cùng chung một hệ thống với frontoffice).   