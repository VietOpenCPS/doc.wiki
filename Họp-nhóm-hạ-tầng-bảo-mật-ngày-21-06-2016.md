#Biên bản họp nhóm Hạ tầng và bảo mật

**Thời gian:** 16h->19h ngày 01/06/2016  
**Địa điểm:** Phòng họp tòa nhà 2B, công ty cổ phần NetNam  

**Các thành viên tham gia:**  
* Nguyễn Thanh Hải (Netnam)
* Nguyễn Văn Tân (NetNam)  
* Trần Anh Dũng (NetNam)  
* Tạ Tuấn Anh (FDS)  
* Vũ Đăng Khoa: (FDS)  
* Hoàng Anh Tú (FDS)
* Vũ Thảo (Vinades)  
* Lê Hiếu (Fujitsu)

**Nội dung chính**  
* Quy trình đóng gói ứng dụng OpenCPS  
* Trao đổi về viết test case cho ứng dụng OpenCPS  
* Anh Hiếu Fujitsu trình bày và trao đổi về CI/CD  

**Thảo luận**  
* Quy trình đóng gói ứng dụng OpenCPS  
  * Cần chỉ ra được bước nào trong quy trình đóng gói sản phẩm đội Dev phải làm, bước nào thuộc về đội hạ tầng  
  * Anh Khoa viết ra quy trình đóng gói sản phẩm  
    * Từ 1 VPS Centos, download source từ github về và làm sao để chạy ra được ứng dụng
* Thảo luận về viết test case  
  * Liệu có cần phải viết test case cho ứng dụng OpenCPS?  
  * Khi số dòng code tăng lên, số lượng module tích hợp lớn thì làm sao có thể kiểm soát được source code?
  * Để có thể sử dụng CI/CD trong tự động hóa qúa trình triển khai, kiểm thử thì viết test case là điểu bắt buộc đối với lập trình viên.  
  * Vì vậy các lập trình viên nên bắt đầu học viết case case từ khi ứng dụng bắt đầu phát triển.  

* Trao đổi về kịch bản test 
  * Tính toán được số lượng Concurrent trên ứng dụng Liferay
  * Cần đưa ra được yêu cầu dung lượng database lớn nhất có thể của hệ thống  
  * Hệ thống hiện tại chưa cần thiết phải áp dụng mô hình database cluster nên ưu tiên trước mắt sẽ áp dụng mô hình Databse Master-Slave (Active-standby)  

* Anh Hiếu Fujitsu trình bày và trao đổi về CI/CD  
  * Slide của buổi trình ở link sau, mọi người có thể tham khảo:
    * https://docs.google.com/presentation/d/1WJ0pN26Enr7A9cmVhZ7EALA7oK0D0xUIICRbobK_BuY/edit#slide=id.p4  

**Công việc tiếp theo:**  
* Anh Khoa viết ra quy trình đóng gói ứng dụng:  
  * Từ 1 máy chạy hệ điều hành Centos, sau khi download source từ github về làm sao chạy ra được ứng dụng.  
  * Thảo luận về Database Master-Slave (Active-standby)  
