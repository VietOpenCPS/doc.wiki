#Biên bản họp nhóm Hạ tầng và bảo mật  

**Thời gian:** 15h->17h ngày 18/05/2016  
**Địa điểm:** Phòng họp tòa nhà 2A, công ty cổ phần NetNam  

**Các thành viên tham gia:**  
* Lê Anh Tuấn (NetNam)
* Nguyễn Thanh Hải (Netnam)
* Nguyễn Văn Tân (NetNam)  
* Nguyễn Năng Thắng (iWay)  
* Tạ Tuấn Anh (FDS)
* Hoàng Anh Tú (FDS)

**Nội dung chính**  
* Giới thiệu về ứng dụng của Docker Cluster trong việc triển khai Database Cluster  
* Giới thiệu về quy trình đóng gói ứng dụng OpenCPS (Dockerize)
* Thảo luận về phương hướng hoạt động của nhóm

**Thảo luận**  
* Lợi ích của việc sử dụng Docker và đánh gía hiệu năng khi sử dụng Docker  

* Anh Tạ Tuấn Anh (FDS) trình bày chia sẻ về định hướng phát triển của nhóm  
  * **Khi triển khai ứng dụng OpenCPS trên 1 máy, đóng gói ứng dụng bao gồm các thành phần:**   
    * Docker  
    * Mariadb  
    * Liferay  
    * OpenCPS + các thư viện liên quan  
    * Sản phẩm đầu ra sẽ đóng gói thành file .exe hoặc image, được đóng gói theo 2 hình thức  
      * Tất cả các thành phần đóng gói trong một package (file image, .exe)  
      * Tách database và Liferay thành 2 package khác nhau  
      * (**tuanta notes**: sau Docker image, có thể đóng gói thành VPS dùng Vagrant https://www.vagrantup.com/, đóng gói cho PaaS như OpenShift, đóng gói RPM/DEB (nhất quyết không đóng gói những dạng đóng & phụ thuộc như .exe)
    
    * Có sản phẩm demo online và demo offline và có thể tự động update hằng ngày  
    * Sản phẩm đầu ra của nhóm:  
      * Quy trình đóng gói, phối hợp giữa các nhóm Dev, Test, Infra  
        * Bản phát hành  
        * Dữ liệu mẫu  
        * Giao diện mẫu  
        * Tài liệu  
      * Quy trình triển khai demo online  
      * Tài liệu hướng dẫn sử dụng offline  

  * **Khi triển khai ứng dụng OpenCPS trên nhiều máy**  
    * Một số các yêu cầu về hệ thống và một số công nghệ được đưa ra:  
      * Sử dụng Openstack làm hạ tầng cloud (optional)  
      * Docker + Swarm, giải quyết bài toán về tính ổn định và hiệu năng của hệ thống  
      * Mariadb cluster  
      * Liferay cluster, giải quyết bài toán về caching, filesystem, searching  
      * Ứng dụng OpenCPS  
    * Sản phẩm đầu ra cần đạt được:  
      * Tập hợp tài liệu, hướng dẫn cơ bản  
      * Đánh gía hiệu năng hệ thống, sizing hệ thống, ...  
      * Quy trình đóng gói đối với triển khai thật  
      * Hướng dẫn cài đặt + cập nhật tài liệu và ứng dụng  
      * Ứng dụng OpenCPS có thể cập nhật được online mà không lo bị mất dữ liệu  

* Thảo luận về nội dung sẽ trình bày tại buổi Docker-meetup ngày 28/5/2016

**Công việc tiếp theo:**  
* Tiếp tục tìm hiểu về Database Cluster
* Update tài liệu quy trình hướng dẫn sử dụng ứng dụng offline cho người dùng  
* Chuẩn hóa tại tên thư mục, tài liệu code trên github  
* Chuẩn bị cho buổi trình bày tại buổi docker meetup  
  * Nêu lên mục tiêu, yêu cầu của dự án
  * Những kết qủa đạt được
  * Những tồn đọng, các câu hỏi cần được giải đáp
    * Hiệu năng khi sử dụng Docker
    * Dữ liệu có bị mất sau khi update
    * ...