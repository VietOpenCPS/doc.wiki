#Biên bản họp nhóm Hạ tầng và bảo mật

**Thời gian:** 15h->17h ngày 22/06/2016  
**Địa điểm:** Phòng họp tòa nhà 2A, công ty cổ phần NetNam  

**Các thành viên tham gia:**  
* Lê Anh Tuấn (Netnam)
* Nguyễn Thanh Hải (Netnam)
* Nguyễn Văn Tân (NetNam)  
* Hoàng Anh Tú (FDS)
* Vũ Thảo (Vinades)  

**Nội dung chính**  
* Review lại script cài đặt và tài liệu hướng dẫn cài đặt mariadb theo mô hình Master-Slave   
* Review lại script và tài liệu hướng dẫn cài đặt OpenCPS bằng Docker    
* Chuẩn hóa lại tên thư mục theo đúng tiêu chuẩn của cộng động OpenCPS  
* Kế hoạch triển khai các test case cho tuần tiếp theo    

**Thảo luận** 
* Cần một đường link cố định để tải source code của ứng dụng OpenCPS  
  * Mục đích là để tránh hiện tượng, sau khi release một bản OpenCPS mới lại sinh ra một url mới, dẫn tới người triển khai đóng gói ứng dụng lại phải chỉnh sửa script  
  * Tham khảo cách làm của NukeViet để có được cách lấy các đường dẫn cố định  
* Triển khai các test case với mô hình mariadb master-slave  
  * Trường hợp thứ nhất: Đổi Slave thành master  
    * Gỉa lập Master bị hỏng, ví dụ bị hỏng ổ cứng, rút dây mạng, dừng dịch vụ, ....  
    * Chuyển node slave thành node master tạm thời  
    * Sau khi dựng lại node master cũ, đưa node master cũ trở về master, node master tạm thời trở lại về node slave  
  * Trường hợp thứ hai: Triển khai test case ON/OFF  
    * Master Off  
       * Test với trường hợp tắt node master, sau vài giây bật lại  
        * Insert và update một số bản ghi và kiểm tra sự đồng bộ giữa 2 nodes  
    * Slave Off  
       * Test với trường hợp tắt node slave, sau vài giây bật lại  
       * Insert và update một số bản ghi và kiểm tra sự đồng bộ giữa 2 nodes  
       ( Viết script để đẩy dữ liệu insert vào database với khoảng 1000 bản ghi khác nhau )  
* Trao đổi về cách đặt tên thư mục, tên file để chuẩn hóa, đồng bộ quy định của cộng đồng  

**Công việc tiếp theo:**  
* Triển khai một số test case với mô hình mariadb master-slave
* Chuẩn hóa lại cách đặt tên thư mục, tên file
