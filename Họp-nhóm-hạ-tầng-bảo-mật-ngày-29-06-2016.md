#Biên bản họp nhóm Hạ tầng và bảo mật

**Thời gian:** 15h->17h ngày 29/06/2016  
**Địa điểm:** Phòng họp tòa nhà 2A, công ty cổ phần NetNam  

**Các thành viên tham gia:**  
* Lê Anh Tuấn (Netnam)
* Nguyễn Thanh Hải (Netnam)
* Nguyễn Văn Tân (NetNam)  
* Hoàng Anh Tú (FDS)

**Nội dung chính**  
* Review lại script cài đặt và tài liệu hướng dẫn cài đặt mariadb theo mô hình Master-Slave   
* Review lại script và tài liệu hướng dẫn cài đặt OpenCPS bằng Docker    
* Chuẩn hóa lại tên thư mục theo đúng tiêu chuẩn của cộng động OpenCPS  
* Review lại việc triển khai một số test case với mô hình mariadb master-slave  
* Kế hoạch triển khai các test case cho tuần tiếp theo    

**Thảo luận** 
* Triển khai các test case với mô hình mariadb master-slave  
  * Review lại trường hợp thứ nhất: Đổi Slave thành master  
    * Gỉa lập Master bị hỏng, ví dụ bị hỏng ổ cứng, rút dây mạng, dừng dịch vụ, ....  
    * Chuyển node slave thành node master tạm thời  
    * Sau khi dựng lại node master cũ, đưa node master cũ trở về master, node master tạm thời trở lại về node slave  
  * Review lại trường hợp thứ hai: Triển khai test case ON/OFF  
    * Master Off  
       * Test với trường hợp tắt node master, sau vài giây bật lại  
        * Insert và update một số bản ghi và kiểm tra sự đồng bộ giữa 2 nodes  
    * Slave Off  
       * Test với trường hợp tắt node slave, sau vài giây bật lại  
       * Insert và update một số bản ghi và kiểm tra sự đồng bộ giữa 2 nodes  
       ( Viết script để đẩy dữ liệu insert vào database với khoảng 1000 bản ghi khác nhau )  
* 
* Trao đổi về cách đặt tên thư mục, tên file để chuẩn hóa, đồng bộ quy định của cộng đồng  

**Công việc tiếp theo:**  
* Tài liệu hóa các Issues của MariaDB Master-Slave
* Test Case Backup/Restore khi hệ thống Mariadb-Master-Slave gặp sự cố   
* Chuẩn hóa lại cách đặt tên thư mục, tên file  
* Viết lại bố cục của file README  