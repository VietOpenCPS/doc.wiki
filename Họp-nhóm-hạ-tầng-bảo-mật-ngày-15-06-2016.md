#Biên bản họp nhóm Hạ tầng và bảo mật

**Thời gian:** 15h->17h ngày 15/06/2016  
**Địa điểm:** Phòng họp tòa nhà 2A, công ty cổ phần NetNam  

**Các thành viên tham gia:**  
* Lê Anh Tuấn (Nentam)
* Nguyễn Thanh Hải (Netnam)
* Nguyễn Văn Tân (NetNam)  
* Hoàng Anh Tú (FDS)
* Vũ Thảo (Vinades)  

**Nội dung chính**  
* Trao đổi về mô hình database master-slave  
* Các công việc liên quan đến đóng gói ứng dụng OpenCPS  
* Trao đổi về viết test case cho ứng dụng OpenCPS  


**Thảo luận**  
* Trao đổi về mô hình database master-slave  
  * Tạm thời anh Tú FDS sẽ lead vấn đề này  
  * Kết qủa đầu ra mong muốn:  
    * Tài liệu hướng dẫn cài đặt  
    * Script cài đặt  
    * Kết qủa các test case:  
      * Node on/off  
      * Performance  
      * Backup/restore  
      * Đổi slave thành master  
      * Khi master-slave mất kết nối với nhau  
    * Xây dựng hệ thống monitoring  
    * Performance tuning  
* Các công việc liên quan đên đóng gói ứng dụng Docker cho người dùng Offline
  * Tân.NV đóng gói ứng dụng Docker sử dụng Docker images 
  * Sau đó viết script triển khai ứng dụng cho người dùng Offline
  * Đã có script chạy thử cho mọi người, tại đường dẫn:  https://github.com/VietOpenCPS/deploy/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-tri%E1%BB%83n-khai-%E1%BB%A9ng-d%E1%BB%A5ng-OpenCPS-Offline-cho-ng%C6%B0%E1%BB%9Di-d%C3%B9ng  
* Trao đổi về viết test case cho ứng dụng OpenCPS  
  * Nếu không viết test case -> Sẽ không thể test hết được các quy trình  
  * Muốn có CI/CD thì cần phải có test case cho ứng dụng  
  * Vấn đề này sẽ cần phải trao đổi thêm với đội Dev  

**Công việc tiếp theo:**  
* Tân.NV phối hợp với a Tú FDS hoàn thành các tài liệu và script triển khai ứng dụng cho người dùng Offline  
* Anh Tú FDS viết tài liệu cài đặt và các script cài đặt hệ thống databse mariadb master - slave  
* CI/CD  