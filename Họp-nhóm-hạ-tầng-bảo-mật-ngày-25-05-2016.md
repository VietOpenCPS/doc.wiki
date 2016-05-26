#Biên bản họp nhóm Hạ tầng và bảo mật  

**Thời gian:** 15h->17h ngày 25/05/2016  
**Địa điểm:** Phòng họp tòa nhà 2A, công ty cổ phần NetNam  

**Các thành viên tham gia:**  
* Lê Anh Tuấn (NetNam)
* Nguyễn Thanh Hải (Netnam)
* Nguyễn Văn Tân (NetNam)  
* Nguyễn Năng Thắng (iWay)  
* Hoàng Anh Tú (FDS)

**Nội dung chính**  
* Trao đổi về Database cluster: redhat va mariadb   
* Trao đổi về nội dung trình bày buổi docker meetup  

**Thảo luận**  
* Anh Tú FDS trình bày tổng quan về MariaDB cluster  
  * Các thành phần và chức năng cơ bản trong hệ thống  
  * Cơ chế hoạt động của hệ thống MaraDB cluster  
* Trao đổi về việc sử dụng Redhad, nhóm có đặt ra một số câu hỏi và cần được trả lời   
  * Tại sao phải dùng Redhad? Trong khi CentOS hoàn toàn miễn phí và giống hệt RHEL
  * Redhad có hỗ trợ đảm bảo tính tương thích giữa ứng dụng của OpenCPS với RedHat?  
  * Việc này nhờ anh Tuấn.TA (iWay), chuyên gia về món này góp ý  
* Trao đổi về MariaDB cluster sử dụng Docker Swarm, cần làm một số việc sau:  
  * Xây dựng kế hoạch  
  * Đưa ra các bài toán về: Hiệu năng, failover, khi một node chết thì hệ thống sẽ như thế nào, …  
  * Bao nhiêu người dùng?  
  * Số lượng max-connection  
  * Tốc độ Read/write  
  * Dung lượng storage cần cho hệ thống  
* Trao đổi về nội dung trình bày buổi docker meetup, một số nội dung chính sẽ được trình bày  
  * Giới thiệu tổng quan về cộng đồng OpenCPS  
  * Roadmap  
  * Những tìm  hiểu và kết qủa đạt được 
  * Những vấn đề, khó khăn và hướng giải quyết  
  * Giao lưu, trao đổi với cộng đồng về các vấn đề liên quan: hiệu năng, scale, failover, ...  

**Công việc tiếp theo:**  
* Xây dựng quy trình đóng gói sản phẩm  
  * Việc này cần sự hỗ trợ, hợp tác giữa các nhóm liên quan, đặc biệt là nhóm Dev và nhóm Test  
* Bản roadmap triển khai Mariadb trên Docker swarm: Thiết kế, triển khai, thử nghiệm, ...    
* Viết script chạy bản ứng dụng OpenCPS cho người dùng Offline  
  * Mục đích là để giảm thiểu các bước cài đặt cho người dùng Offline
* Trình bày về CI/CD: Hiếu Lê (Fujitsu)  