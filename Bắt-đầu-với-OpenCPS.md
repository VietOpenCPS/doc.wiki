Phần mềm OpenCPS là phần mềm lõi phục vụ cung cấp dịch vụ công ở các cấp độ 2,3,4 (với các hình thức hồ sở chỉ nộp trực tiếp, hồ sơ chỉ nộp trực tuyến, hoặc song song cả hai hình thức) phù hợp với quy định của Nhà nước Việt Nam về thủ tục hành chính và các quy định của Bộ Thông tin và Truyền thông về dịch vụ công trực tuyến các cấp độ. Phần mềm có khả năng tùy biến cao bao gồm 3 thành phần :
- Thành phần front-end : Có 2 thành phần :
  + Thành phần cho người dân (frontoffice) : Nộp hồ sơ trực tiếp, nộp hồ sơ trực tuyến, tra cứu thông tin thủ tục hành chính, trả kết quả trực tuyến, thanh toán điện tử và sử dụng chữ ký số, tra cứu tình trạng xử lý hồ sơ và các chức năng tiện ích khác. Tương thích với mobile với một số chức năng tra cứu.
  + Thành phần cho cán bộ xử lý hồ sơ (backoffice) : Tiếp nhận hồ sơ, xử lý hồ sơ theo quy trình, thống kê báo cáo, tra cứu hồ sơ thủ tục hành chính và các chức năng tiện ích. Tương thích với mobile với một số chức năng không đòi hỏi xử lý phức tạp.
- Thành phần back-end : Bao gồm quản trị CSDL, người dùng, phân quyền, cấu hình hệ thống, định nghĩa quy trình, các chức năng bảo mật và các chức năng hệ thống khác.
- Thành phần tra cứu dữ liệu trên mobile : Là ứng dụng native app cho phép tra cứu dữ liệu kết quả thủ tục hành chính trên mobile, cung cấp ,thống kê báo cáo phục vụ các mục tiêu khác nhau.

OpenCPS định hướng kiến trúc tách biệt back-end và front-end, cho phép:
- Tùy biến giao diện dạng theme.
- Tích hợp với các thành phần xác thực người dùng như OpenLDAP, AD.
- Cho phép tích hợp nhiều front-end trên các công nghệ khác nhau như Java, php, .Net vv... 