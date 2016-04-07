#Biên bản họp nhóm Hạ tầng và bảo mật

**Thời gian:** 15h->18h ngày 06/04/2016  
**Địa điểm:** Phòng họp tòa nhà 2B, công ty cổ phần NetNam  

**Các thành viên tham gia:**  
* Nguyễn Thanh Hải (Netnam)
* Nguyễn Văn Tân (Netnam)  
* Nguyễn Năng Thắng (iWay)
* Vũ Thảo (Vinades)  
* Vũ Đăng Khoa (FDS)
* Mai Quốc Huy (FDS)
* Tạ Tuấn Anh  (FDS)

**Nội dung chính**
* Trao đổi về DB, DB cluster  và các vấn đề liên quan
* Trao đổi về tham gia vụ meetup của nhóm Docker Hà Nội vào ngày 09/04/2016

**Thảo luận**
* Hiện trạng hệ thống Database Cluster của FDS đang sử dụng
 * Gặp các vấn đề về bất đồng bộ giữa các node, mỗi lần synchronize thì lâu và có khi đơ cả hệ thống  
 * Hệ thống đang chạy mấy tháng tự nhiên mất kết nối

* Thảo luận về nội dung sẽ trình bày vào buổi meetup của Docker Hanoi
 * Trình bày về mô hình tổng quan của hệ thống 
 * Nêu lên được yêu cầu, cái mà hệ thống OpenCPS mong muốn

**Tổng kết**  

* Đưa ra 4 phương án xây dựng hệ thống và phân công nhiệm vụ tìm hiểu cho từng đơn vị, cá nhân  
 * Hệ thống không có HA, không có backup 
 * Hệ thống không có HA nhưng có backup (replicate) master-slave → Anh Nghĩa sẽ tìm hiểu và xây dựng giải pháp  
 * Hệ thống có HA (A-S) nhưng không share tải  
    * HA ở hạ tầng: Openstack, Proxmox   → Netnam sẽ tìm hiểu và xây dựng giải pháp  
    * HA ở tầng dịch vụ: Peace Maker (Cần Mastering):  → Anh Thắng iWay sẽ tìm hiểu và xây dựng giải pháp  
      * Active-Active (Cân bằng tải)  
      * Active-Standby  
 * Hệ thống sử dụng giải pháp Cluster (chia sẻ tải cho phần cứng)  → Anh Nghĩa tìm hiểu  
   * Chia sẻ tải trên DB sử dụng MySQL cluster  

* Trình bày về buổi meetup Docker vào ngày 09/04/2016 --> Mr. Khoa (FDS) sẽ trình bày, Mr. Tuấn iWay sẽ hỗ trợ  
