#Biên bản họp nhóm Hạ tầng và bảo mật

**Thời gian:** 15h->17h ngày 13/07/2016  
**Địa điểm:** Phòng họp tầng 5 tòa nhà VAPA số 4 ngõ 3 Tôn Thất Thuyết

**Các thành viên tham gia:**  
* Nguyễn Văn Tân (NetNam)  
* Hoàng Anh Tú (FDS)

**Nội dung chính**    
* Review lại việc triển khai một số test case với mô hình mariadb master-slave  
* Trao đổi về quy trình đóng gói ứng dụng OpenCPS  
* Kế hoạch công việc cho tuần tiếp theo   

**Thảo luận**  
* Vấn đề test hiệu năng với mô hình mariadb master-slave  
  * Chưa hiểu rõ yêu cầu bài toán, cần làm sáng tỏ hơn về yêu cầu này, bao gồm:  
    * Số request đồng thời và trung bình của hệ thống là bao nhiêu?  
    * Hệ thống testbed, các cấu hình phần cứng cần thiết và đơn vị nào sẽ cung cấp?  
    * ...
* Trao đổi về quy trình đóng gói ứng dụng, bao gồm  
  * Script tạo ra file .war của ứng dụng --> Đã hoàn thành  
  * Script triển khai ứng dụng OpenCPS --> Đã hoàn thành và sẽ tối ưu hóa dần  
  * Nhóm sẽ áp dụng 2 file scripts trên để đóng gói ứng dụng trên Docker Image  
  * Về cơ bản đã có các script để sẵn sàng đóng gói và triển khai ứng dụng OpenCPS  

**Công việc tiếp theo:**  
* Tối ưu hóa file script tạo file .war  
* Tối ưu hóa file script triển khai ứng dụng OpenCPS  
* Sử dụng 2 scripts trên để đóng gói ứng dụng trên Docker Image
