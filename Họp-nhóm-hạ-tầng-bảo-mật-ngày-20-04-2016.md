#Biên bản họp nhóm Hạ tầng và bảo mật

**Thời gian:** 15h->17h ngày 20/04/2016  
**Địa điểm:** Phòng họp tòa nhà 2A, công ty cổ phần NetNam  

**Các thành viên tham gia:**  
* Lê Anh Tuấn (NetNam)
* Nguyễn Thanh Hải (Netnam)
* Nguyễn Văn Tân (NetNam)  
* Trần Anh Dũng (NetNam)  
* Trương Anh Tuấn (iWay)  
* Nguyễn Năng Thắng (iWay)  
* Vũ Thảo (Vinades)  

**Nội dung chính**  
* Trao đổi về giải pháp Database cluster  
* Hiện trạng triển khai hệ thống Testbed
* Trình bày về Docker Cluster sử dụng Swarm, Consul để áp dụng cho mô hình Database Cluster

**Thảo luận**
* Vấn đề Database Cluster
  * Mr. Thảo đã tìm ra cách giải quyết vần đề sau khi hệ thống gặp vấn đề, ví dụ như hệ thống bị sập nguồn thì node matter không tự động start làm matter nếu như nó khởi động sau các node khác  
* Trao đổi về một số tình huống cần kiểm tra kĩ:  
  * Thử trường hợp một số node chết, sau đó khởi động lại để xem hệ thống hoạt động như thế nào 
  * Thử trường hợp một một process nào đấy xử lý lâu, vì chờ lâu quá nên kill mất tiến trình thì hệ thống sẽ bị ảnh hưởng ra sao?   
  * Thử trường hợp một node bị hỏng ổ cứng thì hệ thống hoạt động ra sao? Cách khắc phục như thế nào?  
  * Kiểm tra hoạt động load balancing của hệ thống.  
  * Về việc monitoring hệ thống: Ví dụ sẽ sử dụng tool gì?  
* Chuẩn hóa tài liệu cài đặt  
  * Các thành viên cần làm tài liệu cài đặt, tài liệu tìm hiểu để chia sẻ cho cộng đồng, các thành viên khác trong nhóm.  
  
**Công việc tiếp theo:**  
* Về việc chuẩn hóa tài liệu cài đặt Maria cluster: Mr. Thảo sẽ làm và gửi lại cho các thành viên tham khảo  
* Tìm hiểu thêm về các giải pháp Database cluster  
* Tìm hiểu hệ thống Database Cluster (Mariadb/Galera) nếu sử dụng Docker:   
  * Tìm hiểu mô hình hoạt động  
  * Trao đổi thêm với cộng đồng và các chuyên gia về Docker  
