#Biên bản họp nhóm Hạ tầng và bảo mật

**Thời gian:** 15h->17h ngày 27/07/2016  
**Địa điểm:** Phòng họp tầng 5 tòa nhà VAPA số 4 ngõ 3 Tôn Thất Thuyết

**Các thành viên tham gia:**  
* Lê Anh Tuấn (NetNam)
* Nguyễn Thanh Hải (NetNam)
* Nguyễn Văn Tân (NetNam)  
* Vũ Thảo (Vinades)
* Hoàng Anh Tú (FDS)

**Nội dung chính**    
* Quy trình và script đóng gói file .war  
* Quy trình và script triển khai ứng dụng OpenCPS trên máy chủ vật lý  
* Kế hoạch đóng gói ứng dụng sử dụng Docker  
* Các bài test performance của hệ thống Mariadb master-slave  

**Thảo luận**  
* Đóng gói ứng dụng OpenCPS
  * Hiện tại bản Liferay 6.2 và Jboss 7.1.3 đang có một số vấn đề nên sẽ cần phải tìm cách và đóng gói thành một bản lirefay và jboss chuẩn. 
* Liên quan đến đóng gói images đã tích hợp cả app, mariadb, liferay, các thư viện, 2 cách đóng gói images.
  * Đóng gói thành một file image, sau đó push lên repo riêng hoặc docker hub để cho người dùng sử dụng.
  * Sẽ sử dụng script để tạo ra file images trên máy người dùng. Trong script bao gồm việc tạo ra file .war, thư viện liferay, ...  

* Ý tưởng đóng gói.
  * Cách 1: Viết Dockerfile tạo ra image chạy tất các các thư viện và ứng dụng cần thiết: Liferay, Jboss, OpenCPS, ...  
  * Cách 2: Viết Dockerfile chỉ bao gồm Liferay và Jboss (Bản chuẩn) --> Mục đích sử dụng để đóng góp lại cộng đồng. Sau đó viết tiếp một Dockerfile dựa trên Dockerfile ở trên nhưng tích hợp thêm các thư viện và ứng dụng OpenCPS  

* Các bài test performance của Mariadb master-slave:  
  * Sẽ sử dụng phẩn cứng triển khai của khách hàng để test hiệu năng.  

**Công việc tiếp theo:**  
* Tìm bản chuẩn liferay jboss (Không sử dụng tomcat) --> Anh Tú (FDS) đảm nhiệm  
* Hoàn thiện docker image đóng gói ứng dụng OpenCPS dựa trên bản chuẩn liferay jboss--> Tân NetNam  
* Đưa ra các yêu cầu bài test liên quan đến hiệu năng của hệ thống Mariadb Master-Slave --> Anh Hải NetNam  


