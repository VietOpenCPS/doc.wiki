Các thông báo tương ứng với các sự kiện phát sinh gửi lên 2 kênh dành riêng cho notification gồm.
* opencps/frontoffice/notification/destination
* opencps/backoffice/notification/destination

Sử dụng các listener để phân phối message đến nơi nhận

Danh sách các loại event có thể gửi đến kênh của backoffice: mục đích để thông báo cho cán bộ xử lý
* Hồ sơ mới gửi chờ tiếp nhận: mã 101
* Hồ sơ được bổ sung thêm tài liệu: mã 102
* Hồ sơ nhận thông báo thanh toán mới: mã 103
* Hồ sơ có yêu cầu được rút: mã 104
* Hồ sơ có thông báo lỗi kết quả trả về: mã 105
* Hồ sơ chuyển tới cán bộ xử lý: mã 106
* Hồ sơ sắp hết hạn xử lý: mã 107
* Hồ sơ đã quá hạn xử lý: mã 108
* Hồ sơ cần trả kết quả bởi bộ phận một cửa: mã 109
* Hồ sơ bị lỗi xử lý: mã 301
* Hồ sơ bị delay trong hệ thống: mã 302

Danh sách các loại event có thể gửi đến kênh của frontoffice: mục đích để thông báo cho người dân và doanh nghiệp
* Hồ sơ đã gửi chờ tiếp nhận: mã 201
* Hồ sơ đã được tiếp nhận xử lý: mã 202
* Hồ sơ bị từ chối tiếp nhận: mã 203
* Hồ sơ có yêu cầu bổ sung: mã 204
* Hồ sơ có yêu cầu thanh toán: mã 205
* Hồ sơ đã hoàn thành xử lý: mã 206
* Hồ sơ đã được trả kết quả: mã 207
* Hồ sơ được chấp thuận rút: mã 208
* Hồ sơ được xử lý cấp lại kết quả: mã 209
* Hồ sơ bị lỗi xử lý: mã 301
* Hồ sơ bị delay trong hệ thống: mã 302
 
Các event phải được phân tích và tạo ra bởi mã nguồn của backend theo tình huống cụ thể. Do đó danh sách các event là cố định, khi bổ sung thêm event mới thì phải thay đổi mã nguồn chương trình.

Cấu trúc dữ liệu sinh ra cho mỗi event thông báo gồm
* mã sự kiện thông báo
* user nhận thông báo trực tiếp (to)
* user nhận thống báo gián tiếp (cc)
* mã hồ sơ (oid)
* tiêu đề thông báo
* nội dung mô tả thông báo (html)

Các đối tượng nhận thông báo sẽ được nhận thông báo trên inbox hệ thống (ngầm định) và thông qua kênh email

Quản lý đăng kí thông báo qua restful. Việc đăng kí nhận thông báo theo nguyên tắc gồm các thông tin sau:
* pattern mã của sự kiện
* địa chỉ url gọi để thông báo

Pattern mã sự kiện:
* 000 tất cả các sự kiện
* 100 các sự kiện nhóm 1
* 200 các sự kiện nhóm 2
* 300 các sự kiện nhóm 3
* x0x chỉ một sự kiện cụ thể

Nguyên tắc url là url?code=mã sự kiện&oid=mã hồ sơ&to=ds người nhận trực tiếp&cc=ds người nhận gián tiếp

